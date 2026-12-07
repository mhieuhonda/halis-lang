# Đặc tả ngôn ngữ Halis (HLS)

> **Bản gốc tiếng Anh:** [`../SPEC.md`](../SPEC.md).

> **Halis** là một ngôn ngữ lập trình an toàn, ưu tiên native-first, được thiết kế
> xoay quanh ba nguyên tắc: **an toàn theo mặc định, tường minh để dễ kiểm toán,
> hiệu năng nhờ biên dịch AOT**. Trình biên dịch là self-hosted; bootstrap
> chứng minh điểm bất động của chính nó trên mỗi lần build. Tài liệu này là
> tham chiếu cho ngôn ngữ như được phát hành trong **v1.0.0** — bề mặt đã đóng
> băng, ngữ nghĩa, và mọi phân hệ của toolchain.

- Tệp nguồn: `*.hls`
- Trình biên dịch self-hosted: `src/hlc.hls` (HLS → C → native; kèm bộ phát LLVM IR và HLIR)
- Hạt giống bootstrap: `snapshot/hlc.c` — chính kết quả phát ra của trình biên dịch, được commit trong cây nguồn và được đánh địa chỉ theo nội dung bởi `snapshot/MANIFEST.json`
- Đánh phiên bản: theo ngữ nghĩa; bề mặt ngôn ngữ được đóng băng tại v1.0 (xem `tests/api_freeze.json` và `hls-freeze`)
- Bản phát hành: [RELEASES.md](RELEASES.md) · Hỗ trợ: [LTS.md](LTS.md)

---

## 1. Triết lý thiết kế

1. **An toàn là mặc định, không phải tùy chọn.** Số học có kiểm tra tràn số,
   mảng có kiểm tra biên, dừng an toàn khi chia cho không. Ở v0.2 **không có
   công tắc nào để tắt các kiểm tra** — "chế độ nhanh không kiểm tra" chỉ được
   mở khóa bằng chứng minh hình thức (Stage 17).
2. **Tường minh để dễ kiểm toán.** Mọi biến đều phải có kiểu được khai báo.
   Không có suy diễn kiểu ngầm định, không có ép kiểu ngầm định, không có biến
   toàn cục ẩn, không có trạng thái ẩn. Người kiểm toán có thể đọc từng dòng
   và biết chính xác điều gì xảy ra.
3. **I/O là một hiệu ứng, hiệu ứng phải được khai báo.** Chỉ cần đọc một dòng
   của một `fn` thiếu `uses IO` cũng đủ để trình biên dịch **đảm bảo** (qua
   phân tích tĩnh) rằng hàm ấy thuần khiết — không ghi đĩa, không xuất ra
   màn hình, không đọc mạng hay biến môi trường.
4. **Không có null.** Không tồn tại tham chiếu null. Dữ liệu chưa khởi tạo
   không tồn tại (không thể khai báo biến mà không gán giá trị).
5. **Hiệu năng nhờ AOT.** HLS biên dịch sang C rồi sang mã máy native. Không
   có VM, không có GC trong lõi v0.2 (mô hình bộ nhớ: xem mục 11).

---

## 2. Quy tắc từ vựng

### 2.1. Mã nguồn
- Tệp nguồn là chuỗi byte UTF-8. Bộ lexer của v0.2 làm việc trên **byte**.
- Chuỗi trong HLS v0.2 là **chuỗi byte**; API Unicode đầy đủ xuất hiện ở Stage 6.

### 2.2. Khoảng trắng và xuống dòng
- Dấu cách, tab, CR, LF đều là khoảng trắng. **Ký tự xuống dòng không có ý
  nghĩa ngữ pháp.**
- Quy tắc chống nhập nhằng: một *câu lệnh mới* không thể bắt đầu bằng `(`, `[`,
  `.` hay một toán tử một ngôi. Nếu những token ấy xuất hiện ở vị trí câu
  lệnh, parser coi chúng là phần tiếp nối của biểu thức trước đó. Vì thế các
  câu lệnh như `(x);` `[1,2];` `-x;` luôn là lỗi cú pháp (chúng vô nghĩa).

### 2.3. Chú thích và thuộc tính
- `#` đến hết dòng. Không có chú thích khối trong v0.2.
- NGOẠI LỆ (Stage 28+): `#[...]` là một danh sách thuộc tính ngoài, không phải
  chú thích (xem §27–§31). NGOẠI LỆ (Stage 77): `#![...]` là thuộc tính mức
  crate (xem §31). Chỉ các trigraph chính xác `#`+`[` và `#`+`!`+`[` mới mở
  thuộc tính — `#! note` vẫn là một chú thích.

### 2.4. Định danh
- `[A-Za-z_][A-Za-z0-9_]*`. Quy ước: hàm/biến dùng `snake_case`, struct dùng
  `PascalCase`.
- Không được trùng với từ khóa. Từ khóa (20 từ): `fn let mut return if else
  while for in break continue struct impl import uses true false enum match
  pure`. (`pure` được thêm ở Stage 9-beta / v0.6.0-alpha.)

### 2.5. Từ khóa dự trữ (chưa dùng, gặp sẽ lỗi): `secure`, `trait`, `tainted` (LƯU Ý: `tainted` không phải từ khóa — nó là tên kiểu generic dựng sẵn được parser nhận diện, giống như `list` và `map`. Bạn vẫn có thể dùng `tainted` làm định danh cho biến/hàm; chỉ ở vị trí kiểu nó mới biểu thị wrapper taint.)

### 2.6. Số
- Số nguyên: `[0-9][0-9_]*` (gạch dưới cho dễ đọc: `1_000_000`). Kiểu `int` —
  bù hai, có dấu, 64 bit. Phạm vi: −9,223,372,036,854,775,808 …
  9,223,372,036,854,775,807. Literal `-9223372036854775808` (INT64_MIN) là
  hợp lệ (parser gộp dấu trừ vào); một literal dương vượt INT64_MAX là lỗi
  biên dịch.
- Số thực: `[0-9][0-9_]* . [0-9][0-9_]*` (bắt buộc có chữ số ở cả hai bên dấu
  chấm). Kiểu `float` — IEEE 754 binary64. Không có ký hiệu khoa học trong
  v0.2.

### 2.7. Chuỗi
- `"..."`, escape: `\n` `\t` `\\` `\"`. Bất kỳ escape nào khác đều là lỗi cú pháp.
- Chuỗi chứa ký tự xuống dòng thô là lỗi. Chuỗi rỗng `""` là hợp lệ.

### 2.8. Toán tử và ký hiệu
```
->  ==  !=  <=  >=  <  >  =  +  -  *  /  %  !  &&  ||  ?  =>
(  )  {  }  [  ]  ,  :  . 
```
`=>` là toán tử của vế match (xem ngữ pháp ở §5). `&` và `|` đứng đơn lẻ là
lỗi từ vựng. Không có toán tử theo bit trong v0.3 (mỗi toán tử bitwise sẽ
được thêm vào với ngữ nghĩa kiểm tra riêng của nó — giai đoạn sau). Toán tử
hậu tố `?` là toán tử lan truyền lỗi (mục 12).

---

## 3. Kiểu dữ liệu

| Kiểu      | Ý nghĩa                                  | Biểu diễn C (backend) |
|-----------|------------------------------------------|----------------------------|
| `int`     | số nguyên có dấu 64 bit, **có kiểm tra tràn số** | `int64_t`               |
| `float`   | số thực 64-bit IEEE 754                    | `double`                   |
| `bool`    | `true` / `false`                         | `bool`                     |
| `str`     | chuỗi byte, độ dài tường minh            | `hl_str*`                  |
| `list[T]` | mảng động của `T`                    | `hl_list*`                 |
| `map[str, T]` | bảng băm với khóa `str`, giá trị `T` | `hl_map*`               |
| `void`    | chỉ dùng làm kiểu trả về (rỗng)      | —                          |
| `Name`    | struct do người dùng định nghĩa (ngữ nghĩa tham chiếu) | `Name*`                  |
| `Name`    | enum do người dùng định nghĩa (kiểu tổng, ngữ nghĩa tham chiếu) | `Name*`       |
| `Name[T1, T2, ...]` | thể hiện generic của struct/enum | tên mangled |

Quy tắc:
- **Không có ép kiểu ngầm định.** `int → float` yêu cầu `x.to_float()`, chiều
  ngược lại là `x.to_int()`.
- Struct có **ngữ nghĩa tham chiếu** (giống một con trỏ được kiểm tra); gán
  một struct là gán tham chiếu. Ngữ nghĩa move và quyền sở hữu xuất hiện ở
  Stage 8.
- Enum cũng có **ngữ nghĩa tham chiếu** — giá trị của các variant là tagged
  union được cấp phát trên heap. (Xem mục 11b về mô hình bộ nhớ.)
- `map` trong v0.3 chỉ có khóa `str` (hỗ trợ khóa tổng quát: giai đoạn sau).
- So sánh `==`/`!=` áp dụng cho: `int`, `float`, `bool`, `str`. `list`,
  `map`, struct, enum **không thể** được so sánh bằng `==` trong v0.3.
- So sánh thứ tự `< <= > >=` áp dụng cho: `int`, `float` (số học) và `str`
  (theo byte, giống `memcmp`).
- Kiểu generic được **monomorphise**: mỗi lần thể hiện sinh ra kiểu/hàm C
  riêng của nó (không boxing, không virtual dispatch — hiệu năng bằng code
  viết tay).

---

## 4. Cấu trúc chương trình

Một tệp `.hls` là một chuỗi các khai báo **top-level** (thứ tự bất kỳ, cho
phép tham chiếu tiến):

```
program        := crate_attr* (structdef | enumdef | impl | fndef | import)*
crate_attr     := "#![" ("freestanding" | "no_std") "]"   # Stage 77/78, see §31–§32
structdef      := "struct" Ident typeparams? "{" field ("," field)* ","? "}"
field          := Ident ":" type ("=" expr)?          # default value is optional (Stage 7)
enumdef        := "enum" Ident typeparams? "{" variant ("," variant)* ","? "}"
variant        := Ident ("(" type ("," type)* ","? ")")?
typeparams     := "[" Ident ("," Ident)* "]"
impl           := "impl" Ident "{" fndef* "}"
fndef          := "fn" Ident typeparams? "(" params? ")" ("->" type)? ("pure" | "uses" efflist)? block
efflist        := effect ("," effect)*
effect         := "IO" | "Fs" | "Clock" | "Args" | "Exit"
params         := param ("," param)* ","?
param          := "mut"? Ident ":" type
type           := "int" | "float" | "bool" | "str" | "void"
                | "list" "[" type "]"
                | "map" "[" "str" "," type "]"
                | Ident typeargs?                      # struct/enum name, optionally generic
typeargs       := "[" type ("," type)* "]"
import         := "import" string-literal
block          := "{" stmt* "}"
```

- **Hàm `main`** là bắt buộc: `fn main() -> int` hoặc `fn main()`; nó không có
  tham số. Giá trị trả về là mã thoát của tiến trình; `main` kiểu void trả
  về 0.
- Không có biến toàn cục, không có hằng toàn cục. Import tải các tệp `.hls`
  khác (Stage 6).
- Tên trùng lặp (hàm–hàm, struct–struct, enum–enum, phương thức trùng nhau
  trong một `impl`) là lỗi. Một struct và một enum không thể trùng tên.
- Struct phải có ít nhất 1 trường. **Trường của struct có thể có giá trị mặc
  định** (Stage 7): `struct Point { x: int, y: int = 0 }`. Khi một struct
  literal bỏ sót một trường có mặc định, giá trị mặc định được dùng. Các
  trường có mặc định phải đứng **sau** các trường không có mặc định (như
  vậy thứ tự cú pháp vẫn được xác định rõ).
- **Enum (Stage 7)** khai báo một kiểu tổng. Mỗi variant có 0 hoặc nhiều kiểu
  payload. Ví dụ:
  ```
  enum Color { Red, Green, Blue }
  enum Shape {
      Circle(float),
      Rect(float, float),
      Point
  }
  enum Option[T] { Some(T), None }
  enum Result[T, E] { Ok(T), Err(E) }
  ```
- **Tham số kiểu** (generic) xuất hiện trong `[...]` ngay sau tên. Theo quy
  ước chúng viết hoa nhưng ngôn ngữ không bắt buộc. Hàm, struct và enum
  generic được monomorphise tại vị trí gọi / vị trí sử dụng — mỗi lần thể
  hiện khác nhau nhận riêng mã được sinh ra.

### 4.1. Import

```
import "path/to/file.hls"     # relative path
import "std.str"              # standard library module
import "core.option"          # freestanding-safe module (Stage 78)
```

- Import được phân giải tương đối với thư mục của tệp đang import, ngoại trừ
  các module `std.*` (được phân giải tới `<repo>/std/`) và các module
  `core.*` (được phân giải tới `<repo>/core/`, Stage 78) vốn do trình biên
  dịch phân giải.
- Mỗi tệp `.hls` được biên dịch một lần cho mỗi chương trình; import vòng là
  lỗi.
- Các khai báo top-level được import (struct, hàm, phương thức) trở nên nhìn
  thấy trong tệp import. Tên trùng lặp giữa các tệp là lỗi.
- Trong các crate `#![freestanding]` / `#![no_std]` (Stage 77/78, xem
  §31–§32), `import "std.*"` bị từ chối — chỉ cho phép `core.*` và import
  tương đối.

---

## 5. Câu lệnh

```
stmt := let | assign | "if" ... | "while" ... | "for" ... | "return" ...
      | "break" | "continue" | "match" ... | callstmt

let     := "let" "mut"? Ident ":" type "=" expr
assign  := lvalue "=" expr
lvalue  := Ident (("." Ident) | ("[" expr "]"))*
if      := "if" expr block ("else" (if | block))?
while   := "while" expr block
for     := "for" Ident ":" type "in" expr block
return  := "return" expr?
match   := "match" expr "{" arm ("," arm)* ","? "}"     # Stage 7
arm     := pattern "=>" expr
pattern := (Ident ".")? Ident ("(" Ident ("," Ident)* ")")?  # constructor pattern
        | "_"                                            # wildcard
callstmt:= call-expression          # expression-statements must be function/method calls
```

Quy tắc:
- `let` khai báo một binding. **`mut` chi phối việc GÁN LẠI binding**: chỉ
  `let mut x` (hoặc một tham số `mut x`) mới được viết `x = giá_trị_mới`.
- Gán trường (`p.x = v`) và gán chỉ số (`xs[i] = v`) thay đổi **nội dung**
  của dữ liệu qua một tham chiếu — được phép trên mọi binding (nhất quán với
  `xs.push(v)`).
- **Không shadowing:** khai báo một tên đã nhìn thấy trong phạm vi bao quanh
  là lỗi. Các phạm vi anh em (hai vòng lặp khác nhau đều đặt tên `i`) thì
  không sao. **Binding theo mẫu (pattern) trong các vế `match`** mở ra một
  phạm vi mới: binding của mỗi vế che phạm vi ngoài chỉ trong thời gian vế
  đó tồn tại — đây là ngoại lệ shadowing duy nhất, và nó an toàn vì các vế
  loại trừ lẫn nhau.
- `if`/`while`: điều kiện **bắt buộc phải là `bool`** — không có
  "truthiness". Ở vị trí điều kiện và vị trí iterable của `for` (vị trí nằm
  ngay trước một khối `{`), struct literal phải được bọc trong ngoặc để phân
  biệt với khối lệnh.
- `for x: T in expr`: `expr` phải là `list[T]`. Độ dài danh sách được
  **snapshot một lần** khi vào vòng; các phần tử được thêm trong lúc lặp sẽ
  không được thăm. Biến vòng lặp `x` là bất biến và chỉ tồn tại trong thân
  vòng lặp.
- `return` không kèm giá trị chỉ dành cho hàm trả về `void`. Với hàm có kiểu
  trả về, **mọi đường đi đều phải return** (phân tích luồng thận trọng;
  `while` không được tính là một đường return). Một `match` được tính là
  đường return khi và chỉ khi nó phủ kín và mọi vế đều return.
- `break`/`continue` chỉ hợp lệ trong thân vòng lặp.
- Một câu lệnh biểu thức phải là một **lời gọi** (hàm hoặc phương thức).
  `x + 1;` là lỗi "expression has no effect".
- `match` (Stage 7): biểu thức scrutinee phải có kiểu enum. Các vế được kiểm
  tra **độ phủ kín** — hoặc mọi variant đều được phủ, hoặc có một vế
  wildcard `_ =>`. Biểu thức của mọi vế phải cùng kiểu, và kiểu đó trở thành
  kiểu của biểu thức `match`. Bản thân `match` là một biểu thức và có thể
  xuất hiện ở bất cứ đâu mà biểu thức xuất hiện được (với lưu ý thường gặp:
  ở vị trí điều kiện / iterable, struct literal trong các vế không bị ảnh
  hưởng vì `{` của match chính là dấu phân tách).

---

## 6. Biểu thức và độ ưu tiên

Từ thấp đến cao:

| Độ ưu tiên | Toán tử          | Ghi chú |
|-----------|--------------------|---------|
| 1 (thấp)   | `\|\|`             | ngắn mạch |
| 2         | `&&`               | ngắn mạch |
| 3         | `==` `!=`          | tùy kiểu (mục 3) |
| 4         | `<` `<=` `>` `>=`  | int/float/str |
| 5         | `+` `-`            | `+` trên str là nối chuỗi |
| 6         | `*` `/` `%`        | int: có kiểm tra; float: IEEE |
| 7         | `!` `-` (một ngôi)   | phủ định / trừ một ngôi có kiểm tra |
| 8         | `?` (hậu tố)      | lan truyền lỗi (Stage 7, mục 12) |
| 9 (cao)  | `.` `[` `(`        | hậu tố: trường, chỉ số, lời gọi |

Toán hạng:
- Literal: `int`, `float`, `true`, `false`, `str`.
- `Ident` — biến/tham số (kiểu lấy từ khai báo).
- `(expr)` — nhóm.
- `[e1, e2, ...]` — list literal. Kiểu phần tử được suy ra từ ngữ cảnh (kiểu
  khai báo tại `let`, kiểu tham số, kiểu trả về, kiểu phần tử của một literal
  bao quanh). Literal rỗng `[]` đòi hỏi một kiểu từ ngữ cảnh. Mọi phần tử
  phải có đúng cùng một kiểu.
- `Name { f1: e1, f2: e2, ... }` — struct literal: **toàn bộ trường không có
  mặc định, theo thứ tự khai báo** (tên trường được viết tường minh để dễ
  kiểm toán). Các trường có giá trị mặc định có thể được bỏ. Chỉ được phép ở
  nơi ngữ cảnh cho phép (không trực tiếp làm điều kiện `if`/`while`).
- `Name.Variant` — variant enum không payload. (Stage 7)
- `Name.Variant(a1, a2, ...)` — variant enum có payload. (Stage 7)
- `match scrutinee { arm, arm, ... }` — biểu thức match (Stage 7, mục 5).
- Lời gọi hàm `f(a, b)`, lời gọi phương thức `x.m(a, b)`, truy cập trường
  `x.f`, truy cập chỉ số `xs[i]` (chỉ `list`; `i` phải là `int`, kiểm tra
  biên tại runtime).
- `expr?` — toán tử lan truyền lỗi (Stage 7, mục 12). Toán hạng phải có một
  kiểu enum với một variant `Err` (một payload) hoặc một variant `None`
  (không payload). Biểu thức cho ra giá trị thành công đã được mở gói. Trên
  variant lỗi, hàm bao quanh trả về ngay giá trị lỗi (giá trị này phải gán
  được cho kiểu trả về của hàm bao quanh).
- Toán hạng của `&&`/`||` phải là `bool`.

---

## 7. Ngữ nghĩa số học — "mọi phép toán đều được kiểm tra"

| Phép toán | Ngữ nghĩa |
|-----------|-----------|
| `a + b` (int) | phép cộng 64 bit; tràn số → `panic "integer overflow"` |
| `a - b`, `a * b` (int) | tương tự — tràn số là panic |
| `-a` (int) | `-INT64_MIN` là panic |
| `a / b` (int) | `b == 0` → panic; `INT64_MIN / -1` → panic (tràn số) |
| `a % b` (int) | dấu phần dư theo **số bị chia** (giống C); được kiểm tra như phép chia |
| `a / b` (float) | IEEE 754 (chia 0 → `inf`/`nan` — không panic) |
| `xs[i]` | `0 <= i < len` — ngoài phạm vi → `panic "array access out of bounds"` |
| `s.byte_at(i)` | kiểm tra biên như trên |
| `s.slice(a, b)` | yêu cầu `0 <= a <= b <= len` — vi phạm là panic |

Số học `float` tuân theo IEEE 754, không kiểm tra. In một số float dùng
định dạng `%.6f`.

---

## 8. Hàm dựng sẵn (toàn cục)

| Hàm | Kiểu | Hiệu ứng | Ghi chú |
|-----|------|----------|---------|
| `print(s: str)` | `void` | IO | in không kèm xuống dòng |
| `println(s: str)` | `void` | IO | in kèm xuống dòng |
| `panic(msg: str)` | không bao giờ trả về | — | dừng chương trình, mã thoát 101 |
| `exit(code: int)` | không bao giờ trả về | Exit | thoát với `code` |
| `str(x)` | `str` | — | `x ∈ {int, float, bool, str}` |
| `int(s: str)` | `int` | — | lỗi nếu chuỗi không phải một literal số nguyên hợp lệ |
| `len(x)` | `int` | — | `str` (số byte), `list`, `map` |
| `range(a: int, b: int)` | `list[int]` | — | `[a, b)` — `a >= b` → rỗng |
| `map_new()` | `map[str, T]` | — | `T` lấy từ ngữ cảnh xung quanh |
| `read_file(path: str)` | `str` | Fs | đọc toàn bộ tệp; lỗi I/O → panic |
| `write_file(path: str, content: str)` | `void` | Fs | ghi toàn bộ tệp; lỗi → panic |
| `args()` | `list[str]` | Args | tham số dòng lệnh; `args()[0]` là chương trình |
| `clock_ms()` | `int` | Clock | mili giây (đồng hồ đơn điệu) |
| `chr(i: int)` | `str` | — | chuỗi 1 byte; `i` ngoài 0..255 → panic |
| `file_exists(path: str)` | `bool` | Fs | trả về `true` nếu `path` là tệp thường |
| `drop(x: T)` | `void` | — | (Stage 8-alpha) giải phóng quyền sở hữu của `x`; `x` chuyển thành đã move |
| `clone(x: T)` | `T` | — | (Stage 8-alpha) trả về một bản sao sâu độc lập của `x` |
| `take(x: T)` | `T` | — | (Stage 8-alpha) move giá trị của `x` ra; `x` chuyển thành đã move |
| `tainted_args()` | `list[tainted[str]]` | Args | (Stage 10-alpha) argv, được bọc thành tainted |
| `taint_mark(x: T)` | `tainted[T]` | — | (Stage 10-alpha) bọc giá trị bất kỳ thành tainted |
| `taint_unwrap(x: tainted[T])` | `T` | — | (Stage 10-alpha) gỡ taint tường minh (escape hatch) |
| `read_file_tainted(path: str)` | `tainted[str]` | Fs | (Stage 10-beta) đọc tệp; kết quả là tainted |
| `net_lookup(host: str)` | `str` | Net | (bản phát hành Stage 9) tra cứu DNS; trả về IPv4 đầu tiên dạng chuỗi; host tainted → lỗi |
| `rand_int(max: int)` | `int` | Rand | (bản phát hành Stage 9) số nguyên ngẫu nhiên đều trong `[0, max)`; `max <= 0` → panic |
| `rand_float()` | `float` | Rand | (bản phát hành Stage 9) số thực ngẫu nhiên đều trong `[0.0, 1.0)` |
| `rand_seed(s: int)` | `void` | Rand | (bản phát hành Stage 9) gieo seed cho PRNG; cùng seed → cùng dãy số (xác định, dùng chung với bản native) |
| `proc_exec(cmd: str)` | `int` | Proc | (bản phát hành Stage 9) chạy lệnh shell qua `system()`; trả về mã thoát (0 khi thành công, 1..255 khi thất bại, 128+signum khi nhận tín hiệu); cmd tainted → lỗi |
| `join(parts: list[str], sep: str)` | `str` | — | (Stage 19, v0.35.0-alpha) nối cả danh sách trong O(n): tổng độ dài được tính một lần, một lần cấp phát, một lần chép cho mỗi phần tử |
| `has_feature(name: str)` | `bool` | — | (Stage 21, v0.37.0-alpha) hằng được gấp tại thời điểm biên dịch từ `--target-feature` (khớp chính xác; đòi hỏi string literal) — sự phân phối của `cfg(feature)` |
| `simd_cpu_supports(name: str)` | `bool` | — | (Stage 21) dò CPU tại runtime (CPUID trên x86; NEON mức cơ bản trên aarch64) |

`int(s)`: cho phép dấu trừ đứng đầu, chỉ nhận các chữ số 0–9, giá trị phải
nằm trong phạm vi int64, nếu không thì panic với "cannot convert string to
int".

## 8b. Phương thức dựng sẵn

**str:** `len() -> int`, `byte_at(i: int) -> int`, `slice(a: int, b: int) -> str`,
`find(sub: str) -> int` (−1 nếu không tìm thấy), `contains(sub: str) -> bool`,
`starts_with(p: str) -> bool`, `ends_with(p: str) -> bool`,
`split(sep: str) -> list[str]` (sep rỗng → panic), `trim() -> str` (cắt các
byte ≤ 0x20 ở hai đầu), `to_int() -> int`, `to_float() -> float` (chuỗi
không hợp lệ → panic), `to_str() -> str`.

**int:** `to_str() -> str`, `to_float() -> float`, `abs() -> int`
(`abs(INT64_MIN)` → panic).

**float:** `to_str() -> str` (`%.6f`), `to_int() -> int` (cắt về phía 0),
`abs() -> float`.

**bool:** `to_str() -> str`.

**list[T]:** `len() -> int`, `push(v: T)`, `get(i: int) -> T` (kiểm tra
biên), `set(i: int, v: T)`, `pop() -> T` (rỗng → panic).

**map[str, T]:** `len() -> int`, `set(k: str, v: T)`, `get_or(k: str, dflt: T) -> T`,
`has(k: str) -> bool`, `keys() -> list[str]` (**thứ tự chèn**).

**struct:** phương thức do người dùng định nghĩa qua `impl`. Phương thức phải
có tham số đầu tiên tên `self` thuộc kiểu struct đó: `fn get_x(self: Point) -> int { ... }`.
Để thay đổi các trường: khai báo `mut self: Point`.

---

## 9. Hệ thống Effects

- **Năm hiệu ứng fine-grained** (Stage 9-alpha): `IO` (in ra console), `Fs`
  (hệ thống tệp), `Clock` (đồng hồ đơn điệu), `Args` (tham số dòng lệnh),
  `Exit` (kết thúc tiến trình). Mỗi builtin ánh xạ tới đúng một hiệu ứng
  (xem §8).
- **Tên hiệu ứng dự trữ** (được nhận diện nhưng chưa có builtin, gặp sẽ
  lỗi): `Net`, `Rand`, `Proc`. Chúng sẽ được kích hoạt ở một giai đoạn sau.
- **`uses IO` là một alias bao trùm** — tương thích ngược với mọi mã
  v0.3/v0.4. Tại thời điểm parse, `uses IO` mở rộng thành toàn bộ họ IO
  `{IO, Fs, Clock, Args, Exit}`, cấp mọi hiệu ứng hiện đã định nghĩa.
- **Khai báo fine-grained** (MỚI trong v0.5.0-alpha): một hàm có thể khai báo
  chỉ những hiệu ứng cụ thể nó cần — `uses Fs`, `uses Clock`, hoặc tổ hợp
  như `uses Fs, Clock`. Tập đã khai báo là một **capability**: hàm chỉ được
  gọi các builtin/callee mà tập hiệu ứng đã tính của chúng là tập con của
  tập đã khai báo.
- Phân tích là một **điểm bất động đơn điệu trên đồ thị gọi tĩnh**: tập hiệu
  ứng đã tính của mỗi hàm là hợp của hiệu ứng các builtin của nó và các tập
  đã tính của mọi hàm nó gọi. Điểm bất động hội tụ vì vũ trụ hiệu ứng hữu
  hạn (5 phần tử).
- **Lời gọi phương thức là cạnh của đồ thị gọi** (v0.16.0-alpha):
  `x.method()` được tính đúng như một lời gọi thường đối với việc lan truyền
  hiệu ứng — hiệu ứng đã tính của phương thức chảy vào tập của bên gọi.
  Biểu thức DEFAULT của trường struct được đánh giá tại mỗi lần dựng (trong
  ngữ cảnh gọi), nên chúng tạo thành một nút tổng hợp
  `@default.<Struct>`: mọi hàm dựng struct ấy kế thừa hiệu ứng của các giá
  trị mặc định.
- **Default-deny**: hàm không có mệnh đề `uses` có tập khai báo rỗng. Mọi
  lời gọi builtin (hoặc lời gọi tới callee có tập đã tính khác rỗng) đều là
  lỗi biên dịch.
- Vi phạm → lỗi biên dịch, nêu tên hàm, hiệu ứng còn thiếu, và callee vi
  phạm.
- Hệ quả: mọi hàm không có mệnh đề `uses` đều **được đảm bảo thuần khiết**
  (không thể có hiệu ứng phụ I/O, hệ thống tệp, đồng hồ, tham số dòng lệnh,
  hay kết thúc tiến trình). Đây là nền tảng cho các tối ưu hóa và kiểm chứng
  về sau.

Ví dụ:

```hls
fn double(x: int) -> int {          # PURE — guaranteed by the compiler
    return x * 2                    # no `uses` clause => no capabilities
}

fn greet(name: str) -> int uses IO {
    println("Hello " + name)        # IO must be declared
    return 0
}

# Fine-grained: only filesystem capability, nothing else.
fn read_config(path: str) -> str uses Fs {
    return read_file(path)
}

# Combination: only filesystem and clock.
fn save_with_timestamp(path: str) -> int uses Fs, Clock {
    let t: int = clock_ms()
    write_file(path, "ts=" + t.to_str())
    return t
}
```

Phân tích điểm bất động xuyên suốt toàn bộ đồ thị gọi:

```hls
fn log_to_file(path: str, msg: str) -> void uses Fs {
    write_file(path, msg)             # Fs effect (direct)
}

fn log_warning(path: str, msg: str) -> void uses Fs {
    log_to_file(path, "[WARN] " + msg)  # Fs effect (transitive)
}

fn main() -> int uses IO {
    # IO blanket grants Fs too, so the call to log_warning is satisfied.
    log_warning("/tmp/app.log", "started")
    return 0
}
```

Nếu `log_warning` không có mệnh đề `uses`, trình biên dịch sẽ báo:
```
function 'log_warning' calls 'log_to_file' which requires effect 'Fs'
not declared (declared: (none - pure); missing: Fs)
```

---

## 10. Mô hình bộ nhớ arena (thiết kế trước Ownership, giữ lại làm tư liệu)

- v0.3 dùng **cấp phát arena**: mọi string/list/map/struct/enum/variant được
  cấp phát và **không bao giờ được giải phóng** trong suốt vòng đời tiến
  trình. Chương trình ngắn (CLI, chính trình biên dịch) không bao giờ gặp vấn
  đề.
- Đây là một quyết định có chủ đích để giữ lõi v0.3 nhỏ gọn, kiểm chứng được,
  không use-after-free, không double-free **một cách cấu trúc** (không hề có
  `free`!).
- Bộ kiểm tra Ownership / borrow và thu hồi bộ nhớ chính xác: **Stage 8** của
  lộ trình.
- Đệ quy sâu: xem §11 — tràn stack native là `panic: stack overflow` (thoát
  101) trên Linux x86-64 hosted.

## 11. Lỗi và panic

- Lỗi biên dịch (kiểu, hiệu ứng, cú pháp): dừng tại thời điểm biên dịch, kèm
  số dòng.
- `panic(msg)`: in `panic: <msg>` (kèm vị trí khi chạy trên Stage-0) ra
  stderr, thoát với mã **101**.
- **Tràn stack** (bản hosted trên Linux x86-64): đệ quy không giới hạn chạy
  quá mép stack sẽ in `panic: stack overflow` ra stderr và thoát với mã
  **101** — trên luồng chính lẫn trong các task được sinh, bất kể `ulimit
  -s` là gì (kể cả `unlimited`), và cả dưới `hls-sandbox`. Báo cáo đến từ
  một signal handler trên stack thay thế của từng luồng, nên stdout không
  được đẩy ra và `#[panic_handler]` không được gọi cho panic này. Các lỗi
  khác tràn stack, cùng SIGSEGV/SIGBUS gửi bằng `kill`/`raise`, giữ nguyên
  disposition trước đó. Freestanding, `--no-libc`, các kiến trúc khác và hệ
  điều hành khác giữ hành vi lỗi mặc định của nền tảng.
- v0.3 giới thiệu **xử lý lỗi có kiểm soát** qua `Result[T, E]` và toán tử
  `?` (mục 12). `panic` giờ được **dành riêng cho lỗi lập trình** — vi phạm
  bất biến, trạng thái bất khả. Các thất bại có thể dự kiến (không tìm thấy
  tệp, lỗi parse, đầu vào không hợp lệ) phải được báo qua `Result`, không
  qua `panic`.

## 11b. Giá trị enum và bố cục bộ nhớ

- Một giá trị enum là một tagged union được cấp phát trên heap: một thẻ nhận
  diện variant, cộng (nếu có) một khe payload.
- Các variant không payload (`None`, `Red`, `Point`) không mang payload —
  giá trị vẫn được cấp phát trên heap để có ngữ nghĩa tham chiếu thống nhất.
- Các variant có một hay nhiều payload mang các giá trị payload inline
  trong union. Payload dùng cùng biểu diễn C như giá trị thường (nên payload
  `str` là `hl_str*`, payload `list[T]` là `hl_list*`, payload `int` là
  `int64_t`, payload enum/struct lồng nhau là một con trỏ).
- Backend C sinh ra một `typedef struct { int tag; union { ... } data; } Name;`
  cho mỗi enum, và một constructor `Name*` cho mỗi variant. Constructor của
  các variant không payload trả về cùng một singleton dùng chung (hoặc một
  lần cấp phát mới — chương trình không thể phân biệt được vì enum được so
  sánh theo thẻ, không theo cân bằng con trỏ).
- Trình thông dịch biểu diễn một giá trị enum bằng một dict Python
  `{"enum": "Color", "var": "Red", "data": [...]}`.

## 12. Toán tử lan truyền lỗi `?`

`expr?` là một toán tử hậu tố **lan truyền lỗi**.

- Toán hạng `expr` phải có kiểu enum. Enum đó phải có hoặc:
  - một variant `Err` với đúng một payload (kiểu lỗi), hoặc
  - một variant `None` không payload (coi sự vắng mặt là "lỗi").
- Với `Result[T, E]`: `expr?` kiểm tra thẻ. Nếu `Ok(v)`, biểu thức cho `v`
  (kiểu `T`). Nếu `Err(e)`, hàm bao quanh **trả về ngay `Result.Err(e)`** —
  kiểu trả về của hàm bao quanh phải gán được từ `Result.Err(e)` (thường
  thì nó phải trả về `Result[_, E]`).
- Với `Option[T]`: `expr?` kiểm tra thẻ. Nếu `Some(v)`, cho `v`. Nếu `None`,
  hàm bao quanh trả về ngay `Option.None` (hàm bao quanh phải trả về một
  `Option[_]` nào đó).
- Toán tử `?` không thể dùng trong `main` (main không có kiểu trả về để lan
  truyền vào — hãy dùng `match` hoặc `panic` trong main).
- Bên trong một vế của `match`, `?` lan truyền ra khỏi hàm bao quanh, chứ
  không ra khỏi `match` (giống ngữ nghĩa của Rust).

Ví dụ:

```hls
import "std.result"
import "std.option"

fn parse_pos(s: str) -> Result[int, str] {
    # int_parse returns Result[int, str]; ? propagates Err early.
    let n: int = int_parse(s)?
    if n < 0 {
        return Result.Err("negative")
    }
    return Result.Ok(n)
}

fn first(xs: list[int]) -> Option[int] {
    if xs.len() == 0 {
        return Option.None
    }
    return Option.Some(xs.get(0))
}

fn use_first(xs: list[int]) -> Option[int] {
    let v: int = first(xs)?       # returns Option.None if first() returned None
    return Option.Some(v + 1)
}
```

## 13. Những gì Halis cố tình KHÔNG có

| Tính năng | Stage |
|---------|-------|
| Toán tử bitwise (`&` `\|` `^` `<<` `>>`) với ngữ nghĩa có kiểm tra | sau này |
| Kiểm tra borrow đầy đủ (một borrow mut HOẶC nhiều borrow shared) | 8-beta |
| Token capability cho các hiệu ứng `Net`/`Rand`/`Proc` (tên dự trữ, chưa có builtin) | 9-beta |
| Theo dõi Taint (`tainted[T]`), chế độ biên dịch sandbox | 10 |
| SSA IR + tối ưu hóa | 11 |
| Backend LLVM trực tiếp | 12 |
| Closure, con trỏ hàm, async | 16 |
| Bắt panic | không nằm trong kế hoạch (panic = lỗi lập trình, theo thiết kế) |

---

## 14. Chương trình ví dụ hoàn chỉnh

```hls
# primes.hls — Sieve of Eratosthenes, demonstrating types, loops, lists
fn sieve(n: int) -> list[int] {
    let flags: list[bool] = []
    let i: int = 0
    while i < n {
        flags.push(i >= 2)
        i = i + 1
    }
    let result: list[int] = []
    let p: int = 2
    while p < n {
        if flags.get(p) {
            result.push(p)
            let multiple: int = p * p
            while multiple < n {
                flags.set(multiple, false)
                multiple = multiple + p
            }
        }
        p = p + 1
    }
    return result
}

fn main() -> int uses IO {
    let primes: list[int] = sieve(100)
    let i: int = 0
    while i < primes.len() {
        print(primes.get(i).to_str() + " ")
        i = i + 1
    }
    println("")
    return 0
}
```

## 14b. Ví dụ — enum + match + `?`

```hls
import "std.result"
import "std.option"

enum Tree {
    Leaf,
    Node(int, Tree, Tree)
}

fn sum(t: Tree) -> int {
    return match t {
        Tree.Leaf => 0,
        Tree.Node(v, l, r) => v + sum(l) + sum(r)
    }
}

fn parse_pair(s: str) -> Result[int, str] {
    let parts: list[str] = s.split(",")
    if parts.len() != 2 {
        return Result.Err("expected two parts")
    }
    let a: int = int_parse(parts.get(0))?
    let b: int = int_parse(parts.get(1))?
    return Result.Ok(a + b)
}

fn main() -> int uses IO {
    let t: Tree = Tree.Node(1, Tree.Node(2, Tree.Leaf, Tree.Leaf), Tree.Leaf)
    println("sum = " + sum(t).to_str())        # sum = 3
    let r: Result[int, str] = parse_pair("3,4")
    return match r {
        Result.Ok(v) => v,
        Result.Err(_) => 1
    }
}
```

## 15. Tương thích ngữ nghĩa giữa trình thông dịch và bản native

Hai hiện thực (trình thông dịch tham chiếu `boot/` và trình biên dịch
self-hosted `src/hlc.hls`) phải cho **kết quả đầu ra giống hệt nhau** trên
cùng một chương trình (kiểm thử vi phân — xem các gate của bộ kiểm thử dưới
`tests/acc/`, được điều khiển bởi `tests/run_tests.sh`). Sự khác biệt duy
nhất được phép: thông báo panic trên Stage-0 kèm vị trí dòng, còn bản native
thì không (thông tin gỡ lỗi: Stage 11).

---

## 16. Ownership và mô hình bộ nhớ

Stage 8 của lộ trình đòi hỏi an toàn bộ nhớ không cần GC, **chấm dứt mô hình
arena**. Nó được phát hành theo hai bước:

- **Stage 8-alpha (v0.4.0-alpha):** ba nguyên thủy quyền sở hữu
  (`drop` / `clone` / `take`) cùng một lượt theo dõi trạng thái "moved" tĩnh.
- **Stage 8-beta (v0.19.0-alpha):** **sự kết thúc của arena** — runtime C
  được sinh ra giờ dùng đếm tham chiếu, và codegen thực hiện một **lượt phân
  tích quyền sở hữu** tĩnh, chèn retain/release/free chính xác tại thời
  điểm biên dịch. Một chương trình memory-stress giờ chạy với RSS hoàn toàn
  phẳng (được xác minh bởi phần memory-stress của gate bộ kiểm thử boot dưới
  giới hạn không gian địa chỉ 256 MB) và `clone()` hỗ trợ mọi kiểu owned.

Điều này đi theo con đường hạ cấp được ROADMAP cho phép tường minh
("ref-counting + ownership analysis pass"): cú pháp borrow-checking đầy đủ
(`&mut`/chú thích lifetime) KHÔNG phải là một phần của ngôn ngữ; thay vào đó
trình biên dịch chứng minh sự cân bằng giữ/thả một cách tĩnh và runtime thực
thi nó bằng các bộ đếm tham chiếu không nguyên tử. Hành vi quan sát được của
chương trình không đổi — ngữ nghĩa alias của v0.1–v0.18 được bảo tồn chính
xác (phép gán vẫn tạo tham chiếu, sự thay đổi nhìn thấy qua mọi tham chiếu);
điều thay đổi là bộ nhớ giờ được thu hồi một cách tất định khi thoát phạm
vi.

### 16.1. Ba nguyên thủy

| Nguyên thủy | Kiểu | Hành vi |
|-----------|------|----------|
| `drop(x: T) -> void` | builtin | Đánh dấu binding `x` là **đã move**. Mọi sử dụng sau đó của `x` là lỗi biên dịch. Runtime: giải phóng retain của `x` ngay lập tức và đặt binding thành null (việc dọn dẹp khi thoát phạm vi thành no-op). |
| `clone(x: T) -> T` | builtin | Trả về một **bản sao sâu độc lập** của `x` (hoạt động cho **mọi** kiểu owned: `str`, `list`, `map`, `struct`, `enum`, `tainted[...]`). `x` KHÔNG bị move. |
| `take(x: T) -> T` | builtin | Trả về giá trị của `x` và đánh dấu binding `x` là **đã move** — retain của binding được chuyển cho bên nhận. |

**Hạn chế của Stage 8-beta:** `take()`/`drop()` bị từ chối trong điều kiện
`while` hoặc iterable của `for` — phần đầu vòng lặp được đánh giá lại ở mỗi
lần lặp, nên một move sẽ trao NULL cho callee từ lần lặp thứ hai trở đi.
Cả hai trình biên dịch đều thực thi điều này với lỗi `take() cannot be used
inside a loop condition or iterable (the binding would be moved on every
iteration)`.

### 16.2. Dùng sau khi move là lỗi biên dịch

Khi một binding đã bị move (qua `drop(x)` hoặc `take(x)`), mọi tham chiếu sau
đó tới `x` đều gây lỗi tại thời điểm biên dịch:

```hls
fn main() -> int uses IO {
    let s: str = "hello"
    drop(s)
    println(s)            # compile error: use of moved value: s
    return 0
}
```

Lỗi được nêu tại vị trí sử dụng, kèm tên biến vi phạm. Giá trị nằm dưới vẫn
còn trong bộ nhớ (runtime dựa trên arena), nhưng trình biên dịch từ chối
cho bạn tham chiếu tới nó.

### 16.3. Hồi phục bằng cách gán lại

Một binding `let mut` đã bị move có thể được **hồi phục** bằng phép gán lại:

```hls
fn main() -> int uses IO {
    let mut s: str = "first"
    drop(s)               # s is now moved
    s = "second"          # s is revived — fresh ownership
    println(s)            # OK: prints "second"
    return 0
}
```

Gán trường/chỉ số trên một binding đã move thì **không** hồi phục được —
chỉ gán cả binding (`x = ...`) mới hồi phục được.

### 16.4. `clone()` — bản sao sâu độc lập

`clone(x)` trả về một bản sao độc lập: thay đổi bản sao không ảnh hưởng tới
bản gốc. Đây là công cụ chính cho mã cần chia sẻ dữ liệu mà không từ bỏ
quyền sở hữu.

```hls
fn main() -> int uses IO {
    let xs: list[int] = [1, 2, 3]
    let ys: list[int] = clone(xs)
    ys.push(4)                      # only ys changes
    println(xs.len().to_str())      # 3
    println(ys.len().to_str())      # 4
    return 0
}
```

### 16.5. `take()` — chuyển giao Ownership tường minh

`take(x)` dùng để chuyển quyền sở hữu ra khỏi một binding khi bạn không còn
cần nó cục bộ. Cách dùng thường gặp: truyền một giá trị cho hàm tiêu thụ mà
không phải trả giá bằng một `clone`.

```hls
fn consume(s: str) -> int {
    return s.len()
}

fn main() -> int uses IO {
    let s1: str = "hello hieu"
    let n: int = consume(take(s1))   # s1 is now moved
    println("consumed=" + n.to_str())
    # println(s1)                    # would be a compile error: use of moved value
    return 0
}
```

### 16.6. Move qua các nhánh và vòng lặp

Trạng thái moved được theo dõi theo từng đường điều khiển và được kết hợp
một cách thận trọng: sau một cấu trúc, một binding bị coi là đã move nếu nó
bị move trước cấu trúc đó, hoặc nếu BẤT KỲ đường đi nào tới điểm kết hợp đã
move nó. Vì vậy một phép hồi phục (`s = ...`) trong một nhánh xóa được move
thực hiện trong chính nhánh đó, nhưng không xóa được move thực hiện trước
`if` — phép kết hợp giữ trạng thái từ trước cấu trúc. Thay vào đó, hãy gán
lại sau cấu trúc.

```hls
fn main() -> int uses IO {
    let s: str = "hello"
    if true {
        drop(s)              # s is moved inside this arm
    }
    println(s)               # compile error: use of moved value: s
    return 0
}
```

- **`if` / `match`**: một vế luôn rời khỏi (`return`, `break`, `continue`,
  một biểu thức `never`) không đóng góp gì vào trạng thái sau cấu trúc; các
  move của mọi vế còn lại được hợp lại.
- **Vòng lặp** (`while`, `for`): thân vòng có thể chạy không lần, một lần
  hoặc nhiều lần. Trạng thái tại đỉnh vòng lặp là kết hợp của trạng thái khi
  vào với mọi **cạnh ngược** — mỗi `continue`, và điểm rơi tự nhiên cuối
  thân vòng (đường đi rời qua `return`, `break` hay một lời gọi `never`
  thì không tới đỉnh vòng lặp). Thân vòng được kiểm tra lại theo trạng thái
  đã hợp ấy cho đến khi không còn gì mới bị move; mã sau vòng lặp thấy
  trạng thái đỉnh vòng hợp với mọi `break`. Vì thế một giá trị bị move ở
  lần lặp này và bị đọc ở lần lặp sau sẽ bị từ chối với `use of moved
  value: s (moved in a previous iteration of the loop)`:

  ```hls
  fn consume(s: str) -> int {
      return s.len()
  }

  fn main() -> int uses IO {
      let s: str = "hello"
      let mut i: int = 0
      while i < 3 {
          println(consume(take(s)).to_str())   # compile error: moved in a
          i = i + 1                            # previous iteration
      }
      return 0
  }
  ```

  Một vòng lặp move một binding bên ngoài là đúng đắn khi mọi cạnh ngược hồi
  phục nó (`drop(s)` rồi `s = "..."`), hoặc khi move được theo sau bởi
  `break` / `return` trên đường đi đó. Vì trạng thái khi vào luôn nằm trong
  phép kết hợp, một binding bị move trước vòng lặp vẫn bị move sau vòng lặp
  ngay cả khi thân vòng hồi phục nó — thân vòng có thể chạy không lần nào.
- Điều kiện vòng lặp chạy lại ở mỗi lần lặp, nên nó cũng được kiểm tra theo
  trạng thái đỉnh vòng đã hợp; `take()` / `drop()` trong điều kiện hoặc
  iterable bị từ chối thẳng (§16.1).

### 16.7. Mô hình bộ nhớ

Mọi giá trị trên heap (string, list, map, thể hiện struct, thể hiện enum)
đều bắt đầu bằng một trường `int64_t refcnt`. Lượt phân tích quyền sở hữu
của codegen phân loại mọi biểu thức là **fresh** (mang một retain không
thuộc về ai — literal, phép nối chuỗi, `clone`, kết quả lời gọi, `pop`,
`keys`, literal list/struct/enum) hoặc **borrowed** (trỏ tới một retain do
nơi khác sở hữu — ident, truy cập trường/chỉ số). Nguyên tắc:

- **Binding sở hữu một retain**, được thả bởi một thuộc tính cleanup của C
  khi thoát khối — điều này tự động bao `break`/`continue`/`return` vì chính
  trình biên dịch C thực thi các cleanup trên mọi đường đi điều khiển.
- **Tham số hàm sở hữu một retain của mỗi đối số** — nơi gọi truyền giá trị
  fresh thẳng và bọc giá trị borrowed trong `hl_retain(...)`.
- **Container sở hữu phần tử của mình**: `push`/`set`/`map.set` và
  constructor struct lưu các giá trị được bọc kiểu own; destructor phần tử
  là con trỏ hàm (`free` cho các hộp primitive, lệnh thả có kiểu cho con
  trỏ) được cung cấp khi tạo container.
- **`return` một giá trị borrowed** thì thêm một retain cho bên gọi; return
  một giá trị fresh là chuyển giao nó. `return take(x)` đặt binding thành
  null trước khi nhảy nên việc chuyển giao là chính xác.
- **Giá trị fresh bị tiêu thụ ở vị trí borrowed** (ví dụ toán hạng trái của
  phép nối `+`) được nâng lên thành biến tạm có cleanup, nên không rò rỉ gì
  kể cả trong cây biểu thức.
- `print`/`println`/`panic`/`read_file`/`write_file`/`file_exists` **tiêu
  thụ** đối số của mình (release sau khi dùng).

Giá trị primitive (int/float/bool) không bao giờ bị đóng hộp ngoài container
và không mang refcount; các hộp của container là vùng cấp phát đơn chủ sở
hữu, được container giải phóng. Toán tử `?` retain payload khi thành công
và retain giá trị lỗi trên đường return sớm, nên các chuỗi `Result` không rò
rỉ. Thân của các vế `match` được bọc kiểu own nên match luôn cho ra một giá
trị được sở hữu, bất kể vế nào chạy.

Các hạn chế đã biết (đã ghi nhận trong tài liệu) của mô hình refcount:

| Hạn chế | Giải thích |
|------------|-------------|
| Vòng lặp bị rò rỉ | Một struct có trường tham chiếu (một bản sao của) chính nó giữ retain cuối cùng sống mãi — đánh đổi giống chế độ non-ARC-optional của Swift. Vòng lặp hiếm gặp vì HLS không có tham chiếu, chỉ có giá trị. |
| Chuỗi struct sâu đệ quy khi giải phóng | Giải phóng một struct liên kết 1 triệu nút sẽ đệ quy (độ sâu stack = chiều dài chuỗi). List/map/string giải phóng bằng vòng lặp; chính trình biên dịch (chương trình HLS lớn nhất) dùng pool chỉ số, không dùng chuỗi con trỏ. |
| Refcount không nguyên tử | Đơn luồng theo thiết kế; Stage 16 (đa luồng) sẽ xem xét lại. |
| `exit()`/`panic()` bỏ qua cleanup | Tiến trình đang kết thúc; các khối tới được lúc thoát bị giới hạn bởi các binding còn sống. |

### 16.8. `clone()` trên mọi kiểu owned

`clone()` giờ được hỗ trợ cho `str`, `list[...]`, `map[str, ...]`,
`struct`, `enum`, và `tainted[...]` (được clone như kiểu bên trong của nó —
taint là thuộc tính thời điểm biên dịch). Trình biên dịch native sinh một
hàm trợ giúp `hl_clone_<mangled-type>` cho mỗi lần thể hiện, đệ quy clone
các con trỏ con; trình thông dịch dùng `deep_clone`. Thay đổi một bản clone
không bao giờ ảnh hưởng tới bản gốc:

```hls
let a: Outer = Outer { name: "original", inner: Inner { label: "in", nums: [1, 2, 3] } }
let b: Outer = clone(a)
b.inner.nums.push(99)              # only b changes
```

Bảng hạn chế của v0.4.0-alpha nay đã được giải quyết trọn vẹn: clone phủ mọi
kiểu owned, `drop` thu hồi tại runtime, và yêu cầu giải phóng chính xác
được thực thi bởi phần memory-stress của gate bộ kiểm thử boot (gate nghiệm
thu `suite_01_boot`).

---

## 17. Effects fine-grained và capability

Stage 9 của lộ trình đòi hỏi tách hiệu ứng `IO` duy nhất thành các capability
fine-grained được khai báo riêng lẻ, cộng thêm các token capability chảy từ
`main` xuống qua đồ thị gọi. Bản phát hành Stage 9 (v0.20.0-alpha) **hoàn
tất hệ thống phân loại hiệu ứng**: năm hiệu ứng của họ IO ban đầu cộng ba
hiệu ứng độc lập mới (`Net`, `Rand`, `Proc`) đều hoạt động với builtin.
Phân tích điểm bất động theo dõi các TẬP hiệu ứng, và hiệu ứng đã khai báo
của một hàm chính là capability tĩnh của nó.

### 17.1. Tám Effects đang hoạt động

| Hiệu ứng | Builtin mà nó gate | Phạm vi capability |
|--------|-------------------|------------------|
| `IO` | `print`, `println` | xuất ra console |
| `Fs` | `read_file`, `write_file`, `file_exists`, `read_file_tainted` | truy cập hệ thống tệp |
| `Clock` | `clock_ms` | đọc đồng hồ đơn điệu |
| `Args` | `args`, `tainted_args` | tham số dòng lệnh |
| `Exit` | `exit` | kết thúc tiến trình |
| `Net` | `net_lookup` | phân giải DNS (truy cập mạng) |
| `Rand` | `rand_int`, `rand_float`, `rand_seed` | sinh số ngẫu nhiên |
| `Proc` | `proc_exec` | điều khiển tiến trình con qua system() |

`Net`, `Rand`, `Proc` là các hiệu ứng **độc lập** — chúng KHÔNG thuộc họ
IO. Một hàm phải khai báo chúng tường minh để dùng các builtin tương ứng;
`uses IO` bao trùm KHÔNG che chúng. Không còn hiệu ứng nào bị dự trữ (tập
dự trữ rỗng kể từ v0.20.0-alpha).

**PRNG dùng chung:** các builtin `Rand` dùng một LCG 64-bit với cùng các
hằng Knuth-MMIX trong cả trình thông dịch Stage-0 lẫn runtime C native.
Điều này làm cho dãy số **xác định xuyên suốt các hiện thực** — cùng một
seed cho ra cùng một dãy int và float trên cả hai backend. Cực kỳ quan
trọng cho kiểm thử vi phân: các kiểm thử dùng `rand_seed` + `rand_int` /
`rand_float` cho đầu ra giống hệt nhau trên cả hai backend.

### 17.2. Mệnh đề `uses` — capability được khai báo

Ngữ pháp (bản phát hành Stage 9):
```
fndef := "fn" ... ("uses" effect ("," effect)*)? block
effect := "IO" | "Fs" | "Clock" | "Args" | "Exit"
        | "Net" | "Rand" | "Proc"
```

- `uses IO` — **alias bao trùm**: tại thời điểm parse, mở rộng thành toàn bộ
  họ IO `{IO, Fs, Clock, Args, Exit}`. Tương thích ngược với mọi mã
  v0.3/v0.4. **KHÔNG bao gồm Net, Rand, hay Proc** — hãy khai báo chúng
  tường minh nếu hàm của bạn dùng các builtin net/rng/tiến trình con.
- `uses Fs` — chỉ capability hệ thống tệp.
- `uses Fs, Clock` — hệ thống tệp và đồng hồ.
- `uses Net` — capability mạng (net_lookup).
- `uses Rand` — capability số ngẫu nhiên (rand_int, rand_float, rand_seed).
- `uses Proc` — capability tiến trình con (proc_exec).
- `uses IO, Net` — họ IO bao trùm + mạng.
- `uses Bogus` — lỗi parse: "unknown effect 'Bogus'; known effects: IO, Fs,
  Clock, Args, Exit, Net, Rand, Proc".
- Không có mệnh đề `uses` — tập khai báo rỗng (default-deny: hàm thuần
  khiết).

**Sink taint trong số các builtin mới:** `net_lookup` và `proc_exec` là các
sink taint (truyền host tainted mở đường cho DNS rebinding; truyền lệnh
tainted mở đường cho shell injection). Bộ kiểm tra từ chối các giá trị
tainted tại những vị trí đối số đó, giống như nó làm với `print`,
`write_file`, v.v.

### 17.3. Ngữ nghĩa Capability — tập khai báo ⊇ tập đã tính

Hiệu ứng đã khai báo của một hàm CHÍNH là capability của nó. Trình biên dịch
tính, cho mỗi hàm, TẬP hiệu ứng mà thân hàm yêu cầu một cách bắc cầu (hợp
của hiệu ứng các builtin và các tập hiệu ứng đã tính của các callee, lặp
tới điểm bất động). Kiểm tra capability là một phép thử tập con:

```
declared_effects(function) ⊇ computed_effects(function)
```

Nếu `computed - declared` khác rỗng, trình biên dịch báo hiệu ứng còn
thiếu, callee/builtin vi phạm, và tên hàm.

### 17.4. Default-deny — `main` là nơi giữ capability gốc

Một hàm không có mệnh đề `uses` có tập khai báo rỗng. Nó không thể gọi bất
kỳ builtin nào có hiệu ứng, và không thể gọi bắc cầu hàm nào có tập hiệu
ứng đã tính khác rỗng. Đây là **default-deny**: thuần khiết là mặc định,
capability phải được yêu cầu tường minh.

`main` là nơi giữ capability gốc — nó có thể khai báo bất kỳ hiệu ứng nào.
Hàm thư viện có thể hạn chế hơn: một thư viện chỉ cần đọc tệp có thể khai
báo `uses Fs` và được đảm bảo tĩnh rằng không bao giờ đụng tới đồng hồ,
không bao giờ đọc tham số dòng lệnh, không bao giờ in ra console.

### 17.5. Ví dụ — lan truyền capability bắc cầu

```hls
# Library function: filesystem capability only.
fn load_config(path: str) -> str uses Fs {
    return read_file(path)
}

# Library function: filesystem + clock capabilities.
fn save_with_ts(path: str, content: str) -> void uses Fs, Clock {
    let t: int = clock_ms()
    write_file(path, content + " @ " + t.to_str())
}

# Application code: IO blanket grants all five effects.
fn main() -> int uses IO {
    let cfg: str = load_config("/etc/app.conf")
    save_with_ts("/var/log/app.log", "started")
    println("loaded " + cfg.len().to_str() + " bytes")
    return 0
}
```

Nếu `load_config` vô tình gọi `println`, trình biên dịch sẽ báo:

```
function 'load_config' calls 'println' which requires effect 'IO'
not declared (declared: Fs; missing: IO)
```

### 17.6. Ghi chú hiện thực hóa

- Điểm bất động đơn điệu và bị chặn (vũ trụ hiệu ứng 5 phần tử). Thứ tự lặp
  là tất định cả ở Stage-0 (thứ tự `dict` của Python) lẫn trình biên dịch
  self-hosted (danh sách `ctx.fn_order`), nên kiểm thử điểm bất động của
  bootstrap (Stage 5) được bảo toàn.
- Codegen C không bị ảnh hưởng — các mệnh đề `uses` thuần là chú thích thời
  điểm biên dịch; không có mã theo dõi hiệu ứng runtime nào được phát ra.
- Mã v0.3/v0.4 hiện có dùng `uses IO` vẫn biên dịch mà không thay đổi
  (phép mở rộng tại thời điểm parse sang họ IO là minh bạch).

### 17.7. Trạng thái của bản phát hành Stage 9

Bản phát hành Stage 9 gỡ bỏ hai hạn chế còn lại của Stage 9-beta:

| Hạn chế ban đầu | Trạng thái trong v0.20.0-alpha |
|---------------------|--------------------------|
| `Net`, `Rand`, `Proc` được dự trữ nhưng chưa có builtin | **HOÀN TẤT** — năm builtin mới (net_lookup, rand_int, rand_float, rand_seed, proc_exec) kích hoạt cả ba hiệu ứng |
| Token capability chưa phải giá trị hạng nhất (không thể truyền làm đối số, lưu trong struct) | HOÃN — hệ thống capability tiếp tục dùng hiệu ứng khai báo ngầm định. Token capability hạng nhất bị hoãn sang một giai đoạn tương lai. |
| Phân loại hiệu ứng theo builtin là cố định (không có hiệu ứng do người dùng định nghĩa) | HOÃN — hiệu ứng do người dùng định nghĩa bị hoãn sang một giai đoạn tương lai. |

**Tiêu chí nghiệm thu (Stage 9):** Một chương trình không khai báo `uses
Net` KHÔNG THỂ gọi `net_lookup` kể cả qua 5 tầng hàm — lỗi biên dịch chỉ ra
chính xác chuỗi lời gọi. Tương tự với `uses Rand` / `rand_int` và `uses
Proc` / `proc_exec`. Điều này được thực thi bởi cùng cơ chế điểm bất động +
phép thử tập con đứng sau cả năm hiệu ứng của họ IO.

Hai mục tiêu ban đầu của Stage 9-beta — cờ `hlc --audit` và từ khóa `pure`
tường minh — **đã phát hành trong v0.6.0-alpha**. Xem §18 bên dưới.

---

## 18. Thuần khiết tường minh (từ khóa `pure`) và chế độ audit

Stage 9-beta phát hành hai tính năng trên nền hệ thống hiệu ứng Stage
9-alpha:

### 18.1. Từ khóa `pure`

Một hàm được khai báo `fn f(...) pure` là **thuần khiết tường minh**:
- Nó PHẢI không có mệnh đề `uses`. `pure` và `uses` loại trừ lẫn nhau tại
  thời điểm parse (parser từ chối `fn f(...) pure uses IO` với một lỗi rõ
  ràng).
- Bộ kiểm tra xác minh rằng tập hiệu ứng đã tính của nó rỗng. Nếu callee
  bắc cầu nào có hiệu ứng, bộ kiểm tra báo cạnh vi phạm kèm một witness,
  ví dụ:
  ```
  function 'helper' is declared 'pure' but transitively uses effects
  IO (declared pure but callee chain is not pure)
  ```

Trước đây tính thuần khiết là ngầm định (hàm không có `uses` là thuần
khiết); `pure` làm nó tường minh và tự mô tả. Trường `is_pure` được lưu
trên `FnInfo` trong `hlc.hls` (đổi tên từ `pure` vì `pure` giờ là từ khóa và
không thể làm tên trường của struct literal).

### 18.2. Cờ `--audit`

`hlc --audit <file.hls>` và `bin/hlboot --audit <file.hls>` in cây
capability / hiệu ứng đầy đủ của mọi hàm trong chương trình:

- Hiệu ứng đã khai báo (hoặc `pure`) của từng hàm.
- Hiệu ứng đã tính (kết quả điểm bất động) của từng hàm.
- Trạng thái OK/VIOLATION của từng hàm.
- Số đếm tổng kết (bao nhiêu hàm khai báo pure / có hiệu ứng).
- Bảng hiệu ứng đang hoạt động so với dự trữ.
- Lời nhắc về phép mở rộng alias bao trùm `uses IO`.

Hữu ích cho rà soát bảo mật và kiểm toán chuỗi cung ứng.

### 18.3. Báo cáo effect dự trữ

`--audit` cũng hiển thị bảng hiệu ứng dự trữ (`Net`, `Rand`, `Proc`): chúng
được parser nhận diện nhưng sẽ lỗi nếu dùng trong mệnh đề `uses`. Chúng sẽ
được kích hoạt ở một giai đoạn sau, nhưng cho tới lúc đó trình biên dịch từ
chối mọi chương trình cố dùng chúng.

---

## 19. Theo dõi Taint

Stage 10 phát hành một hệ thống **theo dõi taint tĩnh** ngăn chặn các lỗ hổng
do đầu vào gây ra (injection, XSS, path traversal) ngay ở cấp kiểu. Stage
10-alpha (v0.7.0-alpha) giới thiệu kiểu `tainted[T]` và ba builtin taint.
Stage 10-beta (v0.8.0-alpha) mở rộng mô hình với nguồn taint thứ hai
(`read_file_tainted`), báo cáo luồng taint mở rộng của `--audit`, và các hàm
trợ giúp truy vấn thuần khiết mới trong `std.taint` (`taint_check_byte_at`,
`taint_concat`, `taint_concat_clean`).

### 19.1. Kiểu `tainted[T]`

`tainted[T]` là một kiểu generic dựng sẵn (cạnh `list[T]`, `map[str, T]`).
Ở mức runtime C, `tainted[T]` được biểu diễn giống hệt `T` — taint là **thuộc
tính thời điểm biên dịch duy nhất** ở backend native. Trình thông dịch
Stage-0 dùng một dict wrapper runtime `{"tainted": True, "value": <T>}` để
cung cấp phòng thủ nhiều lớp (như vậy một lỗi của bộ kiểm tra sẽ không lặng
lẽ để dữ liệu tainted tới sink ở chế độ thông dịch). Việc thực thi taint tại
runtime ở backend native (phòng thủ nhiều lớp) bị hoãn sang một bản phát
hành con sau của Stage 10.

Bộ kiểm tra từ chối việc truyền một giá trị `tainted[T]` cho bất kỳ sink nào
trong số: `print`, `println`, `read_file`, `read_file_tainted`,
`write_file` (cả đối số đường dẫn lẫn đối số nội dung), `file_exists`,
`exit`.

### 19.2. Các builtin Taint

Bốn builtin taint (tất cả thuần khiết trừ `tainted_args` và
`read_file_tainted`):

| Builtin | Hiệu ứng | Kiểu | Stage |
|---------|--------|------|-------|
| `tainted_args()` | `Args` | `list[tainted[str]]` | 10-alpha |
| `read_file_tainted(path)` | `Fs` | `str -> tainted[str]` | 10-beta |
| `taint_mark(x)` | (không) | `T -> tainted[T]` | 10-alpha |
| `taint_unwrap(x)` | (không) | `tainted[T] -> T` | 10-alpha |

`tainted_args()` là **nguồn taint** cho đầu vào dòng lệnh — argv của mọi
chương trình đều tainted theo mặc định. `read_file_tainted(path)` là
**nguồn taint thứ hai** cho nội dung tệp — hữu ích khi tệp không đáng tin
(ví dụ tệp người dùng tải lên, cấu hình tải về). `taint_unwrap` là cửa thoát
tường minh kiểu "tôi chấp nhận rủi ro"; thông thường người dùng nên dùng
một sanitizer thay thế.

### 19.3. Sanitizer (`std.sanitize`)

Thư viện chuẩn cung cấp sáu sanitizer trong `std/sanitize.hls`. Mỗi
sanitizer nhận một `tainted[str]` và trả về một `str` sạch:

| Sanitizer | Hành vi |
|-----------|-----------|
| `sanitize_html(t)` | thoát `< > & " ' /` để hiển thị thân HTML an toàn |
| `sanitize_html_attr(t)` | thoát cho một giá trị thuộc tính HTML |
| `sanitize_path(t)` | từ chối rỗng / NUL / tuyệt đối / các đoạn `..` |
| `sanitize_sql_identifier(t)` | chỉ `[A-Za-z_][A-Za-z0-9_]*`; nếu không thì panic |
| `sanitize_sql_string(t)` | nhân đôi `'` và `\` cho string literal SQL |
| `sanitize_command(t)` | từ chối 23 ký tự metacharacter của shell (khoảng trắng, `; | & \` $ ( ) < > ! \ " ' * ? [ ] { }`) |
| `sanitize_filename(t)` | chỉ `[A-Za-z0-9._-]+`, không có dấu chấm đứng đầu |

### 19.4. Truy vấn thuần khiết trên giá trị tainted (`std.taint`)

`std/taint.hls` cung cấp các hàm trợ giúp truy vấn thuần khiết trên
`tainted[str]` mà KHÔNG tiết lộ chuỗi bên trong cho bên gọi — hữu ích khi
định tuyến theo argv mà không đưa chuỗi bên trong tới một sink:

- `taint_check_len(t) -> int` (Stage 10-alpha)
- `taint_check_is_empty(t) -> bool` (Stage 10-alpha)
- `taint_check_starts_with(t, prefix) -> bool` (Stage 10-alpha)
- `taint_check_ends_with(t, suffix) -> bool` (Stage 10-alpha)
- `taint_check_equals(t, literal) -> bool` (Stage 10-alpha)
- `taint_check_contains(t, sub) -> bool` (Stage 10-alpha)
- `taint_slice(t, start, end) -> tainted[str]` — kết quả của slice VẪN
  tainted (một lát của các byte do kẻ tấn công kiểm soát vẫn do kẻ tấn
  công kiểm soát). (Stage 10-alpha)
- `taint_check_byte_at(t, i) -> int` — truy vấn byte-tại-vị-trí thuần
  khiết. Trả về một int (không phải một vector taint cho sink nào). (Stage
  10-beta)
- `taint_concat(t1, t2) -> tainted[str]` — nối hai chuỗi tainted; kết quả
  VẪN tainted. (Stage 10-beta)
- `taint_concat_clean(t, clean) -> tainted[str]` — nối một chuỗi tainted
  với một literal sạch; kết quả VẪN tainted. (Stage 10-beta)

### 19.5. Audit luồng Taint

Cờ `--audit` giờ báo cáo luồng taint của chương trình bên cạnh cây hiệu ứng
theo từng hàm (Stage 9-beta). Cụ thể, nó liệt kê:

- Các hàm gọi từng nguồn taint: `tainted_args`, `read_file_tainted`.
- (Dự kiến: các hàm gọi từng sink taint: `print`, `println`, `read_file`,
  `write_file`, `file_exists`, `exit`.)
- (Dự kiến: các hàm gọi lệnh gỡ taint tường minh: `taint_unwrap`, từng hàm
  `std.sanitize.*`.)

Điều này hữu ích cho rà soát bảo mật và kiểm toán chuỗi cung ứng — chỉ một
cái nhìn, người kiểm toán thấy được hàm nào xử lý đầu vào do kẻ tấn công
kiểm soát và hàm nào chạm tới sink.

### 19.6. Những gì Stage 10 vẫn chưa làm

- Chế độ biên dịch sandbox (chương trình chỉ chạy trong một thư mục / tập
  socket được cấp) — bản phát hành con sau của Stage 10.
- Nhãn taint hạng nhất (ví dụ `tainted[str, Html]` với `tainted[str, Sql]`
  để giá trị tainted HTML không thể dùng trong SQL kể cả sau
  `sanitize_html`) — công việc tương lai của Stage 10.
- Cờ taint runtime ở backend native (phòng thủ nhiều lớp) — công việc
  tương lai của Stage 10. Trình thông dịch Stage-0 đã có điều này qua dict
  wrapper của nó.
- Nguồn taint ngoài argv và nội dung tệp (ví dụ `read_line` nếu được thêm,
  thân yêu cầu HTTP nếu được thêm) — hiện chỉ argv và read_file_tainted
  là nguồn taint.

## 20. HLIR — Biểu diễn trung gian của Halis

IR mức trung được dựng từ AST (sau kiểm tra kiểu) và được đưa vào một
pipeline tối ưu hóa. Nó là một dạng SSA *nhẹ*: HLS đã cấm shadowing và biến
chưa khởi tạo, nên mọi binding có đúng một điểm định nghĩa ở mức mã nguồn —
IR được thừa hưởng "SSA ngầm" miễn phí.

### 20.1. Cấu trúc IR

- `Instr` — một lệnh đơn với `dest` (tên SSA hoặc None), `op`, `args` (các
  toán hạng), `line`, `attrs`.
- `Block` — một dãy `Instr` tuyến tính kết thúc bằng một terminator (rẽ
  nhánh / nhảy / return / panic).
- `HLIRFunction` — tham số, kiểu trả về, hiệu ứng, các block.
- `HLIRModule` — các hàm.

### 20.2. Opcode

`const`, `binop`, `unop`, `call`, `method`, `builtin`, `load`, `store`,
`list_new`, `list_get`, `list_set`, `list_len`, `map_new`, `map_get`,
`map_set`, `struct_new`, `struct_get`, `struct_set`, `branch`, `jump`,
`return`, `panic`, `match`, `qmark`.

### 20.3. Pipeline tối ưu hóa

1. `constant_fold` — gấp số học literal và nối chuỗi. Theo dõi các hằng
   được lan truyền qua `OP_LOAD` (phép lowering `let` của IR). Tôn trọng
   các thay đổi của `OP_STORE`.
2. `copy_propagate` — thay các chỗ dùng `%t1 = %t0` bằng `%t0`.
3. `dead_code_elim` — loại bỏ các lệnh có kết quả không bao giờ được dùng
   và không có hiệu ứng phụ.

### 20.4. Chế độ `-O fast`

Gắn chú thích cho các binop chứng minh được là an toàn (ví dụ `a + 0`,
`a * 0`) bằng `attrs["safe_overflow"] = True` để codegen có thể bỏ qua
kiểm tra tràn số mức C. Ngày nay codegen bỏ qua chú thích này; việc tiêu
thụ nó là mục tiêu phát hành của Stage 11.

### 20.5. Các cờ CLI

- `bin/hlboot --emit ir FILE.hls` — in HLIR của mọi hàm (tools/hlemit.hls,
  bộ in chạy trên chính front-end của trình biên dịch).
- `hlc --opt-stats FILE.hls` — chạy bộ tối ưu, in thống kê theo từng pass
  (self-hosted: chính pipeline của trình biên dịch).

## 21. Backend văn bản LLVM IR

Một backend riêng phát văn bản LLVM IR (`.ll`) từ một chương trình HLS đã
được kiểm tra. IR có thể được lắp ráp bằng `llc` hoặc `clang` (khi có sẵn)
thành một tệp nhị phân native. Backend C vẫn là đường codegen chính;
backend LLVM là một hạ tầng song song.

### 21.1. Ánh xạ kiểu

| Kiểu HLS | Kiểu LLVM |
|----------|-----------|
| `int` | `i64` |
| `float` | `double` |
| `bool` | `i1` |
| `str` | `ptr` (con trỏ tới `%hl_str`) |
| `void` | `void` |
| `list[T]`, `map[str,T]`, `struct`, `enum`, `tainted[T]` | `ptr` (opaque) |

### 21.2. Số học

Số học nguyên dùng `llvm.sadd/ssub/smul.with.overflow.i64` với các nhánh
tràn số tường minh tới `hl_die`. Chia cho không được kiểm tra trước
`sdiv`/`srem`. Số học thực dùng `fadd`/`fsub`/`fmul`/`fdiv`/`frem` (không
cần kiểm tra tràn).

### 21.3. Các cờ CLI

- `bin/hlboot --emit llvm FILE.hls` — in LLVM IR của chương trình.
- `bin/hlboot --emit lto FILE.hls` — in LLVM IR LTO (DCE) cho toàn chương
  trình; dòng báo cáo giữ/bỏ được ghi ra stderr.
- `--target TRIPLE` — đặt target triple của LLVM (ví dụ `aarch64-linux`).

### 21.4. Hạn chế

- Phân phối phương thức đầy đủ (hiện các lời gọi phương thức được phát
  thành các lời gọi opaque tới `hl_method_<name>`).
- Lowering đầy đủ struct/enum/list/map với truy cập trường có kiểu.
- Lowering biểu thức match (hiện `match` rơi về một phân phối tại runtime).
- Stack probe cho đệ quy sâu.
- PGO (tối ưu hóa dẫn hướng bằng profile).
- Xác minh văn bản IR được lắp ráp đúng qua `llc`/`clang`.
- Bootstrap sạch ba lần: HLS→LLVM→native→tự biên dịch.

## 22. Trình quản lý gói `hls-pkg`

Một CLI quản lý gói đánh địa chỉ theo nội dung với chu trình đầy đủ
manifest → lockfile → audit → build. Phụ thuộc được xác minh bằng SHA-256
của nội dung tệp sau phân giải, và bề mặt `effects.allowed` đã khai báo
của gói được thực thi: nếu hiệu ứng đã tính của bất kỳ phụ thuộc nào
không nằm trong tập được phép, lock thất bại.

### 22.1. Các lệnh

- `hls-pkg init NAME` — tạo bộ khung gói mới.
- `hls-pkg add NAME GIT PATH [--tag T | --branch B] [--version REQ]` —
  thêm một phụ thuộc git; `--version` ghi lại một yêu cầu semver (Stage
  131, v0.149.0-alpha), được kiểm tra ngữ pháp trước khi vào manifest.
- `hls-pkg lock` — phân giải phụ thuộc, tính SHA-256, ghi `hls-pkg.lock`;
  trước hết xác nhận mọi phiên bản và yêu cầu, và từ chối một ref được
  ghim không thỏa mãn yêu cầu của nó.
- `hls-pkg audit` — in báo cáo hiệu ứng tổng của cây phụ thuộc.
- `hls-pkg verify` — xác minh các băm SHA-256 của lockfile vẫn khớp, các
  yêu cầu đã ghi vẫn còn đúng, và manifest chưa trôi kể từ lúc lock.
- `hls-pkg build [--entry main.hls]` — biên dịch gói (phiên bản và yêu cầu
  được xác nhận trước).
- `hls-pkg semver check|cmp|bump|sat` — các định luật semver dưới dạng một
  CLI (Stage 131). `check VERSION` thoát 0 nếu hợp lệ / 1 nếu không hợp lệ
  (mệnh đề sai được nêu tên); `cmp A B` in -1/0/1 theo thứ tự ưu tiên của
  đặc tả §11 (bỏ qua build metadata); `bump major|minor|patch VERSION` in
  phiên bản đã tăng (bỏ pre-release và build); `sat VERSION REQ` thoát 0
  nếu thỏa mãn / 1 nếu không / 2 nếu sai dạng.

### 22.2. Định dạng manifest (`hls-pkg.toml`)

```toml
[package]
name = "mylib"
version = "0.1.0"

[dependencies]
std.str = { git = "https://github.com/.../halis-lang.git", path = "std/str.hls" }
mymath  = { git = "https://github.com/foo/bar.git", path = "src/math.hls",
            tag = "v1.4.0", version = "^1.4" }

[effects]
allowed = []   # empty = pure library
```

`[package].version` phải là một phiên bản ngữ nghĩa hợp lệ
(`MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]`, semver 2.0.0 — không có số 0
đứng đầu trong phần lõi hay trong các định danh pre-release dạng số).
`lock`, `build` và `publish` từ chối một manifest mà phiên bản của chính nó
không parse được; `publish` còn yêu cầu bắt buộc phải có (không có
fallback lặng lẽ).

Trường `version` của một phụ thuộc là một YÊU CẦU (Stage 131). Phương ngữ:
dấu mũ `^1.2.3` (>=1.2.3 <2.0.0; thành phần khác 0 đầu tiên bị ghim:
`^0.2.3` -> <0.3.0, `^0.0.3` -> <0.0.4), dấu ngã `~1.2.3` (>=1.2.3
<1.3.0), các toán tử so sánh `>= > <= < =` (bắt buộc một cận ĐẦY ĐỦ — một
cận bộ phận sau toán tử so sánh bị từ chối kèm tên), ký tự đại diện `*`,
`1.x`, `1.2.*`, các dạng bộ phận trần (`1.2` nghĩa là >=1.2.0 <1.3.0),
khoảng gạch nối `1.2.3 - 2.0` (>=1.2.3 <2.1.0), và các phép hội tách bằng
khoảng trắng/dấu phẩy. Các lựa chọn thay thế `||` bị từ chối. Một phiên bản
pre-release chỉ thỏa mãn một yêu cầu khi có một toán tử so sánh nào đó
mang thẻ pre-release trên cùng bộ ba (major, minor, patch) — `^1.2.3`
không bao giờ khớp `1.3.0-beta`, và `*` không khớp bất kỳ gì pre-release.

`lock` thực thi yêu cầu đối với ref được ghim: một thẻ semver trực tiếp
(một dấu `v` đứng đầu tùy chọn sẽ bị lược bỏ), một ref di động
(branch/main/path) qua phiên bản manifest của chính phụ thuộc. Một yêu cầu
không thể kiểm tra được (thẻ không-semver, nhánh không manifest) là một sự
từ chối, không phải cảnh báo.

`publish` thực thi định luật bất biến: một name@version đã có trong
transparency log với nội dung KHÁC sẽ bị từ chối (semver đòi hỏi tăng
phiên bản, không phải viết lại); nội dung giống hệt được phát hành lại
như một no-op (không có dòng ledger thứ hai; thao tác vẫn được ghi trong
audit log). Build metadata không thay đổi danh tính — 1.2.3+a và 1.2.3+b là
một phiên bản.

### 22.3. Định dạng lockfile (`hls-pkg.lock`, JSON)

Ghi lại cho từng gói: `name`, `source`, `version` (thẻ / nhánh sau phân
giải), `requirement` (yêu cầu semver đã ghi, khi phụ thuộc khai báo một
yêu cầu), `sha256`, `effects`, `transitive_effects`, `resolved_path`.

`hls-pkg verify` kiểm tra lại định luật yêu cầu: yêu cầu đã ghi trong
lockfile phải bằng yêu cầu hiện hành của manifest (sự trôi là một thất bại
nêu tên cả hai văn bản), và phiên bản sau phân giải vẫn phải thỏa mãn nó.

Ledger và bộ đệm clone tôn trọng các ghi đè
`HLS_PKG_TRANSPARENCY_LOG` và `HLS_PKG_CACHE` (Stage 131) — cách ly tự
chọn cho kiểm thử và CI song song; các mặc định không đổi.

## 23. Công cụ phát triển

Ba công cụ tạo nên trải nghiệm phát triển cốt lõi:

### 23.1. `hlfmt` — trình định dạng theo quan điểm riêng

- Thụt lề 4 khoảng trắng; không dùng tab.
- Một câu lệnh mỗi dòng.
- Một khoảng trắng sau dấu phẩy, sau dấu hai chấm, và quanh các toán tử nhị phân.
- **Tính lũy đẳng: chạy hai lần = chạy một lần.**
- Lệnh con: `hlfmt FILE` (in), `hlfmt -w FILE` (ghi),
  `hlfmt -c FILE` (kiểm tra), `hlfmt -d FILE` (diff).
- **Comment được bảo toàn ở mọi vị trí** (Stage 116,
  v0.135.0-alpha). Mọi comment `#` đi vào một file đều đi ra khỏi
  nó — banner ở đầu, comment phía trên khai báo, block comment
  nằm giữa, ghi chú đuôi sau các câu lệnh, comment trên các dòng
  ngoặc nhọn (`{ # note`, `} # note`), comment giữa `}` và một
  `else` theo sau, bên trong thân struct và struct literal,
  giữa các nhánh match, giữa các tham số, giữa biểu thức ở các
  dòng tiếp nối, bên trong danh sách đối số của lời gọi, và ghi
  chú đuôi tại EOF.
  - **Ký hiệu attribute không phải comment.** `#[...]` và `#![...]`
    mở một attribute (lexer phát `#` `!` `[` thành các sym token);
    bộ quét comment bỏ qua nguyên cả nhóm ngoặc — có ý thức về độ
    sâu ngoặc và về chuỗi, nên `#[doc("# not a comment")]` vẫn đứng
    — và tiếp tục quét phía sau nó, nên một comment thật đứng sau
    một attribute trên cùng một dòng (`#[cold] # why`) vẫn sống
    sót. Đọc attribute thành comment trước đây từng khiến một dòng
    attribute vừa mang token bị nhân đôi (việc định dạng không
    lũy đẳng) và nuốt mất comment đứng sau nó.
  - **Dòng chỉ chứa comment được thụt lề lại về mức thụt lề khối
    chuẩn.** Một mức thụt lề cũ của nguồn không sống sót qua một
    lượt — code cũng chẳng từng giữ mức nào. Comment ở mức
    top-level nằm ở cột 0.
  - **Comment đuôi được gắn đúng một lần, tại thời điểm rời khối**,
    sau đoạn kết xuất cuối cùng mà dòng nguồn sinh ra. Một thân
    hàm một dòng (`fn f() -> int { return 0 } # done`) đẩy ra vài
    dòng kết quả; ghi chú nằm sau dòng cuối cùng (`} # done`),
    không bao giờ nằm trên từng dòng.
  - **Quy luật bảo toàn**: số lượng comment, văn bản (UTF-8 chính
    xác từng byte), và thứ tự tương đối sống sót qua một lượt;
    `hlfmt -c` đánh dấu mọi file có comment nằm ở mức thụt lề
    không chuẩn.
- **Cấu hình nhóm: `.hlfmt.toml`** (Stage 117, v0.136.0-alpha).
  Mọi núm điều chỉnh mà trình định dạng trước đây ghi cứng nay là
  một file. Phân giải: `--config PATH` ghim một file và tắt việc
  dò tìm, `--no-config` bỏ qua việc dò tìm, nếu không thì việc dò
  bắt đầu từ thư mục của file ĐÍCH và leo lên đến gốc hệ thống
  file — `.hlfmt.toml` gần nhất thắng (một nhóm con có thể ghim
  một phong cách chặt hơn mà không phải tách file ở gốc repo;
  cwd không bao giờ được tham chiếu).
  - **Các khóa và giá trị mặc định** (mặc định bằng các hằng số
    trước Stage 117, nên nhóm không bao giờ ghi file vẫn nhận được
    kết quả giống hệt từng byte): `indent_width` — số khoảng trắng
    mỗi cấp, 1–8, mặc định 4; `indent_style` — `"space"` hoặc
    `"tab"`, mặc định `"space"`; `final_newline` — dấu xuống dòng
    cuối tại EOF, mặc định true; `max_blank_lines` — một chuỗi
    dòng trống của nguồn được thu về tối đa bấy nhiêu dòng, 0–4,
    mặc định 1; `reindent_comments` — các dòng chỉ chứa comment
    nhận mức thụt lề khối chuẩn (quy luật Stage 116), mặc định
    true; `false` phát lại nguyên văn tiền tố thô của nguồn, một
    lối thoát tối-thiểu-diff cho các cây legacy mà vẫn khứ hồi
    (tiền tố được phát lại chính xác là những gì lượt kế tiếp đọc
    được).
  - **Ngữ pháp là nghiêm ngặt**: một khóa lạ, một kiểu sai, một số
    nguyên ngoài khoảng, một lựa chọn ngoài danh sách, một khóa
    trùng, bất kỳ bảng nào khác bảng `[hlfmt]` tùy chọn, một giá
    trị thiếu, một chuỗi chưa kết thúc, hay một escape không hợp
    lệ đều là lỗi cứng (exit 2) nêu tên file và dòng. Một config
    được phân giải trước khi đích được đọc, nên một config bị từ
    chối không bao giờ chạm vào file. Comment `#` nội dòng sau giá
    trị, dòng trống, và comment đầu file đều được chấp nhận.
  - **Quy luật điểm cố định**: một cấu hình cho trước định dạng
    thành một điểm cố định dưới chính nó — chạy hai lần với cùng
    config, lượt thứ hai không thay đổi gì. Một file config rỗng
    giống hệt từng byte với việc hoàn toàn không có config.
    `--print-config FILE` in các giá trị đã phân giải (kèm nguồn
    của chúng) dạng TOML, để gỡ lỗi CI.

### 23.2. `hllint` — trình linter các quy tắc an toàn

10 quy tắc: `L001` unused-binding, `L002` unused-function,
`L003` unused-struct-field, `L004` ignored-result,
`L005` explicit-unwrap, `L006` unnecessary-effects,
`L007` dead-code-after-return, `L008` long-function,
`L009` shadowing, `L010` empty-impl.

Lệnh con: `hllint FILE`, `hllint --strict FILE`,
`hllint --rule L001 FILE`, `hllint --list`.

- **Chế độ autofix** (Stage 118, v0.137.0-alpha). Tám trong số các
  quy tắc có một cách sửa mang tính cơ học, bảo toàn ngữ nghĩa;
  `hllint --fix FILE` áp dụng chúng và ghi file,
  `hllint --diff FILE` in các thay đổi sẽ áp dụng dưới dạng một
  unified diff và không ghi gì (exit 1 khi còn sửa đổi treo, 0 khi
  đã sạch — quy ước `git diff --exit-code`, dành cho CI). Hai cờ
  loại trừ lẫn nhau.
  - **Tập quy tắc sửa được, và cách sửa là gì**: `L001` đổi tên
    binding theo quy ước gạch dưới (`let x` → `let _x`) — một lần
    đổi tên trong phạm vi, viết lại phần khai báo VÀ mọi lần xuất
    hiện nhất quán bên trong hàm bao quanh (lượt đọc, đích gán như
    `y = exit(1)`, các binding payload của pattern), nên một điểm
    mù trong bộ thu thập tham chiếu không thể biến bản sửa thành
    một chỗ hỏng; biểu thức giá trị không bị chạm tới, kể cả hiệu
    ứng phụ. `L002` đổi tên định nghĩa của một hàm không dùng
    (`fn f` → `fn _f` — hàm không dùng không có điểm gọi). `L004`
    bọc câu lệnh trong một lược bỏ có kiểu: `parse_it("hi")`
    trở thành `let _ignored: T = parse_it("hi")`, với `T` là chính
    văn bản kiểu-kết-quả của bộ kiểm tra và cái tên là duy nhất
    mỗi lần chạy (`_ignored`, `_ignored2`, ... — hai tên giống
    nhau trong một hàm sẽ là shadowing). `L006` xóa nguyên cả mệnh
    đề `uses ...` (nó chỉ kích hoạt khi tập hiệu ứng đã tính là
    rỗng, nên mệnh đề chắc chắn là phần thừa chết). `L007` xóa
    đoạn không-tới, tính đến dấu ngoặc đóng của khối bao quanh
    (các khối lồng nhau, chuỗi và comment bên trong đoạn mã chết
    đi theo nó; dấu ngoặc sống sót mà không dính theo mức thụt lề
    cũ). `L010` xóa khối impl rỗng. `L011`/`L012` xóa dòng
    attribute `#[inline(always)]` / `#[tail_call]`; một attribute
    anh em trên cùng dòng vẫn sống sót.
  - **Những gì không bao giờ tự sửa, và tại sao**: `L003` (xóa một
    trường phá hỏng constructor và bố cục), `L005` (chọn cách xử
    lý lỗi là một quyết định thiết kế), `L008` (tái cấu trúc một
    hàm dài là một quyết định thiết kế), `L009` (không bao giờ
    kích hoạt). Khai báo extern không bao giờ bị đổi tên (cái tên
    là ký hiệu C) và mệnh đề `uses` của chúng là một phần hợp đồng
    FFI mà parser đòi hỏi; các hàm handler/section không bao giờ
    bị đổi tên (chúng được gọi từ bên ngoài đồ thị gọi). Một vị trí
    định nghĩa mơ hồ — ví dụ hai `fn save` trong các impl khác
    nhau — bị bỏ qua kèm lý do, không bao giờ đoán mò.
  - **Giao thức sửa là bi quan**: mọi bản sửa được lập kế hoạch như
    một phép xóa/chèn/thay thế trên một khoảng byte, định vị qua
    luồng token (offset của từng token được xác minh là khứ hồi
    với các byte nguồn), áp dụng lên một bản sao, và chỉ được giữ
    nếu bản sao parse được, ít nhất một cảnh báo được giải quyết,
    không quy tắc nào không-sửa-được lại thêm cảnh báo, và tổng số
    không tăng. Trên hết, cả crate (file cùng mọi import bắc cầu,
    qua phần hợp nhất của boot loader) phải nạp lại và kiểm tra
    lại không tệ hơn trước — một lỗi khác của bộ kiểm tra là một
    chỗ hỏng mới và lùi cả vòng lại; cùng một lỗi là lỗi có sẵn và
    được giữ nguyên; một file trước đây hỏng mà giờ kiểm tra sạch
    là trường hợp cứu của L007. Một vòng bị lùi lại để file giống
    hệt từng byte và báo cáo
    `not auto-fixed [RULE] line N: reason`.
  - **Quy luật điểm cố định**: `--fix` lặp (tối đa 8 vòng) cho đến
    khi không còn cảnh báo nào sửa được — việc xóa mã chết có thể
    bỏ rơi một hàm, và việc đổi tên của nó là việc của vòng kế tiếp
    — nên một lần chạy để file sạch mức cao nhất mà các quy tắc
    sửa được có thể đạt. Chạy `--fix` lần thứ hai trên một file đã
    sửa không thay đổi gì.
  - **Thay đổi quy ước** (thay đổi hành vi duy nhất nhìn thấy
    được ở mức quy tắc): `L002` không còn đánh dấu các hàm có tên
    ngắn bắt đầu bằng `_` — cùng quy ước "cố tình không dùng" mà
    `L001` đã tôn trọng cho binding, và đúng trạng thái cuối được
    chấp nhận của chính bản sửa L002.

### 23.3. `hls-lsp` — máy chủ ngôn ngữ

Máy chủ LSP tối thiểu trên JSON-RPC stdio:
- `initialize` / `shutdown` / `exit`.
- `textDocument/didOpen` / `didChange` / `didClose`.
- `textDocument/hover` — hiển thị kiểu được suy diễn của một identifier.
- `textDocument/definition` — tìm định nghĩa hàm/struct/enum; phân giải
  qua chính các quy tắc import mà boot.py thi hành, mở rộng thêm các
  lớp gói (hls-pkg.lock `resolved_path`, `.hls-pkg-deps/`,
  `HLS_PKG_DEPS`) — go-to-definition xuyên gói.
- `textDocument/completion` — gợi ý hoàn thành từ khóa + identifier.
- `textDocument/inlayHint` (Stage 114) — tên tham số tại các điểm gọi
  và kiểu trên các binding payload của nhánh match. Chữ ký được phân
  giải theo đúng thứ tự riêng của bộ kiểm tra (builtin được tuyển chọn,
  rồi chương trình cục bộ, rồi các file mà tài liệu import); một hint
  chỉ được phát khi số đối số khớp chính xác số tham số và bên được gọi
  là không mơ hồ — một hint sai còn tệ hơn không hint. Các binding match
  hiển thị kiểu payload đã được bộ kiểm tra khởi tạo khi bộ kiểm tra đã
  chạy, thu về payload thô của variant nếu không.
- `textDocument/codeAction` (Stage 115) — các hành động tái cấu trúc,
  mỗi hành động được giao dưới dạng một WorkspaceEdit mà bộ kiểm tra
  đã chấp nhận: `refactor.inline` ghép phần khởi tạo của một binding
  `let` vào các chỗ dùng nó (bọc ngoặc khi nó dài hơn một token) và
  xóa binding cùng dòng của nó và các attribute `#[stack]`/`#[boxed]`
  của nó, từ chối binding bị gán lại, phép gán được viết qua một lượt
  dùng, phần khởi tạo nêu tên một biến cục bộ đã bị gán lại, và phần
  khởi tạo chứa lời gọi có hai lượt dùng trở lên; `refactor.extract`
  ràng buộc vùng chọn (hoặc identifier — hoặc toàn bộ lời gọi — dưới
  con trỏ) với một tên mới đặt trước câu lệnh, kiểu của nó được quyết
  định bằng dò thử — bản chỉnh sửa hoàn thành được kiểm tra với mọi
  kiểu ứng viên và chỉ được giao khi CHÍNH XÁC MỘT ứng viên sống sót
  (một vùng chọn `panic(...)` vượt qua tất cả và không nhận được cái
  nào). Vùng chọn bên trong đích gán, bên trong các nhánh match, hay
  phủ hai câu lệnh bị từ chối.
- `textDocument/rename` (Stage 115) — có ý thức về phạm vi. Một biến cục
  bộ (let, tham số, biến for, binding payload của match) đổi tên đúng
  các lần xuất hiện mà khai báo của nó ràng buộc, bên trong hàm của nó;
  một trường đổi tên các khai báo, các lượt truy cập `.name` và các
  khóa struct-literal; một phương thức đổi tên các khai báo impl và
  các điểm gọi của nó; một tên vừa là trường vừa là phương thức bị từ
  chối; mọi ký hiệu khác giữ nguyên hợp đồng văn bản xuyên tài liệu.
  Một lần đổi tên mà sẽ không kiểm tra được thì bị từ chối, không bao
  giờ được giao.
- `textDocument/publishDiagnostics` — chạy bộ kiểm tra, công bố các lỗi.
- Chế độ một lần `--check FILE` in chẩn đoán ra stdout.

### 23.4. `hltest` — kiểm thử snapshot

`assert_snapshot!` của lộ trình: HLS không có cú pháp macro, nên khẳng
định là hàm stdlib `std.test.assert_snapshot(name, value)` (cả hai đều
`str`, `uses IO`). Bài kiểm kết xuất một giá trị đúng một lần, một cách
tất định, và chính RUNNER thực hiện việc so sánh — khẳng định ghi ra
stdout một bản ghi có khung theo chiều dài, hltest phân tích các bản ghi
ra khỏi stdout đã bắt của bài kiểm, và mỗi bản ghi được so với kho
snapshot của file.

- **Giao thức truyền.** Một bản ghi là `__SNAP__ <name> <byte-len>\n<value bytes>\n` — một dòng marker, rồi chính xác `byte-len` byte
  giá trị, rồi một dấu xuống dòng phân tách khung. Giá trị được đặt
  tiền tố chiều dài, nên mọi nội dung đều an toàn bên trong một giá
  trị (kể cả các dòng giống marker nhúng vào); parser quét tìm tiền tố
  ở bất kỳ đâu NGOÀI các giá trị đã tiêu thụ, nên một marker dính vào
  giữa dòng do nhiễu `print()` phía trước vẫn parse được — bản ghi
  không bao giờ bị mất âm thầm — và một `__SNAP__ ` lạc trong đầu ra
  chẩn đoán thất bại ầm ĩ như một lỗi giao thức, cùng kỷ luật
  tiền-tố-dành-riêng như `__HLTEST_SKIP__:`. Tên dài 1..96 byte của
  `[A-Za-z0-9_.:-]` (không khoảng trắng hay xuống dòng: header phân tách
  bằng khoảng trắng). Một tên trùng trong một bài kiểm làm bài kiểm
  thất bại — hai bản ghi tranh nhau một ô kho là phi tất định, không
  phải dữ liệu.
- **Kho lưu.** `__snapshots__/<stem>.snap` nằm cạnh file kiểm thử (một
  kho mỗi file — pool tiến trình không bao giờ tranh nhau một kho).
  Hai dòng header cố định (một dòng magic v1 và ghi chú của trình sinh;
  không đường dẫn, nên file độc lập vị trí và giống hệt từng byte
  giữa các máy và các bản clone), rồi các bản ghi
  `@@@ <test> <name> <len>\n<value>\n` sắp theo (test, name): kho là
  một hàm ổn-định-theo-byte của tập bản ghi, nên chạy lại không làm nó
  xáo trộn và `git diff` chỉ hiển thị các thay đổi giá trị thật. Việc
  so sánh chính xác từng byte; không gì bị cắt gọt, mã hóa lại, hay
  chuẩn hóa. Kho là một artifact được sinh ra và thuộc quyền của công
  cụ — bất cứ thứ gì trình ghi sẽ không bao giờ sinh ra đều là hỏng,
  được báo cáo thành một kết quả tổng hợp `<snapshots>` thất bại kèm
  offset byte, và KHÔNG BAO GIỜ được tái sinh âm thầm (`git checkout`
  là phương thuốc).
- **Verify (mặc định) thất bại khi có sai lệch, kèm cách sửa trong
  thông điệp.** Một bản ghi thiếu là `new snapshot 'name' - no stored
  value (record it: run hltest --update-snapshots)`; một giá trị thay
  đổi thất bại với một unified diff theo từng dòng (lưu trữ so với nhận
  được, kèm chiều dài byte, giới hạn 60 dòng diff mỗi bản ghi) và gợi ý
  chấp nhận; một tên đã lưu mà bài kiểm không còn sinh ra là
  `obsolete`; các bản ghi cho các hàm kiểm thử hoàn toàn không có
  trong file là một thất bại `<snapshots>` cấp file nêu tên chúng.
- **`--update-snapshots` (`-u`) là đường chấp nhận.** Các giá trị mới
  và thay đổi được ghi, các giá trị lỗi thời được tỉa; các dòng pass
  mang chú thích `snapshots: +N new, ~M changed, -K pruned` và một
  dòng tóm tắt nêu tên các kho mà lần chạy chạm tới. Phần hợp nhất
  cẩn thận với những gì nó ghi đè: các bài kiểm không chạy (bị lọc
  `--grep`) hoặc chạy mà không pass GIỮ nguyên các bản ghi của chúng
  (một lần chạy hỏng không được phá dữ liệu); một bài kiểm panic hay
  thoát khác không không bao giờ ghi đầu ra một phần của nó (đóng băng
  rác còn tệ hơn thất bại). Kho bị tỉa hết bị xóa; file được ghi lại
  một cách nguyên tử (tmp + rename) và chỉ khi các byte thực sự thay
  đổi — một điểm cố định để file, mtime, và báo cáo của nó im lặng.
- **Hệ quả thiết kế của việc xây trên println/print:** khẳng định mang
  `uses IO` (một giá trị rời tiến trình là I/O theo bất kỳ cách tính
  trung thực nào, và bài kiểm gọi cũng khai báo nó); giá trị phải đi
  qua một TAINT SINK (một giá trị tainted không thể được chụp snapshot
  mà không có một quyết định sanitise / `taint_unwrap` tường minh —
  snapshot chính là nơi dữ liệu không tin cậy không được phép chảy
  âm thầm); và các byte giao thức là stdout thường, mà sự tương đương
  byte Stage-0/native của nó là một bất biến lâu dài — nên MỘT kho
  phục vụ cả hai backend, và `main` của file kiểm (đường differential)
  in chính các bản ghi mà hltest sẽ phân tích. Thay đổi bề mặt ngôn
  ngữ bằng không: không builtin mới, không chỉnh sửa bộ kiểm tra hay
  codegen — stage này là công cụ, và công cụ sở hữu định dạng.
- **Gate** (`make snapshot-acceptance`, 8 mục, 51 phép kiểm) điều khiển
  CLI thật trên fixture ok và kho đã commit của nó: các byte truyền
  chính xác, khung kho và tính tất định, diff sai khớp và đường chấp
  nhận, ma trận kho-hỏng bảy trường hợp (mỗi trường hợp bị từ chối ở
  cả hai chế độ), mới/lỗi-thời/tỉa/an toàn `--grep`, từ chối lỗi giao
  thức, cập nhật song song không lây nhiễm chéo file, mã thoát và
  JUnit, differential trình thông dịch/native cho fixture, và phép
  no-op điểm cố định.

### 23.5. `hltest` — kiểm thử tham số hóa (dựa trên bảng)

HLS không có attribute trên hàm và không có closure, nên các kiểm thử
tham số hóa của lộ trình được diễn đạt hoàn toàn bằng DỮ LIỆU cộng với
một quy ước đặt tên mà runner điều khiển. Một kiểm thử tham số hóa là
một `fn test_<name>(row: R)` cấp cao nhất nhận CHÍNH XÁC MỘT tham số;
các case của nó nằm trong một hàm đồng hành
`fn cases_<name>() -> list[std.test.TestCase[R]]` trong cùng file, trong
đó `TestCase[T] { name: str, row: T }` là một struct tổng quát trong
`std.test` (dữ liệu thuần, không builtin mới — stage vẫn là
công cụ cộng stdlib, không chỉnh sửa gì bộ kiểm tra hay codegen).

- **Một dòng, một bài kiểm.** Runner thực thi bảng, thẩm định từng dòng,
  rồi chạy bài kiểm MỖI DÒNG MỘT LẦN, mỗi dòng trong một Interp mới
  tinh với giá trị `row` của dòng là đối số duy nhất (bảng thực thi lại
  bên trong Interp đó, nên không giá trị nào bao giờ vượt ranh giới
  trạng thái tiến trình). Mỗi dòng được báo cáo thành kết quả riêng của
  nó, tên `test_<name>#<case-name>` — PASS/FAIL/SKIP riêng, thời gian
  riêng, testcase JUnit riêng, khóa kho-snapshot riêng. Một dòng hỏng tự
  mình hỏng; các dòng khác của bảng vẫn chạy.
- **Bộ bao làm cho quy ước an toàn kiểu.** Trường `name` được kiểm tra
  là `str`, trường `row` mang dữ liệu case với kiểu thật R của nó (một
  struct gồm đầu vào + đầu ra mong đợi là hình dạng mà kiểm thử bảng
  sinh ra để phục vụ; primitive và enum không payload cũng dùng được),
  và kiểu trả về đã khai báo `list[TestCase[R]]` ghim R đúng bằng kiểu
  mà bài kiểm nhận. Khi cả hai kiểu khai báo đều đọc được, runner đối
  chéo chúng một cách tĩnh — một sai khớp thất bại trước khi dòng nào
  chạy, nêu tên CẢ HAI kiểu; sự bất định khi phân tích (biến kiểu, tên
  đủ điều kiện) âm thầm bỏ qua phép kiểm, và thẩm định hình dạng lúc
  runtime là hàng rào chặn cuối.
- **Lỗi quy ước thất bại ầm ĩ, kèm cách sửa trong thông điệp**: một
  kiểm thử tham số hóa không có bảng (hàm đồng hành mong đợi được nêu
  tên), một bảng có tham số, một bài kiểm có hai tham số, một bảng
  panic hay thoát, một bảng trả về bất cứ thứ gì khác danh sách các giá
  trị TestCase (chẩn đoán nêu tên thứ nó nhận được), một tên case trùng
  (hai dòng sẽ tranh nhau một dòng báo cáo và một ô kho), một tên case
  ngoài `1..96 byte của [A-Za-z0-9_.:-]` (bộ ký tự tên-snapshot — dòng
  báo cáo của một dòng cũng là khóa kho của nó, và `#` không thể xuất
  hiện trong tên hàm HLS nên hậu tố dòng là không mơ hồ), một hàm
  `cases_*` lạc không có kiểm thử tham số hóa tương ứng (trường hợp gõ
  nhầm), và chiều ngược lại — một bảng mà bài kiểm tương ứng mất tham
  số của nó. Một bảng RỖNG là một SKIP kèm lý do, không bao giờ là một
  pass âm thầm.
- **Snapshot ghép theo từng dòng.** Các bản ghi `assert_snapshot` của
  một dòng khóa trên `(test_<name>#<case>, snapshot-name)`; ngữ pháp
  kho mở rộng cộng thêm từ `<test>` thành `<test>[#<case>]` (các kho
  ghi trước stage này vẫn xác minh không đổi). Một dòng bị bỏ khỏi
  bảng là chết: verify thất bại dưới tên cơ sở, nêu tên khóa dòng chết,
  và `-u` tỉa đúng nó. HÌNH DẠNG lỗi thời được phát hiện theo cả hai
  chiều — bản ghi thường bỏ lại sau khi một bài kiểm trở thành tham số
  hóa, và bản ghi dòng bỏ lại sau khi nó trở về thường — như các thất
  bại `<snapshots>` cấp file, được `-u` tỉa. Các dòng tồn tại nhưng
  không được chọn giữ nguyên bản ghi của chúng ở mọi nơi.
- **`--grep` hiểu về dòng**: nó khớp tên hàm cơ sở (cả bảng chạy) hoặc
  một tên dòng đầy đủ (`test_x#case`). Một hàm không khớp tên cơ sở vẫn
  có bảng của nó được thực thi — việc chọn cần vũ trụ dòng — nhưng một
  vấn đề cấp bảng trong một hàm không được chọn bị DẬP: `--grep` là
  công cụ chọn, và bảng hỏng của một hàm bị lọc không được làm hỏng
  một lần chạy có chủ đích; lần chạy đầy đủ, không lọc, báo cáo nó.
  Một grep không khớp gì là một skip `<no-tests>` kèm lý do.
- **`mark_skip` hoạt động trong dòng và (sửa tại đây) ở mọi nơi.**
  Phân loại SKIP của Stage 18 so sánh `str(exception)` với tiền tố dành
  riêng — nhưng một panic str của Stage-0 đến dưới dạng BYTE, nên
  `str()` cho ra repr `b'...'`, tiền tố không bao giờ khớp, và mọi
  `mark_skip` đều bị báo FAIL với payload dạng repr. Phân loại giờ chạy
  trên thông điệp thô (byte hoặc str), và các dòng chi tiết panic được
  giải mã để hiển thị.
- **Đường differential giữ được sự trung thực**: `TestCase[T]` là dữ
  liệu HLS thường, nên trình biên dịch native biên dịch cả quy ước
  (`main` của fixture phản chiếu runner — lặp qua bảng, gọi bài kiểm
  mỗi dòng — bỏ qua dòng đánh dấu SKIP theo cách runner báo cáo), và
  trình thông dịch cùng nhị phân native đồng ý với nhau từng byte một
  về đầu ra, kể cả các bản ghi snapshot.
- **Gate** (`make cases-acceptance`, 8 mục, 45 phép kiểm) điều khiển
  CLI thật trên các fixture ok và các probe tạm: ngữ nghĩa thực thi và
  đặt tên theo dòng (dòng struct/str/enum, một dòng hỏng tự mình hỏng,
  skip cấp dòng, bảng rỗng), ma trận lỗi hợp đồng tĩnh đầy đủ, các lỗi
  runtime của bảng (panic được giải mã, bảng void, tên case trùng và
  không hợp lệ), ngữ pháp khóa kho và các trình phụ giúp của nó, ngữ
  nghĩa kho theo dòng (ghi, verify, diff, tỉa dòng bị bỏ, hình dạng lỗi
  thời theo cả hai chiều), ma trận chọn `--grep`, `-u` song song không
  lây nhiễm chéo, dòng JUnit, differential trình thông dịch/native trên
  fixture, và phép no-op điểm cố định.

### 23.6. `hls-dap` — bộ điều hợp gỡ lỗi

Trình soạn thảo ngừng đọc chương trình và bắt đầu bước qua nó.
`tools/hls-dap.py` là một máy chủ Debug Adapter Protocol trên stdio (cùng
khung Content-Length mà máy chủ ngôn ngữ dùng), nên VS Code — qua phần
đóng góp trình gỡ lỗi `halis` của extension — và bất kỳ client DAP nào
khác đều gỡ lỗi một chương trình Halis qua trình thông dịch Stage-0,
chính là cài đặt tham chiếu mà boot.py chạy. Một lần khởi chạy, một
chương trình, một phiên; adapter thoát cùng phiên.

- **Chương trình được biên dịch trước khi được gỡ lỗi.** Yêu cầu khởi
  chạy chạy loader thật và bộ kiểm tra thật trước; một chương trình mà
  chúng từ chối không bao giờ khởi động, và lần khởi chạy thất bại với
  chính văn bản chẩn đoán của bộ kiểm tra. Không có parser thứ hai lỏng
  lẻo hơn dành cho việc gỡ lỗi — trình gỡ lỗi và trình biên dịch không
  thể bất đồng về việc một chương trình là gì.
- **Trình thông dịch không bị chạm tới.** Việc thực thi chạy trong một
  luồng phiên dưới hai hàm hook bọc QUANH `exec_stmt` và `call_fn`;
  không file boot/ nào thay đổi, nên hành vi differential, bootstrap,
  và mọi suite vẫn đúng như cũ. Một điểm dừng là một khoảng tạm dừng
  thật: luồng trình thông dịch chặn trên một biến điều kiện và không gì
  của chương trình biến đổi trong khi khung nhìn biến đọc nó.
- **Breakpoint được xác minh trên AST thật.** Các dòng câu lệnh của mọi
  file trong cây import được thu thập từ parser; một breakpoint trên
  một dòng có câu lệnh được xác minh tại chỗ, một breakpoint trên dòng
  không có câu lệnh tự ghim XUỐNG câu lệnh gần nhất phía sau (phản hồi
  nói rõ điều đó), một dòng vượt quá cuối bị từ chối, và một file mà
  chương trình không chứa bị từ chối — việc quy câu lệnh về file là
  chính xác (phân giải theo hàm qua đúng bộ phân giải import mà
  boot.py dùng), nên một số dòng trong một file không bao giờ dừng
  được việc thực thi của file khác. Breakpoint là nóng: chúng có thể
  được đặt, thay, hay xóa trong khi chương trình đang chạy.
- **Bước có một điểm kiểm và ba động từ.** Mọi câu lệnh được thực thi
  đều đi qua một điểm kiểm dừng TRƯỚC khi nó chạy (một điểm dừng hiển thị
  dòng sắp được thực thi). `next` dừng tại câu lệnh kế tiếp ở độ sâu đã
  tiếp tục trở lên, `stepIn` dừng tại câu lệnh kế tiếp ở bất kỳ độ sâu
  nào (xuyên qua lời gọi hàm người dùng và phương thức impl), và
  `stepOut` dừng tại câu lệnh kế tiếp cao hơn hẳn — với ngăn xếp khung
  của chính trình thông dịch làm độ sâu, nên các động từ có nghĩa đúng
  như những gì ngăn xếp hiển thị. `stopOnEntry` dừng ở câu lệnh đầu tiên
  của main trước khi nó chạy, và `pause` dừng một chương trình đang
  chạy tại câu lệnh kế tiếp của nó.
- **Khung nhìn biến đọc khung thật.** Locals liệt kê mọi binding nhìn
  thấy được từ chuỗi môi trường đang tạm dừng (phạm vi trong cùng trước;
  phạm vi khối được tôn trọng — binding của một thân vòng lặp không
  nhìn thấy sau vòng lặp), chú thích với kiểu ĐÃ KHAI BÁO từ nguồn khi
  có. Struct mở rộng thành các trường đã khai báo theo thứ tự khai báo,
  enum hiển thị `Variant(payload)` với các con payload có chỉ mục, list
  chỉ mục 0..n-1, và một struct mà kiểu khai báo của nó không nhìn thấy
  được thì được phân giải bằng phép khớp TUYỆT ĐỐI duy nhất về tập
  trường với các struct của chương trình — bằng không nó hiển thị là
  map, không bao giờ đoán.
- **Bảng điều khiển đánh giá theo cùng quy tắc.** Một biểu thức
  REPL/hover/watch được parse bởi parser thật, chú thích với phép phân
  phối mà bộ kiểm tra lẽ ra đã thêm (hàm người dùng trước builtin,
  constructor `Enum.Variant(...)` chỉ được nhận ra khi tên cơ sở là một
  kiểu enum và không phải binding, phương thức qua kiểu đã khai báo khi
  nó nhìn thấy được — nếu không thì như phương thức builtin), và được
  đánh giá trong môi trường thật của khung đang tạm dừng với việc bước
  bị dập tắt trong lúc nó chạy. Một panic bên trong biểu thức là một
  kết quả lỗi, không bao giờ là một phiên chết, và trạng thái chương
  trình không bị chạm tới sau đó.
- **Panic là các điểm dừng hạng nhất.** Với bộ lọc ngoại lệ `panics`
  mặc định bật, một chương trình panic đỗ CHẾT tại vị trí panic: sự
  kiện dừng mang thông điệp thật, ngăn xếp hiển thị các khung tại điểm
  ném (khung sâu nhất trước, tại dòng panic), tiếng vọng stderr đến
  bảng điều khiển, và continue kết thúc phiên với exit 101. Với bộ
  lọc tắt, cùng chương trình ấy đơn giản thoát 101 với cùng stderr —
  không dừng, không sự kiện.
- **Đầu ra chương trình được chuyển tiếp, không bị nuốt.** Stdout của
  chương trình đổ về bảng điều khiển thành các sự kiện output và
  giống hệt từng byte với stdout của boot.py; báo cáo panic của trình
  thông dịch đến bảng điều khiển thành các sự kiện stderr VÀ stderr
  thật (adapter trong suốt, không bao giờ mất mát).
- **Độ bền là một phần của hợp đồng.** Một khung méo mó nhận về một
  phản hồi lỗi-phân-tích và phiên tiếp tục; một thân JSON không hợp lệ
  cũng vậy; một yêu cầu lạ bị từ chối bằng tên; một hàm xử lý hỏng là
  một phản hồi lỗi, không bao giờ là một đường ống chết; và các yêu cầu
  cần một điểm tạm dừng trong khi chương trình đang chạy (stack,
  scopes, variables, evaluate) bị từ chối với "program is running"
  thay vì đua với trình thông dịch.
- **Task hiển thị thành các luồng.** main là luồng 1; mọi task đã
  spawn mà đã thực thi mã Halis xuất hiện thành `task-N` với ngăn xếp
  khung riêng của nó (một task bị chặn bên trong một builtin channel
  báo cáo dòng của câu lệnh cuối cùng nó thực thi). `continue` tiếp tục
  MỌI luồng đang tạm dừng — các task là một chương trình, và một
  continue chọn lọc chính là cách một trình gỡ lỗi chế tạo đúng cái
  deadlock mà chương trình được viết để không có.
- **Phía trình soạn thảo được giao cùng stage.** Extension đóng góp
  kiểu trình gỡ lỗi `halis` với các attribute khởi chạy (`program`,
  `args`, `stopOnEntry`, `noDebug`), các đoạn launch.json, breakpoint
  cho ngôn ngữ, một lệnh `Halis: Debug Program` (file đang hoạt động
  hoặc chọn nhanh trong workspace), và một descriptor factory khởi chạy
  adapter với Python đã cấu hình — `DebugAdapterExecutable` là một API
  dựng sẵn, nên extension vẫn được giao với số phụ thuộc npm bằng không.
- **Gate** (`make dap-acceptance`, 9 mục, 84 phép kiểm) điều khiển tiến
  trình con adapter thật qua DAP stdio: vòng đời giao thức
  (capabilities, từ chối khởi chạy với chẩn đoán thật, thoát sạch),
  xác minh/ghim/từ chối breakpoint và các lần chạm theo từng vòng lặp,
  sự tương đương stdout với boot.py từng byte một, hình dạng ngăn xếp
  (trong cùng trước, file thật, các dòng dừng), ma trận bước đầy đủ
  (entry, next, stepIn xuyên hai lời gọi vào một phương thức impl,
  stepOut), khung nhìn biến (độ nhìn thấy, kiểu khai báo, con struct,
  enum và list), đánh giá bảng điều khiển (số học trên biến cục bộ
  thật, chuỗi trường, builtin, ma trận lỗi), điểm dừng panic có và
  không có bộ lọc, độ bền giao thức dưới đầu vào rác, và các đóng góp
  trình soạn thảo cộng vệ sinh kho ngữ liệu.

### 23.7. `hls-repl` — REPL tương tác

Dấu nhắc ngừng đọc chương trình và bắt đầu nuôi lớn nó.
`tools/hls-repl.hls` (được build thành `bin/hls-repl`) là một REPL
tương tác nơi phiên LÀ một chương trình Halis: các định nghĩa (`fn` /
`struct` / `enum` / `impl` / `import` / `extern`) mở rộng chương trình
ở mức cao nhất, các câu lệnh (`let` / phép gán / `if` / `while` /
`for`) gia nhập khối phiên, và các biểu thức trần được đánh giá ngay
lập tức và in `= <value>`. Nó chạy trên bộ đánh giá Stage-0 được liên
kết như một thư viện (`tools/hlboot_eval.hls` — cùng bộ duyệt cây mà
`bin/hlboot` chạy chương trình; một bộ đánh giá, hai cửa trước) với
loader thật và bộ kiểm tra thật trên từng đầu vào.

- **Mọi đầu vào được biên dịch trước khi bất cứ gì chạy.** Mã nguồn
  phiên được tổng hợp (các định nghĩa của bạn, rồi khối phiên thành
  `fn main()`), được nạp bởi cùng loader boot.py dùng — nên
  `import "std.str"` tại dấu nhắc phân giải đúng chỗ nó phân giải cho
  một file — và được bộ kiểm tra thật kiểm tra. Việc biên dịch chạy
  trong một tiến trình con probe của chính nhị phân REPL (Halis không
  có exception, và front-end báo một chương trình sai bằng cách chết;
  cái chết của probe là `HLError` bị bắt của những năm Python), rồi
  được tính lại trong tiến trình một khi probe đã chấp nhận nó. Một đầu
  vào bị bộ kiểm tra từ chối không bao giờ chạm phiên: không định nghĩa
  nửa kiểu, không biến nửa ràng buộc, và số dòng của chẩn đoán được
  dời về đầu vào đã gây ra nó.
- **Không gì bao giờ được chạy lại sau lưng bạn.** Một bộ đánh giá
  sống theo phiên: mỗi đầu vào đã cam kết mở rộng các bảng chương trình
  của nó và chỉ thực thi các câu lệnh mới. Một `println` bạn gõ một
  lần không được lặp lại bởi đầu vào kế tiếp, một `write_file` chạy một
  lần, và trạng thái RNG/đồng hồ tiến lên đúng như của một chương
  trình. Các đầu vào dạng câu lệnh chạy trong một phạm vi nháp chỉ được
  hợp nhất vào phiên khi toàn bộ đầu vào đã chạy đến cùng — một panic
  runtime giữa đầu vào thì báo cáo, không cam kết gì, và vứt các
  binding mà đầu vào tạo (các đột biến của giá trị CŨ HƠN là hiệu ứng
  thật đã xảy ra; thông điệp panic nói rõ ở đâu). Các biểu thức hình
  lời gọi (lời gọi, phương thức, match, `?`) gia nhập khối phiên sau
  khi chạy — hiệu ứng của chúng là thật và phần kiểm toán của phiên
  phải thấy chúng; các biểu thức giá trị (`1 + 1`, `a3`) là truy vấn
  và không bao giờ gia nhập trạng thái.
- **Kiểu và hiệu ứng đến từ bộ kiểm tra, không bao giờ từ một cài đặt
  lại.** `:type <expr>` báo cáo kiểu mà bộ kiểm tra vừa ghi trên nút AST
  của biểu thức — generic được khởi tạo, phân phối phương thức được
  phân giải — cho một biểu thức được đánh giá trong ngữ cảnh phiên.
  `:effects <expr>` báo cáo tập đã tính của điểm cố định hiệu ứng cho
  khối phiên CÙNG biểu thức được nối thêm, tương đối với những gì phiên
  đã giữ: `(none - pure)`, một tập với `(new: ...)` nêu tên những gì
  biểu thức thêm vào, hoặc `none beyond the session's (...)` khi biểu
  thức không cần gì mà phiên chưa khai báo. `:audit` in đúng bảng mà
  `hlboot --audit` in cho chương trình phiên — bốn cột, phán quyết
  trạng thái, phần tóm tắt — cùng mã, cùng byte.
- **Khối phiên là `main` riêng của REPL.** Mệnh đề `uses` của nó tự lớn
  lên, từ chính chẩn đoán thiếu-hiệu-ứng của bộ kiểm tra, và CHỈ cho
  khối phiên: một định nghĩa của bạn thiếu một hiệu ứng cần thiết được
  báo cáo đúng như boot.py sẽ báo cáo, không được sửa âm thầm. `main`
  không thể được định nghĩa lại (lỗi tên-trùng nêu tên cách sửa); một
  `return` trần, `exit(...)`, và `break`/`continue` lạc bị từ chối tại
  dấu nhắc kèm lý do — khối phiên không thể gọi được và không phải một
  tiến trình.
- **Lệnh phiên.** `:env` liệt kê các binding phiên với kiểu ĐÃ KHAI BÁO
  và giá trị hiện tại (giá trị đã move được đánh dấu);
  `:load <file.hls>` nạp một file kiểu module — file không định nghĩa
  `main` — vào phiên (import std./core. phân giải từ repository);
  `:reset` xóa sạch mọi thứ; `:help` liệt kê các lệnh; `:quit` (cũng
  `:q`) rời REPL. Lệnh lạ bị từ chối bằng tên. Tiền tố tên `__repl_`
  dành riêng không thể bị ràng buộc.
- **Giá trị in theo đúng cách Halis hiểu chúng**: bool như các literal
  HLS, chuỗi được giải mã và đặt trong ngoặc, list kèm chiều dài,
  struct theo thứ tự trường đã khai báo, enum thành `Variant(payload)`,
  taint nhìn thấy được, map thành map. Một biểu thức `void` (hoặc
  `never`) không in gì — hiệu ứng phụ của nó chính là câu trả lời.
- **Đầu vào nhiều dòng trung thực về ngoặc**: một đầu vào có ngoặc
  nhọn, ngoặc tròn hay ngoặc vuông đang mở (chuỗi literal và comment là
  phán quyết của lexer thật) tiếp tục trên dấu nhắc `...>` cho đến khi
  các ngoặc đóng. Chuỗi chưa kết thúc không tiếp tục — lỗi là câu trả
  lời, không phải lời mời tiếp tục đọc.
- Bản thân trình thông dịch không bị chạm tới: không file boot/ nào
  thay đổi, nên hành vi differential, bootstrap, và mọi suite vẫn đúng
  như cũ. Các giới hạn đã biết là của chính trình thông dịch Stage-0
  (`asm!` không thể thực thi) cộng với những giới hạn trung thực được
  nêu tên ở trên.

### 23.8. `hls-bench` — trình chạy micro-benchmark theo phong cách criterion

Benchmark ngừng là một đồng hồ bấm giờ trong vòng lặp shell và trở thành
một con số được đo, được so, được phân loại. `tools/hls-bench.py` là một
trình chạy micro-benchmark có hình dạng của criterion — warmup, cỡ lô
thích ứng, khoảng tin cậy bootstrap có hạt giống, số đếm giá trị ngoại
lai Tukey, so sánh baseline với một kiểm định t Welch — điều khiển trên
các benchmark viết bằng chính Halis. Quy ước theo hình mẫu đã thiết lập
(không attribute, không closure: đặt tên cộng dữ liệu, số chỉnh sửa bộ
kiểm tra và codegen bằng không — khẳng định snapshot của Stage 119 và
bảng case của Stage 120 đã định hình): một SUITE benchmark là một file
`.hls` không định nghĩa `main` (runner là chương trình của nó), một
BENCHMARK là một `fn bench_<name>()` cấp cao nhất không nhận tham số,
và một hàm đồng hành tùy chọn `fn units_<name>() -> int` khai báo số
đơn vị công việc mà một lần lặp tiêu thụ (phần tử được băm, byte được
sinh) — hiện diện, báo cáo thêm một dòng `thrpt:` theo đơn vị mỗi
giây. `std.bench.mark_skip(reason)` bỏ qua một bench với tiền tố panic
`__HLBENCH_SKIP__:` dành riêng (kỷ luật `std.test.mark_skip`); một
suite định nghĩa `main`, một hàm `units_` lạc không có bench kề bên
(trường hợp gõ nhầm), một hàm units có tham số hoặc kiểu trả về khai báo
sai, và một benchmark có tham số đều thất bại — kèm cách sửa trong
thông điệp — đúng cách Stage 120 làm hỏng một bảng sai hình dạng.

- **Driver, và vì sao cần một driver.** Với mỗi bench được chọn, runner
  tổng hợp một chương trình driver Halis nhỏ NGAY CẠNH file suite (nên
  các import tương đối của suite phân giải đúng chỗ chúng phân giải cho
  bất kỳ importer nào khác) và chạy nó — trong tiến trình trên trình
  thông dịch Stage-0 (loader thật, bộ kiểm tra thật, một Interp mới
  mỗi bench, mô hình thực thi của hltest) hoặc, với `--native`, qua
  `bin/hlc` + gcc. MỘT nguồn driver phục vụ CẢ HAI backend: các hằng
  số của kế hoạch được nướng vào driver thành literal, và các bản ghi
  truyền là stdout thường, mà sự tương đương byte giữa hai backend của
  nó là một bất biến lâu dài — nên với `--fixed-iters`, trình thông
  dịch và nhị phân native phát ra cùng kế hoạch (bench, iters) và chỉ
  các số đọc đồng hồ là khác nhau, chính là thứ buộc phải khác. Trước
  khi driver nào chạy, một driver PROBE (một main khai báo đầy đủ vũ trụ
  hiệu ứng, import suite) cho bộ kiểm tra thật một chương trình để chấp
  nhận — một suite là một module và bộ kiểm tra từ chối một cái không
  có `main` — nên runner đọc chính các hiệu ứng ĐÃ TÍNH của bộ kiểm tra
  (không bao giờ một cài đặt lại) cho mệnh đề `uses` của driver, và một
  suite có lỗi kiểu thất bại một lần, thành một kết quả `<check>` cấp
  file.
- **Phép đo trung thực về những gì một backend có thể lấy đi.** Vòng
  lặp được đo ràng buộc giá trị trả về của bench vào một sink có hình
  kiểu (kỷ luật driver của Stage 32) mà bản thân nó thoát ra qua một
  nhánh không thể tới — một backend tự do dead-code-eliminate một lời
  gọi thuần không dùng sẽ đo được con số không, và backend này thì
  không thể. Sau các mẫu, driver đo thời gian MỘT lô của vòng lặp
  harness rỗng ở cùng kích thước và in nó: chi phí vòng lặp nằm trong
  mọi mẫu (như nó nằm trong criterion), báo cáo ĐƯA NÓ LÊN BỀ MẶT
  (`harness: 1.2 µs/iter`) thay vì giấu nó, và không gì bị trừ đi —
  con số một backend kiếm được là con số nó giữ.
- **Kế hoạch là quy trình của criterion, được định cỡ cho một bộ công
  cụ self-hosted.** Warmup chạy các lô nhân đôi cho đến khi ngân sách
  warmup cạn; lô cuối (lớn nhất) ước lượng chi phí mỗi lần lặp; SAMPLES
  mẫu, mỗi mẫu chạy chừng thời gian mẫu mục tiêu (kẹp vào min/max
  iters). Mặc định: 30 mẫu, warmup 30 ms, 15 ms mỗi mẫu — một bench tốn
  khoảng nửa giây, chứ không phải tám giây như criterion, vì trình
  thông dịch Stage-0 chậm hơn backend native bốn bậc độ lớn và cả hai
  đều phải giữ tính thực dụng. Mọi núm đều là một cờ; `--fixed-iters K`
  thay toàn bộ quy trình bằng một kế hoạch tất định (không warmup, K
  lần lặp mỗi mẫu) — chế độ differential.
- **Giao thức truyền định hướng theo dòng, với kỷ luật
  tiền-tố-dành-riêng của luồng snapshot.** Ba bản ghi:
  `__HLBENCH_UNITS__ <bench> <units>` (không hoặc một),
  `__HLBENCH__ <bench> <iters> <elapsed_ns>` (đúng SAMPLES),
  `__HLBENCH_HARNESS__ <iters> <elapsed_ns>` (đúng một). Một dòng BẮT
  ĐẦU bằng một tiền tố phải parse chính xác; một dòng chỉ CHỨA gốc tiền
  tố dành riêng mà không phải một bản ghi là một lỗi giao thức (một
  bench in ra các dòng giống hệt làm hỏng luồng — nó thất bại ầm ĩ,
  không bản ghi nào bị đánh rơi âm thầm); bất kỳ đầu ra nào khác mà
  bench in đều bị bỏ qua, vì một benchmark có `uses IO` có thể in và
  phép đo phải sống sót qua nó. Số mẫu và bản ghi harness được thẩm
  định mỗi lần chạy — một driver mà kế hoạch và đầu ra bất đồng thì
  thất bại, nó không lấy trung bình qua một khoản thiếu.
- **Thống kê là của criterion, có hạt giống và ổn định theo byte.**
  Mỗi mẫu cho một ước lượng mỗi-lần-lặp elapsed/iters; báo cáo hiển thị
  trung vị với một khoảng tin cậy percentile-bootstrap (dấu ngoặc
  `time:`), trung bình với độ lệch chuẩn mẫu, độ lệch tuyệt đối trung
  vị, số đếm giá trị ngoại lai Tukey-fence trong bốn ô của criterion
  (thấp/cao × nhẹ/nặng), và — khi đơn vị được khai báo — thông lượng dựa
  trên độ dốc với CI bootstrap riêng của nó. Bootstrap lấy hạt giống
  từ tên bench (zlib.crc32): cùng dữ liệu luôn cho cùng byte báo cáo,
  nên một báo cáo `--json` Diff được và khoảng tin cậy tái lập được,
  không phải một tâm trạng.
- **Baseline làm cho con số so sánh được theo thời gian.** `--save
  NAME` ghi một bản ghi JSON cho mỗi bench đã đo dưới
  `.hlbench/<suite-stem>/` nằm cạnh suite — các ước lượng thô, các cặp
  mẫu, backend, các tổng; khóa được sắp, float cố định, không dấu thời
  gian, nên file ổn định byte theo cấu trúc (và cục bộ theo máy theo
  bản chất — thời gian là thuộc tính của cái máy đã đo chúng, vì thế
  thư mục là một dot-directory chứ không phải một artifact được
  commit). `--baseline NAME` so sánh: thay đổi tương đối của trung vị với
  một CI bootstrap của hiệu và một giá trị p của kiểm định t Welch
  (beta không hoàn chỉnh chính quy hóa, liên phân số của Lentz — không
  xấp xỉ), được phân loại đúng cách criterion phân loại: "No change in
  performance detected." (p ≥ 0.05), "Change within noise threshold.",
  "Performance has improved." / "Performance has regressed." (CI thoát
  khỏi ngưỡng --noise, mặc định 5%). Một tên baseline chưa ghi bị từ
  chối TRƯỚC khi phép đo nào chạy (exit 2 — một lỗi gõ không nên tốn
  mười phút benchmark); một bản ghi hỏng là một kết quả thất bại nêu tên
  file (exit 1, kỷ luật kho-snapshot); một baseline ghi với backend KIA
  không thể phục vụ lần chạy này — thời gian của trình thông dịch và
  native là những dụng cụ đo khác nhau, và lời từ chối nói rõ điều đó.
- **Hợp đồng mã-thoát là sự trung thực của runner**: 0 khi mọi bench
  được chọn đã đo (skip được phép và được báo cáo kèm lý do), 1 khi bất
  kỳ bench hay file nào thất bại (một bench panic thất bại với panic đã
  giải mã của nó, không bao giờ là một repr b'...'), 2 cho lỗi cách dùng
  (không có suite, một baseline chưa ghi). `--json` ghi báo cáo máy
  (config, ước lượng từng bench, mẫu thô, các khối thay đổi); `--list`
  hiển thị những gì sẽ chạy; `-j` song song hóa trên các file suite
  (mặc định 1 — bench nhạy cảm với thời gian, song song là cho thông
  lượng, không phải cho những con số yên tĩnh). Gate kiểm toán
  zero-cost-abstractions của Stage 32 — công cụ trước đây mang tên
  hls-bench — nay là `hls-bench-stdlib` (`make bench-stdlib` không
  đổi), và công cụ này là trình chạy hướng người dùng mà Stage 124 của
  lộ trình nêu tên.
- **Gate** (`make bench-acceptance`, 8 mục, 84 phép kiểm) điều khiển
  CLI thật trên thư viện bench (`tests/bench_libs/arith_bench.hls`)
  và các probe tạm: quy ước và ma trận từ chối của nó, hình dạng giao
  thức kế-hoạch-cố-định (bản ghi units, số mẫu, bản ghi harness, từ
  chối dòng giống hệt, dung sai nhiễu in, vệ sinh tạm), thống kê đối
  với các giá trị tính tay (các phân vị, MAD, bốn ô ngoại lai, tính tất
  định và sự sụp đổ của bootstrap, đồng nhất thức độ dốc, Welch trên
  các vector dựng sẵn), bố cục báo cáo và ma trận phân-loại-thay-đổi
  đầy đủ qua các baseline được dựng chủ ý, kho baseline (ổn định byte,
  từ chối trước-khi-chạy, hỏng, từ chối chéo backend,
  so-rồi-ghi-đè), mã thoát và ma trận CLI (payload `--json`, `-j 2`),
  differential kế-hoạch-cố-định (cùng kế hoạch (bench, iters) trên trình
  thông dịch và native, đơn vị bằng nhau, native nhanh hơn dứt khoát,
  fixture ok giống hệt từng byte), và vệ sinh kho ngữ liệu (chuẩn
  hlfmt, sạch hllint, boot --check xanh, không rác tạm).

### 23.9. `hls-rss` — bộ kiểm chứng độ ổn định RSS

Stage 8 làm cho runtime không có bộ gom rác: mọi object trên heap được
đếm tham chiếu và được giải phóng đúng lúc thoát phạm vi. Stage 125 làm
cho tuyên bố ấy được kiểm chứng thay vì được tin tưởng: dưới một workload
trạng thái-ổn-định, bộ nhớ thường trú không được tăng theo lượng công
việc đã thực hiện. Số đọc trang trước/sau mà `tests/memcheck/stress_leak.hls`
in (Stage 8-beta, mục 3b của suite) là một phép kiểm hai điểm;
`tools/hls-rss.hls` (được biên dịch thành bin/hls-rss) là phiên bản
hai-dụng-cụ, thống kê của nó, có thể điều khiển trên BẤT KỲ chương trình
Halis nào.

- **Hai dụng cụ.** TIMELINE là sự thật ở mức hệ điều hành: workload được
  biên dịch native (bin/hlc + gcc -O2, đúng công thức mọi gate khác dùng)
  và được khởi chạy với stdout của nó trên một pty (glibc đệm theo dòng
  cho một tty, nên mỗi println đến tiến trình cha ngay khoảnh khắc nó
  được ghi — sự căn hàng mà dụng cụ dựa vào đó); một luồng ticker lấy
  mẫu `/proc/<pid>/statm` mỗi `--interval` ms cho vết liên tục (bắt đầu,
  kết thúc, mức nước cao — kể cả các đỉnh GIỮA các marker), và một luồng
  đọc tự lấy số đọc của riêng nó ngay khoảnh khắc nó thấy một marker
  chu trình — các điểm `(cycle, t, rss)` được căn theo chu trình, không
  lệch đồng hồ trong tọa độ x. RETAINED SET là sự thật tất định: khi
  workload hợp tác với kế hoạch, công cụ chạy nó một lần thứ hai ở số
  chu trình chỉ-warmup và so sánh cái mà mỗi tiến trình còn giữ lúc
  thoát qua interposer lúc-link
  `tools/rss_parts/malloc_balance_wrap.c`
  (`-Wl,--wrap=malloc/calloc/realloc/free`): các sự kiện
  malloc/calloc/realloc/free được đếm (C11 atomics — runtime spawn các
  pthread thật) và số dư LIVE được in lúc thoát. Một rò rỉ giữ lại một
  object mỗi chu trình, nên live tăng theo khối lượng công việc; một
  runtime sạch, giải-phóng-chính-xác kết thúc cả hai lần chạy ở cùng một
  hằng số nhỏ. Độ hạt trang của RSS không thể giấu một object bị giữ
  lại nào khỏi dụng cụ này — và interposer, ngược lại, không thể thấy
  các hiệu ứng không gian-địa-chỉ, đó là lý do có phép so
  mức-nước-cao RSS nằm bên cạnh nó.
- **Quy ước** (quy ước đã thiết lập — không attribute, không closure:
  đặt tên cộng dữ liệu, số chỉnh sửa bộ kiểm tra và codegen bằng không):
  workload là một chương trình Halis thường; một CYCLE MARKER là một dòng
  nó in một lần mỗi chu trình trạng thái-ổn-định, `__HLRSS_CYCLE__ <i>`
  với i tăng nghiêm ngặt từ 0 (kỷ luật tiền-tố-dành-riêng của Stage
  119/124: một dòng bản ghi phải parse chính xác, một dòng chỉ CHỨA
  `__HLRSS_` mà không phải một bản ghi là một lỗi giao thức ầm ĩ, bất kỳ
  đầu ra nào khác đều là thường và sống sót); kế hoạch được điều khiển
  qua argv[1] — một workload HỢP TÁC đọc số chu trình của nó từ
  `args().get(1)` với một mặc định trong mã khi vắng mặt. Một workload
  không in marker nào cả được phân tích theo thời gian đồng-hồ-tường
  thay thế (một chế độ yếu hơn, được ghi nhãn trung thực), và một
  workload bỏ qua argv nhận phán quyết timeline với dụng cụ retained bị
  bỏ qua và lý do được in — một dụng cụ không đo được gì thì nói rõ
  điều đó.
- **Thống kê.** Độ dốc của các trang thường trú theo chỉ số chu trình là
  Theil-Sen — trung vị của các độ dốc theo cặp, vững trước những bước
  nhảy trang mà sự tăng trưởng đỉnh-heap của một bộ cấp phát cài vào
  một vết vốn phẳng — với một CI percentile-bootstrap lấy hạt giống từ
  tên workload (cùng dữ liệu luôn cho cùng khoảng; chỉ phần phân tích là
  tất định, chạy lại workload thì dĩ nhiên sinh mẫu mới). Phán quyết
  theo từng dụng cụ: STABLE khi CI nằm hoàn toàn dưới `--threshold`
  trang/chu-trình (mặc định 0.25 — một KiB rò mỗi chu trình, vượt thoải
  mái so với nhiễu trang RSS sau khi lấy trung vị), LEAK khi nó nằm
  hoàn toàn trên, INCONCLUSIVE khi nó vắt ngang (một bộ kiểm chứng phải
  nói được "không thể chứng nhận", và việc nói ra đó là một thất bại đối
  với CI). Dụng cụ retained STABLE khi delta live nằm trong
  `--live-slack` (mặc định 0 — số dư là chính xác) và delta
  mức-nước-cao nằm trong `--rss-slack` trang (mặc định 256); một delta
  live là LEAK, một vi phạm chỉ-mức-nước-cao là INCONCLUSIVE (tăng
  trưởng cấp trang với một ledger cân bằng — chưa phải rò đã được chứng
  minh, cũng chưa phải một chứng nhận). Phần hợp thành là giọng nói
  chặt nhất: bất kỳ LEAK nào là LEAK, nếu không, bất kỳ INCONCLUSIVE
  nào là INCONCLUSIVE, nếu không thì STABLE. Exit 0 chứng nhận; 1 là
  không-chứng-nhận (rò, không kết luận, thất bại chương trình, lỗi giao
  thức); 2 là lỗi cách-dùng/môi-trường.
- **Chỉ native, chủ đích.** Tuyên bố không-GC là về cái runtime mà trình
  biên dịch PHÁT RA; RSS của trình thông dịch Stage-0 là RSS của tiến
  trình Python, nên công cụ hoàn toàn không có chế độ trình thông dịch.
  Bộ lấy mẫu là `/proc/<pid>/statm` và interposer cần `--wrap` của GNU ld
  (dò một lần mỗi lần chạy; không hỗ trợ -> dụng cụ retained tự bỏ qua
  một cách trung thực trừ khi `--malloc-count` ép nó). Cửa sổ fork
  trước-thực-thi (tiến trình con thoáng chốc là một bản sao của trình
  thông dịch Python) không bao giờ đi vào vết: `/proc/<pid>/exe` phải
  phân giải về nhị phân workload trước khi một mẫu được ghi.
- **Những gì lần chạy đầu của công cụ tìm thấy.** Workload chủ lực
  (`tests/rss_libs/server_rss.hls`, một vòng lặp JSON
  nhận-phân-tích-trả-lời) RÒ RỈ ở lần đo đầu tiên: 576,000 object live
  cho một lần chạy 250 chu trình. Hai lớp lỗi chỉ-native có sẵn đã được
  tìm thấy, sửa và ghim trong gate của stage này. (1) Bảy builtin trả về
  các giá trị heap MỚI (`join` từ Stage 19; `sys_hostname`, `read_line`,
  `proc_child_read`; `env_get`, `cwd_get` từ Stage 48; `fs_read_dir` từ
  Stage 36) thiếu trong whitelist của `call_result_fresh`, nên mọi
  binding kết quả của chúng được phát thành `hl_retain(<fresh>)` và phần
  dọn dẹp chỉ giải phóng phần retain thừa — một object heap rò mỗi lời
  gọi, ở mọi vòng lặp, qua 80+ điểm gọi `join` khắp stdlib (url, log,
  io, session, sse, json, ...). Trình thông dịch có GC và suite
  differential so sánh đầu ra, nên không gì có thể thấy nó. (2) Đường
  câu-lệnh `return` không bao giờ chạy `collect_hoist`/`hoist_all` trên
  biểu thức giá trị của nó (mọi loại câu lệnh mang giá trị khác đều
  chạy), nên các giá trị mới tiêu thụ ở vị trí mượn bên trong một biểu
  thức return bị rò — các literal "{"/"}", phép concat trong cùng kết
  quả join của nhánh object của `json_stringify`, bốn `hl_str` rò mỗi
  lời gọi. Và (3), tìm thấy khi chạy lại suite: vòng lặp một-pha của
  `hoist_all` (sinh biểu thức của một nút, rồi đặt tên tạm của nó) thừa
  nhận một đệ quy tương hỗ vô hạn với `gen_expr` qua các lượt hoisting
  lồng nhau (một `match` bên trong một concat bên trong một đối số lời
  gọi — hình dạng kho ngữ liệu Stage 121 — segfault trình biên dịch
  native và làm panic trình thông dịch tại mọi bản phát hành lùi về
  trước đến v0.140.0-alpha). `hoist_all` của Stage 125 đặt tên cho mọi
  nút dự-trữ TRƯỚC khi sinh bất kỳ nút nào (hai pha, với một chốt
  in-flight để phần khởi tạo của chính nút kết xuất thân của nó, không
  bao giờ là tên tạm của nó), phá vỡ vòng lặp một cách cấu trúc.
- **Sự trung thực riêng của interposer.** `--wrap` chỉ chặn các lời gọi
  từ chính các object file của chương trình, nên một phép cấp phát thực
  hiện BÊN TRONG libc (buffer của getcwd, phần nội bộ stdio) không bao
  giờ xuất hiện thành một phép cấp phát — nhưng runtime đưa một buffer
  như vậy trả lại cho `free()` sẽ xuất hiện thành một lượt free mất cân
  bằng nếu các free được đếm một cách mù quáng (bản nháp chỉ-đếm của
  interposer đọc được LIVE = -1994 cho 2000 lời gọi `cwd_get()`). Chỉ
  các free của con trỏ mà interposer đã cấp phát mới được đếm; phần còn
  lại đi qua không đếm thành FOREIGN_FREE. Và bảng theo dõi được lớn
  lên qua `__real_malloc` trực tiếp (tàng hình với các bộ đếm, không tái
  nhập) nên dấu chân riêng của dụng cụ giữ được tỷ lệ với tập LIVE —
  bảng tĩnh 32 MiB của bản nháp đầu rải hash một con trỏ mỗi trang và
  thêm ~7500 trang thường trú vào một chương trình 250 trang: bộ kiểm
  chứng tiêu cả lần chạy của nó để đo chính phép đo.
- **Gate** (`make rss-acceptance`, 8 mục, 71 phép kiểm) điều khiển CLI
  thật trên fixture (`tests/ok/feat_stage125_rss.hls`) và các thư viện
  workload (`tests/rss_libs/`: `churn_rss.hls` là sự khuấy
  mọi-hình-dáng-heap, `server_rss.hls` là vòng lặp yêu cầu JSON,
  `leak_canary.hls` là rò rỉ cố ý — mẫu đối chứng chứng minh bộ kiểm
  chứng có thể thất bại: 64 KiB giữ lại mỗi chu trình, một `exit(0)`
  trong-phạm-vi để số dư thấy được các payload, và CẢ HAI dụng cụ đều
  khai hỏa): quy ước và ma trận từ chối, bộ lấy mẫu và hình dạng giao
  thức, thống kê đối với các giá trị tính tay, điều tra interposer (mọi
  builtin kết-quả-mới đều cân bằng; các buffer libc của cwd_get là
  FOREIGN_FREE; một exit(0) trong-phạm-vi giữ đúng các payload của nó),
  bố cục báo cáo và `--json`, phép so hai-lần-chạy và các skip trung
  thực, differential và ma trận rò (churn và server chứng nhận STABLE,
  canary nhận LEAK exit 1, hồi quy vòng-hoisting match-trong-concat
  biên dịch được, chạy được và không rò gì), và vệ sinh kho ngữ liệu.

## 24. FFI C an toàn

Một khối `extern "C" { ... }` mới khai báo các hàm C bên ngoài. Bộ kiểm tra ép
buộc mọi extern fn phải khai báo `uses IO` (hoặc `pure`) — mặc định an toàn
cho FFI là giả định có hiệu ứng phụ. Trình thông dịch gọi hàm C qua ctypes.

### 24.1. Cú pháp

```hls
extern "C" {
    fn abs(n: int) -> int pure
    fn strlen(s: str) -> int uses IO
}
```

### 24.2. Ánh xạ kiểu (trình thông dịch)

| Kiểu HLS | ctypes |
|----------|--------|
| `int` | `c_int64` |
| `float` | `c_double` |
| `bool` | `c_bool` |
| `str` | `c_char_p` (kết thúc bằng NUL; bên gọi phải bảo đảm không có NUL nhúng) |
| `void` | không trả về |
| khác | `c_void_p` (con trỏ mờ) |

### 24.3. `hlbindgen` — trình sinh extern HLS từ header C

`bin/hlbindgen` (bản chuyển ngữ Halis đầy đủ của những năm Python): phân
tích các khai báo hàm C, các định nghĩa struct (dòng nhiều declarator, kiểu
trường struct/enum lồng nhau, trường mảng thành `list[T]`) và các định nghĩa
enum, phân giải `#include "..."` qua các đường dẫn tìm kiếm `--include`,
lược bỏ danh sách qualifier (`const`/`volatile`/`restrict`/
`static`/`register`/`inline`/`_Noreturn`/`extern` + các cách viết
`__extension__`/`__inline`/`__restrict` của GCC), ánh xạ kiểu C sang kiểu
HLS, và phát các định nghĩa struct/enum cộng một khối `extern "C" { ... }`
với `uses IO` trên mọi hàm (`--pure` FN đánh dấu các ngoại lệ).
`--abi-header PATH` phát header tương-thích-ABI C: struct bóng với các kiểu
HLS-ABI, `_Static_assert` trên kích thước và `offsetof`, và các định nghĩa
con-trỏ-hàm `__attribute__((used))` ép linker phân giải mọi extern.

### 24.4. Hạn chế

- Các quy tắc Ownership không được thi hành xuyên qua ranh giới FFI.
- Không thực hiện mở rộng macro.
- Các khai báo variadic bị bỏ qua (token `...` bị loại bỏ; bên gọi HLS
  không thể truyền varargs).
- Tham số con-trỏ-hàm được tổng hợp thành một tham số `int` mờ
  (kèm cảnh báo).


---

## 25. Đồng thời & async

Stage 16 bổ sung song song đa nhân **với sự tự do tranh chấp dữ liệu được
chứng minh bởi hệ thống kiểu**. Nguyên tắc thiết kế: *không giá trị nào có
thể đồng thời bị hai luồng sở hữu*. Ownership vượt qua ranh giới task chỉ
bằng transfer; việc chia sẻ chỉ diễn ra qua channel (đối tượng duy nhất
được chia sẻ cố ý, đồng bộ bên trong).

### 25.1. Kiểu & builtin

| Cấu trúc | Kiểu | Hiệu ứng | Ý nghĩa |
|-----------|------|----------|---------|
| `chan_new() -> Chan[T]` | builtin | Conc | một channel mới, rỗng (gõ kiểu theo ngữ cảnh như `map_new`) |
| `chan_new_bounded(cap: int) -> Chan[T]` | builtin | Conc | một channel **có giới hạn** mới (v0.29.0-alpha): `send` chặn khi có `cap` thông điệp đang chờ (backpressure); `cap < 1` literal là một lỗi biên dịch, giá trị động là một panic sạch |
| `spawn(f, a1..aN) -> Task[R]` | builtin | Conc | khởi động một task chạy `f(a1..aN)`; `R` là kiểu trả về của `f` (cho phép `Task[void]`) |
| `select(list[Chan[T]]) -> int` | builtin | Conc | chặn đến khi một channel bất kỳ sẵn sàng; trả về chỉ mục của nó (thứ tự list) |
| `ch.send(v: T) -> void` | method | Conc | đưa `v` vào hàng đợi (FIFO; trên một channel có giới hạn, việc này CHẶN khi channel đang giữ `cap` thông điệp) |
| `ch.try_send(v: T) -> bool` | method | Conc | đưa vào hàng đợi không chặn (v0.29.0-alpha): `false` khi và chỉ khi channel có giới hạn đầy (giá trị KHÔNG được đưa vào hàng đợi); ngược lại `true` |
| `ch.recv() -> T` | method | Conc | chặn khi rỗng; chuyển quyền sở hữu của thông điệp cho bên nhận |
| `ch.recv_or(default: T) -> T` | method | Conc | nhận không chặn (v0.29.0-alpha): thông điệp đang chờ nếu có, nếu không thì `default` (default không bao giờ vượt qua ranh giới task) |
| `ch.len() -> int` | method | Conc | số thông điệp đang chờ |
| `t.join() -> R` | method | Conc | chờ task; trả về kết quả của nó; **join đúng một lần** (join lần thứ hai là một panic runtime) |

`Conc` là một hiệu ứng MỚI, độc lập với họ IO — một chương trình phải khai
báo `uses Conc` tường minh. Mọi hàm không có mệnh đề `uses` đều thuần VÀ
**tất định** (spawn đưa vào phi tất định lập lịch quan sát được, và đó chính
xác là lý do nó là một hiệu ứng).

### 25.2. Bộ quy tắc Send (tương đương Send/Sync)

Một kiểu là **Send** khi và chỉ khi các giá trị của nó có thể vượt qua ranh
giới task:

- `int`, `float`, `bool`, `str`: Send.
- `Chan[T]`: Send khi và chỉ khi T là Send (channel là nguyên thủy chia sẻ).
- **`Task[R]`: KHÔNG Send** — một handle join phải ở lại với bên đã spawn nó.
- `list[T]` / `map[str, T]` / `tainted[T]`: Send khi và chỉ khi phần tử là Send.
- struct/enum: Send khi và chỉ khi mọi kiểu trường/payload là Send (kiểu đệ
  quy được xử lý một cách coinductive).

Truyền một giá trị không-Send cho `spawn`/`send`/`select` là một lỗi biên
dịch.

### 25.3. Tự do tranh chấp dữ liệu (tiêu chí nghiệm thu Stage 16)

**Một chương trình cố chia sẻ một biến với một task bên ngoài channel là
LỖI BIÊN DỊCH.** Cụ thể, mọi đối số `spawn(...)` và mọi giá trị
`ch.send(...)` thuộc kiểu owned phải là một biểu thức *fresh* — một
literal, một kết quả lời gọi, một composite literal, `clone(x)` hay
`take(x)`. Một lượt đọc biến / trường / chỉ mục trần bị từ chối:

```hls
let s: str = "hello"
spawn(worker, s)        # compile error: cannot share variable 's'
spawn(worker, clone(s)) # OK — the task gets a private deep copy
spawn(worker, take(s))  # OK — ownership transfers; s is moved
```

Lúc runtime, ranh giới làm điều này cứng thêm: các giá trị owned không
chứng minh được là riêng tư (kết quả `clone(...)`, literal str) được **sâu
chép tại ranh giới task/channel**, vì một giá trị do hàm người dùng trả về
có thể alias với một binding còn sống trong luồng người gửi (phép gán HLS
mang ngữ nghĩa tham chiếu). Kết quả: không refcount phi nguyên tử nào
bao giờ bị hai luồng chạm vào.

Mô hình refcount dưới đồng thời:

| Đối tượng | Kỷ luật refcount |
|--------|--------------------|
| `Chan[T]` | **nguyên tử** (channel được chia sẻ có chủ đích — `clone(ch)` chia sẻ với +1) |
| `Task[R]` | được bảo vệ bởi mutex của runtime |
| mọi thứ khác | phi nguyên tử, **đơn luồng theo cấu trúc** (chỉ transfer quyền sở hữu) |

### 25.4. Ngữ nghĩa runtime

- Một mutex toàn cục + biến điều kiện bảo vệ toàn bộ trạng thái channel/task
  (đơn giản, đúng; sharding là việc của tương lai).
- **Channel có giới hạn (v0.29.0-alpha)**: `chan_new_bounded(cap)` khiến
  `send` chờ trong khi channel giữ `cap` thông điệp — một lượt dequeue phát
  sóng và đánh thức các sender đang bị chặn, nên producer được định nhịp bởi
  consumer của chúng (backpressure). Channel không giới hạn không bao giờ
  chặn một sender. Mọi giá trị vượt ranh giới vẫn tuân theo quy tắc riêng tư
  của §25.3.
- **Phát hiện deadlock (hoàn thiện trong v0.29.0-alpha)**: bộ phát hiện
  kích hoạt khi mọi luồng có thể sinh công việc đều bị chặn (trong
  `recv`/`select`/`join` — và nay cả trong một `send` lên channel đầy)
  VÀ không channel nào có cơ hội tiến triển: một thông điệp đang chờ có một
  bên nhận đang chờ nó, hoặc dung lượng trống có một bên gửi đang chờ nó.
  Chính các bộ đếm người-chờ làm cho điều này đúng đắn — một luồng
  đã-thức-nhưng-chưa-được-lập-lịch vẫn được đếm là bị chặn (bộ đếm của nó
  chỉ giảm sau khi lượt chờ chiếm lại được khóa), nên một phép thử ngây
  thơ "tất cả bị chặn = deadlock" có thể kích hoạt trong khi thông điệp cho
  một consumer đã chờ sẵn. Bộ gác trước v0.29 (`không có thông điệp đang
  chờ ở bất kỳ đâu`) bỏ sót các chu trình thật — ví dụ một producer bị
  chặn gửi vào channel đầy mà không ai tiêu thụ thì treo vĩnh viễn; chương
  trình nay dừng lại với `panic: deadlock: ...` (exit 101). Một luồng nằm
  giữa hai phép toán được tính là đang sống, nên bộ phát hiện không thể
  kích hoạt một cách giả tạo.
- **Dừng an toàn**: một `panic` hay `exit()` trong BẤT KỲ task nào cũng làm
  dừng cả tiến trình (các task chia sẻ số phận tiến trình).
- Các hạn chế của `spawn` (v0.27.0-alpha): đích phải là một hàm
  không-generic, không-phương-thức, không-extern. Đích generic: bọc chúng
  trong một hàm không-generic. (HLS không có closure, nên `spawn` nhận một
  tên hàm cộng các đối số tường minh — không có capture ngầm, điều chính
  xác làm cho quy tắc chia sẻ có thể thi hành.)
- Sự tương đương trình thông dịch ↔ native: trình thông dịch dùng các luồng
  Python thật với cùng thiết kế khóa-toàn-cục và cùng bộ phát hiện deadlock
  (biết-người-chờ), nên kiểm thử differential đứng vững (mọi kiểm thử
  `feat_conc_*` so sánh đầu ra).

### 25.5. Hướng dẫn về tính tất định

Một channel là FIFO và MPMC. Chương trình tất định khi mỗi channel có một
bên tiêu thụ logic duy nhất (cặp yêu cầu/trả lời, hộp thư actor, fan-in kết
quả theo thứ tự). Nhiều bên nhận cạnh tranh trên một channel đưa vào các
cuộc đua giành-thông-điệp — hợp pháp, nhưng phi tất định (và vì thế không
kiểm thử được theo kiểu differential).

### 25.6. Mô hình actor

Mẫu trạng thái chia sẻ đúng thành ngữ: một task + một channel hộp thư + một
giao thức thông điệp kiểu enum được phân phối bằng `match` (xem
`examples/actor_demo.hls`, `tests/ok/feat_conc_actor.hls`). Actor sở hữu
trạng thái của nó một cách độc quyền; hộp thư là giao diện duy nhất. Không
tồn tại khóa nào trong ngôn ngữ.

### 25.7. Các quyết định phạm vi chủ đích

| Bảo lưu | Lý do |
|----------|-----------|
| Cú pháp `async`/`await` | không có closure, async/await là `spawn`+`join` dưới một cái tên khác; dạng tường minh đã có ngày hôm nay. Bảo lưu cho đến khi có closure (thảo luận sau v1.0). |
| Bộ lập lịch work-stealing | `spawn` = một luồng OS mỗi task (pthread); khả năng mở rộng được chứng minh bởi `benchmarks/conc_bench.hls`. Một bộ lập lịch cấp người-dùng trên các nguyên thủy channel là bước tinh chỉnh tự nhiên của Stage 18+ — hình dạng worker-pool trên một channel CÓ GIỚI HẠN (`examples/bounded_chan_demo.hls`) là mẫu đúng thành ngữ ngày hôm nay. |
| Backend LLVM / HLIR | `--emit llvm` / `--emit ir` từ chối các chương trình đồng thời với một lỗi sạch (backend C và trình thông dịch là các bàn giao của Stage 16). |
| Spawn hàm generic | bọc trong một hàm không-generic (thông điệp lỗi rõ ràng). |

Đã giao trong v0.29.0-alpha (trước đó bảo lưu): **channel có giới hạn**
(`chan_new_bounded`, send chặn, backpressure) cộng cặp không-chặn
`try_send` / `recv_or`, và bộ phát hiện deadlock biết-người-chờ ở trên.
Ghi chú "giới hạn dung lượng: stdlib tương lai" từ v0.27.0 đã được giải
quyết.

---

## 26. Hợp đồng & kiểm chứng hình thức

"Bảo mật cực cao" chuyển từ *tuyên bố* sang *được chứng minh*: các hàm
khai báo điều kiện tiên quyết (`requires`) và điều kiện hậu quyết
(`ensures`); trình biên dịch kiểm tra những gì nó chứng minh được, gác
những gì nó lược bỏ, và bộ công cụ (`hlprove`, `hlmodel`) biến các hợp đồng
thành báo cáo, truy vấn SMT, và các kiểm tra mô hình vét cạn.

### 26.1. Cú pháp

Không hoặc nhiều mệnh đề `requires` theo sau bởi không hoặc nhiều mệnh đề
`ensures`, sau mệnh đề hiệu ứng, trước thân hàm:

```hls
fn div(a: int, b: int) -> int
    requires b != 0
{
    return a / b
}

fn add_pos(a: int, b: int) -> int
    requires a >= 0
    requires b >= 0
    ensures result >= a
{
    return a + b
}
```

- Nhiều mệnh đề cùng loại được kết hợp bằng `&&`.
- Biểu thức hợp đồng là **thuần** và chỉ thấy **các tham số** (cộng
  `result` — giá trị trả về — bên trong `ensures`). Literal, số học, so
  sánh, `len(x)` / `x.len()` và lượt đọc trường của tham số được phép;
  gọi hàm là một lỗi biên dịch.
- `requires` phải có kiểu `bool`; `ensures` phải có kiểu `bool` và bị từ
  chối trên các hàm `void`.
- Hàm extern (FFI) có thể mang `requires` (nó ghi lại điều kiện tiên quyết
  của phía C và được kiểm tra tại các điểm gọi literal).

### 26.2. Kiểm tra tĩnh (luôn bật)

1. **Thẩm định** — kiểu + độ thuần + phạm vi (như trên) tại thời điểm định
   nghĩa.
2. **Đánh giá hằng số tại điểm gọi** — khi mọi đối số là literal,
   `requires` được đánh giá lúc biên dịch; một điều kiện tiên quyết sai
   một cách chứng minh được là **một lỗi biên dịch** tại điểm gọi
   (`div(10, 0)` không bao giờ biên dịch được). Các đối số chưa biết
   (không literal) hoãn sang runtime.

### 26.3. Kiểm tra runtime (`--contracts`)

`boot.py --contracts` (trình thông dịch) khẳng định `requires` tại điểm
vào của mọi hàm có hợp đồng và `ensures` tại mọi điểm trả về — vi phạm là
các panic sạch (exit 101). Backend native phát cùng các khẳng định đầu
vào dưới `--contracts`; dưới `-O fast` nó phát chúng cho các hàm cần
chúng (xem 26.4).

### 26.4. Bộ chứng minh khoảng & `-O fast`

Với mọi hàm có `requires`, bộ kiểm tra gieo các dữ kiện khoảng số nguyên
từ các liên từ và lan truyền chúng qua thân hàm:

- các hạt gieo được nhận ra: `x >= k`, `x <= k`, `x > k`, `x < k`,
  `k <= x`, `k >= x`, `x == k`, `x != 0`, `x < s.len()` (chặn độ dài ký
  hiệu), `s.len() >= k` (một dữ kiện ĐỘ DÀI TỐI THIỂU — `s` chứng minh
  được là có ít nhất k byte, điều này chứng minh các chỉ mục dưới k nằm
  trong biên);
- lan truyền: số học `let`/`assign` (chỉ int), hợp nhất if/else (hợp
  khoảng), `for i in range(0, K)` với K hằng số (`i in [0, K-1]`), còn
  while thì widening (bảo thủ);
- tính đúng đắn: các biến được gán bên trong thân vòng lặp bị mở rộng
  (widening) lên TOP cho thân đó (các dữ kiện mang-theo-vòng-lặp không
  được giả định).

Một phép kiểm chỉ được chú thích **PROVEN** khi số học khoảng giải tỏa nó
một cách chính xác:

| Chú thích | Ý nghĩa | Codegen `-O fast` |
|------------|---------|-------------------|
| `ovf_safe` | `a + b` / `a - b` / `a * b` không thể tràn int64 | toán tử C thô |
| `div_safe` | `a / b` / `a % b`: số chia loại trừ 0 (và không rơi vào góc INT64_MIN/-1) | toán tử C thô |
| `bnd_safe` | `xs[i]` / `s.byte_at(i)` / `s.slice(a,b)` chứng minh được là nằm trong biên | bộ truy cập không kiểm tra |

**Quy tắc đúng đắn của việc lược bỏ**: một hàm có thân chứa các phép toán
đã lược bỏ LUÔN LUÔN phát khẳng định `requires` của nó tại điểm vào dưới
`-O fast` — một phép kiểm đã lược bỏ chỉ đúng đắn khi điều kiện tiên quyết
đã chứng minh nó được thi hành. Đường nhanh vì thế được *gác* bởi các
nghĩa vụ chứng minh, không bao giờ không-kiểm-tra một cách vô điều kiện.
Bất cứ điều gì bộ chứng minh không chứng minh được đều giữ phép kiểm panic
runtime của nó.

Kiểm thử differential thi hành việc bảo toàn ngữ nghĩa: mọi kiểm thử
`feat_contract_*` / `feat_proof_elide` so sánh đầu ra native `-O fast` với
trình thông dịch, từng byte một.

### 26.5. `hlprove` — báo cáo chứng minh, cầu nối z3, gợi ý bất biến

```
python3 tools/hlprove.py file.hls [--smt] [--z3] [--cvc5]
                                  [--suggest-invariants]
```

- **Mặc định**: báo cáo chứng minh theo từng hàm — các dữ kiện đã gieo và
  số phép kiểm tràn / chia / biên được chứng minh là có thể lược bỏ (cùng
  các chú thích mà codegen tôn trọng dưới `-O fast`).
- `--smt`: ghi một `.smt2` (QF_LIA; độ dài chuỗi được trừu tượng thành
  Int) cho mỗi hàm có hợp đồng, với hai truy vấn: tính thỏa mãn của
  `requires` (unsat => hợp đồng là rỗng) và `requires && !ensures` (unsat
  => ensures được suy ra). Đây là "bộ giải SMT z3 qua một cầu nối ĐƯỢC
  SINH TỪ HLS" của lộ trình; `--z3` chạy z3 ngoài trên các file khi nó
  nằm trên PATH; `--cvc5` (mục 53) chạy CVC5 trên cùng các file đó thay
  thế.
- `--suggest-invariants`: cho mọi vòng lặp — chặn chính xác cho các vòng
  `for i in range(a, b)` hằng số, điều kiện while như một bất biến ứng
  viên, và tập biến bị đột biến. Bộ quy tắc suy luận tự động từ lộ trình.
  (Chỉ là gợi ý văn bản; đối với bất biến ĐƯỢC BỘ GIẢI XÁC MINH, xem
  `--infer-invariants`, mục 51.)

### 26.6. `hlmodel` — kiểm tra mô hình trạng thái hữu hạn vét cạn

```
bin/hlboot --model file.hls --fn step --invariant is_valid --init State.Start
```

Với một hàm chuyển tiếp `fn step(s: State, e: Event) -> State` trên các
enum không payload, bộ kiểm tra mô hình (một chế độ của bộ đánh giá
Stage-0) liệt kê MỌI cặp (trạng thái, sự kiện) và THỰC THI hàm — toàn bộ
miền hữu hạn, không trừu tượng hóa:

- mọi chuyển tiếp phải kết thúc mà không panic;
- `requires`/`ensures` (nếu khai báo) được đánh giá theo từng cặp;
- với `--invariant fn` và `--init Variant`: BFS trên đồ thị trạng thái
  tới được xác minh vị từ trên mọi trạng thái tới được và báo cáo các
  trạng thái chết (không tới được).

### 26.7. Ví dụ nghiệm thu — `examples/hmac_proven.hls`

Một phong bì kiểu HMAC (cấu trúc khối ipad/opad với một bộ trộn theo
mô-đun) mà đường nóng của nó được **chứng minh hoàn toàn**: dưới `-O fast`,
mọi phép nhân số nguyên trong bộ trộn và mọi lượt truy cập byte trong
các bộ xử lý khối đều được chứng minh là không-tràn / trong-biên và bị
lược bỏ (đã xác minh: nhị phân nhanh và trình thông dịch cho đầu ra giống
hệt nhau). Các nhánh duy nhất còn lại trong đường nóng là các khẳng định
điều kiện tiên quyết gác các phép toán đã lược bỏ — chính các phép kiểm
panic đã biến mất, đúng tiêu chí nghiệm thu: *một mô-đun mật mã lõi được
chứng minh hoàn toàn bằng hợp đồng HLS, không cần phép kiểm panic nào*.

### 26.8. Các quyết định phạm vi chủ đích

| Bảo lưu | Lý do |
|----------|-----------|
| Mã hóa SMT đầy đủ thân hàm | cầu nối mã hóa các truy vấn hợp đồng (tính thỏa mãn / suy ra), không phải ngữ nghĩa toàn-chương-trình; bộ chứng minh khoảng dựng sẵn xử lý việc lược bỏ ở mức thân hàm. |
| ĐỘ CHÍNH XÁC bất biến vòng lặp vượt widening | v0.30.0-alpha đã đóng khoảng hở đầu tiên (hai vòng Kleene + toán tử widening chuẩn + một lượt xác minh sau-điểm-cố-định, xem 26.4); Stage 97 đã đóng nửa KHÔNG-khoảng: `hlprove --infer-invariants` phát hiện các chặn mô-đun/quan-hệ/vượt-mức bằng các mẫu ứng viên được kiểm tra bằng SMT (xem 51) — phía công cụ, z3 xác minh, codegen không bị chạm. Còn lại là việc của tương lai là một mã hóa SMT toàn thân (dòng phía trên). |
| Hợp đồng trên generic | hợp đồng được kiểm tra theo từng khai báo; các chặn riêng-từng-khởi-tạo (`requires` generic) là việc của tương lai. |

Đã giao trong v0.30.0-alpha (trước đó bảo lưu): **kiểm tra runtime `ensures`
trong native** — bản build native `--contracts` nay khẳng định điều kiện
hậu quyết tại MỌI điểm trả về với `result` được ràng buộc vào giá trị đã
trả về (trình thông dịch đã kiểm tra cả hai mệnh đề từ trước; backend native
chỉ mới kiểm tra `requires`). Một điều kiện hậu quyết bị vi phạm panic
giống hệt nhau trong cả hai cài đặt (cùng thông điệp, exit 101 — được kiểm
thử differential).

### 26.9. v0.30.0-alpha — đại tu tính đúng đắn của bộ chứng minh

Việc duyệt mã sâu đã tìm thấy bộ engine khoảng có thể chú thích các phép
kiểm là PROVEN khi chúng KHÔNG — mỗi cái là một lỗ hổng an toàn bộ nhớ
dưới `-O fast` (một số được xác nhận là SIGSEGV hay tràn native). Tất cả
những điều sau được sửa trong CẢ HAI engine (boot/proof.py và bản phản
chiếu hlc.hls), kèm các hồi quy differential
(`tests/ok/feat_proof_sound_*.hls`):

| Lỗ hổng | Hành vi cũ | Cách sửa |
|------|---------------|-----|
| TOP "vừa" int64 | `x + y` với `y` không chặn từng được gắn `ovf_safe` (tràn UB native) | `fits` đòi hỏi cả hai chặn ĐƯỢC BIẾT |
| dữ kiện điều-kiện-while | được chú thích với dữ kiện lúc-VÀO-vòng (sai `bnd_safe` tại các chỉ mục bị vòng lặp sửa) | điều kiện được chú thích với BẤT BIẾN của vòng lặp |
| `for i in range(a, b)` | gieo `i` trong `[0, count-1]` (cả hai chặn đều sai khi `a != 0`) | gieo `[a, b-1]`; iterable không-hằng gieo TOP |
| `i <= s.len()` | chứng minh `xs[i]` (khoảng chênh nghiêm-ngặt/không-nghiêm-ngặt bị bỏ qua) | chỉ `<` nghiêm ngặt (chênh -1) mới chứng minh một chỉ mục; `<=` chỉ là chặn cuối-slice |
| `len() >= k` lỗi thời | sống sót qua phép gán lại của chủ sở hữu (`xs = [1]` vẫn giữ `len >= 3`) | mọi lượt ghi binding vô hiệu hóa các dữ kiện minlen / symbolic-len / nz |
| dữ kiện vòng lỗi thời | `for` không bao giờ widening sau vòng; `!= 0` lỗi thời vẫn giữ `div_safe` sau `y = 0` | hợp nhất sau vòng; vô hiệu hóa nz khi ghi |
| slice `a <= b` | được cấp khi chặn trên của `a` chưa biết | `a <= b` là một nghĩa vụ PHẢI CHỨNG MINH |
| INT64_MIN / -1 | bị bỏ qua khi chặn dưới của số bị chia chưa biết | không-chặn-dưới được tính là có thể là INT64_MIN |
| số học độ dài ký hiệu | `x < s.len()` rồi `x + 1` làm trình biên dịch sập (tuple + int) | các chặn ký hiệu sụp về TOP số trong số học |
| đường ký hiệu native | tra nhầm khóa map — không bao giờ lược bỏ (bộ engine phân kỳ) | các lượt tra phân giải BIẾN chỉ mục |
| lỗi thời đa lượt | một `True` từ một lượt phân tích trung gian sống sót qua lượt cuối | mọi phán quyết được đặt lại sau mỗi lượt |
| khóa dữ kiện nội bộ | một biến có tên đúng literal là `__nz__`/`__minlen__` làm engine sập | khóa có tiền tố NUL / `~ml~` (không thể là identifier) |
| phép chia `const_eval` | `/` int được đánh giá bằng dấu phẩy động (vi phạm điểm-gọi giả) | phép chia/số dư cắt ngắn kiểu C |
| `/` `%` trong SMT | mã hóa với ngữ nghĩa Euclid của SMT-LIB (phán quyết z3 sai) | các hàm phụ `cdiv`/`cmod` mã hóa ngữ nghĩa cắt-ngắn kiểu C |

Bản thân phần phân tích vòng lặp được nâng cấp lên hình dạng
diễn-dịch-trừu-tượng chuẩn: hai vòng Kleene, toán tử widening (tăng trưởng
→ vô cực, thứ BẢO TỒN ví dụ `i >= 0` qua `i = i + 1`), và một lượt xác minh
sau-điểm-cố-định (bất kỳ biến nào mà kết quả thân của nó thoát khỏi bất
biến thì lên TOP — chính lượt xác minh làm cho một số vòng hữu hạn trở nên
đúng đắn).

---

## 27. Kiểm soát bố cục stack frame

Stage 28 giới thiệu ba attribute hàm mới cho mã kernel / bare-metal cần
kiểm soát chính xác khung stack của mình:

```hls
#[stack_size(N)]   # assert the fn's frame is <= N bytes (compile error if exceeded)
#[no_red_zone]     # disable the x86-64 red zone (required for interrupt handlers)
#[irq_handler]     # emit an IRET-compatible frame (gcc's __attribute__((interrupt)))
```

### 27.1. Cú pháp attribute

Attribute dùng cú pháp `#[...]` (mô phỏng theo attribute của Rust). Lexer xử
lý đặc biệt `#[` (đối lập với `#` dành cho comment dòng): khi `#` được
theo sau bởi `[`, `#` được phát thành một sym token (theo sau bởi sym `[`
bình thường); nếu không thì nó vẫn là comment dòng như trước.

Nhiều danh sách `#[...]` có thể đứng trước một `fn` duy nhất (mỗi cái tích
lũy):

```hls
#[no_red_zone]
#[irq_handler, stack_size(256)]
fn handle_irq(frame: IrqFrame) -> void { ... }
```

tương đương với:

```hls
#[no_red_zone, irq_handler, stack_size(256)]
fn handle_irq(frame: IrqFrame) -> void { ... }
```

Trong một danh sách duy nhất, các mục được phân tách bằng dấu phẩy. Mỗi
`attr` là một trong:

| Attribute                | Stage | Tác động                                              |
|--------------------------|-------|-----------------------------------------------------|
| `#[stack_size(N)]`       | 28    | khẳng định khung của fn là <= N byte (lỗi biên dịch) |
| `#[no_red_zone]`        | 28    | tắt red zone của x86-64                          |
| `#[irq_handler]`        | 28    | sinh một khung tương thích IRET                        |
| `#[inline(always)]`      | 29    | ép inline tại mọi điểm gọi                     |
| `#[inline(never)]`       | 29    | cấm inline tại mọi điểm gọi                   |
| `#[hot]`                 | 29    | đánh dấu hàm là hot (ghi đè PGO)                |
| `#[cold]`                | 29    | đánh dấu hàm là cold (ghi đè PGO)              |
| `#[tail_call]`           | 31    | khẳng định mọi lời gọi đệ quy nằm ở vị trí đệ quy cuối |
|                          |       | đã được xác minh; codegen phát một goto ràng buộc lại   |
|                          |       | tham số (stack hằng ở mọi độ sâu đệ quy)        |

Sự loại trừ lẫn nhau (lỗi biên dịch nếu vi phạm):
- `#[hot]` và `#[cold]` không thể cùng xuất hiện trên một hàm.
- `#[inline(always)]` và `#[inline(never)]` không thể cùng xuất hiện trên
  cùng một hàm.
- `#[tail_call]` không thể kết hợp với `#[irq_handler]` (một khung ngắt phải
  trả về qua IRETQ, không bao giờ nhảy) hay với `#[inline(always)]` (một
  vòng lặp đệ quy cuối không thể đồng thời được inline tại mọi điểm gọi).
  Cả hai xung đột đều được phát hiện lúc parse, theo bất kỳ thứ tự attribute
  nào.

Tên attribute lạ ném một lỗi biên dịch rõ ràng.

### 27.2. `#[stack_size(N)]` — giới hạn kích thước khung tĩnh

Bộ kiểm tra chạy một lượt phân tích tĩnh trên thân hàm và ước lượng kích
thước khung stack theo byte. Ước lượng là một CHẶN TRÊN: nó đếm mọi binding
`let` (8 byte — mọi kiểu HLS hạ về một đại lượng vô hướng C 8 byte:
int64_t / double / con trỏ), mọi vòng `for` (16 byte — biến iter + biến
tạm chỉ mục + handle iterator), mọi điểm gọi (16 byte — chi phí
khung-lời-gọi của gcc: ô địa-chỉ-trả-về + tràn thanh ghi caller-saved),
cộng 32 byte chi phí cơ sở (RBP / RBX / sự căn chỉnh được lưu). Khung thực
luôn <= ước lượng vì gcc có thể tái dùng các ô giữa các phạm vi anh em.

Nếu ước lượng vượt N, bộ kiểm tra ném một lỗi biên dịch:

```
#[stack_size(8)]
fn too_big(x: int) -> int {
    let a: int = x + 1
    let b: int = a + 2
    let c: int = b + 3
    return a + b + c
}
```

```
panic: type error: #[stack_size(8)] violated by function 'too_big':
estimated frame size is 64 bytes (the body declares too many locals or
nests too many call sites for the bound). Reduce locals or raise the
bound. (line 2)
```

Điều này làm `#[stack_size(N)]` thành một bảo đảm ĐÚNG ĐẮN: nếu ước lượng
<= N thì khung của assembly được phát ra cũng <= N. Gate nghiệm thu xác
minh điều này bằng cách biên dịch mã nguồn C với `-ffreestanding
-mgeneral-regs-only -mno-red-zone` và kiểm tra kích thước khung stack của
file `.o` thu được (một phép kiểm phòng thủ — lỗi biên dịch trong bộ kiểm
tra mới là bảo đảm chính).

### 27.3. `#[no_red_zone]` — tắt red zone của x86-64

System V ABI của x86-64 dành trước một "red zone" 128 byte nằm dưới RSP mà
các hàm lá có thể dùng mà không cần giảm RSP. CPU có thể đẩy một khung
ngoại lệ hay ngắt vào bất kỳ điểm nào bên trong red zone, làm hỏng nó —
các trình xử lý ngắt và các trampoline trình-xử-lý-tín-hiệu PHẢI tắt red
zone.

Codegen phát `__attribute__((optimize("no-red-zone")))` trên chữ ký hàm.
gcc chấp nhận attribute này (nó phát một cảnh báo `-Wattributes` rằng
attribute "may be ineffective" — một hạn chế của cỗ máy
attribute-tối-ưu-theo-từng-hàm của gcc; codegen thật CÓ áp dụng cờ).
Gate nghiệm thu biên dịch với `-Wno-attributes` để dập cảnh báo.

Khi `#[irq_handler]` cũng được đặt, attribute `optimize("no-red-zone")`
bị lược bỏ (attribute ngắt tự động tắt red zone — ngữ nghĩa IRETQ cấm
dùng red zone).

### 27.4. `#[irq_handler]` — sinh một khung tương thích IRET

Codegen phát `__attribute__((interrupt))` trên chữ ký hàm. Attribute
interrupt x86-64 của gcc làm cho hàm:

1. Lưu mọi thanh ghi caller-saved (RAX, RCX, RDX, RSI, RDI, R8-R11,
   XMM0-15) tại điểm vào hàm.
2. Phục hồi chúng tại điểm ra hàm.
3. Trả về qua `IRETQ` thay vì `RET` (lệnh IRETQ pop các RIP, CS, RFLAGS,
   RSP đã lưu khỏi stack — đúng khung mà CPU đã đẩy khi ngắt được nhận).

Bộ kiểm tra thẩm định chữ ký hàm:
- Hàm PHẢI trả về `void` (attribute interrupt của gcc đòi hỏi điều này).
- Hàm PHẢI nhận CHÍNH XÁC MỘT tham số, và tham số đó PHẢI là một giá trị HLS
  kiểu con trỏ (str / list[T] / map[...] / tainted[T]-của-con-trỏ /
  Chan[T] / Task[T] / struct người dùng bất kỳ — tất cả những cái này hạ
  về con trỏ C). `int`/`float`/`bool` hạ về đại lượng vô hướng C và bị từ
  chối (attribute interrupt của gcc sẽ từ chối chữ ký đó).

```hls
struct IrqFrame {
    vector: int,
    error_code: int,
    rip: int
}

#[no_red_zone, irq_handler, stack_size(256)]
fn handle_irq(frame: IrqFrame) -> void {
    let v: int = frame.vector
    let _ack: int = v  # dead, but proves the frame stays small
}
```

Chữ ký C được phát là:

```c
__attribute__((interrupt)) void usf_handle_irq(IrqFrame* u_frame_p) { ... }
```

### 27.5. Môi trường build freestanding

Gate nghiệm thu Stage 28 biên dịch mã nguồn C dưới môi trường build
freestanding dành cho mã kernel:

```bash
gcc -O2 -Wno-attributes -ffreestanding -mgeneral-regs-only \
    -mno-red-zone -fno-stack-protector -fno-pic -c \
    -o kernel_irq.o kernel_irq.c
```

- `-ffreestanding`: không libc, không cần `main` (chương trình có thể định
  nghĩa điểm vào riêng của nó; các trình xử lý ngắt là các hàm C
  freestanding mà kernel đăng ký).
- `-mgeneral-regs-only`: cấm các lệnh SSE / MMX / AVX (khung IRETQ không
  lưu các thanh ghi XMM, nên thân hàm không được dùng chúng). Điều này có
  nghĩa là thân hàm không thể gọi các hàm libc (vì chúng dùng SSE); thân
  hàm phải là số học thuần + truy cập trường struct.
- `-mno-red-zone`: tắt red zone cho toàn bộ đơn vị biên dịch (phòng thủ —
  attribute `optimize("no-red-zone")` theo-từng-hàm mới là cơ chế chính).
- `-fno-stack-protector`: không canary stack (mã kernel thường dùng phương
  án bảo vệ stack riêng của nó).
- `-fno-pic`: mã phụ thuộc vị trí (mã kernel được nạp tại một địa chỉ cố
  định; PIC thêm một lần gián tiếp làm chậm việc vào ngắt).

### 27.6. Nghiệm thu

Tiêu chí nghiệm thu Stage 28: trình xử lý ngắt của một kernel biên dịch
được với `#[irq_handler] #[no_red_zone] #[stack_size(256)]` và assembly
được phát ra dùng <= 256 byte stack.

Gate nghiệm thu (`make stack-acceptance`) xác minh:

1. File HLS parse được với cả ba attribute (qua bộ đánh giá Stage-0
   `bin/hlboot` và qua `bin/hlc` native).
2. Mã nguồn C chứa `__attribute__((interrupt))` trên các hàm `handle_irq`
   và `handle_irq_minimal`.
3. Mã nguồn C biên dịch sạch dưới môi trường build freestanding dành cho
   mã kernel.
4. Ước lượng kích thước stack tĩnh nằm trong chặn đã khai báo (không có
   lỗi biên dịch `#[stack_size(N)] violated`).

Xem `examples/kernel_irq_demo.hls` cho ví dụ đầy đủ.

---

## 28. Thuộc tính Inline / hot / cold

Stage 29 giới thiệu bốn thuộc tính hàm mới, trao cho lập trình viên quyền kiểm soát tường minh đối với các quyết định inline / hot / cold của trình tối ưu hóa. Chúng ghi đè các heuristic suy xuất từ PGO (Stage 19) và các quyết định dựa trên ngân sách của inliner LTO (Stage 20):

```hls
#[inline(always)]   # force inline at every call site
#[inline(never)]    # forbid inlining at every call site
#[hot]              # mark the function hot (overrides PGO)
#[cold]             # mark the function cold (overrides PGO)
```

### 28.1. `#[inline(always)]` — ép inline tại mọi vị trí gọi

Codegen sinh `static inline __attribute__((always_inline))` trên chữ ký hàm. gcc yêu cầu CẢ HAI từ khóa `inline` VÀ thuộc tính `__attribute__((always_inline))` để gợi ý có hiệu lực (một `__attribute__((always_inline))` đơn lẻ không kèm `inline` sẽ bị bỏ qua một cách âm thầm).

Inliner LTO (`lto_can_inline`) tôn trọng `#[inline(always)]` bằng cách bỏ qua:

1. Ngân sách câu lệnh cho mỗi hàm được gọi (`LTO_INLINE_MAX_STMTS`, mặc định 30, chỉnh được qua `--lto-threshold`).
2. Giới hạn vị trí inline trên mỗi chương trình (`LTO_INLINE_MAX_SITES`, mặc định 100).

Kiểm tra đệ quy VẪN CÒN (inline một hàm đệ quy sẽ lặp vô hạn), và kiểm tra never-return cũng vậy.

```hls
#[inline(always)]
fn small_hot_helper(x: int) -> int {
    return x + 1
}
```

C được sinh ra:

```c
static inline __attribute__((always_inline)) int64_t usf_small_hot_helper(int64_t u_x_p) {
    return u_x_p + 1;
}
```

### 28.2. `#[inline(never)]` — cấm inline tại mọi vị trí gọi

Codegen sinh `__attribute__((noinline))` trên chữ ký hàm. Inliner LTO trả về false NGAY LẬP TỨC cho các hàm `#[inline(never)]` (trước mọi kiểm tra khác). `__attribute__((noinline))` là lớp phòng thủ THỨ HAI — gcc sẽ từ chối inline kể cả khi inliner LTO bỏ sót nó.

```hls
#[inline(never)]
fn big_rare_path(x: int) -> int {
    let mut s: int = 0
    let mut i: int = 0
    while i < x {
        s = s + i * 2
        i = i + 1
    }
    return s
}
```

C được sinh ra:

```c
__attribute__((noinline)) int64_t usf_big_rare_path(int64_t u_x_p) {
    int64_t u_s = 0;
    int64_t u_i = 0;
    while (u_i < u_x_p) {
        u_s = u_s + u_i * 2;
        u_i = u_i + 1;
    }
    return u_s;
}
```

### 28.3. `#[hot]` — đánh dấu hàm là hot (ghi đè PGO)

Codegen sinh `__attribute__((hot))` trên chữ ký hàm. Thuộc tính hot của gcc:

1. Gợi ý gcc inline một cách mạnh tay tại mọi vị trí gọi (inliner của gcc coi thuộc tính hot là một gợi ý mạnh).
2. Bố trí hàm gần các mã hot khác (cải thiện tính cục bộ I-cache).
3. Áp dụng các tối ưu hóa cho đường nóng (inline mạnh tay hơn, unrolling, vector hóa).

Khi `--pgo-use` hoạt động, `#[hot]` GHI ĐÈ phân loại hot/cold của profile PGO — chú thích tường minh của người dùng thắng.

```hls
#[hot]
fn hot_loop(n: int) -> int {
    let mut i: int = 0
    let mut s: int = 0
    while i < n {
        s = s + i
        i = i + 1
    }
    return s
}
```

C được sinh ra:

```c
__attribute__((hot)) int64_t usf_hot_loop(int64_t u_n_p) { ... }
```

`#[hot]` loại trừ lẫn nhau với `#[cold]` (lỗi biên dịch nếu cả hai cùng xuất hiện trên một hàm).

### 28.4. `#[cold]` — đánh dấu hàm là cold (ghi đè PGO)

Codegen sinh `__attribute__((cold))` trên chữ ký hàm. Thuộc tính cold của gcc:

1. Bố trí hàm xa các mã nóng (cải thiện tính cục bộ I-cache của đường nóng).
2. Áp dụng các tối ưu hóa cho đường lạnh (mã nhỏ hơn, chia sẻ nhiều hơn giữa các đường lạnh — gcc gộp các đường lạnh một cách mạnh tay).

Khi `--pgo-use` hoạt động, `#[cold]` GHI ĐÈ phân loại hot/cold của profile PGO.

```hls
#[cold]
fn cold_path(x: int) -> int {
    if x < 0 {
        return 0
    }
    return x
}
```

C được sinh ra:

```c
__attribute__((cold)) int64_t usf_cold_path(int64_t u_x_p) { ... }
```

`#[cold]` loại trừ lẫn nhau với `#[hot]`.

### 28.5. `--opt-stats` — báo cáo quyết định tối ưu hóa theo từng hàm

Cờ CLI mới `--opt-stats` in ra stdout một báo cáo quyết định tối ưu hóa theo từng hàm sau codegen (sau khi mã nguồn C được ghi vào file kết xuất). Báo cáo bao gồm:

1. Số đếm của từng loại chú thích hiện diện trong chương trình (`#[inline(always)]`, `#[inline(never)]`, `#[hot]`, `#[cold]`, `#[irq_handler]`, `#[no_red_zone]`, `#[stack_size(N)]`).
2. Các quyết định suy xuất từ PGO khi không có chú thích nào ghi đè (hot, cold, static-inline suy xuất từ PGO).
3. Thống kê inline của LTO (số vị trí + số hàm được gọi phân biệt + số thân bị loại bỏ) khi `--lto` hoạt động.
4. Một bảng theo từng hàm:

```
=== opt-stats ===
  functions in program          : 5
  #[inline(always)] annotations: 1
  #[inline(never)]  annotations: 1
  #[hot]             annotations: 1
  #[cold]            annotations: 1
  PGO profile: (none loaded; --pgo-use <file> to enable)
  LTO: (disabled; --lto to enable)

  per-function decisions:
    name                          inline      hot/cold    frame                source
    ----                          ------      ---------   -----                ------
    small_hot_helper                ALWAYS       -            -                     annotated
    rare_path                       NEVER        COLD         -                     annotated
    hot_loop                        auto         HOT          -                     annotated
    cold_path                       auto         -            -                     annotated
    main                            auto         -            -                     heuristic
```

Các cột:
- **inline**: `ALWAYS` (#[inline(always)]), `NEVER` (#[inline(never)]), `PGO-inline` (gợi ý static-inline suy xuất từ PGO cho các hàm nhỏ, nóng), hoặc `auto` (heuristic — gcc quyết định).
- **hot/cold**: `HOT` (#[hot]), `COLD` (#[cold]), `PGO-hot` (nóng suy xuất từ PGO), `PGO-cold` (lạnh suy xuất từ PGO), hoặc `-` (không có).
- **frame**: các thuộc tính frame của Stage 28 (`irq`, `no-red-zone`, `stack<=N`) hoặc `-` (không có).
- **source**: `annotated` (một thuộc tính Stage 28/29 bất kỳ được đặt), `PGO` (suy xuất từ PGO, không có chú thích của người dùng), hoặc `heuristic` (không chú thích, không PGO).

### 28.6. `hllint` L011 — inline-always-large

Quy tắc `hllint` mới `L011 inline-always-large` cảnh báo khi `#[inline(always)]` nằm trên một hàm có thân vượt quá 50 câu lệnh:

```
$ hllint big_inline.hls
big_inline.hls:2: warning [L011] function 'big_inline' has #[inline(always)] but 54 statements (>50 — likely a mistake; consider removing the annotation or using #[hot])
```

Ngưỡng này (50 câu lệnh) phản chiếu cảnh báo `-Winline` của gcc. Ý định của người dùng gần như chắc chắn là dùng `#[hot]` (để trình tối ưu hóa quyết định dựa trên profile) hoặc bỏ hẳn chú thích.

### 28.7. Nghiệm thu

Tiêu chí nghiệm thu của Stage 29: các quyết định inline của trình tối ưu hóa khớp với chú thích 100% (kiểm chứng qua `--opt-stats`).

Gate nghiệm thu (`make inline-acceptance`) kiểm tra:

1. File HLS được phân tích cú pháp với cả bốn thuộc tính (`#[inline(always)]`, `#[inline(never)]`, `#[hot]`, `#[cold]`).
2. Mã nguồn C chứa đúng `__attribute__` trên mỗi hàm (always_inline trên small_hot_helper, noinline trên big_rare_path, hot trên hot_loop, cold trên cold_path).
3. `--opt-stats` in bảng theo từng hàm với các quyết định đúng (ALWAYS / NEVER / HOT / COLD).
4. `--lto` tôn trọng các chú thích:
   - `#[inline(always)]` => hàm được inline tại mọi vị trí gọi (0 lời gọi out-of-line trong mã nguồn C).
   - `#[inline(never)]` => hàm KHÔNG được inline (1+ lời gọi out-of-line trong mã nguồn C).
5. `hllint L011` cảnh báo với `#[inline(always)]` > 50 câu lệnh.

Xem `examples/inline_attrs_demo.hls` cho ví dụ đầy đủ.

---

## 29. Phân tích bố cục boxed-vs-stack

Stage 30 giới thiệu **phân tích thoát** cho các binding `list[T]`: một list không thoát khỏi hàm tạo ra nó sẽ được cấp phát trên **stack** C dưới dạng một mảng có kiểu — không đối tượng heap nào, không một chút lưu lượng refcount nào — trong khi một list có thoát giữ bố cục heap đếm tham chiếu thông thường ("boxed"). Phân tích là tự động (không cần chú thích) và *được kiểm chứng*: bộ kiểm tra phân loại mọi lần sử dụng của mọi binding ứng viên, và một binding chỉ được cấp phát trên stack khi mọi lần sử dụng đều **borrow-safe**.

```hls
fn fib_loop(n: int) -> int {
    #[stack]                        # force the stack layout (checked!)
    let window: list[int] = [0, 1]  # capacity 2, fixed at compile time
    let mut i: int = 0
    while i < n {
        let next: int = window.get(0) + window.get(1)
        window.set(0, window.get(1))
        window.set(1, next)
        i = i + 1
    }
    return window.get(0)            # zero heap objects in this loop
}
```

### 29.1. Ứng viên

Một binding `let` là ứng viên bố cục khi TẤT CẢ các điều kiện sau đều đúng:

1. Kiểu là `list[int]`, `list[float]` hoặc `list[bool]` (phần tử nguyên thủy — không đếm tham chiếu cho từng phần tử).
2. Biểu thức khởi tạo là một literal list KHÔNG RỖNG (dung lượng được cố định tại thời điểm biên dịch theo độ dài của literal).
3. Hàm bao quanh không generic (các bản thể hiện generic được sinh dưới các khóa mangled; bố cục ở đó sẽ phụ thuộc bản thể hiện — một hạn chế đã được ghi nhận của Stage 30).

Các binding `mut` vẫn đủ điều kiện (phép gán lại được phân loại là một sự thoát, xem 29.2).

### 29.2. Sử dụng borrow-safe và thoát

Mọi lần xuất hiện của một binding ứng viên đều được bộ kiểm tra phân loại:

**Borrow-safe (bản thân list nằm lại trong frame):**

| Cách dùng | Ví dụ |
|-----|---------|
| bộ nhận của `.get(i)` / `.set(i, v)` / `.len()` | `window.get(0)` |
| cơ sở của index (đọc hoặc ghi) | `xs[1]`, `xs[i] = v` |
| iterable của for-in | `for v: int in xs { ... }` |

Lưu ý bộ nhận của `.get()` vẫn an toàn kể cả khi KẾT QUẢ thoát: `sum(xs.get(0))` truyền một bản sao int, không phải list.

**Thoát (binding giữ bố cục heap):** giá trị trả về, tham số của lời gọi hàm, tham số của phương thức, bộ nhận của phương thức do người dùng định nghĩa, trường của struct literal, phần tử của literal list/map, tham số của `clone`/`take`/`drop`, nguồn của phép gán, toán hạng của toán tử (`xs == ys`), scrutinee của match, gán lại toàn bộ binding (`xs = ...`), và các bộ nhận của `push`/`pop` (một mảng dung lượng cố định không thể lớn lên hay nhỏ lại).

### 29.3. `#[stack]` — ép bố cục stack (phần chứng minh)

`#[stack]` (đặt ngay trước câu lệnh `let`) ép bố cục stack. Khi đó bộ kiểm tra YÊU CẦU phân tích thoát thành công — mọi sử dụng thoát đều là một lỗi biên dịch nêu tên lớp và dòng:

```
#[stack] violated: 'xs' escapes its creating frame — return value
(line 42). A stack-allocated value can NEVER outlive the function
that created it: remove the escaping use or drop the attribute.
```

`push`/`pop` trên một list `#[stack]`, kiểu phần tử không nguyên thủy (`list[str]`), biểu thức khởi tạo không phải literal, literal rỗng và hàm bao quanh generic đều bị từ chối với các thông điệp chính xác. Đây là bảo đảm tính đúng đắn trong roadmap, được thực thi bởi CẢ HAI bộ kiểm tra self-hosted và bộ kiểm tra boot Stage-0.

### 29.4. `#[boxed]` — ép bố cục heap

`#[boxed]` đưa binding ra khỏi phân tích tự động: nó giữ bố cục heap đếm tham chiếu thông thường kể cả khi không thoát (ví dụ khi list về sau sẽ được trả về hoặc được mở rộng theo thiết kế). `#[stack]` và `#[boxed]` loại trừ lẫn nhau. Cả hai đều là **thuộc tính của let-binding** — đặt chúng trước một `fn` (hoặc một thuộc tính fn như `#[inline]` trước một `let`) là một lỗi phân tích cú pháp với thông điệp chỉ đúng vị trí.

### 29.5. C được sinh ra

Một binding được cấp phát trên stack trở thành một mảng có kiểu trong frame tạo ra nó, với các phần tử được sinh thành các phép gán tuần tự tách rời (bảo toàn thứ tự đánh giá trái-sang-phải và thứ tự panic của trình thông dịch):

```c
int64_t u_window[2];
u_window[0] = 0;
u_window[1] = 1;
```

`.get`/`.set`/`.len`/`xs[i]`/for-in được hạ xuống các accessor có kiểu và kiểm tra biên (`hlc_sg_i64`, `hlc_ss_i64`, `hlc_sg_f64`, ... — sinh một lần trên mỗi chương trình) mà thông điệp panic của chúng GIỐNG HỆT của runtime boxed (`"array access out of bounds"`), nên hai bố cục không thể phân biệt được khi quan sát: bộ test differential (trình thông dịch ↔ native) giữ nguyên từng byte, kể cả dưới `--lto`, `-O fast`, `--pgo-generate` và `--pgo-use`. Dưới LTO, thân của hàm được gọi sau inline rơi về bố cục heap (khóa bố cục gắn với từng hàm nguồn).

### 29.6. Báo cáo bố cục của `--opt-stats`

`--opt-stats` (Stage 29) có thêm một phần bố cục: bản tóm tắt (stack-allocated / boxed / heap-escape / heap-push / tracked) và một bảng quyết định theo từng binding:

```
list layout decisions (Stage 30):
  binding                              layout     cap   reason
  ------                              ------     ---   ------
  fib_stack::window                     stack      2      #[stack] forced (escape-free)
  poly_eval::coeffs                     stack      3      escape-free (auto)
  make_table::xs                        heap       3      escapes: return value (line 62)
  boxed_demo::xs                        boxed      3      #[boxed] forced heap layout
```

`make layout-report F=<file.hls>` in nó ra.

### 29.7. Nghiệm thu

Tiêu chí nghiệm thu của Stage 30: vòng lặp trong của `examples/fibonacci.hls` cấp phát số đối tượng heap bằng không. Gate (`make escape-acceptance`) kiểm tra:

1. Mã nguồn C bố trí cửa sổ `#[stack]` thành một mảng trong frame (`int64_t u_window[2]`), và `usf_fib_loop` / `usf_spin_fib` chứa số lời gọi `hl_list_new` bằng không.
2. Gate đếm malloc tất định: khối công việc quay vòng lặp trong 20.000 lần; với bố cục stack, chương trình thực hiện một lượng cấp phát heap HẰNG ≤128 (đo được: 90 — chỉ gồm khởi động + in), trong khi bản song sinh `#[boxed]` của cùng chương trình thực hiện 1.280.234 — chứng minh cả tuyên bố cấp phát bằng không lẫn việc bộ đếm bắt được lưu lượng heap.
3. `valgrind --tool=massif` cũng chạy khi valgrind được cài (nguyên văn trong roadmap); malloc interposer là tương đương đếm-chính-xác của nó ở nơi không có valgrind.
4. Kết quả của trình thông dịch và của native giống hệt từng byte (bố cục không quan sát được).

Xem `examples/stack_layout_demo.hls` cho ví dụ đầy đủ và `examples/fibonacci.hls` cho mục tiêu nghiệm thu.

## 30. Tối ưu hóa đệ quy cuối được kiểm chứng

`#[tail_call]` trên một hàm khẳng định rằng mọi lời gọi đệ quy tới nó đều ở vị trí đệ quy cuối ĐƯỢC KIỂM CHỨNG. "Được kiểm chứng" là một tuyên bố cụ thể, mang tính máy móc — trình biên dịch chứng minh hai tính chất rồi hạ đệ quy xuống một lệnh nhảy đúng đắn THEO CẤU TRÚC:

```hls
#[tail_call]
fn fib_tail(n: int, a: int, b: int) -> int {
    if n == 0 {
        return a
    }
    return fib_tail(n - 1, b, (a + b) % 1000000007)
}
```

### 30.1. Hai tính chất được kiểm chứng

**Vị trí.** Mọi lời gọi tự tham chiếu phải là TOÀN BỘ biểu thức trả về (`return f(...)`), không bao giờ nằm lồng trong một toán tử, một tham số, một binding `let` hay một câu lệnh biểu thức bị bỏ rơi. Bất kỳ điều gì khác đều là một lỗi biên dịch nêu tên dòng:

```
#[tail_call]
fn f(n: int) -> int {
    return f(n - 1) + 1        # NOT tail: the result feeds an operator
}
```

```
panic: type error: #[tail_call] violated: the recursive call to 'f'
at line 3 is not in tail position — every recursive call must be the
entire return expression (`return f(...)`) (line 3)
```

**Không dọn dẹp.** Không gì cần giải phóng có thể được tạo ra giữa lời gọi (đã biến đổi) và điểm vào hàm. Codegen hạ lời gọi đệ quy cuối xuống một `goto` quay về điểm vào hàm; một `goto` bỏ qua mọi biến `__attribute__((cleanup))` được khai báo trong thân — vì vậy bộ kiểm chứng CHỨNG MINH thân không thể chứa biến như vậy:

- mọi tham số, kiểu trả về và mọi binding `let` phải là `int` / `float` / `bool` (không bao giờ đếm tham chiếu);
- mọi biểu thức trong thân phải có kiểu nguyên thủy. Ngoại lệ DUY NHẤT: một LITERAL chuỗi được truyền thẳng vào `panic` / `print` / `println` — các builtin tiêu thụ ở cả hai backend (tham số được chuyển giao và giải phóng bởi phía được gọi, không bao giờ được kéo lên một biến tạm cleanup, không bao giờ bị ràng buộc).

```hls
#[tail_call]
fn f(n: int) -> int {
    let s: str = "x"          # REJECTED: refcounted binding
    return f(n - 1)
}
```

```
panic: type error: #[tail_call] violated: 'f' cannot bind non-primitive
values — `let s: str` at line 3. A refcounted binding would need
release at the loop jump, which the verified transform forbids (keep
the body to int / float / bool) (line 3)
```

### 30.2. Các hạn chế phạm vi (lỗi biên dịch)

- hàm phải là một `fn` thuần — không generic (codegen sinh thân cho từng bản thể hiện; việc khóa vòng lặp tính theo từng fn nguồn), không phải phương thức (`self` là một bộ nhận được đếm tham chiếu);
- không có hợp đồng `requires` / `ensures` (kiểm tra hậu điều kiện sẽ chen một phép dọn dẹp vào giữa lời gọi đệ quy cuối và lệnh nhảy);
- kiểu trả về phải là `int` / `float` / `bool` (vòng lặp đưa một giá trị quay lại; `void` không có gì để đưa);
- `#[tail_call]` + `#[irq_handler]` hoặc `#[inline(always)]` loại trừ lẫn nhau (tại thời điểm phân tích cú pháp, bất kể thứ tự thuộc tính);
- hàm phải thực sự tự gọi (một fn `#[tail_call]` với số lời gọi tự tham chiếu bằng không là một khẳng định vô nghĩa — lỗi biên dịch).

### 30.3. Biến đổi native (backend C)

`gen_fn_body` sinh một nhãn ngay sau các biến cục bộ tham số:

```c
int64_t usf_fib_tail(int64_t u_n_p, int64_t u_a_p, int64_t u_b_p) {
    int64_t u_n = u_n_p;
    int64_t u_a = u_a_p;
    int64_t u_b = u_b_p;
hl_tail_restart:;
    if ((u_n == 0)) {
        return u_a;
    }
    {
        int64_t hlc_tc_1 = hl_sub_i64(u_n, 1);      /* args first,  */
        int64_t hlc_tc_2 = u_b;                     /* left->right  */
        int64_t hlc_tc_3 = hl_mod_i64(hl_add_i64(u_a, u_b), 1000000007);
        u_n = hlc_tc_1;                             /* then rebind  */
        u_a = hlc_tc_2;
        u_b = hlc_tc_3;
        goto hl_tail_restart;                       /* a jmp, not   */
    }                                               /* a call       */
}
```

Các biểu thức tham số được đánh giá vào các biến tạm mới TRƯỚC (đúng thứ tự đánh giá của một lời gọi — tác dụng phụ và panic xảy ra theo thứ tự nguồn), rồi các biến cục bộ tham số được ràng buộc lại (các bản sao thuần: không refcount, không alias — bộ kiểm chứng bảo đảm điều đó), rồi đến lệnh nhảy. Frame không bao giờ lớn lên: `fib_tail(1_000_000)` dùng cùng một stack như `fib_tail(1)`.

Tương tác với PGO / LTO:
- bộ đếm vào hàm của PGO nằm TRƯỚC nhãn, nên nó đếm các lần vào hàm thực (một lần mỗi lời gọi, không phải một lần mỗi lần lặp của vòng);
- `lto_can_inline` không bao giờ inline một fn `#[tail_call]`: nhãn sẽ bị nhân bản qua các bản sao inline, và vòng lặp stack-cố-định sẽ trở lại thành cỗ máy lời gọi. Mọi vị trí gọi đều nằm out-of-line, điều này cũng giữ cho `lto_calls[key] >= 1`, nên DCE pha B không bao giờ loại được thân độc lập chứa vòng lặp.

### 30.4. Bản phản chiếu trong trình thông dịch (trampoline)

Trình thông dịch Stage-0 hiện thực cùng một biến đổi dưới dạng một trampoline: một `return f(...)` đệ quy cuối đã kiểm chứng phát ra `TailCallSig` mang theo các tham số đã đánh giá; `call_fn` ràng buộc lại tham số và chạy lại thân trong CÙNG frame Python. `fib_tail(1_000_000)` cần số lần đệ quy Python bằng không (không có `RecursionError`). Khóa hàm-hiện-tại nằm trên cùng vùng lưu trữ thread-local với số `line` của panic (các thread tác vụ nhận nó một cách lười biếng — tính đồng thời không bị ảnh hưởng).

### 30.5. `--opt-stats`

```
#[tail_call]       annotations: 1 (verified sites: 1, stack O(1))
...
  verified tail calls (Stage 31):
    name                          sites   params  ret      stack
    ----                          -----   ------  ---      -----
    fib_tail                       1      3       int      constant
```

`make tail-report F=<file.hls>` in nó ra.

### 30.6. Nghiệm thu

Tiêu chí nghiệm thu của Stage 31: `examples/fibonacci.hls` viết lại với `#[tail_call]` chạy `fib(1_000_000)` mà không tràn stack. Gate (`make tail-acceptance`) kiểm tra:

1. Mã nguồn C chứa nhãn vòng lặp và `goto` ràng buộc lại tham số, và thân của `usf_fib_tail` chứa số lời gọi đệ quy BẰNG KHÔNG (lời gọi đệ quy cuối là một jmp, không phải một lời gọi).
2. `fib_tail(1_000_000)` native bằng giá trị được tính độc lập (Python fast-doubling): 918091266 (mod 1e9+7).
3. Cùng lượt chạy sâu 1M đó thành công dưới `ulimit -s 1024` — một stack 1 MB. Một chuỗi lời gọi thật sâu 1M với ~48 byte/frame sẽ cần ~48 MB; vòng lặp chỉ vừa trong vài kilobyte. Điều này CHỨNG MINH mức dùng stack là hằng số bất kể độ sâu đệ quy.
4. Trình thông dịch chạy cùng độ sâu mà không có `RecursionError` (trampoline), cho kết quả giống hệt từng byte (differential).

Xem `examples/fibonacci.hls` cho mục tiêu nghiệm thu và `tests/ok/feat_stage31_tail.hls` cho ma trận tính năng (nhiều vị trí đệ quy cuối, accumulator float / bool, một vòng `while` cùng tồn tại với vòng đệ quy cuối, một guard panic-literal, các lượt chạy sâu 50.000 qua cả hai backend).

---

## 31. Chế độ Freestanding

`#![freestanding]` biến toàn bộ chương trình thành một crate freestanding: không libc, không lời gọi OS, không `std`, điểm vào là `_start`. Đây là stage đầu tiên của Giai đoạn VI (nền tảng phát triển OS) — ngôn ngữ có được các capability mà tác giả OS cần, trong khi ngôn ngữ hosted không đổi.

```hls
#![freestanding]

fn fib(n: int) -> int {
    if n < 2 {
        return n
    }
    return fib(n - 1) + fib(n - 2)
}

fn main() -> int {
    return fib(10)   # the exit code IS the output (no I/O exists here)
}
```

### 31.1. Ba ranh giới (đều được thực thi tĩnh)

**Ranh giới module.** `import "std.*"` bị từ chối — chỉ `core.*` (Stage 78) và các import tương đối là được phép. Lý do: mọi module `std` có thể giả định sự hiện diện của một host; các module `core` được kiểm toán để không giả định gì.

**Ranh giới host.** Các khối `extern "C"` / `extern "js"` bị từ chối — mã freestanding không thể gọi vào một host vốn không tồn tại.

**Ranh giới capability.** Mọi mệnh đề `uses` đều bị từ chối — mọi hàm phải thuần. Các builtin có hiệu ứng (`println`, `read_file`, `clock_ms`, `rand_int`, `spawn`, ...) còn lại không thể truy cập: không có capability được khai báo, phép kiểm tra tập con hiện có sẽ từ chối mọi vị trí gọi.

### 31.2. Danh sách cấm của thư viện float

Prelude C freestanding không cung cấp snprintf, không strtod, không libm — nên các builtin hạ xuống chúng bị từ chối tại thời điểm kiểm tra (trong CẢ HAI trình biên dịch, với cùng thông điệp):

- 24 builtin `math_*` dựa trên libm (`math_sin` … `math_lgamma`);
- `float(s: str)`, `str.to_float()`, `str(float)`, `float.to_str()`;
- `float % float` (hạ xuống `fmod`).

Mọi thứ float khác vẫn sẵn dùng: `+ - * /`, các phép so sánh, các phép ép kiểu `int`↔`float`, `float.to_int()`, `int.to_str()` (tự viết bằng `%lld`, chính xác với mọi int64), và bốn vị từ `math_isnan` / `math_isinf` / `math_isfinite` / `math_signbit` (các phép kiểm tra bit chính xác trong prelude, không cần libm).

### 31.3. Hợp đồng runtime freestanding

Backend C sinh một đơn vị dịch freestanding thay cho đơn vị dịch hosted:

- **Header:** chỉ `<stdint.h>`, `<stdbool.h>`, `<stddef.h>` (tất cả đều freestanding theo C11 §4). Không `<stdio.h>`, không `<stdlib.h>`, không `<pthread.h>`.
- **Heap:** một bump arena tĩnh 1 MiB đỡ cho `malloc`/`calloc`/`realloc` (`free` là no-op). Kích thước cấp phát nằm trong một header 8 byte để `realloc` sao chép được nội dung cũ; OOM và tràn kích thước thì trap. Việc thu hồi bị trì hoãn sang `core.alloc` (Stage 79) — một chương trình freestanding hôm nay vượt quá 1 MiB phải được tái cấu trúc, một cách ồn ào (một trap) thay vì âm thầm.
- **Panic:** `hl_die` / `hl_die_at` / `hl_panic` trap (`__builtin_trap`) — không có stderr và không có `exit(101)` khi không có OS. Stage 81 (`#[panic_handler]`) làm cho điều này có thể được người dùng ghi đè.
- **Điểm vào:** `void _start(void)` gọi `main` của HLS, rồi thoát qua một syscall thô (x86-64: `rax=60`; AArch64: `x8=93`; RISC-V: `a7=93`; các kiến trúc khác trap sau khi main trả về).
- **Công thức liên kết:** `gcc -O2 -ffreestanding -nostdlib -ffunction-sections -fno-stack-protector -Wl,--gc-sections`. Thu gom rác section loại bỏ các hàm runtime chết chỉ-dành-cho-hosted (IO file, socket, pthread, wrapper libm) trước khi phân giải ký hiệu chưa định nghĩa — chỉ các hàm thuần được chạm tới mới cần được phân giải, và chúng được phân giải qua prelude.

`--pgo-generate` bị từ chối ở chế độ freestanding (không có atexit/file-IO cho profile).

### 31.4. Quy tắc thuộc tính (dùng chung với §32)

- `#![freestanding]` / `#![no_std]` là hai thuộc tính crate duy nhất. Tên lạ, trùng lặp, và vị trí đặt sau bất kỳ item nào đều là lỗi biên dịch (trong cả hai trình biên dịch, thông điệp giống hệt từng byte trừ phần định dạng).
- Thuộc tính crate chỉ được tôn trọng khi đến từ file vào chính — một dependency khai báo chúng sẽ bị từ chối.
- `#![freestanding]` kéo theo `#![no_std]`.

`boot.py --audit` báo cáo chế độ crate (`std` / `#![no_std]` / `#![freestanding]`).

---

## 32. `no_std` + họ module `core`

`#![no_std]` vô hiệu hóa `std` đúng như `#![freestanding]`, nhưng giữ lại libc hosted: backend C vẫn sinh `main` và liên kết bình thường. Đây là chế độ dành cho các chương trình không được PHỤ THUỘC vào thư viện chuẩn hosted (kernel, bootloader, ứng dụng UEFI liên kết ở dạng này) trong khi vẫn chạy trên một host để kiểm thử.

```hls
#![no_std]

import "core.option"
import "core.result"

fn parse_port(s: str) -> Result[int, str] {
    let r: Result[int, str] = parse_int(s)
    if result_is_err(r) {
        return Result.Err(result_unwrap_err(r))
    }
    return Result.Ok(result_unwrap(r))
}

fn main() -> int {
    return result_unwrap_or(parse_port("8080"), 1)
}
```

### 32.1. Các module `core`

| Module | Nội dung |
|--------|----------|
| `core.option` | `enum Option[T]` + `option_unwrap` / `unwrap_or` / `is_some` / `is_none` |
| `core.result` | `enum Result[T, E]` + `unwrap` / `unwrap_or` / `unwrap_err` / `is_ok` / `is_err` + `parse_int` (phân tích số nguyên không panic) |
| `core.iter` | `struct ListIter[T]` + `list_iter` / `iter_next` / `iter_has_next` / `iter_remaining` / `iter_count` / `iter_sum_int` |
| `core.clone` | `clone_list_of` / `clone_some` / `clone_map_of` + quy ước phương thức `clone_of` |
| `core.eq` | `eq_list_int` / `eq_list_str` / `eq_list_bool` / `eq_option_int` / `eq_option_str` / `eq_map_str_int` + quy ước phương thức `eq_of` |

Mọi module đều là HLS thuần (`no_std`-clean: không `uses`, không import `std`, không `extern`). `core.iter` chỉ import `core.option`; `core.clone` / `core.eq` chỉ import `core.option`.

### 32.2. Quy ước, chưa phải trait

HLS chưa có trait dispatch (`trait` vẫn còn là từ dự trữ) và các khối `impl` generic chưa được hỗ trợ — nên `Iterator`, `Clone` và `Eq` được phát hành dưới dạng các quy ước được ghi nhận trên các hàm generic tự do và phương thức cụ thể (cùng quy ước "monomorphic helpers" mà `std.tui` dùng cho `Widget`):

- **Iterator:** một iterator là một struct giữ con trỏ duyệt của nó; `iter_next` sinh ra `Option[T]` (`None` = đã cạn).
- **Clone:** một kiểu có ngữ nghĩa sao-chép-giá-trị cung cấp `fn clone_of(self: T) -> T` trên struct cụ thể của nó.
- **Eq:** một kiểu so sánh được cung cấp `fn eq_of(self: T, other: T) -> bool`. Phép `==` generic trên một tham số kiểu bị từ chối (một `T` có thể không hỗ trợ so sánh), do đó có các helper cụ thể `eq_*`.

Khi dispatch xuất hiện, mỗi quy ước ánh xạ sang một trait, không đổi về tinh thần.

### 32.3. Tính hai mặt `core` vs `std`

`core.option` / `core.result` và `std.option` / `std.result` khai báo các kiểu `Option` / `Result` KHÁC NHAU (HLS không có cơ chế re-export) với API cố ý giống hệt — việc port chỉ là một thay đổi import một dòng, trừ `float_parse` (vắng mặt trong `core.result`: `str→float` không có cách hạ freestanding, §31.2). Không bao giờ import cả hai cách viết vào một chương trình (lỗi kiểu-trùng-lặp, chủ ý như vậy — ranh giới phải luôn nhìn thấy được).

`float %`, `str(float)`, `float.to_str()`, `str.to_float()` và 24 builtin libm bị từ chối ở chế độ `#![freestanding]` (§31.2) nhưng ĐƯỢC PHÉP ở chế độ `#![no_std]` (libc hiện diện).

## 33. `core.alloc` — giao thức Alloc

`core.alloc` là giao thức bộ cấp phát pluggable. Chữ ký trong roadmap là `trait Alloc { fn alloc(layout: Layout) -> Result[Ptr, AllocError]; fn dealloc(ptr: Ptr, layout: Layout) -> void; }`. HLS chưa có trait dispatch (§32.2), nên giao thức được phát hành dưới dạng các hàm TỰ DO cho từng kiểu bộ cấp phát cụ thể — cùng quy ước "monomorphic helpers" mà `core.iter` / `core.clone` / `core.eq` đã dùng. Khi các khối `impl` có tham số kiểu, mỗi `<type>_alloc` dưới đây trở thành `impl <Type> { fn alloc(...) }`, không đổi về tinh thần.

Module là HLS thuần, `no_std`-clean: chỉ import `core.option` + `core.result`, không `uses`, không `extern`, không `std.*`. Nó import được từ crate `#![no_std]` và `#![freestanding]` một cách như nhau (không đổi resolver — tiền tố `core.` đã thống nhất từ Stage 78).

```hls
#![no_std]

import "core.alloc"
import "core.result"

fn main() -> int {
    let a: BumpAlloc = bump_new(128)
    let l: Layout = result_unwrap(layout_new(16, 8))
    let p1: int = result_unwrap(bump_alloc(a, l))  # 0
    let p2: int = result_unwrap(bump_alloc(a, l))  # 16
    bump_reset(a)                                  # reclaim all
    if bump_used(a) != 0 { return 1 }
    if bump_peak(a) != 32 { return 2 }             # preserved
    return 0
}
```

### 33.1. Bề mặt giao thức Alloc

| Kiểu | Vai trò |
|------|------|
| `struct Layout { size, align }` | yêu cầu cấp phát (kích thước tính bằng byte, căn lề tính bằng byte — một lũy thừa hai dương ≤ 4096) |
| `enum AllocError { OutOfMemory, BadLayout, DoubleFree, OutOfRange }` | tập lỗi |
| `struct BumpAlloc { capacity, offset, peak, allocations }` | nhanh, đơn điệu, không thu hồi riêng từng phần tử |
| `struct PoolAlloc { block_size, block_count, free_list, in_use, allocations, peak }` | pool khối kích thước cố định với danh sách rảnh LIFO + phát hiện double-free O(1) |
| `struct NullAlloc { _marker }` | sentinel: luôn `Err(OutOfMemory)` (trường giữ chỗ là bắt buộc theo ngữ pháp) |
| `struct AllocStats { bytes_alloc, bytes_dealloc, allocations, deallocations, peak }` | helper hạch toán (KHÔNG phải một bộ cấp phát) |

Các helper Layout: `layout_new` (kiểm tra hợp lệ), `layout_for_words` (tiện ích cho các slot int64/con-trỏ căn lề 8 byte), `layout_pad_to` (bước stride mà bộ cấp phát bump tiến lên), `layout_align_up` (làm tròn một int bất kỳ lên một mức căn lề), `layout_resize` (tăng kích thước tại chỗ), `layout_size` / `layout_align` (accessor), `layout_is_power_of_two` (nguyên thủy kiểm tra hợp lệ).

BumpAlloc: `bump_new(capacity)` dựng, `bump_alloc(a, l)` trả về offset đã căn lề (con trỏ được làm tròn lên theo `l.align` trước khi ghi nhận, rồi tiến theo kích thước đã đệm), `bump_dealloc` là no-op (Ok(0) để tương đương về giao thức), `bump_reset` thu hồi toàn bộ vùng trong một lần, `bump_peak` và `bump_allocations` sống sót qua phép reset (mức cao nhất + số đếm xuyên các chu kỳ), `bump_full` báo cáo cạn dung lượng.

PoolAlloc: `pool_new(block_size, count)` khởi tạo danh sách rảnh sao cho lần cấp phát ĐẦU TIÊN trả về offset 0 (rồi `block_size`, `2*block_size`, ...), `pool_alloc` lấy một offset khối khỏi danh sách rảnh, `pool_dealloc` kiểm tra hợp lệ rằng offset nằm trong phạm vi, thẳng hàng theo khối, và hiện còn sống (nếu không thì `Err(OutOfRange)` / `Err(DoubleFree)`) rồi trả nó về danh sách rảnh. Các yêu cầu kích-thước-layout-lớn-hơn-khối và căn-lề-lớn-hơn-khối trả về `Err(OutOfMemory)`.

NullAlloc: `null_alloc_new()` dựng sentinel, `null_alloc_alloc` luôn trả về `Err(OutOfMemory)`, `null_alloc_dealloc` luôn trả về `Err(OutOfRange)`. Sentinel là điểm móc của bộ kiểm chứng cho Stage 91 (tính an toàn ngắt được kiểm chứng): một IRQ handler nhận một `NullAlloc` và bộ kiểm tra từ chối mọi đường mã gọi `*_alloc` trên nó (vì kết quả luôn là `Err` và người dùng phải khớp).

AllocStats: `stats_record_alloc(size)` cập nhật bộ đếm lũy kế, tăng số đếm cấp phát, và nâng mức đỉnh nếu số byte đang dùng vượt nó. `stats_record_dealloc(size)` cập nhật bộ đếm giải phóng lũy kế; mức đỉnh KHÔNG bị hạ (nó ghi lại mức cao nhất). `stats_current` là `bytes_alloc - bytes_dealloc` (một giá trị âm là chỉ dấu rò rỉ).

### 33.2. Về "con trỏ"

HLS chưa có kiểu con trỏ thô. Giá trị `int` mà `*_alloc` trả về là một ĐỊA CHỈ LOGIC — một offset byte vào một vùng nền do người dùng sở hữu (thường là một `list[int]` có kích thước bằng dung lượng của bộ cấp phát, hoặc một bảng bên được đánh chỉ số bằng offset trả về). Bộ cấp phát là một trừu tượng ghi chép thuần: nó phát các offset, theo dõi offset nào còn sống, và (với các bộ cấp phát có thu hồi) trả chúng lại trên `*_dealloc`. Các bất biến tính đúng đắn (không use-after-free, không double-free) được thực thi ở mức bộ cấp phát, không phải mức con trỏ. Một stage tương lai sẽ thêm các kiểu con-trỏ-thô `Ptr[T]` một khi bộ kiểm chứng chứng minh được các bất biến lifetime; cho đến lúc đó, hợp đồng địa-chỉ-logic vẫn là hợp đồng mà một bộ cấp phát bump trước-phân-trang của kernel tuân theo.

### 33.3. Về dealloc `void`

Chữ ký trong roadmap là `fn dealloc(...) -> void`. Module này thay vào đó trả về `Result[int, AllocError]` từ `*_dealloc`, vì bộ cấp phát pool có thể PHÁT HIỆN một double-free hoặc một con trỏ ngoài phạm vi tại thời điểm dealloc — âm thầm vứt thông tin đó đi sẽ là một lỗ hổng tính đúng đắn (một kernel double-free một frame trang thì phải panic, không phải tiếp tục). Giá trị thành công `Ok(0)` phản chiếu giá trị trả về `void`; người dùng không quan tâm trường hợp lỗi có thể `let _ = pool_dealloc(a, ptr, l)` và bỏ qua nó.

### 33.4. Thao tác bit qua builtin, không qua toán tử

HLS không có toán tử thao tác bit (`&`, `|`, `^`, `~`, `<<`, `>>`) trong ngữ pháp (lõi ngôn ngữ coi `int` là một int64 toán học chỉ với số học có kiểm tra, §7). Các helper `layout_is_power_of_two` và `layout_align_up` dùng các builtin `int_and` và `int_not`, vốn biên dịch thành đúng một phép toán C (không cần libc — chúng thuần và an toàn cho freestanding). Mẹo bit `n > 0 && int_and(n, n - 1) == 0` hoạt động vì một lũy thừa hai trong biểu diễn bù hai có đúng một bit được bật; trừ 1 xóa bit đó và bật tất cả các bit thấp hơn, nên AND hai số đó cho kết quả bằng không.

### 33.5. Tích hợp runtime (tương lai)

Lời hứa trong roadmap là `core` dùng bộ cấp phát do người dùng cung cấp cho `list[T]` và `map[K, V]`. Đây là một stage SAU: nó đòi một đăng ký `global_alloc` mà ngôn ngữ chưa thể diễn đạt nếu thiếu trait hoặc một builtin `register_alloc`. Điều `core.alloc` CHỨNG MINH ở đây là bản thân giao thức kết hợp được — mọi cấu trúc dữ liệu do người dùng định nghĩa nhận một bộ cấp phát đều có thể hoán đổi bump / pool / null phía sau cùng các vị trí gọi. "Bộ định tuyến yêu cầu" của `examples/alloc_demo.hls` (một phạm vi scratch đỡ bằng `BumpAlloc` + một bảng định tuyến đỡ bằng `PoolAlloc` với tái chế LIFO và phát hiện double-free) là hình dáng của tương lai: các cấu trúc dữ liệu do người dùng sở hữu, kết hợp được với mọi bộ cấp phát.

## 34. `core.mem` — bộ cấp phát trang vật lý + bảng trang

`core.mem` là nền tảng quản lý bộ nhớ: hai cấu trúc mà mọi kernel đều phải dựng trước khi có thể ánh xạ byte ảo đầu tiên của mình. Module là HLS thuần — 95 hàm, 3 struct (`FrameAlloc`, `PageTable`, `AddressSpace`), 1 enum (`MemError`), chỉ import `core.option` + `core.result` — nên nó `no_std`-clean và import được từ crate `#![freestanding]` một cách như nhau. Giống `core.alloc` (§33), module là một MÔ HÌNH GHI CHÉP trung thành: nó thực hiện cùng phép số học, kiểm tra hợp lệ và hạch toán như phần cứng, nhưng không bao giờ dereference một địa chỉ (HLS chưa có con trỏ thô). Pool `AddressSpace.tables` thay thế cho direct map mà một kernel thật dùng để chạm vào bảng trang của chính nó — `space_table_index(space, base)` tìm một bảng theo địa chỉ vật lý của frame của nó.

### 34.1. Hình học trang và địa chỉ canonical

`mem_page_size()` là 4096, `mem_huge_page_size()` là 2 MiB (độ phủ của một PT đầy đủ, 512 trang), và các helper `mem_is_page_aligned` / `mem_is_huge_aligned` / `mem_page_align_up` / `mem_page_count` / `mem_pages_to_bytes` diễn đạt phép số học thông thường. Căn lề là một thuộc tính BIT-THẤP: các địa chỉ ảo canonical nửa-cao là các int64 âm (base text của kernel `0xFFFFFFFF80000000` là `-2147483648` dưới dạng int64) và vẫn thẳng hàng theo trang một cách chính đáng, nên các helper căn lề che bit mà không kiểm tra dấu. Các nơi gọi xử lý địa chỉ VẬT LÝ tự thêm phép kiểm tra `>= 0` tường minh (`frame_new`, `pte_new`).

Phép phân rã địa-chỉ-ảo đi theo phân trang bốn cấp của x86-64: `vaddr_pml4_index` / `vaddr_pdpt_index` / `vaddr_pd_index` / `vaddr_pt_index` trích bốn trường chỉ số 9 bit bằng phép dịch phải LOGIC `int_shr` (vốn thao tác trên mẫu bit không dấu, nên các địa chỉ nửa-cao âm được phân rã đúng), và `vaddr_page_offset` / `vaddr_huge_offset` trích các offset trong-trang 12 bit và 21 bit. `vaddr_is_canonical` hiện thực trọn vẹn quy tắc dạng-canonical — các bit 63..48 phải bằng bit 47 — bằng một phép dịch số học: `int_sar(v, 47)` là `0` cho nửa thấp, `-1` cho nửa cao, và không là cả hai với một địa chỉ nằm trong lỗ canonical 2^47. Mọi điểm vào của phép ánh xạ đều từ chối địa chỉ không-canonical đúng nơi CPU sẽ phát lỗi.

### 34.2. Định dạng PTE

Các mục dùng bố cục x86-64 thật: các bit cờ 0..8 (PRESENT, WRITABLE, USER, PWT, PCD, ACCESSED, DIRTY, HUGE/PS, GLOBAL), địa chỉ vật lý (hoặc bảng-tiếp-theo) ở các bit 12..51 — toàn bộ độ rộng địa chỉ vật lý kiến trúc 52 bit, được `pte_new` thực thi đối chiếu với `pte_addr_limit()` — và NO_EXECUTE ở bit 63. Vì bit 63 là bit dấu của một int64, `pte_flag_no_execute()` là INT64_MIN và mọi mục mang NX là một int64 ÂM; các accessor coi các mục là mẫu bit không dấu (`int_and` / `int_shr`), nên NX khứ hồi trên cả hai backend. Hai hệ quả được test tường minh (§34.5): `pte_address` là một phép che thuần (địa chỉ được lưu không dịch, 12 bit thấp bằng không theo quy tắc căn lề), và không bước duyệt nội bộ nào được dùng một sentinel mục-âm (xem §34.4).

HLS không có hằng số mức module, nên mỗi cờ là một hàm thuần (`pte_flag_present()`, `pte_flag_writable()`, ...) — cùng quy ước mà `std.bits` dùng cho `bits_pow2`. `pte_new(paddr, flags)` kiểm tra hợp lệ việc căn lề, giới hạn 2^52, và việc `flags` nằm trong `pte_flags_known_mask()` (các bit 0..8 cộng bit 63), trả về `MemError.BadAlignment` / `OutOfRange` / `BadFlags` theo thứ tự tương ứng. `pte_set_flags` / `pte_clear_flags` lập và gỡ cờ mà không đụng vào trường địa chỉ.

### 34.3. FrameAlloc — bộ cấp phát trang vật lý

Một bộ cấp phát bitmap trên MỘT vùng vật lý `[base, base + frame_count * 4096)`; `used[i]` là true khi frame i đang được cấp phát hoặc đặt trước. Các chính sách là tất định (và vì thế test được theo kiểu differential):

- `frame_alloc_one` — quét first-fit từ frame 0.
- `frame_alloc_run(count)` — dải rảnh LIÊN TIẾP first-fit (sự liền kề kiểu DMA).
- `frame_alloc_huge` — dải 512-frame first-fit mà ĐỊA CHỈ VẬT LÝ của nó thẳng hàng 2 MiB. Cái thẳng hàng quan trọng là địa chỉ, không phải chỉ số frame: với base vùng 0x100000, ứng viên đầu tiên là frame có chỉ số 256, vì CPU yêu cầu chính base vật lý của huge page phải thẳng hàng 2 MiB. Đây là nơi ghi chú Stage 80 của `core/alloc.hls` ("các mức căn lề lớn hơn thuộc về huge page") đáp xuống.
- `frame_free(addr, count)` — mọi chế độ thất bại là một lỗi kernel riêng biệt: `BadRange` (count <= 0), `BadAlignment` (địa chỉ lệch lề), `OutOfRange` (ngoài vùng hoặc vượt điểm cuối của nó), `DoubleFree` (một frame bất kỳ trong dải đã tự do).
- `frame_reserve(addr, count)` — đánh dấu các lỗ firmware/ACPI/MMIO là đang dùng trước mọi phép cấp phát; đặt trước hai lần thất bại với `InUse`. Các phép đặt trước nâng `peak` (chúng ghim bộ nhớ thật) nhưng không nâng `allocations`.

Phần hạch toán phản chiếu `AllocStats` của `core.alloc`: `allocations`/`frees` đếm các phép toán thành công, `peak` ghi lại mức cao nhất của số frame đã dùng.

### 34.4. AddressSpace — quá trình duyệt 4 cấp

`PageTable` là 512 mục int64 cộng base vật lý của frame của nó; `AddressSpace` giữ PML4 gốc (đăng ký bằng `space_new(root_base)`) và pool `tables: list[PageTable]`. Pool là direct map của mô hình: các bước duyệt phân giải một con trỏ con bằng cách tra `pte_address(entry)` trong pool.

`space_map(fa, space, vaddr, paddr, pages, flags)` ánh xạ các trang 4-KiB, dựng các bảng trung cấp theo nhu cầu — cùng kiểu duyệt-và-dự mà bộ ánh xạ boot sớm của một kernel thực hiện, với các frame bảng được cấp phát TỪ FrameAlloc để bên gọi thấy chi phí thật của phép ánh xạ (`frame_used_count` sau một phép ánh xạ lên vùng mới là gốc + 3 bảng). Việc cài đặt có hai lượt, và khác biệt ấy chính là câu chuyện an toàn:

1. **Chuẩn bị** — kiểm tra hợp lệ mọi trang (canonical, không có lá present, không có lá huge chắn đường) và ĐẾM chính xác các bảng trung cấp còn thiếu. Vì các trang tiến tuần tự, các khóa bảng `(a)`, `(a,b)`, `(a,b,c)` không giảm theo thứ tự từ điển, nên mỗi khóa chỉ có thể lặp liền kề — cách đếm "khi khóa đổi, nếu còn thiếu" đếm mỗi bảng thiếu đúng một lần, và một bảng tổ tiên thiếu tự động lan xuống các bộ đếm hậu duệ (bước duyệt chỉ báo các cấp mà tổ tiên của chúng đã present).
2. **Cài đặt** — duyệt lại và dựng (`space_ensure_table`), rồi ghi các lá bằng `pte_new(paddr + i*4096, flags | PRESENT)`.

Nếu số bảng đếm được vượt `frame_free_count(fa)`, phép ánh xạ thất bại với `OutOfFrames` TRƯỚC khi lượt hai chạm vào bất cứ điều gì: **thất bại là nguyên tử** — một phép ánh xạ OOM để lại không gian địa chỉ và bộ cấp phát đúng như lúc bắt đầu (được bộ test nghiệm thu thăm dò tường minh). Các bảng trung cấp được liên kết PRESENT|WRITABLE (cộng USER khi các cờ của lá yêu cầu truy cập người dùng — gỡ bit người dùng giữa đường sẽ gây lỗi tại cấp còn thiếu) và không bao giờ NX.

`space_translate(space, vaddr) -> Option[int]` là phép tra thuần: địa chỉ vật lý kèm offset trong-trang hoặc trong-huge-page, hoặc `None` khi một cấp bất kỳ vắng mặt. Một nét tinh tế của mô hình: mẫu-out của bước duyệt giữ trạng thái present của lá trong một ô RIÊNG (`found[4]`) vì một sentinel "-1 nghĩa là vắng mặt" sẽ không phân biệt được với một lá hợp lệ mang NX (mục âm) — các base bảng là vật lý và không âm, nên sentinel vẫn an toàn cho chúng. `space_unmap` / `space_unmap_huge` bắt cặp chặt với các API map tương ứng của chúng (băng qua nhỏ/huge là `NotMapped`), zero các mục theo phong cách Linux, và giữ nguyên các frame bảng đã cấp phát (thu hồi chúng cần câu chuyện lifetime của Stage 82+). `space_protect` đặt lại cờ cho các lá nhỏ hiện có (ngữ nghĩa mprotect: địa chỉ được giữ, cờ được dựng lại, PRESENT bị ép) — nguyên thủy W^X. `mem_identity_map` và `mem_map_bytes` bọc `space_map` cho hai thành ngữ boot (ảo == vật lý, và các vùng cỡ-byte được làm tròn lên thành trang trọn).

### 34.5. Những gì các test chứng minh

`tests/ok/feat_stage80_mem.hls` chạy 161 khẳng định đánh số trên trình thông dịch VÀ dưới dạng nhị phân native (hosted và `-nostdlib` — các mã thoát phải khớp, theo quy ước differential): từ chối lỗ-canonical tại ±2^47, phép phân rã KT (PML4[511]/PDPT[510]), các giá trị bit cờ kể cả NX là INT64_MIN, phát hiện double-free và sử dụng sai phép đặt trước, tái sử dụng first-fit một frame đã giải phóng, thẳng hàng địa chỉ huge-frame đối với base vùng bị dịch, bất biến nguyên-tử-OOM, các vòng khứ hồi translate/unmap/protect, và các offset huge-page. `examples/mem_demo.hls` kết hợp toàn bộ bề mặt thành một câu chuyện boot — chiếm vùng, đặt trước lỗ firmware, ánh xạ đồng nhất kernel thấp, text read-only nửa-cao, cửa sổ dữ liệu W^X direct-map, một cửa sổ thiết bị 2 MiB, khóa chốt — và khẳng định phần hạch toán cuối: 1 đặt trước + 1 gốc + 9 frame bảng + 512 huge = 523 frame đã dùng, 4 phép map, 1 phép unmap, 0 thất bại.

## 35. `core.panic` + `#[panic_handler]`

Stage 81 trao cho kernel chiến lược panic của chúng: cái gì chạy khi mọi thứ khác đã thất bại. Nó có hai nửa — một thư viện HLS thuần (`core/panic.hls`: `PanicInfo`, `PanicAction`, `PanicLog`, `panic_check`) và một điểm móc của ngôn ngữ (thuộc tính hàm `#[panic_handler]`) định tuyến mọi panic runtime qua mã người dùng trước khi đến hành động mặc định. Module `no_std`-clean (không import gì — chỉ ngôn ngữ lõi) và import được từ crate `#![freestanding]` một cách như nhau.

```hls
#[panic_handler]
fn panic_handler(msg: str) -> void uses IO {
    println("kernel panic: " + msg)   # hosted: log over IO
}

fn main() -> int uses IO {
    let _: int = panic("demo fault")  # handler runs, then exit 101
    return 0
}
```

### 35.1. Hợp đồng của handler

`#[panic_handler]` đánh dấu panic handler duy nhất của chương trình:

- Đúng một cho mỗi chương trình (một bản trùng là lỗi biên dịch nêu tên cả hai hàm — điểm móc native là một con trỏ hàm duy nhất).
- Một `fn` ở bậc cao nhất, không generic, không extern, có đúng một tham số `str` (thông điệp panic) và trả về `void`. Phương thức, generic, sai số lượng tham số, tham số không phải `str` và kiểu trả về không phải `void` đều là lỗi biên dịch, trong cả hai trình biên dịch với thông điệp giống hệt từng byte trừ phần định dạng.
- `#[panic_handler]` và `#[irq_handler]` loại trừ lẫn nhau (một handler phải trả về bình thường; một frame ngắt trả về qua IRETQ).
- Hiệu ứng do chế độ crate chi phối, không phải do Stage 81: một handler hosted có thể khai báo `uses IO` / `uses Exit` (ghi lỗi, chọn hành động dừng); một handler `#![no_std]` / `#![freestanding]` không hiệu ứng theo các lệnh cấm chế độ hiện có và ghi vào một `PanicLog`.

Lời gọi: handler chạy MỘT LẦN cho mỗi panic với thông điệp panic, rồi hành động mặc định vẫn tiếp tục (hosted: báo cáo lên stderr + `exit(101)`; freestanding: `__builtin_trap`). Một handler muốn một hành động dừng khác sẽ tự gọi `exit(code)` (hosted) — phép thoát lan truyền và thắng. Handler nhận thông điệp trần trong mọi chế độ (thống nhất qua hosted / freestanding, nên cùng một handler quan sát cùng một đầu vào trên cả hai backend); vị trí nguồn nằm lại trong báo cáo mặc định.

### 35.2. Tính tái nhập và quyền sở hữu

Hai mối nguy, cả hai đều đã được đóng:

- **Tính tái nhập.** Handler chạy trong khi runtime đã giữa chừng panic (bộ cấp phát có thể đã hỏng). Một panic lồng bên trong handler — kể cả OOM khi bọc thông điệp — rơi thẳng xuống hành động mặc định thay vì đệ quy (native: chốt canh `hl_in_panic`, được dựng lên TRƯỚC khi thông điệp được bọc; trình thông dịch: cờ `_in_panic_hook` với cùng kỷ luật). Một handler lỗi không bao giờ che được lỗi gốc.
- **Quyền sở hữu.** Handler sau biên dịch nhận quyền sở hữu tham số `str` của nó (thuộc tính cleanup giải phóng nó khi trả về). Điểm móc native vì vậy luôn truyền một BẢN SAO (`hl_str_from(msg->data, msg->len)`); chuỗi của bên gọi — vốn báo cáo mặc định in sau đó — không bị đụng tới. (Trình thông dịch không cần bản sao: chuỗi Python được thu gom rác.)

Các panic của tác vụ nền (combinator stream trên các thread lao động) bỏ qua điểm móc và dừng trực tiếp, giống như các ngắt đến trong một ngữ cảnh mà handler không thể sở hữu. Backend LLVM và wasm giữ hành động mặc định trong stage này; phép ghi đè nối vào backend C (native + freestanding).

### 35.3. Bề mặt `core.panic`

| Mục | Vai trò |
|------|------|
| `struct PanicInfo { message, file, line }` | bản báo cáo lỗi (`file` rỗng hoặc `line` không dương = không có vị trí; dòng âm bị từ chối) |
| `panic_format(info)` | hiển thị `"msg (at file:line)"` khi có vị trí, nếu không thì thông điệp trần |
| `enum PanicAction { Trap, Exit, Reboot }` | chính sách dừng, với `panic_action_name` + `panic_action_code` (Trap/Exit → 101, Reboot → 0 để một supervisor khởi động lại image) |
| `panic_default_code()` | 101 — mã dừng mặc định của runtime |
| `struct PanicLog { entries, capacity, dropped }` | vòng hậu kiểm có giới hạn: đẩy khi đầy sẽ loại phần tử cũ nhất (FIFO) và đếm phần mất trong `dropped`; đọc ngoài phạm vi thì panic; `panic_log_clear` giữ nguyên dung lượng |
| `panic_check(cond, msg)` | helper bất biến (`if !cond { panic(msg) }`) |

Dưới `--lto`, handler được đánh gốc tường minh (`lto_reachable`): nó chỉ được chạm tới qua con trỏ `hl_panic_hook`, thứ mà đồ thị lời gọi của bộ kiểm tra không nhìn thấy — thiếu gốc, pha A sẽ loại thân của một handler không bao giờ được gọi trực tiếp. Các điểm vào (`_start` / `main`) trang bị điểm móc trước khi bất kỳ mã người dùng nào chạy; chương trình không có handler để nó là NULL và ứng xử đúng như trước.

### 35.4. Những gì các test chứng minh

`tests/ok/feat_stage81_panic.hls` chạy 58 khẳng định đánh số trên trình thông dịch VÀ dưới dạng nhị phân native (hosted và `-nostdlib`): hình học info, chuỗi định dạng, mã hành động, thứ tự loại bỏ của log, đếm phần bị bỏ, xóa rồi dùng lại, và phía thành công của `panic_check` — cộng thêm chính thuộc tính đó (một handler không hiệu ứng mà bộ kiểm tra chấp nhận và cả hai backend đều nối vào). `make panic-acceptance` (7 phần) chứng minh các đường kích hoạt: trình thông dịch và các nhị phân native in dấu hiệu của handler TRƯỚC báo cáo mặc định (exit 101), một handler `exit(42)` thắng trên cả hai backend, một panic lồng trong handler vẫn báo cáo lỗi gốc, và ba chương trình fail (`dup`, `bad_sig`, `bad_ret`) bị từ chối bởi boot VÀ bộ kiểm tra self-hosted với cùng thông điệp `panic_handler`.

## 36. Kích thước stack tất định + guard page

Stage 82 trao cho kernel kỷ luật stack của chúng: stack lớn bao nhiêu, tại sao nó không thể lớn lên, và điều gì xảy ra khi một tác vụ chạm vào trang nằm ngay dưới nó. Nó có ba nửa — một thư viện HLS thuần (`core/stack.hls`) mô hình hóa vùng mà một kernel dựng, một bảo đảm của ngôn ngữ (thuộc tính crate `#![stack_size(N)]`) biến chuỗi stack xấu nhất của toàn bộ chương trình thành một sự thật được kiểm tra, và một phần nối runtime (các stack tác vụ của backend C) ghim các stack thread thật vào một kích thước tất định cùng một guard page thật. Module không import gì — không phụ thuộc `core.*` nào, giống `core/panic.hls` — nên import được từ crate `#![no_std]` và `#![freestanding]` một cách như nhau, và các thất bại guard của nó panic theo đường Stage 81 (một `#[panic_handler]` quan sát một cú chạm guard như mọi lỗi khác).

```hls
#![stack_size(4096)]   # the whole-program budget, verified statically

import "core.stack"

fn main() -> int uses IO {
    # Plan a task stack from the workload: 64-byte worst frame,
    # depth 1, one page of slack, one guard page, top at 1 MiB.
    let cfg: StackConfig = stack_plan_new(64, 1, 1, 1048576)
    println("usable: " + stack_usable_bytes(cfg).to_str())
    let last: int = stack_probe(cfg, stack_usable_bytes(cfg))  # ok
    let _: int = stack_probe(cfg, stack_usable_bytes(cfg) + 1) # guard page hit
    return 0
}
```

### 36.1. Ngân sách tĩnh: `#![stack_size(N)]`

Thuộc tính mức crate (chỉ được phân tích cú pháp ở đầu file vào chính, nhiều nhất một lần, giống `#![freestanding]`/`#![no_std]`) khai báo ngân sách stack tất định của chương trình tính bằng byte. Bộ kiểm tra — cả hai trình biên dịch, với thông điệp giống hệt từng byte — sau đó chứng minh nó:

- **Ước lượng frame.** Frame xấu nhất của mọi hàm là một cận trên bảo thủ cho những gì gcc có thể sinh với mã nguồn đúng kiểu: 32 byte chi phí cơ bản, 8 byte cho mỗi tham số và mỗi slot `let`, 16 byte cho mỗi vị trí gọi (spill caller-saved + địa chỉ trả về), 16 byte cho mỗi vòng `for` — cùng bộ ước lượng mà thuộc tính `#[stack_size(N)]` theo-fn (mục 27) đã dùng từ Stage 28. Các toán hạng `asm!` không được mô hình hóa (nằm trong thanh ghi theo ABI).
- **Đồ thị lời gọi.** Phân tích duyệt cùng các cạnh mà fixpoint của effects tiêu thụ: các hàm và phương thức của người dùng, cộng các nút tổng hợp `@default.<Struct>` mà biểu thức mặc định của chúng được đánh giá bên trong frame đang dựng (chi phí riêng của chúng là 0, các hàm chúng gọi nối dài chuỗi). Hàm extern đóng góp 0 — stack của hàm được gọi bên C là chuyện của thế giới C; số hạng 16-byte-vị-trí-gọi của bên gọi đã phủ phần chuyển tiếp. Hàm generic giữ một nút cho mỗi khóa khai báo: mọi kiểu hạ thành một vô hướng 8 byte, nên một frame không bao giờ phụ thuộc phép thay thế.
- **Đệ quy bị từ chối.** Một chu trình trong đồ thị lời gọi nghĩa là độ sâu chuỗi phụ thuộc đầu vào — không ngân sách tĩnh nào có thể chặn nó, nên mọi chu trình đều là lỗi biên dịch nêu tên chu trình (`a -> b -> a`). Các fn `#[tail_call]` biên dịch thành vòng lặp, nhưng ngân sách là một phân tích lời-gọi-thường: một fn đệ quy cuối vẫn lập nên chu trình ở đây. Hãy chặn đệ quy hoặc bỏ ngân sách.
- **Chuỗi xấu nhất phải vừa.** Chuỗi dài nhất (DFS có memoize, duyệt theo thứ tự sắp xếp để đường dẫn được báo cáo là tất định — quá trình bootstrap tự biên dịch phải giữ nguyên từng byte) được so với N; chương trình vượt ngân sách nêu tên chuỗi và phần vượt. `--audit` (boot) và báo cáo thống kê `-O` (hlc) in chuỗi xấu nhất đã kiểm chứng của crate.

Vì bộ ước lượng là một cận trên, `estimate <= chain <= N` có tính bắc cầu: mức dùng stack của chương trình sau biên dịch bị chặn bởi N trên mọi đường thực thi có hồi kết. Đó là ý nghĩa của "kích thước stack tất định" ở đây — cùng một mã nguồn luôn cấp phát cùng một stack, và không đầu vào nào có thể đẩy nó xa hơn.

Việc kiểm tra `#[stack_size(N)]` theo-fn giờ được thực thi bởi CẢ HAI trình biên dịch. Stage 28 phát hành nó chỉ cho native; boot từng phân tích cú pháp thuộc tính và âm thầm bỏ qua cận (một chương trình boot chấp nhận, hlc từ chối). Stage 82 chuyển bộ ước lượng sang bộ kiểm tra boot và khép lại khoảng trống đó.

### 36.2. Bề mặt `core.stack`

| Mục | Vai trò |
|------|------|
| `stack_page_size()` / `stack_page_align` / `stack_page_align_up` / `stack_pages_for` | phép số học trang 4-KiB (đầu vào âm thì panic — không tồn tại dạng thẳng-lề của một địa chỉ âm) |
| `struct StackConfig { top, size, guard_pages }` | bức tranh vùng: các byte dùng được, thẳng lề theo trang, mọc xuống từ `top`, các guard page bên dưới; `stack_config_new` kiểm tra hợp lệ cả ba bất biến (kích thước thẳng lề dương, ≥ 1 guard page, `top` thẳng lề và đủ cao) |
| `stack_usable_bytes` / `stack_guard_bytes` / `stack_total_footprint` / `stack_bottom` / `stack_guard_base` | hình học (base guard = địa chỉ được ánh xạ thấp nhất) |
| `enum StackFault { None, GuardPage, BadOffset }` | kết luận của phép dò, với `stack_fault_name` (log serial) và `stack_fault_code` (0/1/2, theo thứ tự khai báo — enum được khớp, không được so sánh) |
| `stack_offset_valid` / `stack_classify_offset` | phép phân loại không-panic (offset trong [1..size] là dùng được; size < offset ≤ size + guard = guard page) |
| `stack_probe` / `stack_try_probe` | mô hình ghi: địa chỉ, hoặc panic guard-page ("stack overflow: guard page hit at offset N"); dạng try trả về -1 thay vì panic |
| `stack_remaining` / `stack_has_overflow` | các vị từ mức-cao-nhất (remaining từ chối các offset vượt ra ngoài vùng) |
| `stack_frame_cost` / `stack_chain_bytes` / `stack_max_depth` / `stack_chain_fits` | mô hình chi phí, phản chiếu chính xác các hằng số của bộ ước lượng trong bộ kiểm tra, để kế hoạch và chứng minh khớp nhau |
| `stack_plan_new` | khối-lượng-công-việc → config: chuỗi + một trang dự phòng vô điều kiện (các frame ngắt, phần đệm ABI), làm tròn theo trang |
| `stack_canary_value` / `stack_canary_ok` | canary 0x5A5A..A5 (6510615555426900570): một ô bị xáo trộn bị bắt trước khi giá trị bị hỏng kịp có ý nghĩa |

Các hàm dò là bản sinh đôi phần mềm của MMU: một phép ghi tại `top - offset` được phân loại đúng theo cách phần cứng phân loại địa chỉ, và kết luận guard panic với thông điệp mà một bộ xử lý lỗi lẽ ra sẽ in — được định tuyến qua đường panic Stage 81, nên một `#[panic_handler]` thấy "stack overflow: guard page hit at offset N" như mọi lỗi kernel khác.

### 36.3. Runtime: stack tác vụ tất định + một guard page thật

Trong backend C, mọi thread tác vụ được sinh (`spawn`, `async_spawn`, `async_spawn_stream`, `async_spawn_take`, `stream_merge`) đều được tạo qua `hl_thread_start`, vốn ghim `pthread_attr_setstacksize` vào `HL_TASK_STACK_BYTES` (1 MiB dùng được) và `pthread_attr_setguardsize` vào `HL_TASK_GUARD_BYTES` (4 KiB) — glibc ánh xạ guard PROT_NONE, nên phép ghi tràn đầu tiên sẽ chịu lỗi ngay trên guard thay vì âm thầm phá hủy bất kỳ ánh xạ nào mà bộ cấp phát đặt cạnh stack. Hai thuộc tính hệ quả:

- **Tính tất định.** Stack mặc định của glibc thay đổi theo `ulimit -s`, ABI, và máy; N tác vụ giờ chiếm đúng N × (1 MiB + 4 KiB) stack trên mọi host, nên dấu chân bộ nhớ của tác vụ tái lập được.
- **Kiềm chế.** Một tràn là một lỗi tại một địa chỉ đã biết (guard page), không phải một phép ghi vào hàng xóm — bản sinh đôi runtime của hợp đồng `stack_probe`, và cùng hình dáng mà một kernel dành cho một stack IRQ.

Một tác vụ mà crate cấp Halis của nó đã qua `#![stack_size(N)]` với N ≤ 1 MiB không thể chạm tới guard bằng mã HLS (chuỗi xấu nhất của nó được chứng minh nhỏ hơn ngân sách, vốn nhỏ hơn stack); guard vì vậy canh chống những thứ mà phân tích tĩnh không mô hình hóa — đệ quy bên trong của một lời gọi thư viện C, các frame của một hàm FFI được gọi, một khối `asm!` hỏng. Trên Linux x86-64 hosted, runtime còn cài một bộ xử lý lỗi: một lỗi do kernel phát ra trong phạm vi 64 KiB quanh con trỏ stack của thread gây lỗi — điểm cuối của stack, bất kể là guard page hay giới hạn stack của thread chính — trở thành `panic: stack overflow` của §11, exit 101, còn mọi lỗi khác được trả về cho cách xử lý trước đó. Bộ xử lý chạy trên một stack tín hiệu thay thế: một khối tĩnh cho thread chính, và cho mỗi tác vụ một khối 32 KiB lấy từ một danh sách rảnh toàn-tiến-trình lúc vào tác vụ và trả lại lúc ra, để stack tác vụ giữ trọn `HL_TASK_STACK_BYTES` của nó. Backend freestanding giữ ngữ nghĩa panic `__builtin_trap` của Stage 77: bootloader sở hữu stack khởi động, và việc đặt các guard page của một tác vụ chính là công việc kernel mà `core.stack` cho phép tác giả của nó hoạch định.

### 36.4. Những gì các test chứng minh

`tests/ok/feat_stage82_stack.hls` chạy 69 khẳng định đánh số trên trình thông dịch VÀ dưới dạng nhị phân native (hosted và `-nostdlib`): số học trang, hình học config + phía thành công của mọi phép kiểm tra hợp lệ, phân loại offset (kể cả các biên 1 / size / size+1 / điểm cuối guard), các phép dò và vị từ, phép tính chi-phí-frame và chuỗi, hoạch định (kể cả độ sâu 0), tên + mã lỗi, cặp canary, và một kế hoạch stack nuôi một `PanicLog` Stage 81. `make stackguard-acceptance` (7 phần) chứng minh các đường thực thi: demo hosted đâm vào guard trên cả hai backend (dấu hiệu, exit 101), ok-test sạch ở các chế độ `no_std` / `freestanding` / bare-hosted, `--audit` báo cáo chuỗi xấu nhất đã kiểm chứng, ba chương trình fail (vượt ngân sách, chu trình đệ quy, cận frame theo-fn) bị từ chối bởi boot VÀ bộ kiểm tra self-hosted với cùng thông điệp, và C được sinh của một chương trình dùng spawn mang `hl_thread_start` / `HL_TASK_STACK_BYTES` / `pthread_attr_setguardsize` (guard, thật sự có ở đó).

## 37. Ràng buộc thanh ghi của Inline-asm: clobber, input, output

Stage 83 làm cho mọi liên kết thanh ghi `asm!` trở nên trung thực. Stage 27 đã phát hành bốn dạng toán hạng (`in` / `out` / `inout` / `late_out`) và danh sách tùy chọn; điều nó CHƯA sở hữu là tập thanh ghi. Một thanh ghi có tên trước đây chỉ là một chuỗi phần lớn dịch được sang một chữ ràng buộc GCC, các thanh ghi con được chấp nhận rồi âm thầm mở rộng, `r8`–`r15` đến GCC dưới dạng một chuỗi ràng buộc không hợp lệ, float bị hạ xuống lớp mục-đích-chung, và không có cách nào nói một khối asm phá hủy những thanh ghi nào ngoài hai mặc định toàn thể `cc`/`memory`. Kernel được viết đúng tại ranh giới này — một stub syscall quên `rcx`/`r11` là một lỗi biên dịch mà linker không bao giờ bắt được — nên tập thanh ghi giờ là một sự thật được kiểm tra, được thực thi như nhau bởi cả hai trình biên dịch, và được mô hình hóa thành một thư viện HLS thuần (`core/asm.hls`) mà công cụ dựng kernel có thể truy vấn lúc hoạch định.

### 37.1. Ngôn ngữ: clobber tường minh + liên kết thanh ghi chính xác

Mệnh đề `clobber(...)` gia nhập danh sách toán hạng (ở bất kỳ đâu trong danh sách, giống `options`, nhiều nhất một lần cho mỗi `asm!`):

```hls
# The x86-64 write(1, buf, n) syscall, register-exact:
let mut ret: int = 1                  # SYS_write, seeded into rax
asm!("syscall",
     in("rdi") fd, in("rsi") buf_addr, in("rdx") n,
     inout("rax") ret,
     clobber("rcx", "r11"),           # the syscall instruction's destroys
     options(nomem))                  # "cc" stays: syscall rewrites RFLAGS
```

Các quy tắc, mỗi quy tắc là một lỗi biên dịch với cùng một thông điệp từ cả hai trình biên dịch:

- **Một thanh ghi có tên ràng đúng thanh ghi đó.** Toán hạng `int` và `bool` đòi một tên mục-đích-chung 64 bit (`rax`..`r15`); `in("eax") x` bị từ chối — `asm! register 'eax' is 32-bit; an int operand needs a 64-bit register — use 'rax'` — thay vì âm thầm mở rộng sang lớp `a` của GCC (vốn ràng RAX cho một toán hạng 64 bit, nghĩa là mã nguồn đã nói dối về phần cứng). Toán hạng `float` đòi SSE: lớp `reg` trần hạ xuống lớp `x`, hoặc một tên `xmm0..xmm15` cụ thể sẽ ghim thanh ghi. Các lớp x87/MMX (`f`, `t`, `u`, `y`) và lớp GP cho float, tên/lớp SSE cho int, cùng các lớp immediate nguyên cho immediate float đều bị từ chối kèm tên lớp được nêu.
- **Trình biên dịch sở hữu `rsp` và `rbp`.** Cả con trỏ stack lẫn con trỏ frame — dưới bất kỳ cách viết nào (`esp`, `sp`, `spl`, `ebp`, `bp`, `bpl`) — đều không thể bị ràng vào một toán hạng hay được nêu tên như một clobber. Một khối asm di chuyển `rsp` phải khôi phục nó trước khi rơi tiếp; khai báo clobber ấy là một lời nói dối mà trình biên dịch sẽ tin, với cái giá là mọi tham chiếu stack nó phát sinh.
- **Một thanh ghi, một toán hạng.** Hai toán hạng ràng vào cùng một thanh ghi vật lý bị từ chối — GCC sẽ gộp lẫn chúng vào một ô cấp phát duy nhất và template sẽ đọc/ghi một thanh ghi đơn trong khi mã nguồn nêu hai giá trị.
- **Danh sách clobber không được chồng lên một toán hạng đang ràng.** Một mục clobber nói rằng "thanh ghi này bị phá hủy và không giữ gì của bạn"; ràng lại nó làm đầu vào sẽ đọc một giá trị đã bị phá hủy, làm đầu ra sẽ bị ghi đè. Phân tích chạy trên danh tính vật lý (rax/eax/ax/al/ah là một thanh ghi — cố ý bảo thủ, `al`+`ah` cũng chồng nhau) và trên sáu chữ GCC cố-định-một-thanh-ghi (`a`/`b`/`c`/`d`/`S`/`D` → rax/rbx/rcx/rdx/rsi/rdi). Thông điệp trích dẫn toán hạng: `asm! clobber 'rax' overlaps operand 0 (in "rax") — a clobbered register cannot also be bound to an operand`.
- **Bản thân danh sách phải đúng dạng.** Mọi mục là một tên GP hoặc SSE 64 bit đầy đủ (các cách viết hẹp bị từ chối — GCC coi clobber một thanh ghi con là clobber cả thanh ghi và GCC mới hơn từ chối dạng hẹp), các mục trùng bị từ chối (trùng chính xác hoặc trùng bí danh), và `cc`/`memory` bị cấm hoàn toàn: hiệu ứng cờ và bộ nhớ do `options(preserves_flags)` / `options(nomem)` kiểm soát, danh sách mặc định luôn chứa cả hai, nên một mục tường minh hoặc thừa hoặc mâu thuẫn. (Việc cấm chúng cũng triệt tiêu một hình thái lỗi biên dịch có thật: `clobber("memory")` không kèm `nomem` từng sinh ra `"memory", "memory"`.)

### 37.2. Việc hạ: biến thanh ghi cục bộ

Ba dạng toán hạng không thể diễn đạt thành một chữ ràng buộc GCC, và cả ba giờ được hạ qua **biến thanh ghi cục bộ** của GCC:

- `r8`–`r15`: GCC không có ràng buộc một-chữ cho các thanh ghi mở rộng (Stage 27 từng truyền chuỗi `"r8"` vào vị trí ràng buộc, và GCC từ chối nó như một ràng buộc lạ — thanh ghi mở rộng không dùng được).
- `xmm0..xmm15` bị ghim: các float ràng vào một thanh ghi SSE cụ thể.
- Mọi toán hạng `bool` ràng vào một thanh ghi có tên: `bool` của C rộng một byte, nên đường chữ (`"a"` với một toán hạng bool) sẽ ràng AL — dạng byte — thay vì thanh ghi 64 bit được nêu tên.

Dạng được sinh ra:

```c
register int64_t hl_asm_r_1 __asm__("r10") = (int64_t)(u_a);
__asm__ __volatile__("add %1, %0" : "+r"(hl_asm_r_1) : "r"(hl_asm_r_7) : "cc", "rcx");
u_a = hl_asm_r_1;    /* writeback — automatic, any lvalue form */
```

Các đầu ra ghi ngược qua lvalue định danh (`x = t;`), lvalue trường (biểu thức cơ sở được hiện thực một lần vào một biến tạm C để một lời gọi trong cơ sở không thể bị đánh giá hai lần), và lvalue chỉ-số-list — setter có kiểu cho stack-list (`hlc_ss_*`) dành cho các list cấp phát trên stack, vốn cũng sửa đường chỉ số của Stage 27 từng panic với "stack-allocated list used as a value", còn lại là `hl_list_set` + boxing. Các phép ghi ngược bool thì chuyển đổi (`u_hit = (t != 0);`).

### 37.3. Bề mặt `core.asm`

| Mục | Vai trò |
|------|------|
| `asm64_gp_regs()` / `asm64_sse_regs()` | 16 tên GP theo thứ tự canonical, 16 tên SSE |
| `asm_reg_width(name)` | 8/16/32/64 cho mọi cách viết x86-64 (`r9d` = 32, `ah` = 8), 0 cho tên lạ |
| `asm_reg_base(name)` | danh tính vật lý: `"eax"` → `"rax"`, `"r9d"` → `"r9"`, `"ah"` → `"rax"`, `""` cho thứ không phải thanh ghi |
| `asm_regs_overlap(a, b)` | cùng một thanh ghi vật lý (bảo thủ: `al`+`ah` chồng nhau) |
| `asm_valid_clobber(name)` | một tên GP/SSE 64 bit đầy đủ; không bao giờ sp/bp; không bao giờ `cc`/`memory` (do tùy chọn kiểm soát) |
| `enum AsmFault { None, BadName, SubRegister, StackPointer, FramePointer, DuplicateClobber, OverlapsOperand, ReservedClobber }` | kết luận của bộ kiểm tra hợp lệ, với `asm_fault_name`/`asm_fault_code` (quy ước của core.stack) |
| `asm_clobber_fault(cs)` / `asm_operand_conflict(reg, cs)` | các quy tắc clobber của trình biên dịch dưới dạng một truy vấn thuần — lỗi đầu tiên thắng theo thứ tự kiểm tra của trình biên dịch; phép tra xung đột trả về mục vi phạm |
| `asm_sysv_arg_reg(n)` / `asm_sysv_ret_reg()` / `asm_sysv_fp_ret_reg()` | ABI gọi của SysV: rdi rsi rdx rcx r8 r9; rax; xmm0 |
| `asm_syscall_arg_reg(n)` | ABI syscall — tham số 4 là **r10**, không phải rcx (rcx bị chính lệnh phá hủy) |
| `asm_syscall_clobbers()` | `["rcx", "r11"]` — các phép phá hủy do kiến trúc định nghĩa của `syscall` |
| `asm_caller_saved()` / `asm_callee_saved()` | các tập bảo toàn (9 / 6 thanh ghi) |
| `asm_regs_to_save(used)` | những gì một stub ISR/trampoline phải đẩy vào stack (callee-saved ∩ used, thứ tự tất định) |
| `asm_scratch_reg(avoid)` | thanh ghi GP caller-saved đầu tiên chưa bị chiếm chỗ — thanh ghi scratch an toàn cho một stub có clobber cố định |
| `asm_check_invariants()` | một phép tự kiểm tra toàn module lúc boot (0 = tự nhất quán) |

Module không import gì — không phụ thuộc `core.*` nào, giống `core/stack.hls` — nên import được từ crate `#![no_std]` và `#![freestanding]` một cách như nhau. Nó tồn tại để các sự thật về thanh ghi mà trình biên dịch thực thi có thể được truy vấn tại nơi kernel hoạch định: một test có thể khẳng định danh sách clobber của một stub bằng `asm_syscall_clobbers()` trước khi kernel kịp boot.

### 37.4. Những gì các test chứng minh

`tests/ok/feat_stage83_asmreg.hls` chạy 67 khẳng định đánh số trên trình thông dịch VÀ dưới dạng nhị phân native (hosted và `-nostdlib`): tra chiều rộng và base cho mọi lớp cách viết, phân tích chồng lấp, phân loại SSE, bộ kiểm tra clobber hợp lệ (mọi lỗi cộng danh sách sạch), xung đột toán hạng, các bảng ABI SysV-vs-syscall (kể cả việc tham số 4 chuyển từ rcx sang r10), các tập bảo toàn, các helper stub, và phép tự kiểm tra module — trong khi khai báo (không bao giờ thực thi) các khối asm có danh sách clobber, tên 64 bit, một thanh ghi mở rộng, một toán hạng XMM bị ghim và một bool qua thanh ghi có tên. `make asmreg-acceptance` (7 phần) chứng minh các đường thực thi: các chương trình hợp lệ hình-dáng-syscall/xmm/bool được cả hai bộ kiểm tra chấp nhận; mọi lớp chẩn đoán (chiều rộng, lệch SSE/GP, x87, immediate-float, sp/bp, chồng lấp toán hạng, trùng bí danh, clobber con-trỏ-stack, clobber thanh-ghi-con, `cc`/`memory` bị bảo lưu, mệnh đề trùng, mục không-phải-chuỗi) bắn ra với đúng thông điệp từ boot VÀ trình biên dịch self-hosted; demo biên dịch `-Werror`, chạy `DEMO OK` với việc hạ biến-thanh-ghi hiện diện rõ trong C được sinh (`__asm__("r10")`, `"+a"` trên stub syscall, các danh sách clobber tường minh); và `--audit` báo cáo mọi hàm `core.asm` đều thuần. Quá trình bootstrap tự biên dịch vẫn giữ nguyên từng byte.

---

## 38. Tích hợp Linker-script + các section tùy chỉnh

Một kernel không chỉ là mã: nó là một *sự đặt vị trí*. Stub khởi động phải nằm đúng nơi firmware sẽ nhảy tới, đường ISR nóng muốn một dòng cache riêng, cửa sổ thiết bị phải không-thể-thực-thi, và image cần một `.bss` mà loader biết là phải zero. Backend C của Halis đã sinh `__attribute__((section(...)))`; Stage 84 cho một chương trình Halis *nói ra điều đó*, và — phần thực sự quan trọng — chứng minh rằng linker sẽ tuân theo nó.

### 38.1. `#[section("NAME")]` và `#[align(N)]`

```halis
#![freestanding]
#![link_script("link.ld")]

#[section(".text.boot_stub")]
#[align(4096)]
fn boot_stub() -> int { ... }          # the firmware jumps here

#[section(".text.isr_stub")]
fn isr_stub(frame: list[int]) -> void { ... }   # IRET-compatible

#[section(".device.rng")]
fn rng_read() -> int { ... }            # mapped NX, page-aligned
```

Việc hạ là một thuộc tính C duy nhất, trên nguyên mẫu lẫn phần định nghĩa:

```c
__attribute__((aligned(4096))) __attribute__((section(".text.boot_stub"), used)) int64_t usf_boot_stub(void);
```

`used` chịu tải, không phải trang trí. Một hàm được đỗ trong một section riêng thường là một hàm mà chưa có gì trong image *gọi* — một stub khởi động, một bộ xử lý trap, một đường lạnh chỉ phần cứng mới tới được — và `--gc-sections` (mà mọi lượt liên kết freestanding trong repo này dùng) sẽ loại đúng đoạn mã mà tác giả đã đặc công đặt.

**Các quy tắc tên.** Một tên section dài 1..=64 byte; byte đầu là `.`, `_` hoặc một chữ cái; phần còn lại là chữ cái, chữ số, `.`, `_`, `$`; `..` bị từ chối; và sáu output section do trình biên dịch sở hữu (`.text`, `.rodata`, `.data`, `.bss`, `.halis.metadata`, `.halis.sections`) không được dùng làm tên. Lớp ký tự được giữ nhỏ một cách cố ý: nó làm cho tên an toàn khi chèn vào một literal chuỗi C — không dấu nháy, không gạch chéo ngược, không ký tự xuống dòng, không byte điều khiển — và an toàn khi trao cho linker như một ký tự đại diện input-section. Chữ số không được đứng đầu, vì `0text` sẽ được đọc là một biểu thức linker chứ không phải một tên section.

**Các quy tắc căn lề.** `#[align(N)]` nhận một lũy thừa hai trong `1..=65536`, một lần cho mỗi hàm. Thuộc tính `aligned` của gcc âm thầm *làm tròn* một số không phải lũy thừa hai lên, nên chấp nhận một số như vậy sẽ đặt hàm vào một mức căn lề mà tác giả không bao giờ yêu cầu. Quy tắc được nêu ra, không được xấp xỉ.

**Xung đột.** `#[section]` và `#[inline(always)]` loại trừ lẫn nhau bất kể thứ tự — một hàm luôn-inline không sinh thân để đặt. Một `#[section]` thứ hai hay một `#[align]` thứ hai trên một hàm là một lỗi gộp, không phải một lần đặt thứ hai. Tham số phải là một *LITERAL* chuỗi: linker cần cái tên từ lâu trước khi bất kỳ giá trị runtime nào tồn tại, nên một tên được tính toán là vô nghĩa, chứ không chỉ đơn thuần là chưa được hỗ trợ lúc chạy.

### 38.2. `#![link_script("link.ld")]` — và nó chứng minh điều gì

Việc nêu tên script biến hai thất bại âm thầm thành lỗi biên dịch:

1. **Một section mà script không bao giờ đặt.** `ld` coi hàm như một input section mồ côi, đỗ nó tại một địa chỉ mà tác giả không bao giờ yêu cầu, hoặc — với `--gc-sections` và không có `KEEP` — loại nó.
2. **Một script không có ở đó**, hoặc không có khối `SECTIONS`, để toàn bộ lượt liên kết `-T script` âm thầm không diễn ra.

Đường dẫn được phân giải tương đối với thư mục của *file vào chính*, không phải cwd của tiến trình. Trình biên dịch đọc script lúc kiểm tra, trích mọi tên output-section và mọi mẫu input-section bên trong khối `SECTIONS` của nó, và đòi mỗi `#[section]` phải được phủ theo quy tắc khớp của GNU ld: một mẫu kết thúc bằng `*` khớp theo **tiền tố**, ngoài ra khớp chính xác. Vậy `KEEP(*(.text .text.*))` phủ `.text.boot_stub` và `.text.isr_stub`; một output section tên `.device` phủ `.device` nhưng không phủ `.device.rng`.

```halis
#[section(".elsewhere.thing")] on function 'elsewhere' is not placed
by the linker script place.ld — the linker would discard the function.
Add an output section that matches it (e.g. `.elsewhere.thing : {
KEEP(*(.elsewhere.thing)) }`).
```

Không có `#![link_script]`, thuộc tính vẫn được sinh và một `#[section]` vẫn hoạt động — sự đặt vị trí đơn thuần là của script mặc định của gcc, không phải của bạn. `--audit` cho biết bạn đang có trường hợp nào trong hai trường hợp.

### 38.3. Module `core.section`

Các quy tắc trên, cộng thêm phép số học bố cục, thành các giá trị mà một tác giả kernel có thể gọi lúc dựng (`core/section.hls`, thuần, `no_std`- và freestanding-clean):

| Bề mặt | Nó trả lời gì |
|---|---|
| `section_check` / `section_check_why` | kết luận về tên `#[section]`, dưới dạng một lattice `SectionFault` ổn định (None/Empty/TooLong/BadStart/BadChar/DoubleDot/Reserved) — các trình biên dịch từ chối cùng đầu vào với cùng lý do |
| `section_align_ok` | quy tắc `#[align(N)]` |
| `section_kind` + `section_kind_{has_bytes,writable,executable}` | một cái tên ngụ ý gì về các cờ trang: `.text.boot` thì thực thi được và không bao giờ ghi được; `.bss` chiếm một VMA thật nhưng không đóng góp byte file nào |
| `parse_link_script` | các output section của một script, theo thứ tự, cùng `ALIGN`, `(NOLOAD)`, địa chỉ ghim và các mẫu input của chúng |
| `script_covers` / `script_placed_patterns` | output section nào nuốt một input section cho trước |
| `layout_image` | bộ giải đặt vị trí: tôn trọng `ALIGN`, nhảy tới một `. = addr` bị ghim, tiến bộ đếm, và trả về `Err(Overlap)` khi hai section đòi cùng các byte |
| `layout_load_end` / `layout_file_bytes` | image tổn bao nhiêu, đối chiếu với nơi phần có-thể-nạp kết thúc |
| `layout_contains` / `layout_section_at` | "con trỏ này có nằm trong image của tôi không, và ở section nào" — phép kiểm tra mà một kernel thực hiện trước khi tôn trọng một con trỏ do bootloader trao |
| `layout_render` | một báo cáo hình-dạng `ld -Map` |

Hai thuộc tính đáng nêu. Thứ nhất, một section `NOLOAD` có thể cố ý chia sẻ byte với láng giềng — một guard page được khoét khỏi vùng sau `.bss` — nên phép kiểm tra chồng lấp chỉ so sánh các section mang byte file. Thứ hai, bộ quét **nhận biết chú thích ngay tại chỗ**, không phải tách-rồi-quét: chuỗi HLS bất biến, nên dựng một bản sao thứ hai bằng cách nối từng ký tự một sẽ sao chép toàn bộ tiền tố mỗi lần, và đọc một script 1-KiB theo cách đó cấp phát cỡ một megabyte — nhiều hơn toàn bộ bump arena freestanding 1 MiB. Một tác giả kernel đọc chính script của mình trong giai đoạn boot sớm sẽ bị trap.

Các trình biên dịch mang cùng một bộ đọc: `boot/linkerscript.py` cho Stage-0 và `src/hlc/linkerscript.hls` cho trình biên dịch self-hosted, cả hai cùng trả lời "section này đã được đặt chưa?" một cách như nhau.

### 38.4. Những gì các test chứng minh

`tests/ok/feat_stage84_section.hls` chạy 114 khẳng định đánh số trên trình thông dịch VÀ dưới dạng nhị phân native (hosted và `-nostdlib`): trọn bộ bộ kiểm tra hợp lệ tên/căn-lề kể cả biên 64 byte, các loại section và các vị từ cờ của chúng, bộ đọc script (thứ tự, `ALIGN`, `(NOLOAD)`, một địa chỉ ghim, các mẫu input, chú thích, một chú thích không được đóng, một script không có `SECTIONS`), phép khớp tiền tố của GNU ld, bộ giải đặt vị trí kể cả một cú nhảy ghim và một lần làm tròn `ALIGN` 4-KiB, và mọi lỗi nó có thể báo (`Overlap`, `BadAlign`, `NegativeSize`).

`make link-acceptance` (7 phần) chứng minh các đường thực thi: cả hai trình biên dịch từ chối tất cả 13 chương trình fail với các chẩn đoán *giống hệt từng byte*; C mang `section(..., used)` và `aligned(N)` trên cả nguyên mẫu lẫn phần định nghĩa và vẫn liên kết được `-Werror`; một `#[section]` được phủ thì biên dịch, liên kết và chạy được dưới `link.ld` có sẵn; bộ đọc freestanding liên kết `-nostdlib` trong bump arena 1 MiB; `hlfmt` khứ hồi cả hai thuộc tính và `hllint` vẫn sạch; và `--audit` / `--opt-stats` báo cáo script, các section được đặt tên và các số đếm chú thích. Quá trình bootstrap tự biên dịch vẫn giữ nguyên từng byte.

---

## 39. Header của giao thức khởi động Multiboot2 + Limine

Một firmware tìm thấy kernel theo đúng cách nó tìm thấy bất kỳ kernel nào khác: nó quét ảnh đã nạp để tìm một mẫu byte đã biết. Multiboot2 tìm magic 32-bit `0xE85250D6` trên biên 8-byte; Limine tìm một danh sách request được phân giới bằng marker kết thúc hai word của chính nó. Không cái nào trong hai cái này truy cập được bằng một lời gọi, và không cái nào được tạo ra chỉ bằng cách "viết struct ra" — nên Stage 85 bổ sung cả hai nửa: crate attribute khiến C backend phát sinh header, và `core/boot.hls`, các cấu trúc mà một kernel *nhận được*, dưới dạng giá trị.

### 39.1. `#![boot_header(multiboot2 | limine)]`

```halis
#![freestanding]
#![link_script("link.ld")]
#![boot_header(limine)]

fn main() -> int { ... }      // the C backend synthesises `_start`
```

Attribute này nhận một **định danh giao thức** dạng trần (không phải chuỗi — một giao thức là một cái tên, không phải một đường dẫn), chỉ được xuất hiện **một lần** mỗi crate, là **chỉ-dùng-trong-file-entry** như mọi crate attribute khác, và **yêu cầu `#![freestanding]`**: một ảnh hosted được liên kết với một libc sở hữu `_start`, nên một boot header trong đó chỉ là trang trí chứ không phải thứ một firmware có thể nạp được.

**Multiboot2.** Một khối `const volatile` trong `.multiboot_header`:

```c
__attribute__((section(".multiboot_header"), used, aligned(8)))
const volatile hl_mb2_hdr hl_mb2_header = { 0xE85250D6u, 0u, 40u, 397258498u };
/* the module tag (type 3, size 16, start = end = 0) and the end tag */
```

Độ dài cố định ở 40 byte (16 cố định + 16 module + 8 kết thúc), và checksum là tổng 32-bit đã phủ định của magic + kiến trúc + độ dài, nên **cả bốn trường cộng lại bằng không** — đó là toàn bộ phép kiểm tra tính hợp lệ, và là lý do trình biên dịch tự tính giá trị này thay vì yêu cầu bạn. Tag module mang `start == end == 0`: cách chuẩn để nói "kernel tự nó không phải một module", với biên của ảnh được đọc từ các program header của ELF thay vào đó.

**Limine.** Một `const volatile uint64_t hl_limine_reqs[]` trong `.limine_requests`: delimiter mở đầu, một tag base-revision-3, năm request mà một kernel yêu cầu (bản đồ bộ nhớ, framebuffer, RSDP, HHDM, kích thước stack), và delimiter kết thúc. Mỗi ID request là bốn word 64-bit mà hai word đầu là chung cho toàn giao thức, và **hơn một nửa số word còn lại lớn hơn 2^63** — vì vậy mới có hậu tố `UL` trên mọi literal trong C được phát sinh. Một lỗi gõ trong một ID là loại bug khởi động tệ nhất: bootloader âm thầm bỏ qua request và kernel khởi động mà không có bản đồ bộ nhớ.

`const volatile` và `used` đều mang tính quyết định. `const` vì firmware không bao giờ ghi vào nó; `volatile` để trình biên dịch không loại các lệnh nạp như dead store vào một đối tượng const; `used` vì **không có gì trong ảnh gọi tới nó** — dưới `--gc-sections`, điều mà mọi lần liên kết freestanding trong repo này dùng, một header không được `used` đơn giản là biến mất.

### 39.2. Sự tích hợp của Stage 84

Header chỉ là một output section nữa, và nó là section duy nhất mà firmware sẽ không tìm thấy trừ khi script KEEP nó — một bootloader quét ảnh và không tìm thấy gì sẽ từ chối khởi động, không một chẩn đoán ở bất kỳ đâu. Vì vậy phép kiểm tra đặt section của Stage 84 được nhắm vào nó: một crate khai báo cả `#![link_script]` lẫn `#![boot_header]` mà script của nó không đặt section của header là một **lỗi biên dịch** nêu tên section và output section cần thêm. `link.ld` được phân phối đặt (và KEEP) cả `.multiboot_header` lẫn `.limine_requests`.

### 39.3. `core/boot.hls` — phía nhận

HLS thuần, chỉ import `core.*`, không hiệu ứng. Một giao thức khởi động là đúng nơi một kernel có khả năng sai nhất và ít khả năng phát hiện nhất, nên mỗi hằng số và mỗi predicate đều có thể được gọi từ một test.

**Multiboot2.** `mb2_magic()`, `mb2_arch_i386()`, lattice các kiểu tag với `mb2_tag_name`, `mb2_tag_is_information` (header là thứ loader quét tìm; cấu trúc information là thứ EBX trỏ tới — đánh đồng hai cái này là một bug đầu-khởi-động kinh điển), `mb2_field32` / `mb2_sum32` / `mb2_checksum` (quy tắc 32-bit), `mb2_header_new` (tự gắn thêm tag kết thúc bắt buộc), `mb2_tag_at` / `mb2_tag_count` / `mb2_tag_present`, và `mb2_header_well_formed` (tag kết thúc hiện diện, kích thước mỗi tag che trọn phần tiền tố của nó, và độ dài khai báo bằng tổng các phần).

**Limine.** Mỗi ID request là một `list[int]` gồm bốn word (`limine_id_memmap`, `..._framebuffer`, `..._rsdp`, `..._hhdm`, `..._stack_size`, `..._bootloader_info`), hai delimiter mở đầu và kết thúc, `limine_base_revision` / `limine_base_revision_honoured` (loader ghi 0 vào word thứ ba khi nó đã tôn trọng request và để nguyên khi không — đặc tả nói *tệp thực thi* mới là thứ phải nhận ra điều đó), `limine_id_is` (so sánh chính xác bốn word: một phép khớp tiền tố sẽ đụng độ với mọi tính năng mà một loader tương lai thêm vào), `limine_feature_find` / `_requested` / `limine_features_unique` (một loader phải TỪ CHỐI một ảnh mang hai request giống hệt nhau) và `limine_features_terminated` (marker kết thúc chỉ được tính trong hai word cuối).

**Một mô hình bản đồ bộ nhớ cho hai mã hóa đường truyền.** E820 đánh số "available" là 1; Limine đánh số "usable" là 0. `mem_kind_from_e820` và `mem_kind_from_limine` là hai hàm duy nhất biết điều đó, và cả hai đều đi về cùng một `MemKind` — nên một trình quản lý bộ nhớ vật lý không bao giờ thấy một giá trị đường truyền. Các predicate là những câu hỏi một kernel thực sự đặt ra: `mem_usable_bytes`, `mem_reclaimable_bytes`, `mem_largest_usable`, `mem_find_usable` (vùng đầu tiên **thỏa mãn** yêu cầu, hoặc `-1` — không bao giờ là phép khớp một phần tốt nhất), `mem_count_usable` (số không nghĩa là bản đồ bị phân tích sai, và là khẳng định hữu ích nhất một kernel có thể đưa ra về thông tin khởi động của mình), `mem_contains`, `mem_sorted` (cả hai giao thức đều *bảo đảm* thứ tự đã sắp, đây là điều cho phép tìm kiếm nhị phân), `mem_sort` dành cho một firmware phá vỡ điều đó, và `mem_no_overlaps` — vốn chỉ so sánh các vùng **chứa file**, vì một framebuffer chia sẻ một trang với một vùng usable là chuyện bình thường, trong khi hai vùng usable chia sẻ một byte là một lần cấp phát kép đang chờ xảy ra.

`mem_kind_reclaimable` là *có thứ tự*: `Usable` tự do ngay bây giờ; `BootloaderReclaimable` và `AcpiReclaimable` chỉ sau khi loader và ACPI đã xong (lấy cái trước ngay từ ngày đầu sẽ ghi đè lên các page table mà kernel đang chạy trên đó); `AcpiNvs` là các cài đặt được pin giữ mà người dùng mong tồn tại qua một lần khởi động lại và không bao giờ reclaimable; `BadMemory` là không đáng tin; và `Unknown` — một kiểu E820 lớn hơn 5 — không bao giờ reclaimable, vì một kernel đoán bừa sẽ trao chính vùng scratch của firmware cho bộ cấp phát trang của mình.

**Framebuffer.** `fb_new` là constructor **có kiểm tra** (cho một mode bạn lập trình hoặc một test dựng — một pitch hẹp hơn một dòng thì panic); `fb_raw` là cái **không kiểm tra**, dành cho các byte từ firmware mà một parser không được phép chết trên đó, và `fb_geometry_ok` là thứ bác bỏ chúng. `fb_size` là `pitch * height`, không bao giờ là `width * height * bpp / 8`, vì một mode có thể đệm mỗi dòng — một kernel tính stride từ width sẽ làm xéo toàn bộ ảnh.

**Báo cáo.** `boot_report(protocol, regions, framebuffer, fb_ok)` là thứ một kernel in đúng một lần, lúc vào: giao thức, số vùng usable, vùng usable lớn nhất, bản đồ đầy đủ, hình học framebuffer — và một dòng `WARNING:` cho mỗi cách bản đồ có thể trở nên vô dụng (chưa sắp, các vùng usable chồng lấn, hoàn toàn không có bộ nhớ usable).

### 39.4. `hex64` hiển thị một word, không phải một con số

`hex64` của `core.section` in một int64 có dấu thành **16 chữ số hex**, luôn luôn như vậy. Một giao thức khởi động đầy ắp các word 64-bit không dấu, và hơn một nửa các ID request của Limine lớn hơn 2^63 — nên chúng đến trong một `int` dưới dạng các số âm, và in chúng theo dấu sẽ khiến người đọc đi tìm một word mà đặc tả nói là `0xe304...`. Các nibble được đọc ra từ chuỗi bit bằng `int_shr` (một phép dịch luận lý, nên bước duyệt chấm dứt sau đúng 16 bước với cả giá trị âm) thay vì bằng phủ định rồi lấy bù: một giá trị bằng giá trị *tối thiểu* của int64 không thể phủ định được chút nào, và lấy-bù-rồi-tăng là hai cách để cùng nhận một đáp án sai.

### 39.5. Các test chứng minh điều gì

`tests/ok/feat_stage85_boot.hls` chạy 157 khẳng định được đánh số trên trình thông dịch VÀ dưới dạng một binary native (hosted và `-nostdlib`): các hằng số Multiboot2 và quy tắc checksum 32-bit, việc dựng header và tag kết thúc bắt buộc, việc duyệt tag và các ca tag sai dạng, cả sáu ID request của Limine và cả hai delimiter với ngữ nghĩa khớp chính xác, vòng khứ hồi base-revision, cả hai mã hóa đường truyền của bản đồ bộ nhớ, khả năng reclaim, mọi câu hỏi của trình quản lý bộ nhớ vật lý, các đường đã-sắp / chồng-lấn / sửa-chữa, framebuffer (có kiểm tra và không kiểm tra), việc hiển thị đủ độ rộng của `hex64`, và các cảnh báo của báo cáo khởi động.

`make boot-acceptance` (7 phần) chứng minh các đường cưỡng chế: cả hai trình biên dịch bác bỏ cả năm chương trình fail bằng chẩn đoán *giống hệt từng byte*; C được phát sinh mang magic, kiến trúc, độ dài 40 byte, checksum, các tag module và kết thúc, cùng cả hai delimiter và ID request của Limine; một lần **liên kết `-T link.ld` thật** được kiểm tra bằng `objdump` và header thực sự nằm trong section của nó, thực sự được căn biên 8 byte, và thực sự bắt đầu bằng chính các byte của giao thức; một linker script làm rơi section header là một lỗi biên dịch trong khi script được phân phối được chấp nhận; bốn constructor có kiểm tra được bộ kiểm tra *chấp nhận* và panic lúc chạy; `boot_demo` chạy giống hệt trên trình thông dịch và native; `boot_kernel` liên kết thành một ảnh freestanding mang `.limine_requests`; và `--audit` nêu tên header và section của nó trên cả hai front-end. Tự biên dịch bootstrap vẫn giữ nguyên từng byte.

---

## 40. `core.interrupt` — khai báo IDT/GDT

Một kernel đi vào một handler qua một IDT gate, và một gate giữ một **offset 32-bit**. Riêng sự kiện đơn lẻ đó định hình stage này: một IDT không thể là một bộ khởi tạo tĩnh, vì địa chỉ của một handler không phải là một biểu thức hằng — đó là lý do mọi kernel bằng mọi ngôn ngữ đều điền IDT của mình bằng tay lúc khởi động. Stage 86 chuyển phần *khai báo* vào mã nguồn và phần *số học* vào một module kiểm tra được.

### 40.1. `#[irq_handler(N)]`

```halis
#[irq_handler(14)]
fn on_page_fault(frame: list[int]) -> void { ... }

#[irq_handler(8)]
fn on_double_fault(frame: list[int]) -> void { ... }
```

Dạng `#[irq_handler]` trần (Stage 28) vẫn chỉ khai báo "đây là một interrupt handler" và không thay đổi. Dạng vector thêm vào đó khai báo vector **nào**, và trình biên dịch khi đó làm được ba điều trước đây không làm được:

* **Kiểm tra phần khai báo.** `N` phải nằm trong 0..255 (một IDT có 256 mục; một loader mà kẹp nó sẽ cài handler vào chỗ không ai ngờ tới). Một hàm được mang một, và **không hai hàm nào được phép nhận cùng một vector** — hai handler cho vector 14 nghĩa là một trong hai không bao giờ được đi vào, và bảng gate của CPU chỉ giữ được một.
* **Phát sinh một stub save/restore cho mỗi vector.** `hl_irq_stub_14` là một naked function mà thân của nó là chuỗi push-all / call / pop-all kinh điển:

  ```asm
  pushq rax rbx rcx rdx rsi rdi rbp r8 r9 r10 r11     ; 88 bytes
  movl  $14, %eax            ; the vector, for the error-code cases
  movq  %rsp, %rdi           ; the saved frame, as the one parameter
  call  usf_on_page_fault
  popq  r11 r10 r9 r8 rbp rdi rsi rdx rcx rbx rax     ; reverse of the push
  iretq
  ```

  Chín trong số mười một thanh ghi được lưu là caller-saved (rax, rcx, rdx, rsi, rdi, r8-r11) — SysV ABI cho phép handler C phá bất kỳ cái nào trong số đó, nên stub PHẢI pop lại các bản đã lưu trước khi trả về; một bản sửa đổi sớm đã vứt chúng đi bằng `add $88, %rsp`, và ngữ cảnh bị ngắt tiếp tục chạy với những gì handler để lại trong các thanh ghi đó. rbx và rbp là callee-saved (handler bảo toàn chúng) nhưng vẫn đi kèm để có một chuỗi thống nhất. Sau các pop, RSP lại trỏ vào khung do CPU đẩy lên và `iretq` tiêu thụ RIP/CS/RFLAGS từ đó.
* **Phát sinh bảng ràng buộc**, để một kernel gọi một hàm duy nhất lúc khởi động thay vì tự tay ghi từng descriptor:

  ```c
  const struct hl_irq_binding hl_idt_bindings[] = {
      { 14u, 0u, hl_irq_stub_14 },
      { 8u,  0u, hl_irq_stub_8  },
      { 0u,  0u, NULL }        /* terminator */
  };
  void hl_idt_install(const struct hl_irq_binding *b, uint32_t n, uint16_t cs);
  ```

  Trình cài đặt dựng bảng 256 mục, nạp IDTR bằng `lidt`, và bỏ qua dòng nào có handler là NULL — nên một vector dành riêng vẫn dành riêng. `cs` của gate là một tham số, không phải hằng số: `0x08` thời 8259 chỉ đúng nếu GDT của kernel nói vậy.

### 40.2. Tại sao là một stub, chứ không phải attribute `interrupt` của gcc

`__attribute__((interrupt))` của gcc là cách hiển nhiên để diễn đạt một ISR và là cách sai cho một thân do trình biên dịch sinh ra. Nó **từ chối SSE ở bất kỳ đâu bên trong hàm**, và một thân Halis luôn dùng SSE: khung đến trong một thanh ghi vector, và cơ chế dọn dẹp spill bằng các lệnh move đã căn biên. Một `#[irq_handler]` Stage 28 nhận một `list[int]` vì vậy không biên dịch được với

```
error: sorry, unimplemented: SSE instructions aren't allowed in an
interrupt service routine
```

Nên dạng vector **không** mang attribute đó: phần save/restore nằm trong asm, nơi nó thuộc về, và hàm Halis là một hàm C bình thường mà stub *gọi tới*. Dạng **trần** giữ attribute của gcc, vì một kernel không gán vector cũng không cấp stub, và không có cách nào khác để có được một stub.

### 40.3. IST là một byte riêng của nó

Bố cục của gate có một trường rất dễ bị đặt sai chỗ:

```
 0-1  offset low      4     IST index (bits 0-2) + reserved
 2-3  code selector   5     gate type (0-3), zero, DPL, P
 6-7  offset mid      8-11  offset high
12-15 reserved
```

IST nằm trong **byte riêng của gate tại offset 4**, không nằm trong nibble thấp của byte type/attribute tại offset 5 — đóng gói nó vào đó sẽ ghi đè lên **loại gate**, tạo ra một interrupt gate hoàn toàn đúng dạng nhưng lại không phải là một interrupt gate. Vì vậy `idt_ist_pack` / `idt_ist_unpack` / `idt_ist_byte_ok` của `core.interrupt` nhận và trả về byte IST, và năm bit phía trên của nó là RESERVED: một IST lớn hơn 7 là hành vi không xác định, chứ không phải "bị kẹp về 7".

### 40.4. `core/interrupt.hls` — phần số học của descriptor

HLS thuần, một import `core`, không hiệu ứng. Một descriptor không phải là bốn trường bằng nhau, và một kernel mã hóa nó sai sẽ nhận một bảng *nạp* được rồi lại fault ngay tại lệnh far jump đầu tiên:

```
byte 0-1  limit[15:0]        hi bits  0-7   base[23:16]
byte 2-3  base[15:0]         hi bits  8-11  limit[19:16]
byte 4    base[23:16]        hi bits 12-15  flags nibble (AVL/L/DB/G)
byte 5    flags + limit[19:16]   hi bits 16-23  access
byte 6    access             hi bits 24-31  base[31:24]
byte 7    base[31:24]
```

Ba lỗi mà module này khiến không thể xảy ra, và các test chứng minh:

* **Nibble trên của limit dùng chung một byte với các flag.** Đặt nó ở bit 0-3 thay vì 8-11 sẽ cắt mọi limit trên 64 KiB về `0xFFFF` — vẫn trông như một đoạn 64-KiB hoàn toàn hợp lệ.
* **L là bit 6 của byte flag** (bit 2 của nibble đó), *không phải* bit 3, vốn là `limit[19:16]`. Đọc L như bit 3 khiến mọi đoạn 64-bit vận hành như 16-bit trong khi bảng vẫn nạp được.
* **Bit class là `0x08` và bit S là `0x10`.** Đọc nhầm cái này thành cái kia khiến mọi descriptor dữ liệu trông như mã và mọi descriptor mã trông như một TSS.

`gdt_check` báo cáo tất cả những điều đó thành một lattice `GdtFault` ổn định — `NotPresent` (một descriptor `P=0` thì #GP khi nạp), `SystemSegment`, `ClassMismatch`, `LongWithDb` (vô hiệu về mặt kiến trúc), `LongWithoutCode`, `DplOutOfRange` — để một kernel thẩm định một bảng nó không tự dựng (một bảng do firmware hoặc bootloader cung cấp) trước khi nạp.

**Selector.** `gdt_selector(index, rpl)` là `index << 3 | rpl` — index chiếm các bit 3..15, nên selector GDT đúng dạng lớn nhất là `(1023 << 3) | 3 = 8187`, **không phải** 8191, vốn có bit TI được set và do đó trỏ tới một LDT không tồn tại. `gdt_selector_ok` bác bỏ một selector có bit TI.

**TSS.** Dạng đóng gói của bản bàn giao Limine là 108 byte cộng một descriptor 16 byte, mà bit 4 của byte thứ hai là bit **busy** — do CPU set khi một task đang hoạt động, và kernel phải bảo toàn nó qua mỗi lần chuyển task, nếu không CPU sẽ từ chối lần chuyển kế tiếp. `tss_is_busy` / `tss_set_busy` đọc và ghi đúng bit đó và không gì khác.

**Mã lỗi page-fault**, được giải mã theo từng bit thay vì bằng một bảng viết tay: bit 0 `P`, bit 1 `W/R`, bit 2 `U/S`, bit 3 reserved, bit 4 `I/D`. Bit reserved được kiểm tra **trước tiên**, vì mọi đáp án khác trở nên vô nghĩa một khi nó được set. `page_fault_is_present` là predicate quyết định một fault là lần chạm đầu tiên (hãy xử lý nó) hay một bug phân quyền (hãy panic) — hiểu ngược sẽ biến mọi lần chạm đầu tiên thành một báo cáo bug.

**Các vector ngoại lệ** — 32 cái tên, cái nào đẩy mã lỗi (8, 10-14, 17, 21; sai chỗ này không phải là một cú sập, mà là một handler đọc địa chỉ fault của mình từ ô stack sai), cái nào là fault và cái nào là trap, và quy ước rằng **handler của double fault chạy trên IST 1** vì nó xảy ra đúng lúc kernel không thể đẩy nổi một khung.

**PIC 8259.** Các base remap 0x20 / 0x28, việc đánh số IRQ, EOI mà mỗi ngắt cần (và một *ngoại lệ* thì không bao giờ cần), và test `pic_remap_ok` bắt một base nằm trong vùng ngoại lệ hoặc một cặp base chồng lấn.

### 40.5. Các test chứng minh điều gì

`tests/ok/feat_stage86_interrupt.hls` chạy 159 khẳng định được đánh số trên trình thông dịch VÀ dưới dạng một binary native (hosted và `-nostdlib`): mọi selector được ràng buộc, bit class và bit S của byte truy cập, nibble flag, toàn bộ vòng khứ hồi descriptor kể cả base TSS nằm ở byte cao và limit trên 64 KiB, sáu fault của `gdt_check`, vòng khứ hồi bit busy của TSS, trường IST và giới hạn của nó, các loại gate, việc tách offset 32-bit và quy tắc khả năng tiếp cận, toàn bộ bảng giải mã page-fault, các vector ngoại lệ, và remap 8259.

`make idt-acceptance` (7 phần) chứng minh nửa ngôn ngữ: dạng trần vẫn biên dịch và vẫn nhận attribute của gcc, dạng vector biên dịch và nhận một stub thay thế; C được phát sinh mang một naked stub cho mỗi vector, chuỗi push/`add $88`/`iretq`, `movl $N, %eax` cho các vector có mã lỗi, và `hl_idt_install` với `lidt` của nó; object đã biên dịch liên kết `-Werror` được và `nm` tìm thấy `hl_irq_stub_14`, `hl_idt_bindings`, `hl_idt_install`, `hl_idt` và `hl_idtr`; cả sáu chương trình fail đều bị cả hai trình biên dịch bác bỏ bằng cùng văn bản; và `interrupt_demo` cho đầu ra giống hệt từng byte trên trình thông dịch và native. Tự biên dịch bootstrap vẫn giữ nguyên từng byte.

---

## 41. `core.mmio` — MMIO (I/O ánh xạ bộ nhớ)

Một thanh ghi thiết bị là bộ nhớ mà bạn không được cache, không được sắp xếp lại, và không được đọc hai lần. Halis không có kiểu con trỏ thô, nên nửa ngôn ngữ của Stage 87 *không phải* là một kiểu mới: đó là nhận xét rằng `asm!` vốn đã được phát sinh thành `__asm__ __volatile__` (trừ khi có `options(pure)`), vốn chính là mức volatile mà một lượt truy cập thiết bị cần. Section này nói về việc làm cho pattern đó an toàn, và về phần số học bao quanh nó.

### 41.1. Pattern

```halis
let mut v: int = 0
asm!("movq ({1}), {0}", out("rax") v, in("rcx") addr)
```

Hai điều về `asm!` quan trọng với MMIO, và cả hai đều đến miễn phí:

* nó là `__volatile__`, nên trình biên dịch không được cache giá trị, không được dời lượt truy cập này qua một lượt khác, hay vứt nó như một dead store;
* **danh sách clobber mặc định có `"memory"`**, nên trình biên dịch sẽ không dời một lượt truy cập bộ nhớ qua nó. `options(nomem)` là option từ bỏ điều đó — và một driver truyền nó trong một lượt truy cập thiết bị đã tự yêu cầu đúng cái việc sắp xếp lại làm hỏng thanh ghi.

**Đánh số toán hạng.** `asm!` dùng cách đánh số của GCC, trong đó *các output đứng trước* và các input theo sau theo thứ tự nguồn. Một phép đọc do đó có `{0}` = đích và `{1}` = địa chỉ — đảo ngược so với thứ tự chúng được viết. Sự đảo đó là lỗi dễ mắc nhất ở đây, và đợt sửa chữa asm của Stage 84 đã lấy cách đánh số của trình biên dịch (của GCC) chứ không phải của nguồn.

**Tại sao không có con trỏ.** Một chương trình Halis không thể lấy địa chỉ của biến chính mình, nên một tiến trình *hosted* không có địa chỉ ghi được nào để trao cho một lượt truy cập thiết bị. Một chương trình hosted vẫn đọc được một thanh ghi thiết bị thật qua đường này — bộ đếm timestamp đọc được từ ring 3 — và như vậy là đủ để chứng minh phép đọc không bị gộp: một trình biên dịch cache `rdtsc` thứ hai sẽ trả về một giá trị không hề tăng qua một triệu lần lặp của công việc thật. Vòng khứ hồi qua một vị trí mà chương trình *sở hữu* thuộc về một ảnh freestanding.

### 41.2. Các độ rộng truy cập, và chiếc mặt nạ mà driver hay quên

Một `movl` vào đích 64-bit **để nguyên 32 bit phía trên** — nó không zero chúng. Một driver đọc một thanh ghi 32-bit vào một `int` rồi dùng thẳng giá trị đó sẽ đọc được gì thanh ghi tình cờ đang giữ. `mmio_read` của `core.mmio` là chiếc mặt nạ đó được viết thành hàm, để nó có thể được kiểm tra với một thanh ghi đầy chất độc:

```halis
let poisoned: int = 1311768467463791224
mmio_read(poisoned, MmioWidth.Dword)   # 2596070008 — the low half only
mmio_read(poisoned, MmioWidth.Qword)   # the value itself
```

`mmio_read_signed` là nửa kia của cùng một cái bẫy: nhiệt độ -5 trong một byte là 251 không dấu, và một con số sai nhưng trông hợp lý thì tệ hơn một con số sai rõ ràng. Việc mở rộng dấu lấp các bit *n..63* — phần bù của `(2^n - 1)`, không phải chỉ của bit dấu, vốn không lấp gì cả và khiến mọi trường âm đọc ra -1.

### 41.3. Một thanh ghi 32-bit, và một lệnh hẹp

Stage 83 yêu cầu một tên thanh ghi 64-bit cho một toán hạng `int`, vì một *lệnh* 64-bit trên một thanh ghi 32-bit sẽ tự động cắt cụt. Quy tắc đó làm một thanh ghi thiết bị 32-bit trở nên không với tới được: `movl %eax, (%ecx)` là cách viết duy nhất đúng, và nó cần `eax`.

Stage 87 nới lỏng quy tắc đúng chừng an toàn: một thanh ghi 32-bit được chấp nhận **khi mnemonic đầu tiên của template mang hậu tố kích thước toán hạng dưới 64 bit** (`movb`/`movw`/`movl`). Một `movq` trên `eax` vẫn bị bác bỏ — đó là bug của Stage 83, và nó tiếp tục bị bắt. Codegen hạ một toán hạng như thế xuống một biến thanh ghi cục bộ kiểu `int32_t` của GCC, điều khiến GCC in `%eax` thay vì `%rax` (một ràng buộc một-chữ-cái in tên thanh ghi đầy đủ cho kiểu của toán hạng, nên một `int64_t` 64-bit sau `"a"` trở thành `%rax` và `movl %rax` không assemble được).

Có chủ ý **không có helper riêng cho 16 hay 8 bit**: một `movw` / `movb` cần một biến thanh ghi `int16_t`/`int8_t`, và phần hạ tầng này chỉ dựng biến `int32_t`. Một driver cần với tới một thanh ghi rộng một byte thì ngày nay dùng một lượt truy cập 32-bit cộng một mặt nạ, và `mmio_access_ok` là thứ khiến nó nhận ra lúc build thay vì trên bus.

### 41.4. Các cửa sổ thiết bị

Một driver sai base là loại bug phá hoại nhất, và cũng là rẻ nhất để bắt: `mmio_region_new` bác bỏ ngay một base không căn theo trang và một kích thước âm. `mmio_access_ok` khi đó trả lời trọn câu hỏi — lượt truy cập này có hợp lệ không? — bằng một predicate:

* nó phải **bắt đầu** bên trong cửa sổ (`mmio_region_contains`);
* nó phải **vừa**: `addr + bytes <= end`. Một lượt truy cập bắt đầu bên trong nhưng tràn qua điểm cuối sẽ đọc *thiết bị kế tiếp*, hoặc, ở đỉnh bộ nhớ vật lý, thứ gì đang ở đó. Một cửa sổ mà *kích thước* không là bội của độ rộng truy cập là trường hợp bắt một driver đã giả sử nó được làm tròn lên;
* nó phải **căn biên tự nhiên**, trừ khi vùng được đánh dấu là địa chỉ được theo byte (nhiều bộ điều khiển cũ là vậy). Một lượt truy cập thiết bị lệch biên không phải là "chậm" trên một bus — nó là không xác định, và trên một số bộ điều khiển nó làm đứt đường liên kết.

`mmio_region_find` trả về -1 cho một địa chỉ không cửa sổ nào nhận, nên một driver sai base thì *biết* thay vì ghi đâu đó rồi mới phát hiện sau. `mmio_regions_disjoint` và `mmio_regions_total` che hai lỗi về tập cửa sổ đáng bắt: hai cửa sổ nhận cùng các byte (một base hay kích thước lệch một lũy thừa của mười), và một tổng số mà không ai ngờ tới.

### 41.5. Các trường bit

`mmio_read_field` / `mmio_write_field` / `_set_` / `_clear_` / `_toggle_` là phần số học đọc-sửa-ghi, với mặt nạ được dựng từ **trường** chứ không bao giờ từ giá trị — nên một giá trị rộng hơn trường không thể rò rỉ sang các trường láng giềng. Hai trường hợp được nêu đích danh:

* một trường **bắc qua biên 32-bit** là phần cứng thật, và một lượt truy cập 32-bit không thể cập nhật nó trong một thao tác. `mmio_field_write_ok` trả lời câu hỏi, và đáp án là "hãy dùng một lượt truy cập 64-bit".
* một trường **rộng hơn lượt truy cập** thì hoàn toàn không thể được cập nhật bởi nó: chu trình đọc-sửa-ghi chỉ giữ phần lượt truy cập hẹp che được.

Một trường 64-bit không có mặt nạ, và `-1` là đáp án đúng chứ không phải bug — trường hợp duy nhất mà hàm mặt nạ trả về một số âm.

### 41.6. Barrier, các miền bộ nhớ, và bản đồ LAPIC

`asm!("mfence")` cộng với clobber `"memory"` mặc định là một full fence; `mmio_barrier_name` và `mmio_is_fence` phát biểu ba mức (trình biên dịch / CPU / đầy đủ) dưới dạng dữ liệu. Một lượt truy cập thiết bị nhận mệnh đề **CPU**: không gian thiết bị không chia sẻ với nhân khác theo cách một cấu trúc được-bảo-vệ-bởi-lock được chia sẻ, nên một full fence trên mỗi lần ghi thanh ghi tốn xa nhiều hơn những gì nó mua được.

`mmio_domain` mang khác biệt không phải chỉ là bề nổi: không gian thiết bị trên x86 là **uncacheable**, nên một driver không cần bảo trì cache, trong khi một ánh xạ `Device-nGnRnE` trên aarch64 đòi hỏi các barrier mà một kernel không được phép bỏ — và mã viết trên x86 mà thiếu chúng là sai ở đó. (Tính nhất quán DMA là một câu hỏi khác, và thuộc về Stage 89.)

Bản đồ thanh ghi LAPIC cụ thể và kiểm tra được: một trang, bước nhảy 0x10, và các id là `offset / 4` — đó là lý do các thanh ghi ID (2) và VERSION (3) hợp lệ như mọi thanh ghi còn lại, và là lý do một driver đòi bội của bốn sẽ bác bỏ hai thanh ghi nó cần đầu tiên. `lapic_map_valid` kiểm tra toàn bộ tập, `lapic_encode_delivery` / `_decode_delivery` đặt delivery mode vào các bit 3..6 của một LVT, và `lapic_svr_encode` / `_svr_vector` giữ hai trường mà một lượt ghi SVR đặt — không có thanh ghi spurious-vector riêng, vector chính là byte thấp của SVR. Một LVT phải được **mask** trước khi nguồn của nó được bật, nếu không CPU sẽ nhận một ngắt giả với vector 0 và chết tại một #GP trên vector dành riêng.

### 41.7. Các test chứng minh điều gì

`tests/ok/feat_stage87_mmio.hls` chạy 123 khẳng định được đánh số trên trình thông dịch VÀ dưới dạng một binary native (hosted và `-nostdlib`): mọi độ rộng, quy tắc mặt nạ và mở rộng dấu, căn biên, tính nằm-trong / vừa / căn-biên của cửa sổ, tính rời rạc, toàn bộ mô hình trường bit (kể cả các trường hợp bắc biên và vượt độ rộng), bảng barrier và miền, và bản đồ LAPIC.

`make mmio-acceptance` còn chứng minh thêm **pattern**: các lượt truy cập `asm!` của demo biên dịch `-Werror` được và chạy được, `examples/mmio_demo.hls` minh họa rằng một lượt đọc thiết bị volatile không bị gộp (hai lượt đọc `rdtsc` với một triệu lần lặp ở giữa), bốn constructor có kiểm tra panic lúc chạy, và `hlfmt`/`hllint` sạch.

---

## 42. `core.port` — port I/O x86 có kiểm tra kiểu

Một số port là đại lượng 16-bit, dữ liệu là 8, 16 hoặc 32 bit, và `outb %al, %dx` đưa cái này xuyên qua cái kia. Nửa ngôn ngữ của Stage 88 vì vậy không phải là một kiểu mới mà là một nới lỏng kèm chứng minh: một thanh ghi dưới 64 bit có thể ràng buộc một toán hạng `int` **khi lệnh của template hẹp đúng chừng đó**, và hai độ rộng mà một lệnh port cần thì mỗi cái có bộ mang (carrier) riêng của mình.

### 42.1. Quy tắc bộ mang

```halis
fn out8(p: int, v: int) -> void {
    asm!("outb {0}, {1}", in("a") v, in("dx") p)
    return
}

fn in8(p: int) -> int {
    let mut v: int = 0
    asm!("inb {1}, {0}", out("al") v, in("dx") p)
    return v
}
```

Toán hạng đầu là một ràng buộc dạng **chữ cái**: độ rộng của nó không thể đến từ chữ cái (`"a"` là cả họ thanh ghi tích lũy), nên nó đến từ hậu tố `b` của template và codegen ép toán hạng C thành `int8_t`. GCC khi đó in `%al`. Toán hạng thứ hai là một thanh ghi **có tên**: `dx` tự nói độ rộng của nó, và codegen cho nó một biến thanh ghi `int16_t` để GCC in `%dx`. Một kiểu bộ mang duy nhất không thể diễn đạt cả hai, và đó chính là lý do quy tắc áp dụng theo từng toán hạng.

Đầu ra là một **thanh ghi con có tên** (`out("al")`), vì không có chữ cái ràng buộc nào cho AL: một *biến* thanh ghi kiểu `int8_t` tên `al` mang giá trị, asm dùng `"=r"`, và bước ghi trả lại khôi phục ràng buộc 64-bit.

Cái vẫn bị bác bỏ: một **lệnh 64-bit trên một thanh ghi hẹp**. `movq` với `eax` ràng buộc `%rax` dưới một ràng buộc chữ cái và tự động cắt cụt — đó là bug của Stage 83, và nới lỏng đến mức này không đụng tới nó.

Đoạn disassembly là bằng chứng, và gate kiểm tra nó:

```
ee      out    %al,(%dx)
ec      in     (%dx),%al
66 ef   out    %ax,(%dx)
66 ed   in     (%dx),%ax
ef      out    %eax,(%dx)
ed      in     (%dx),%eax
```

### 42.2. Ảnh chạy được, và không thể chạm vào một port

Một lượt truy cập port là **đặc quyền**. Một ảnh được một host có IOPL sạch chạy sẽ fault ngay lệnh `in` hay `out` đầu tiên, bất kể đọc hay ghi — đó là hành vi phần cứng đúng đắn, và là lý do `examples/port_demo.hls` khai báo sáu lệnh và không gọi cái nào từ `main`. Demo chạy 46 khẳng định mô hình của nó; gate kiểm tra-disassembly các lệnh thật. Đó là cùng hình dạng với demo Stage 83: stub được khai báo, kiểm tra và hạ tầng, và thứ chạy là phần an toàn để chạy.

### 42.3. `core/port.hls` — bản đồ port

HLS thuần, một import `core`, không hiệu ứng. Nửa phần mà một driver thật sự làm sai:

* **Một số port dài 16 bit.** `port_is_legal` chặn nó lại, và `port_has_immediate` / `port_imm_ok` ghi nhận rằng dạng *immediate* 8-bit — `outb %al, %imm8` — là một mã hóa khác của cùng một lệnh và chỉ tồn tại dưới 256. Trộn lẫn hai dạng là cách một driver trò chuyện với một port không tồn tại.
* **Độ rộng dữ liệu là hậu tố của template**, và một `inb` 8-bit đặt byte của nó vào AL và **để nguyên phần còn lại của thanh ghi tích lũy** — nên `port_read` là chiếc mặt nạ đó được viết thành hàm, và `port_write` là đối ngẫu của nó (việc cắt cụt là việc của thiết bị, không phải của driver).
* **PIC 8259.** `pic_icw1` (0x11: bắt đầu chuỗi init, ICW4 được chờ đợi), `pic_icw4_8086` — bit mà một PIC để trống sẽ không chuyển một ngắt tới cho một kernel bảo vệ-mode, và máy chạy cho tới khi thứ gì khác fault. `pic_ocw2_eoi` là con 0x20 trần, vì một EOI không-cụ-thể là một control word không set bit nào khác. Và `pic_eoi_order_is_slave_first`: với IRQ 8..15 thì EOI của **slave** đi trước, rồi mới đến của master. Master-trước là lỗi kinh điển, và triệu chứng là một ngắt thỉnh thoảng không bao giờ hạ được.
* **PIT 8253/8254.** `pit_divisor` là giá trị nạp lại cho một tần số lấy từ đầu vào cố định 1193182 Hz, và một divisor **0 nghĩa là 65536** — bộ đếm là 16-bit và bị quấn, điều mà mọi bug "timer của tôi chạy nhanh gấp 256 lần" đều phải biết. Hai byte được ghi **thấp trước**; đó không phải là một quy ước.
* **PCI.** Port địa chỉ (0xCF8) và port dữ liệu (0xCFC) đều 32-bit, trong khi bus là 8 bit, device là 5, function là 3 và register là 4. `pci_config_address` đóng gói chúng, và `pci_field_fits` từ chối một trường rộng hơn trường chứa nó — phép kiểm tra bắt một phép tính 8-bit tự động quấn vào một thiết bị khác. Mỗi trường còn phải được **mặt nạ** trước khi so sánh, vì một phép dịch trần sẽ đọc cả bit enable nằm phía trên nó.
* **Trạng thái ACPI PM1 là write-1-to-clear.** Ghi số không không xóa được gì cả, và một driver làm thế sẽ chờ mãi một bit mà nó đã xác nhận xong. Quy tắc là `pm1_status_write1_to_clear() == true` vì chế độ hỏng là một cú treo, không phải một con số sai.
* **Độ trễ tuần tự hóa.** Trên CPU hiện đại, một lệnh `out` tới một thiết bị cũ sẽ post một buffer-full, và thiết bị lấy mẫu bus dữ liệu tới ~50 micro giây sau đó; một driver poll một thanh ghi trạng thái ngay sau một lệnh phải chờ, và sự chờ đợi này vô hình trong mã nguồn. `port_delay_cycles` và `port_access_cost_cycles` biến nó thành một **giá trị** — và một MÔ HÌNH, để test khẳng định phép số học thay vì một đo đạc thời gian, vì một test theo thời gian là một test hay thất bại.

### 42.4. Các test chứng minh điều gì

`tests/ok/feat_stage88_port.hls` chạy mô hình trên trình thông dịch VÀ dưới dạng một binary native (hosted và `-nostdlib`).

`make port-acceptance` (7 phần) chứng minh pattern: cả hai dạng port đều biên dịch, hai độ rộng của một lệnh nhận hai bộ mang, đầu ra 8-bit là một biến thanh ghi `int8_t` tên `al`, một template 64-bit trên một thanh ghi hẹp vẫn bị bác bỏ, sáu lệnh của demo liên kết `-Werror` được và disassembly thực sự chứa cả sáu, `main` không phát bất kỳ lượt truy cập port nào, ảnh demo chạy được, và năm dò hành vi đều đạt trên cả ba đường thực thi.

---

## 43. Bộ đệm an toàn DMA

Một thiết bị có khả năng DMA không quan tâm dữ liệu của bạn ở đâu. Nó quan tâm đúng hai điều, và một kernel sai một trong hai sẽ mất dữ liệu theo cách rất khó thấy:

1. bộ đệm phải là **VẬT LÝ**. Một descriptor nêu một địa chỉ vật lý; thiết bị không có page table. Trên một hệ thống nơi kernel sống ở nửa cao, một descriptor dựng từ một địa chỉ ảo sẽ trỏ một bus master vào hư vô.
2. bộ đệm không được **DI CHUYỂN**. Một bộ thu gom tái định vị sẽ trao thiết bị một descriptor cho các byte không còn ở đó nữa, và sự hỏng hóc nổi lên sau đó, trong mã không liên quan.

Không lỗi nào trong hai lỗi này là một fault. Cả hai đều âm thầm, và đó là lý do Stage 89 đặt chúng vào nơi một driver kiểm tra được.

### 43.1. `core/dma.hls`

HLS thuần, một import `core`, không hiệu ứng — nên mọi quy tắc dưới đây được khẳng định giống hệt nhau trên trình thông dịch, trên một binary hosted và trên một binary `-nostdlib`.

**Hai yêu cầu, thành một cặp kiểm tra được.** `dma_alignment_ok` (một lũy thừa của hai nằm trong 1..=4096) và `dma_is_aligned` là những gì một thiết bị phát biểu về các bộ đệm của mình; `dma_size_ok` bác bỏ một độ dài bằng không, vốn là một bug chứ không phải no-op (thiết bị coi đó là "chẳng có gì để làm", không phải một lỗi), và một độ dài không là bội của đơn vị của thiết bị. `dma_alignment_class` đặt tên cho các bậc thường gặp — 4, 8, 64 (một dòng cache), 256 (đơn vị tự nhiên của một engine descriptor), 4096 (một trang, điều khiến một địa chỉ vật lý dùng được mà không cần bản sao bounce).

**Tính nhất quán đi theo hướng.** Đây là quy tắc có chế độ hỏng tệ nhất:

| Hướng | CPU phải | Bỏ qua nó trông như |
|---|---|---|
| `ToDevice` | **flush** các dòng nó đã ghi | thiết bị nhận byte cũ — "bug thiết bị" |
| `FromDevice` | **invalidate** các dòng đã cache | CPU đọc chính cache của mình và không bao giờ thấy dữ liệu đến — "lần truyền luôn trả về toàn số 0" |
| `Both` | invalidate *trước*, rồi flush sau | một giá trị bị xé (torn) vượt qua mọi kiểm tra độ dài |

`dma_needs_flush` / `dma_needs_invalidate` / `dma_needs_both` phát biểu nó, và THỨ TỰ quan trọng ở trường hợp thứ ba: dòng cũ bị vứt trước khi thiết bị ghi, và các lượt ghi sau đó của chính CPU được viết lại sau.

**Descriptor.** Một `DmaDesc` giữ một địa chỉ *vật lý*, một độ dài, một hướng, độ rộng địa chỉ và độ căn biên — và mỗi trường là một cách để sai:

* `dma_addr_ok(addr, bits)` từ chối một địa chỉ mà một descriptor 32-bit không giữ nổi. Đó là phép cắt cụt trao thiết bị một con trỏ vào một **trang vật lý khác**, và là lý do một descriptor 64-bit vẫn chưa phải là một descriptor ảo.
* `dma_desc_covers` là phép kiểm tra descriptor-ngắn — nguyên nhân phổ biến nhất của "thiết bị ghi ít hơn tôi tưởng", và là một thành công âm thầm phía thiết bị.
* `dma_desc_one_page` / `dma_desc_pages` trả lời "cái này có bắc qua biên trang không", điều mà một bus master phải được báo. Chú ý tham số `page_shift`: nó là một **logarit**. Lấy *kích thước* trang rồi dịch theo nó là một no-op âm thầm khiến mọi đáp án thành 1 — `dma_page_shift` là phép chuyển đổi có tên.
* `dma_desc_new` là constructor CÓ KIỂM TRA: độ dài bằng không, địa chỉ lệch biên, địa chỉ không vừa độ rộng, và độ căn biên không phải lũy thừa của hai đều panic thay vì trở thành descriptor mà thiết bị sẽ diễn giải.

**Cửa sổ nhìn thấy được bởi thiết bị.** Một `DmaWindow` là thứ một driver trao cho một IOMMU: một vùng vật lý, số ánh xạ còn sống, và id thiết bị. Việc hạch toán chính là điểm mấu chốt — một bộ đệm phải được **bỏ ánh xạ trước khi các trang của nó được giải phóng**, nếu không IOMMU sẽ tiếp tục dịch một trang mà kernel đã trả lại cho bộ cấp phát. Nên `dma_all_unmapped` là điều kiện tiên quyết và nó là một giá trị mà driver có thể khẳng định. `dma_map` từ chối vượt quá điểm cuối của cửa sổ (cách mà một IOMMU kết thúc việc che phủ bộ nhớ mà thiết bị chẳng có lý do gì để chạm tới), và `dma_unmap` **kẹp** về 0 thay vì quấn — một bộ đếm bị quấn là một số không dấu khổng lồ và một mục không bao giờ biến mất.

**Bộ đệm bounce.** Phương án dự phòng khiến một thiết bị có DMA dùng được mà hoàn toàn không cần bộ đệm vật lý: copy vào, DMA bộ đệm bounce, copy lại. Kích thước chính là điểm mấu chốt, và là lý do một bộ đệm bounce không thể là một biến cục bộ stack: nó phải chứa **lần truyền lớn nhất mà thiết bị có thể tạo ra**, và điều đó chỉ biết được *sau khi* thiết bị đã chấp nhận yêu cầu. `bounce_begin` / `bounce_end` mang một cờ `in_flight` vì một driver khởi động lần truyền thứ hai trong khi một lần đang chạy đã trao thiết bị một bộ đệm cho hai lần truyền, và sự hỏng rơi vào cái nào xong thứ hai. `bounce_cost_bytes` là cái giá — hai bản sao mỗi byte — và nó là một **mô hình**, để test khẳng định phép số học thay vì một đo đạc thời gian.

### 43.2. Các test chứng minh điều gì

`tests/ok/feat_stage89_dma.hls` chạy 49 khẳng định được đánh số trên trình thông dịch VÀ dưới dạng một binary native (hosted và `-nostdlib`): các quy tắc căn biên và kích thước, ba trường hợp nhất quán, descriptor (độ rộng địa chỉ, độ che, tính nằm trong trang, cái bẫy logarit), cửa sổ và phép toán map/unmap, và kỷ luật bounce.

`make dma-acceptance` (6 phần) chứng minh các constructor được kiểm tra (năm panic lúc chạy, mỗi cái được bộ kiểm tra chấp nhận trước), chạy năm dò hành vi và ok-test trên cả ba đường thực thi, chạy demo, kiểm tra các công cụ, và khẳng định tường minh **sáu thuộc tính mà driver thật sự dựa vào** — để một thay đổi sau này đối với module không thể lặng lẽ đánh rơi một cái.

---

## 44. `core.sync.nolock` — các nguyên thủy lock-free

Mọi thứ lock-free đều đứng trên việc sắp xếp lại nào được phép, và bốn thứ tự bộ nhớ không hoán đổi cho nhau được. Stage 90 chuyển giao chúng như một **mô hình**: các thứ tự bộ nhớ, các tổ hợp đọc-sửa-ghi, sequential lock, RCU và biến thể hazard pointer, tất cả dưới dạng giá trị. Một mô hình là thứ biến các quy tắc quan trọng — lượt thử lại của reader, điều kiện tiên quyết của việc thu hồi, việc bỏ cuộc của một vòng CAS — thành *đáp án* thay vì các cuộc đua, và nhờ vậy kiểm tra được.

### 44.1. Các thứ tự bộ nhớ

| Thứ tự | Cho phép | Dùng bởi |
|---|---|---|
| `Relaxed` | không sắp xếp lại gì cả | một bộ đếm không ai khác đọc |
| `Acquire` | không gì **sau** lệnh nạp này được nhấc lên trên nó | lượt đọc thứ hai của một seqlock; nhận một con trỏ RCU |
| `Release` | không gì **trước** lệnh lưu này bị chìm xuống dưới nó | xuất bản; kết thúc một vùng ghi |
| `AcqRel` | cả hai — thứ mà một compare-exchange cần | một CAS đã thành công |

`mem_order_has_acquire` / `_release` là hai bit, và chúng là khác biệt mà mọi seqlock và mọi lần xuất bản RCU xoay quanh: một `Release` thì **không** acquire, và một `Acquire` thì **không** release. `mem_order_stronger` là phép kiểm tra bắt được "cái này cần release mà ai đó viết relaxed" — thay một release bằng một thứ tự relaxed sẽ lặng lẽ làm yếu đi bảo đảm, và phép kiểm tra là một giá trị.

Một lệnh lưu không thể mang `Acquire`, và `mem_order_store_legal` nói rõ điều đó: acquire nói về việc gì mà một *lệnh nạp* không được nhấc lên trên, và một lệnh lưu không nhấc gì cả. (Một lệnh nạp `Release` thì hợp lệ nhưng chỉ cho nửa release, vì vậy hai câu hỏi tách rời nhau thay vì gộp thành một phép kiểm tra "thứ tự này có hợp lệ không" duy nhất.)

### 44.2. Đọc-sửa-ghi

`atomic_fetch_add` / `_sub` / `_and` / `_or` / `_xor` và `atomic_cas`, dưới dạng giá trị. Hai quy tắc mà các test đóng đinh:

* Một compare-exchange **luôn luôn** dùng `AcqRel` khi thành công. Một CAS đã thành công vừa xuất bản (release) vừa tiêu thụ (acquire) một thứ; một kernel đặt cái nào lên một cờ là một kernel rồi sẽ có ngày chạy với cờ tắt.
* `atomic_cas_loop` trả về `(ok, iterations)`, và `atomic_cas_loop_gave_up` là nửa quan trọng: **bỏ cuộc không phải là thành công**. Một driver coi nó là thành công sẽ có một cập nhật bị mất. Vòng lặp bị chặn trên, và `atomic_cas_budget_ok` là lời nhắc rằng một vòng CAS *không chặn trên* trong một kernel là một livelock đang chờ xảy ra.

Một cái bẫy mà test cố tình bước vào: mỗi RMW nhận giá trị **đã cập nhật**. Xâu chuỗi từ giá trị gốc sẽ âm thầm tính ra lần cập nhật chưa từng xảy ra.

### 44.3. Sequential lock

Một seqlock bảo vệ một cấu trúc chủ-để-đọc. Writer tăng bộ đếm theo **chẵn → lẻ**, ghi, rồi **lẻ → chẵn** kèm một release để các lượt ghi dữ liệu thấy được trước khi bộ đếm nói vậy. Reader đọc bộ đếm, đọc dữ liệu, đọc bộ đếm lần nữa, và thử lại trừ khi `seqlock_read_ok` nói khác.

`seqlock_read_ok(s1, s2)` là toàn bộ quy tắc, và nó có một nửa tế nhị: **lẻ và không đổi là không an toàn**. Một writer đang ở bên trong chưa tăng bộ đếm qua giá trị mà reader nhìn thấy, nên hai lượt đọc *đồng thuận* trong khi dữ liệu đang bị xé. Một reader chỉ kiểm "cùng giá trị" sẽ chấp nhận dữ liệu bị xé; một reader chỉ kiểm "chẵn" sẽ xoay quanh một writer chậm mãi mãi. Hàm đòi chẵn **và** không đổi, và test khẳng định trường hợp lẻ-và-không-đổi bị từ chối.

`seqlock_begin_write` cũng panic trên một bộ đếm lẻ: bắt đầu một lượt ghi ở thời điểm đó nghĩa là hai writer chồng lấn, và dữ liệu của cái thứ hai là thứ reader sẽ thấy.

### 44.4. RCU

Xuất bản / đọc / cho nghỉ hưu / thu hồi, với hai quy tắc làm nó an toàn và dễ phát biểu sai:

* Một reader chỉ được giữ con trỏ tới một đối tượng đã xuất bản **chỉ trong thời gian** nó ở bên trong một vùng tới hạn phía đọc.
* Một đối tượng đã nghỉ hưu chỉ được giải phóng **chỉ khi** không reader nào còn có thể ở bên trong một vùng như vậy.

`rcu_try_reclaim` giải phóng mọi thứ đã nghỉ hưu và trả về trạng thái không đổi khi `readers > 0` — đó là toàn bộ lập luận tính đúng đắn, và nó là một giá trị mà test khẳng định được. Bộ đếm `rcu_unsafe` / `rcu_safe` là cùng cửa sổ dành cho một reader không thể bọc lượt truy cập của mình trong vùng tới hạn.

### 44.5. Hazard pointer

Dành cho một reader không thể giữ vùng tới hạn quanh toàn bộ lần dereference. `hazard_acquire` xuất bản con trỏ rồi **đọc lại vị trí đó**, so sánh lượt đọc lại với cái reader đã nạp; một khác biệt nghĩa là một writer đã di chuyển con trỏ ở khoảng giữa, và reader phải bắt đầu lại. Thiếu lượt đọc lại đó, một lần nghỉ hưu nằm giữa lượt nạp và lượt xuất bản bị bỏ sót hoàn toàn, và con trỏ bị giải phóng dưới chân reader. `hazard_release` thả hazard, và một hazard bị rò rỉ tốn bộ nhớ chứ không tốn an toàn — mọi số hazard khác không trì hoãn mọi lần thu hồi, và đó là tính bất đối xứng khiến chế độ hỏng của giao thức này trở nên rẻ.

### 44.6. Phần hạ tầng, và một lỗ hổng đã biết

`asm!` là thứ mà một nguyên thủy lock-free hạ xuống (Stage 83 trao cho nó các quy tắc thanh ghi và clobber mà một kernel cần), và gate kiểm tra những gì trình biên dịch sở hữu: **lớp toán hạng bộ nhớ** (`in(mem) x` → `"m"`, vốn là nửa vị trí của một phép đọc-sửa-ghi) và **các clobber `"cc"` và `"memory"` mặc định** biến một lượt truy cập thành một rào chắn mà trình biên dịch sẽ không dời bộ nhớ qua.

**Lỗ hổng, được phát biểu ra thay vì bị che đậy:** một phép đọc-sửa-ghi *có lock* cần một **đích bộ nhớ**, và `asm!` của HLS không có ràng buộc ghi `"+m"`. Trình assemble đúng quy cách từ chối một đích *thanh ghi* có lock, nên `lock addq %rcx, %rax` không assemble được. `lock cmpxchgq` — nguyên ngữ vòng CAS kinh điển — thì được, vì nó nêu một toán hạng bộ nhớ ngay trong template. Gate **đóng đinh lỗ hổng này**: nó khẳng định trình biên dịch chấp nhận một nguồn cho phép cộng có lock, và rằng trình assemble sau đó bác bỏ nó bằng quy tắc đích-phải-là-bộ-nhớ của mình, để một bản phát hành sau này vá được lỗ hổng sẽ làm phép kiểm tra này đỏ lên thay vì lặng lẽ để tài liệu sai.

### 44.7. Các test chứng minh điều gì

`tests/ok/feat_stage90_atomics.hls` chạy 54 khẳng định được đánh số trên trình thông dịch VÀ dưới dạng một binary native (hosted và `-nostdlib`): bốn thứ tự và cả hai bit, quy tắc lưu, phép kiểm tra tăng cường thứ tự, chuỗi RMW, các trường hợp thành công/thất bại/bỏ-cuộc của CAS, giao thức chẵn-lẻ của seqlock và quy tắc của reader (kể cả lẻ-và-không-đổi), điều kiện tiên quyết thu hồi của RCU khi có và không có reader bên trong, và lượt đọc lại của hazard.

`make atomics-acceptance` (6 phần) chạy những thứ đó trên cả ba đường thực thi, kiểm tra lớp bộ nhớ và clobber của phần hạ tầng, đóng đinh lỗ hổng locked-RMW mô tả ở trên, và chạy demo cùng các công cụ.

## 45. An toàn ngắt đã được kiểm chứng — không cấp phát trong ngữ cảnh IRQ

Một interrupt handler chạy trên stack của ngữ cảnh bị ngắt trong khi ngữ cảnh đó có thể đang ở bất kỳ đâu — kể cả bên trong `malloc`, giữ chính lock của bộ cấp phát. Một lần cấp phát trong ngữ cảnh IRQ là một deadlock hoặc một heap hỏng, và không cái nào hiện lên trong test; cả hai đều hiện lên lúc 3 giờ sáng trên phần cứng. Stage 91 biến thuộc tính này thành thứ **được chứng minh, không phải được trông chờ**: trình biên dịch bác bỏ bất kỳ `#[irq_handler]` nào có thể với tới một lần cấp phát, bắc cầu qua toàn bộ đồ thị gọi của nó, kèm một chuỗi witness nêu đường đi — và làm thế bằng đúng những từ giống nhau từ CẢ HAI front-end (`boot.py --check` và `hlc --audit`).

### 45.1. Thuộc tính

Với mỗi hàm được đánh dấu `#[irq_handler]` hoặc `#[irq_handler(N)]`, bộ kiểm tra duyệt đồ thị gọi theo chiều rộng từ handler (kể cả chính handler và các nút `@default.<Struct>` tổng hợp mà một phép dựng có thể kéo vào). Nếu BẤT KỲ nút nào với tới được chứa một cấu trúc có-thể-cấp-phát, chương trình bị bác bỏ:

```
#[irq_handler(32)] on 'kbd_isr' is not interrupt-safe: an allocation
may be reached through kbd_isr -> enqueue — 'enqueue' calls the builtin
'read_file'. An interrupt handler runs while the interrupted code may
hold the allocator lock; it must not allocate.
```

Chuỗi witness là đường đi NGẮN NHẤT (duyệt theo chiều rộng, enqueue có sắp xếp), nên nó tất định: lần biên dịch lại bootstrap giữ nguyên từng byte, và cả hai front-end in ra cùng những từ. Một `#[irq_handler]` trần báo cáo không kèm số vector; audit xuất bản một dòng cho mỗi handler đã được chứng minh:

```
  Interrupt safety (Stage 91): every #[irq_handler] is proved to reach no allocation:
    IRQ vector 32: 'kbd_isr' — allocation-free (proved over 2 call-graph nodes)
```

### 45.2. Phân loại bảo thủ

"Có thể cấp phát" thắng mọi thế cân bằng. Bộ kiểm chứng suy luận về NGÔN NGỮ, không phải về một quyết định bố cục: một danh sách mà phân tích thoát (escape analysis) ĐÃ CÓ THỂ đặt trên stack vẫn được tính, vì một IRQ handler chẳng có lý do gì để dựng danh sách cả — sự tinh chỉnh ấy cố ý không được nối vào. Các cấu trúc có-thể-cấp-phát, mỗi cái kèm cụm từ mà chẩn đoán dùng:

| Cấu trúc | Tại sao nó cấp phát | Cụm từ chẩn đoán |
|---|---|---|
| `[a, b, ...]` | `hl_list_new` + các box phần tử | `builds a list` |
| `map_new()` | `hl_map_new` (slot được calloc) | `calls the builtin 'map_new'` |
| `s + t` trên `str` | `hl_str_concat` | `concatenates strings` |
| `str(x)` trên int/float/bool, các phương thức `to_str()` | `hl_str_from_*` | `converts a value to its text form` |
| `list.push(v)` | `hl_list_push` realloc (mảng DI CHUYỂN) | `calls 'list.push' on a heap list` |
| `map.set(k, v)` | có thể lớn dần (`hl_map_grow`) | `calls 'map.set' on a heap map` |
| `map.keys()` | dựng một danh sách mới tinh | `calls 'map.keys' on a heap map` |
| `s.slice/split/trim` | các chuỗi heap mới tinh | `calls 'str.slice' on a string` (v.v.) |
| `chan.send / try_send` | malloc các nút thông điệp | `sends on a channel` |
| `clone(x)` | đối số là kiểu heap sở-hữu theo quy tắc | `clones a heap value` |
| builtin trả về giá trị heap mới (`read_file`, `args`, `range`, `join`, `chr`, `env_get`, `fs_read_dir`, họ spawn/stream, ...) | `str`/`list`/`map`/handle mới | `calls the builtin 'NAME'` |
| một lời gọi `extern "C"` | mù mờ với phép chứng minh này — phía C có thể malloc | `calls the extern fn 'NAME' (a C call this proof cannot see into)` |

KHÔNG phải có-thể-cấp-phát: số học và so sánh vô hướng, đánh chỉ số và `.get/.set/.pop/.len/.has/.get_or` (trong khả năng chứa), `str.find / contains / starts_with / ends_with / byte_at / to_int`, việc dựng enum và struct (struct C thuần; giá trị mặc định của một trường đang dựng bị bắt qua nút `@default` của chính nó — `the field default of struct 'X' builds a list`), `panic`, `print`, và các builtin có hiệu ứng nhưng phẳng (`write_file`, các thao tác fd `net_*`, họ `math_*`, họ bitwise `int_*`, `clock_ms`, họ thread).

### 45.3. Hai quyết định tín nhiệm được ghi chép

**`asm!` không phải là một lần cấp phát.** Các toán hạng của nó nằm trên thanh ghi theo hợp đồng Stage 83, và template không mang lời gọi nào mà trình biên dịch có thể chọn nhầm. Tin tưởng template là cùng mức tin tưởng mà ABI vốn đã nhận — một lượt ghi EOI MMIO hay một đóng dấu TSC bên trong handler là việc IRQ bình thường, và bác bỏ nó sẽ làm các handler mmio/port/atomics của Stages 87–90 không dùng được. Hợp đồng là: một template `asm!` không được chuyển điều khiển tới một bộ cấp phát, y như nó không được phá thanh ghi do trình biên dịch sở hữu.

**Một lời gọi `extern "C"` LÀ một lần cấp phát.** Phép chứng minh không nhìn thấy vào trong C, nên phân loại bảo thủ coi chỗ gọi là cấp phát. Một handler cần với tới C nên bọc lời gọi sau một hàm Halis thuần mà kernel kiểm soát — hoặc phía C phải không cấp phát theo kỷ luật riêng của nó; bộ kiểm chứng từ chối đoán mò.

### 45.4. Thứ tự chạy và tính chẵn lẻ

Pass này chạy sau điểm bất động hiệu ứng (effects fixpoint) (đồ thị gọi phải hoàn chỉnh; mọi chỗ cấp phát mà phần kiểm tra thân ghi lại phải đều tồn tại) và trước ngân sách stack Stage 82, trên cả hai front-end. Bảng phân loại sống đúng một lần mỗi front-end — `ALLOC_BUILTINS` / `ALLOC_METHOD_OPS` trong `boot/checking/helpers.py`, được phản chiếu nguyên văn thành `alloc_builtin_reason` / `alloc_method_reason` trong `src/hlc/checker.hls` — và gate chứng minh hai cái bác bỏ cùng các chương trình bằng cùng từ ngữ, theo giao thức chẵn lẻ Stage 86.

### 45.5. Các test chứng minh điều gì

Tám chương trình fail đóng đinh các hình dạng bị bác bỏ (một literal danh sách ngay trong handler, một hàm trợ giúp nối chuỗi, một hàm trợ giúp đọc file, một `clone`, một lời gọi extern, một phép dựng map, một giá trị mặc định của trường đang dựng, `str(int)`), mỗi cái bị bác bỏ GIỐNG HỆT bởi cả hai front-end. Chín probe tổng hợp che phần còn lại của bảng có-thể-cấp-phát; một probe an toàn (đọc, so sánh, `to_int`, một hàm trợ giúp thuần, các trường của khung) được chấp nhận trên cả hai. Phần chuỗi-witness chứng minh hình dạng bắc cầu và quy tắc đường-ngắn-nhất. `tests/ok/feat_stage91_irqsafe.hls` chạy thế giới được chấp nhận trên trình thông dịch, native, và như một ảnh `-nostdlib`: các handler hạch toán tick, đóng dấu qua `asm!`, và không bao giờ chạm heap.

`make irqsafe-acceptance` (7 phần) chạy tất cả những thứ đó cộng thêm các dòng audit, demo, và các công cụ.

## 46. Bản build cross-bootstrappable — từ trình thông dịch đến hlc freestanding

Chiếc thang bootstrap trước đây kết thúc ở một trình biên dịch hosted: Stage-0 (trình thông dịch Python chạy `hlc.hls`) build `hlc.c`, gcc liên kết nó với libc, và `hlc` native tự biên dịch lại mã nguồn của mình đúng từng byte. Stage 92 kéo dài chiếc thang thêm một bậc:

```
Stage-0  ->  hosted hlc  ->  freestanding hlc (bin/hlc-fs)
```

`bin/hlc-fs` là trình biên dịch được biên dịch KHÔNG CÓ LIBC: liên kết `-ffreestanding -nostdlib`, số ký hiệu libc không định nghĩa bằng không, vào chương trình qua crt0 của chính nó. Nó biên dịch chương trình — và biên dịch lại chính trình biên dịch — đúng từng byte như trình biên dịch hosted. Thuộc tính mà chiếc thang chứng minh: **bậc cuối cùng là cùng một nguồn với bậc đầu tiên, bất kể nó được build thế nào**.

### 46.1. Cờ

`hlc --no-libc` biên dịch một nguồn HOSTED (một crate có `main`, hiệu ứng OS được phép) với runtime no-libc thay vì libc. TU được phát sinh khác bản hosted đúng bốn cách:

* prelude no-libc thay thế các include libc (`HL_NO_LIBC 1`, ba header freestanding + stdarg, không header libc nào);
* `main` nhận tham số ABI thứ ba và chụp nó lại: `int main(int argc, char** argv, char** envp) { hl_environ = envp; ... }`;
* một crt0 theo sau main: một `_start` NAKED (naked vì cùng lý do với entry freestanding — prologue không được di chuyển RSP trước bước căn biên lại) đọc argc/argv/envp từ stack ban đầu, căn biên lại, gọi main, và thoát bằng một lệnh `exit_group` thô với giá trị trả về của main;
* các shim tên-libc của runtime (`#define fopen hl_nl_fopen`, ...) định tuyến các lời gọi libc mà nó với tới về các định nghĩa dựa trên syscall.

`--no-libc` trên một crate `#![freestanding]` bị bác bỏ với chẩn đoán riêng của nó — một crate freestanding đã phát sinh `_start` riêng và runtime riêng của nó; cờ này là chế độ build nguồn-HOSTED, và tổ hợp ấy là một mâu thuẫn mà trình biên dịch phát biểu thẳng thắn.

### 46.2. Runtime no-libc

Prelude chia sẻ các khối được trích xuất của prelude freestanding (các nguyên thủy memory/string viết tay, các khai báo runtime-hosted đã chết, các predicate float chính xác từng bit) và thêm:

* **lớp syscall thô** — một khối inline-asm cho mỗi kiến trúc (x86-64 native; số hiệu aarch64 và riscv64 được mang theo cho các build chéo cùng kiến trúc): `read/write/close/openat/mmap/getcwd/newfstatat/exit_group`;
* **arena dựa trên mmap** — cùng hình dạng với bump arena freestanding (header kích thước 8-byte, realloc copy), nhưng kho lùi là 1 GiB không gian địa chỉ ảo RESERVED được cam kết bằng cách chạm, vì một lần biên dịch self-hosting cấp phát vượt xa một miền tĩnh 1 MiB (RSS chỉ tăng cho những trang thực sự được chạm);
* **các stream std dựa trên fd** — `FILE` là `{ int fd; }`, `stdout`/`stderr` là các fd 1 và 2, và `fopen/fread/fwrite/fclose/fputc/fflush` là các định nghĩa thật dựng trên `openat`/`read`/`write`;
* **các shim mà trình biên dịch với tới** — `fprintf`/`snprintf` (một bộ định dạng có chặn: `%s %c %% %d %u %ld %lld %f/%.Nf`; các specifier lạ được cho qua nguyên văn), `exit`, `atexit` (no-op — PGO dump không bao giờ chạy trong một bản build no-libc), `getenv` (quét environ đã chụp; hiểu quy ước `getcwd(NULL, 0)` của glibc), `getchar`, `strtod` (tích lũy long-double, làm tròn đúng cho mọi đầu vào tới 17 chữ số có nghĩa; số mũ kẹp tại ±400), `realpath` (chuẩn hóa VĂN BẢN — giải `.` và `..` và gộp các dấu phân cách nhưng không đi theo symlink, việc đó cần các vòng readlink), `strncpy`, `getcwd`, và `stat` — một hàm static đen tên đúng là `stat` (một macro sẽ làm hỏng các khai báo `struct stat st`) — dựng trên `newfstatat` vào bố cục kernel 144 byte thật, để `file_exists` / `fs_size` / `fs_is_dir` trả lời bằng dữ liệu thật;
* **`simd_cpu_supports`** thăm dò cùng các bit tính năng bằng một CPUID thô thay vì `__builtin_cpu_supports`, vốn sẽ kéo `__cpu_model` của GCC từ libgcc.

### 46.3. Những lỗ hổng trung thực

Một TU no-libc phải COMPILE được cả ở nơi nó không thể CHẠY (cùng quy tắc mà prelude freestanding đặt ra: các đoạn chết vẫn biên dịch, `-Wl,--gc-sections` loại chúng). Nhưng ranh giới được vẽ tại LINK: các *kiểu* pthread của runtime concurrency được khai báo để các đoạn của nó biên dịch được, trong khi các *hàm* pthread không được khai báo — một chương trình `--no-libc` với tới `spawn()` sẽ hỏng link tại `pthread_create`; cái với tới `fs_read_dir` hỏng tại `opendir`; người dùng libm hỏng tại các tên hàm math. Gate đóng đinh điều này: lỗ hổng là một ký hiệu không-định-nghĩa có tên, không phải một hành vi lệch chuẩn âm thầm. (Thread cần một libc hoặc một runtime mà chưa ai viết cho chế độ này; giả vờ ngược lại sẽ che giấu sự thật.)

### 46.4. Gate chứng minh điều gì

`make xbootstrap-acceptance` (7 phần): cờ và quy tắc xung đột của nó; hình trạng runtime (lớp syscall, arena 1 GiB, các stream fd, không header libc nào); chiếc thang đầy đủ (`make bootstrap-nolibc` — trình biên dịch freestanding biên dịch lại trình biên dịch đúng từng byte và thống nhất với trình biên dịch hosted từng byte một); sự trung thực của binary (`ldd`: không phải một executable động; `nm -u`: không có ký hiệu libc nào); tính chẵn lẻ — các chương trình hosted và `no_std` biên dịch giống hệt từng byte và `--audit` thống nhất từng từ một; một chương trình no-libc thật (ghi/đọc file, env, cwd, các chuyển đổi float và int) chạy tới đúng exit code của trình thông dịch; và các lỗ hổng được đóng đinh (spawn → `pthread_create`, liệt kê thư mục → `opendir`, mỗi cái một lỗi link có tên).

## 47. Target bare-metal — `x86_64-unknown-none` trước tiên

Stage 92 kết thúc thang bootstrap ở một trình biên dịch freestanding. Stage 93 quay sang các ảnh mà trình biên dịch đó BUILD: `--target <triple>` đặt tên cho chiếc máy bare-metal mà đoạn C dành cho, và ba triple đầu tiên là các Stage 93–95 trong lộ trình — `x86_64-unknown-none` (stage này), `aarch64-unknown-none` (Stage 94) và `riscv64-unknown-none` (Stage 95). `-none` là ABI: không OS, không libc, không runtime hosted — chiếc máy mà C backend đã có thể mô tả từ Stage 77, giờ được đặt tên như một bản build hạng nhất.

### 47.1. Cờ

`hlc --target x86_64-unknown-none` (và cùng cờ đó trên `boot.py`) làm ba việc:

* **nó ngầm định `#![freestanding]`** — một ảnh bare-metal không có OS nào đỡ nó. Sự ngầm định được áp dụng sau parse (một `#![freestanding]` tường minh trong nguồn không được làm guard chống-thuộc-tính-trùng kích hoạt) và trước check, để toàn bộ ranh giới freestanding — std bị cấm, extern bị cấm, hiệu ứng bị cấm — đi cùng triple. Đầu ra `--audit` phát biểu cả hai sự thật, giống hệt từ cả hai front-end: `Crate mode: #![freestanding] ...` và `Target: x86_64-unknown-none (bare-metal, integer-only)`;
* **nó cưỡng chế kỷ luật chỉ-số-nguyên** (§47.2);
* **nó đóng dấu lên C** dòng `// target: x86_64-unknown-none (bare-metal, integer-only, freestanding)` để lai lịch của ảnh sống sót vào artifact.

Hai tổ hợp cờ bị từ chối, với cùng từ ngữ từ cả hai front-end: `--no-libc` (chế độ no-libc HOSTED — crt0 của nó chụp argc/argv/envp và gọi main, điều đối lập hoàn toàn với một ảnh bare-metal mà `_start` của nó CHÍNH LÀ chương trình) và `--target-feature` (mọi ISA SIMD mà các đường nhanh biết đều tính toán trong các thanh ghi dấu phẩy động mà kernel chưa lưu). Một triple lạ bị từ chối kèm danh sách đăng ký trong thông điệp.

### 47.2. Kỷ luật chỉ-số-nguyên

Một kernel không được chạm FPU trước khi đã lưu trạng thái FP — và trên các chuỗi công cụ bare-metal, phần cứng hay trình biên dịch từ chối thẳng (`-mgeneral-regs-only` trên x86-64 và AArch64; rv64imac không có thanh ghi float nào cả, nên một phép toán float hạ xuống một lời gọi soft-float libgcc mà `-nostdlib` không thể phân giải). Halis từ chối nó TRƯỚC, ngay lúc biên dịch, tại hai nơi một giá trị float có thể ra đời:

* một **literal float** — `float literals are not available on target <triple> (bare-metal targets are integer-only)`;
* một **chú thích kiểu float** — trường struct, payload enum, tham số, let binding và kiểu trả về đều chảy qua `require_type` (cộng thêm phép kiểm tra kiểu trả về, vốn có chẩn đoán riêng và được nối riêng): `the type '<T>' is not available on target <triple> (bare-metal targets are integer-only)`.

Không còn nơi ra đời nào khác. Khi không có literal float và không có chú thích float trong crate, không giá trị kiểu float nào tồn tại được, nên không phép số học float nào qua được kiểm tra kiểu — kỷ luật là khép kín, không phải heuristic. Cả hai front-end cài đặt cùng các hook và phát các thông điệp giống hệt từng byte; gate so sánh chúng từng từ một.

### 47.3. Ảnh

`_start` naked của C backend (Stage 77) đã mang sẵn exit syscall thô của cả ba kiến trúc sau `#if defined(__x86_64__) / __aarch64__ / __riscv`; một bản build bare-metal đổi RUNTIME bao quanh nó, không đổi entry:

```
hlc --target x86_64-unknown-none prog.hls prog.c
gcc -O2 -mgeneral-regs-only -ffreestanding -nostdlib -nostartfiles \
    -fno-stack-protector -fno-pie -no-pie -ffunction-sections \
    -Wl,--gc-sections,-T,targets/x86_64-unknown-none.ld \
    -o prog prog.c
```

`targets/x86_64-unknown-none.ld` đặt ảnh tại **1 MiB** (nơi một bootloader Multiboot2 hay `qemu-system-x86_64 -kernel` đặt nó), và `-ffunction-sections` cho `_start` input section riêng để `KEEP(*(.text._start))` của script ghim nó vào đáy — lệnh đầu tiên của ảnh CHÍNH LÀ entry, điều mà một loader nhảy tới địa chỉ đáy (thay vì tới điểm vào ELF) đòi hỏi. Các section siêu dữ liệu Stage 84 và các keep boot-header Stage 85 được mang qua từ `link.ld`, nên một crate `#![boot_header(multiboot2)]` liên kết không đổi; `.eh_frame` bị vứt đi (không unwinder, không bảng unwind), `.bss` là `NOLOAD`. Ảnh chạy được trên mọi host x86-64: một ảnh freestanding không cần sự hợp tác của OS nào ngoài syscall exit thô.

`hlcross --target` lái toàn bộ pipeline (hlc `--target` + liên kết freestanding + script), và từ chối `--target-feature` trên các triple bare-metal vì cùng lý do như trình biên dịch.

### 47.4. Gate chứng minh điều gì

`make triple-x86_64-acceptance` (8 phần): bề mặt CLI (danh sách đăng ký, và các tổ hợp bị từ chối — cùng từ ngữ từ cả hai front-end); các lần bác bỏ chỉ-số-nguyên (tám probe — một literal, một tham số, một kiểu trả về, một trường struct, một payload enum, một let, một phần tử `list[float]`, một đối số `Cell[float]` — mỗi cái bị cả hai trình biên dịch bác bỏ bằng cùng từ ngữ, và mỗi cái vẫn là một crate hosted HỢP PHÁP, vì thế chúng nằm trong `tests/bare/` chứ không phải `tests/fail/`); sự ngầm định freestanding (chẵn lẻ audit trên một crate chưa từng khai báo nó, std bị từ chối); hình trạng phát sinh (con dấu, TU 3-header, nhánh exit x86-64); ảnh (ELF64 LE, EM_X86_64, entry 0x100000, `_start` là ký hiệu thấp nhất, số ký hiệu không định nghĩa bằng không, probe chạy trên host và thoát với mã 42); bộ điều phối (hlcross build được ảnh chạy được từ đầu đến cuối); hình trạng linker script; và các công cụ.

## 48. ARM bare-metal — `aarch64-unknown-none`

Stage 94 mở rộng `--target` sang triple ARM: `hlc --target aarch64-unknown-none` là hợp đồng x86-64 (§47) trên AArch64 — freestanding ngầm định, chỉ-số-nguyên cưỡng chế, C đóng dấu — cộng phần không thể chứng minh được cho tới khi một chuỗi công cụ chéo đi vào các gate:

* **nhánh entry Stage 77 giờ assemble được.** Nhánh `#elif defined(__aarch64__)` của `_start` naked được viết từ Stage 77 nhưng chưa từng được ASSEMBLE (chưa gate nào có chuỗi công cụ AArch64). Lệnh đầu tiên của nó là `call` của x86 — chết ngay khi sinh trên ARM. Stage 94 sửa nó thành `bl hl_boot` (giá trị trả về của hl_boot đến trong x0, tham số của syscall exit_group; `mov x0, x0` vẫn là no-op tường minh như nó vốn vẫn thế) và gate đóng đinh hình trạng nhánh;
* **entry tự vũ trang stack riêng.** Không loader nào trên các board virt trao cho ảnh một SP (điểm vào trực tiếp của QEMU đến với SP=0, và push đầu tiên của hl_boot fault tại 0xffff...ff0 trước khi bất kỳ dòng mã người dùng nào chạy), nên cả hai nhánh không-x86 nạp `__stack_top` — 64 KiB được script linker dành riêng, NOLOAD, căn biên 16 — trước lời gọi. x86-64 giữ phần bàn giao của nó: firmware ở đó trao cho `_start` một RSP dùng được;
* **`hl_boot` là `__attribute__((used))`.** Định nghĩa được tham chiếu CHỈ từ chuỗi inline-asm của entry, vô hình với trình biên dịch C. Clang điều khiển `-c` và link trong một bước (zig cc) sẽ tối ưu hóa định nghĩa không-được-tham-chiếu đi và link chết trên `undefined symbol: hl_boot`. Thuộc tính ghim nó vào object (SHF_GNU_RETAIN, được `--gc-sections` tôn trọng); nó nằm trên dòng riêng để bộ tách hàm của gate Stage 77 vẫn nhìn thấy hình dạng `T name(...) {`;
* **board tham chiếu là máy `virt` của QEMU**: đáy DRAM 0x40000000 (`. = 0x40000000;` của script linker), console PL011 tại 0x09000000, thuần `-kernel image.elf` cho việc khởi động (các board ARM không có cách viết firmware `none` — `-bios none` được đọc như một tên file ROM và chết — và chúng cũng không kèm firmware mặc định, nên đường `-kernel` trực tiếp là toàn bộ câu chuyện). Mọi note phân phối được đều có một nơi ở rõ ràng sau `.text` trong script: orphan `--build-id` của cross-gcc, vốn được đặt tại đáy ảnh trên binutils < 2.44, trước đây đẩy entry lệch 0x30 qua đáy DRAM. `targets/aarch64-unknown-none.ld` đặt `_start` trước nhất, để địa chỉ đáy CHÍNH LÀ entry cho các loader nhảy tới đó thay vì tới điểm vào ELF;
* **demo thiết bị ghi PL011 qua MỘT template `asm!` tự chứa** — không toán hạng, không danh sách clobber. Template lưu và khôi phục hai thanh ghi tạm nó dùng (x9/x10), để hợp đồng Stage 83 ("asm! không chạm thanh ghi nào" — mà mô hình thanh-ghi-có-tên hôm nay là x86-64) giữ đúng, và clobber bộ nhớ mặc định che lượt ghi thiết bị. Trình thông dịch CHECK demo và từ chối EXECUTE nó (ranh giới asm! được ghi chép).

`hlcross --target aarch64-unknown-none` tìm chuỗi công cụ bare-metal trước (`aarch64-none-elf-gcc`, `aarch64-elf-gcc`), rồi trình biên dịch chéo Linux (`aarch64-linux-gnu-gcc` — một link no-libc thuần túy không bao giờ yêu cầu libc), rồi zig cc. Một điểm tinh tế về chuỗi công cụ được đóng đinh: zig đánh vần OS bare-metal là `freestanding`, và chỉ bác bỏ kiểu-Rust `-unknown-none` ở lúc LINK — bộ điều phối dịch triple cho zig (`-unknown-none` → `-freestanding-none`) và cho qua mọi triple hosted không đổi.

Gate (`make triple-aarch64-acceptance`, 8 phần) chạy hình trạng Stage 93 dưới triple AArch64 và thêm hai phép chứng minh mới: nhánh entry assemble được (ảnh liên kết chéo: ELF64 AArch64, EM_AARCH64=183, entry 0x40000000, số ký hiệu không định nghĩa bằng không; khi không có chuỗi công cụ thì SKIP giữ lại C và nêu tên triple), và các ranh giới được ghi chép (sự từ chối asm! của trình thông dịch; boot QEMU virt in `bare aarch64 OK` bất cứ nơi nào QEMU tồn tại).

## 49. RISC-V bare-metal — `riscv64-unknown-none`, bộ ba hoàn chỉnh

Stage 95 hoàn tất bộ ba bare-metal: `hlc --target riscv64-unknown-none` là hợp đồng §47 trên RISC-V, với những phần khiến nó tự minh chứng là chỉ-số-nguyên nhất trong cả ba:

* **rv64imac không có thanh ghi float.** ISA bare-metal (base integer + nhân/chia + atomics + compressed) là chốt chặn phần cứng phía sau kỷ luật của trình biên dịch: một phép toán float không có chỗ để đi — các chuỗi công cụ kiểu GCC hạ nó xuống các lời gọi soft-float libgcc mà một link `-nostdlib` không thể phân giải, và gate kiểm chứng DISASSEMBLY mang số lệnh FP bằng không (`fld/fsd/fmv.x/fcvt...`);
* **board tham chiếu là máy riscv64 `virt` của QEMU**: DRAM tại 0x80000000 (đáy của script; vector reset `-bios none` đi vào tại đó, vì vậy `_start` được ghim trước nhất — và đi vào với SP=0, nên entry riscv nạp `__stack_top` trước `call hl_boot`, cùng 64 KiB mà script aarch64 dành riêng), UART NS16550A tại 0x10000000, và — phần thưởng RISC-V — **SiFive test finisher** tại 0x100000: ghi `0x3333 | (code << 16)` khiến QEMU thoát với `code`, lần chạy bare-metal duy nhất có exit code THẬT mà không cần bộ harness semihosting. Lượt ghi finisher của demo mang 42, cùng con số mà cả ba probe khép lại;
* **bề mặt chuỗi công cụ được đóng đinh ngay chỗ nó gây ngạc nhiên**: `-march=rv64imac -mabi=lp64` kiểu GCC lái các cross-linker vị gcc; zig cc bác bỏ `-march` của GCC ("unknown CPU"), nên với zig bộ điều phối bỏ nó đi và giữ `-mabi=lp64` — ABI soft-float mới là thứ quan trọng, và mã chỉ-số-nguyên không mang lệnh FP nào.

`hlcross --target riscv64-unknown-none` giữ thứ tự dò tìm của Stage 26 (`riscv64-unknown-elf-gcc`, `riscv64-elf-gcc`, `riscv64-none-elf-gcc`, rồi trình biên dịch chéo Linux với các cờ freestanding) cộng zig cc từ bước 1. Gate Stage 26 giờ chạy một probe chỉ-số-nguyên qua pipeline bare-metal (và khẳng định demo riscv hosted bị TỪ CHỐI — kỷ luật đi cùng triple).

Gate (`make triple-riscv64-acceptance`, 8 phần) chạy hình trạng bộ ba dưới triple RISC-V: các lần từ chối CLI, tám probe ở chẵn lẻ từng byte, chẵn lẻ audit, nhánh entry `call`/`ecall`, ảnh (ELF64 RISC-V, EM_RISCV=243, entry 0x80000000, số ký hiệu không định nghĩa bằng không, số lệnh FP bằng không), boot QEMU tùy chọn (banner VÀ exit 42), hình trạng script, và danh sách đăng ký hoàn tất — cả ba triple bare-metal đều được `--list-targets` nêu tên.

## 50. Phát sinh bảng ký hiệu ELF + debug-info — DWARF 5

Stage 96 khép lại Phase VI với việc ảnh tự mô tả chính mình: `hlc --debug` ánh xạ C được sinh về nguồn Halis (để `-g -gdwarf-5` của trình biên dịch C tạo ra DWARF 5 nêu tên các file `.hls` và các dòng), và `hlc --symbols <manifest>` ghi lại bảng ký hiệu của mọi định nghĩa mà trình biên dịch phát sinh. Một kernel được build bằng các triple Stage 93–95 giờ có thể được debug ở nơi các kernel vẫn được debug — gdb, addr2line, `objdump -S` — và bảng ký hiệu của ảnh có thể được đối chiếu với những gì trình biên dịch nói là nó đã phát sinh.

**Phép ánh xạ (`--debug`).** C sau khi hạ tầng mang các chỉ thị `#line` ở độ chi tiết câu lệnh: dòng `fn` của hàm đứng trước chữ ký của nó, dòng của mỗi câu lệnh đi qua đúng một dispatcher mà mọi câu lệnh chảy qua, và một chỉ thị đóng trả việc đánh số về file C được sinh giữa các thân hàm (tên cơ sở của file đầu ra — vì vậy `--debug` từ chối bản build ra stdout: các marker phải nêu tên được file). Các quy tắc là chính xác:

* mọi hàm người dùng không-generic ánh xạ về file `.hls` mà nó được parse từ (đường dẫn entry như đã cho, hoặc đường dẫn đã phân giải của một module import) — `FnInfo` mang nó từ parser;
* mọi thứ do TRÌNH BIÊN DỊCH sinh ra đều ánh xạ về C được sinh: prelude của runtime, các hàm trợ giúp struct/enum/clone, các bản đặc hoá generic, các trampoline spawn, entry. Mã máy không có câu lệnh Halis nào phía sau thì không nhận một câu lệnh nào;
* độ chi tiết là câu lệnh: các dòng mà một câu lệnh hạ xuống đều mang dòng của chính câu lệnh đó, điều mà một trình gỡ lỗi bước theo nguồn Halis muốn. Độ chi tiết mức biểu thức sẽ nhận một độ chính xác mà phần hạ tầng không bảo toàn;
* DWARF 5 tự thân là lựa chọn của driver — C được biên dịch với `-g -gdwarf-5` (hoặc `hlcross --debug`, vốn truyền cả hai vào lần biên dịch C). Phép ánh xạ không mang phiên bản; gate đóng đinh con 5.

**Manifest (`--symbols`).** Một lượt duyệt sau cùng trên phần C đã lắp ghi lại mọi định nghĩa cột-0 mà trình biên dịch phát sinh: `<binding> <section> <symbol> [<source>]`, trong đó binding là `global|static`, section là `text|rodata|data|bss` (lớp của khai báo: một thân hàm là text, `const` là rodata, một initializer là data, một đối tượng trần là bss), và dòng của một hàm người dùng mang `<file>:<line>` của nó. Máy quét chính xác ở nơi trình biên dịch chính xác — chữ ký hàm kết thúc bằng ` {`, đối tượng kết thúc bằng `;` — và gate giữ nó đúng với lời tuyên bố theo cả hai chiều: trong ảnh freestanding (không libc), mọi ký hiệu mà `nm` báo cáo mà không phải của chính script linker hay một trong các bản sao `.part.N` partial-inline của GCC đều phải có trong manifest; trong ảnh hosted, mọi ký hiệu `hl_*`/`usf_*`/`main` đều phải có. Một định nghĩa mà máy quét bỏ sót sẽ làm gate đỏ lên thay vì buổi debug của kernel. Manifest phân loại các KHAI BÁO; việc C ABI đặt một đối tượng khởi-động-bằng-không vào `.bss` là việc của ảnh, và gate chỉ kiểm tra lớp ở nơi hai bên kê không thể bất đồng (text, và bss cho các đối tượng trần).

**Cả hai cờ đều ở mức phát sinh**: chúng kết hợp được với `--target` (một ảnh bare-metal với DWARF nêu tên nguồn kernel), với `--no-libc`, và với mọi cờ tối ưu hoá; chúng không đổi một phép kiểm tra, một chẩn đoán, hay một byte đầu ra mặc định nào. Gate nghiệm thu (`make debuginfo-acceptance`, 7 phần) chạy các lần từ chối CLI, hình trạng marker và reset, phiên bản DWARF + bảng dòng được giải mã + các câu trả lời addr2line, hình trạng manifest, tính đầy đủ ảnh-đối-chiếu-nm theo cả hai chiều, bộ điều phối, và chế độ no-libc + công cụ — cộng thêm demo `examples/dbg_demo.hls`, ba hàm trên các dòng ổn định mà gate đóng đinh sự thật của chúng từng dòng một.

## 51. Suy luận bất biến vòng lặp dựa trên SMT

Bộ máy khoảng (26.4) chứng minh các biên bằng cách XẤP XỈ HÓA TỪ TRÊN các vòng lặp bằng widening; Stage 97 khám phá các bất biến một cách CHÍNH XÁC. `hlprove --infer-invariants` tóm tắt mọi vòng lặp, sinh các ứng viên bất biến từ template, và để một bộ giải SMT quyết định — chỉ những sự kiện được bộ giải kiểm chứng mới được báo cáo là đã suy luận. Stage này khép lại hàng "các sự kiện ngoài khoảng" mà 26.8 đã hoãn lại: các lớp đồng dư và các biên quan hệ giờ được máy kiểm tra, không còn là phỏng đoán của widener.

### 51.1. Pipeline

```
python3 tools/hlprove.py file.hls [--infer-invariants] [--smt]
make infer F=file.hls        # the same, make-native
make infer-smt F=file.hls    # also writes the obligation files
```

Với mỗi vòng lặp của mỗi hàm (không-extern), bộ máy dựng:

1. **Các sự kiện vào** — trạng thái của bộ máy khoảng tại đầu vòng, được snapshot qua một hook trong `propagate_stmts` (một bản sao sâu được lấy TRƯỚC khi vòng được xử lý; for-range snapshot trước khi biến vòng được ràng buộc). Các biên số thành các khẳng định SMT; các biên độ dài biểu tượng không có mã hóa QF_LIA và bị bỏ qua.
2. **Quan hệ chuyển tiếp** — cho mỗi biến int được-vòng-mang, một tóm tắt affine `x' = a·x + Σ ±y (hoặc ±y') + c` với tối đa hai số hạng biến, literal `x' =`, hoặc **UNMODELED**. Thứ tự câu lệnh được tôn trọng: một vế phải tham chiếu một biến được gán sớm hơn TRÊN CÙNG MỘT ĐƯỜNG sẽ đọc giá trị MỚI (biến có dấu prime); các nhánh duyệt bản sao thứ-tự-đường riêng của chúng. Một lần cập nhật có điều kiện trở thành một PHÂN THỦY của các chuyển tiếp nhánh cộng với bước đồng nhất của đường rơi-through. Một biến không-mô-hình-hóa được mã hóa thành một hằng số primed TỰ DO — cách xấp-xỉ-hóa-từ-trên chuẩn — nên bất cứ gì bộ tóm tắt không hiểu (số học không-affine, một vòng lặp lồng ghi vào biến, một lần gán thứ hai cần hợp thành, các lối thoát return/break/continue) đều mất độ chính xác, không bao giờ mất tính đúng đắn: một x' tự do sẽ bác bất kỳ ứng viên nào không thực sự quy nạp.
3. **Điều kiện** — các hình dạng `while v op (literal | variable)` được mã hóa; thứ khác không đóng góp khẳng định điều kiện nào (một yêu cầu bảo toàn mạnh hơn — sự chấp nhận vẫn đúng đắn, một số ứng viên hợp lệ bị mất).

### 51.2. Các template ứng viên

| Nhãn | Template | Ghi chú |
|-----|----------|------|
| `entry-bound` | `lo <= x`, `x <= hi` lấy từ khoảng vào | tự động bị từ chối khi bước băng qua chúng |
| `cond-bound` | `while x < e` bước c>0 cho `x <= e + c - 1`; bốn hình so sánh tương tự | biên BỊ YẾU ĐI THEO ĐỘ VƯỢT: `while i < n { i = i + 2 }` cho `i <= n + 1`, không phải `i <= n` |
| `range` | `i >= a`, `i <= b` cho `for i in range(a, b)` | biến vòng được ràng buộc mới ngay từ đầu và bước theo 1 |
| `modular` | `x ≡ x0 (mod \|c\|)` cho bước hằng với điểm bắt đầu biết chính xác | họ ngoài-khoảng: `x' = x + 4` giữ `x ≡ 0 (mod 4)` mãi mãi |

### 51.3. Các nghĩa vụ và vòng tăng cường

Mỗi ứng viên được quyết định bởi HAI truy vấn QF_LIA:

- **khởi phát (initiation)**: `entry-facts ∧ entry-eq ∧ (a < b) ∧ ¬cand` là UNSAT. Vệ `a < b` chỉ dành cho for-range — một biến for chỉ được ràng buộc khi một lần lặp chạy, nên một range rỗng thỏa mọi ứng viên một cách suông sẻ; trạng thái đầu vòng while tồn tại ngay từ lúc vào, nên phần khởi phát của nó không có vệ.
- **bảo toàn (preservation)**: `cand ∧ accepted ∧ env-facts ∧ cond ∧ transition ∧ ¬cand'` là UNSAT. `accepted` là các ứng viên đã được kiểm chứng trong CHÍNH vòng này (phép tăng cường kinh điển: `s >= 0` cho `s' = s + i` chỉ quy nạp khi cùng với `i >= 0`), vì vậy các ứng viên trên các biến được ĐỌC bởi các chuyển tiếp khác được kiểm chứng trước. `env-facts` là các sự kiện vào về các biến KHÔNG-mang-vòng — biên requires của một tham số giữ tại mọi trạng thái đầu (`while i < n { i = i + step }` với `requires step >= 1` giữ `i >= 0`; thiếu môi trường thì một `step` tự do có thể âm).

Thứ tự phán quyết và tính trung thực: một ứng viên hỏng phần khởi phát bị từ chối là `initiation`; hỏng phần bảo toàn là `preservation`; một phán quyết `unknown`/timeout của bộ giải cũng bị từ chối. KHÔNG GÌ được báo cáo là đã suy luận khi thiếu một phán quyết unsat — và khi không có binary z3 và không có module z3-solver, chế độ báo cáo các ứng viên là UNVERIFIED và không tuyên bố gì cả (hãy cài một trong hai: `pip install z3-solver`).

### 51.4. Suy luận KHÔNG phải là gì

- **Không phụ thuộc codegen.** Suy luận chỉ là phân tích: việc loại bỏ của `-O fast` vẫn chỉ do bộ máy khoảng quyết định (26.4), mà các chú thích của nó không bao giờ tham vấn một bộ giải ngoài. Một sự kiện SMT phía công cụ không thể thay đổi một binary — bộ test vi phân không bị ảnh hưởng theo chính cấu trúc của nó, và `make invariant-acceptance` chứng minh lại đầu ra native của demo giống hệt trình thông dịch.
- **Không phải một mã hóa SMT toàn thân hàm.** Ngôn ngữ chuyển tiếp là phân đoạn affine nêu trên; hàng bị hoãn trong 26.8 về mã hóa toàn thân hàm vẫn tiếp tục bị hoãn.
- **Quy ước đầu-vòng.** Một bất biến được tuyên bố tại ĐẦU vòng (trước khi điều kiện được đánh giá), điểm theo phong cách Hoare: nó đúng lúc vào, được bảo toàn bởi mỗi lần lặp, và `invariant ∧ ¬cond` mô tả trạng thái thoát. Tính rỗng của for-range được xử lý bằng runs-guard, không phải bằng cách yếu hóa quy ước.

### 51.5. Gate

`make invariant-acceptance` (sáu phần, cần một bộ quyết định — gate nói rõ cài cái nào khi không tồn tại cái nào): bộ pin của bộ máy (tăng cường, các phương trình vào, biên range, chuyển tiếp phân rẽ, đồng dư), các cú lật tính đúng đắn (bước-2 quá đỉnh phải từ chối `i <= n` trong khi giữ `i <= n + 1`; cú nhảy `-2` phải từ chối `i >= 0` trong khi khám phá sàn thật `i >= -1`; bộ đếm thu hẹp dưới `i < n`; các thân không-mô-hình-hóa và thoát-ra KHÔNG tuyên bố gì), các nghĩa vụ (mỗi đoạn đã kiểm chứng được quyết định lại unsat từ file `.smt2` đã dump — `<fn>__L<line>.smt2`, được phân tách bằng reset như cầu nối hợp đồng), bề mặt CLI, demo (`examples/invariant_demo.hls`, trình thông dịch và native giống hệt nhau), và các công cụ.

---

## 52. Kiểu refinement — phân mảnh nhẹ

Kiểu giờ đây có thể tự mang bất biến của riêng mình: `T where <pred>` gắn một vị từ boolean thuần túy trên binder dành riêng `self` vào một kiểu nguyên thủy. Phần khai báo chính là tài liệu, bộ kiểm tra thẩm định nó, và runtime ép buộc nó tại mọi biên giới mà giá trị đi qua.

```hls
struct Ledger {
    id: str where self.len() > 0,
    funds: int where self >= 0
}

fn apply(l: Ledger, amount: int where self != 0) -> Ledger
fn square_diff(a: int, b: int) -> int where self >= 0
let den: int where self != 0 = after_gift.funds
```

### 52.1. Phân mảnh nhẹ (`where` gắn vào đâu)

| Vị trí | Được chấp nhận | Bị từ chối với |
|----------|----------|---------------|
| kiểu tham số của fn | có (`amt: int where self > 0`) | — |
| kiểu trả về của fn | có (`-> int where self >= 0`); KHÔNG áp dụng trên fn generic | lỗi "lightweight fragment" trên generic |
| chú thích `let` | có (`let x: int where self >= 0 = ...`) | — |
| kiểu trường struct | có (`funds: int where self >= 0`) | — |
| phần tử container / đối số kiểu / payload enum / biến vòng lặp | không | "refinements are not supported in this position" |
| khai báo extern | không (C không thể ép buộc bất biến) | "extern declarations" |
| các kiểu cơ sở không nguyên thủy | không (`T{...}` trên struct, enum, tham số kiểu) | "only supported on primitive types" |

Các kiểu cơ sở: `int`, `float`, `bool`, `str`. Ngữ pháp của vị từ chính xác là ngữ pháp biểu thức contract (26.1) giới hạn vào binder: các literal, `self`, phép số học, so sánh, `&&`/`||`/`!`, `len(self)` / `self.len()`. Không identifier nào khác (các ràng buộc chéo giá trị thuộc về mệnh đề `requires`), không lời gọi. Văn bản chuẩn tắc của vị từ — lát cắt nguồn đã gộp khoảng trắng — chính là danh tính của nó: hai slot với cùng văn bản dùng chung một vị từ đã phân tích và luồng chuyển giữa chúng mà không cần kiểm tra lại.

`where` là một từ khóa dành riêng mới (được rà soát bằng grep như `extern`, `requires`, `ensures`, `asm` trước nó).

### 52.2. Guard runtime — mọi biên giới đều kiểm tra

Một giá trị chỉ có thể vào một slot refined thông qua guard:

| Biên giới | Vị trí guard | Thông điệp panic |
|----------|-----------|---------------|
| tham số refined | đầu vào fn (phía callee), trước `requires`, trước nhãn `#[tail_call]` — một tail rebind chạy lại nó, khớp với việc kiểm tra lại của trình thông dịch | `parameter 'amt' of 'apply'` |
| kiểu trả về refined | mọi `return`, trên cùng temp mà phép kiểm tra `ensures` dùng | `return value of 'apply'` |
| `let` refined | giá trị đáp xuống một temp, vị từ đọc temp, binding nhận temp (đảm bảo đánh giá một lần) | `variable 'x'` |
| gán vào binding refined hoặc trường refined | cùng kỷ luật temp | `variable 'x'` / `field 'Ledger.funds'` |
| dựng struct | bên trong constructor được sinh ra — cả giá trị cung cấp VÀ giá trị mặc định | `field 'Ledger.funds'` |

Một vi phạm là một panic sạch (exit 101), nguyên văn cùng một câu trong trình thông dịch và trong bản build native. Guard refinement là **ngữ nghĩa always-on**: khác với `--contracts` (26.3), chúng không bị đóng bởi một flag, và chúng được phát ra trong cả bản mặc định lẫn bản `-O fast`. Thứ thay đổi giữa các bản build chỉ là phía CHỨNG MINH bên dưới.

### 52.3. Phía chứng minh — các vị trí đã chứng minh chạy không cần guard

Bộ kiểm tra và engine khoảng (26.4) xả các nghĩa vụ guard một cách tĩnh; một vị trí ĐÃ CHỨNG MINH không phát sinh kiểm tra nào:

1. **Giá trị hằng** — một giá trị hằng lúc biên dịch (literal nguyên và phép số học nguyên gập-được-const) được đánh giá theo vị từ tại vị trí đó: FALSE chứng minh được là lỗi biên dịch (`half(0)` đối với `x: int where self > 0` không bao giờ biên dịch được — cùng kỷ luật điểm-gọi như `requires`, 26.2), TRUE chứng minh được thì bỏ guard. Các dạng không hằng hoãn sang runtime.
2. **Luồng cùng vị từ** — gán một binding mà văn bản vị từ của nó GIỐNG HỆT với điều đích cần thì không phải kiểm tra lại (`let b = a` khi cả hai đều là `int where self >= 0`).
3. **Chứng minh khoảng** — lượt chứng minh tính khoảng của biểu thức giá trị từ các fact hiện hành; nếu khoảng suy ra vị từ, guard bị bỏ và các fact của đích thắt lại về khoảng sau-guard (sound: thực thi chỉ đi qua được guard khi vị từ còn đúng). Đây là cây cầu tới `-O fast`: `d: int where self != 0` khiến `n / d` thành `div_safe` bên trong thân, y hệt `requires d != 0` — và một fact `!= 0` sau-guard cũng bỏ luôn các phép chia SAU ĐÓ trong cùng thân đó.

Sự bỏ guard dựa trên chứng minh, không dựa trên chế độ: một vị trí đã chứng minh không guard trong bản mặc định lẫn bản `-O fast` như nhau (số guard trên mỗi chương trình độc lập với chế độ, được gate chốt). Các quy tắc sound của elision 26.4/26.9 áp dụng nguyên vẹn: các fact loop-carried bị widen, các fact đã bị giết thì vẫn bị giết, và góc số bị chia INT64_MIN/-1 vẫn chặn `div_safe` trừ khi cận dưới của số bị chia được biết.

Tham số refined gieo các fact khoảng tại đầu vào fn (trước lượt thân), nên các refinement nuôi bộ máy elision sẵn có với số quy tắc codegen mới bằng không. Các hàm có chữ ký refined giữ các thân standalone của chúng dưới `--lto` (cùng lý do như các fn có contract: guard đầu vào phải chạy đúng một lần cho mỗi lời gọi thật).

### 52.4. Kết hợp — các refinement kết hợp thành chứng minh

Ví dụ nghiệm thu minh họa phong cách chủ đích:

```hls
fn ratio(num: int where self >= 0, den: int where self != 0) -> int {
    return num / den
}
```

Hai refinement trên hai tham số khiến phép chia chứng minh được: `num >= 0` đóng khung số bị chia tránh khỏi INT64_MIN, `den != 0` chứng minh số chia. Dưới `-O fast` thân được phát ra là `return (u_num / u_den);` — không kiểm tra panic trong đường nóng — trong khi đầu vào fn vẫn guard cả hai tham số. Bất biến dữ liệu phát biểu một lần trên kiểu thay thế các mệnh đề `requires` rải rác tại mọi nơi tiêu thụ.

### 52.5. Các quyết định phạm vi có chủ đích

| Bị hoãn | Lý do |
|----------|-----------|
| Refinement bên trong container (`list[int where ...]`) | guard mức phần tử cần kiểm tra theo mỗi lần lưu và chứng nhận phía đọc; không nhẹ. Từ chối ngay lúc phân tích cú pháp với một lỗi được định hướng. |
| Refinement kiểu struct (`Point where self.x > 0`) | bất biến chéo trường làm thay đổi ngữ nghĩa move/clone; hãy refine từng TRƯỜNG riêng biệt. |
| Refinement trên kiểu trả về của fn generic | đường instantiate sẽ cần guard trả về theo từng instance (khoảng trống `ensures` đã được ghi chép); tạm từ chối lúc phân tích cú pháp. |
| Suy luận vị từ giữa các pred KHÁC nhau (`int{self > 0}` → `int{self > 5}`) | thứ tự sub-refinement cần một bộ giải suy luận; các chuyển đổi như thế đơn giản là re-guard, điều đó sound và rẻ. |
| Tương đương gập hằng float/str | hằng nguyên gập được trên cả hai bản triển khai; hằng float và `len()`-trong-so-sánh hoãn sang guard runtime trên bản native (khớp quy tắc float `args_are_const` của Stage 53). |

### 52.6. Gate

`make refine-acceptance` (bảy phân mục): bộ phân tích cú pháp (mọi vị trí được chấp nhận và mọi vị trí bị từ chối), bộ kiểm tra (thẩm định vị từ + vi phạm hằng tại let / arg / return / field / default / assign), các guard (mỗi biên giới runtime đều hiện diện trong C được sinh ra), phép chứng minh (vị trí đã chứng minh bị bỏ trong CẢ HAI bản build, vị trí không chứng minh được giữ lại, phép chia của ví dụ kết hợp bị bỏ dưới `-O fast` trong khi guard đầu vào của nó vẫn ở lại), phần vi sai (bốn chương trình × mặc định và `-O fast`, gồm cả các panic vi phạm runtime tại exit 101), bản demo (`examples/refine_demo.hls`), và các công cụ.

## 53. Backend SMT CVC5 — `hlprove --cvc5`

Giai đoạn VII muốn các phán quyết của mình độc lập. z3 đã quyết định mọi nghĩa vụ mà cầu nối từng đặt ra — các truy vấn vacuity và ensures của cầu nối contract (26.5), các truy vấn khởi tạo và bảo toàn của suy luận bất biến (51) — và một bộ giải duy nhất tự quyết một mình là một điểm lỗi đơn lẻ: một lỗi encoding mà z3 tình cờ tha thứ sẽ vô hình mãi mãi. Stage 99 thêm bộ quyết định thứ hai. `hlprove --cvc5` chạy CÙNG các tệp cầu nối đó qua CVC5 — một engine khác, một codebase khác, cùng ngữ nghĩa SMT-LIB2 — nên một bất đồng giờ đây là một SỰ KIỆN ĐƯỢC BÁO CÁO thay vì một giả định im lặng, và sự đồng thuận là bằng chứng rằng chính các nghĩa vụ, chứ không phải thói quen riêng của một bộ giải, mới quyết định các phán quyết.

### 53.1. Bề mặt

```
python3 tools/hlprove.py file.hls --cvc5
make cvc5 F=file.hls          # the same, make-native
make cvc5-acceptance          # the Stage 99 gate
```

- `--cvc5` hàm ý `--smt` (các tệp nghĩa vụ là giao diện; cùng lý do `--z3` hàm ý nó) và loại trừ lẫn nhau với `--z3`: mỗi lần chạy một backend quyết định, và một lần chạy đòi cả hai bị từ chối với `hlprove: --z3 and --cvc5 name different backends — pick one` (exit 2). Chọn một cách im lặng sẽ biến cột solver của báo cáo thành một lần tung đồng xu.
- Các tệp cầu nối KHÔNG ĐỔI — từng byte đúng là các tệp mà z3 chạy. CVC5 chấp nhận chúng nguyên trạng: `(declare-const)`, `(define-fun)`, các hàm bổ trợ chia-cắt-theo-C cdiv/cmod, các phân đoạn ngăn cách bằng `(reset)` đều là SMT-LIB 2.6 chuẩn. Quy ước không-`set-logic` vẫn giữ nguyên (26.5: một số chia biến khiến các tệp thành QF_NIA, nên logic được suy ra) — CVC5 mở mọi lý thuyết kèm một thông báo, `-q` của binary giữ nó khỏi lấn chiếm, và cầu nối vẫn chạy được bởi cả hai engine từ một artifact.

### 53.2. Cơ chế vận hành — phản chiếu mô hình z3

Cả hai backend theo cùng một THANG khả dụng, và không chế độ nào từng đòi một phán quyết mà nó không có:

1. binary trước tiên (`cvc5 --lang smt2 -q <file>` — các phán quyết trên stdout, mỗi check-sat một phán quyết; một tệp tạm cho nghĩa vụ đơn lẻ, quy ước stdin `-` được port không khả chuyển giữa các bản build);
2. rồi module python cvc5 (`pip install cvc5`). Module không kèm trình chạy tệp, nên mỗi phân đoạn được thực thi từng lệnh một: một InputParser phân tích từng lệnh, mỗi lệnh được gọi trên solver VÀ bộ quản lý ký hiệu của parser (các hằng đã khai báo và các hàm bổ trợ đã định nghĩa phải thấy được bởi mọi thứ được phân tích sau chúng), và kết quả của check-sat cuối cùng là phán quyết. Đường module đỗ fd 2 trong lúc chạy — lõi C++ ghi các thông báo của nó thẳng vào file descriptor, qua mọi redirect mức Python, và stderr của hlprove vẫn dành riêng cho chẩn đoán của chính nó;
3. không cái nào tồn tại → báo cáo trung thực: `neither the cvc5 binary nor the cvc5 python package is available (install one, or use --smt and inspect the .smt2 yourself)`. KHÔNG GÌ bị quyết định, KHÔNG GÌ bị đòi — cùng kỷ luật như 51.3.

Suy luận dưới `--cvc5` chạy đường ống y hệt với bộ quyết định cvc5 thay cho z3, và nói rõ điều đó: báo cáo đọc `cvc5-checked` và `inferred (cvc5-verified inductive)`. Bộ quyết định và tên in của nó là tham số của suy luận, nên hai backend không thể lệch nhau về thứ chúng báo cáo — chỉ khác ở cái tên.

### 53.3. Gate chốt những gì

`make cvc5-acceptance` (sáu phân mục; yêu cầu backend cvc5 VÀ backend z3 — điểm của stage là chúng đồng thuận):

- **backend** — binary và module mỗi cái trả lời một probe tầm thường; bộ quyết định tồn tại; một mâu thuẫn tầm thường quyết unsat qua nó.
- **cầu nối** — ba contract được dựng để ép ba phán quyết khác nhau: một ensures BỊ SUY RA bởi requires của nó (unsat — `requires x >= 2, y >= 3 ensures x + y >= 5`), một ensures KHÔNG bị suy ra (sat — `>= 6`: một solver đóng dấu unsat một cách máy móc sẽ hỏng ngay ở đây), và một contract vô-nghĩa (`requires n > 0 requires n < 0` — vacuity unsat). Thêm nữa: phần đầu tệp nói cvc5-ready, và `--cvc5` hàm ý `--smt`.
- **pin suy luận** — bộ pin Stage 97 được quyết lại bởi cvc5: accumulator tăng cường, cú lật vọt-mức-bước-2 (`i <= n` bị từ chối, `i <= n + 1` được giữ), sàn thật của skipper (`i >= -1`), đồng dư mod-4, và các thân unmodeled/escaping không đòi GÌ CẢ.
- **tính chéo solver** — mọi phân đoạn nghĩa vụ của demo được chứng nhận unsat bởi cvc5 VÀ bởi z3; mọi phân đoạn cầu nối chứa phán quyết của ví dụ HMAC ghép cặp qua hai engine; và các báo cáo CLI đầy đủ giống nhau từng byte trừ tên solver.
- **CLI** — các nhãn, sự từ chối `--z3 --cvc5`, và tính trung thực khi thiếu backend (một bộ quyết định không có engine phía sau nó không thể tồn tại).
- **bản dump** — các tệp nghĩa vụ ghi dưới `--cvc5` quyết lại unsat từ chính tệp.

Bộ test giữ một khối smoke hai tầng: lần chạy `--cvc5` phải sạch có hay không cài cvc5 (báo cáo thiếu-trung-thực tự nó là đầu ra), và ở đâu có binary cvc5 thì các dòng phán quyết phải xuất hiện.

### 53.4. Backend KHÔNG phải là gì

- **Không phải một encoding mới.** Cầu nối phát ra một artifact; không có đường mã riêng-cho-cvc5 nào trong `boot/proof.py`. Cái gì cvc5 quyết, nó quyết từ các tệp sẵn-sàng-cho-z3.
- **Không phải một phụ thuộc codegen.** Như 51.4: suy luận chỉ là phân tích, elision `-O fast` thuộc riêng engine khoảng, và một phán quyết solver phía công cụ không thể thay đổi một binary.
- **Không phải trọng tài phân thắng thua.** Một bất đồng giữa hai backend là một lỗi gate để điều tra, không bao giờ là một lá phiếu — tính sound dựa trên các phán quyết unsat, và một unsat chỉ một engine chứng nhận không phải là tính sound, đó là một báo cáo lỗi.


---

## 54. Phân mảnh separation-logic — các hình dáng heap

Stage 17/97 đã cho bộ chứng minh các VÔ HƯỚNG: các cận khoảng và các mẫu bất biến affine trên các Int. Cả hai không nói gì về heap — các list mà một chương trình cấp phát, alias và ghi-xuyên-qua. Stage 100 thêm phân mảnh có thể làm được điều đó, dưới dạng `hlprove --shapes`: một phân tích heap theo-từng-hàm mà mọi phán quyết của nó hoặc được chứng minh từ bằng chứng tường minh hoặc bị từ chối kèm lý do. Phân mảnh nhỏ một cách có chủ đích — chỉ list, chỉ binding cấp cao nhất, chỉ các vòng lặp duyệt tuyến tính — và chính sự nhỏ đó làm cho mọi tuyên bố kiểm tra được.

### 54.1. Các lớp alias — hình dáng heap tại một điểm chương trình

Giá trị Halis là tham chiếu (SPEC 16): phép gán tạo alias, và sự đột biến nhìn thấy được qua mọi tham chiếu. Thí nghiệm chốt thiết kế: `f(xs, xs)` là HỢP PHÁP và hai tham số ĐÚNG là cùng một list. Vậy "các tham số phân biệt không bao giờ alias" là SAI trong Halis, và sự phân tách không bao giờ được giả định — nó được chứng minh từ bằng chứng freshness tường minh.

Mỗi binding có kiểu list thuộc đúng một lớp alias:

- **fresh** — được buộc vào một literal list hoặc `clone(..)`: cấp phát bên trong hàm, phân biệt một cách chứng minh được với mọi đối tượng tồn tại trước lần cấp phát;
- **caller-owned** — một tham số, hoặc một chuỗi alias vào một tham số (`let ys = xs` gộp `ys` vào lớp của `xs`);
- **lớp wildcard** — nguồn gốc không biết (`grid.get(0)`, một kết quả gọi): nó có thể alias bất cứ thứ gì, nên mọi lần ghi qua nó từ chối cả sự phân tách lẫn frame.

Việc re-bind cập nhật tư cách thành viên theo thứ tự câu lệnh (một rebind fresh tách một binding khỏi lớp cũ của nó); trạng thái lớp được snapshot tại mọi đầu vòng lặp — snapshot đó là thế giới của frame.

### 54.2. Footprint và các phán quyết phân tách

Trên mỗi hàm, các lần ghi qua mỗi lớp xếp nó thành W (đã ghi), R (chỉ đọc) hoặc chưa đụng đến. Phát biểu phân tách của phân mảnh, được quyết theo từng cặp lớp đã ghi:

- `own(a) * own(b)` **ĐÃ CHỨNG MINH** — ít nhất một bên fresh: một lần cấp phát fresh phân biệt với mọi đối tượng tồn tại trước (và với mọi lần cấp phát fresh khác).
- **BỊ TỪ CHỐI** — hai lớp caller-owned: một caller có thể truyền cùng một list cho cả hai (`f(xs, xs)`), và không bằng chứng nào trong thân có thể loại trừ điều đó; hoặc bất kỳ cặp nào liên quan đến lớp wildcard: nguồn gốc không biết có thể với tới bất cứ thứ gì.

Một lớp đã ghi đơn lẻ là *phân tách một cách tầm thường*; một hàm không ghi heap có một frame chỉ đọc. Dòng phán quyết mang nguyên văn từ lý do của nó — báo cáo là kết quả của nghĩa vụ chứng minh, không phải một điểm số.

### 54.3. Bộ ba hình dáng vòng lặp cursor

Chứng minh separation-logic kinh điển cho một lượt đi list, được nhận ra ở nơi vòng lặp neo TRỰC TIẾP trên heap:

- một điều kiện while dạng `<cursor> op <root>.len()` (gồm cả cách viết đảo và `len(root)`; một `let n = xs.len()` bị bắt giữ là một bản sao Int không liên kết heap và không bao giờ neo);
- một for over `range(a, <root>.len())` với `a` là một literal nguyên hoặc một binding thuần;
- một cursor bước bằng một bước tự affine-literal `i' = i + c` (có điều kiện là đồng nhất — `if flag { i = i + 1 }` cho ra `i' = i | i + 1`), không bao giờ tham chiếu biến khác;
- một FRAME có răng: mọi lần ghi qua lớp alias của neo ở bất cứ đâu trong thân phải đúng là cell cursor (`xs[i] = ..` / `xs.set(i, ..)`), không push/pop nào được đụng lớp, không thành viên nào bị re-bind, không ghi xuyên-alias hay xuyên-wildcard, không thoát bằng return/break/continue.

Phát biểu hình dáng tại mọi đầu vòng lặp là

```
lseg(xs, 0, i) * cell(xs, i) * lseg(xs, i+1, xs.len())
```

được hình thức hóa thành `0 <= i /\ i <= xs_len` với `xs_len` là một Int bất biến theo vòng lặp — kiểm tra frame là phần biện minh cú pháp cho trừu tượng hóa đó (các lần ghi ở yên trong cell cursor; phần mở rộng không thể di chuyển). Hai nghĩa vụ cho mỗi ứng viên, được quyết bởi cùng backend như các bất biến (z3, cvc5 dưới `--cvc5`):

- **khởi tạo** — trạng thái vào thỏa hình dáng: các fact khoảng của cursor tại đầu vòng lặp (được gieo bởi `requires` khi điểm bắt đầu range là một binding), cộng guard chạy `a < len(xs)` khiến các range rỗng thành vô-nghĩa;
- **bảo toàn** — `shape(i) ∧ cond(i) ∧ trans ∧ cond(i') ⊫ shape(i')`. Đầu kế tiếp chỉ tồn tại trong khi điều kiện còn giữ, nên lần lặp thoát bị loại trừ — một cú tăng có điều kiện vẫn giữ hình dáng, và các lượt đi `while i <= xs.len()` chứng minh được.

Không cài solver → các ứng viên được báo cáo là chưa xác minh và không tuyên bố gì; một nghĩa vụ sat từ chối hình dáng và báo cáo nói nghĩa vụ nào đã hỏng.

### 54.4. Truy cập trong biên nhờ hình dáng

Ở nơi hình dáng được chứng minh, các truy cập cursor (`xs[i]`, `xs.get(i)`, `xs.set(i, ..)`) nằm trong biên nhờ hình dáng — phần thưởng mà engine khoảng không với tới được (widening làm mất `i < xs.len()` qua vòng lặp). Tuyên bố được đếm và giới hạn một cách trung thực: chỉ các truy cập TRƯỚC bước cập nhật cursor là theo trạng thái đầu (sau một cú tăng, cursor có thể nằm tại `len`), và chỉ các điều kiện chặt (`<`, hoặc for-range theo cấu trúc) cho `i < len` tại đầu; các hình dáng `<=` được chứng minh nhưng không tuyên bố truy cập nào. Trường hợp `condbump` trong `examples/heap_demo.hls` là minh chứng: hình dáng ĐÃ CHỨNG MINH, truy cập sau-tăng bị từ chối, và sự từ chối nêu tên một lần truy cập ngoài-biên thật mà vòng lặp sẽ dẫm phải.

### 54.5. Phân mảnh KHÔNG phải là gì

- **Không phải một thay đổi ngôn ngữ.** Không cú pháp mới, không attribute, không mệnh đề contract; phân mảnh đọc những gì đã có sẵn.
- **Không phải một phụ thuộc codegen.** Chỉ-phân-tích như 51.4: elision `-O fast` thuộc riêng engine khoảng; một phán quyết hình dáng không thể thay đổi một binary, và demo cùng ok-test chạy giống hệt khi thông dịch lẫn native.
- **Không phải bộ chứng minh toàn-heap.** List lồng nhau là lớp wildcard theo cấu trúc, struct chứa list nằm ngoài phạm vi, và các vòng lặp đa-cursor hoặc neo-bằng-phép-hợp bị từ chối — nơi phân mảnh từ chối, các bất biến số học của Stage 97 vẫn có thể áp dụng.
- **Không phải phân tách theo mệnh lệnh.** `own(a) * own(b)` giữa hai tham số bị từ chối theo thiết kế trong Halis, vì ngữ nghĩa gọi của ngôn ngữ làm cho nó sai. Phân mảnh tuyên bố đúng điều mà bằng chứng alias hỗ trợ — không hơn.

### 54.6. Gate

`make shapes-acceptance` (sáu phân mục; yêu cầu một bộ quyết định — binary z3 hoặc `pip install z3-solver`):

- **engine** — bộ pin với các phán quyết và số truy cập được chốt: kiệt tác for-range, lượt đi while `len()/set()/get()`, cú tăng có điều kiện (hình dáng chứng minh được, truy cập sau-tăng bị chặn), hai lượt đi trên hai root, điểm bắt đầu var của range được `requires` pin, và bốn câu chuyện phân tách (fresh, clone, từ chối caller-owned, alias-merge một-người-ghi);
- **các cú lật sound** — các bước giảm dần, ghi ngoài cursor, push bên trong vòng lặp, độ dài bị bắt giữ, ghi xuyên-alias, thân escaping, điểm bắt đầu var không gieo: mỗi cái đều bị từ chối với lý do được pin của nó;
- **các nghĩa vụ** — mọi phân đoạn được xác minh là z3-unsat; các bản dump `.shape.smt2` quyết lại unsat từ tệp của chúng;
- **CLI** — các dòng báo cáo, các tổng số, tính trung thực khi không solver (ứng viên, không bao giờ là chứng minh), `--z3 --cvc5` vẫn exit 2;
- **demo** — `examples/heap_demo.hls` và `tests/ok/feat_stage100_heaps.hls`, trình thông dịch đối native dưới `cc -O2 -Werror`, từng byte một;
- **công cụ** — hlfmt ổn định, hllint sạch.

Bộ test giữ khối smoke hai tầng (gate `suite_02_differential`): lần chạy `--shapes` phải sạch có hay không cài solver, và ở đâu có bộ quyết định thì các dòng proven/refusal phải xuất hiện.

## 55. Phân tích side-channel mật mã học

### 55.1. Việc đánh dấu

`#[secrets(name, ...)]` trên một `fn` nêu tên các tham số mang bí mật mật mã học. Các tên phải là tham số của fn mà chúng chú thích — một tên gõ sai sẽ không đánh dấu gì và cuộc audit sẽ âm thầm báo cáo một hàm sạch, nên cả hai bộ kiểm tra đều từ chối nó (chẩn đoán liệt kê các tham số thật của fn). Một attribute cho mỗi fn (hai danh sách bị từ chối — hãy gộp các tên), ít nhất một tên (một danh sách rỗng không đánh dấu gì, điều đó che giấu hiểm họa mà attribute tồn tại để nêu tên), và không có danh sách attribute nào bên trong các khối `extern` (quy tắc Stage-15 không đổi — việc đánh dấu dù sao cũng không thể vượt biên FFI). Việc đánh dấu chỉ phục vụ audit: codegen của cả hai front-end bỏ qua nó, `--fast` phát cùng một C có hay không có nó, và trình thông dịch chạy chương trình y hệt.

`--audit` của cả hai front-end phát biểu việc đánh dấu giống nhau nguyên văn (gate so sánh hai khối):

```
  #[secrets(...)] annotations: 6
    ct_pick: mask
    table_lookup: b
    ...
```

### 55.2. Các nguồn và các sink

Các tham số được đánh dấu là GỐC của taint. Lượt đi theo dõi việc đánh dấu xuyên qua phép gán, phép số học (một toán hạng secret khiến kết quả secret — kể cả so sánh, nên một `bool` suy-từ-secret là secret), truy cập trường và container, lời gọi (liên thủ tục — xem 55.4), và các dạng literal/aggregate (một literal list hay payload enum có phần secret là secret). Sự lan truyền `qmark` giữ việc đánh dấu; các toán hạng `asm!` nằm ngoài phân mảnh (nằm trong thanh ghi theo ABI Stage-83; phân tích không giả vờ đọc được assembly).

Một secret trở nên QUAN SÁT ĐƯỢC tại đúng bốn loại sink, và báo cáo nêu tên từng loại kèm dòng của nó và cấu trúc như đã viết:

- **BRANCH** — một điều kiện `if` / `while` hoặc một scrutinee của `match` suy-từ-secret (ở mọi vị trí: câu lệnh, giá trị trả về, giá trị `let`). Lịch sử của bộ dự đoán nhánh đi theo bit secret. Một `while` mà điều kiện của nó là secret được báo cáo một lần tại đầu vòng lặp (mọi vòng lặp lại kiểm tra nó — số vòng cũng rò theo nó).
- **INDEX** — một truy cập bộ nhớ mà ĐỊA CHỈ phụ thuộc vào một secret: `xs[i]`, `list.get` / `list.set`, `str.byte_at`, `str.slice` (một trong hai cận), và họ map (`get` / `get_or` / `has` / `set` — khóa quyết định việc dò hash). Dòng cache được nạp đi theo byte secret. CHÚ Ý chiều: một chỉ mục CÔNG KHAI vào một container SECRET là luồng dữ liệu (chỉ giá trị là secret); một chỉ mục SECRET vào một bảng CÔNG KHAI mới là rò rỉ. Cả hai loại container đều kết thúc bị đánh dấu; chỉ loại thứ hai mới là một phát hiện.
- **LOOP-BOUND** — một `for` over `range(a, b)` với một cận secret: tổng số lần lặp đi theo secret. Biến vòng lặp lúc đó cũng suy-từ-secret, nên một `xs[i]` phía sau dưới nó được báo cáo như một sink INDEX riêng — hai sink, một nguồn, cả hai đều được nêu tên.
- **DIVISION** — một `/` hoặc `%` với một toán hạng secret: độ trễ phép chia phụ thuộc dữ liệu trên một số vi kiến trúc. Phép nhân KHÔNG phải là sink (độ trễ đơn trên mọi core mà runtime nhắm tới), và chính điều đó khiến thành ngữ chọn không-rẽ-nhánh `a * mask + b * (1 - mask)` chứng minh được là SẠCH dưới phân mảnh này.

Luồng chỉ-dữ-liệu — lưu trữ, trả về, truyền cho một lời gọi giữ giá trị ở bên trong — không bao giờ là một rò rỉ. Đó chính là điểm của danh sách sink: lượt đi báo cáo nơi một secret thoát ra một điểm quan sát được, chứ không phải nơi nó chỉ đơn thuần di chuyển.

### 55.3. Quyết định chính sách duy nhất: `len()` là công khai

`.len()` trên một str / list / map / chan secret là CÔNG KHAI theo chính sách — chỉ dẫn constant-time chuẩn coi độ dài bộ đệm là công khai trừ khi một giao thức nói khác. Phân tích phát biểu giả định này thay vì giấu nó: mọi lần dùng như thế được đếm và in (`.len()` on a secret value: 1 use(s) — public by policy`), nên người duyệt thấy chính xác nơi cuộc audit tựa vào nó. Rẽ nhánh trên độ dài của một secret do đó là SẠCH theo chính sách và KHÔNG phải một báo cáo rò rỉ.

### 55.4. Lan truyền liên thủ tục

Lượt đi chạy như một fixpoint trên toàn bộ chương trình. Khi một caller truyền một đối số secret, tham số của callee thành một gốc secret ở vòng kế — cho lời gọi thuần và cho receiver của phương thức (receiver là tham số 0 của fn bên dưới) — và tính secret của giá trị trả về của callee được phản hồi trở lại các caller. Báo cáo thể hiện sự lan truyền một cách trung thực: dòng của callee nói

```
    secret by propagation: x
    incoming: 'x' passes a secret 'x' from schedule_step (line 84)
```

nên một rò rỉ ba tầng helper được tìm thấy ngay tại dòng của fn sâu nhất với chuỗi được in ở mọi tầng. Fixpoint đơn điệu (các tập tham số chỉ tăng, bị chặn bởi các tên tham số) và do đó kết thúc; đệ quy được xử lý bằng chính tính đơn điệu đó. Có chủ ý KHÔNG có cách nào để giặt sạch một đánh dấu bên trong phân tích — một bước giặt tường minh sẽ là một lời nói dối mà cuộc audit ký tên; nếu một giá trị thực sự ngừng secret, mã nên tự nói điều đó theo cấu trúc (không phải theo chú thích), và đó là chủ đề của Stage 102.

### 55.5. Tính nhạy luồng

Lượt đi theo-từng-fn mang môi trường xuyên qua các câu lệnh: một `let`/phép gán đặt việc đánh dấu từ vế phải (một phép gán một giá trị CÔNG KHAI GIẾT việc đánh dấu — một biến từng mang secret rồi bị ghi đè thì công khai về sau), `if`/`else` nối bằng phép hợp (secret trên một trong hai nhánh vẫn secret), và vòng lặp được widen (một biến trở nên secret bên trong thân thì secret cho mọi vòng lặp sau đó và sau khi thoát vòng — thân được duyệt ngược với chính môi trường đã widen của nó). Lời gọi phương thức ở vị trí câu lệnh có thể taint receiver của nó (`xs.push(secret)` làm `xs` thành secret; một phương thức người-dùng taint receiver của nó một cách bảo thủ khi bất kỳ đối số nào hay chính receiver là secret, vì callee có thể lưu các đối số của nó vào trường của chính nó).

### 55.6. Báo cáo và gate

`hlprove --sidechannel <file>` (chỉ phân tích — không solver, không thay đổi codegen, exit 0 dù thế nào) in, trên mỗi hàm liên quan: các gốc, các tham số được lan truyền, các luồng vào, mọi phát hiện (`line N: KIND — \`construct\``) kèm lý do một dòng của nó, các ghi chú chính sách len(), và CLEAN cho các hàm không có phát hiện; dòng tổng đếm mọi loại sink trên toàn chương trình. Chương trình không có đánh dấu nào nhận dòng trung thực "nothing to audit".

`make sidechannel F=examples/sidechannel_demo.hls` chạy báo cáo; `make sidechannel-acceptance` chạy gate tám-phân-mục:

- **engine** — bộ pin sink được chốt chính xác: INDEX trên `sbox.get(b)`, BRANCH trên phép so byte (điều kiện của lượt đi giữ công khai), LOOP-BOUND + DIVISION trên vòng bị cận bởi secret, lựa chọn không-rẽ-nhánh CLEAN với giá trị trả về secret của nó, và scrutinee match ở vị trí return;
- **các cú lật sound** — các trường hợp mà một lượt taint-nguồn ngây thơ làm sai: một chỉ mục công khai vào một list secret (luồng dữ liệu), một chỉ mục secret vào một bảng công khai (rò rỉ), phép giết nhạy-luồng (một đánh dấu bị ghi đè), widen vòng lặp, taint receiver qua `push`, và nối if/else;
- **sự lan truyền** — chuỗi ba-tầng (rò rỉ tại dòng sâu nhất, các cạnh vào ở mọi tầng) và một fn đệ quy chấm dứt fixpoint;
- **CLI** — bốn loại sink của demo, chuỗi vào, ghi chú chính sách, tổng số, ok-test audit CLEAN, và tính trung thực khi không có đánh dấu;
- **demo** — `examples/sidechannel_demo.hls`, trình thông dịch đối native dưới `cc -O2 -Werror`, từng byte một;
- **tính tương đương audit** — `boot.py --audit` và `hlc --audit` in cùng khối `#[secrets(...)]`, nguyên văn từng chữ;
- **các fail test** — các đánh dấu sai hình thức (tên lạ, attribute trùng, danh sách rỗng) bị từ chối bởi CẢ HAI front-end với cùng lời văn;
- **công cụ** — hlfmt ổn định, hllint sạch.

## 56. Bộ xác minh constant-time

### 56.1. Tuyên bố

`#[ct]` trên một `fn` là một TUYÊN BỐ: hàm này là constant-time trên mọi secret với tới nó — không nhánh suy-từ-secret, không địa chỉ phụ-thuộc-secret, không cận vòng lặp do-secret-quyết-định, không phép chia secret, trong thân của chính fn CŨNG NHƯ trong bất kỳ fn nào mà secret của nó chảy vào, bắc truyền. Tuyên bố được chứng minh, không được tin: `hlprove --consttime` xả nó, và một tuyên bố nó không xả được là một lần xác minh thất bại (exit 1), không phải một ghi chú.

Tuyên bố phải nêu tên thứ nó bao phủ: mọi fn `#[ct]` cũng mang `#[secrets(...)]` trên cùng fn đó (bộ kiểm tra từ chối tuyên bố trần trụi — một tuyên bố về không-cái-gì xác minh được không-cái-gì, mà vẫn đọc như một bảo đảm). Một `#[ct]` cho mỗi fn (cái thứ hai bị từ chối — tuyên bố là theo từng hàm), và không `#[ct]` nào bên trong các khối `extern` (quy tắc Stage-15 vẫn đứng vững: một lời hứa constant-time về mã mà toolchain không nhìn thấy được sẽ là một lời nói dối). Secret đến bằng lan truyền cũng được bao phủ — bộ xác minh theo vết chúng xuyên qua đồ thị gọi — nhưng tuyên bố neo vào đánh dấu của chính fn. Attribute chỉ phục vụ xác minh: codegen của cả hai front-end bỏ qua nó, `--fast` phát cùng một C có hay không có nó, và trình thông dịch chạy chương trình y hệt.

`--audit` của cả hai front-end phát biểu các tuyên bố giống nhau nguyên văn (gate so sánh hai khối):

```
  #[ct] claims: 3
    ct_pick: ct over mask
    ct_fold: ct over acc, k
    ct_expand: ct over master
```

### 56.2. Các vũ trụ taint

Quyết định ngữ nghĩa duy nhất của bộ xác minh là khác biệt giữa audit một chương trình và xác minh một lời hứa: mỗi tuyên bố được xả trong vũ trụ taint RIÊNG của nó — một lần chạy lại fixpoint Stage 101 trong đó chỉ các tham số `#[secrets(...)]` của CHÍNH fn đó là gốc, còn mọi fn khác trong chương trình khởi đầu công khai. Hệ quả:

- một fn `#[secrets]` không liên quan có thể rẽ nhánh trên secret của chính nó chỉ ba dòng cách đấy — rò rỉ của nó là thật (audit Stage 101 báo cáo nó) nhưng nó không thể vi phạm một tuyên bố mà nó không dự phần vào;
- hai tuyên bố `#[ct]` trong một chương trình được phán xét độc lập — cái này có thể xác minh được trong khi cái kia chết;
- thứ tuyên bố TRUYỀN XUỐNG là chuyện của tuyên bố: một đối số secret đánh dấu tham số của callee bên trong vũ trụ của tuyên bố, nên một sink trong một helper mà tuyên bố nuôi là vi phạm của tuyên bố, được tìm thấy tại dòng của chính helper;
- tính không chính xác return-secretness của fixpoint (một boolean theo-từng-fn không phân biệt được "trả về một secret" với "đã từng trả về một secret khi được nuôi một secret") có thể sinh ra các sink mà không luồng tham số nào giải thích — một phát hiện không có đường luồng TỪ tuyên bố thì không bị tính vào tuyên bố. Một vi phạm phải là một luồng mà báo cáo thực sự vẽ ra được; mọi thứ còn lại vẫn là chuyện của audit.

### 56.3. Phán quyết và chuỗi

`hlprove --consttime <file>` in, trên mỗi tuyên bố: các secret được bao phủ, vùng với-tới của secret (mọi fn mà secret chạm tới, tuyên bố đứng đầu), các ghi chú chính sách len() được đếm ở nơi áp dụng, và phán quyết:

- **VERIFIED** — không sink ở bất cứ đâu secret với tới. Lần chạy exit 0.
- **VIOLATED** — một dòng cho mỗi sink với tới được (`line N: KIND — \`construct\`` — bên trong thân được tuyên bố hoặc nêu tên fn chứa nó), mỗi dòng kèm lý do một dòng của nó và CHUỖI: đường đi mà secret di chuyển, chặng này tới chặng kia (`chain: top -> mid (k, line 19) -> deep (x, line 13)`); một sink trong chính thân được tuyên bố thì tự nói điều đó (`chain: gate (the claim's own body)`). Bất kỳ tuyên bố nào bị vi phạm đều khiến lần chạy exit 1 sau báo cáo đầy đủ — bộ xác minh có răng mà phân tích Stage 101 cố tình thiếu, và khác biệt đó chính là điểm: audit khám phá, tuyên bố chặn.

Hợp đồng exit: 0 khi mọi tuyên bố xác minh được (hoặc khi không có tuyên bố nào — phát biểu trung thực), 1 khi ít nhất một tuyên bố bị vi phạm, 2 cho lỗi cách dùng. Một chương trình không tuyên bố nhận dòng trung thực "(no #[ct] claims — nothing to verify)".

### 56.4. Gate

`make ct F=examples/consttime_demo.hls` chạy bộ xác minh; `make ct-acceptance` chạy gate tám-phân-mục:

- **engine** — bộ pin phán quyết được chốt chính xác: lựa chọn không-rẽ-nhánh VERIFIED (vùng với-tới = chính tuyên bố, giá trị trả về vẫn secret), nhánh trong-thân-mình VIOLATED (chuỗi = thân của chính tuyên bố), nhánh bắc truyền VIOLATED với chuỗi hai chặng được pin, các sink LOOP-BOUND + DIVISION của callee giết tuyên bố, và MAC VERIFIED mà lần dùng len() của nó đi kèm như một ghi chú chính sách;
- **các vũ trụ** — các cú lật độ chính xác: một rò rỉ #[secrets] không liên quan không thể vi phạm tuyên bố, hai tuyên bố được phán xét độc lập trong một lần chạy, callee được lan truyền nằm trong vùng với-tới (hình dạng sạch và rò rỉ), và tính không chính xác return-secretness KHÔNG bị tính khi không có luồng;
- **các chuỗi** — một tuyên bố đệ quy sạch xác minh được, một tuyên bố đệ quy vi phạm pin nhánh của chính nó;
- **CLI** — ba tuyên bố của demo (exit 0, dòng tổng số), các tuyên bố của ok-test, chương trình nháp bị vi phạm (exit 1 kèm chuỗi), tính trung thực khi không có tuyên bố;
- **demo** — `examples/consttime_demo.hls`, trình thông dịch đối native dưới `cc -O2 -Werror`, từng byte một;
- **tính tương đương audit** — `boot.py --audit` và `hlc --audit` in cùng khối `#[ct] claims`, nguyên văn từng chữ;
- **các fail test** — các tuyên bố sai hình thức (attribute trùng, không có `#[secrets(...)]`) bị từ chối bởi CẢ HAI front-end với cùng lời văn;
- **công cụ** — hlfmt ổn định, hllint sạch.

## 57. `hls-audit` — báo cáo hiệu ứng chuỗi cung ứng bắc cầu

### 57.1. Câu hỏi mà công cụ trả lời

Một chương trình Halis là một chuỗi cung ứng. Mỗi `import` là một cạnh tin cậy; mỗi gói phụ thuộc là mã do người khác viết, làm ai-biết-điều-gì. Đại số hiệu ứng của ngôn ngữ đã trả lời "chương trình NÀY làm gì" — `boot.py --audit` in cây capability theo từng hàm, `hls-pkg lock` ép buộc `[effects].allowed` của một manifest trên các phụ thuộc CẤP CAO NHẤT của nó. Không cái nào trả lời câu hỏi chuỗi cung ứng: **mỗi hiệu ứng vào cây của tôi ở đâu, và qua chuỗi tin cậy nào?** `hls-audit` trả lời nó, một cách bắc truyền, trong hai chế độ trên một hình dạng báo cáo:

```
hls-audit <entry.hls> [--allow IO,Fs] [--json]
hls-audit --pkg [DIR]  [--allow IO,Fs] [--json]
```

Công cụ chỉ làm phân tích: nó nạp và kiểm tra các chương trình (`load_program` + `check` thật — CÙNG fixpoint mà trình biên dịch chạy), nó không biên dịch gì, không phát gì, không thay đổi gì. Một phụ thuộc không thể phát hiện rằng nó đã bị audit.

### 57.2. Chế độ source — cây import

`hls-audit <entry.hls>` đi qua đồ thị import bắc truyền với chính bộ giải quyết của boot.py (`_resolve_import` — tiền tố `std.`/`core.`, đường dẫn tương đối, fallback `HLS_PKG_DEPS`), nên lượt đi không thể bất đồng với loader về việc cây là gì. Mỗi module được phân loại: **toolchain** (`std/` + `core/` của repo này — đóng phiên bản cùng trình biên dịch), **dependency** (được giải qua `HLS_PKG_DEPS`, farm `.hls-pkg-deps` mà `hls-pkg build` cài đặt), hoặc **workspace** (mọi thứ còn lại — mã trong cây của chính bạn).

Mỗi hàm được quy về module định nghĩa nó (mỗi module được phân tích riêng; chương trình gộp san phẳng điều này đi, và tên fn trùng nhau giữa các module dù sao cũng là lỗi biên dịch). Fixpoint của bộ kiểm tra sau đó chạy MỘT LẦN trên chương trình gộp — `computed_effects` có thẩm quyền — và báo cáo tách số liệu của mỗi module thành hai cột:

- **intrinsic** — các hiệu ứng mà chính các thân của module thực hiện: các lời gọi builtin trong các hàm của nó (`println` → IO, `clock_ms` → Clock, `net_lookup` → Net, ...) cộng các hiệu ứng ĐÃ KHAI BÁO của các extern mà những hàm đó gọi. Đây là nơi các hiệu ứng RA ĐỜI.
- **reachable (surface)** — tập của fixpoint: intrinsic cộng mọi thứ chảy vào qua các import của nó. Đây là thứ module trao vào tay người tiêu thụ nó.

Phần quy-gán nêu tên, cho MỌI hiệu ứng trong mặt chương trình, MỌI module giới thiệu nó một cách intrinsic, kèm chuỗi import ngắn nhất từ điểm vào (`via: audit_demo.hls -> netcheck.hls -> geo.hls`). Một hiệu ứng, hai điểm giới thiệu, hai dòng — báo cáo không bao giờ giấu một nguồn gốc thứ hai sau cái thứ nhất. Mặt FFI được nêu tên riêng (`extern "C" { abs } declared (none)`) — một extern là mã mà toolchain không nhìn thấy được (quy tắc Stage-15); báo cáo cho thấy biên giới tin cậy, nó không phán xét biên đó.

### 57.3. Chế độ package — cây manifest

`hls-audit --pkg [DIR]` đi qua cây GÓI bắc truyền: `[dependencies]` của manifest gốc, rồi `hls-pkg.toml` RIÊNG của mỗi phụ thuộc, rồi các phụ thuộc của nó. Đây là lượt đi mà `hls-pkg audit` không bao giờ thực hiện — nó in mức cao nhất phẳng dẹt, và hiệu ứng của một manifest lồng bên trong vô hình với mọi báo cáo mà trình quản lý gói vẽ nổi. Các dep được giải qua chính mã đã-được-thẩm-định của hls-pkg (`parse_manifest`, `resolve_dependency`), tương-đối-với-gói TRƯỚC (một manifest bên trong một gói là khung nhìn gốc của gói đó), tương-đối-với-gốc-repo sau (hợp đồng hls-pkg đã ghi chép); mọi đường dẫn đều bị giam giữ — đường dẫn tuyệt đối và các đoạn `..` bị từ chối, khớp với `_confine`. Một chu trình bị từ chối kèm chuỗi khép nó lại (`circular package dependency: cyc_a -> cyc_b -> cyc_a`). Mỗi cạnh dep khởi thể hóa cây con riêng của nó (một hình thoi in ra cả hai đường — đó là thứ quy-gán chuỗi cần); kết quả audit được cache theo từng thư mục nên một gói dùng chung được kiểm tra một lần.

Entry của mỗi gói (`[package].entry` của manifest, mặc định `main.hls`) được audit qua bộ kiểm tra thật. Một entry thư viện (không có main) đi qua hợp đồng wrapper mà chính `hls-pkg lock` dùng: một wrapper được sinh ra cạnh entry import nó và khai báo một main thuần — bộ kiểm tra cần một entry, wrapper không đóng góp gì. Hiệu ứng INTRINSIC của một gói chỉ đếm các hàm định nghĩa trong các tệp cục bộ của gói; các module toolchain mà nó kéo vào nhìn thấy được trong surface của nó, không bị tính cho nó như các điểm giới thiệu.

### 57.4. Drift, và ý nghĩa của lockfile

Khi một lockfile tồn tại, cuộc audit tính lại sha256 của mọi phụ thuộc CẤP CAO NHẤT — cùng content hash mà `hls-pkg lock` đã ghi (TỆP của dep cho một path dep đơn tệp, hash thư mục tất định trong trường hợp còn lại; drift phải so các byte mà lock thực sự đã hash) — và một sự lệch nhau là **DRIFT**:

```
drift:
  drift_dep: locked sha256 9db8002ac40a but the tree now hashes
             7e35394ce984 — re-lock
```

Drift làm hỏng lần chạy (exit 1), vì một cuộc audit trên nội dung đã drift mô tả một cây mà lock không còn nêu tên. Một dep nằm trong manifest nhưng không trong lockfile cũng là drift. Quy tắc là kỷ luật chuỗi cung ứng gói gọn trong một dòng: `hls-pkg verify` báo cho bạn biết lock đã cũ; `hls-audit` từ chối trao cho bạn một báo cáo TRÔNG NHƯ mô tả cây đã khóa trong khi nó không như vậy.

### 57.5. Gate chính sách, và root đứng ở đâu

`--allow IO,Fs` (chế độ source) hoặc `[effects].allowed` của manifest gốc (chế độ package; `--allow` ghi đè) phải bao phủ mọi hiệu ứng mà CHUỖI CUNG ỨNG giới thiệu. **Root không phải là chuỗi cung ứng** — các hiệu ứng intrinsic của chính tệp entry và surface của gói gốc được báo cáo đầy đủ, không bao giờ bị chặn. Đây là cùng ranh giới mà `hls-pkg lock` vẽ (nó kiểm tra các dep đối với `allowed`, không bao giờ mã của chính gói, thứ mà bộ kiểm tra đã nắm theo các khai báo của nó). Gate bao phủ chuỗi: trong chế độ source, mọi điểm giới thiệu ngoài tệp entry; trong chế độ package, surface của mọi gói không-phải-gốc. Một vi phạm nêu tên hiệu ứng, bên giới thiệu, và chuỗi từ gốc; một chính sách bị vi phạm exit 1 sau báo cáo đầy đủ. Hoàn toàn không có chính sách thì được phát biểu trung thực (`policy: (none — report only)`) và exit 0 — báo cáo khám phá, chính sách chặn, và không cái nào giả vờ là cái kia.

### 57.6. Fail-closed, nếu không thì báo cáo là dối trá

Chế độ hỏng không thể tha thứ duy nhất đối với một công cụ audit là cú bỏ-qua im lặng: một nút nó không đọc được, được ghi lại như thể nó thuần khiết. Công cụ kế thừa quy tắc fail-closed của hls-pkg và thắt chặt nó:

- **một cây nguồn hỏng** (lỗi phân tích cú pháp, module thiếu, lỗi kiểm tra) là một BUILD hỏng, không phải một phát hiện chuỗi cung ứng — chế độ source nói vậy và exit 1;
- **một gói hỏng** (entry của nó không nạp hay kiểm tra được) là một NÚT fail-closed: được báo cáo `UNAUDITABLE — fail closed`, surface của nó được ghi lại là tập hiệu ứng ĐẦY ĐỦ (không bao giờ thuần, không bao giờ đoán bừa), lần chạy hỏng có hay không có chính sách — surface tổng hợp là lời nhận của cuộc audit rằng nó không biết gì cả, và thừa nhận điều đó là điều trái ngược với bỏ-qua.

Hợp đồng exit: 0 khi báo cáo được sản xuất và không gì vi phạm chính sách; 1 khi vi phạm chính sách, drift, chu trình, gói không-audit-được, hoặc cây nguồn không-audit-được; 2 cho lỗi cách dùng (không chế độ, cả hai chế độ, hiệu ứng lạ trong `--allow`). `--json` phát cùng báo cáo dạng một đối tượng đọc-bằng-máy (schema `hls-audit/v1`) — gate phân tích nó để bắt chính xác, và một pipeline CI có thể chặn trên cùng các trường mà báo cáo cho người in ra.

### 57.7. Gate

`make supply F=<entry>` / `make supply-pkg D=<dir>` chạy công cụ; `make supply-acceptance` chạy gate tám-phân-mục (`tests/acc/audit_acceptance.hls`, 71 kiểm tra):

- **engine** — báo cáo của demo được pin từng dòng: tổng điều tra module (4 module — 1 toolchain, 3 workspace), cách tách intrinsic/reachable (geo: Clock intrinsic; netcheck: IO+Net intrinsic với Clock của geo chỉ reachable; std.str: thuần), quy-gán với CẢ HAI điểm giới thiệu IO và chuỗi Clock ba-chặng, mặt extern, các tổng số, exit 0;
- **chính sách** — lần chạy vi phạm (exit 1, chuỗi được vẽ), lần chạy sạch, cú lật miễn-trừ-root (IO của chính entry không bao giờ là vi phạm; IO của netcheck thì có), `--json` chính-xác-cho-máy, sự từ chối hiệu ứng lạ (exit 2);
- **fail-closed** — cây hỏng (exit 1, "parse error"), module thiếu, GÓI hỏng (tập hiệu ứng đầy, dòng UNAUDITABLE, exit 1), sự từ chối chu trình kèm chuỗi khép, các lỗi cách dùng;
- **cây gói** — demo trong cây: lượt đi với tới audit_lib_b qua chính manifest của audit_lib_a (độ sâu 2, hai chuỗi, chính sách manifest bị vi phạm, exit 1), `--allow` sạch, JSON hậu-tự với các độ sâu;
- **drift** — một lock tươi audit sạch; nội dung đổi dưới lock là DRIFT (exit 1); một dep chưa khóa là drift; lock nháp được dọn sạch khỏi cây;
- **tương đương** — hai chế độ đồng ý về root: surface của gói gốc từ `--pkg` bằng surface chế độ source của `main.hls` của nó;
- **demo** — demo và ok-test chạy; trình thông dịch và native khớp nhau từng byte (nửa native chỉ khi `bin/hlc` tồn tại — gate giữ tính kín);
- **công cụ** — hlfmt ổn định, hllint sạch, và các manifest demo khứ-hồi qua chính `parse_manifest` của hls-pkg.

---

## 58. `hls-sbom` — bảng kê vật liệu CycloneDX + SPDX

### 58.1. Một bản phát hành có nghĩa vụ gì với người dùng của nó

Một bản phát hành là một danh sách bộ phận. Mọi thứ trước stage này có thể KỂ cho bạn về cây — `hls-pkg lock` pin nó, `hls-pkg verify` chứng minh nó, `hls-audit` giải thích nó — nhưng artifact mà một bản phát hành thực sự GIAO cho những bên hỏi "bên trong có gì?" chưa từng tồn tại. Chuỗi cung ứng phần mềm đã hội tụ về hai định dạng trao đổi cho câu hỏi đó, và `tools/hls-sbom.hls` (được biên dịch thành `bin/hls-sbom`) nói được cả hai:

```
bin/hls-sbom <entry.hls> [--format cdx|spdx|both]
                                    [--stdout] [--out DIR]
bin/hls-sbom --pkg [DIR]  [--format cdx|spdx|both]
                                    [--stdout] [--out DIR] [--release]
```

CycloneDX 1.5 (JSON) và SPDX 2.3 (JSON, `dataLicense: CC0-1.0` — quy ước riêng của đặc tả cho các tài liệu). Công cụ chỉ làm phân tích: nó đọc cây với chính các bộ đi của hls-audit — đồ thị import cho một tệp entry, cây manifest cho một gói — nên SBOM không thể bất đồng với audit về việc cây là gì, và nó không biên dịch gì, không phát gì, không thay đổi gì (trừ khi `--out` hay `--release` nói khác).

### 58.2. Chế độ source — các module chính là các thành phần

`hls-sbom <entry.hls>` liệt kê cây import. Tệp entry là gốc của tài liệu (`metadata.component`, kiểu `application`); mọi module bên dưới nó là một thành phần (kiểu `file`) với:

- một **SHA-256 trên chính các byte của nó** — không phải một nhãn, mà một vân tay;
- **phân loại** của audit làm `hls:kind` (toolchain / dependency / workspace), các thành phần toolchain đóng phiên bản cùng trình biên dịch (toolchain được đóng phiên bản NHƯ MỘT PHẦN của trình biên dịch);
- **cách tách hiệu ứng** của audit làm các property `hls:effects:intrinsic` và `hls:effects:surface` — bảng kê vật liệu mang không chỉ các bộ phận LÀ gì mà cả CHÚNG LÀM GÌ, cùng các con số mà `hls-audit` in, do cùng bộ đi trong cùng lần chạy sản xuất.

Đồ thị cưỡi trong `dependencies`: một mục cho mỗi thành phần, các import trực tiếp của nó làm `dependsOn` — cây import, từ lá tới gốc.

### 58.3. Chế độ package — hash của lockfile, được đóng dấu

`hls-sbom --pkg [DIR]` liệt kê cây gói. Gói gốc là thành phần metadata (kiểu `application`, phiên bản từ manifest của nó, một `purl` dạng `pkg:generic/halis/<name>@<version>` khi tên an toàn cho purl); mỗi phụ thuộc là một thành phần `library`. Một hình thoi — một gói với tới qua hai chuỗi — là MỘT thành phần và hai cạnh trong đồ thị, vì một bộ phận với tới hai lần vẫn là một bộ phận.

Các hash là **của chính hls-pkg**: hash TỆP của dep cho một path dep đơn tệp, hash thư mục tất định trong trường hợp còn lại — chính xác các byte mà `hls-pkg lock` ghi. Khi một lockfile tồn tại, các hash của nó là các hash được đóng dấu (cây vừa được chứng minh là khớp), nên hash thành phần của một SBOM phát hành là hash của lockfile, từng byte một. Các property `hls:depth` và `hls:effects:surface` theo từng gói mang các phát hiện của lượt đi.

### 58.4. Hai tài liệu không thể bất đồng

CycloneDX và SPDX kết xuất CÙNG tập thành phần: cùng tên, cùng hash (`hashes` trong cái này, `checksums` trong cái kia), cùng các cạnh (`dependsOn` trong cái này, các quan hệ `DEPENDS_ON` trong cái kia), mục đích `APPLICATION`/`LIBRARY` trong SPDX phản chiếu các kiểu thành phần. Ở nơi các định dạng đòi một trường mà công cụ thực sự không biết — `downloadLocation`, `licenseConcluded`, `licenseDeclared`, `copyrightText` — câu trả lời là `NOASSERTION`. Một SBOM đoán bừa trong một trường pháp lý thì tệ hơn một cái từ chối trả lời.

### 58.5. Tính tất định — tài liệu được đánh địa chỉ theo nội dung của nó

`serialNumber` CycloneDX là một UUID **suy ra từ tập thành phần**: một SHA-256 trên ref và content hash của mọi thành phần (theo thứ tự sắp), định hình thành 8-4-4-4-12 với các nibble phiên bản và biến thể bị ép buộc. `documentNamespace` SPDX mang cùng digest đó. Đổi một byte trong một thành phần — serial và namespace cùng dịch chuyển; chạy lại trên một cây không đổi — không gì dịch chuyển, kể cả đồng hồ (serial chưa từng phụ thuộc nó).

`timestamp` (và `creationInfo.created` của SPDX) tôn trọng `SOURCE_DATE_EPOCH` khi môi trường nêu một — quy ước reproducible-builds — và fallback về giờ UTC hiện hành nếu không. Hai lần chạy trên cùng cây với cùng SOURCE_DATE_EPOCH sản xuất **các tài liệu giống nhau từng byte**: SBOM của một bản phát hành có thể được DỰNG LẠI, không chỉ phát lại — lối lên Stage 105 (kiểm chứng reproducible-build qua các distro).

### 58.6. `--release` — gate phát hành

`--release` là nơi "theo từng bản phát hành" ngừng là chính sách và thành hợp đồng. Một bản phát hành:

1. **giao nội dung đã pin** — không lockfile cạnh manifest, không có phát hành (`a release ships pinned content — run hls-pkg lock first`);
2. **mô tả một cây mà lock nêu tên** — kiểm tra drift của audit chạy trước, và một lệch nhau từ chối (`an SBOM of drifted content is a lie`) — không ghi gì và không ghi nhật ký gì;
3. **fail đóng** — một gói mà bộ kiểm tra không audit được bị từ chối phát hành thẳng (`no SBOM stamps a package nobody could check`); không có dấu "unauditable" trên một tài liệu đã giao;
4. **ghi `hls-sbom-<name>-<version>.cdx.json` và `hls-sbom-<name>-<version>.spdx.json`** — tên và phiên bản của bản phát hành trong tên tệp của tài liệu;
5. **tự xích vào transparency log** — MỘT bản ghi (kind `sbom`) với content hash của gốc, số thành phần, và SHA-256 RIÊNG của hai tài liệu, trong cùng ledger tamper-evident mà `hls-pkg lock` và `hls-pkg publish` nối thêm vào. Danh sách bộ phận của bản phát hành công khai kiểm-tra được như chính các bộ phận — và `hls-pkg log --verify` bao phủ nó cùng phần còn lại của chuỗi.

Không có `--release`, lần chạy không bao giờ đụng vào log; `--json` không bao giờ ghi artifact nào cả (CI đọc cây, nó không đóng dấu chúng).

Hợp đồng exit: 0 khi các tài liệu được sản xuất; 1 khi drift, gói không-audit-được, lockfile thiếu dưới `--release`, thư mục ghi không-được, hoặc cây nguồn hỏng; 2 cho lỗi cách dùng (không chế độ, cả hai chế độ, `--stdout` với cả hai định dạng, `--release` không kèm `--pkg`). `--json` in báo cáo nội bộ (schema `hls-sbom/v1`) với tập thành phần, đồ thị, và hash riêng của các tài liệu cho CI tiêu thụ.

### 58.7. Gate

`make sbom F=<entry>` / `make sbom-pkg D=<dir>` / `make sbom-release D=<dir>` chạy công cụ; `make sbom-acceptance` chạy gate tám-phân-mục (`tests/acc/sbom_acceptance.hls`, 69 kiểm tra):

- **engine** — tài liệu CycloneDX của demo được pin: bomFormat, specVersion 1.5, serial suy-từ-nội-dung, thành phần metadata (application, hash trên các byte thật của entry), ba thành phần tệp (toolchain đóng phiên bản cùng trình biên dịch, workspace thì không), mọi hash được kiểm chứng đối chiếu tệp, các property phân loại và hiệu ứng, và đồ thị chính xác;
- **SPDX song sinh** — SPDX-2.3 dưới CC0-1.0, DESCRIBES root, mọi cạnh CycloneDX khớp với song sinh SPDX của nó (theo id phần tử), cùng các checksum, mục đích APPLICATION/LIBRARY, NOASSERTION ở nơi công cụ không biết;
- **tính tất định** — các tài liệu giống nhau từng byte qua các lần chạy dưới SOURCE_DATE_EPOCH; serial được chứng minh là digest định-hình; một byte nối thêm trong một thành phần dịch chuyển serial; serial sống sót qua một đồng hồ đổi;
- **cây gói** — hình thoi là MỘT thành phần, các purl, hash thư mục bằng chính `_sha256_directory` của hls-pkg, property độ sâu và surface, sự đồng thuận hash SPDX/CDX;
- **lock** — không lockfile, không phát hành; một lock tươi phát hành (các tệp đóng phiên bản, bản ghi log với hash các tài liệu, chuỗi vẫn kiểm chứng); nội dung đổi dưới lock từ chối với log không bị đụng;
- **tương đương** — property `hls:effects:surface` của mọi module bằng surface theo-từng-module của hls-audit trên cùng cây, của root bằng mặt chương trình, và của gói sâu bằng báo cáo gói của audit;
- **demo** — demo và ok-test chạy; trình thông dịch và native khớp nhau từng byte (nửa native chỉ khi `bin/hlc` tồn tại — gate giữ tính kín);
- **công cụ** — hlfmt ổn định, hllint sạch trên các nguồn entry mới.

## 59. `hls-repro` — kiểm chứng reproducible-build trên các distro

### 59.1. Tuyên bố mà toolchain còn nợ

Lock đã pin các đầu vào, verify đã chứng minh chúng, audit đã giải thích chúng, SBOM đã liệt kê chúng cho những bên hỏi — và không gì trong đó nói rằng các BYTE quay về được. `tools/hls-repro.hls` (được biên dịch thành bin/hls-repro) khép vòng lặp: dựng cùng cây N lần trong N gốc dựng cách ly dưới N môi trường cố tình khác nhau và đòi các artifact quay về giống nhau từng byte. Không phải "nên tái lập được" — là đã tái lập được.

```
bin/hls-repro <entry.hls> [--builds N]
                                       [--engine auto|boot|native]
                                       [--cc CMD] [--cflags STR]
                                       [--epoch N] [--out DIR]
                                       [--scratch DIR] [--json]
                                       [--no-smoke]
bin/hls-repro --pkg [DIR]  [the same] [--release]
bin/hls-repro --verify FILE [--in DIR] [--json]
```

### 59.2. Trên các distro, một cách trung thực

Một máy không thể theo nghĩa đen chạy năm distro, nên công cụ làm điều TRUE được trên một máy: nó biến đổi mọi đầu vào môi trường mà một daemon dựng distro biến đổi — đường dẫn gốc dựng (độ dài và chữ cái), bộ locale, múi giờ, umask, hash seed Python, và cả bề rộng của chính môi trường (mỗi lần dựng khởi đầu từ một env TỐI THIỂU: `PATH` cộng công thức, không phải shell của bạn). Năm profile có tên — `baseline`, `glibc-debian`, `musl-alpine`, `bsd-sandbox`, `nix-long` — luân phiên qua các lần dựng (`--builds N`, 2..5, mặc định 2); buildinfo ghi lại cái nào đã chạy và các delta chính xác của chúng, nên tuyên bố được giới hạn phạm vi: giống nhau từng byte dưới ma trận môi trường NÀY. Câu trả lời chéo-distro đầy đủ chỉ còn cách một lệnh, TRÊN distro kia: `--verify` ở đó.

### 59.3. Công thức — mọi thứ được pin, không kế thừa gì

Cây được triển khai HERMETIC vào mỗi gốc dựng: đúng các module mà chính các bộ đi của hls-audit nêu tên (một định nghĩa của cây, dùng chung với audit và SBOM), bày ra theo cách mà bộ giải import sẽ tái-suy nó — khóa tương-đối-repo cho một entry trong repo, đường dẫn tương-đối-entry cho một entry tách rời, thư mục gói cộng một `.hls-pkg-deps/` phẳng được bày đúng như `hls-pkg build` làm cho chế độ package. Rồi:

- C trung gian LUÔN LUÔN là `build/hl_repro.c`. Đây là bài học nền tảng của stage: gcc ghi TÊN của C trung gian vào bảng ký hiệu ELF (ký hiệu STT_FILE), nên hai lần dựng trên C giống-hết-từng-byte khác nhau đúng một byte bảng ký hiệu khi tên khác — được tìm thấy trong chính thí nghiệm đầu tiên của Stage 105; công thức đặt tên cho C để artifact không bao giờ thấy hệ tệp của bạn;
- lời gọi cc cố định: các cờ được ghi lại, `-lm -pthread` được nối thêm, cwd = gốc dựng, chỉ đường dẫn tương đối;
- `SOURCE_DATE_EPOCH` được tôn trọng khi `--epoch` hay môi trường nêu một cái, và ĐƯỢC SUY RA từ digest cây trong trường hợp còn lại — epoch là nội dung, không phải đồng hồ: `int(tree_digest[:8], 16) % 2**31`.

Khối smoke chạy mỗi artifact một lần dưới env của chính profile nó (stdin đóng, một timeout); khi mọi lần dựng đồng ý về exit code và stdout, buildinfo ghi lại hash stdout — các artifact không chỉ LÀ cùng các byte, chúng còn LÀM cùng một điều. Một chương trình cần đối số đơn giản là không chạy nhất quán được; smoke khi đó là `skipped`, và không bao giờ chặn.

### 59.4. Buildinfo — vật mang tuyên bố

Báo cáo CHÍNH LÀ artifact: schema `hls-buildinfo/v1`, tất định (hai lần chạy trên một cây không đổi với cùng engine sản xuất các tệp giống nhau từng byte — nền đánh-địa-chỉ-theo-nội-dung mà các tài liệu SBOM đã tuân theo). Nó nêu tên chế độ, engine đã giải, digest cây và mọi đầu vào kèm hash của nó, epoch và nguồn của nó, toolchain (vân tay hlc trên `src/hlc.hls`, `cc --version`, python), công thức (các tên, cờ, thư viện), ma trận (các profile, mẫu gốc, umask, delta env), phán quyết smoke, và hash cùng kích thước các đầu ra. Chế độ source nêu tên entry và cách bày (`repo` / `detached`); chế độ package nêu tên gói, phiên bản, entry, và hash các dep như các đơn vị mà lock pin.

### 59.5. Chẩn đoán — TẠI SAO các byte khác nhau

Một lệch nhau không chỉ là "thất bại". Bộ chẩn đoán tìm byte khác biệt đầu tiên, đếm các byte khác biệt, và săn các lớp rò rỉ kinh điển: đường dẫn gốc dựng nhúng trong một artifact, tên của C trung gian với tới bảng ký hiệu (một byte khác biệt đơn lẻ trong một binary trong phần còn lại y hệt CHÍNH LÀ chữ ký đó — phát hiện nói vậy, và nêu tên công thức chuẩn tắc), và các macro thời điểm (`__DATE__`, `__TIME__`, `__TIMESTAMP__`) trong C được sinh. Khi giai đoạn C y hệt mà binary thì không, báo cáo nói rằng sự phân kỳ nằm xuống-dòng bộ biên dịch, với các chuỗi in-được quanh khác biệt đầu tiên làm bằng chứng. Các gốc dựng được giữ trên đĩa cho việc hậu kiểm; khi thành công chúng bị xóa.

### 59.6. `--verify` — câu trả lời chéo môi trường

`--verify FILE` chạy lại công thức trên cây hiện hành, theo thứ tự của một hợp đồng: hình dạng tài liệu trước; CÂY thứ hai (các hash đầu vào được tái-suy và một lệch nhau từ chối TRƯỚC KHI bất cứ gì được dựng — `the tree is not what the buildinfo describes`); ENGINE thứ ba (một buildinfo dựng-bằng-boot không được xác minh bởi một bản dựng native — fail-closed); rồi các lần dựng tươi dưới một vòng xoay profile ĐƯỢC DỊCH, để lát tươi không chia sẻ môi trường nào với cửa sổ hai-lần-dựng gốc. Các hash tươi phải bằng các hash đã ghi; khi cả hai lần chạy smoke nhất quán thì hash stdout cũng phải khớp. Exit 0 là bản án chéo-distro: một môi trường khác đã dựng lại các byte của bạn.

### 59.7. `--release` — gate phát hành, tiếp nối

`--release` của chế độ package mang hợp đồng hls-sbom qua: một lockfile phải tồn tại (`a release ships pinned content — run hls-pkg lock first`), kiểm tra drift của audit từ chối một cây mà lock không còn nêu tên (drift TRƯỚC, rồi mới unauditable — thứ tự đã ghi chép của SBOM), một gói không-audit-được bị từ chối thẳng, và khi thành công buildinfo đóng phiên bản `hls-repro-<name>-<version>.buildinfo.json` được ghi và MỘT bản ghi (kind `repro`) — digest cây, hash C và binary, hash riêng của buildinfo, cỡ ma trận — được xích vào cùng ledger minh bạch mà lock, publish và SBOM nối thêm vào. `hls-pkg log --verify` bao phủ nó cùng phần còn lại của chuỗi. Không có `--release`, log không bao giờ bị đụng; `--json` không bao giờ ghi tệp nào cả.

Hợp đồng exit: 0 khi các lần dựng đồng ý (hoặc `--verify` tái lập được); 1 khi bất kỳ lệch-nhau nào, drift đầu vào, gói không-audit-được, lockfile thiếu dưới `--release`, vị trí ghi không-được, hoặc verify bị từ chối; 2 cho lỗi cách dùng (không chế độ, vài chế độ, `--verify` kèm các ghi-đè công thức, `--builds` ngoài vùng).

### 59.8. Gate

`make repro F=<entry> [BUILDS=N] [ENGINE=...]` / `make repro-pkg D=<dir>` / `make repro-release D=<dir>` / `make repro-verify BINFO=<file> [IN=<root>]` chạy công cụ; `make repro-acceptance` chạy gate chín-phân-mục (`tests/acc/repro_acceptance.hls`, 57 kiểm tra):

- **công thức** — hai profile, C và binary giống nhau từng byte, buildinfo được pin từng trường, tệp ghi ra bằng báo cáo `--json`;
- **bộ chẩn đoán** — bài học STT_FILE được tái hiện thu nhỏ (C giống nhau từng byte, khác một chữ cái, một byte khác biệt), chữ ký được nêu tên, các macro thời điểm được nêu tên;
- **epoch** — `--epoch`, rồi môi trường, rồi phép suy dẫn; một byte nguồn bị lật dịch chuyển digest và epoch; cầu nối SBOM — các tài liệu Stage 104 dựng lại từng byte dưới epoch repro;
- **ma trận** — ba lần dựng, ba profile, một phán quyết; gốc được triển khai chứng minh chứa đúng tập module của audit;
- **drift** — một fixture tách rời (ngoài repo — bên trong nó các khóa là tương-đối-repo); một module đổi từ chối verify trước khi bất cứ gì được dựng;
- **verify** — tươi (exit 0), lệch-engine bị từ chối, đầu ra bị giả-mạo bị từ chối, tài liệu lạ bị từ chối;
- **gói** — không lockfile, không phát hành; một lock tươi phát hành (buildinfo đóng phiên bản, một bản ghi `repro`, chuỗi vẫn kiểm chứng); nội dung đổi dưới lock từ chối với log không bị đụng;
- **demo** — demo và ok-test chạy; trình thông dịch và native khớp nhau từng byte (nửa native chỉ khi `bin/hlc` tồn tại — gate giữ tính kín);
- **công cụ** — hlfmt ổn định, hllint sạch trên các nguồn entry mới.

## 60. `hls-sign` — gói có chữ ký, minisign + Ed25519

### 60.1. Cái tên đứng sau tuyên bố

Mọi bản ghi phát hành mà toolchain ghi là một tuyên bố — `publish` tuyên bố nội dung, SBOM tuyên bố các bộ phận, repro tuyên bố các byte — và một tuyên bố không có tên đứng sau thì đáng giá đúng tờ giấy nó được in trên. `tools/hls-sign.py` đặt một TÊN sau bản phát hành: một cặp khóa Ed25519 được sinh và lưu theo cách minisign, một chữ ký tách rời trên một tuyên bố phát hành tất định, và một đường verify từ chối mọi thứ người ký không ký.

```
python3 tools/hls-sign.py keygen [-f SECRET] [-p PUBLIC] [-c COMMENT]
                                 [--password-env VAR] [--iterations N]
                                 [--force]
python3 tools/hls-sign.py sign [-s SECRET] FILE [--sig-out PATH]
                               [--trusted-comment STR] [--json]
python3 tools/hls-sign.py verify [-p PUB | -P HEX] FILE [SIG] [--json]
python3 tools/hls-sign.py release DIR [--key SECRET] [--out DIR]
                              [--trusted-comment STR] [--json]
python3 tools/hls-sign.py verify-release DIR [-p PUB | -P HEX] [--json]
python3 tools/hls-sign.py selftest
```

Đường dẫn và cụm khẩu được giải quyết theo một thứ tự duy nhất ở mọi nơi: cờ tường minh, rồi môi trường (`HLS_SIGN_KEY`, `HLS_SIGN_PUB`, `HLS_SIGN_PASSWORD`, hoặc biến mà `--password-env` nêu), rồi terminal — một lần chạy CI không bao giờ treo trên một prompt ẩn, một lần chạy tương tác không bao giờ cần cờ.

### 60.2. Mật mã được pin theo RFC, không phải dân gian

Toolchain chỉ dùng stdlib, nên Stage 106 mang Ed25519 riêng của mình (`hlsign_parts/hlsign_ed25519.py`): đường cong Edwards25519 trong tọa độ đồng nhất mở rộng, các công thức RFC 8032 nguyên văn, SHA-512 cho việc hashing, clamping chuẩn — và `selftest()` chốt nó vào chính các vector mục 7.1 của RFC, cả bốn, byte chữ ký CHÍNH XÁC (TEST 1, TEST 2, TEST 3, TEST SHA(abc)); ký Ed25519 là tất định — nonce được suy ra từ thông điệp và tiền tố seed, không bao giờ từ một RNG — nên ký cùng các byte hai lần cho ra cùng một chữ ký, một tính chất mà gate tựa vào và các tệp tôn trọng. Hộp khóa-bí-mật (`hlsign_parts/hlsign_aead.py`) là ChaCha20-Poly1305 được dựng đúng như AEAD của RFC 8439 dựng nó, chốt vào các vector của RFC (khối §2.3.2, ví dụ Poly1305 §2.5.2, khóa một-lần §2.6.2, ciphertext và tag sunscreen §2.8.2, từng byte một) cộng các sự từ chối giả-mạo: một byte ciphertext hay byte AAD bị lật làm hỏng MAC, không bao giờ giải mã một cách âm thầm. Cụm khẩu được giãn qua PBKDF2-HMAC-SHA256 (mặc định 200000 vòng lặp, `--iterations` để thay đổi).

Các giới hạn trung thực, phát biểu đúng chỗ của chúng: Python thuần không phải là constant-time; module dành cho việc ký và xác minh trên máy của nhà phát triển và trong CI — cùng biên tin cậy mà phần còn lại của toolchain Python giả định — không dành cho một dịch vụ mạng giữ khóa trước một đối thủ đo thời gian.

### 60.3. Các tệp — minisign ở nơi quan trọng, trung thực ở nơi bắt buộc

Tệp khóa CÔNG KHAI tương thích minisign từng byte: một dòng `untrusted comment: minisign public key <keyid>`, rồi base64 của `Ed` (2) || key id (8) || khóa công khai (32) — 42 byte, 56 ký tự base64. Key id không ngẫu nhiên: nó là SHA-256(public key)[:8], tự-suy-ra, nên một bản ghi ledger hay một tuyên bố có thể NÊU TÊN khóa mà không cần ship tệp khóa, và hai blob đòi cùng một id không thể bất đồng về khóa.

Tệp CHỮ KÝ là hợp đồng bốn dòng của minisign:

```
untrusted comment: signature from hls-sign key <keyid>
<base64 of Ed(2) || signature over the payload>          # 88 chars
trusted comment: timestamp:<unix>       file:<name>
<base64 of Ed(2) || signature over (raw sig || trusted comment)>
```

HAI chữ ký: một trên payload, một trên chữ ký của payload ĐƯỢC NỐI CỘNG VỚI trusted comment — viết lại dòng đọc-bởi-người sau khi sự việc rồi làm gãy tệp. Trusted comment được ký nhưng không được-tin-theo-mặc-định; phán quyết là về payload.

Tệp khóa BÍ MẬT là điểm lệch chuẩn trung thực: minisign mã hóa khóa của nó bằng libsodium (scrypt + XSalsa20-Poly1305); toolchain không có libsodium, nên hộp là cấu trúc Stage 106, được ghi chép đầy đủ trong module — marker `"hs"`, id KDF `"PD"`, số vòng lặp, salt, nonce, rồi ChaCha20-Poly1305 trên `Ed || keyid || seed || public key || SHA-256(seed || pk)[:8]` với AAD `hls-sign-key`. AEAD từ chối cụm khẩu sai; checksum bắt được sự hỏng; khóa công khai được-tái-suy-ra phải bằng khóa đã lưu trước khi khóa được dùng; tệp là 0600, luôn luôn.

### 60.4. Tuyên bố phát hành — tuyên bố tất định

Chế độ package ký một tuyên bố, không phải một tarball: schema `hls-release-statement/v1`, JSON chuẩn tắc (khóa sắp, thụt lề hai khoảng trắng, xuống dòng ở cuối), đánh-địa-chỉ-theo-nội-dung như mọi tài liệu Stage 103–105 — không có timestamp bên trong các byte được ký (trusted comment mang đồng hồ tường, bản ghi ledger mang giây unix). Các trường: schema và kind, tên và phiên bản gói, `content_sha256` (digest mà `hls-pkg publish` tính — cùng lượt đi sắp xếp, rel-path \0 bytes \0, nên một tuyên bố đã ký và một bản ghi publish không bao giờ bất đồng về việc content hash của một gói là gì), số tệp, `lockfile_sha256` (các byte lockfile mà bản phát hành ship cùng), thuật toán và key id, công cụ và phiên bản của nó.

### 60.5. Gate phát hành, chữ ký được bắt vít phía trước

`release DIR` theo hợp đồng SBOM đã dựng, theo thứ tự của SBOM: manifest phải tồn tại; audit qua fail-closed (drift TRƯỚC, rồi unauditable); lockfile phải tồn tại (một bản phát hành ship nội dung đã pin — không lock, không phát hành); tuyên bố được dựng, ký hai lần, và ghi thành `hls-sign-<name>-<version>.release.json` cùng `hls-sign-<name>-<version>.minisig`; MỘT bản ghi (kind `sign`) — content hash, key id, SHA-256 riêng của tuyên bố và của chữ ký — được xích vào cùng ledger minh bạch mà lock, publish, SBOM và repro nối thêm vào. `hls-pkg log --verify` bao phủ nó cùng phần còn lại của chuỗi.

`verify-release DIR` là phía của đối tác, theo thứ tự: chữ ký trên các byte tuyên bố đối chiếu neo tin cậy (tệp `-p` hay hex thô `-P` — xác minh là xác minh ĐỐI VỚI một thứ gì đó, nó không bao giờ fallback về một khóa mặc định); hình dạng tuyên bố; các byte lockfile; kiểm tra drift của audit (cùng lượt đi fail-closed mà người ký đã chạy — một lockfile mà cây không còn khớp là drift, kể cả khi các byte của nó là các byte đã pin); digest nội dung được tái-suy từ cây HIỆN HÀNH. Exit 0 nghĩa là: người ký đã ký đúng các byte này, và cây này vẫn còn là các byte đó.

Hợp đồng exit: 0 đã xác minh / đã phát hành; 1 khi bất kỳ sự từ chối nào (chữ ký hỏng, giả mạo, drift, lockfile thiếu, khóa thiếu, một hộp không đọc được); 2 cho lỗi cách dùng. Các chế độ verify chỉ-đọc từ đầu đến cuối; `--json` in báo cáo máy.

### 60.6. Gate

`make sign-keygen [COMMENT=...]` / `make sign F=<file>` / `make sign-verify F=<file> [SIG=...] [PUB=...]` / `make sign-release D=<dir> [OUT=...]` / `make sign-verify-release D=<dir> [PUB=...]` / `make sign-selftest` chạy công cụ; `make sign-acceptance` chạy gate chín-phân-mục (`tests/acc/signed_acceptance.hls`, 68 kiểm tra):

- **các nguyên thủy** — các vector RFC 8032 với byte chữ ký chính xác, tính tất định được pin, các vector RFC 8439 qua module, CLI selftest báo cáo đủ mười nhóm, các vector chuẩn PBKDF2;
- **khóa** — cả hai tệp được ghi, 42 byte / 56 ký tự của blob minisign, key id tự-suy-ra, khóa bí mật 0600, khứ-hồi hộp, cụm khẩu sai bị từ chối, không vật liệu khóa bản-rõ trên đĩa, từ chối ghi-đè;
- **chữ ký** — hợp đồng bốn dòng, các dòng 88 ký tự, verify ổn, payload giả-mạo / trusted comment viết lại / khóa lạ / neo raw-hex sai / thiếu các mảnh đều từ chối, ký lại giống nhau từng byte;
- **hợp đồng** — lớp nguyên thủy và CLI đồng ý; chữ ký toàn cục thực sự bao phủ comment; một payload rỗng ký và xác minh được;
- **tuyên bố** — mọi trường được pin, byte chuẩn tắc, phát-hành-lại giống nhau từng byte, và `content_sha256` CHÍNH LÀ digest `hls-pkg publish` (một định nghĩa của con số);
- **phát hành** — không lockfile, không phát hành (không ghi gì); một lock tươi phát hành; verify-release tươi / khóa khác / tuyên bố giả-mạo / nội dung giả-mạo / lockfile giả-mạo (và byte khôi phục xác minh lại được);
- **ledger** — bản ghi sign xích các hash nội dung, tuyên bố và chữ ký; chuỗi vẫn kiểm chứng; một cây drifted từ chối phát hành LẪN verify với KHÔNG GÌ được nối thêm;
- **demo** — demo và ok-test chạy; trình thông dịch và native khớp nhau từng byte (nửa native chỉ khi `bin/hlc` tồn tại — gate giữ tính kín);
- **công cụ** — hlfmt ổn định, hllint sạch trên các nguồn entry mới.

## 61. `hls-tlog` — giao thức gossip của transparency log

### 61.1. Một bản sao của bằng chứng là một điểm lỗi duy nhất

Mọi tuyên bố mà toolchain ghi — `publish`, SBOM, repro, sign — được xích vào một ledger cục bộ duy nhất, và cho tới giờ ledger đó là chứng nhân duy nhất cho lịch sử của chính nó. `tools/hls-tlog.py` ban cho ledger tính chất Certificate Transparency khiến một log đáng tin bất chấp người vận hành nó: ai cũng giữ một view, và các view được so sánh với nhau.

```
python3 tools/hls-tlog.py verify [LOG] [--json]
python3 tools/hls-tlog.py summary [LOG] [--json]
python3 tools/hls-tlog.py gossip SOURCE... [--timeout S] [--max-bytes N]
                           [--max-lag N] [--require N] [--json]
python3 tools/hls-tlog.py witness [LOG] --sign SECRET
                           [--password-env VAR] [--out DIR]
                           [--trusted-comment STR] [--force] [--json]
python3 tools/hls-tlog.py witness-verify WITNESS [-p PUB | -P HEX]
                           [--against LOG] [--json]
python3 tools/hls-tlog.py prove NAME [VERSION] [--log LOG] [--seq N]
                           [--out DIR] [--json]
python3 tools/hls-tlog.py prove-verify PROOF [--log LOG] [--json]
python3 tools/hls-tlog.py selftest
```

Một NGUỒN là một tệp log, một thư mục (ledger của nó là `DIR/.hls-pkg-transparency.log` — cái tên mà mọi checkout dùng chung), hoặc một URL http(s) được phục vụ dạng JSON-lines (urllib stdlib, `--timeout` theo từng nguồn, một nắp đọc `--max-bytes` — mặc định 64 MB; không gì được thực thi và không gì được ghi: gossip chỉ-đọc từ đầu đến cuối). Một nguồn bị từ chối được BÁO CÁO, không bao giờ chí mạng — phán quyết nói điều mà cuộc đối thoại sống sót chứng minh được, và `--require N` (mặc định 2, vì một mình gossip không còn là gossip) nói khi nào là chưa đủ.

### 61.2. Chuỗi — một định nghĩa, định hình trung thực

Hash chuỗi là `sha256(prev_hash + canonical_json(record minus chain_hash))`, chuẩn tắc = khóa sắp, không khoảng trắng — giống nhau từng byte với chính bộ ghi bản ghi của hpkg_log từ Stage 13. Gate nghiệm thu đẩy một bản ghi qua bộ ghi và kiểm chứng lại nó dưới phép toán của công cụ gossip; nó cũng chạy `hls-pkg log --verify` và `hls-tlog verify` trên cùng một tệp và từ chối nếu chúng bất đồng.

Hình dạng bản ghi là những gì phép toán chuỗi cần và không hơn: `seq` (int >= 1), `timestamp` (int >= 0), `prev_hash` và `chain_hash` (mỗi cái 64 hex) là bắt buộc; `kind` TÙY CHỌN — chính các bản ghi lock của Stage 13 có trước quy ước kind và không mang kind nào (chúng nêu tên trực tiếp dependency, hash và commit của nó). Một view đếm các bản ghi như thế là `untyped` thay vì từ chối một ledger mà chính toolchain ghi ra. Xác minh là phép phát lại: bản ghi 1 xích từ `0`*64, mọi bản ghi xích từ cái trước nó, các seq đếm 1..N không khe hở — một chuỗi tuyến tính không có lối tắt Merkle, và phát lại thì rẻ.

### 61.3. View và phân loại gossip

Một view (`hls-tlog-view/v1`) là tất định trên một log không đổi: `length`, `head` (chain hash của bản ghi cuối, `0`*64 cho log rỗng), `log_sha256` (digest của các byte thô), `kinds`, `first_seq`, `last_seq`. Hai view được so sánh theo đúng một cách:

    cùng độ dài, cùng head                 -> agree
    cùng độ dài, head khác                 -> fork
    head của log ngắn == chain hash của
      log dài tại độ dài của log ngắn      -> lag  (một mirror trễ hơn)
    head nằm chỗ khác trong log dài        -> fork (đánh số lại)
    head không có mặt trong log dài        -> diverged

Lag là câu trả lời lành mạnh cho các mirror: dù lag bao nhiêu byte, toàn bộ lịch sử của log ngắn vẫn nằm bên trong log dài. Bất kỳ một cặp fork hay diverged đơn lẻ nào cũng lật cả phán quyết — một quorum không thể bỏ phiếu thắng bằng chứng — và `--max-lag` biến lag quá mức thành một sự từ chối mà không bao giờ hạ cấp fork thành một lời phàn nàn về lag. Một nguồn mà chuỗi không phát lại được là một sự từ chối được báo cáo; các nguồn lành mạnh tiếp tục nói chuyện. (Nhánh đánh-số-lại không với tới được giữa hai log SOUND — chain hash buộc chặt seq — và tồn tại làm phương án phòng thủ cho các caller truyền vào các map chưa xác minh; selftest chốt nó ở mức đơn-vị.)

### 61.4. Witness — một view có cái tên đứng sau

Một view là một tuyên bố, và Stage 106 đã dạy toolchain biết một tuyên bố không có tên đáng giá bao nhiêu. `witness LOG --sign SECRET` ký view bằng các khóa Ed25519 của Stage 106 — cùng hợp đồng tệp minisign, không mật mã mới, một cặp khóa xuyên suốt cả chuỗi cung ứng. Đồng hồ tường cưỡi trên trusted comment ĐÃ KÝ (`timestamp:<unix>`), không bao giờ trên các byte được ký: như mọi tài liệu Stage 103–106, witness (`hls-tlog-witness/v1`) là tất định trên một log không đổi, và cặp tệp được đặt-tên-theo-nội-dung — `hls-tlog-witness-<length>-<head16>.witness.json` cộng `.minisig`.

Chính witness là thứ làm cho ROLLBACK hữu hình — kiểu tấn công duy nhất mà gossip thuần túy không nhìn thấy, vì một mirror thiếu các bản ghi mới nhất không phân biệt được với một mirror đang trễ cho tới khi ai đó ĐÃ THẤY lịch sử dài hơn và ký nó. `witness-verify --against LOG` vẽ đúng ranh giới đó:

    byte-identical — log CHÍNH LÀ các byte đã được witness
    held           — lịch sử được witness là một tiền tố (nó đã lớn)
    rewritten      — một seq mà witness đã ký mang một hash khác
    rollback       — log giữ ít bản ghi hơn điều một view đã ký
                     hứa hẹn (vùng đã biến mất được nêu tên)

Xác minh là xác minh ĐỐI VỚI một thứ gì đó: `-p FILE` hay `-P HEX`, một neo tường minh hoặc một sự từ chối — kỷ luật hls-sign. Việc ký từ chối một chuỗi hỏng (verify-trước-khi-ký) và từ chối ghi-đè một witness đang tồn tại khi thiếu `--force`.

### 61.5. Chứng minh bao hàm — một bản ghi được mang về

Một chuỗi tuyến tính biến việc bao hàm thành một phép phát lại, nên chứng minh (`hls-tlog-proof/v1`) mang theo bản ghi, mọi bản ghi sau nó (phần đuôi), và head mà chúng xích tới. `prove NAME [VERSION]` (hoặc `--seq N`) tìm bản ghi trong một log ĐÃ ĐƯỢC XÁC MINH — kết quả khớp mới nhất thắng, log là chỉ-nối-thêm. Xác minh offline tính lại chain hash của bản ghi, phát lại phần đuôi tới head, và kiểm tra định luật vị trí (`length == seq + tail`). Xác minh sống (`--log`) phát lại từ khởi nguồn và đòi bản ghi bằng-byte tại seq của nó và head vẫn là một tiền tố của log sống: một chứng minh giữ nguyên hiệu lực trên một log ĐÃ LỚN và chết trên một log bị viết lại.

### 61.6. Gate

`make tlog` / `tlog-verify` / `tlog-gossip SOURCES="..."` / `tlog-witness LOG=... KEY=...` / `tlog-witness-verify WITNESS=...` / `tlog-prove NAME=...` / `tlog-prove-verify PROOF=...` / `tlog-selftest` chạy công cụ; `make tlog-acceptance` chạy gate chín-phân-mục (`tests/tlog_acceptance.py`, 76 kiểm tra):

- **các nguyên thủy** — mười lăm vector selftest trong-bộ-nhớ, các vector chuẩn SHA-256, ĐỊNH NGHĨA DUY NHẤT đối chiếu chính bộ ghi của hpkg_log;
- **các view** — các trường, tính tất định, log rỗng, exit của verify và tóm tắt kèm lời văn từ chối (một bản ghi ghép thêm, một dòng non-JSON, một bản ghi không hình dạng);
- **các nguồn** — tệp, thư mục, một máy chủ HTTP cục bộ sống (và các sự từ chối rác / 404 / nắp-cỡ của nó), tệp thiếu, thư mục không ledger;
- **gossip** — đồng thuận, lag, fork (kể cả khi quorum về một phía, và không bao giờ bị hạ cấp bởi `--max-lag`), diverged, không đủ, cô lập, cũ kỹ, nguồn bị từ chối nhưng không giết cuộc đối thoại, lỗi cách dùng;
- **các witness** — cặp tệp đóng phiên bản, sự từ chối ghi-đè, tái-witness giống nhau từng byte, verify đối với cùng log / log đã lớn / log bị cắt cụt (rollback) / một fork lành-dạng (rewritten), witness giả mạo, khóa lạ, chữ ký thiếu, không witness trên chuỗi hỏng;
- **các chứng minh** — theo tên, tên+phiên bản, seq; offline, sống, đã lớn, viết-lại-tại-bản-ghi; bản ghi và phần đuôi giả mạo; chứng minh không hình dạng; bản ghi vắng mặt;
- **ledger** — một gói thật qua `hls-pkg lock` + `publish`; ledger của repo phát lại một cách lành mạnh và đồng ý với `hls-pkg log --verify`; head của phần tóm tắt CHÍNH LÀ chain hash cuối; gossip trên ledger và một bản sao; bản ghi publish chứng minh theo tên và xác minh sống;
- **demo** — demo và ok-test chạy; trình thông dịch và native khớp nhau từng byte (nửa native chỉ khi `bin/hlc` tồn tại — gate giữ tính kín);
- **công cụ** — hlfmt ổn định, hllint sạch trên các nguồn entry mới.

Hợp đồng exit: 0 đã xác minh / đồng thuận / held; 1 khi bất kỳ sự từ chối nào (fork, rollback, lịch sử bị viết lại, chuỗi hỏng, chữ ký hỏng, số nguồn không đủ); 2 cho lỗi cách dùng. Gossip, verify, witness-verify và prove-verify chỉ-đọc từ đầu đến cuối.

## 62. `hls-reverify` — tái kiểm chứng an toàn bộ nhớ dưới `-O fast`

### 62.1. Một phép chứng minh phải sống sót qua chính các biến đổi của nó

Dưới `-O fast` trình biên dịch LOẠI BỎ các kiểm tra an toàn bộ nhớ lúc
runtime — biên (`xs[i]`, `byte_at`, `slice`), chia cho không (kể cả góc
`INT64_MIN / -1`), tràn int64 — ở bất cứ đâu mà bộ chứng minh khoảng ĐÃ
CHỨNG MINH chúng chết. Các phép chứng minh được tính một lần, trên AST
đã kiểm tra (`boot/proof.py` gieo hạt cho bản mirror native của
`src/hlc/proof.hls`). Mọi thứ phía dưới — bộ tối ưu HLIR (gấp hằng số,
truyền lan bản sao, DCE, inlining, LICM), mọi backend — đều được tin là
giữ chúng nguyên vẹn. Stage 108 đóng lỗ hổng đó: công cụ suy dẫn lại
phép chứng minh của mọi kiểm tra bị loại bỏ trên chương trình ĐÃ BIẾN
ĐỔI và đối chiếu nó với bằng chứng gốc dưới một luật fail-closed. Bộ
tối ưu không còn được tin tưởng nữa; nó bị kiểm toán.

```
python3 tools/hls-reverify.py FILE [--lto] [--json] [--out DIR]
python3 tools/hls-reverify.py selftest
```

### 62.2. Pipeline — baseline, biến đổi, replay

1. **BASELINE** — bằng chứng an toàn bộ nhớ của chương trình đã kiểm
   tra: mọi vị trí kiểm tra (loại `ovf` / `div` / `bnd`, kèm dòng
   nguồn) với phán quyết của bộ chứng minh khoảng. Các vị trí đã chứng
   minh là những khẳng định mà `-O fast` được phép loại bỏ; các vị trí
   checked giữ nguyên kiểm tra runtime của mình. Các vị trí mà bộ
   chứng minh chưa từng ghé qua (hàm không có contract) không mang
   khẳng định nào và nằm ngoài luật.
2. **TRANSFORM** — chương trình được hạ xuống HLIR hai lần: `IR0`
   (trước tối ưu) và `IR1`, chạy qua bộ tối ưu với `fast=True`
   (`--lto` nâng ngưỡng inline chéo crate), đúng như một bản build fast
   sẽ làm. Các lệnh IR giờ đây mang kiểu kết quả của bộ kiểm tra
   (`attrs["ty"]`) — bộ xác minh cần các kiểu mà IR trần chưa từng có
   (một `binop +` tràn trên số nguyên, không trên số thực hay
   chuỗi).
3. **REPLAY** — một trình thông dịch trừu tượng độc lập suy dẫn lại
   phán quyết cho mọi vị trí kiểm tra mà `IR1` còn chứa: cùng các seed
   (`seed_from_requires` trên các mệnh đề `requires` và refinement
   `where`), cùng số học khoảng (`boot.proof` được IMPORT, không bao
   giờ được tái hiện thực — một định nghĩa duy nhất), cùng kỷ luật độ
   chính xác (truyền lan theo đoạn thẳng, join tại các điểm hợp nhất,
   widening tại đầu vòng lặp qua các cạnh ngược của dominator, một
   bước xác minh bao chứa hậu-bất-động-điểm gửi mọi biến vẫn còn tăng
   lên TOP). Cộng thêm tính toàn vẹn của chính IR đã biến đổi: mọi
   toán hạng phân giải về một định nghĩa còn sống, mọi nhãn phân giải
   được, mọi định nghĩa đứng trước chỗ dùng của nó.

### 62.3. Luật — fail-closed

Một khẳng định đã chứng minh được GIẢI TRỪ bởi chương trình đã biến đổi khi:

  - vị trí sống sót và replay chứng minh lại được nó (REPLAYED), hoặc
  - bộ tối ưu đã loại bỏ vị trí — gấp thành hằng số hoặc bị loại code
    chết (ELIMINATED: không còn thao tác runtime nào, khẳng định là
    vacuous), hoặc
  - vị trí chưa từng được hạ xuống — nó nằm sau một `return` / `break` /
    `continue` (UNREACHABLE: trình thông dịch cũng không bao giờ thực
    thi nó).

Một khẳng định đã chứng minh mà vị trí của nó SỐNG SÓT nhưng không còn
chứng minh lại được là một **LOST-PROOF** — phán quyết thất bại,
exit 1. Được đếm bảo thủ trên các vị trí cùng chia sẻ một dòng nguồn:
`lost = max(0, P - R - eliminated)` (P khẳng định đã chứng minh, R vị
trí sống sót được chứng minh lại, eliminated = số đếm IR0 trừ số đếm
IR1, sau khi quy các bản sao thân hàm bị gọi — vốn giữ số dòng của
hàm bị gọi — về cho hàm bị gọi). Các lớp đối xứng mang tính thông tin:
một
khẳng định checked mà vị trí của nó sống sót và vẫn checked
(REPLAYED-CHECKED); một vị trí sống sót chứng minh được vượt ra ngoài
các khẳng định đã chứng minh (NEW-PROOF — bộ tối ưu tạo ra tri thức mà
bộ chứng minh seed còn thiếu: inlining cộng gấp hằng số); chính các
bản sao của bộ inlining (INLINE-DERIVED), được đo nhưng không bao giờ
bị phán xét.

Việc hạ xuống cũng bị kiểm toán: một IR chứa NHIỀU vị trí hơn số AST có
tại cùng key là một lỗi vị-trí-trùng-lặp; lệnh đọc phần tử được sinh ra
của vòng lặp for (`v_X = list_get _, v_X__i`) được loại trừ theo cấu
trúc, và sự loại trừ đó được đối chiếu chéo bằng luật đếm.

### 62.4. Kiểm toán annotation — hai lớp certificate

Dưới `fast=True` bộ tối ưu annotate các binop mà nó tin là không tràn
(`attrs["safe_overflow"]`, ngày nay là các đồng nhất thức đại số `x+0`,
`0+x`, `x-0`, `x*0`, `0*x`, `x*1`, `1*x`). Replay chỉ chấp nhận một
annotation dưới một certificate tường minh:

  - một phép chứng minh KHOẢNG tại điểm chương trình đó (các khoảng
    của toán hạng vừa int64 theo `add_fits` / `sub_fits` /
    `mul_fits`), hoặc
  - một ĐỒNG NHẤT THỨC ĐẠI SỐ ĐƯỢC GHIM — danh sách trắng nằm trong
    `hlrev_common.ALGEBRAIC_IDENTITIES`; cộng không hoặc nhân với không
    hay một thì không thể tràn bất kể miền của toán hạng, vì kết quả
    CHÍNH LÀ toán hạng kia, vốn đã là một int64 hợp pháp.

Còn lại là một **FORGED ANNOTATION** — exit 1. Một quyền cấp tương lai
của bộ tối ưu vượt ra ngoài danh sách trắng không thể lọt qua kiểm
toán: nó thất bại cho đến khi danh sách trắng (hoặc bộ chứng minh) lớn
lên đủ bao phủ nó, kèm bằng chứng.

### 62.5. Báo cáo

`hls-reverify-report/v1`: schema, phiên bản công cụ, entry, lto, phán
quyết (`REPLAY-OK` / `REPLAY-FAILED`), các số đếm baseline (vị trí, đã
chứng minh, checked), các số đếm replay (vị trí, đã chứng minh, hàm,
khối), bảng theo từng lớp, các phát hiện được đặt tên, các lớp thất
bại đã kích hoạt, và một bảng vị trí theo từng hàm (proven/checked của
baseline, số đếm IR0/IR1, inline-derived, eliminated, replay
proven/failed, lớp). Được tuần tự hoá theo chuẩn (key sắp xếp, không
khoảng trắng) — giống nhau từng byte trên một cây không đổi, kỷ luật
tài liệu Stage 103–107. `--out DIR` ghi
`hls-reverify-<entry>.report.json`.

Hợp đồng exit: 0 REPLAY-OK; 1 REPLAY-FAILED hoặc một sự từ chối biên
dịch; 2 lỗi cách dùng. Công cụ chỉ đọc từ đầu đến cuối — nó chỉ ghi khi
`--out` chỉ định một thư mục báo cáo. Selftest mang các con số được
ghim của stage: 40 vector trên các góc khoảng (TOP không bao giờ vừa;
góc MIN/-1; tập nz với một số bị chia có miền), danh sách trắng
certificate, bộ phân biệt generated-get, sự hội tụ của widening, các
từ chối toàn vẹn, bảng phân loại luật replay và ánh xạ seed.

### 62.6. Gate

`make reverify F=...` / `reverify-json F=...` / `reverify-lto F=...` /
`reverify-report F=... OUT=...` / `reverify-selftest` /
`reverify-acceptance` chạy pipeline. Gate chấp nhận
(`tests/acc/reverify_acceptance.hls`, chín section, 44 kiểm tra):

- **định nghĩa duy nhất** — số học của replay CHÍNH LÀ của `boot.proof`
  (các pin đồng nhất hàm); danh sách trắng certificate được ghim;
  selftest xanh;
- **baseline** — phần thu hoạch từ AST thấy đúng những gì bộ chứng minh
  đã annotate trên các hình dạng chuẩn (ovf, div, bnd, slice) và
  không thấy gì ở nơi bộ chứng minh chưa từng chạy;
- **biến đổi** — multiset vị trí so sánh được qua bộ tối ưu, các con
  dấu ty bám theo inlining, bộ phân biệt for-get giữ nguyên;
- **replay** — số chia có seed được chứng minh lại; số bị chia không
  bị chặn, cận chỉ số delta-0 và góc MIN/-1 vẫn bị từ chối ở cả hai
  phía; vòng lặp const-range được chứng minh lại qua container miền
  của IR;
- **luật** — toàn bộ corpus dương (examples, tests/ok, benchmarks)
  replay OK; bảng lớp đổ đúng chỗ; các lần chạy lại giống nhau từng
  byte; annotation giả mạo và toán hạng treo THẤT BẠI đúng như thiết
  kế;
- **các từ chối** — lỗi kiểu, file thiếu, test âm và cấu trúc không
  được IR hỗ trợ thì từ chối sạch (không traceback); lỗi cách dùng
  exit 2;
- **các demo** — `examples/reverify_demo.hls` (số học của replay thành
  các con số kiểm tra được) và
  `tests/ok/feat_stage108_reverify.hls` chạy; trình thông dịch và
  native thống nhất từng byte (nửa native chỉ khi `bin/hlc` tồn tại —
  gate giữ nguyên tính kín);
- **báo cáo** — schema, các section, file có phiên bản;
- **công cụ** — hlfmt ổn định và đã được định dạng sẵn, hllint sạch
  trên các nguồn mới.

---

## 63. Theo dõi taint qua ranh giới FFI

### 63.1. Điểm mù và sự bịt kín

Từ Stage 10, taint lattice theo dõi dữ liệu không tin cậy bằng một quy
tắc đơn giản và đúng đắn: một giá trị `tainted[T]` không được tới một
sink, và ba nguồn builtin (`tainted_args`, `read_file_tainted`,
`read_line`) tạo ra nó. Nhưng lattice có một điểm mù đúng ở nơi dữ liệu
không tin cậy sinh ra thường nhất: ranh giới FFI. Giá trị trả về của
một lời gọi extern vốn được TIN CẬY vô điều kiện — một `getenv`, một
`recv`, một kết quả `fgets` chảy vào chương trình với sự bảo chứng đầy
đủ của hệ thống kiểu, và các quy tắc sink không bao giờ kích hoạt.
Stage 109 bịt kín ranh giới đó: việc đánh dấu một extern là nguồn taint
hay sink giờ là một phần của ngôn ngữ, được thực thi bởi cả hai
front-end, kiểm toán được bằng một báo cáo, và hiển thị trong audit.

### 63.2. Hai attribute

Cả hai chỉ dành cho extern-block (parser từ chối chúng trên hàm thường
với một thông điệp nêu tên quy tắc vị trí; các attribute codegen thuộc
về phía C và không thể annotate một khai báo):

```
extern "C" {
    #[taint_source]
    fn getenv(name: str) -> str uses IO

    #[taint_sink(cmd)]
    fn system(cmd: str) -> int uses IO
}
```

- **`#[taint_source]`** — phía C trả về dữ liệu KHÔNG TIN CẬY. Kết quả
  của mọi lời gọi được đánh kiểu `tainted[ret]`: taint lattice thông
  thường tiếp quản từ đó, và giá trị chỉ tới được một sink sau một bộ
  làm sạch (`std.sanitize`) hoặc cửa hatch tường minh (`taint_unwrap`).
  Kiểu trả về `void` bị từ chối (không có giá trị nào cho lattice mang
  — việc đánh dấu sẽ bị đọc thành một bảo chứng mà hệ thống kiểu giữ
  không nổi). Kiểu C của `tainted[T]` giống hệt `T`, nên code gọi được
  phát ra giống nhau từng byte: sự bọc là một tính chất lúc kiểm tra,
  cùng cái mẹo mà các nguồn builtin dùng. Đường ctypes của trình thông
  dịch bọc kết quả thô trong dict wrapper taint, nên lúc kiểm tra và
  lúc thực thi thống nhất về biểu diễn.
- **`#[taint_sink(p, ...)]`** — các tham số được đặt tên được KHAI BÁO
  là sink. Quy tắc đúng đắn Stage 15 vốn đã từ chối mọi tham số taint
  tại mọi lời gọi extern (một hàm C như `system()` biến `tainted[str]`
  thành một vector shell-injection); việc đánh dấu cho các tham số được
  đặt tên chẩn đoán taint-sink riêng — kèm hướng dẫn sanitizer — thay
  cho lời từ chối ranh giới chung, và liệt kê chúng trong bản điều tra.
  Mọi tên phải phân giải về chính các tham số của extern (một tên gõ
  sai sẽ không sink được gì và che đi mối nguy mà nó tồn tại để đặt
  tên).

Cả hai front-end thực thi cùng các quy tắc với cùng lời văn: lượt kiểm
tra signature của bộ kiểm tra boot (`check_ffi_taint_attrs`) phản
chiếu của bộ kiểm tra self-hosted, và các chẩn đoán tại chỗ gọi là
giống hệt nhau.

### 63.3. Bản điều tra — `--audit`

Cả hai hiện thực `--audit` in một bản điều tra Stage 109 về mọi ranh
giới extern, đúng từng chữ một (gate so sánh chúng):

```
  FFI taint marking (Stage 109):
    #[taint_source] externs (returns untrusted, typed tainted[ret]): 1
    - dirname: -> str
    #[taint_sink(...)] externs (declared sinks): 1
    - system: cmd
    Unmarked externs (returns TRUSTED by the taint lattice): 0
```

Một extern không được đánh dấu được liệt kê là trả về dữ liệu mà
lattice TIN CẬY — lời nhắc dành cho người kiểm toán rằng một ranh giới
không đánh dấu là một quyết định, không phải một sự vắng mặt.

### 63.4. Báo cáo — `hlprove --taint`

```
python3 tools/hlprove.py FILE --taint
```

Bộ kiểm tra canh ranh giới một cách tĩnh; báo cáo trả lời câu hỏi của
người kiểm toán mà hệ thống kiểu cố ý không quyết: dữ liệu NÀO đã thoát
qua hatch, TỪ ĐÂU, và nó có từng tới gần một sink hay không. Trước hết
là bản điều tra (mọi extern: `SOURCE` / `SINK` / `unmarked`, kèm
signature của nó). Sau đó, theo từng hàm:

- **SOURCE** — mọi vị trí gọi `#[taint_source]` và mọi lời gọi nguồn
  builtin, với nhãn provenance (`ffi:getenv`, `builtin:tainted_args`);
- **UNWRAP** — mọi vị trí `taint_unwrap` mà giá trị bên trong mang
  provenance (các lối thoát rủi ro đã chấp nhận);
- **SANITISED** — mọi lời gọi sanitizer cắt một chuỗi;
- **SINK-REACH** — mọi sink mà một giá trị đã unwrap tới được (một vị
  trí sink builtin, hoặc một tham số `#[taint_sink(...)]`), kèm
  provenance của dòng chảy.

Provenance được theo dõi nhạy theo luồng trên hai môi trường
(`tainted` và `escaped`, dữ liệu-đã-unwrap-từng-mang-taint) với join
nhánh và widening vòng lặp, và liên thủ tục bằng một bất động điểm đơn
điệu trên đồ thị gọi hàm (một hàm người dùng được gọi với dữ liệu
không tin cậy thì tham số của nó bị đánh dấu; báo cáo của nó liệt kê
các chuỗi chảy vào). Provenance của tham số dừng tại ranh giới extern —
ngữ nghĩa trả về của một extern là của phía C, chỉ không tin cậy khi
được đánh dấu. Dòng tổng ghim hình dạng:

```
  FFI TAINT TOTAL: 1 source sites, 4 unwrap escapes, 1 sink-reaching
  flows, 1 sanitised cuts
```

Chỉ mang tính phân tích (exit 0 bất kể kết quả): các quy tắc của bộ
kiểm tra là răng, báo cáo là bản đồ.

### 63.5. Gate

`make ffi-taint F=...` in báo cáo; `ffi-taint-acceptance` chạy
`tests/acc/ffi_taint_acceptance.hls` (bảy section, 42 kiểm tra): các
bộ pin parser (quy tắc vị trí, các từ chối mini-grammar), các quy tắc
của bộ kiểm tra (sự bọc, chẩn đoán sink, các từ chối nguồn-void và
tên-không-rõ, quy tắc Stage 15 áp trên toàn diện còn nguyên vẹn),
runtime của trình thông dịch trên wrapper dict, parity bản điều tra
giữa hai front-end, các dòng báo cáo được ghim, demo và bài kiểm ok
(nửa native chỉ khi `bin/hlc` tồn tại — khai báo `libgen.h` của
`dirname` không được runtime prologue kéo vào, nên khai báo forward
được phát ra không xung đột với gì), và các công cụ.

## 64. Thực thi trong sandbox — bộ lọc seccomp-bpf

### 64.1. Khoảng trống giữa khai báo và kernel

Hệ thống hiệu ứng (Stage 9) nói chương trình được phép làm gì ở cấp
ngôn ngữ; audit (Stage 103) nói chuỗi cung ứng khai báo gì; theo dõi
taint (Stage 10 và 109) nói dữ liệu không tin cậy không được chảy tới
đâu. Tất cả là sự thật lúc biên dịch — và không gì sống sót qua tiếp
xúc với một cái máy không hề biên dịch chương trình đó. Một dependency
bị xâm phạm, một parser bị khai thác, một lời nói dối trơ trẽn trong
manifest: trên host đang chạy, artifact có thể gọi bất cứ syscall nào
nó thích, và mọi tuyên bố mà toolchain đưa ra về nó đều là khảo cổ
học. Stage 110 đóng khoảng trống đó ở nơi duy nhất một chương trình
đang chạy không thể thương lượng: kernel. `hls-sandbox` suy dẫn một bộ
lọc syscall seccomp-bpf từ cùng bộ từ vựng hiệu ứng mà audit báo cáo,
cài đặt nó (`PR_SET_NO_NEW_PRIVS` + `SECCOMP_SET_MODE_FILTER`), và
thực thi artifact bên trong đó. Khai báo trở thành thực thi: một
chương trình có bề mặt `IO, Fs(read)` đọc và in được, nhưng một
mở-để-ghi trả về `EPERM`, một `socket` trả về `EPERM`, một `execve` bị
bộ lọc từ chối trả về `EPERM` — chính kernel từ chối, và không một mức
hỏng bộ nhớ nào trong artifact làm rộng lỗ hổng, vì danh sách cho phép
nằm trong kernel, không trong tiến trình.

Hai "sandbox" trước đây trong cây là có liên quan nhưng khác nhau,
và sự khác biệt này quan trọng. `--sandbox DIR` của Stage 10 giam các
BUILTIN fs vào một gốc thư mục — một lời hứa cấp ngôn ngữ về đường
dẫn, được thực thi bằng chính phép kiểm tra của runtime, trở nên vô
giá trị ngay khoảnh khắc bộ nhớ của runtime bị lật đổ. Target wasm giam
cả tiến trình bên trong sandbox của trình duyệt — một tai nạn của nền
tảng, không phải một chính sách. Sandbox Stage 110 không phải là cả
hai: nó là một chính sách, được suy dẫn từ chính ngữ nghĩa đã kiểm tra
của chương trình, được thực thi dưới tiến trình.

### 64.2. Suy dẫn — bộ kiểm tra là oracle

Một profile được suy dẫn, không bao giờ được đoán mò. Chế độ source đi
qua cây import của entry bằng chính các hàm trợ giúp của audit
(`_walk_import_graph`, `_check_merged`, `_fn_keys_per_module` — được
import, không được tái hiện thực: một định nghĩa duy nhất của bước
đi), và hỏi bộ kiểm tra hai câu hỏi.

Câu hỏi thứ nhất là CÁI GÌ CHẠY: `computed_effects` của `main` — bất
động điểm của bộ kiểm tra trên đồ thị gọi hàm, tức chính xác những gì
việc thực thi entry có thể thực hiện. Một entry thư viện không có main
rơi về phép hợp trên mọi hàm — phát biểu chặt nhất mà một thư viện
thừa nhận, và báo cáo nói rõ điều đó.

Câu hỏi thứ hai là lớp filesystem có thể CHÍNH XÁC đến mức nào. Bộ từ
vựng hiệu ứng thô (`Fs`), nhưng bản điều tra builtin truy cập được thì
không: một cây mà code truy cập được chỉ gọi phía đọc (`read_file`,
`file_exists`, `fs_read_dir`, `fs_size`, `fs_is_dir`) thì trang bị
`open` và `openat` dưới một MẶT NẠ THAM SỐ Ý-ĐỊNH-GHI — chính kernel
từ chối mở để ghi. Chỉ cần một builtin phía ghi (`write_file`,
`fs_set_perms`) và chế độ suy dẫn trung thực là `rw`. Và một block
`extern` khai báo `uses Fs` thì trao nốt sự tách đó: phía C vô hình,
nên Fs của nó là đọc-ghi — sự tách chỉ được tuyên bố ở nơi toolchain
có thể THẤY các lời gọi. Suy dẫn là tĩnh và bảo thủ vì cùng lý do đó:
một builtin ghi truy cập được là một capability ghi bất kể lần chạy
này có dùng nó hay không (`examples/sandbox_demo.hls` suy dẫn ra `rw`
chính xác vì lý do này — công cụ từ chối under-sandbox dựa trên "chắc
gì cũng không").

### 64.3. Bộ lọc — một chương trình, hình dạng kiểm toán được

Bộ lọc đã biên dịch là một chương trình classic-BPF trên `struct
seccomp_data`, và hình dạng của nó cố định để con người đọc được những
gì kernel sẽ được nói:

```
    ld      arch
    jeq     AUDIT_ARCH       -> nr        (the numbers mean
                                           nothing on the wrong ABI)
    ld      nr
    jeq     N1               -> block_N1  (dispatch, ascending nr)
    ...
    ret     <default>                     (nothing matched)
  block_N1:
    [argument constraint checks -> deny]  (the write-intent mask)
    ret     ALLOW
```

Mọi cú nhảy là tiến (classic BPF không có cạnh lùi), mọi nhãn được
phân giải trước khi chương trình được trao cho ai đó, và một cú nhảy
vượt miền (các trường `jt`/`jf` là tương đối 8-bit) bị TỪ CHỐI lúc
đóng gói lệnh — không bao giờ bị cắt cụt, không bao giờ bị vòng lại.
Guard kiến trúc là lệnh thứ nhất vì SỐ hiệu syscall là các sự kiện theo
từng ABI: công cụ mang bảng x86_64 và bảng đánh số asm-generic mà
aarch64 và riscv64 dùng chung (ba triple của toolchain), mọi mục của
layer phải phân giải trên cả ba hoặc mang một lý do được ghi lại
(`stat` thuần không tồn tại trên asm-generic; `newfstatat` trả lời cùng
câu hỏi ở đó), và selftest cộng gate kiểm tra bất biến bằng máy — gate
còn đối chiếu lại các số hiệu x86_64 với header kernel cục bộ khi
chúng tồn tại.

Mặt nạ ý-định-ghi là `0x410643` — `O_WRONLY | O_RDWR | O_CREAT |
O_TRUNC | O_APPEND | O_TMPFILE` — giống hệt nhau trên x86_64 và
asm-generic. VỊ TRÍ THAM SỐ của các cờ thì không: `open(path, flags,
...)` đặt chúng trong `args[1]`, `openat(dfd, path, flags, ...)` trong
`args[2]`. Mặt nạ phải đọc từng vị trí tại chỗ của nó — che sai ô sẽ
kiểm tra một CON TRỎ với mặt nạ và từ chối mọi open (một bài học
stage này học theo cách trung thực, và được ghim thành một vector
selftest). Cả hai open cũng bị che trong BASELINE: loader và libc mở
CHỈ-ĐỌC, và một baseline cho phép mở-để-ghi sẽ rỗng ruột mọi profile
`fs=ro`.

Hành động mặc định chính là tư thế, và có bốn tư thế: `errno`
(`SECCOMP_RET_ERRNO | EPERM` — syscall bị từ chối trả về `-1` và
`errno` được đặt, đúng như thể chính kernel đã từ chối; một sự từ chối
mà ngôn ngữ có thể QUAN SÁT được như một giá trị — một `Result`, một
panic kèm nguyên nhân — thay cho một xác chết), `kill`
(`SECCOMP_RET_KILL_PROCESS` — kernel kết thúc tiến trình NGAY TẠI lời
gọi bị từ chối; shell quan sát `159 = 128 + 31`, SIGSYS), `trap`
(SIGSYS được gửi — một handler trả lời), và `log` (tư thế kiểm toán,
không phải tư thế thực thi). `execve` là baseline và lý do mang tính
cấu trúc: launcher cài bộ lọc rồi phải EXEC artifact, nên bộ lọc phải
cho lượt băng qua đó đi — và vì một bộ lọc cài dưới `NO_NEW_PRIVS`
được KẾ THỪA qua `execve`, image đã exec chạy dưới cùng một chương
trình. `execve` là lối vào, không bao giờ là lối ra. Từ chối nó vẫn
khả thi — cho các binary tự-trang-bị được build với shim phát ra;
launcher từ chối profile đó lúc chạy kèm lý do. `exit`, `exit_group`
và `brk` không thể bị từ chối chút nào: một sandbox mà chương trình
không thể rời không phải là sandbox, nó là một cú treo.

Hai baseline mang phần prologue riêng của artifact. `minimal` là phiên
bản static — sự kết thúc, heap, lượt băng qua exec, thiết lập TLS
(`arch_prctl`, `set_tid_address`), robust list, `rseq`, `prlimit64`,
`mprotect` (lượt RELRO của loader static). `hosted` thêm loader động
và phần khởi động libc (cả hai open bị che chỉ-đọc, họ stat,
`getrandom` cho canary, các lời gọi signal). `--baseline auto` đọc
ELF đích: không có `PT_INTERP` nghĩa là static, và tập minimal gánh
nó; bất cứ gì không phân tích được nhận `hosted`, vì mặc định an toàn
là baseline rộng hơn, không bao giờ là cái sẽ `EPERM` loader giữa
đường bay.

### 64.4. Hai chế độ bàn giao — launcher và shim

`run` fork, trang bị CON, và exec artifact: `prctl`, syscall
`seccomp(2)` (với phương án dự phòng `prctl(PR_SET_SECCOMP)` cho các
kernel không có nó), rồi `execvp`. Cha chỉ chờ và báo cáo — tiến trình
duy nhất bị giam là tiến trình đã tự nguyện, và việc riêng của
launcher giữ nguyên tính trung thực. Hợp đồng exit mở rộng của shell:
các mã riêng của artifact đi xuyên qua (một panic là 101), 125 sandbox
không thể được trang bị, 126 không thực thi được, 127 không tìm thấy —
và một loader động bị một baseline quá mỏng từ chối cũng in 127 riêng
của nó kèm lý do trên stderr.

`emit` ghi nửa còn lại: một đơn vị dịch C độc lập tự trang bị cho chính
binary ĐÓ, trong một `constructor(101)` chạy trước `main` — `cc -O2
-o prog prog.c shim.c` và artifact mang theo chính sách của nó, chẳng
thấy launcher đâu. Shim im lặng khi thành công (một constructor in ra
sẽ phá parity từng byte với trình thông dịch); bằng chứng nó đã được
trang bị là hành vi — syscall bị từ chối đầu tiên trồi lên thành
`EPERM` hoặc `SIGSYS`, đó chính là điểm mấu chốt. Cross-arch là lý do
`emit` tồn tại riêng: `emit --arch riscv64` ghi các CON SỐ cho
riscv64, bộ lọc biên dịch vào artifact trên máy đích, và công cụ này
không bao giờ cần tồn tại trên máy đó. Header được phát ra nêu tên
profile đã sinh ra nó (hiệu ứng, chế độ fs, hành động mặc định,
baseline) để artifact kiểm toán được nhiều năm sau mà không cần cái
cây nó đến từ.

### 64.5. Chế độ package, section [sandbox], và gate

Chế độ package theo hợp đồng của gia đình. Profile được suy dẫn từ
entry của package gốc (bề mặt của bộ kiểm tra, chính xác cái gì chạy —
hợp đồng [effects] canh CHUỖI, sandbox trang bị LẦN CHẠY), và section
manifest tuỳ chọn định hình nó:

```toml
[sandbox]
default = "errno"            # errno | kill | trap | log
fs = "ro"                    # ro | rw (absent: derive)
allow = ["clock_nanosleep"]  # extra syscalls, by name
deny = ["clone", "fork", "vfork"]
```

Mọi núm vặn được kiểm tra fail-closed: một tên syscall lạ, một hành
động lạ, một deny áp lên thứ không-thể-từ-chối — đều chết kèm cách sửa
trong thông điệp. Một sandbox được cấu hình bằng đoán mò không phải là
sandbox.

Gate là của audit, theo thứ tự của gia đình: trôi dạt trước, rồi
không-kiểm-toán-được, rồi chính sách [effects] — một cây mà tự thất
bại audit của mình thì không được trang bị. `--effects E1,E2` ghi đè
THƯỚC ĐO của gate (cách viết `hls-audit --allow`) để triage cục bộ;
`--no-gate` bỏ qua hoàn toàn. Audit là gate; sandbox là sự thực thi —
và hai thứ cố ý không được trộn lẫn, vì một sự từ chối trang bị và một
sự từ chối tồn tại là hai sự kiện khác nhau.

### 64.6. Tuyên bố và bản ghi ledger

SBOM tuyên bố các bộ phận, repro tuyên bố các byte, sign tuyên bố tác
giả — tuyên bố sandbox (schema `hls-sandbox-statement/v1`) tuyên bố TƯ
THẾ: dưới danh sách cho phép syscall nào mà phiên bản package này được
phát hành để chạy. Nó độc lập kiến trúc theo thiết kế — nó ghim CHÍNH
SÁCH (hiệu ứng, chế độ fs, hành động mặc định, baseline, các tên
syscall sắp xếp và hai cái bị ràng buộc), không phải các byte BPF; các
con số là việc của assembler, và assembler được đánh phiên bản cùng
toolchain. `content_sha256` là digest mà `hls-pkg publish` tính (cùng
bước đi sắp xếp, một định nghĩa), byte của lockfile được ghim bên cạnh
nó, và gate phát hành theo đúng gia đình: manifest, audit
fail-closed, lockfile bắt buộc, tuyên bố có phiên bản, MỘT bản ghi
(kind `sandbox`) được xích vào cùng ledger minh bạch mà lock, publish,
SBOM, repro và sign nối thêm vào. `verify-release` là phía bên đối
tác: bản ghi ledger đối chiếu đúng các byte này, byte lockfile,
digest nội dung được suy dẫn lại từ cây HIỆN TẠI, và tư thế được SUY
DẪN LẠI rồi so sánh từng trường — profile được ghim phải vẫn mô tả
package này, nếu không câu trả lời là một sự từ chối nêu tên trường đã
trôi dạt.

### 64.7. Gate

`make sandbox F=...` in profile (`--bpf` thêm phần liệt kê bộ lọc —
bản disassembly chú thích dispatch bằng tên syscall để phần liệt kê
đọc thành chính sách, không phải con số); `sandbox-run` giam một lệnh;
`sandbox-emit` ghi shim; `sandbox-release` / `sandbox-verify-release`
ghim và kiểm tra tư thế; `sandbox-selftest` chạy 37 vector được ghim.
Gate chấp nhận (`make sandbox-acceptance`) gồm chín section, 72 kiểm
tra: định nghĩa duy nhất, assembler, chính sách, suy dẫn, thực thi —
nửa kernel, biên dịch native và thực sự bị giam (ma trận đọc/ghi,
SIGSYS của chế độ kill, dòng loader, dòng static, đầu dò net mà khai
báo của nó nói dối còn kernel của nó thì không), shim, tuyên bố và
ledger, các demo với parity từng byte giữa trình thông dịch và
native, và các công cụ. Các section thực thi cần Linux seccomp và một
trình biên dịch C, và nói rõ khi host không có cả hai; trên máy này
chúng chạy thật.

## 65. Capability token — `Cap[Net]` như một giá trị

Cho đến Stage 111, thẩm quyền duy nhất mà một hiệu ứng có là chữ `uses
Net` trên một signature — một khẳng định tĩnh được kiểm tra với bất động
điểm đồ thị gọi hàm, vô hình với cấp giá trị. Stage 111 cho hiệu ứng
một giá trị FIRST-CLASS: `Cap[E]`, một capability token mà cặp ngoặc
của nó nêu tên một trong chín hiệu ứng (`IO, Fs, Clock, Args, Exit,
Net, Rand, Proc, Conc` — cùng bộ từ vựng mà `uses`, audit và sandbox
nói). Một token là một giá trị bình thường: nó có thể được ràng buộc,
truyền đi, trả về, và lưu trong một trường struct, và nó mờ đục —
không trường, không in ra (các sink kiểu `str` từ chối nó theo kiểu),
không so sánh bằng; `cap_effect_name(c) -> str` đọc lại danh tính
tĩnh của nó, trên cả hai front-end, từng byte một.

### 65.1. Đúc token — thẩm quyền đến từ đâu

Token được đúc bởi `cap_take("Net") -> Cap[Net]`. Tham số phải là một
string literal nêu tên một hiệu ứng (capability là tĩnh; kiểu của
token mang hiệu ứng), và bên gọi phải sẵn giữ thẩm quyền: `main` —
điểm vào của tiến trình, vốn giữ mọi hiệu ứng một cách ambient — hoặc
một hàm tự khai báo `uses E`. Ở bất cứ đâu khác bộ kiểm tra từ chối:
*cap_take('Net') may only be called from 'main' or a function
declaring 'uses Net' (capabilities originate at the process entry or
an explicit grant)*. Không có literal, không constructor, và không có
wrapper tổng quát kiểu `taint_mark` nào có thể giả mạo một token; một
capability chỉ tồn tại ở nơi bộ kiểm tra đã chứng kiến nó ra đời.

### 65.2. Luật grant — signature mang thẩm quyền

Thân một hàm được CẤP một hiệu ứng đúng khi một trong các điều sau
đúng: (1) hàm là `main`; (2) nó khai báo một tham số trực tiếp kiểu
`Cap[E]` — dạng gia đình `Cap[IO]` ban trọn họ hosted `{IO, Fs,
Clock, Args, Exit}`, phản chiếu tấm phủ `uses IO` lúc parse, trong
khi bốn hiệu ứng độc lập ban chính chúng; (3) thân nó đã gọi
`cap_take("E")`. Lúc thực thi, bất động điểm không bị đụng tới — yêu
cầu vẫn truyền lan qua mọi cạnh, nên `computed_effects` của
`hls-audit` và suy dẫn sandbox Stage-110 giữ nguyên tính trung thực —
và phép kiểm tra theo hàm trở thành `missing = computed − declared −
grants`. Hai hệ quả mà các bài kiểm ghim: bên gọi một hàm dùng
capability vẫn thấy yêu cầu (thẩm quyền không rò theo bắc cầu — nó
phải tường minh tại mọi signature nó băng qua), và một capability được
lưu SÂU HƠN (một trường struct, một phần tử list) chỉ là đường ống:
nó đi đây đó, nhưng không ban điều gì — thân hành động qua nó phải
đồng thời nhận nó như một tham số trực tiếp, điều này giữ nguyên phát
biểu audit chính xác rằng một signature nêu tên toàn bộ thẩm quyền mà
thân của nó có thể thi hành.

### 65.3. Chỉ-move, không nhân bản, không thẩm quyền trong code pure

Nhân bản một token đồng nghĩa với đúc ra thẩm quyền, nên `clone()` từ
chối nó — và từ chối mọi composite chứa một token (một struct có
trường `Cap`, một `list[Cap[Net]]`), cùng đệ quy nhận-biết-struct bảo
vệ handle join của Task: *capabilities, and composites containing
them cannot be cloned*. Token là Send (thẩm quyền có thể băng qua một
`spawn`, mới được đúc tại chỗ gọi và được cấp qua tham số của worker).
Một hàm `pure` không giữ thẩm quyền: tham số Cap bị từ chối ngay tại
signature, và `cap_take` không thể kích hoạt bên trong một hàm như
vậy — nên quy tắc tập-tính-được-rỗng của hợp đồng pure không đổi.
Trong các crate `#![no_std]` và `#![freestanding]` toàn bộ cơ chế
không khả dụng — một image freestanding không có OS phía sau, nên
không có thẩm quyền để giữ — với các thông điệp riêng cho kiểu, cho
phép đúc, và cho mệnh đề `uses` mà nó lẽ ra thay thế.

### 65.4. Runtime và các gate

Biểu diễn C là một vô hướng cỡ con trỏ: `hl_cap_t` là chuỗi tĩnh tên
hiệu ứng mà token mang — không cấp phát, không refcount, không dọn
khi thoát khối, `hl_cap_name` bọc nó thành một `hl_str` cho
`cap_effect_name`. Khi được đóng hộp vào container, một capability
hành xử như một primitive đóng hộp (một-chủ, được giải phóng, không
bao giờ nhả). Trình thông dịch đúc một wrapper `{"cap": True,
"effect": name}`; các gate differential đòi đầu ra giống nhau từng
byte. Gate chấp nhận Stage 111 (`make cap-acceptance`, bảy section,
34 kiểm tra) bao phủ ma trận parse (chín hiệu ứng, các từ chối, lệnh
cấm che khuất), các quy tắc đúc, luật grant (kể cả hai lỗ bắc cầu và
trường-struct), tính mờ đục, các chế độ crate, differential trình
thông-dịch/native cho năm chương trình `feat_stage111` và demo dưới
cả hai chế độ `-O`, và section Capability token của `--audit` — đúng
từng chữ trên cả hai front-end.


## 66. Chế độ soft-real-time — cấp phát bị giới hạn cho mỗi chu kỳ

Stage 125 đã kiểm chứng rằng bộ nhớ thường trú của một workload ổn
định không tăng theo khối lượng công việc được thực hiện. Stage 126
thêm kỷ luật mà một workload soft-real-time đòi hỏi tiếp theo: một
NGÂN SÁCH theo từng chu kỳ. Chế độ này giới hạn lưu lượng cấp phát của
mọi chu kỳ — SỐ LƯỢNG lần cấp phát, SỐ BYTE cấp phát, và (tuỳ chọn)
thời gian đồng hồ tường — và chu kỳ đầu tiên khép lại vượt ngân sách
của mình chết ngay trong tiến trình qua đường panic Stage 81 với thông
điệp chuẩn, trước khi vụ vượt mức kịp trở thành một đuôi độ trễ. Như
Stage 82, nó đổ bộ thành ba nửa đồng thuận: một thư viện mô hình
thuần-HLS (`core/rt.hls`), một đấu nối runtime trong backend C hosted,
và một bộ xác minh (`tools/hls-rt.hls`, biên dịch thành bin/hls-rt, +
instrument ledger `tools/rt_parts/hlrt_budget_wrap.c`) chứng nhận —
hoặc từ chối chứng nhận — một lượt chạy trọn vẹn.

Quy ước là quy ước đã được thiết lập — đặt tên cộng dữ liệu, không sửa
gì bộ kiểm tra hay codegen. Một workload là một chương trình bình
thường; một CHU KỲ là cái mà workload nói là một chu kỳ: nó in một
dòng marker cho mỗi chu kỳ ổn định,

    __HLRT_CYCLE__ <i>

với `i` tăng nghiêm ngặt từ 0, ở CUỐI mỗi chu kỳ. Tiền tố là một người
anh em có chủ đích của marker hls-rss (`__HLRSS_CYCLE__`, Stage 125)
với stem dành riêng của riêng nó, nên một workload có thể phục vụ cả
hai bộ xác minh mà không instrument nào đọc sai bản ghi của instrument
kia; cùng kỷ luật tiền-tố-dành-riêng được áp dụng (một dòng bản ghi
phải parse chính xác, một stem lạc lối là một lỗi giao thức ầm ĩ, đầu
ra bình thường vẫn sống — một workload được phép nói).

### 66.1. Đấu nối runtime — nơi enforcement hiện diện

Runtime C hosted trang bị chế độ trong `main` (`hl_srt_init`, trước
mọi code người dùng) và nhận diện marker tại nơi chúng SINH RA: một
phép so sánh tiền tố mười-lăm-byte bên trong `hl_println`. Việc trang
bị đòi instrument hls-rt được liên kết — các điểm vào của instrument
(`hlrt_cycle_mark` / `hlrt_cycle_allocs` / `hlrt_cycle_bytes`) được
ĐỊNH NGHĨA yếu trong runtime phát ra và bị ghi đè mạnh khi instrument
được liên kết (các *tham chiếu* yếu sẽ là một lỗi liên kết Mach-O;
các fallback giữ liên kết `cc prog.c -lm -pthread` thuần xanh trên mọi
nền tảng), và sự hiện diện được báo qua cùng một cách đánh đổi:
`hlrt_cycle_hooked` là 0 trong fallback và 1 trong instrument, nên
`hl_srt_init` thấy instrument trước khi nó đụng vào môi trường — và
ít nhất một trục ngân sách hoặc công tắc báo cáo:

| Biến môi trường | Ý nghĩa |
|---------|---------|
| `HLRT_BUDGET_ALLOCS=N` | số cấp phát heap tối đa cho mỗi chu kỳ (0/vắng mặt = không kiểm tra) |
| `HLRT_BUDGET_BYTES=B` | số byte cấp phát tối đa cho mỗi chu kỳ (0/vắng mặt = không kiểm tra) |
| `HLRT_BUDGET_NANOS=T` | số nano-giây đồng hồ tường tối đa cho mỗi chu kỳ (0/vắng mặt = không kiểm tra) |
| `HLRT_WARMUP=K` | K chu kỳ đầu tiên được đo nhưng không bị thực thi |
| `HLRT_REPORT=1` | instrument in ledger theo chu kỳ của nó lúc thoát |

Tại mỗi dấu, runtime cuộn instrument (chu kỳ vừa khép được chụp
snapshot vào ledger TRƯỚC KHI bất cứ gì kịp chết), đóng dấu đồng hồ
đơn điệu riêng của nó cho trục thời gian, và — khi một ngân sách được
đặt và chu kỳ đã qua warmup — kiểm tra chu kỳ đã khép theo thứ tự trục
chuẩn (allocs, bytes, nanos). Vi phạm đầu tiên chết qua `hl_die`, nên
một `#[panic_handler]` quan sát một cú hụt soft-real-time như mọi lỗi
khác, với thông điệp mà `rt_violation_message` của `core.rt` kết xuất:

    soft real-time violation: cycle 7 made 1200 allocations (budget 1000)
    soft real-time violation: cycle 7 allocated 9500 bytes (budget 8192)
    soft real-time violation: cycle 7 took 1500000 ns (deadline 1000000 ns)

Một chương trình được build không có instrument thì trả về từ
`hl_srt_init` trước MỘT getenv — chế độ tốn một phép thử cờ cho mỗi
tiến trình, và phép so sánh mười-lăm-byte cho mỗi println không bao
giờ được chạm tới. Một bản phát `--no-libc` hoặc `#![freestanding]`
không mang gì của chế độ cả ("không khả dụng" trung thực của prelude
no-libc, dành cho một tính năng chỉ-hosted): hàm, các hook, phần quét
và lời gọi main-line đều bị bỏ đi cùng nhau.

### 66.2. Instrument — một ledger, không bao giờ là thẩm phán

Instrument là một interposer lúc liên kết theo khuôn Stage 125
(`-Wl,--wrap=malloc/calloc/realloc/free`), và phân công lao động
chính là hợp đồng của nó: nó đếm mọi lần cấp phát vào chu kỳ ĐANG MỞ,
và khi gặp `hlrt_cycle_mark(idx)` nó chụp snapshot chu kỳ vừa khép vào
ledger và mở chu kỳ kế tiếp. Nó không đọc các biến ngân sách, nó
không thực thi, nó không thể kết thúc chương trình — điều chính xác
làm cho các lượt chạy chỉ-đo trung thực. Bảng con trỏ theo dõi ánh xạ
(ptr -> size) — được guard bởi mutex, lớn lên động thông qua trực tiếp
`__real_malloc`, các bài học Stage 125 được kế thừa trọn vẹn (chỉ các
free của những con trỏ mà chính interposer đã cấp phát mới được đếm;
bộ nhớ riêng của bảng vô hình với các bộ đếm; báo cáo sống sót qua
đường panic exit(101) nhờ atexit). Realloc được phân loại — tăng trưởng
tại chỗ cộng DELTA vào số byte của chu kỳ, một lần dời chỗ là
remove+insert — nên trục BYTE đo mức xin luỹ kế của cửa sổ, không phải
kích thước cuối của nó. Báo cáo thoát là một khối có rào trên stderr:

    HLRT_REPORT_BEGIN
    HLRT_CYCLE=<i> ALLOCS=<n> BYTES=<b> LIVE=<lb> FREES=<f> NANOS=<ns>
    ...
    HLRT_TAIL ALLOCS=<n> BYTES=<b>
    HLRT_TOTAL ALLOCS=<n> BYTES=<b> FREES=<f>
    HLRT_LIVE_EXIT=<n>
    HLRT_OVERFLOW=<0|1>
    HLRT_REPORT_END

Cái rào ngăn stderr của một chương trình ba hoa tiêm bản ghi vào, và
bộ xác minh suy dẫn lại các tổng số từ các dòng theo chu kỳ trước khi
tin bất kỳ phần nào trong đó: một báo cáo mà phần tóm tắt bất đồng với
chính ledger của nó bị từ chối toàn bộ.

### 66.3. Bề mặt `core.rt`

| Mục | Vai trò |
|------|------|
| `struct RtBudget { max_allocs, max_bytes, max_nanos }` | trần cho mỗi chu kỳ; 0 = không kiểm tra; `rt_budget_new` từ chối giá trị âm và ngân sách toàn-không (không gì bị giới hạn = không phải một chế độ) |
| `struct RtCycle { index, allocs, bytes, live_bytes, nanos }` | một chu kỳ được đo — dòng ledger mà instrument của runtime sinh ra |
| `enum RtVerdict { Within, OverAllocs, OverBytes, OverTime }` | quyết định thực thi ở dạng dữ liệu, với `rt_verdict_name` / `rt_verdict_code` (0..3, thứ tự khai báo) |
| `rt_cycle_classify` | thứ tự trục chuẩn (allocs, bytes, nanos); trục không được kiểm tra không bao giờ ràng buộc; đúng TẠI trần là Within |
| `rt_cycle_overrun` | mức vượt tính theo đơn vị của trục ĐƯỢC GỌI TÊN (0 khi nằm trong mức) |
| `rt_violation_message` | các chuỗi chuẩn — mô hình, `hl_die` của runtime và bộ xác minh trích cùng một hình dạng |
| `rt_cycle_enforce` | nguyên thuỷ gây panic: nằm trong mức thì trả về, vượt mức thì panic qua đường Stage 81 với thông điệp chuẩn |
| `rt_utilisation_pct` | phần trăm nguyên của trục ràng buộc, không kẹp (trên 100 được báo, không bị giấu); từ chối ngân sách toàn-bỏ-qua |
| `rt_cycle_live_growth` | chỉ dấu rò rỉ cấp ledger: một hằng số DƯƠNG mỗi chu kỳ là hình vật-còn-giữ mà Stage 125 chứng nhận từ bên ngoài; bằng không là free-chính-xác nhìn từ bên trong |
| `rt_window_max/min/median/jitter` | các con số của người lập kế hoạch trên một `list[RtCycle]` (median nguyên: lẻ lấy phần tử giữa, chẵn lấy sàn trung bình của cặp) |
| `rt_window_over_count` / `rt_window_classify` / `rt_window_worst_cycle` | phán quyết của cửa sổ: trục tệ nhất mà một chu kỳ nào đó giành được, theo thứ tự chuẩn; chu kỳ WITNESS mà một lời từ chối nêu tên |

Mô-đun không import gì (không `uses`, không import std, không extern) —
import được từ các crate `#![no_std]` và `#![freestanding]` một cách y
hệt, như `core.stack` — và phép số của nó chạy trên cùng int64 có
kiểm tra mà mọi chương trình Halis nhận được: một ngân sách hay ledger
tràn thì panic thay vì vòng lại.

### 66.4. Bộ xác minh — `hls-rt`

`bin/hls-rt [--budget-allocs N] [--budget-bytes B]
[--budget-ms MS] [--warmup K] [--min-cycles N] [--no-enforce]
[--json PATH] workload.hls [args...]` biên dịch workload native
(bin/hlc + gcc -O2, đúng công thức mà mọi gate dùng) với instrument
được liên kết, chạy nó một lần dưới kế hoạch (ngân sách đặt trong môi
trường trừ khi `--no-enforce` giữ chúng ngoài), và phán xét:

- **hai chân.** Thực thi trong tiến trình (cái chết của chính chương
  trình: exit 101 với dòng chuẩn trên stderr) và phán quyết ledger
  (mọi chu kỳ đo được nằm trong kế hoạch, bị phán xét theo cùng thứ tự
  trục). Một mình chân nào cũng đủ từ chối; chứng nhận cần cả hai —
  thực thi được trang bị VÀ ledger sạch. `--no-enforce` chạy cùng con
  canary đó đến hết và vẫn từ chối chỉ từ ledger.
- **các gate trung thực.** Một chương trình không marker là RT
  INCONCLUSIVE (một cận được tuyên bố trên không chu kỳ quan sát được
  nào là một tin đồn); ít hơn `--min-cycles` (mặc định 3) chu kỳ đo
  được là INCONCLUSIVE; một đuôi thoát cấp phát nhiều hơn chu kỳ đo lớn
  nhất là INCONCLUSIVE ("các marker không phủ khối lượng công việc");
  một tràn bảng, một bản nhái giao thức, một marker méo mó hay không
  tiến, một hết giờ và một panic không-phải-vi-phạm là các lời từ chối
  với lý do được nêu tên. Không bao giờ có một lần qua âm thầm.
- **báo cáo.** Kế hoạch, ledger theo chu kỳ, thống kê cửa sổ
  (max/median theo từng trục, p95 thời gian và jitter — một workload có
  median thấp hơn deadline nhiều nhưng jitter vượt qua nó thì KHÔNG
  phải real-time, và median một mình sẽ giấu điều đó), dòng độ phủ,
  và cặp phán quyết (`RT BOUNDED` / `RT REFUSED` / `RT INCONCLUSIVE`).
  `--json` mang cấu hình, ledger đầy đủ và thống kê. Exit 0 chứng
  nhận, 1 là không-chứng-nhận, 2 là cách dùng.

Chỉ native, có chủ đích (runtime có ngân sách là runtime mà trình
biên dịch PHÁT RA; các cấp phát của trình thông dịch là của Python —
quy tắc Stage 125, được kế thừa), và `--wrap` của GNU-ld được dò theo
từng lượt chạy và từ chối trung thực (exit 2) ở nơi không được hỗ trợ.

### 66.5. Các bài kiểm chứng minh điều gì

`tests/ok/feat_stage126_rt.hls` chạy 62 khẳng định được đánh số trên
trình thông dịch VÀ như một binary native, giống nhau từng byte:
tên/mã, kiểm tra ngân sách, thứ tự classify và quy tắc
trục-không-kiểm-tra, các mức vượt, ba thông điệp chuẩn từng byte một,
enforce-trong-mức, mức sử dụng (trục ràng buộc, không kẹp, tại-trần),
chỉ dấu rò rỉ, và phân tích cửa sổ trên một ledger mô phỏng kể cả chu
kỳ witness. `tests/ok/panic_stage126_rt.hls` chết 101 trên cả hai
backend với cùng dòng chuẩn (mô hình và runtime không thể bất đồng về
hình dạng của một vi phạm). Các workload trong `tests/rt_libs/` phủ
các hành vi sống: `steady_rt` (dòng ledger hằng số — max allocs ==
median allocs, live_bytes phẳng), `over_allocs_rt` / `over_bytes_rt` /
`deadline_rt` (con canary của từng trục, chết trong tiến trình trên
trục riêng của mình), `warmup_rt` (đúng một chu kỳ đầu béo: bị từ chối
khi không warmup, được chứng nhận với `--warmup 1`), `no_cycles_rt`
và `late_work_rt` (hai INCONCLUSIVE trung thực). `make rt-acceptance`
(8 section, hơn 80 kiểm tra) lái CLI thật, harness C riêng của
instrument dưới đúng công thức `--wrap`, đấu nối emitted-C (hosted
mang nó, `--no-libc` và freestanding thì không, một binary không
instrument bỏ qua marker của chính mình), ma trận thực thi, các gate
trung thực, báo cáo và các thống kê tính-tay của nó, differential và
vệ sinh corpus.

---

## 67. Bộ lập lịch deterministic

Mô hình task của Stage 16 không có race dữ liệu: không có giá trị
mutable nào hiển thị cho hai thread cùng một lúc, mọi lượt băng qua là
một chuyển giao hoặc một channel. Điều nó chưa bao giờ chạm tới là SỰ
XEN KẼ — task nào chạy lúc nào là việc của OS, nên thứ tự đầu ra của
một chương trình song song là một đồng xu mà bộ lập lịch tung, và một
bài kiểm quan sát nó thì flaky theo đúng cấu trúc. Stage 127 biến sự
xen kẽ thành một tính chất cấp ngôn ngữ, kiểm tra được: một tuỳ chọn
thay thế lập lịch preemptive bằng một vòng luân phiên deterministic,
để đầu ra và sự xen kẽ của một chương trình song song giống hệt trên
mọi lượt chạy.

### 67.1. Trang bị

Chế độ thuộc về môi trường — một biến, không cờ biên dịch, không thay
đổi ngữ nghĩa của bộ kiểm tra hay codegen:

| Nơi | Trang bị | Trace |
|---|---|---|
| binary native | `HL_DET_SCHED=1` (không rỗng) | `HL_DET_TRACE=1` |
| trình thông dịch Stage-0 | `boot.py --det` hoặc cùng biến môi trường | cùng biến môi trường |
| `hltest` | `--det` (trang bị biến môi trường cho pool) | cùng biến môi trường |
| `hls-det` (bộ xác minh) | trang bị cả hai, luôn luôn | trang bị cả hai, luôn luôn |

Cùng một binary native chạy theo cả hai cách, và đó là điều làm cho
chế độ thành một TUỲ CHỌN KIỂM TRA thay vì một chế độ build. Một
chương trình không trang bị trả giá một phép thử cờ toàn cục cho mỗi
thao tác giao tiếp; một bản phát `--no-libc` hoặc freestanding không
mang gì của chế độ (các trường mờ đục + các macro stub mở rộng đúng
thành các câu lệnh mà runtime preemptive vẫn luôn dùng — từng byte
như hành vi cũ). Chỉ hosted-libc, như mọi chế độ hướng-theo-môi-trường trước nó.

### 67.2. Vòng luân phiên

Tối đa MỘT thread chạy code người dùng tại mỗi khoảnh khắc — người
giữ gậy. Hàng đợi sẵn sàng là FIFO; một task giữ gậy đúng một đoạn
của một điểm lập lịch (thao tác cộng phần code người dùng cho tới
thao tác kế tiếp của nó), rồi tự xếp lại vào đuôi hàng và đỗ cho đến
khi tới lượt vòng lại.

**Các điểm lập lịch.** Các thao tác giao tiếp là các điểm nhả:
`spawn`, `send`, `try_send`, `recv`, `recv_or`, `select`, `join`,
`finish`. Các thao tác yên tĩnh (`chan_new`, `chan.len()`,
`clone()`/release của channel) không bao giờ đụng vào vòng luân
phiên — chúng chạy bên trong đoạn của chủ sở hữu (trình tự hoá nghiêm
ngặt làm cho chúng an toàn) và không thể ảnh hưởng tiến độ của task
khác.

**Thứ tự đánh thức.** Khi một thao tác thoả mãn các bên chờ đang đỗ —
một send làm các receiver chạy được, một dequeue giải phóng dung lượng
bounded cho một sender đang đỗ, một `finish` nhả các bên chờ join —
các nút được đánh thức gia nhập hàng đợi sẵn sàng theo đúng thứ tự đỗ
của chúng và TRƯỚC KHI người đánh thức tự xếp lại mình: bên được đánh
thức chạy trước người đánh thức.

**Thứ tự con.** Nút của một task được spawn được đưa vào hàng bởi
chính BÊN SPAWNER, trước khi spawner tự xếp lại mình: lượt đầu của con
đến trước lượt kế tiếp của cha, bất kể OS làm gì với thread bên dưới
(thứ tự luân phiên do văn bản chương trình cố định, không phải do thời
điểm khởi động thread).

**Nghỉ hưu.** Một task đã kết thúc rời vòng luân phiên vĩnh viễn (nó
không tự xếp lại) và nhả các bên chờ join của mình. Các task async và
các worker stream (không có handle join) nghỉ hưu tại cuối trampoline
của chúng mà không cần thao tác `finish`.

**Đỗ.** Một thao tác chặn đỗ trong danh sách chờ của thứ mà nó chờ:
một `recv` trong danh sách receiver của channel, một `send`
bounded-đầy trong danh sách sender của channel, một `join` trong danh
sách joiner của task, một `select` trong danh sách receiver của MỌI
channel được liệt kê (cú đánh thức khử trùng lặp qua cờ đã-xếp-hàng;
một ô cũ trên một channel chưa được nuôi bị bỏ qua như đã chết và được
rửa trôi bởi cú đánh thức kế tiếp của channel đó). Một sender đang đỗ
mà thức dậy thấy ô đã bị chiếm thì đỗ lại — bên thua trong cuộc đua
được luân phiên, không bị bỏ rơi.

### 67.3. Deadlock

Khi một task rời vòng luân phiên mà hàng đợi sẵn sàng RỖNG, mọi thread
còn lại đều đỗ trên một channel hoặc một join; chủ sở hữu rời đi chạy
lượt quét det:

- một thông điệp treo với một receiver đang đỗ, hoặc dung lượng
  bounded còn tự do với một sender đang đỗ, là một **cú đánh thức bị
  lỡ** — một lỗi của bộ lập lịch, chết ầm ĩ như `det scheduler bug:
  missed wake (...)`, không bao giờ được tô hồng thành một deadlock;
- nếu không, bất kỳ bên chờ nào còn sống nghĩa là phán quyết chuẩn
  Stage 16 — `deadlock: all tasks are blocked on channel operations
  (no possible progress)`, exit 101 — CÙNG thông điệp mà lượt quét
  preemptive đưa ra;
- không còn bên chờ nào là chương trình đơn thuần kết thúc (thread
  chạy được cuối cùng thoát mà chẳng còn gì đỗ).

### 67.4. Trace

`HL_DET_TRACE=1` ghi một dòng cho mỗi điểm lập lịch ra stderr, tại
khoảnh khắc lượt của thao tác bắt đầu:

    __HLDET_STEP__ <seq> t<task> <op>[ <detail>]

- `seq` dày đặc từ 0;
- `t<task>`: id của task theo thứ tự spawn, main = `t0`, spawn đầu
  tiên là `t1`;
- `<op>` là một trong `spawn send try_send recv recv_or select join
  finish`;
- `<detail>`: `t<n>` cho `spawn` (con) và `join` (đích),
  `ch<n>[,ch<m>...]` cho `select` (thứ tự liệt kê), `ch<n>` cho các
  thao tác channel, vắng mặt với `finish`;
- id của channel theo thứ tự tạo (`ch0`..), được đúc tại
  `chan_new`/`chan_new_bounded`.

Kỷ luật tiền-tố-dành-riêng (Stage 119/124/125/126): một dòng stderr
bắt đầu bằng `__HLDET_STEP__ ` phải parse chính xác và tiếp nối dãy số
dày đặc; một dòng chỉ cần chứa `__HLDET_` — trên bất kỳ luồng nào —
là lỗi giao thức. Chương trình nói chuyện trên stderr không sao; nó
được giữ ra ngoài mọi phép so sánh. Trình thông dịch và runtime native
phát ra trace giống nhau từng byte cho cùng một chương trình —
Section 2 của acceptance khẳng định trace của ba fixture từng dòng
một đối với các suy dẫn chính sách TÍNH-TAY, trên cả hai backend.

### 67.5. `hls-det` — bộ xác minh

`tools/hls-det.hls` (bản song sinh native, `bin/hls-det`) chứng nhận
thay vì tin tưởng:

1. chân NATIVE — công thức nhà (bin/hlc + gcc -O2 -lm -pthread),
   `--runs` lần (mặc định 5) dưới chế độ với trace bật; stdout, trace
   và exit phải giống nhau từng byte qua các lượt chạy. Một panic
   deterministic vẫn được chứng nhận (mã exit được nêu tên: "sự xen kẽ
   được chứng nhận, chứ không phải sức khoẻ").
2. chân PARITY — `boot.py --det` trên cùng workload đó; trình thông
   dịch phải thống nhất về stdout, trace và exit. `--no-parity` bỏ
   qua và nói rõ điều đó; một chân bị bỏ qua không bao giờ được tính
   là qua.

Các gate trung thực: một workload đọc đồng hồ là KHÔNG DETERMINISTIC
(exit 1 — phép so sánh là thật); một dòng step giả mạo là một lỗi giao
thức ầm ĩ; `--observe-preemptive` báo cáo những gì các lượt chạy
không trang bị đã làm như một QUAN SÁT, không bao giờ là một chứng nhận
(sự ổn định preemptive qua N lượt chạy là bằng chứng, không phải chứng
minh — chính sự bất đối xứng đó là lý do tồn tại của chế độ). `--json`
mang cấu hình, digest theo từng lượt chạy, chân parity và thống kê (số
bước, số task, histogram thao tác). Exit 0 chứng nhận, 1 là
không-chứng-nhận với lý do được nêu tên, 2 là cách dùng (`--runs < 2`
bị từ chối: một tuyên bố về tính deterministic cần ít nhất hai lượt
chạy).

### 67.6. Ranh giới

Chế độ bao phủ MÔ HÌNH TASK — spawn/chan/select/join cùng các worker
async và stream xây trên chúng. Nó không lập lịch biểu: đồng hồ tường
hay bất kỳ đầu vào ngoài nào khác (một chương trình đọc đồng hồ vẫn
nondeterministic dù nó được lập lịch thế nào — `hls-det` từ chối nó);
các runtime riêng của backend LLVM/wasm (backend C là bản tham chiếu);
và một bản build `--no-libc` hoặc freestanding không mang gì của nó.
Một thao tác channel từ một thread mà bộ lập lịch không hề biết sẽ
chết ầm ĩ (lời từ chối phòng vệ — hôm nay không thể tới từ code người
dùng, vì mọi thread hướng đến người dùng đều là một task) thay vì để
một sự xen kẽ không-lập-lịch vô hiệu hoá âm thầm chứng nhận.

### 67.7. Các bài kiểm chứng minh điều gì

`tests/ok/feat_stage127_det.hls` là deterministic THEO THIẾT KẾ VÀ
THEO VÒNG LUÂN PHIÊN — cùng đầu ra dưới preemptive lẫn det, cùng
trace ở mọi lượt chạy det, cả hai backend. `tests/ok/panic_stage127_det.hls`
ghim phán quyết deadlock: exit 101, thông điệp chuẩn, cả hai bộ lập
lịch, cả hai backend, cả hai chế độ. `tests/det_libs/` mang các
witness: `rotation` / `park_wake` / `bounded_wake` (các trace
tính-tay — hàng đợi FIFO, bên-được-đánh-thức trước bên-đánh-thức,
đỗ-lại bounded), `select_rotation` (đỗ đa-kênh và khử trùng lặp
ô-cũ), `fairness_poll` (câu trả lời luân phiên chính xác của vòng
recv_or — sự công bằng mà một bộ lập lịch hợp tác phải chứng minh),
`deadlock`, fixture trung thực `nondet_source` (bị từ chối), bản đồ
giả giao thức `lookalike` (bị từ chối), và `rotation_test` (witness
của hltest, xanh cả khi trang bị lẫn không trang bị). `make
det-acceptance` (8 section, 90 kiểm tra) lái CLI thật, cả hai runtime
thật và validator riêng của bộ xác minh: các lời từ chối, các trace
chính sách tính-tay trên cả hai backend, đấu nối emitted-C (hosted
mang vùng đó và lời gọi trang bị; `--no-libc` mang các stub và không
mang gì của chế độ; parity không-trang-bị giữ nguyên), ma trận chứng
nhận, ma trận công bằng, deadlock và parity panic, các gate trung
thực, và differential + vệ sinh corpus (stdout, trace và exit giống
hệt nhau qua các backend cho toàn bộ bộ fixture).

## 68. Suite tương thích ngược

Các Stage 1–127 đã phát hành 170 release, mỗi release mang một corpus
chấp nhận trong `tests/ok/` xanh vào đúng ngày nó được cắt. Câu hỏi
của Stage 128 là câu hỏi mà mọi ngôn ngữ đang lớn cuối cùng phải trả
lời trung thực: một chương trình đã biên dịch và chạy xanh trên release
vN thì có còn biên dịch và chạy xanh HÔM NAY không? Câu trả lời được
đo, chứ không được tin. `tools/hls-compat.py` phát lại corpus ok của
mọi phiên bản trước với toolchain hiện tại, diff mọi thất bại với một
ledger trôi dạt được phê duyệt, và — ở chân mạnh nhất — chạy trình
thông dịch riêng của từng release được lấy mẫu cạnh trình thông dịch
của hôm nay để xác minh rằng các tuyên bố của ledger về lịch sử là
những phát biểu đúng, chứ không phải những lời bào chữa của hôm nay.

### 68.1. Bản điều tra

Các tag release có dạng `v<major>.<minor>[.<patch>][-suffix]`, được
sắp theo phiên bản (9 < 10 < 100, không bao giờ theo bảng chữ cái);
các tag không-phải-release được đếm và nêu tên, không bao giờ bị bỏ
rơi âm thầm. Corpus `tests/ok` của mỗi release được chiết xuất bằng
`git archive` — không checkout worktree, không cây bẩn — và mọi
fixture `.hls` cấp đỉnh (quy ước suite_01; `modules/` giữ các anh em
được import, không phải entry) chạy qua trình thông dịch Stage-0 của
hôm nay với stdin từ `/dev/null` và môi trường sạch (không biến chế độ
`HL_*` nào rò vào một lượt chạy compat). Import `std.`/`core.` phân
giải về repo HIỆN TẠI (stdlib hôm nay — chính là tuyên bố compat);
import tương đối phân giải bên trong cây lịch sử được chiết xuất, nên
một fixture chạy cùng các anh em mà nó được phát hành cùng.

Corpus được đánh địa chỉ theo nội dung: một fixture không hề đổi giữa
hai release là MỘT chương trình, được kiểm chứng một lần. Danh tính
của nó là hash nội dung riêng của nó cộng thêm, khi nó có import tương
đối, hash của bao đóng import (các đường dẫn bao đóng được lấy tương
đối với cây chiết xuất, nên tên thư mục tạm không thể rò vào danh
tính; một import thoát khỏi cây thì rơi về manifest toàn-cây). 170
release sụp 24.591 cá-thể-file xuống 326 chương trình duy nhất — mức
khử trùng lặp 75 lần — và toàn bộ lịch sử được phát lại trong dưới
hai phút, điều làm cho suite chạy được sau mỗi commit. Thanh chuẩn là
quy ước riêng của suite từ v0.1.0: exit 0, hoặc exit 101 cho các
fixture panic-dự-kiến. Còn lại là thất bại, được nêu tên kèm dòng lỗi
đầu tiên của nó.

### 68.2. Lưới phán quyết

| phán quyết | ý nghĩa |
|---|---|
| COMPATIBLE | exit 0 trên trình thông dịch hôm nay |
| COMPATIBLE-PANIC | exit 101 — màu xanh của quy ước panic-dự-kiến |
| WAIVED | một thất bại được ledger nêu tên (một break được phê duyệt) |
| REGRESSION | một thất bại ledger không nêu tên — hồi chuông báo động |
| RECONCILED | một break có trong ledger chạy xanh trở lại — waiver đã cũ |

Một thất bại không được ledger nêu tên chính là hồi quy mà stage này
tồn tại để bắt. Phép diff chạy hai chiều: một chương trình có trong
ledger chạy xanh trở lại là RECONCILED (mục đó phải được tỉa bớt), và
một mục không khớp nội dung lịch sử nào là STALE. Trên một lượt chạy
`--tags` bị giới hạn, các mục ngoài dãy lấy mẫu được báo là NOTE,
không phải thất bại — lượt chạy đầy đủ là chứng nhận, lượt chạy giới
hạn là một đầu dò. `--update-ledger` soạn thảo tập đang thất bại hiện
tại để duyệt lại; công cụ không bao giờ tự viết ledger.

Một điểm mù được ghi nhận thay vì được tô hồng: exit 101 là xanh theo
quy ước, nên một chương trình chạy trọn vẹn tại release của mình mà
HÔM NAY PANIC thì vô hình với bản điều tra. Đó chính là lý do chân
du-hành-thời-gian tồn tại để nhìn thấy (nó đã tìm thấy đúng một ca
như vậy — bản sửa tuân-theo-spec của xxHash64).

### 68.3. Ledger

`tests/compat_ledger.json` là sổ đăng ký trôi-dạt-được-phê-duyệt. Mọi
mục nêu tên MỘT chương trình lịch sử chính xác (tên cơ bản của file +
content sha256-16), thay đổi được phê duyệt chịu trách nhiệm, và
release đã migrate fixture trong cây. Ba loại:

- **break** — chương trình chạy xanh dưới release của nó; toolchain
  hôm nay làm nó thất bại (hoặc panic nó). Năm ca được đăng ký: guard
  duyệt đường-dẫn-import deep-scan-19 (các đoạn `..` trong đường dẫn
  import là một vector local-file-inclusion), quy tắc
  bề-rộng-thanh-ghi inline-asm Stage 83 (tên thanh ghi 32-bit trên
  toán hạng int là một biên dịch sai, đến hai lần), cách kết xuất
  full-word hex64 Stage 85 (16 chữ số, không dấu — các giao thức boot
  mang các giá trị 64-bit đến dưới dạng số âm), và bản sửa
  tuân-theo-spec xxHash64 (các digest cũ sai cho mọi lớp đầu vào, được
  kiểm chứng với libxxhash 0.8.3).
- **resurrect** — chương trình từng ĐỎ dưới release của nó (một lỗi
  toolchain) và chạy xanh hôm nay. Một ca được đăng ký: lỗi
  quoted-dot-key chỉ-ghi của config, cái đỏ bị che bởi quy ước
  101-là-xanh trong mười release.
- **drift** — chương trình vẫn exit 0 trên cả hai toolchain nhưng
  OUTPUT của nó đổi. Ba ca được đăng ký: việc đổi tên dữ liệu
  Hieu-Louis-thành-Halis (hai lần — hai fixture echo
  `examples/data.txt`) và html_escape học được cách thoát dấu gạch
  chéo tiến (vector XSS `</script>`). Một mục drift ghim CẢ HAI digest
  stdout và release cuối cùng vẫn sinh cái cũ — bất kỳ sự trôi dạt
  THÊM nào của cùng chương trình làm hỏng witness.

Các mục break và resurrect có thể mang `old_red_from`: tag mà từ đó
trình thông dịch riêng của chương trình đã cho thấy phán quyết của
thời kỳ trôi dạt. Với một break, đó là khoảng trống migrate — thay đổi
phá vỡ đã đổ bộ nhưng fixture đã migrate chưa kịp được phát hành
(guard import đổ bộ tại v0.51.1; fixture đã migrate được phát hành
tại v0.60.0; chín release mang một mục corpus mà trình thông dịch của
chính nó từ chối). Với một resurrect, đó là chỗ lỗi đổ bộ (xanh trước
nó, đỏ từ nó; trước tag đó waiver không áp dụng và phân loại thống
nhất thông thường tiếp quản).

### 68.4. Witness du hành thời gian

Với mỗi tag được lấy mẫu, TOÀN BỘ cây tại tag đó được chiết xuất và
trình thông dịch CỦA CHÍNH tag chạy corpus của chính nó — thế giới
của nó, stdlib của nó, cái mà vN thực sự phát hành và kiểm tra. Bên
cạnh đó, trình thông dịch hôm nay chạy cùng các chương trình đó trong
bố cục bản điều tra (stdlib hôm nay); lượt chạy bản điều tra đúng cho
ngữ cảnh import của tag đó được tái sử dụng, nên các chương trình phụ
thuộc ngữ cảnh được so sánh tương-đồng. Mã exit và stdout phải thống
nhất từng byte, với đúng các ngoại lệ được phê duyệt mà ledger nêu tên
— và sự chứng kiến chạy CẢ HAI chiều:

- một break được xác minh là thực sự đã chạy xanh (exit 0) tại release
  của nó, và thực sự không chạy xanh hôm nay;
- một resurrect được xác minh là thực sự đỏ tại release của nó, và
  thực sự chạy xanh hôm nay;
- một drift được xác minh là mang đúng hai digest stdout mà mục ghim,
  trên các release mà mục nói nó trôi dạt;
- một cửa sổ `old_red_from` được xác minh theo cả hai chiều: xanh trước
  tag, đỏ-hoặc-thất-bại từ tag đó.

Một chương trình thất bại dưới trình thông dịch của chính release là
OLD-BUG, được báo cáo trung thực và loại khỏi phép so sánh (quy ước
101-là-xanh của suite riêng nó có thể đã che nó vào thời đó). Một sự
hồi sinh không-tên — một chương trình đỏ-lúc-release mà hôm nay chạy
xanh — là một vấn đề phải nhận, không phải một lần qua: sự thay đổi
hành vi phải được nêu tên trong ledger hoặc được điều tra. Một phân kỳ
không-tên là hồi chuông báo động. Mẫu mặc định là hai đầu hồi (release
cũ nhất và mới nhất — động, để mẫu giữ nguyên tính trung thực khi
lịch sử lớn lên) cộng một tag cho mỗi họ
trôi-dạt-được-phê-duyệt, nên lịch sử của mọi waiver được chứng kiến
mỗi lượt chạy; `--time-travel all` quét mọi release.

Lượt quét toàn-lịch-sử đã được chạy một lần để dựng ledger: cả 170 tag
release, 24.591 cá thể corpus — 24.329 thống nhất, 224
break-witness, 10 resurrection-witness, 28 drift-witness, mọi cá thể
đều được giải trình, không có phân kỳ nào không giải thích được,
không có hồi sinh nào không tên, không có lỗi cũ nào.

Các lượt chạy lịch sử nghiêm ngặt tuần tự, có chủ đích. Corpus chứa
các fixture buộc-cổng (một cổng nghe cố định) và các bắt tay
nhạy-thời-gian (một client thử lại trong ~500ms trong khi một thread
server đua để nghe); hai trình thông dịch cùng đua một cổng, hay cùng
một fixture bị làm chậm quá ngân sách bắt tay bởi tranh chấp CPU, sẽ
biến một corpus xanh thành một panic giả. Một bộ xác minh không được
có một chế độ có thể xuyên tạc lịch sử.

### 68.5. Nhánh native

`--native` biên dịch mọi chương trình có chân trình thông dịch xanh
bằng công thức nhà (bin/hlc + gcc -O2 -lm -pthread; công thức
freestanding cho các crate `#![freestanding]`) và chạy nó: native
(exit, stdout) phải bằng trình thông dịch (exit, stdout) từng byte
một. Kỷ luật của suite differential được mở rộng qua thời gian — một
chương trình cũ vẫn phải cho cùng kết quả trên CẢ HAI backend của
hôm nay.

### 68.6. Các bài kiểm chứng minh điều gì

`tests/ok/feat_stage128_compat.hls` là con canary của chính suite —
lưới phán quyết, luật ledger hai-chiều, luật khử-trùng-lặp-theo-nội
dung và luật du-hành dưới dạng các kiểm tra khả-thực-thi trong phần
lõi ổn định cũ nhất; nó vào corpus tại release này và được kỳ vọng
xanh mãi về sau. `examples/compat_demo.hls` chạy cùng phép số trên một
lịch sử đồ chơi gồm ba release. `make compat-acceptance` (8 section)
lái CLI thật, lịch sử git thật và ledger thật: quy ước và ma trận từ
chối của nó (một ledger thiếu, hỏng hay lệch schema là exit 2), bản
điều tra và các luật khoá, kỷ luật ledger (mọi sha được kiểm chéo với
git object mà nó nêu tên), sự chứng nhận (toàn bộ bản điều tra phát
lại xanh), hồi chuông hồi quy (một probe commit được tag vào lịch sử
thật bị bắt kèm dòng lỗi được trích dẫn rồi được dọn sạch; mọi hướng
trôi dạt của ledger đều làm hỏng phán quyết), witness du hành (ma
trận thống nhất tính-tay trên sáu release lấy mẫu), differential
native trên các chương trình lịch sử, và vệ sinh corpus. Gate có thể
chạy theo mảnh (`--sections 1,2` hoặc `HLS_COMPAT_GATE_SECTIONS`) cho
các timeout bước CI — một lượt chạy tập con nói rõ nó đã chạy những
section nào, không bao giờ bỏ qua âm thầm.

Các giới hạn trung thực của suite: một chương trình từng panic dưới
CẢ HAI release của nó lẫn hôm nay (một màu đỏ dai dẳng mà quy ước
101-là-xanh che ở cả hai thời đại) thống nhất theo quy ước và không
bị gắn cờ; witness lấy mẫu mặc định thay vì quét (lượt quét là một
kiểm toán một-lần mà đầu ra là ledger, chạy lại được tuỳ ý với
`--time-travel all`); và tuyên bố tương thích của bản điều tra là về
ngôn ngữ và stdlib hướng trình-thông-dịch — các snapshot lịch sử
không được đem so sánh, vì đầu ra có thể trôi dạt vì các lý do được
phê duyệt, vốn chính xác là điều ledger drift tồn tại để nêu tên.


## 69. Công cụ migration

Ledger của Stage 128 cho bạn biết cái gì đã đổi và tại sao nó được
phê duyệt; phần nguồn mà một thay đổi được phê duyệt để lại phía sau
vẫn phải được cập nhật. Stage 129 khép vòng đó:
`tools/hls-migrate.hls` (build thành `bin/hls-migrate`, `hls
migrate`) là một engine codemod mà các quy tắc của nó được suy dẫn từ
các thay đổi phá vỡ có thật, có tài liệu của dự án — cùng các sự kiện
mà ledger Stage 128 ghi lại — mỗi quy tắc mang release đã đưa nó vào
(`since`). Nơi ledger là hồ sơ của trôi dạt, `hls migrate` là sự tu
sửa.

### 69.1. Các quy tắc

Sáu quy tắc, cũ nhất trước, mỗi quy tắc là nửa cơ học của một thay đổi
lịch sử:

| quy tắc | since | nó làm gì |
|---|---|---|
| `html-escape-slash` | v0.8.0-alpha | một golden literal được so với một lời gọi `html_escape(<literal>)` trực tiếp thì được kết xuất lại thành đầu ra chính xác của hôm nay (dấu gạch chéo tiến được thoát thành `&#x2F;` từ đó trở đi); literal đầu vào không bao giờ bị đụng vào |
| `rename-project` | v0.20.0-alpha | mọi "Hieu Louis"/"Hieu-Louis" trở thành "Halis", trong string lẫn comment |
| `import-guard` | v0.51.1-alpha | một đường dẫn import tuyệt đối được viết lại thành dạng tương-đối-với-file (AUTO); một đoạn `..` được báo MANUAL và không bao giờ được viết lại |
| `xxh64-spec` | v0.82.0-alpha | một kỳ vọng digest được ghim trên một literal đầu vào được tính lại với XXH64 đúng-spec mà chính công cụ mang (năm vector libxxhash-0.8.3) và chỉ được viết lại khi nó bất đồng |
| `asm-width` | v0.102.0-alpha | mọi cách đánh vần GPR 8/16/32-bit bên trong một constraint asm! trở thành tên 64-bit đầy đủ của nó (kể cả toán hạng bool — Stage 83 mang một bool qua một biến thanh ghi int64; các bộ sửa đổi bề rộng template không bị đụng) |
| `hex64-word` | v0.103.0-alpha | một string literal được so với `hex64(...)` được parse lại từ dạng chữ-số-tối-thiểu và dạng `-0x` âm, rồi được kết xuất lại thành từ 16-chữ-số không-dấu đầy đủ |

Trường hợp `..` xứng đáng với mức nhấn mạnh nó nhận được: guard
deep-scan-19 tồn tại vì một import `..` là một vector
local-file-inclusion cho bất kỳ dịch vụ nào biên dịch HLS không tin
cậy. Một codemod âm thầm viết lại nó sẽ đổi cái mà chương trình NẠP —
điều duy nhất mà một migration không bao giờ được làm — nên quy tắc
báo nó MANUAL kèm lý do, và cách sửa (di chuyển mô-đun xuống dưới bên
import, import theo hướng xuống) vẫn là một quyết định của con người.

### 69.2. Bước đi và gate

Một file được migrate bằng cách bước nó qua lịch sử: các quy tắc chạy
theo thứ tự cũ-nhất-trước, mỗi quy tắc nhìn thấy đầu ra của quy tắc
trước, nên một file băng qua mọi ranh giới release theo đúng thứ tự —
hành trình mà cây của tác giả nó từng đi, được nén lại thành một
lượt. Mọi quy tắc đơn lẻ đều idempotent (một digest tính lại, một từ
được kết xuất lại và một string được đổi tên đều là điểm cố định),
nên pipeline idempotent: `--apply` hai lần để lượt thứ hai kết thúc
với đúng các phát hiện MANUAL mà nó khởi đầu và không có sửa đổi mới
nào.

`--from` nêu tên phương ngữ mà nguồn đang viết (một tag release; mặc
định v0.1.0-alpha), `--to` là đích (mặc định: phiên bản của công cụ).
Một quy tắc chỉ kích hoạt khi `since > --from` — code viết tại hoặc
sau một thay đổi phá vỡ đã tuân theo nó sẵn rồi. Cụm từ lộ trình là
một lệnh thật: `hls migrate v0.34.0-alpha --to v1.0` trên một cây
thời-v0.34 kích hoạt đúng bốn quy tắc hậu-v0.34 và chặn hai phương
ngữ tiền-v0.34. Ranh giới trung thực theo cả hai chiều: một phương
ngữ v0.110 là CLEAN trên toàn bộ giường migration, và một quy tắc bị
chặn TẠI release của chính nó (`--from v0.103.0-alpha` không kích
hoạt lại hex64-word — code viết tại release phá vỡ đã mang nó sẵn).

### 69.3. Các quy tắc trung thực

Một kế hoạch không bao giờ đụng vào file. `--apply` ghi một `.bak`
cạnh mọi file nó viết lại — backup ĐẦU TIÊN thắng, nên bản gốc cũ nhất
không bao giờ mất — và báo cáo mọi sửa đổi với độ chính xác file:dòng
và lý do được trích dẫn. `--verify` chạy bộ kiểm tra (`boot.py
--check`) trên mọi file mà công cụ đã viết lại và thất bại ầm ĩ tại
lỗi đầu tiên, nêu tên file và dòng đầu của bộ kiểm tra — nhưng BỎ QUA
các file vẫn còn mang phát hiện MANUAL chưa được giải quyết, được nêu
đích danh: công cụ từ chối chứng nhận một file mà nó biết vẫn đang
hỏng vì một lý do nó không thể sửa. Một golden mà bộ giải mã string
không đọc được là một lời khuyên MANUAL, không bao giờ là một lần
viết lại: bộ giải mã hiện thực đúng bốn escape của lexer (`\n`, `\t`,
`\\`, `\"`) và từ chối mọi thứ khác thay vì đoán. Mã exit: 0 = CLEAN
hoặc APPLIED, 1 = có phát hiện hay thất bại xác minh, 2 = cách dùng.

### 69.4. Giường migration và các bài kiểm chứng minh điều gì

`tests/migrate_tree/` là một cây thời-v0.34 mang mọi mẫu
tiền-migration: một import tuyệt đối, hai string tiền-đổi-tên, một
golden html tiền-gạch-chéo, một golden hex64 chữ-số-tối-thiểu, một
digest ghim tiền-spec, bốn helper asm! phủ mọi họ GPR hẹp (tên 32-bit,
một dạng port 16-bit, một dạng low 8-bit, một clobber hẹp, một tên
32-bit trên toán hạng bool), và một file `legacy/` mà import `..` của
nó là ca MANUAL. Trước migration bộ kiểm tra từ chối nó ở đúng ba
chỗ; sau migration các chương trình app và digest chạy xanh trên CẢ
HAI backend và crate kernel kiểm tra sạch.

`tests/ok/feat_stage129_migrate.hls` ghim phép số của codemod dưới
dạng các kiểm tra khả-thực-thi: luật chặn-phiên-bản (sáu
since-version có thật, sự chia 4/2 AUTO/GATED mà cụm lộ trình tạo
ra), lưới phán quyết migration (CLEAN, AUTO, MANUAL, GATED), luật từ
hex64 dạng `mig_hex64` (phép kết xuất tham chiếu, đúng
nibble-trên-nibble theo định nghĩa core.section), năm pin digest
XXH64, golden html với dấu gạch chéo đã thoát, và bảng quyết định của
guard import. `make migrate-acceptance` (8 section) là gate: quy ước
và các lời từ chối, sổ đăng ký và các luật đơn vị, kế hoạch trên
giường (giống nhau từng byte sau đó — một kế hoạch không bao giờ đụng
file), bước đi với verify và backup, chặn phiên bản (cụm nguyên văn,
các ranh giới CLEAN, --only/--skip), idempotence và các gate trung
thực (điểm cố định, backup-đầu-tiên-thắng, các unified diff, golden
không-giải-mã-được), gate verify (các thất bại được nêu tên, các skip
MANUAL được nêu tên), và vệ sinh corpus. Gate có thể chạy theo mảnh
(`--sections` hoặc `HLS_MIGRATE_GATE_SECTIONS`) cho các timeout bước
CI — một lượt chạy tập con nói rõ nó đã chạy những section nào, không
bao giờ bỏ qua âm thầm.

## 70. Cơ chế deprecation

Một API không thể về hưu thì không thể đóng băng. Stage 130 thêm cơ
chế deprecation của ngôn ngữ — `#[deprecated]` và
`#[deprecated("why")]` trên một khai báo hàm — để chặng chạy về việc
đóng băng API v1.0 có cách đánh dấu các bề mặt sẽ không sống sót qua
nó, và người dùng các bề mặt đó nhận một cảnh báo đọc được bởi máy
tại đúng các chỗ gọi sẽ bị vỡ.

### 70.1. Attribute

Attribute nhận hai dạng: trần (`#[deprecated]`, không thông điệp) và
dạng thông điệp (`#[deprecated("use fast_path(v) — the old form
double-counts zero")]`). Thông điệp phải là một STRING LITERAL: thông
báo được đọc vào lúc parse, trước khi bất kỳ giá trị nào kịp tồn tại —
cùng lập luận mà tên `#[section]` đưa ra. Một hàm mang đúng một thông
báo; hai danh sách sẽ bất đồng về lý do, và thông báo là hợp đồng mà
linter trích dẫn. Khai báo extern từ chối attribute (khai báo C là
hợp đồng, không phải của chúng ta để deprecate), và ngữ pháp
let-binding từ chối nó theo tên (một let binding không có chỗ gọi nào
để canh). Các escape của thông điệp được giải mã bằng đúng bốn quy
tắc escape của lexer — linter trích dẫn đúng điều nguồn đã nói.

### 70.2. Thuần metadata, trên cả hai front-end

Cả hai trình biên dịch parse attribute và cả hai coi nó là metadata
thuần: C được phát ra không mang gì cho nó, và một hàm deprecated chạy
đúng như mọi hàm khác trên trình thông dịch lẫn native. Deprecation
là tài liệu, không phải hành vi — một lời gọi tới hàm deprecated
không phải là lỗi, và đó chính là điều làm cho cơ chế dùng được giữa
chừng migration. Parser boot và parser self-hosted mang cùng các dạng
và cùng các lời từ chối; suite differential chạy cùng ba fixture từ
chối (một thông điệp không-literal, một thông báo trùng, một vị trí
let-binding) qua cả hai và khớp các thông điệp lõi. Điểm cố định
self-compile giữ nguyên: trình biên dịch self-hosted tự biên dịch với
code attribute ở trong chỗ.

### 70.3. L013 — deprecated-call

Linter là hồi chuông báo. Quy tắc L013 của `hllint` cảnh báo tại mọi
chỗ gọi tới được một hàm deprecated, trích dẫn thông điệp (dạng trần
nói "no deprecation message given" thay vì bịa ra một cái). Sổ đăng
ký trải trên toàn bộ crate đã gộp — một deprecation trong một mô-đun
được import chính xác là ca mà quy tắc tồn tại cho — trong khi các chỗ
gọi đến từ chính các hàm của file entry: một cảnh báo nêu tên file
đang được lint, không bao giờ nêu tên mô-đun của nó. Ba quy tắc trung
thực:

- một chỗ gọi BÊN TRONG một hàm deprecated giữ im lặng — bên gọi cũng
  deprecated, và giàn giáo của một migration không được chết đuối
  trong các cảnh báo của chính nó;
- một tên METHOD chỉ cảnh báo khi không tồn tại phương thức nào
  không-deprecated cùng tên ngắn ở bất cứ đâu trong crate — hai
  struct có thể cùng định nghĩa `scale`, và thiếu phân tích
  kiểu-receiver thì ca mơ hồ giữ im lặng thay vì nói dối; ca rõ ràng
  cảnh báo với định danh `method`;
- một hàm được truyền làm đích spawn / stream-combinator cảnh báo
  qua cùng kênh mà L002 dùng, nên một worker deprecated không thể
  trốn sau `spawn(fn)`.

Quy tắc không sửa được tự động: chọn lời gọi thay thế là một quyết
định thiết kế — thông điệp deprecation nêu ý định, chỗ gọi nêu ngữ
cảnh, và chỉ tác giả có cả hai. `hllint --fix` để một file
deprecated-call giống hệt từng byte. Formatter bảo tồn cả hai dạng
attribute từng byte một.

### 70.4. Các bài kiểm chứng minh điều gì

`tests/ok/feat_stage130_deprecated.hls` (với anh em được import
`tests/ok/modules/depmod.hls`) ghim hợp đồng trong corpus ok: cả hai
dạng, các bản thay thế sống đồng thuận với song sinh deprecated của
chúng, một wrapper deprecated mà thân chính nó giữ im lặng, và một
bản điều tra L013 đúng-năm-cảnh-báo được ghi tài liệu ngay trong
file. Ba fixture từ chối trong `tests/fail/` bị cả hai front-end từ
chối với cùng thông điệp lõi. `examples/deprecated_demo.hls` chạy
demo. `make deprecated-acceptance` (8 section) là gate: quy ước và
các lời từ chối của nó, các luật parse, parity self-hosted (codegen
bằng không, điểm cố định), lint cùng-file, lint chéo-mô-đun, các gate
trung thực, differential (fixture giống hệt từng byte qua các
backend), và vệ sinh corpus. Gate có thể chạy theo mảnh (`--sections`
hoặc `HLS_DEPRECATED_GATE_SECTIONS`) cho các timeout bước CI — một
lượt chạy tập con nói rõ nó đã chạy những section nào, không bao giờ
bỏ qua âm thầm.

## 71. Chính sách nhánh LTS — chỉ backport sau v1.0

Sau v1.0 dự án duy trì các nhánh release LTS. Một nhánh LTS chấp nhận
bất cứ gì đổ lên nó không phải là một nhánh LTS — nó là main với cái
tên dài hơn. `tools/hls-lts.hls` (biên dịch thành bin/hls-lts) biến
chính sách thành một hợp đồng khả-thực-thi với ba luật, mỗi luật được
thực thi tại điểm một thay đổi sẽ vào nhánh: **backport-only**,
**patch-only**, và **fail-closed**.

### 71.1. Khai báo

- `hls-lts init --tag v1.0.0 [--branch release/1.0]` khai báo nhánh.
  Tag cơ sở phải tồn tại trong kho, parse thành semver 2.0.0, và là
  một RELEASE >= 1.0.0: một cơ sở tiền-1.0 bị từ chối (chính sách bắt
  đầu sau v1.0), một cơ sở pre-release bị từ chối (một LTS là một
  release), một cơ sở không-semver bị từ chối.
- Khai báo đổ vào `.hls-lts.json` tại gốc kho: `policy` (hiện là
  `halis-lts-1`), `branch`, `base_tag`, `base_sha` (commit được tag),
  `created`. Một khai báo cho mỗi kho.
- Một nhánh thiếu được tạo TẠI commit cơ sở. Init lại với cùng tag và
  nhánh là một no-op idempotent; một tag hay nhánh khác bị từ chối
  như là quyết định chính sách mới mà nó vốn là — kể cả khi tag cơ sở
  được yêu cầu chẳng tồn tại chút nào.

### 71.2. Bộ phân loại

`hls-lts classify <commit>` nêu tên lớp của một commit kèm các lý do
của nó (`--json` cho máy). Hai cổng, theo thứ tự; cái đầu tiên phân
loại lại thắng:

- **Luật thông điệp.** Tiền tố `word: ` của chủ đề quyết định, trên
  chính bộ từ vựng commit của dự án:
  - BUGFIX: `fix`, `bugfix`, `revert`, `hotfix`, `regression`;
  - FEATURE: `feat`, `feature`, `add`, `stage`, `spec`, `stdlib`,
    `perf`, `opt`, `refactor` (một lần viết lại perf có thể đổi ngữ
    nghĩa; chỉ các sửa chữa chứng minh được mới đủ điều kiện cho một
    LTS);
  - CHORE: `chore`, `release`, `docs`, `doc`, `test`, `tests`, `ci`,
    `meta`;
  - còn lại — không tiền tố, một tiền tố không nhận ra, hay một chủ đề
    `Stage N (...)` không-dấu hai-chấm — là UNKNOWN.
- **Cổng diff.** Một BUGFIX mà diff của nó đưa vào bề mặt API công
  là một FEATURE ngụy trang: một `fn` cấp đỉnh mới trong mô-đun
  `std/` hay `core/` (Halis không có bổ từ truy cập — mọi fn cấp đỉnh
  trong một mô-đun đều import được, nên một fn mới LÀ API mới), một
  file mô-đun mới dưới `std/` hay `core/`, hay một sửa `SPEC.md` (một
  thay đổi spec là một thay đổi ngôn ngữ). Cổng nhận thức được diff:
  một fn được viết lại tại chỗ (cặp -/+ cùng tên) không phải bề mặt
  mới, và một `def` trong `tools/*.py` là chi tiết hiện thực không bao
  giờ kích nó.

Bộ phân loại fail-closed: UNKNOWN là một lớp từ chối. "Tôi không dán
nhãn nó" không bao giờ là một lối lên nhánh.

### 71.3. Luật backport

`hls-lts backport <commit>` cherry-pick một commit lên nhánh đã khai
báo dưới chính sách:

- commit thượng nguồn phải phân loại BUGFIX — các commit FEATURE,
  CHORE và UNKNOWN thượng nguồn bị từ chối THEO LỚP (một chore đổ lên
  nhánh trực tiếp, không qua backport);
- lượt chọn mang trailer provenance đọc-được-bởi-máy
  `Backported-from: <full sha>` được nối thêm vào thông điệp, bên cạnh
  dòng "(cherry picked from commit ...)" `-x` riêng của git;
- `--dry-run` dự đoán kết quả và không đụng vào gì;
- một worktree bẩn (các sửa đổi file-được-theo-dõi) bị từ chối trước
  khi bất cứ gì xảy ra; chính file chính sách là bụi không-theo-dõi
  theo thiết kế và không bao giờ chặn một lượt chọn;
- một lượt chọn xung đột bị từ chối và được dọn sạch (`cherry-pick
  --abort`, rồi `--quit` cho trạng thái sót lại); một lượt chọn trùng
  (đã áp) bị từ chối theo cùng cách;
- mọi lời từ chối để nhánh giống hệt từng byte và trả worktree về
  nhánh mà nó khởi đầu.

### 71.4. Luật tag

`hls-lts tag-patch [--tag vX.Y.Z]` cắt release LTS kế tiếp:

- tag là `vMAJOR.MINOR.PATCH` và không gì khác: chữ `v` dẫn đầu là một
  phần của tên, ba thành phần là các chữ số không-số-không-dẫn-đầu,
  và một hậu tố pre-release hay build là một lời từ chối (một release
  LTS là một release);
- major.minor ở mãi với của cơ sở — một nhánh LTS là patch-only;
  tăng minor và major là tính năng và bị từ chối theo tên;
- chuỗi không kẽ hở: patch đúng +1 trên tag cuối cùng trên nhánh (tag
  cơ sở cho release đầu tiên); một tên ngoài-chuỗi bị từ chối với cái
  tên dự kiến được nêu rõ;
- luật release-rỗng: một release mang ít nhất một commit kể từ tag
  trước đó — một tag trên cùng commit với release cuối là nhiễu, và
  một changelog toàn nhiễu là cách trôi dạt chính sách bắt đầu;
- `--dry-run` dự đoán; các tên `--tag` tường minh được phán xét bởi
  cùng luật như tên tự động.

### 71.5. Kiểm toán

`hls-lts audit [--json]` đi qua mọi commit trên nhánh kể từ cơ sở và
mọi tag tới được từ nó, và nêu tên mọi vi phạm:

- một commit với trailer `Backported-from:` phải nêu tên một commit
  thượng nguồn TỒN TẠI trong kho và phân loại BUGFIX — trailer được
  KIỂM TRA, không được tin (một trailer giả backport một FEATURE là
  một vi phạm; một sha ma là một vi phạm; dòng `-x` của git được chấp
  nhận như một bản ghi provenance tương đương);
- một commit không trailer phải phân loại CHORE — một commit trực tiếp
  lẻ loi (FEATURE) hay một commit chưa phân loại (UNKNOWN) là vi phạm,
  sha và chủ đề được nêu tên;
- một backport mà diff riêng của nó phân giải thành bề mặt API mới là
  một vi phạm (giải quyết xung đột là nơi tính năng lẻn vào);
- luật tag trên chuỗi release của nhánh: cùng major.minor, không hậu
  tố pre-release hay build, +1 không kẽ hở. Một tag tuyên bố một
  release VƯỢT DÒNG LTS (một major hay minor lớn hơn tới được từ
  nhánh) là một vi phạm bất kể nó được cắt từ đâu; lịch sử tiền-1.0 mà
  nhánh tách từ và các tag không-semver nằm ngoài phạm vi chính sách.

Mã exit: 0 ổn, 1 từ chối chính sách (quy tắc được nêu tên), 2 lỗi cách
dùng. `status` in khai báo, chuỗi tag và trạng thái kiểm toán;
`--json` trên `status`, `classify` và `audit` mang cùng các sự kiện,
dành cho máy.

### 71.6. Các bài kiểm chứng minh điều gì

`tests/ok/feat_stage132_lts.hls` ghim thủ tục quyết định trong corpus
ok: bảng phân loại với mặc định fail-closed của nó (một chủ đề
`Stage 131 (...)` chữ-S-hoa hoàn toàn không phải là tiền tố), ngữ pháp
tag (tiền tố v, không số-không-dẫn-đầu, không pre-release, không
build), luật chuỗi +1 không-kẽ-hở (một kẽ và một patch trùng đều phá
nó), luật trailer (một dòng, đúng 40 hex — dài hơn, ngắn hơn hay
không-hex thì không phải provenance), và luật release-rỗng. Gate chấp
nhận `make lts-acceptance` (8 section) lái CLI THẬT trên các kho git
scratch THẬT: quy ước, luật init, bộ phân loại với cổng diff của nó,
luật backport (lượt chọn xanh, dry run, các lời từ chối theo lớp với
nhánh giống-hệt-từng-byte, lượt chọn trùng, worktree bẩn, lượt chọn
xung đột), luật tag, luật kiểm toán (kể cả các ca trailer-giả và
sha-ma), chuyến tàu release (init → backport → v1.0.1 → backport →
v1.0.2 → audit xanh), và vệ sinh corpus (bộ kiểm tra, trình thông
dịch, differential native, fmt-canonical, lint-clean).

## 72. Bộ differential đa triển khai

Ngôn ngữ này phát hành bốn bản triển khai của chính nó — trình
thông dịch Stage-0, backend C self-hosted, backend WebAssembly và bộ
phát LLVM IR — và sự đồng thuận giữa chúng giờ là một dữ kiện được
đo đạc thay vì một giả định. `tools/hls-xdiff.hls` (bản native song
sinh, `bin/hls-xdiff`) chạy CÙNG một chương
trình qua mọi backend và so sánh hành vi quan sát được: các byte
stdout và mã thoát. Ba backend thực thi (interp, native, wasm);
chân llvm là một tham gia viên tĩnh — nó phát IR và xác nhận IR đó
về mặt cấu trúc, và mọi báo cáo gọi nó là "static — validated, not
executed" theo nguyên văn. Một bản triển khai không chạy được
chương trình không hề vắng mặt âm thầm: bản wasm alpha nêu tên
những gì nó từ chối trong tập con của mình và suite báo cáo chúng
như các skip kèm trích dẫn lời từ chối; một backend CỐ gắng mà thất
bại (một module không hợp lệ, một timeout) chưa đồng thuận với điều
gì cả, nên một chân lỗi trần phán quyết — `exact` phải có nghĩa là
mọi backend có thể chạy chương trình đã chạy nó và đã đồng thuận.

### 72.1. Kênh

Các backend có thể render khác nhau một và chỉ một double như nhau:
printf nói "0.750000" và "-nan"; JS Number của lớp keo wasm nói
"0.75" và "NaN". Vì thế oracle so sánh hai bên trên một dạng chuẩn
chung — làm tròn đến sáu chữ số thập phân của kênh printf, biểu diễn
ngắn nhất khứ hồi (round-trip), các dạng số mũ được chuẩn hóa, ±nan
gộp về nan, dấu của số 0 bị bỏ — và ghi phán quyết là `normalized`
thay vì `exact` bất cứ khi nào byte thô khác nhau. Kênh là một giấy
phép hẹp, và suite cưỡng chế các giới hạn của nó ồn ào ngang với
giấy phép: các dạng thập phân ngắn ("1.5"), chuỗi phiên bản ("1.10")
và số nguyên ("9007199254740993") không bao giờ bị viết lại — một
sự khác biệt giữa những thứ đó là có thật. Quy luật nghi ngờ mang
tính cú pháp: sáu chữ số thập phân là chính dạng của printf, ba chữ
số trở lên là một phân số thật, bảy chữ số nguyên trở lên vượt ngưỡng
độ lớn nơi JS viết tắt; mọi thứ khác đi qua nguyên vẹn.

### 72.2. Các lớp dừng

Mã thoát được so sánh chính xác khi các backend đồng thuận; khi
chúng dừng, chúng được so sánh theo LỚP. Trình thông dịch và bản
native panic với 101 và tôn trọng exit(N); bản wasm alpha dồn mọi
panic, abort và exit(N) qua một trap `unreachable` — sự DỪNG được
truyền đi, MÃ thì không (quy ước alpha đã ghi nhận của bộ phát nó:
một sự dừng nhìn thấy được hơn một câu trả lời sai âm thầm). Một
101 đồng nhất kèm trap wasm là `panic-equal`; một mã N hosted đồng
nhất kèm trap là `halt-gap`, gọi tên kèm cặp mã; một sự dừng ở một
bên đối mặt với một lượt chạy sạch ở bên kia là một `divergence` —
cái chuông báo động to nhất mà suite có, vì các bản triển khai bất
đồng về việc liệu chương trình có dừng hay không. stderr được ghi
lại nhưng không bao giờ được so: cách diễn đạt panic thuộc về từng
backend; việc một sự dừng đã xảy ra, và các byte trước nó khớp, mới
là thứ oracle sở hữu.

### 72.3. Ledger

Một divergence mà suite phát hiện là một phát hiện (finding), và
các phát hiện được sở hữu, không bị quét đi. tests/xdiff/ledger.json
gọi tên từng divergence được cấp phép kèm backend thủ phạm, chữ ký
trạng thái từng backend quan sát lúc chẩn đoán, và một bản chẩn đoán
nói rõ cái gì thực sự sai. Phán xét hai chiều: một divergence mà
entry khớp là ĐÃ CẤP PHÉP (lượt chạy giữ xanh và trích chẩn đoán);
một chương trình nằm ledger mà so sánh lại sạch là CŨ (entry phải
được cắt bỏ — tin tốt không được sống lâu hơn nguyên nhân của nó);
một entry mà các trạng thái quan sát được không còn khớp là LỆCH
(divergence đã di chuyển — chẩn đoán lại, không bao giờ tự động
thông qua); một divergence không có entry là chuông báo hồi quy.
`--update-ledger` soạn các entry từ một lượt chạy sống; công cụ
không bao giờ tự viết ledger.

Vòng quét đầu tìm thấy sáu divergence thật, tất cả ở phía wasm: hai
lỗi bộ phát tạo ra module không hợp lệ (lời gọi nested-generic phát
một hằng i64 nơi chữ ký callee nói i32; lowering đệ quy cuối làm
mất giá trị trả về trên stack), str.to_float chưa triển khai nhưng
đã ghi nhận (một `unreachable` trơ trọi), một phép so sánh f64 sai
ở góc 2^63 (một divergence giá trị mà riêng các byte in ra không
bao giờ lộ), và hai kiểm tra soundness thiếu — runtime refinement
guard và kiểm tra biên byte_at không được phát, nên một chương trình
mà trình thông dịch panic trên đó thì chạy tiếp và in ra output mà
các backend kia không bao giờ in. Ledger giữ mỗi thứ trong chúng
ồn ào cho đến khi nó được sửa; chữa lành một thứ là tiếng chuông
CŨ báo bạn cắt entry.

### 72.4. Cổng purity

Một chương trình chỉ so sánh được khi output của nó là hàm của mã
nguồn. Các chế độ crate (#![freestanding], #![no_std], ...) không có
main hosted; các import của time/env/process/net/fs/thread và bạn
bè, cùng các builtin clock/rand/filesystem/network/scheduler, biến
output thành hàm của thế giới. Cổng từ chối theo bảng, nêu tên lý
do cho từng loại trừ, và `--all` nâng nó khi kiểm toán — một chương
trình không thuần khiết khi đó nhận được bất cứ thứ gì các chân của
nó nhận, thường là một lỗi timeout trung thực. `--discover` in bản
điều tra (census) mà không chạy chân nào.

### 72.5. Những gì các test chứng minh

`tests/ok/feat_stage133_xdiff.hls` ghim quy trình quyết định vào
corpus ok: quy luật nghi ngờ kênh và bảng phán quyết cặp (raw-equal
là exact; cùng một double nhưng khác byte đi qua một token kênh là
normalized; mọi thứ khác là divergence — với "1.10" vs "1.1" được
ghim là divergence), bảng lớp dừng (chín dòng, gồm chuông báo
0-vs-trap và lớp panic đồng nhất 101 không trap), bảng phán đoán
ledger gồm cả chuông báo fail-closed khi không có entry, và bảng
từ chối purity với mặc định fail-closed cho các module không rõ.
tests/xdiff/ mang bảy fixture viết cho bảng đó, mỗi verdict một
fixture. Cổng nghiệm thu `make xdiff-acceptance` (8 section, điều
kiện tiên quyết bin/hlc) lái CLI thật trên các backend thật: quy
ước (0/1/2, mọi lời từ chối nêu tên quy luật, luật chân tham chiếu),
17 vector của kênh chạy trong tiến trình, sự khớp byte ba backend
được chứng minh bằng đẳng thức digest thô (và bằng BẤT đẳng thức
digest thô cộng đẳng thức chuẩn hóa cho fixture float — kênh đã
làm việc thật), luật dừng với một trap không nằm ledger rung exit
1, không gian âm của ledger (thiếu entry → hồi quy, entry rởm → CŨ,
trạng thái di chuyển → LỆCH), census purity và sự trung thực của
--all, nhãn của chân llvm, và màn trình diễn corpus theo sau là
lượt --core đầy đủ xanh với mọi lớp phán quyết hiện diện và ba
backend thực thi cùng tham gia.

## 73. Gieo corpus fuzz từ các gói thực tế

Fuzzer Stage 18 tự viết input cho mình: một ngữ pháp viết tay gồm
chỉ những toy `main()` nhỏ. Code thực tế không bao giờ tới được
oracle differential, vì bộ sinh không phát được structs, enums,
matches, lời gọi phương thức hay hàm đa tham số. `tools/hls-fuzzseed.py`
khép lại khoảng trống đó: nó thu hoạch các hàm thật từ corpus thực
tế — các gói mà trình quản lý gói đã tải về (`.hls-pkg-cache/` và
`.hls-pkg-deps/`, đúng theo bố cục `hls-pkg` ghi: `<cache>/<dep-name>/<repo-hash>/...`),
cộng với std/, core/, examples/, tests/ok/ và benchmarks/ của chính
dự án — và hoàn thiện mỗi hàm thành một HARNESS khép kín, đúng kiểu,
tất định. Mỗi hàm con người viết cho một mục đích của con người trở
thành một chương trình fuzz được; mỗi giờ fuzz khởi đầu từ những
hình thái thật.

### 73.1. Harness

Thứ được thu hoạch là các hàm, không phải các file. Mỗi hàm không
extern, không phải phương thức, không phải `main` của một file đã
phân tích là một ứng viên entry. Một entry một mình chưa phải là
chương trình: bộ gieo khép nó bằng hai bao đóng (closure). Bao đóng
CALL kéo vào mọi hàm không extern và phương thức mà thân hàm gọi
truyền tiếp (kể cả hàm dựng biến thể enum — `Shape.Circle(r)` là
một hàm dựng, không phải lời gọi module, vì `Shape` được phân giải
như một kiểu trong file; `xs.get(i)` là lời gọi trên receiver, vì
`xs` là một biến cục bộ — bộ phân loại đọc các tham số của fn, các
let, biến for, gốc phép gán và binding match trước khi nó phán xét
một gốc). Bao đóng TYPE kéo vào mọi struct và enum mà các chữ ký,
các thân hàm, và chính hình dạng của các kiểu ĐÃ ĐƯỢC KHÉP nhắc
đến — một trường struct kiểu `Rgb`, hay một payload biến thể enum
kiểu `Rgb`, lôi `Rgb` theo, vì harness phải có thể ĐỌI tên mọi kiểu
nó dựng. Cả hai bao đóng được cắt từ mã nguồn GỐC bằng một bộ so
khớp ngoặc tôn trọng chuỗi, escape và comment `#`; các dòng thuộc
tính phía trên một định nghĩa bị bỏ (một seed là bộ khung ngữ nghĩa,
không phải bản sao byte), và mỗi phương thức đi trong một khối `impl`
một phương thức được tổng hợp — một phương thức cắt trần sẽ thành
một fn thường, và khối impl chính là thứ làm bộ kiểm tra phân giải
được lời gọi trên receiver.

`main()` được tổng hợp cố định hình dạng mà toàn bộ stage nói: một
`let` giá trị góc cho mỗi tham số (int từ {0, 1, 2, 3, 5, 10, -1,
-2}; chuỗi từ pool literal gồm cả "" và unicode; list từ các pool
hình dạng; một generic T trần được khởi tạo thành int tại lời gọi —
văn bản định nghĩa không bao giờ bị viết lại), RỒI lời gọi, RỒI phép
chiếu kết quả (int/float/bool qua to_str, str trực tiếp, list từng
phần tử, struct trả về từng trường khi mọi trường chiếu được là
nguyên thủy, còn lại là một marker hằng có tên), RỒI `return 0` —
với `uses IO`. Một refinement Stage 98 trên một tham số được thỏa
mãn bằng cách thử các vector góc đầy đủ cho đến khi bộ kiểm tra
chấp nhận (tám lần thử), rồi từ chối bằng cách nêu tên: bộ kiểm tra
là thẩm phán duy nhất về việc pool được phép đút gì cho một predicate.
Tham số struct và enum tùy chỉnh không có literal tổng hợp được và
bị từ chối bằng tên — dựng giá trị là tri thức mà chữ ký không
mang.

### 73.2. Cổng

Một seed chỉ vào corpus khi nó đáng để fuzz và an toàn để so sánh.
PURITY: văn bản harness đi qua bảng từ chối mà suite differential
Stage 133 dùng — các chế độ crate, import hiệu ứng thế giới,
builtin không tất định — cộng các dòng riêng cho seed mà fuzzer cần
(isatty, dò cwd, dò tính năng cpu, các danh tính scheduler, họ đồng
hồ thứ hai mà bảng Stage 133 còn trước kia không có), mỗi dòng được
nêu tên trong lời từ chối; và không bao đóng nào được PHÂN BỐI một
hiệu ứng thế giới — một thế giới được khai báo bị từ chối ồn ào
ngang một thế giới được dùng. TRUNG THỰC BAO ĐÓNG: một thân hàm gọi
một fn extern, một khối `asm!`, hay một hàm đủ điều kiện module bị
loại BẰNG TÊN — extern là FFI, asm không chạy được trên trình thông
dịch, và một lời gọi xuyên module sẽ kéo nguyên module std vào một
harness một file (ranh giới trung thực của Stage 134; nơi tiền tố
của callee trùng với một import của chính file, lời từ chối gọi tên
import đó, nên census skip đọc như một bản đồ của hệ sinh thái).
SMOKE: mỗi ứng viên chạy trên trình thông dịch một lần, trên một
pool thread có giới hạn — ok và panic đều được giữ (một panic là
một quan sát differential chính đáng, khớp lớp-đối-lớp ở phía
native), timeout mặc định bị loại và `--keep-timeouts` nâng việc
loại đó bằng tên — một corpus gieo bằng treo là một corpus phí thời
gian fuzz. DANH TÍNH: digest là SHA-256 trên mã nguồn đã chuẩn hóa
(comment và chuỗi khoảng trắng bị lược, tỉnh-aware, nội dung chuỗi
được giữ) — cùng một hàm tới qua hai đường hạ cánh một lần, với CẢ
HAI nguồn gốc được ghi; digest là hàm, không phải file. NGÂN SÁCH:
một bao đóng vượt `--max-lines` (mặc định 120) là một lời từ chối
gọi tên ngân sách.

### 73.3. Hạng, đột biến, tính tất định

Hạng là một ĐIỀU TRA TÍNH NĂNG (census) tường minh trên seed đã
chuẩn hóa — literal struct, match, generic, lời gọi phương thức,
đệ quy, phép toán list/string, với trọng số tĩnh chọn sao cho một
seed struct-và-match hạng cao hơn một toy chỉ int — ghi lại trên
từng seed trong manifest, nên một hạng luôn kiểm toán được; corpus
được phát theo thứ hạng dưới `--limit`, và pipeline chỉ smoke danh
sách ngắn được cấp thừa (hạng ×3) trước khi cắt. Bộ đột biến biến
một seed ĐÃ CHẤP NHẬN thành `--mutate` mutant qua tám phép từ vựng
— đổi góc int, đổi toán tử, đột biến chuỗi, lật bool, đổi hình
dạng list, bỏ dòng, nhân đôi dòng, và chọn lại góc tham số hiểu-harness
— mỗi phép áp ngoài literal chuỗi và comment (một quét có mặt nạ),
mỗi mutant được phân tích và kiểm tra lại qua pipeline thật trước
khi vào corpus, mỗi lượt bỏ được đếm theo phép của nó. Dòng dõi
mutant (digest cha, tên phép) nằm trong manifest. Các góc lớn của
bộ đột biến (INT64_MIN/MAX, lũy thừa hai, modulus 10^9+7) áp một
mutant mỗi lần, nơi một timeout tốn một mutant bị bỏ, không phải
một corpus chết. Tính tất định là luật: bước đi được sắp, RNG được
gieo hạt (mặc định 134), băm tên là crc32 — không bao giờ dùng
hash được randomize theo tiến trình của Python — và không đồng hồ
thực nào vào manifest trừ khi `--stamp` nói vậy. Cùng một cây luôn
gieo cùng một corpus; một corpus bạn không dựng lại được là một
corpus bạn không kiểm toán được. Pipeline chạy năm pha (parse+close+check,
xếp hạng, smoke theo pool, ghi, chỉ đột biến phần được chấp nhận)
và gieo cây 494-file đầy đủ — 5.868 hàm được cân nhắc, 1.959
harness được bộ kiểm tra xác nhận — thành một corpus 200-seed với
166 mutant sống sót trong khoảng bảy mươi giây.

### 73.4. Tích hợp fuzzer

`hls-fuzz --seed-corpus DIR [--seed-ratio R]` nạp corpus từ đĩa —
mỗi file được kiểm tra lại qua pipeline thật (một corpus cũ hay
sửa tay phải không được đầu độc lượt chạy; số bị loại chở báo cáo,
không bao giờ nuốt) — và rút một tỷ lệ R (mặc định 0.5) chương trình
của nó, áp 0..2 phép đột biến, CÙNG tập phép mà bộ gieo đã dùng:
bộ đột biến được chia sẻ qua một module loader tường minh, một
định nghĩa, không trôi. Các counter báo cáo hai quần thể tách biệt
(`N run (M gen, K seeded)`); mọi luật Stage 18 khác không đổi — so
sánh byte, tối thiểu hóa, xuất corpus. Bộ tối thiểu hóa giờ định vị
vùng của nó BẰNG TÊN: thân của hàm main, giữa dòng mở và `return 0`
cuối cùng, nên phần đầu nguồn gốc và các định nghĩa bao đóng của
một chương trình seeded sống sót nguyên vẹn qua tối thiểu hóa.

### 73.5. Cổng

`make fuzzseed-acceptance` (điều kiện tiên quyết bin/hlc) chạy tám
section trên CLI thật, parser+checker thật, backend native thật,
fuzzer thật, và gói fixture tests/fuzzseed_pkg — một gói thật đúng
theo bố cục hls-pkg ghi, với các module trải trên bề mặt gieo được
(structs+methods, enums+match, đệ quy, tham số list và float) VÀ
bề mặt từ chối có tên (một khai báo Clock, một khai báo Fs, một
import std.str, tham số struct và enum tùy chỉnh, một lỗi phân
tích, một treo chắc chắn, một panic chắc chắn, một cặp song sinh
comment cho luật danh tính). Các section: quy ước (mã thoát 0/1/2,
các lời từ chối usage và thiếu nguồn được nêu tên, --json đọc được
bằng máy, luật stamp, và hai lượt chạy đồng thuận về corpus); luật
thu hoạch (bố cục cache được đi qua đúng như hls-pkg ghi, nhãn nguồn
gốc, lỗi phân tích là một skip có tên kèm nguyên văn của parser);
luật harness (mọi seed phát ra đều được xác minh lại độc lập qua
parse+check, hình dạng được ghim gồm tham-số-trước-lời-gọi, các lời
từ chối tổng hợp được nêu tên); luật purity (lời từ chối khai-báo-
Clock, dòng clock_ms mức văn bản được chứng minh một mình, lời từ
chối khai báo Fs, ranh giới import được nêu tên, dòng isatty sống,
mọi seed được cổng lại qua hàm phán quyết của chính công cụ); luật
danh tính (các hàm của cặp song sinh gộp thành seed đơn mang cả hai
nguồn gốc); luật census (hạng không tăng, bao đóng phương thức chính
xác — harness của scale_x_len mang định nghĩa Vec2 VÀ thân phương
thức scale, và không rò rỉ tham lam nào tới các seed vô hướng);
luật đột biến (mọi mutant sống sót được xác minh lại, dòng dõi hợp
lệ và cha phân giải được, khóa bỏ trong vốn từ vựng của phép,
--keep-timeouts nhận treo với smoke=timeout trong khi lượt mặc định
từ chối nó bằng tên); và phần differential — mọi chương trình
corpus byte-đồng-nhất trên trình thông dịch và native, panic chắc
chắn hạ cánh 101 ở CẢ HAI phía, fuzzer seeded xanh với counter
seeded lớn hơn không ở tỷ lệ 1.0 và di chuyển ở cả hai quần thể ở
0.5, và --minimize trả về một seed sạch không đổi. tests/ok/feat_stage134_fuzzseed.hls
ghim quy trình quyết định trong HLS thuần: danh tính chuẩn hóa+digest
(ba cách giãn cách, một hàm, một seed; một khác một ký tự nội dung
là một seed khác), bảng từ chối purity và luật tập hiệu ứng (một
chữ thế giới là đủ từ chối; dòng không rõ mặc định từ chối), các
cạnh của pool góc là giá trị hợp lệ (INT64_MIN/MAX so sánh, chia đôi,
và tăng trong phạm vi), trọng số chính xác của bảng hạng, và luật
hướng hình dạng harness (một harness có lời gọi trước tham số let
của nó là sai hình dạng).

## 74. Ledger đảm bảo soundness

SECURITY.md phát biểu mô hình bảo mật bằng văn xuôi. Stage 135 biến
mô hình thành thứ KIỂM TOÁN ĐƯỢC: `tools/hls-guarantee.hls` (dựng
thành `bin/hls-guarantee`) mang LEDGER đảm
bảo — mười lăm dòng đọc được bằng máy, mỗi dòng một đảm bảo
soundness mà toolchain đưa ra, mỗi dòng buộc vào cây mà nó được
tuyên bố bằng ba phần sống.

### 74.1. Giải phẫu một dòng

ANCHOR là các cặp (file, pattern) — những điểm cưỡng chế mà đảm bảo
dựa trên, được grepped trong cây lúc verify với số dòng phân giải
được ghi lại. Một anchor không còn phân giải được là HỦY dòng của
nó: công cụ thoát 1 gọi tên đảm bảo, và không báo cáo nào được ghi.
PROBE là các chương trình thật chạy lại qua toolchain thật lúc
verify: một probe từ chối phải bị `boot.py --check` loại với chuỗi
con thông điệp được ghim (exit 1); một probe panic phải dừng trình
thông dịch với exit 101 và dòng panic được ghim. Một probe mà bộ
kiểm tra đột nhiên CHẤP NHẬN là một vi phạm; một file probe biến
mất là một lỗi có tên, không bao giờ là một lượt thông qua âm thầm.
CONTRACT là ánh xạ bounty: một vi phạm của dòng này trông ra sao,
một báo cáo phải chở gì, và cái gì trung thực nằm ngoài phạm vi.

### 74.2. Bảng

Bảy dòng critical mở ledger: G-MEM-01 (một binding bị move hay drop
không dùng được trên mọi đường điều khiển), G-MEM-02 (không có free
thủ công — runtime đếm tham chiếu giải phóng đúng lúc thoát scope),
G-TYPE-01 (kiểu tĩnh, không có chuyển đổi ngầm), G-ARITH-01 (tràn,
chia không và truy cập ngoài biên là các panic được kiểm soát,
không bao giờ là UB), G-EFF-01 (không hiệu ứng thế giới nào chưa
khai báo xuyên qua được đồ thị gọi tĩnh), G-TAINT-01 (một giá trị
tainted không tới được sink nếu không qua sanitizer), G-CONC-01 (giá
trị owned chỉ qua ranh giới task bằng clone hoặc chuyển giao; các
quy tắc Send khép phần còn lại). Sáu dòng high theo sau:
G-MATCH-01 (tính vét cạn của match), G-CAP-01 (capability không
thể bị làm giả, clone hay lấy ra ngoài một grant), G-SBX-01 (dưới
`--sandbox`, các khối extern và chương trình chạm Proc bị từ chối
và các builtin file bị nhốt trong DIR), G-CT-01 (một tuyên bố #[ct]
được xác minh không-nhánh trên các secret được nêu tên), G-FFI-01
(extern đòi hiệu ứng khai báo; taint băng qua ranh giới), G-DET-01
(bootstrap là một điểm cố định). Hai dòng medium khép lại:
G-SPEC-01 (không shadowing, không tên chưa phân giải, không binding
chưa khởi tạo) và G-CORPUS-01 (trình thông dịch và native đồng thuận
byte-cho-byte trên corpus ok, các divergence được cấp phép trong
ledger xdiff). Hai dòng meta đúng là hai dòng không probe — chúng
tự chứng minh qua các suite sở hữu chúng; mọi dòng khác tự chứng
minh trong lượt verify, 30 probe dưới bốn giây.

### 74.3. Báo cáo và luật chống mục nát

`bin/hls-guarantee report --out SOUNDNESS.md` sinh lại tài liệu phạm
vi bug-bounty từ ledger — không bao giờ viết tay, không bao giờ
viết từ một ledger bị vi phạm. Bản render tất định: thứ tự dòng cố
định (dòng critical trước, thứ tự định nghĩa), không đồng hồ thực
trừ khi `--stamp`, tree sha từ `git rev-parse HEAD` và digest sha256
của ledger chuẩn nhúng trong phần đầu, số dòng anchor sống trong
mọi section. Hai lần sinh lại tại một cây là byte-đồng-nhất; một
lần sửa tay là một diff chống digest. Tài liệu mang hợp đồng điều
kiện (gọi tên một dòng ledger, giao một reproducer mà toolchain
CHẤP NHẬN, chứng minh sự vi phạm của dòng tại ranh giới dòng đó
tuyên bố), vốn từ vựng mức độ kèm hạng (critical 0, high 1, medium
2), sổ đăng ký ngoài-phạm-vi-trung-thực bảy mục (taint_unwrap là
quyết định người dùng, extern khai báo sai, độ sâu stack native,
mảnh vụ của bộ chứng minh, side channel dưới mức mã nguồn, thoát
kernel dưới sandbox, các dòng xdiff được cấp phép), kênh báo cáo
được trích sống từ SECURITY.md — chính nó là một file có anchor,
nên kênh không thể lặng lẽ di chuyển — và hợp đồng tái hiện.

### 74.4. Cổng

`make guarantee-acceptance` (điều kiện tiên quyết bin/hlc) chạy tám
section trên CLI thật, bộ kiểm tra thật, trình thông dịch thật và
backend native thật: quy ước (0 verified / 1 vi phạm có tên / 2
usage; lời từ chối nêu tên quy luật); luật ledger (15 dòng, id có
dạng G-<FAM>-NN và duy nhất, các họ và mức độ từ vốn từ đóng, ánh
xạ mức/được ghim dòng-cho-dòng, claim/violation/repro/scope trên
mọi dòng); luật anchor (27 anchor được phân giải với số dòng; một
cây bị xáo trộn mà bộ kiểm tra mất "use of moved value" hủy
G-MEM-01 bằng tên); luật probe (30/30 xanh, thông điệp từ chối và
panic được ghi; file probe bị xóa được nêu tên; một lời từ chối
shadowing bị suy yếu bị bắt bởi thông điệp ghim của nó); luật trôi
(một cây xáo trộn mang cả trôi anchor VÀ trôi probe bị từ chối nêu
tên cả hai dòng; báo cáo từ chối ledger bị vi phạm và không ghi gì);
luật báo cáo (sinh lại byte-đồng-nhất, mọi id trong tài liệu, tree
sha bằng HEAD, --stamp chỉ đổi dòng Generated); luật bounty (kênh
tư vấn và cửa sổ 90 ngày được anchor sống, bảng mức độ, mọi dòng
có hợp đồng, các dòng critical mở bảng); và màn trình diễn corpus
— tests/ok/feat_stage135_guarantee.hls ghim quy trình quyết định
trong HLS thuần (vốn từ mức đóng, ngữ pháp id, luật hủy
fail-closed, luật phán quyết probe, luật tất định bước-đi-sắp-xếp,
luật đếm bảy-dòng-critical), hlfmt-canonical, hllint-clean,
byte-đồng-nhất trên trình thông dịch và native.

Mã thoát: 0 verified, 1 một vi phạm có tên (fail-closed), 2 lỗi
usage. `make guarantee` là lượt tái-chứng-minh nhanh; `make
guarantee-report` sinh lại tài liệu.

## 75. Ledger hiệu năng theo từng commit

Stage 124 dựng dụng cụ đo (`hls-bench`); Stage 136 thêm bộ nhớ.
`hls-perf` là một LEDGER trên các commit: mỗi `record` là một lần
đo của suite theo dõi
(`benchmarks/regression_watch.hls` — năm bench tất định, hình-dáng-
cấp-phát trên các hot shape của trình thông dịch: vòng số học, tăng
trưởng chuỗi, xáo trộn heap-list, phép trộn FNV từng-byte, phân phối
enum match) ghim vào một commit sạch trong ledger chỉ-phụ thêm
(`.hlperf/history.jsonl`, JSONL, một đối tượng khép kín mỗi dòng).
Một record không ghim commit là một đồn đại: công cụ đọc `git
rev-parse HEAD`, từ chối cây làm việc có thay đổi được theo dõi
(`--allow-dirty` để ghi đè, `--commit SHA` cho đường nhập của CI),
và lưu backend, digest suite sha256, kế hoạch đo, vân tay môi
trường và mọi mẫu thô.

### 75.1. Các luật

LUẬT RECORD — ledger chỉ-phụ thêm (một record không bao giờ viết lại
một dòng; các byte trước luôn là một tiền tố byte của các byte sau);
`--from-report` nhập một báo cáo `hls-bench --json` thay vì đo
(đường CI: một máy đo, một máy nộp). LUẬT SÀN — một bench dưới hai
mẫu, ước lượng không dương, hay một median không có mẫu thô của nó
bị từ chối NGAY LÚC RECORD ("một median không mẫu nào chống đỡ không
phải là một phép đo"); một bench THẤT BẠI làm hỏng cả record (một
dashboard dựng trên nửa suite là một lời nói dối); một dòng ledger
hỏng hay không-rõ-kiểu là một lỗi có tên gọi tên dòng, không bao
giờ là một lượt bỏ âm thầm. LUẬT DỤNG CỤ — so sánh chỉ xảy ra trong
cùng backend và cùng digest suite byte-đồng-nhất; thời gian trình
thông dịch và native là hai dụng cụ khác nhau, và một suite đổi
thì được baseline lại, không được so. LUẬT PHÂN LOẠI — đúng của
Stage 124: Welch p < 0.05 cho ý nghĩa, CI seeded-bootstrap của
thay đổi median đối với dải nhiễu (mặc định 5%), các thống kê ĐƯỢC
NHẬP từ chính hls-bench để số của runner và phán quyết của ledger
không thể trôi; vốn từ sáu-lớp là no-change / within-noise /
improved / regressed / new / vanished, và một bench biến mất hỏng
BẰNG TÊN (mất âm thầm một bench sẽ giấu hồi quy). LUẬT CỔNG — một
bench regressed hay vanished chưa cấp phép thoát 1 gọi tên nó; một
SANCTION là một lời biện minh viết kèm tác giả và lý do (một
sanction không lý do bị từ chối; một bench không rõ bị từ chối nêu
tên các bench rõ); các dòng được cấp phép ồn ào nhưng xanh. LUẬT
TẤT ĐỊNH — dashboard là một bản render thuần của byte ledger: bước
đi sắp-xếp, digest ledger sha256 nhúng, sparkline xu hướng từng
bench trên 8 dải với toán số-nguyên làm-tròn-lên (một chuỗi hằng
render dải giữa — một bức tường khối cao-tối-đa sẽ đọc thành một
hồi quy không tồn tại), không đồng hồ thực trừ khi `--stamp` (và
khi đó chỉ dòng Generated), nên hai lần render của một ledger là
byte-đồng-nhất và một dashboard sửa tay là một diff.

### 75.2. Cổng

`make perf` record tại commit hiện tại; `make perf-gate` là chân
CI; `make perf-dashboard` sinh lại PERFORMANCE.md; `make
perf-acceptance` chạy tám section trên CLI thật, runner thật, các
ledger có kiểm soát và không gian âm: quy ước, luật record (đo thật
đầu-cuối, kiểm tra tiền tố chỉ-phụ-thêm, lời từ chối cây-bẩn trên
một bản clone vứt đi), luật sàn, luật phân loại (cặp đồng nhất /
+40% / -40% / có-ý-nghĩa-nhưng-trong-dải), luật cổng (sanction,
baseline, nhập nhằng, dụng cụ, đổi suite, --threshold), luật tất
định (render byte-đồng-nhất, digest, stamp, các dòng sắp), luật
ledger (dòng hỏng, kiểu lạ, thiếu ghim) và màn trình diễn corpus —
tests/ok/feat_stage136_perf.hls ghim quy trình quyết định trong
HLS thuần (bảng chân trị lớp với luật ranh giới, boolean cổng,
luật sanction-bằng-tên, ngữ pháp ghim 40-hex, luật dải xu hướng,
luật đếm 5-bench/5-lệnh/6-lớp), hlfmt-canonical, hllint-clean,
byte-đồng-nhất trên trình thông dịch và native.

Mã thoát: 0 verified, 1 một vi phạm có tên, 2 lỗi usage.



## 76. Ledger RSS theo thời gian

Stage 125 dựng dụng cụ đo (`hls-rss`); Stage 137 thêm lịch sử.
`hls-mem` là một LEDGER trên các commit: mỗi `record` là một lần đo
của suite canary được theo dõi
(`benchmarks/rss_watch/` — bốn workload tất định, hình-dáng-cấp-phát
trên các hình dạng bộ nhớ mà một bản phát hành có thể âm thầm làm
suy thoái: mức sàn tập-cư-trú, bố cục đối-tượng-boxed, xáo trộn
heap push/pop, thang realloc tăng-trưởng-chuỗi) ghim vào một
commit sạch trong ledger chỉ-phụ thêm (`.hlmem/history.jsonl`,
JSONL, một đối tượng khép kín mỗi dòng). Một record không ghim
commit là một đồn đại: công cụ đọc `git rev-parse HEAD`, từ chối
cây làm việc có thay đổi được theo dõi (`--allow-dirty` để ghi
đè, `--commit SHA` cho đường nhập của CI), và lưu digest suite
(trên TÊN VÀ BYTE của workload — một canary đổi tên hay sửa lại
thì baseline lại), kế hoạch đo được ghim, vân tay môi trường (kích
thước trang, chế độ aslr, python, cc, cpus, kernel) và, trên từng
workload, phân phối marker-median qua các lượt chạy `--samples`
của record, RSS cuối, RSS cuối-warmup và các CI độ dốc hls-rss.
`--from-bundle` nhập bundle máy thay vì đo; bundle có thể mang vân
tay môi trường của máy đo, và khi nó mang thì nó thắng — record
mô tả máy đã đo, không phải máy đã nộp.

### 76.1. Các luật

LUẬT ĐO — dụng cụ chạy dưới `setarch -R` bất cứ khi nào nền tảng
cung cấp: ADDR_NO_RANDOMIZE, kế thừa qua exec vào workload đã biên
dịch, ghim bố cục không gian địa chỉ để tập cư trú phản ánh mã,
không phải xúc xắc của loader (vân tay môi trường ghi chế độ). Thước
đo là MEDIAN THEO MARKER — median tập cư trú trên các marker chu
kỳ của pha đo — không phải một maximum lấy mẫu: một max là một xổ
số trên các đột biến thoáng qua (các thread nền chạm các trang
stack rồi rút lui; VmHWM của kernel nhớ chúng mãi mãi), trong khi
median theo marker là mức ổn định mà workload đứng trên. Suite
theo dõi được thiết kế để mức đó CHÍNH LÀ đỉnh: mọi workload giữ
toàn bộ tập làm việc sống tại marker chu kỳ và phá nó sau đó, mỗi
chu kỳ là một mili-giây trở lên việc native (bộ lấy mẫu và bộ đọc
marker phải đều theo kịp), và các thoáng qua tăng trưởng nằm dưới
trạng thái marker. LUẬT SÀN — mỗi lượt chạy của mỗi workload phải
chứng nhận STABLE dưới hls-rss trước khi được vào ledger (một
canary rò rỉ, hay không chứng nhận được, là một bug, không phải
một record: "hãy nộp bug, không nộp record"); một workload dưới hai
mẫu bị từ chối ("một median không mẫu nào chống đỡ không phải là
một phép đo"); một record thiếu kích thước trang bị từ chối — một
record thiếu đơn vị không phải là record; luật giữ cả khi đọc:
một dòng ledger mà workload mang phán quyết không-ổn-định là một
lỗi có tên gọi tên dòng. LUẬT PHÂN LOẠI — luật trang: các mẫu
median-theo-marker là trang nguyên và, với bố cục ghim, phân phối
thường thoái hóa (mọi lượt chạy của cùng một binary hạ trên cùng
các trang — t-test của Welch trả p=1 khi cả hai phương sai bằng
không và sẽ gọi một tăng trưởng tất định ba-mươi-trang là "không
đổi"), nên tính ý nghĩa chính là CI BOOTSTRAP GIEO HẠT tự nó loại
không (một thay đổi có ý nghĩa khi không lần lấy-mẫu-lại nào gộp
được các median), và dải nhiễu bị sàn theo TRANG: `max(--threshold
phần trăm của baseline, --floor trang, mặc định 16)`, vì phần trăm
của một dấu chân nhỏ chỉ là phân số của trang mà RSS nhích theo.
Có ý nghĩa và vượt dải: regressed; vượt dải hướng xuống: improved;
có ý nghĩa nhưng trong dải: within-noise; không ý nghĩa: no-change.
Vốn từ đóng ở sáu lớp với new và vanished hoàn tất, và một
workload biến mất hỏng BẰNG TÊN (mất âm thầm một canary sẽ giấu
chính cái rò rỉ nó canh). LUẬT ĐƠN VỊ — một trang là một đơn vị:
so sánh chỉ xảy ra trong một digest suite byte-đồng-nhất VÀ một
kích thước trang; một baseline đo theo trang 8192-byte là một dụng
cụ khác với một record theo trang 4096-byte, bị từ chối bằng tên,
theo mặc định và theo `--baseline` tường minh. LUẬT CỔNG — một
workload regressed hay vanished chưa cấp phép thoát 1 gọi tên nó;
một SANCTION là một lời biện minh viết kèm tác giả và lý do (một
sanction không lý do bị từ chối; một workload không rõ bị từ chối
nêu tên các workload rõ); các dòng được cấp phép ồn ào nhưng xanh.
LUẬT TẤT ĐỊNH — dashboard là một bản render thuần của byte ledger:
bước đi sắp-xếp, digest ledger sha256 nhúng, sparkline từng
workload trên 8 dải với toán số-nguyên làm-tròn-lên (một chuỗi
hằng render dải giữa), không đồng hồ thực trừ khi `--stamp` (và
khi đó chỉ dòng Generated), nên hai lần render của một ledger là
byte-đồng-nhất và một dashboard sửa tay là một diff.

### 76.2. Dashboard và cổng

`make mem` record tại commit hiện tại; `make mem-gate` là chân CI;
`make mem-dashboard` sinh lại MEMORY.md — bảng phán quyết (RSS
marker cơ sở, hiện tại, thay đổi theo trang và phần trăm, dải, CI,
lớp), xu hướng tập-cư-trú-tại-marker với sparkline qua các commit
được ghi ("RSS theo thời gian" hiểu đen), canh độ dốc (trang trên
1000 chu kỳ đối với ngưỡng rò 0.25 trang/chu kỳ của chính hls-rss
— nửa còn lại của luật sàn, được xu hướng hóa để một lũn nhích
chậm không thể nấp sau một cổng xanh) và sổ sanction. `make
memdash-acceptance` chạy tám section trên CLI thật, dụng cụ thật,
suite theo dõi thật và không gian âm: quy ước, luật record (đo thật
đầu-cuối với mọi workload chứng nhận STABLE, kiểm tra tiền tố
chỉ-phụ-thêm, vòng qua bundle, lời từ chối cây-bẩn trên một bản
clone vứt đi), luật sàn, luật phân loại (cặp đồng nhất /
phương-sai-không +40% / phương-sai-không trong-dải / phương-sai-
không -40% / cặp có-phương-sai — cặp phương-sai-không là toàn bộ ý
nghĩa của luật trang — và cặp đổi-tên), luật cổng (sanction,
baseline, nhập nhằng, chính-nó, đơn vị, đổi suite, --threshold,
--floor), luật tất định (render byte-đồng-nhất, digest, stamp, các
dòng sắp, bảng xu hướng, canh độ dốc, dải giữa của hằng, n/a của
record đầu), luật ledger (dòng hỏng, kiểu lạ, thiếu ghim, thiếu
digest, thiếu kích thước trang, record rò, sanction không lý do)
và màn trình diễn corpus — tests/ok/feat_stage137_mem.hls ghim
quy trình quyết định trong HLS thuần (bảng chân trị lớp với luật
ranh giới, luật ý-nghĩa-CI-loại-không, luật sàn dải, luật trang
phương-sai-không, các luật cổng và sanction-bằng-tên, ngữ pháp ghim
40-hex, luật đơn vị, luật dải xu hướng, luật đếm
4-workload/5-lệnh/6-lớp), hlfmt-canonical, hllint-clean,
byte-đồng-nhất trên trình thông dịch và native.

Mã thoát: 0 verified, 1 một vi phạm có tên (fail-closed), 2 lỗi
usage. Phân tầng: `hls-rss` (Stage 125) đo; `hls-mem` nhớ và phán
— kích thước trang, bộ ước lượng phân vị và median được nhập từ
chính hls-rss, và bề rộng bootstrap là `_BOOTSTRAP_B` (2000) của
hls-bench, cùng bề rộng mọi dashboard trong cây này dùng.



## 77. Ledger thời gian biên dịch

Stage 124 dựng dụng cụ runtime; Stage 136 cho runtime ledger của
nó; Stage 137 cho bộ nhớ ledger riêng; Stage 138 cho thời gian
tường của chính TRÌNH BIÊN DỊCH một ledger — trục mà một bản phát
hành ngôn ngữ có thể suy thoái mà không benchmark chương trình nào
thấy: công cụ chậm đi việc feeding. `hls-ctime` là một LEDGER trên
các commit: mỗi `record` là một lần đo của suite biên dịch được
theo dõi (`benchmarks/ctime_watch/` — năm workload tất định,
hình-dáng-biên-dịch trên các pha front-end mà một bản phát hành có
thể âm thầm làm chậm: luồng token `lex_dense`, cây parse
`parse_deep`, bảng đơn-vị-hóa `check_generic`, đồ thị hiệu ứng
`check_effects`, bộ phát C `gen_data`; suite không-có-import theo
cấu tạo, và digest phủ tên và byte của workload) ghim vào một
commit sạch trong ledger chỉ-phụ thêm (`.hlctime/history.jsonl`,
JSONL, một đối tượng khép kín mỗi

dòng). Một record không ghim commit là một đồn đại: công cụ đọc
`git rev-parse HEAD`, từ chối cây làm việc có thay đổi được theo dõi
(`--allow-dirty` để ghi đè, `--commit SHA` cho đường nhập của CI),
và lưu dụng cụ, digest suite sha256, kế hoạch đo, vân tay môi
trường và mọi thời gian biên dịch thô.

### 77.1. Các luật

LUẬT DỤNG CỤ — dụng cụ là trình biên dịch, và Halis phát hành hai
cái, nên chúng là hai dụng cụ, không bao giờ so: `stage0` (chuỗi
bootstrap: `tools/hlinterp/boot.py` chạy `src/hlc.hls` trên
workload, phát C rồi vứt đi) và `native` (`bin/hlc`, trình biên
dịch self-hosted). Cả hai đo cùng một đại lượng — một lần biên dịch
HLS-to-C đầy đủ, thời gian tường, mili-giây — qua hai máy khác
nhau; cổng từ chối so sánh xuyên qua chúng theo mặc định và theo
`--baseline` tường minh, y như thời gian trình thông dịch và native
là hai dụng cụ khác nhau trong ledger perf. LUẬT GHIM, nhân đôi:
mọi record ghim cả danh tính của trình biên dịch bên cạnh commit —
sha256 trên mã nguồn trình biên dịch (`src/hlc.hls` + mọi
`src/hlc/*.hls`, tên và byte) và sha256 của BINARY trình biên dịch
thực sự được đo (`bin/hlc` cho native, một artifact chưa-track mà
byte của nó record phải tự bảo chứng vì kiểm tra cây-sạch không
thể; `tools/hlinterp/boot.py` cho stage0). LUẬT BINARY-CŨ cắn ngay
lúc record, sàn riêng cho thời gian biên dịch: một record native
mà binary trình biên dịch đã được nộp chống lại một mã nguồn trình
biên dịch KHÁC bị từ chối — cùng byte bin/hlc không thể là bản dựng
của hai mã nguồn trình biên dịch khác nhau, nên binary không được
dựng lại cho commit nó tuyên bố đo ("chạy `make bootstrap`, rồi
record"); một commit chỉ-tài-liệu để nguyên digest mã nguồn, nên
binary đồng nhất của nó là điều được mong đợi, không phải cũ, và
một binary mới dưới một mã nguồn đã đổi là một lần dựng lại, được
nộp. LUẬT RECORD — ledger chỉ-phụ thêm (một record không bao giờ
viết lại một dòng; các byte trước luôn là một tiền tố byte của các
byte sau); `--from-report` nhập một báo cáo máy thay vì đo (đường
CI: một máy đo, một máy nộp — và báo cáo phải tự mang đủ cả ba
digest, vì máy đã đo là máy phân giải được cái nó đo; một báo cáo
mà digest suite không khớp suite cục bộ bị từ chối). LUẬT SÀN cắn
lúc record và khi đọc: một workload dưới hai mẫu bị từ chối ("một
median không mẫu nào chống đỡ không phải là một phép đo"), thời
gian biên dịch không dương bị từ chối, một workload mà biên dịch
thất bại là một lời từ chối có tên ("hãy nộp bug, không nộp record"
— một dashboard dựng trên nửa suite là một lời nói dối), và một
dòng ledger sửa tay thiếu ghim commit hay bất kỳ digest nào trong
ba cái là một lỗi có tên gọi tên dòng, không bao giờ là một lượt
bỏ âm thầm. LUẬT PHÂN LOẠI — đúng của Stage 124: Welch p < 0.05
cho ý nghĩa, CI seeded-bootstrap của thay đổi median đối với dải
nhiễu (mặc định 10%, trung thực về thời gian tường trên máy
chung; `--threshold` dời nó), các thống kê ĐƯỢC NHẬP từ chính
hls-bench để số của runner và phán quyết của mọi ledger không thể
trôi; vốn từ sáu-lớp là no-change / within-noise / improved /
regressed / new / vanished, và một workload biến mất hỏng BẰNG TÊN
(mất âm thầm một workload sẽ giấu chính hồi quy nó canh). LUẬT
CỔNG — một workload regressed hay vanished chưa cấp phép thoát 1
gọi tên nó; một SANCTION là một lời biện minh viết kèm tác giả và
lý do (một sanction không lý do bị từ chối; một workload không
rõ bị từ chối nêu tên các workload rõ); các dòng được cấp phép ồn
ào nhưng xanh. LUẬT TẤT ĐỊNH — dashboard là một bản render thuần
của byte ledger: bước đi sắp-xếp, digest ledger sha256 nhúng, cả
hai digest trình biên dịch ghim ở phần đầu (mã nguồn nào,
binary nào, dụng cụ nào — dấu vết kiểm toán của máy đã đo),
sparkline xu hướng từng workload trên 8 dải với toán số-nguyên
làm-tròn-lên (một chuỗi hằng render dải giữa — một bức tường khối
cao-tối-đa sẽ đọc thành một hồi quy không tồn tại), không đồng hồ
thực trừ khi `--stamp` (và khi đó chỉ dòng Generated), nên hai lần
render của một ledger là byte-đồng-nhất và một dashboard sửa tay
là một diff.

### 77.2. Cổng

`make ctime` record tại commit hiện tại qua chuỗi stage0
(`--instrument native` cho bin/hlc, phải được dựng mới — luật
binary-cũ là người canh); `make ctime-gate` là chân CI; `make
ctime-dashboard` sinh lại COMPILETIME.md; `make ctime-acceptance`
chạy tám section trên CLI thật, cả hai trình biên dịch thật, suite
theo dõi thật và không gian âm: quy ước, luật record (đo thật
đầu-cuối qua CẢ HAI dụng cụ, kiểm tra tiền tố chỉ-phụ-thêm, lời từ
chối không-git, lời từ chối sha-xấu, lời từ chối cây-bẩn trên một
bản clone vứt đi), luật sàn (sàn mẫu, biên dịch thất bại, báo cáo
lạ và thiếu digest, lời từ chối lệch-suite, và bộ ba binary-cũ:
từ chối / chỉ-tài-liệu-như-mong-đợi / mới-được-nộp), luật phân loại
(cặp đồng nhất / +40% / trong-dải / -40% và cặp đổi-tên), luật
cổng (sanction, baseline, nhập nhằng, dụng cụ, đổi suite,
--threshold), luật tất định (render byte-đồng-nhất, digest, stamp,
các dòng sắp, dải giữa của hằng, n/a của record đầu), luật ledger
(dòng hỏng, kiểu lạ, thiếu ghim, thiếu digest, sanction không lý
do) và màn trình diễn corpus — tests/ok/feat_stage138_ctime.hls
ghim quy trình quyết định trong HLS thuần (bảng chân trị lớp với
luật ranh giới, boolean cổng, luật sanction-bằng-tên, ngữ pháp ghim
40-hex và digest 64-hex, luật binary-cũ, luật dụng cụ, luật dải xu
hướng, luật đếm 5-workload/5-lệnh/6-lớp), hlfmt-canonical,
hllint-clean, byte-đồng-nhất trên trình thông dịch và native.

Mã thoát: 0 verified, 1 một vi phạm có tên (cổng hỏng, cây bẩn,
binary trình biên dịch cũ, lệch dụng cụ), 2 lỗi usage. Phân tầng:
`hls-bench` đo chương trình; `hls-perf` nhớ thời gian chương trình;
`hls-mem` nhớ bộ nhớ chương trình; `hls-ctime` nhớ thời gian của
chính trình biên dịch — và Welch test và seeded bootstrap được
nhập từ hls-bench, cùng một luật mọi dashboard trong cây này nói.

## 78. Ledger kích thước binary

Stage 136 cho runtime ledger của nó; Stage 137 cho bộ nhớ ledger
riêng; Stage 138 cho thời gian tường của trình biên dịch một cái;
Stage 139 cho BYTE một ledger — trục mà một bản phát hành ngôn ngữ
suy thoái mà không phép đo thời gian nào thấy: công cụ mập lên để
phát hành, và mọi chương trình nó phát hành mập theo. `hls-size`
là một LEDGER trên các commit: mỗi `record` là một lần đo kích
thước của suite theo dõi (`benchmarks/size_watch/` — năm workload
tất định, hình-dáng-kích-thước: mức sàn runtime `startup_floor`,
bề mặt chuỗi `str_table`, máy móc từng-hàm `fn_grid`, phát struct
theo kiểu `struct_grid`, phân phối match `match_matrix`) ghim vào
một commit sạch trong ledger chỉ-phụ thêm (`.hlsize/history.jsonl`,
JSONL). Một record không ghim commit là một đồn đại, y như mọi
ledger khác trong cây này.

### 78.1. Trục không nhiễu, và năm trục

Kích thước binary là trục KHÔNG NHIỄU: C phát ra là byte-chính-xác
theo bất biến bootstrap (và ledger CHỨNG MINH nó — một record
stage0 và một record native của cùng commit mang trục đồng nhất cho
mọi workload chung, thứ cổng nghiệm thu kiểm tra byte cho byte),
công thức link là `cc -O2 -lm -pthread` cố định của chính
Makefile, và cùng toolchain trên cùng kiến trúc luôn tạo cùng byte.
Vì thế ledger này không giữ mẫu, không chạy thống kê và không nấp
sau dải nhiễu: một byte tăng là một hồi quy mà cổng phải gọi tên.
Luật phân loại là phép so nguyên byte, từng trục — `cur > base`
regressed, `cur == base` giữ, `cur < base` improved — và lớp của
một workload là XẤU NHẤT trong NĂM TRỤC của nó: `c_bytes` (C phát
ra — sự đồ sộ của bộ phát), `bin_bytes` (binary native đã link —
thứ người dùng phát hành), và bảng phân tách `size(1)`
`text_bytes` / `data_bytes` / `bss_bytes` (nơi tăng trưởng thực sự
hạ cánh, ở độ phân giải mà kích thước file không cho). Bất kỳ trục
nào tăng làm workload regressed; một workload chỉ improved khi mọi
trục thu-hoặc-giữ và ít nhất một thu hẳn. Các trục section có thể
hợp lệ bằng không — một chương trình không bss là một chương trình
MỎNG, không phải hỏng — nhưng một lần phát rỗng hay một binary
rỗng là một lời từ chối có tên: một artifact rỗng là một bug,
không phải một kích thước.

### 78.2. Các dụng cụ, và độ đồ sộ của chính trình biên dịch

Dụng cụ là trình biên dịch, hai cái, không bao giờ so: `stage0`
(chuỗi bootstrap — `tools/hlinterp/boot.py` chạy `src/hlc.hls`
trên workload) và `native` (`bin/hlc`, trình biên dịch
self-hosted). Với byte phát ra, hai dụng cụ phải đồng thuận byte
cho byte — bất biến bootstrap là phép chéo của chính ledger này,
chạy trên mọi cặp record mà cổng nghiệm thu nộp. Record native
mang một workload mà record stage0 không thể: `hlc_self`, độ đồ sộ
của CHÍNH trình biên dịch — `c_bytes` của `bin/hlc.c`,
`bin_bytes` và các section của `bin/hlc` — dòng trả lời "công cụ
commmit này mập bao nhiêu". Một record mang dòng `hlc_self` trên
dụng cụ stage0 bị từ chối.

### 78.3. Luật máy, luật binary-cũ, cổng

Mọi record ghim commit (cây sạch hay `--commit` tường minh), danh
tính trình biên dịch hai lần (sha256 của mã nguồn trình biên dịch
và của binary đo qua — luật binary-cũ cắn lúc record y như trong
ledger thời gian biên dịch: cùng byte bin/hlc không thể là bản dựng
của hai mã nguồn trình biên dịch khác nhau; binary đồng nhất của
một commit chỉ-tài-liệu là điều được mong đợi, không phải cũ), VÀ
máy mà byte được tạo trên đó: dòng phiên bản cc, kiến trúc, công
thức link. LUẬT MÁY — kích thước từ hai toolchain là hai ngôn ngữ
khác nhau của cùng một chương trình, và cổng từ chối phiên dịch
giữa chúng; cc, arch hay công thức đổi là từ chối so sánh và nói
khóa nào đã dời. LUẬT CỔNG — record mới nhất được phân loại chống
record trước của cùng dụng cụ và suite byte-đồng-nhất: no-change /
improved / regressed, cộng new và vanished trên hai bên của một
lần đổi tên; một workload regressed hay vanished chưa cấp phép
thoát 1 gọi tên nó; một SANCTION là một lời biện minh viết kèm
tác giả (các dòng được cấp phép ồn ào nhưng xanh); cải thiện luôn
miễn phí. LUẬT TẤT ĐỊNH — dashboard (BINARYSIZE.md) là một bản
render thuần của byte ledger: bước đi sắp-xếp, digest ledger
sha256 nhúng, cả hai digest trình biên dịch và máy ghim ở phần
đầu, sparkline xu hướng bin_bytes từng workload trên 8 dải với
toán số-nguyên làm-tròn-lên (một chuỗi hằng render dải giữa),
không đồng hồ thực trừ khi `--stamp` — hai lần render của một
ledger là byte-đồng-nhất, nên một dashboard sửa tay là một diff.

### 78.4. Các lệnh cổng và chuỗi nghiệm thu

`make size` record tại commit hiện tại qua bin/hlc (dụng cụ mặc
định; `--instrument stage0` cho chuỗi bootstrap); `make size-gate`
là chân CI; `make size-dashboard` sinh lại BINARYSIZE.md; `make
size-acceptance` chạy tám section trên CLI thật, cả hai dụng cụ
thật, suite theo dõi thật và không gian âm: quy ước, luật record
(các trục hlc_self cân với bin/hlc thật trên đĩa; các trục stage0
bằng các trục native byte cho byte), luật sàn (thiếu trục, kích
thước không và âm, báo cáo lạ, thiếu digest, ba trường hợp
binary-cũ), luật phân loại (đồng nhất, thêm-một-byte, xấu-nhất-trục-hỗn-hợp,
một-thu-hẳn, đổi-tên), luật cổng (từ chối xuyên-dụng-cụ, xuyên-máy,
xuyên-suite; các luật baseline; các luật sanction), luật tất định,
luật ledger và màn trình diễn corpus — tests/ok/feat_stage139_size.hls
ghim quy trình quyết định trong HLS thuần (luật lớp byte, luật
xấu-nhất-trục, boolean cổng, luật sanction-bằng-tên, ngữ pháp ghim
40-hex và digest 64-hex, luật máy, luật binary-cũ, luật dải xu
hướng, luật đếm), hlfmt-canonical, hllint-clean, byte-đồng-nhất
trên trình thông dịch và native.

Mã thoát: 0 verified, 1 một vi phạm có tên (cổng hỏng, cây bẩn,
binary trình biên dịch cũ, lệch dụng cụ, lệch máy), 2 lỗi usage.
Phân tầng: `hls-bench` đo chương trình; `hls-perf` nhớ thời gian
chương trình; `hls-mem` nhớ bộ nhớ chương trình; `hls-ctime` nhớ
thời gian của chính trình biên dịch; `hls-size` nhớ byte của chính
output trình biên dịch — chương trình lẫn công cụ. Nơi các ledger
perf và thời-gian-biên-dịch nói luật Welch, ledger này nói phép so
byte, đúng một luật mà một trục tất định xứng đáng có.

## 79. Bộ kit kiểm toán bên thứ ba

Roadmap Stage 140 là một cụm từ: "Independent security audit
(third-party, paid)". Một lời hứa về tương lai là văn xuôi, và văn
xuôi mục nát — nên Phase IX khép lại bằng cách biến lời hứa thành
một LEDGER, y như Stage 135 biến các đảm bảo thành một cái. Bộ
kit — `tools/hls-auditkit.hls`, dựng thành `bin/hls-auditkit`,
bản native song sinh của công cụ Python đã nghỉ hưu — chạy toàn bộ
cuộc kiểm toán như một bản ghi hash-chained, chỉ-phụ-thêm
(`.hlaudit/engagement.jsonl`, cục-bộ-máy như mọi ledger trong cây
này) nơi mọi dữ kiện của cuộc kiểm toán là một entry ai đó đã ký,
vòng đời là bảy lệnh: `engage`, `brief`, `evidence`, `file`,
`triage`, `report`, `status`. Số học chuỗi là MỘT định nghĩa duy
nhất của gia đình (nhập từ hltlog_parts từ Stage 13, cùng
sha256(prev + canonical-json(entry trừ chain_hash)) mà mọi ledger
có chuỗi trong cây này nói): mọi bộ đọc xác nguyên cả chuỗi trước
và gọi tên dòng gãy — một ledger bị xáo trộn là bằng chứng, không
phải tài liệu, và không gì render hay phụ thêm từ nó.

### 79.1. Phạm vi sống, sự trôi được gọi tên

Phạm vi kiểm toán là ledger đảm bảo Stage 135, nhập lúc chạy và
đọc, không bao giờ chép: bản brief chỉ có thể giới hạn những gì
cây HIỆN TẠI còn chứng minh, và một đảm bảo bị gỡ khỏi ledger bị
gỡ khỏi cuộc kiểm toán cùng ngày. Bản engagement ghi digest phạm vi
(sha256 trên canonical JSON của ledger) mà nó được ký chống lại;
mọi lượt evidence sau đó ghi digest nó thực sự chạy; và khi chúng
bất đồng, báo cáo gọi tên dữ kiện — "lượt cuối chạy một phạm vi
khác đã làm vậy tại `sha256:...`" — một phạm vi di chuyển dưới
chân các kiểm toán viên là một dữ kiện, không bao giờ là im lặng.
Kênh báo cáo được anchor trong SECURITY.md (cùng hai anchor mà
ledger đảm bảo ghim) và được kiểm lúc render: một cây mất anchor
từ chối brief cho đến khi được anchor lại. BRIEF (RFP) là một
bản render tất định của phạm vi sống — bảng census, phương pháp
(tái-dẫn-xuất anchor, chạy lại probe, thử các hợp đồng vi phạm,
kiểu bounty), giao thức findings, điều khoản thương mại — và nó
là lệnh duy nhất có thể chạy trước khi một ledger tồn tại, vì mời
thầu đi trước hợp đồng: trên một thế giới rỗng nó render OPEN
SOLICITATION.

### 79.2. Luật độc lập

AI chạy một lượt được ghi trên entry, và nhãn theo danh sách
(roster), không theo tâm trạng người chạy: một lượt bởi thành viên
roster là INDEPENDENT (vai trò auditor), của bất kỳ ai khác là
SELF-ASSESSED (vai trò project) — và báo cáo từ chối gọi một lượt
tự chạy là independent. Độc lập là một dữ kiện ledger gọi tên,
không phải dữ kiện nó chế ra. Luật đối xứng trên cả hai bên bàn:
FINDINGS DO KIỂM TOÁN VIÊN NỘP (dự án không thể soạn một cái),
TRIAGE DO DỰ ÁN ĐƯA (một kiểm toán viên không thể trả lời một
cái), và người ký hợp đồng không thể nằm trong roster của chính họ
— độc lập bắt đầu từ chữ ký. Một roster rỗng bị từ chối (một cuộc
kiểm toán không kiểm toán viên là một độc thoại); một cửa sổ kết
thúc trước khi bắt đầu bị từ chối tại chữ ký, không phải bị phát
hiện tại hóa đơn; và một engagement thứ hai bị từ chối thẳng
(hợp đồng không phải bản nháp — một engagement mới là một ledger
mới). PHẦN TRẢ PHÍ là một điều khoản của hợp đồng, không phải một
tâm trạng: căn cứ phí được ghi nguyên văn lúc engage và kit từ chối
một engagement thiếu nó — một lượt review miễn phí không phải là
một cuộc kiểm toán độc lập; nó không có lịch giao, không có gì
bù khi giao trễ, và không có nghĩa vụ nộp những gì nó tìm thấy.

### 79.3. Giao thức findings, triage

Một finding gọi tên MỘT dòng đảm bảo từ phạm vi (luật `against`;
một dòng lạ bị từ chối nêu tên các dòng rõ — một finding chống lại
không-gì-trong-phạm-vi nằm ngoài giao thức theo định nghĩa), mang
một mức độ từ vốn từ kiểm toán NĂM-từ đóng — critical/high/medium/
low/info, xếp hạng 0..4, rộng hơn ba từ của bounty vì kiểm toán
viên còn nộp ghi chú gia-cứng — và mang một REPRODUCER: một đường
dẫn tồn tại trong cây hoặc văn bản inline, không bao giờ cả hai,
không bao giờ không cái nào. Một finding không tái hiện được là
một ý kiến, và ý kiến không phải finding; một reproducer chỉ vào
không-gì là một đồn đại. Id tăng tuần tự (AF-001, AF-002, ...).
TRIAGE là một phán quyết (accepted/disputed/out-of-scope), một lý
do, một câu trả lời cho mỗi finding — cái thứ hai bị từ chối:
bản ghi là câu trả lời, không phải một cuộc thương lượng. Một
triage thiếu lý do bị từ chối (luật sanction, ở bên kia bàn).
Một finding ĐƯỢC CHẤP NHẬN mang commit khắc phục của nó lúc triage
— 40 hex gọi tên một commit TỒN TẠI (một sha đẹp mắt gọi tên
không-gì bị từ chối: một khắc phục tồn tại không đâu là một lời
hứa, không phải một commit; một chấp nhận thiếu khắc phục của nó
là một ước muốn, không phải một bản sửa). Disputed và
out-of-scope không mang fix nào cả — cặp ghép chặt và đóng: một
finding disputed mà có fix là một mâu thuẫn.

### 79.4. Fail-closed, fail-recorded, trạng thái, chuỗi nghiệm thu

Một lượt evidence chạy lại toàn bộ phạm vi qua bộ kiểm tra thật
(engine hls-guarantee, `bin/hls-guarantee`; cùng các phép đếm) và
thoát 1 gọi tên các lời từ chối của nó — và transcript vẫn được ghi,
với `outcome: failed` và các lời từ chối nguyên văn: một lượt hỏng
là một bản ghi, không phải một điều xấu hổ. TRẠNG THÁI được suy
ra từ census ở mỗi lần render, không bao giờ lưu trữ — vacant ->
open -> underway -> reported -> responded -> remediated. Responded
đòi mọi finding được triage; remediated đòi mọi chấp nhận mang fix
của nó; và một cuộc kiểm toán không finding trung thực ở lại
underway, vì ledger không thể biết các kiểm toán viên đã nghỉ —
báo cáo là sản phẩm giao anyway. Cả hai tài liệu là tất định theo
từng input: bước đi sắp-xếp, không đồng hồ thực trừ khi `--stamp`
(và khi đó chỉ dòng Generated), digest ledger (sha256 của byte
thô) nhúng — hai lần render của một ledger là byte-đồng-nhất, nên
một báo cáo sửa tay là một diff. Mã thoát: 0 hợp đồng của lệnh
giữ, 1 một lời từ chối có tên hay một lượt hỏng (fail-closed), 2
lỗi usage; mọi lời từ chối nêu tên quy luật, không chỉ dữ kiện.
Chuỗi nghiệm thu (`make auditkit-acceptance`) chạy tám section trên
CLI thật, phạm vi thật, bộ kiểm tra thật và không gian âm — quy
ước, luật engagement (chuỗi được tái-dẫn-xuất bởi chính cổng qua
số học nhập của gia đình, không qua bộ đọc của chính công cụ),
luật brief (mời thầu mở so với đã engage, census bằng ledger sống
dòng-cho-dòng, kênh được anchor, cây 14-dòng brief 14 dòng), luật
evidence (INDEPENDENT so với SELF-ASSESSED, các phép đếm bằng của
engine guarantee, lượt FAILED được ghi trong khi chuỗi giữ xanh,
sự trôi được ghi như một dữ kiện), luật finding, luật triage,
luật báo cáo (digest, tính tất định, các banner, chuỗi gãy được
gọi tên tại dòng của nó — một entry bị sửa, một entry bị đổi thứ
tự — không gì render hay phụ thêm từ nó) — và màn trình diễn
corpus, tests/ok/feat_stage140_auditkit.hls, ghim quy trình quyết
định trong HLS thuần: các hạng mức, cặp ghép phán quyết, xor của
reproducer, nhãn độc lập, máy trạng thái, các ngữ pháp chuỗi
(GENESIS là 64 số không, fix 40-hex), luật đếm (7 lệnh, 15 đảm bảo,
5 mức, 3 phán quyết, 6 trạng thái, 2 chế độ repro, 2 kết cục, 4
loại entry) và luật trung thực (cả hai kết cục được ghi, sự trôi
được gọi tên) — hlfmt-canonical, hllint-clean, byte-đồng-nhất trên
trình thông dịch và native. 102 phép kiểm.

## 80. Đóng băng API

Roadmap Stage 141 là một cụm từ: "API freeze — syntax + stdlib
locked". Phase X mở đầu bằng lời hứa to nhất trong roadmap, và
kỷ luật riêng của roadmap áp dụng: một lời hứa về tương lai là văn
xuôi, và văn xuôi mục nát — không gì hỏng khi một keyword xuất
hiện hay một chữ ký dời. Stage này biến lời hứa thành một TÀI
LIỆU ĐÓNG BĂNG — `tests/api_freeze.json`, được commit vào cây,
địa-chỉ-theo-nội-dung bằng sha256 của chính bề mặt canonical của
nó — và một kit, `tools/hls-freeze.hls` (dựng thành
`bin/hls-freeze`), với năm lệnh (`snapshot` một lần, `verify`,
`amend`, `report`, `status`) từ chối để bề mặt và tài liệu bất
đồng.

### 80.1. Bề mặt được suy ra sống, từ các front-end thật

Section SYNTAX của bản đóng băng được đọc ra từ các bảng mà bộ kiểm
tra thực sự kiểm tra thành phần gegen, không bao giờ từ văn xuôi:
các keyword, định danh dự trữ và bảng chữ cái token từ lexer boot
(`KEYWORDS`, `RESERVED_IDENTIFIERS`, `TWO_CHAR`, `ONE_CHAR`); các
thuộc tính crate và vốn từ chín-hiệu-ứng từ parser (`CRATE_ATTRS`,
`KNOWN_EFFECTS`); các hàm builtin từ bảng `BUILTIN_FNS` của chính
bộ kiểm tra, nhập, không chép; các bảng phương thức nguyên thủy
(str, int, float, bool) từ các bảng phân phối của chính bộ kiểm tra.
Các phương thức container và concurrency (list, map, Chan, Task
— việc phân phối của chúng nằm inline trong bộ kiểm tra) được
CHỨNG MINH, không phải khẳng định: mọi phương thức trong roster
probe là một chương trình thật được bộ kiểm tra thật chấp nhận lúc
dẫn-xuất, và một tên rác cho mỗi receiver bị từ chối — một bộ
kiểm tra mà bảng phương thức của nó dời làm probe hỏng ồn ào và
công cụ từ chối đóng băng (fail-closed, không bao giờ một bề mặt
đoán). Vốn từ THUỘC-TÍNH-HÀM được đọc ra từ census của chính
parser: một thuộc tính rác bị từ chối kèm bảng kê `known: ...`, và
bảng kê được đóng băng nguyên văn bên cạnh danh sách tên đã làm
sạch — nguyên văn của parser. Và front-end self-hosted phải đồng
thuận: chuỗi keyword trong `src/hlc/types.hls` (`is_keyword`)
được grepped sống và phải bằng tập của lexer boot — một ngôn ngữ
mà hai front-end bất đồng về một keyword LÀ gì thì không có bề mặt
để đóng băng, và một keyword bị xóa khỏi MỘT front-end bị từ chối
thẳng, trước mọi phép so.

### 80.2. Census stdlib, hợp đồng chứ không phải byte

Section STDLIB là mọi item public của mọi module dưới `std/` và
`core/`, phân tích bằng parser thật: mọi fn với chữ ký chính xác
(tên tham số, kiểu, tính mut; kiểu trả về; tham số generic; tập
hiệu ứng được tính; purity; tính extern; thông báo deprecation;
đánh dấu taint FFI; và các hợp đồng `requires`/`ensures` đã render),
mọi struct với các trường (kiểu và tính có-mặc-định), mọi enum với
payload biến thể, và mọi cạnh import. Các fn theo-phương-thức đóng
băng dưới khóa `Struct.method` của chúng. SỐ DÒNG CỐ Ý KHÔNG
THUỘC BỀ MẶT — bản đóng băng ghim HỢP ĐỒNG, không phải byte:
một comment dời, một dòng trống, một phần đầu định dạng lại không
dời dòng nào và một lượt verify trung thực giữ xanh; một kiểu tham
số, một kiểu trả về, một mệnh đề hiệu ứng, một biến thể, một
trường hay một deprecation là một sự kiện có tên. Census đóng băng
như đã phát hành: 25 keyword, 2 định danh dự trữ, 27 token (8
hai-ký-tự + 19 một-ký-tự), 9 hiệu ứng, 5 thuộc tính crate, 16
thuộc tính hàm, 130 hàm builtin, 35 phương thức builtin trên 8
receiver (str 12, int 3, float 3, bool 1, list 5, map 5, chan 5,
task 1), và 98 module mang 3402 fn, 185 struct, 36 enum và 211
cạnh import.

### 80.3. Digest, sự trôi, luật của phần thêm

Digest là sha256 của canonical JSON của bề mặt (khóa sắp, separator
gọn, ensure-ASCII, không đồng hồ thực, không đường dẫn, không gì
riêng của máy). Mọi lượt verify tính lại nó HAI cách: tài liệu
phải đồng thuận với CHÍNH NÓ (digest khớp bề mặt nó mang — một tài
liệu sửa tay được gọi tên tại chỗ tự-bất-đồng) và với THẾ GIỚI
(bề mặt sống khớp bề mặt đóng băng). Phân loại trôi là đóng —
REMOVED (trong bản đóng băng, biến mất khỏi cây), ADDED (trong
cây, vắng trong bản đóng băng), CHANGED (có ở cả hai, khác nhau)
— và địa-chỉ-theo-đường-dẫn
(`stdlib.std.hex.fns.hex_byte.ret`): một sự trôi bạn không chỉ
được vào là một sự trôi bạn không review được. PHẦN THÊM SAU-KHI-
ĐÓNG-BĂNG CŨNG LÀ TRÔI: API bị khóa, không chỉ tương-thích-lùi —
v1.0 không thể được hứa trong khi bề mặt mọc không ghi nhận. Một
bảng builtin mọc, một fn stdlib mới, một thuộc tính mới trong
census của parser — tất cả được gọi tên.

### 80.4. Sửa đổi là một entry ledger, không phải một lần sửa

Phép biến đổi hợp pháp duy nhất là `amend --reason "..." --by NAME`.
Nó từ chối chạy không có lý do viết (một thay đổi không tên vào
một API đóng băng là cách các bản đóng băng chết), từ chối lý do
chỉ-toàn-khoảng-trắng, và từ chối chạy khi bề mặt sống đã bằng
bề mặt đóng băng — một lần amend no-op là nhiễu, và nhiễu là cách
các amend thật ngừng được đọc. Một amend thật tính delta chính
xác, viết lại tài liệu đóng băng thành bề mặt sống, và phụ thêm
MỘT bản ghi vào `tests/api_freeze_amendments.jsonl` — seq, kind,
by, reason, commit, delta (các đường dẫn removed/added/changed),
from_digest, to_digest — chuỗi bằng MỘT số học của gia đình, nhập
từ hltlog_parts từ Stage 13: sha256(prev_hash +
canonical-json(entry trừ chain_hash)), genesis từ 64 số không,
seq 1..n không lỗ, mọi bộ đọc phát-lại từ đầu và gọi tên dòng gãy.
Chuỗi đi CÙNG tài liệu — commit cả hai hoặc không cái nào; một
chuỗi thiếu bản đóng băng của nó là một trạng thái hỏng mà không
snapshot nào được phép giấy dán qua.

### 80.5. Báo cáo không bao giờ render từ trôi, chuỗi nghiệm thu

`report --out API.md` chạy toàn bộ verify trước và từ chối trên
mọi trôi — một tài liệu mô tả một bề mặt cây không còn mang
không phải tài liệu, nó là hư cấu. Bản render tất định theo từng
bản đóng băng: bước đi sắp-xếp, không đồng hồ thực trừ khi
`--stamp` (và khi đó chỉ dòng Generated), digest nhúng — hai lần
render của một bản đóng băng là byte-đồng-nhất, nên một lần sửa
tay là một diff. Mã thoát: 0 hợp đồng giữ, 1 một lời từ chối có
tên hay một trôi được phát hiện (fail-closed), 2 lỗi usage hay
probe gãy; mọi lời từ chối nêu tên quy luật, không chỉ dữ kiện.
Chuỗi nghiệm thu (`make freeze-acceptance`) chạy tám section trên
bản đóng băng thật, các front-end thật (nhập và probe trực tiếp —
cổng không bao giờ tin bộ đọc của chính công cụ nơi nó có thể
tái-dẫn-xuất) và không gian âm: quy ước (tự-nhất-quán digest qua
canonicaliser của chính cổng, chuỗi genesis, luật file-được-commit),
luật cú pháp (các bảng boot nhập và so, chuỗi self-hosted grepped
và bằng, census thuộc tính sống, các probe phương thức được chứng
minh), luật census (cổng tự đi std/ và core/ và dựng lại toàn bộ
bề mặt stdlib bằng bộ dựng bản ghi của chính nó — bằng canonical,
dòng cho dòng), luật gỡ bỏ, luật biến đổi (tham số, trả về, hiệu
ứng, biến thể, trường, deprecation — mỗi thứ được gọi tên tại
đường dẫn của nó), luật thêm (với tương phản: một sửa chỉ-comment
KHÔNG phải trôi), luật amend (các lời từ chối; amend thật với
chain_hash được tính lại qua `chain_of` nhập; bản ghi bị xáo trộn
được gọi tên tại dòng của nó) và luật báo cáo (hai render
byte-đồng-nhất, cây trôi bị từ chối) — và màn trình diễn corpus,
tests/ok/feat_stage141_apifreeze.hls, ghim quy trình quyết định
trong HLS thuần: vốn từ trôi (tổng trên (đóng-băng?, sống?,
khác?)), luật amend, ngữ pháp digest (64 hex thường, tính tất định,
avalanche, tự-đồng-thuận), luật chuỗi (genesis, không lỗ, ràng
buộc prev, phát-lại gọi tên chỗ gãy), luật đếm (25 keyword, 2 dự
trữ, 8+19 token, 9 hiệu ứng, 5 thuộc tính crate, 16 thuộc tính
hàm, 8 receiver, 35 phương thức), các roster phương thức theo
từng receiver, luật hợp-đồng-chứ-không-byte và máy trạng thái
(snapshot một lần, verify xanh chỉ trên zero-drift, amend hấp thụ
và quay về xanh, report không bao giờ render từ trôi) —
hlfmt-canonical, hllint-clean, byte-đồng-nhất trên trình thông dịch
và native. 103 phép kiểm.

## 81. Bootstrap HLS thuần — snapshot C được commit

Chu kỳ self-hosting luôn có một chìa khóa đề máy hình Python: mỗi
checkout mới, mỗi runner CI, mỗi bản dựng phát hành trước hết trả
trình thông dịch — `tools/hlinterp/boot.py` đi qua mã nguồn trình
biên dịch câu-lệnh-câu-lệnh (~80 s) — trước khi gcc thấy byte nào.
Seed trung thực, nhưng nó làm ngôn ngữ mà trình biên dịch viết bằng
chính nó phải phụ thuộc một ngôn ngữ khác để bật, và nó ngồi trên
đường dựng của mọi artifact cây này phát hành.

Stage 142 đưa việc đề máy vào trong cây. Kho chứa giờ mang
`snapshot/hlc.c` — C mà trình biên dịch phát cho chính mã nguồn của
nó (37.111 dòng, 2.576.679 byte tại cut v0.161.0-alpha) — và bản
d dựng mặc định biên dịch cái đó:

```
[1/3] cc -O2 -o bin/hlc snapshot/hlc.c -lm -pthread
[2/3] bin/hlc src/hlc.hls bin/hlc_regen.c
[3/3] cmp snapshot/hlc.c bin/hlc_regen.c      # the fixed-point law
```

Không Python ở bất kỳ đâu trong chuỗi. v0.164.0-alpha hoàn tất câu:
`boot/` rời cây hoàn toàn — snapshot là seed duy nhất kho chứa mang.
Trình thông dịch mà công cụ lab còn dùng (các suite differential,
front-end của các công cụ Python) sống dưới `tools/hlinterp/` như
công cụ thường: không luật, không target, không đường dựng nào gọi
tên nó. Một clone mới cộng bất kỳ trình biên dịch C nào là toàn bộ
danh sách yêu cầu.

Stage 143 (v0.162.0-alpha) khép vòng bootstrap mở: chính bộ kit
snapshot — công cụ phân loại cây, digest bao đóng, tái sinh snapshot
và chứng minh các dòng dõi — được viết bằng Halis
(`tools/hls-snap.hls`). `bin/hlc`, dựng từ snapshot được commit,
biên dịch nó; `cc` link `bin/hls-snap`; các make target
`snapshot-status` / `snapshot-verify` / `snapshot-regen` /
`snapshot-prove` lái nó. Mọi digest mà manifest mang được tính bởi
`std.sha256`, một cài đặt FIPS 180-4 thuần-HLS — ngôn ngữ tự chứng
chính nó bằng digest của riêng nó. Đó là tiền đề cho phép.
v0.163.0-alpha sửa lại hồ sơ — dòng roadmap đã gọi kit là stage —
và giao lời hứa của chính stage: chuỗi bootstrap tái lập được
bit-cho-bit, §81.7 dưới đây, và lệnh của nó `make snapshot-chain`.

### 81.1. Luật điểm-cố-định

Snapshot được dẫn xuất, không bao giờ được viết: trình biên dịch
dựng TỪ `snapshot/hlc.c` phải phát lại `snapshot/hlc.c` byte-cho-byte
khi nó biên dịch `src/hlc.hls`. `make bootstrap` chứng minh điều
này trên mỗi lần dựng. Luật là neo niềm tin của toàn bộ sơ đồ:

- một snapshot sửa tay làm nó hỏng ồn ào — byte đã sửa sẽ không
  tự dẫn xuất lại chính nó;
- một thay đổi mã nguồn trình biên dịch không theo sau bằng một
  regen làm nó hỏng ồn ào — trình biên dịch mới phát byte mới;
- thông điệp thất bại gọi tên cả hai khả năng, vì một mình luật
  không thể phân biệt snapshot cũ với snapshot bị xáo trộn —
  manifest (81.3) có thể.

Sự phát là ngữ nghĩa, không phải văn bản: một thay đổi chỉ-comment
trên `src/hlc/**` KHÔNG phá luật (comment không sống sót qua biên
dịch), trong khi mọi thay đổi ngữ nghĩa thì có. Bản dựng không bao
giờ kêu sói vì một comment dời; nó không bao giờ im lặng vì một
câu lệnh dời.

### 81.2. Dòng dõi thứ hai — freestanding, và là dòng duy nhất

`make snapshot-prove` là dòng dõi FREESTANDING: trình biên dịch
hosted (dựng từ snapshot) phát chính mã nguồn của nó chống runtime
no-libc, cc link nó `-ffreestanding -nostdlib`, và trình biên dịch
đó phải dẫn xuất CÙNG byte mà snapshot mang — hai chuỗi trên một
mã nguồn, không trình thông dịch trong cả hai. Từ v0.164.0-alpha
đây là dòng dõi duy nhất cây mang: Python-oracle từng thành cái
thứ ba rời đi cùng seed, và cờ `--seed` đã nghỉ hưu từ chối BẰNG
TÊN (một no-op âm thầm sẽ giấu việc nghỉ hưu) — dạng mạnh nhất
của nó sống sót trong lịch sử git từng mang `boot/`. Một snapshot
không dòng dõi nào tái lập được là một snapshot không ai viết.
Prove từ chối chạy từ một cây trôi: một chứng minh rằng một dòng
dõi khớp một snapshot mà manifest không còn mô tả không phải
chứng minh, đó là trùng hợp. Phép chéo của maintainer khi chuỗi
thuần từ chối là dòng dõi freestanding cộng `make snapshot-chain`
— hai trình biên dịch, hai runtime, một digest — không bao giờ là
trình thông dịch.

### 81.3. Manifest

`snapshot/MANIFEST.json` ghi snapshot được cắt từ đâu:

- bao đóng import chính xác của `src/hlc.hls` — 20 file tại cut
  v0.161.0-alpha, mỗi file địa-chỉ-theo-nội-dung bằng sha256 — cộng
  digest bao đóng canonical trên bao đóng đã sắp;
- sha256 của chính snapshot, số dòng và số byte;
- bản phát hành snapshot đi cùng (ghim vào tiêu đề CHANGELOG;
  `verify` từ chối một manifest gọi tên một bản phát hành mà cây
  đã đi qua);
- số vòng điểm-cố-định mà regen đã lấy.

Không đồng hồ thực, không đường dẫn ngoài cây, không gì riêng của
máy — hai regen của một trạng thái ghi manifest byte-đồng-nhất.
Manifest là đường nhanh GỌI TÊN trôi không cần biên dịch gì
(`hls-snap status` phân loại cây FRESH / STALE-SOURCES (gọi tên
file, REMOVED / ADDED / CHANGED) / TAMPERED / NO-SNAPSHOT — một
vốn từ đóng, tổng trên đầu vào của nó); luật điểm-cố-định là đường
chậm chứng minh sự đồng thuận bằng một trình biên dịch. Một thay
đổi chỉ-comment dời bao đóng nhưng không dời sự phát: bản dựng giữ
xanh, manifest thì không — snapshot đi cùng mã nguồn.

### 81.4. Giao thức regen

`make snapshot-regen` là phép biến đổi HỢP PHÁP DUY NHẤT của
snapshot, và nó là một lặp điểm-cố-định, không phải một lần sửa:
dựng trình biên dịch hiện tại từ snapshot được commit, để nó phát,
biên dịch CÁI ĐÓ, để nó phát lại, cho đến khi byte ổn định —
thường một vòng, từ chối sau tám (một thay đổi codegen cứ đổi chính
output của nó là một bug, không phải một regen). Regen viết lại
`snapshot/hlc.c` VÀ `snapshot/MANIFEST.json` cùng nhau — chúng
commit cùng nhau hoặc không — và TỪ CHỐI chạy khi cây đã khớp
snapshot của nó (một regen no-op là nhiễu, và nhiễu là cách các
regen thật ngừng được đọc). Hai tác nhân hợp pháp: một file trong
bao đóng import dời (regen đầy đủ), hoặc tiêu đề bản phát hành
đầu trong RELEASES.md dời (một refresh chỉ-manifest — C phát ra
không dời). Đường native từ chối chạy khi snapshot thiếu: snapshot
CHÍNH LÀ seed bây giờ, và không trình thông dịch nào dẫn xuất lại
nó được — lời từ chối gọi tên việc khôi phục. (Mã nguồn mà trình
biên dịch hiện tại chưa phân tích được không còn lối tắt trình
thông dịch nào nữa: đưa thay đổi cú pháp vào hai bước — một bản
phát hành mà snapshot của nó đã phân tích nó, rồi thay đổi.)

### 81.5. Hệ quả cho gia sản dựng

Job bootstrap mỗi-push của CI không cần Python và cache của nó
được khóa trên `hashFiles('snapshot/**', 'src/**')` (cộng `std/**`
và kit từ khi kit chuyển sang Halis); lưới cc gcc/clang chạy chuỗi
thuần — bootstrap + `make snapshot-chain` + một smoke trên cả hai
trình biên dịch — chính xác là cái lưới đó tồn tại để chứng minh từ
khi thang có-seed nghỉ hưu cùng seed; các smoke macOS và Windows
và cả sáu bản dựng phát hành biên dịch snapshot được commit trực
tiếp — không trình thông dịch, không fetch bản-phát-hành-trước,
không mạng — và phán xét diff điểm-cố-định chống `snapshot/hlc.c`
của chính cây, không bao giờ một artifact cache. Chuỗi sâu hằng đêm
chạy `make snapshot-chain CC2=clang` (chuỗi qua hai trình biên
dịch), `make snapshot-prove` (dòng dõi freestanding) và cổng nghiệm
thu đầy đủ.

### 81.6. Nghiệm thu

`make purebootstrap-acceptance` — từ v0.163.0-alpha, 9 section, 37
phép kiểm: luật không-python (bootstrap VÀ vòng đời snapshot xanh
dưới một PATH chứng minh được là không phân giải được python3 hay
python, trên một bản sao cây thậm chí không mang trình thông
dịch); luật điểm-cố-định (snapshot xáo trộn và trôi ngữ nghĩa đều
làm hỏng bản dựng với lời từ chối có tên, một thay đổi
chỉ-comment thì không — và manifest gọi tên nó); luật regen (trôi
được tái-dẫn-xuất tại điểm cố định, no-op bị từ chối, refresh
tiêu-đề-phát-hành chỉ-manifest, regen thiếu-snapshot bị từ chối);
luật đồng thuận (trình biên dịch freestanding dẫn xuất snapshot
được commit byte cho byte, và cờ --seed đã nghỉ hưu từ chối bằng
tên); luật manifest (bất đồng digest và sửa tay được gọi tên
TAMPERED, thiếu snapshot được gọi tên NO-SNAPSHOT); smoke độc lập
(trình biên dịch bootstrap thuần biên dịch và chạy fibonacci với
output đồng-nhất-trình-thông-dịch); luật nguồn gốc (cổng tái-dẫn-xuất
bao đóng bằng bộ đi của chính nó và đòi nó bằng của manifest, phiên
bản ghim đầu CHANGELOG, các vòng hợp lý, không đường dẫn tuyệt đối
rò vào văn bản snapshot — cùng một C từ bất kỳ thư mục checkout
nào); luật self-host (chính bản dựng của kit là thuần và C phát ra
của nó không mang đường dẫn tuyệt đối); và luật chuỗi (§81.7: lệnh
xanh trên cây thật, hai checkout tại hai đường dẫn khác nhau hạ
cánh trên một sự phát và một digest, chuỗi môi-trường-thù-địch, dạng
CC2, lời từ chối cây-trôi). Các fixture corpus
`tests/ok/feat_stage142_snapshot.hls` và
`tests/ok/feat_stage143_chain.hls` ghim hai quy trình quyết định
trong HLS thuần — hlfmt-canonical, hllint-clean, byte-đồng-nhất
trên trình thông dịch và native; fixture chuỗi digest bằng `std.sha256`
THẬT, và luật đường dẫn của nó mang phần phủ định có thể kiểm chứng
(một bộ phát rò mà dán đường dẫn checkout SẼ bị bắt).

### 81.7. Luật chuỗi — chuỗi bootstrap tái lập được bit-cho-bit

`make snapshot-chain` (lời hứa riêng của Stage 143, v0.163.0-alpha)
chạy lại toàn bộ bootstrap như HAI lần đề máy độc lập và so byte
từng nhịp. Mỗi vòng: cc biên dịch snapshot được commit thành một
hlc native mới; hlc đó phát lại `src/hlc.hls`; sự phát phải bằng
snapshot (luật điểm-cố-định, thứ `make bootstrap` chứng minh một
lần) VÀ sự phát của vòng trước (tính lặp lại mà một mình điểm cố
định không gọi tên: một chuỗi tự-nhất-quán một lần là tất định;
một chuỗi tự-nhất-quán hai lần, từ hai trình biên dịch dựng riêng
biệt, là tái lập được). `CC2=clang` đặt một trình biên dịch C khác
vào ô vòng hai — artifact được theo dõi của chuỗi là thứ trình
biên dịch HLS phát, không phải thứ cc link, nên bất kỳ cc tuân thủ
nào trong ô một phải hạ cánh trên cùng byte. Lệnh khép bằng CHAIN
DIGEST — sha256 trên snapshot và sự phát của mọi vòng, theo thứ tự
vòng — con số duy nhất mà hai máy, hai checkout và hai trình biên
dịch phải đồng thuận. Cổng nghiệm thu chứng minh digest không dời
dưới hai checkout tại hai đường dẫn filesystem khác nhau, cũng
không dưới một môi trường thù địch (TZ / LANG / LC_ALL /
SOURCE_DATE_EPOCH bị đầu độc, PATH không-python). Như `prove`,
`chain` từ chối một cây trôi: một chuỗi chạy từ một cây mà manifest
không mô tả không phải chứng minh, đó là trùng hợp.

Neo mà Stage 143 dựng trên chính là thế này: một bộ phát tất định,
một snapshot địa-chỉ-theo-nội-dung, một manifest gọi tên bao đóng
chính xác, và một luật điểm-cố-định chạy trên mỗi lần dựng — luật
chuỗi biến các thành phần đó thành một con số mà bất kỳ hai máy
nào cũng có thể đồng thuận.

## 82. Cuộc kiểm toán cuối

Roadmap Stage 144 là một cụm từ: "Independent third-party security
audit (final)". Stage 140 (§79) dựng bộ kit engagement — ledger có
chuỗi, nhãn độc lập, giao thức findings, triage một-câu-trả-lời —
và bất kỳ engagement nào cũng có thể chạy trên nó. Điều kit không
thể hứa là từ trong ngoặc của stage này: FINAL. FINAL là một thuộc
tính của artifact, không phải của văn bản hành chính: một cuộc
kiểm toán là cuối khi nó được chạy chống lại thứ sẽ phát hành, khi
bao đóng của nó được chứng minh thay vì tuyên bố, và khi không gì
có thể được phát hành trong khi nó còn mở. Cuộc kiểm toán cuối —
`tools/hls-finalaudit.hls`, dựng thành `bin/hls-finalaudit`, bản
native song sinh của công cụ Python đã nghỉ hưu — biến từ đó
thành chín lệnh và một ledger (`.hlfa/final.jsonl`, cục-bộ-máy như
mọi ledger trong cây này, chuỗi bằng một số học của gia đình):
`engage`, `brief`, `evidence`, `file`, `triage`, `signoff`,
`gate`, `report`, `status`.

### 82.1. Luật artifact-được-ghim — ba neo, không phải một

Một engagement Stage 140 giới hạn MỘT digest (của ledger đảm bảo)
và trung thực ghi trôi khi phạm vi di chuyển dưới chân kiểm toán
viên. Cuộc kiểm toán cuối hẹp hơn có chủ đích: nó kiểm tra
ARTIFACT ĐÓNG BĂNG, và chữ ký ghim BA neo cùng lúc — cái toolchain
đảm bảo (ledger Stage 135, nhập sống, không bao giờ chép), bề mặt
là gì (bản đóng băng Stage 141: digest bề mặt của tài liệu được
commit CỘNG đầu chuỗi amendment của nó, chuỗi được xác minh bằng
số học của gia đình trước khi được ghim — cuộc kiểm toán cuối từ
chối ghim một bản đóng băng gãy), và byte trình biên dịch phát
hành là gì (manifest Stage 142/143: digest snapshot và bao đóng
import của nó). Mỗi lượt evidence tái-dẫn-xuất cả ba sống và ghi
nó đã chạy gì; signoff từ chối khép trên bất kỳ neo nào dời kể từ
engagement — MỘT BỀ MẶT DỜI LÀ MỘT ENGAGEMENT MỚI, KHÔNG PHẢI
MỘT LẦN AMEND — và cổng cưỡng chế cùng luật sau con dấu. Một cây
không mang bản đóng băng, không manifest hay không ledger đảm bảo
thậm chí không thể được engage: cuộc kiểm toán cuối kiểm tra
artifact đóng băng, và một cây như thế không có gì cuối để kiểm
toán.

### 82.2. Khép bao đóng đòi độc lập, các fix phải hạ cánh

Máy trạng thái Stage 140 đạt "remediated" trên riêng evidence
tự-đánh-giá — trung thực, vì nhãn không bao giờ nói dối, nhưng
không cuối. Cuộc kiểm toán cuối từ chối khép theo cách đó: signoff
đòi ít nhất một lượt INDEPENDENT trong hồ sơ (một lượt bởi thành
viên roster) và lượt MỚI NHẤT của bất kỳ nhãn nào phải chạy xanh —
một cuộc kiểm toán khép trên evidence của chính dự án là một con
dấu cao su kèm hồ sơ giấy. LUẬT FIX-HẠ-CÁNH nâng cấp "commit khắc
phục tồn tại" của Stage 140 theo ba cách: commit phải là TỔ TIÊN
của HEAD cây (kiểm lúc triage, lần nữa lúc signoff, lần nữa tại
cổng — một fix không nằm trong cây đang phát hành là một lời hứa,
không phải một fix), và nó phải ĐẾN SAU finding nó sửa (một commit
mà dấu thời gian committer trước entry của finding là một mâu
thuẫn, bị từ chối với cả hai dấu thời gian được gọi tên). Luật hạ
cánh cần một lịch sử git thật để đọc, nên signoff từ chối thẳng
một cây không-git — và vì `git rev-parse` đi LÊN cây thư mục, các
bộ trợ giúp git của kit đòi repo mà cây SỞ HỮU: một tarball giải
nén trong repo của người khác nếu không sẽ trả lời các câu hỏi hạ
cánh về sai lịch sử, âm thầm.

### 82.3. Con dấu

`signoff` là hành vi khép của dự án — một kiểm toán viên không thể
signoff, vì sản phẩm giao của kiểm toán viên là findings, không
phải sự khép. Con dấu chỉ được viết khi mọi luật khép giữ (census
đầy đủ, lượt độc lập trong hồ sơ, lượt mới nhất xanh, các neo
không đổi, các fix đã hạ cánh), và entry mang cây nó khép, ba neo
được tái-dẫn-xuất sống lúc đóng dấu, và census khép. Con dấu KHÉP
ledger: sau nó, mọi bộ ghi từ chối bằng tên — cái đến sau con dấu
là cuộc kiểm toán kế tiếp, không phải một lần amend — trong khi
các bộ đọc vẫn đọc và chuỗi vẫn xác minh. Máy trạng thái mọc từ
thứ bảy, suy ra từ census ở mỗi lần render, không bao giờ lưu:
vacant -> open -> underway -> reported -> responded -> remediated
-> **sealed**.

### 82.4. Cổng — thứ quy trình phát hành chạy

`gate` là lệnh quy trình phát hành chạy trước khi cắt một ứng viên,
và lời từ chối của nó trên một ledger thiếu gọi tên luật của chính
nó: "một ứng viên phát hành không được cắt từ một cây chưa kiểm
toán." Xanh đòi tất cả: ledger đã đóng dấu; cây đóng dấu là TỔ
TIÊN của HEAD hiện tại — bản phát hành được cắt từ cây đã kiểm
toán hoặc hậu duệ của nó, không bao giờ LÒI QUA cuộc kiểm toán; ba
neo vẫn khớp cái con dấu ghim (một bản đóng băng đã amend, một
snapshot đã dời hay một phạm vi đã trôi sau con dấu nghĩa là ứng
viên không phải artifact đã được kiểm toán); và mọi fix đã ghi vẫn
hạ cánh. Mọi thứ khác thoát 1 với lời từ chối có tên. RC1 không
phải một ngày trên lịch; nó là cái cổng này nói có.

### 82.5. Nghiệm thu

`make finalaudit-acceptance` — chín section, 125 phép kiểm, trên
CLI thật, các neo thật, bộ kiểm tra thật và bề mặt git thật: quy
ước (các bộ đọc trên ledger thiếu là lỗi có tên; lời từ chối
thiếu-ledger của cổng trích luật của chính nó); luật engagement
(chuỗi được tái-dẫn-xuất bởi chính cổng qua số học nhập của gia
đình; ba digest neo được tái-dẫn-xuất bằng số học của CHÍNH cổng
trên các file được commit — tài liệu đóng băng và chuỗi amendment
của nó, manifest snapshot, ledger đảm bảo — không bao giờ qua mã
của công cụ; cửa sổ bẩn, roster tự-ký, độc thoại, hợp đồng thứ
hai; cây không bản đóng băng hay manifest không thể được engage);
luật brief (ba neo được trích sống kèm digest, render tất định,
--stamp chỉ dời dòng Generated, kênh báo cáo được anchor, section
tiêu-chí-khép); luật evidence (INDEPENDENT so với SELF-ASSESSED,
các phép đếm bằng của engine đảm bảo, byte chỉ-phụ-thêm, lượt
FAILED được ghi kèm lời từ chối trong khi chuỗi giữ xanh, neo trôi
được ghi như một dữ kiện lượt đó gọi tên); luật finding (id tuần
tự, nộp ngoài-roster bị từ chối, vốn từ mức đóng, xor reproducer);
luật triage (ước muốn không fix, sha méo mó, commit gọi tên
không-gì, commit không bao giờ hạ cánh, commit trước finding của
nó, cặp ghép phán quyết, luật một-câu-trả-lời, lời từ chối của
kiểm toán viên); luật signoff (con dấu cao su của ledger độc-thoại,
finding chưa triage, fix không còn hạ cánh, bản đóng băng dời,
lịch sử không đọc được; con dấu lành ghim vào các neo sống — rồi
sống sót qua bốn lời từ chối của các bộ ghi, bằng tên, trong khi
các bộ đọc vẫn đọc và báo cáo render con dấu tất định); luật cổng
(đỏ trên mọi trạng thái chưa đóng dấu, gọi tên trạng thái; xanh
trên cuộc kiểm toán đã đóng dấu; xanh từ một hậu duệ của cây đóng
dấu; đỏ trên một bản phát hành cắt lòi qua cuộc kiểm toán; mỗi
đột biến sau-con-dấu của mỗi neo được gọi tên đúng như thế).
Fixture corpus `tests/ok/feat_stage144_finalaudit.hls` ghim quy
trình quyết định trong HLS thuần — luật neo, luật
độc-lập-để-khép, luật hạ cánh, bảy trạng thái, con dấu, cổng, luật
đếm (9 lệnh, 3 neo, 5 mức, 3 phán quyết, 5 loại entry, 2 chế độ
reproducer, 2 kết cục lượt) và luật trung thực — hlfmt-canonical,
hllint-clean, byte-đồng-nhất trên trình thông dịch và native.

Stage 145 (chính sách LTS) và chuỗi RC (146–149) theo từ đây, và
các RC thừa hưởng luật của stage này: không ứng viên nào được cắt
trong khi cổng đỏ, và điều đầu tiên quy trình phát hành chạy là
`make finalaudit-gate`.

## 83. Chính sách LTS được công bố — 3 năm bug-fix, 5 năm bảo mật

Stage 132 (§71) làm chính sách nhánh thực thi được: CÁI GÌ được
phép hạ xuống một dòng LTS. Stage này công bố nửa còn lại của lời
hứa — KHI NÀO. Cụm từ của roadmap là "3 years bug-fix, 5 years
security", và một lời hứa dạng đó phải sống cùng lúc ở hai nơi:
một tài liệu người dùng đọc được không cần chạy gì, và một cổng
từ chối những gì tài liệu cấm. Thiếu một trong hai là hoặc văn xuôi
hoặc một lời từ chối không tài liệu. `tools/hls-lts.hls` và
`LTS.md` là hai nơi đó, nối dây để không thể trôi xa nhau.

### 83.1. Bản công bố

- `LTS.md` ngồi ở gốc kho và là một RENDER, không phải một tài liệu
  được bảo trì: `hls-lts policy` dẫn xuất nó từ các hằng số của
  chính công cụ (`BUGFIX_YEARS = 3`, `SECURITY_YEARS = 5`), nên các
  con số trên trang là các con số cổng cưỡng chế — không có nguồn
  chân lý thứ hai để sửa quanh.
- Bản render tất định: không dấu thời gian, không tree sha, hai
  lần chạy byte-đồng-nhất. `make lts-policy-verify` (`hls-lts
  policy --check`) tái-dẫn-xuất bản được commit và từ chối trôi,
  gọi tên lệnh tái sinh; một cây không có tài liệu nói nó không
  được công bố ở đây.

### 83.2. Dòng và lịch

- Một dòng LTS là một major.minor. Cửa sổ thuộc về DÒNG, không
  thuộc từng patch: nó được đo từ ngày committer của bản phát hành
  cơ sở (commit của `vMAJOR.MINOR.0`), và mọi patch trên dòng sống
  trong cùng cửa sổ. Một dòng sinh muộn không có cửa sổ muộn; một
  patch cắt muộn không kéo dài cái nào.
- `base + N năm` là một kỷ niệm — cùng tháng và ngày, 29 tháng Hai
  được kẹp về 28 khi năm đích không nhuận (một dòng sinh
  2024-02-29 được bug-fix đến 2027-02-28). Chính sách nói bằng
  ngày: mọi ngày là một ngày lịch đọc từ dấu thời gian committer
  của git.
- Chính ngày chân trời thuộc về pha nó khép: sinh nhật thứ ba là
  ngày hỗ-trợ-đầy-đủ cuối, ngày sau nó chỉ-bảo-mật; sinh nhật thứ
  năm là ngày được hỗ trợ cuối, ngày sau nó là hết đời.

### 83.3. Ba pha và việc đánh dấu

- `active` (base → +3 năm): mọi backport BUGFIX và chore hạ xuống.
  `security` (+3 → +5): backport BUGFIX đánh dấu SECURITY và chore
  hạ xuống. `eol` (qua +5): không gì hạ xuống — một dòng chết
  không nhận gì, kể cả việc sổ sách.
- Một sửa lỗi là một sửa bảo mật khi thông điệp của nó mang một
  dòng `Security: <reason>` — tên không phân biệt hoa thường, giá
  trị không rỗng, dòng đầu tiên như thế quyết định. Fail-closed:
  không trailer, không tuyên bố bảo mật. Việc đánh dấu là một dữ
  kiện bên cạnh lớp (`hls-lts classify` báo cả hai), không bao giờ
  là chìa khóa vượt luật lớp — một FEATURE được đánh dấu vẫn là
  FEATURE, và vẫn bị từ chối.

### 83.4. Sự cưỡng chế

- `hls-lts window [--tag vX.Y.Z] [--at DAY]` đọc cửa sổ: ngày cơ
  sở, cả hai chân trời, pha tại một ngày, các ngày còn lại. `--at`
  ghim đồng hồ (mặc định: hôm nay) để không cổng nào phụ thuộc
  lúc nào nó chạy; `--tag` phán xét bất kỳ tag phát hành nào không
  có khai báo (tag phải là một phát hành >= 1.0.0 — các cửa sổ bắt
  đầu nơi chính sách bắt đầu).
- `backport` mọc hai cổng: hết đời từ chối mọi thứ trước mọi câu
  hỏi khác; pha bảo mật từ chối một BUGFIX trần với cả hai chân
  trời được gọi tên. `--dry-run` phản chiếu pha.
- `tag-patch` không cắt phát hành nào qua hết đời, và trong pha
  bảo mật đòi ít nhất một backport bảo mật kể từ tag trước — một
  phát hành chỉ-chore là cách một dòng bảo mật giả vờ còn sống.
- `audit` phán xét lịch sử theo ngày mỗi commit hạ cánh: một
  backport không đánh dấu đến trong cửa sổ bảo mật, bất kỳ commit
  nào qua hết đời, và bất kỳ tag nào cắt từ một commit có ngày qua
  hết đời là vi phạm, gọi tên sha từng sha. Ngày cơ sở git không
  gọi tên được tự nó là một vi phạm — audit từ chối phán xét lịch
  sử nó không thể định ngày.
- `status` in cửa sổ sống (pha hôm nay, cả hai chân trời); phần
  khai báo không thêm trường nào và `halis-lts-1` giữ tên nó: luật
  cửa sổ là cùng chính sách mọc chiều thứ hai, dẫn xuất sống từ tag
  cơ sở mỗi lần.

### 83.5. Những gì các test chứng minh

`make lts-policy-acceptance` (9 section, 61 phép kiểm) lái CLI thật
trên các repo scratch mà sinh nhật được chế theo lệnh
(GIT_COMMITTER_DATE) — một cửa sổ hỗ trợ không thể chờ ba năm để
được test: quy ước (ngữ pháp `--at`, cả hai bài thuốc
thiếu-chính-sách được gọi tên, bản công bố sống trên cây thật),
luật lịch (phép kẹp 29-tháng-Hai qua cả hai chân trời, mỗi ngày
ranh giới trên mỗi phía), máy pha (`--json` chính xác, cùng luật
qua khai báo và qua `--tag`), luật đánh dấu (ngữ pháp trailer đầu
cuối), luật cửa sổ backport (các lời từ chối kèm chân trời, việc
hạ cánh có đánh dấu, dòng chết, đồng hồ dời), luật tag, luật audit
( việc hạ cánh không đánh dấu, commit posthumous, tag posthumous),
và luật công bố (tất định, bản commit byte-đồng-nhất, trôi bị từ
chối). Fixture corpus `tests/ok/feat_stage145_ltspolicy.hls` ghim
quy trình quyết định trong HLS thuần — ngữ pháp năm-nhuận và số
học kỷ niệm trên các khóa ngày của Stage 131, máy pha với các chân
trời đóng, ngữ pháp đánh dấu, luật nhận theo pha — hlfmt-canonical,
hllint-clean, byte-đồng-nhất trên trình thông dịch và native.
Cổng riêng của Stage 132 vẫn qua nguyên vẹn (`make
lts-acceptance`, 106 phép kiểm): chiều thứ hai được thêm mà không
bẻ chiều thứ nhất.

Chính sách bắt đầu tại v1.0 — một LTS tiền-1.0 là một mâu thuẫn,
và `window --tag` từ chối một tag tiền-1.0 bằng tên. Cho đến khi
dòng đầu tiên được khai báo, LTS.md là lời hứa và các cổng chứng
minh sự cưỡng chế trên các dòng scratch với sinh nhật chế; ngày
`hls-lts init --tag v1.0.0` chạy, tài liệu trở thành đồng hồ.

## 84. Ứng viên phát hành — readiness, anchor, đóng băng tính năng

Một ứng viên là hai lời hứa buộc cùng nhau: cây này đủ tốt để được
gọi là 1.0.0-rc.1, và sau tag này bề mặt không dời lại cho đến
v1.0.0. Stage 141 (§78) đóng băng API chống tài liệu dẫn xuất của
chính nó; stage này buộc BẢN PHÁT HÀNH vào cùng kỷ luật — readiness
được máy-kiểm, hành vi cắt được ghi lại, và bản đóng băng theo
sau là một cổng trên commit thật, không phải một câu trong roadmap.
`tools/hls-rc.hls` (viết bằng Halis, biên dịch bởi trình biên dịch
nó chứng nhận) mang bốn lệnh; `RC.md` và `.hls-rc.json` là hai
artifact đi cùng cây.

### 84.1. Readiness — sáu luật, mỗi luật gọi tên với dữ kiện của nó

- `hls-rc readiness` tái-dẫn-xuất checklist từ cây sống ở mỗi lần
  chạy, không bao giờ từ cache: **luật repo** (anchor ghim một
  commit; phải có một repository), **luật roadmap** (ROADMAP.md
  phân tích sống — đúng 150 dòng, đánh số theo thứ tự, các stage
  đóng một tiền tố liền kề, tập mở giới hạn trong đuôi RC; một
  stage tính năng còn mở qua Stage 145 mâu thuẫn với một ứng viên
  mà bề mặt đóng băng tại Stage 141; một dòng bị hủy không mang ô
  trạng thái và đóng theo định nghĩa), **luật đóng băng**
  (`tests/api_freeze.json` được hls-freeze ghi tại Stage 141, mang
  digest sha256, commit đóng băng của nó là tổ tiên của HEAD — số
  học của digest nằm trong công cụ sở hữu nó, và kit này từ chối
  đoán một bản sao thứ hai), **luật marker** (một tiếng nói từ tiêu
  đề changelog, manifest snapshot và manifest editor), **luật
  snapshot** (seed đi cùng ứng viên), và **luật LTS** (LTS.md
  được công bố trong khi KHÔNG `.hls-lts.json` tồn tại — ứng viên
  không mở cửa sổ hỗ trợ nào).
- Phán quyết là `READY` / `NOT READY` với mọi luật hỏng được gọi
  tên và bài thuốc của nó đánh vần ra; `--json` render cùng phán
  quyết cho tự động phát hành.

### 84.2. Ngữ pháp ứng viên và anchor

- Một ứng viên của v1.0.0 là `v1.0.0-rc.N` (hoặc `rcN`), N trong
  1..4. Một `v1.0.0` trần là bản phát hành LTS (Stage 150),
  không phải ứng viên; các kênh `-alpha`/`-beta` là thứ cây này
  đã nghỉ hưu; metadata bản dựng gọi tên một bản dựng, không phải
  một ứng viên; con số không-chứa-`0` (`rc.02` là một render) và
  bắt đầu tại `rc.1`; một ứng viên thứ năm là một lần sửa roadmap,
  không phải một quyết định phát hành.
- **Luật stage**: ứng viên N khép Stage 145+N, và lúc declare dòng
  đã được tick bởi bản phát hành mang nó — stage mở đầu tiên của
  roadmap là cái ngay sau ứng viên của chính nó. **Luật sắp xếp**:
  ứng viên vượt mọi tag cây từng gọi tên, phán với đầy đủ thứ bậc
  semver 2.0.0 §11.4 — định danh số theo số, định danh chữ-cái-số
  theo ASCII-từ-vựng, số < chữ-cái-số, danh sách định danh dài
  hơn tiền tố của nó, bản phát hành vượt ứng viên của chính nó.
- `hls-rc declare --tag v1.0.0-rc.1` chạy readiness, siết luật
  marker vào chính tag, đòi một cây sạch được theo dõi (anchor ghim
  một commit), và ghi **`.hls-rc.json`** — anchor: tag, commit,
  ngày (ngày committer; `--at` ghim nó), stage, digest đóng băng,
  successor. Một re-declare bị từ chối như nhiễu; một anchor mỗi
  cây.

### 84.3. Đóng băng tính năng như một cổng

- Từ anchor đến v1.0.0, `hls-rc gate` phân loại mọi commit với
  CÙNG ngữ pháp prefix mà chính sách LTS (§71) cưỡng chế — một
  bộ phân loại, mọi cổng. BUGFIX (fix / bugfix / revert / hotfix /
  regression) và CHORE (chore / release / docs / doc / test /
  tests / ci / meta) hạ xuống. FEATURE (feat / feature / add /
  stage / spec / stdlib / perf / opt / refactor) và UNKNOWN
  (không prefix được nhận — fail-closed) được gọi tên sha từng
  sha và cổng thoát 1.
- **Cổng diff** đi kèm: một commit với prefix fix mà thêm một file
  `std/` hay `core/`, giới thiệu một hàm public mới trong một
  module Halis, hay sửa SPEC.md được xếp lại vào FEATURE mà nó
  thực sự là — luật thông điệp trước, chứng từ của diff sau. Một
  trailer `Security:` được báo bên cạnh lớp (một FEATURE được đánh
  dấu vẫn là FEATURE); `--range A..B` phán mọi khoảng quản lý phát
  hành chỉ vào.

### 84.4. Bản ghi và luật công bố

- `hls-rc report` render **RC.md** tại gốc kho: ứng viên, anchor,
  bản đóng băng, bảng readiness, luật nhận, và con đường tới
  v1.0.0 đọc SỐNG từ chính các dòng roadmap. Bản render tất định
  theo anchor — không đồng hồ tường (ngày là ngày committer của
  anchor), không đường dẫn cây — và không bao giờ được sinh từ một
  thế giới mà marker đã dời qua anchor: bản ghi render tại bản
  phát hành của chính ứng viên, không phải sau tàu đã rời đi.
- `make rc-report-check` tái-dẫn-xuất bản được commit và từ chối
  trôi, gọi tên lệnh tái sinh — cùng luật công bố mà LTS.md sống
  dưới (§83): trang là một render, không phải một bản ghi nhớ.
- Cổng nghiệm thu (`make rc-acceptance`, chín section, 68 phép
  kiểm) lái CLI thật trên các repo git scratch thật — checklist hỏng
  từng luật một, hình dạng ngữ pháp từng hình, anchor được ghi và
  bảo vệ, cổng phán commit thật, render tất định và trôi-bị-từ-chối
  — và fixture corpus `tests/ok/feat_stage146_rc1.hls` ghim quy
  trình quyết định trong HLS thuần, byte-đồng-nhất trên trình
  thông dịch và native.

Ứng viên nhường bước cho lời hứa được công bố mà nó thừa hưởng:
chính sách LTS bắt đầu tại v1.0.0, và ngày `hls-lts init --tag
v1.0.0` chạy (Stage 150), các cửa sổ hỗ trợ của §83 trở thành
đồng hồ. Cho đến khi đó luật đóng băng trên đây là thứ duy nhất
đứng giữa cây và bản phát hành — và mọi dữ kiện trên trang bản
ghi được tái-dẫn-xuất theo yêu cầu.
