# Chính sách hỗ trợ dài hạn — Halis (HLS)

> **Bản gốc tiếng Anh:** [`../LTS.md`](../LTS.md).

Được tạo ra từ các hằng số trực tiếp của `tools/hls-lts.hls` —
tài liệu này được render, không được bảo trì. Không chỉnh sửa thủ công;
tạo lại nó với `bin/hls-lts policy --out
LTS.md`. `make lts-policy-verify` tái tạo lại bản đã commit
dựa trên cùng một render và từ chối sự chênh lệch — các số dưới đây
là các số mà các gate thực thi, hoặc cây sẽ nói không.

## Lời hứa

Mỗi dòng LTS mà dự án mở ra sẽ có **3 năm hỗ trợ sửa lỗi**
và **5 năm hỗ trợ bảo mật**, được tính từ ngày bản phát hành cơ sở được cắt. 2 năm cuối cùng của một dòng 5 năm là chỉ bảo mật: sau kỷ niệm lần thứ ba, một bản sửa lỗi thông thường sẽ bị từ chối trên dòng ngay cả khi đó là một bản sửa hoàn hảo, và sau lần thứ năm, dòng đó sẽ chết và không nhận bất cứ thứ gì. Một lời hứa được xuất bản mà một công cụ không thể đọc được là văn bản; lời hứa này là toán học (`hls-lts window`), nó được thực thi tại nơi một thay đổi sẽ vào nhánh (`hls-lts backport`, `hls-lts
tag-patch`), và nó kiểm tra lịch sử sau khi sự việc đã xảy ra (`hls-lts
audit`).

## Dòng, và ngày nó được đo lường từ

Một dòng LTS là một major.minor — `1.0` là dòng của `v1.0.0`,
`v1.0.1`, `v1.0.2` và mọi bản patch sau đó. Cửa sổ thuộc về DÒNG, không phải mỗi bản patch: nó được đo lường từ ngày commit của bản phát hành cơ sở (`vMAJOR.MINOR.0`'s commit), và mọi bản patch trên dòng đều nằm trong cùng một cửa sổ. Một dòng sinh muộn không nhận một cửa sổ muộn; một bản patch cắt muộn không kéo dài cửa sổ. `hls-lts init --tag vX.Y.0` khai báo dòng; `hls-lts window` đọc nó, với `--at` để ghim ngày luật được xét (mặc định: hôm nay) — cùng một luật, vào bất kỳ ngày nào.

## Ba giai đoạn

| giai đoạn | ngày | những gì có thể được đưa vào dòng |
|-------|------|----------------------------|
| `active` | base → base +3 năm | bất kỳ BUGFIX backport và chores nào |
| `security` | base +3 → +5 năm | SECURITY-marked BUGFIX backports và chores |
| `eol` | quá base +5 năm | không gì cả — một dòng chết không nhận bất cứ thứ gì |

Ngày horizon thuộc về giai đoạn nó đóng: hỗ trợ chạy THROUGH kỷ niệm, vì vậy ngày sinh nhật thứ ba là ngày hỗ trợ đầy đủ cuối cùng và ngày sau đó là chỉ bảo mật; ngày sinh nhật thứ năm là ngày được hỗ trợ cuối cùng và ngày sau đó là kết thúc vòng đời.

## Luật lịch

`base + N năm` là cùng tháng và ngày — một kỷ niệm, không phải một số ngày cố định. Ngày 29 tháng 2 bị giới hạn ở ngày 28 khi năm mục tiêu không phải là năm nhuận (một dòng sinh 2024-02-29 được sửa lỗi đến 2027-02-28). Chính sách nói về ngày: mỗi ngày là một ngày lịch, được đọc từ timestamp committer của git — cùng đồng hồ mà các luật hạ cánh đã đọc.

## Điều gì làm một bản sửa lỗi trở thành bản sửa bảo mật

Một dòng `Security: <reason>` trong tin nhắn commit (một CVE id, một mức độ nghiêm trọng một từ, một câu — bất cứ thứ gì không rỗng). Tên khớp không phân biệt chữ hoa chữ thường, dòng đầu tiên quyết định, và một giá trị rỗng không phải là một đánh dấu. Fail-closed, như mọi thứ trong chính sách này: **không có trailer, không có tuyên bố bảo mật** — một bản sửa không được đánh dấu là một bản sửa thông thường, và một bản sửa thông thường không được đưa vào dòng chỉ bảo mật. Trailer là một dòng của tin nhắn, bất cứ nơi nào nó đứng; `hls-lts classify` báo cáo đánh dấu bên cạnh lớp (một FEATURE được đánh dấu vẫn là FEATURE, và vẫn bị từ chối — đánh dấu là một sự thật về một bản sửa, không phải một khóa vượt qua luật lớp).

## Công cụ từ chối những gì

- `backport` trong giai đoạn `security`: một BUGFIX thông thường bị từ chối với giai đoạn và cả hai horizon được đặt tên; trong `eol`,
  mọi thứ đều bị từ chối — dòng chết không nhận chores nào cả.
- `tag-patch` sau kết thúc vòng đời: không bản phát hành nào được cắt từ một dòng chết. Trong giai đoạn `security` một bản phát hành phải mang ít nhất
  một security backport kể từ tag trước đó — một bản phát hành chỉ chores là cách một dòng bảo mật giả vờ còn sống.
- `audit`: lịch sử được xét vào ngày nó hạ cánh. Một backport
  đến trong giai đoạn bảo mật mà không có đánh dấu, bất kỳ commit nào sau kết thúc vòng đời, và bất kỳ tag nào được cắt từ một commit có ngày sau kết thúc vòng đời đều là vi phạm, được đặt tên sha bởi sha.

## Mối quan hệ với chính sách nhánh

Đây là chiều thứ hai của chính sách Stage 132, không phải một cái mới. `halis-lts-1` giữ tên và khai báo của nó; luật cửa sổ được suy ra từ base tag sống trên mỗi lần chạy và không thêm trạng thái. Stage 132 nói WHAT có thể được đưa vào một nhánh LTS (chỉ backport, chỉ patch, fail-closed); chính sách này nói WHEN — cùng một dòng, với một ngày sinh và một ngày chết.

## Khi nó bắt đầu

Chính sách bắt đầu tại v1.0 — một LTS trước v1.0 là một mâu thuẫn. Cho đến khi dòng LTS đầu tiên được khai báo, tài liệu này là lời hứa; ngày `hls-lts init --tag v1.0.0` chạy, nó trở thành đồng hồ. Các gate chứng minh luật trong thời gian này trên các dòng thử nghiệm với ngày sinh được tạo ra (`make lts-policy-acceptance`),
vì vậy việc thực thi được thử nghiệm trước khi nó bao giờ cần thiết.
