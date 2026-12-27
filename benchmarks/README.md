# Measure Halis

[Tiếng Việt](../docs-vi/benchmarks/README.md)

Measure the part you intend to change. `hlc` emission time, the system C compiler's build time, and the resulting program's runtime answer different questions.

## Run a workload

From the repository root:

```sh
make bootstrap
make bin/hls-bench
bin/hls-bench --native benchmarks/regression_watch.hls
bin/hls-bench --native benchmarks/e2e_watch.hls
```

The regression suite covers small operations such as integer loops and list updates. The end-to-end suite exercises workloads such as JSON parsing, sorting, and a prime sieve. `hls-bench` reports medians from repeated samples. Standalone programs such as [`sieve.hls`](sieve.hls), [`json_bench.hls`](json_bench.hls), and [`conc_bench.hls`](conc_bench.hls) can also be run with `make run F=benchmarks/sieve.hls` (substitute the workload path).

| Question | Target |
| --- | --- |
| Did a native workload get slower? | `make perf` |
| Did compilation take longer? | `make ctime` |
| Did emitted C or the native binary grow? | `make size` |
| Does resident memory stay flat across repeated work? | `make mem` |

For the numbered results and their original methodology, see the [November 2026 campaign record](campaign-2026-11.md). Those measurements belong to the commits named in the report.

## Text workloads

[`text_spans.hls`](text_spans.hls) isolates text allocation in JSON and CSV. Each codec run processes 1,500 values with long plain spans, plus quotes or newlines. The repetition workload builds a 200,000-byte string 64 times. Build the benchmark once in each checkout, copying the same workload source to both:

```sh
bin/hlc benchmarks/text_spans.hls bin/text_spans.c
cc -O2 -o bin/text_spans bin/text_spans.c -lm -pthread
bin/text_spans json-decode
```

In a December 2026 comparison against `b1cc48c` on Windows Server x64 (Xeon Platinum 8171M, MinGW GCC 16.2), the median of nine alternating runs including process startup was:

| Workload | Before | After |
| --- | ---: | ---: |
| JSON decode | 1,767 ms | 56 ms |
| JSON encode | 1,675 ms | 45 ms |
| CSV decode | 2,432 ms | 43 ms |
| CSV encode | 1,723 ms | 32 ms |
| `str_repeat` | 314 ms | 32 ms |

Checksums agreed in each pair. These cases stress long strings; they do not represent a general speedup for every JSON or CSV input.

### Streaming JSON and string splitting

Run `bin/text_spans json-stream` to read 1,500 long JSON strings with embedded escapes through `JsonReader`. Run `bin/text_spans split` to split a roughly 66 KB string on `::` 1,500 times. Against `eb86f1a`, on Windows Server x64 (Xeon Platinum 8171M, MinGW GCC 16.2, `-O2`), the median of 11 alternating runs, including process startup, was:

| Workload | Before | After |
| --- | ---: | ---: |
| `json-stream` | 1,541 ms | 74 ms |
| `split` | 467 ms | 115 ms |

Both workloads produced the same checksums in both revisions. The split result applies to sparse separators in long strings.

### ASCII case conversion and substring counting

[`scan.hls`](strings/scan.hls) runs each scan over a 32 KiB string 128 times. Copy it to both checkouts and build it with `bin/hlc benchmarks/strings/scan.hls bin/str_scan.c` followed by `cc -O2 -o bin/str_scan bin/str_scan.c -lm -pthread`. Pass the workload name to `bin/str_scan`.

Against `408c196`, on the same Windows Server x64 host and toolchain, the median of 11 alternating runs (including startup) was:

| Workload | Before | After |
| --- | ---: | ---: |
| `lower-sparse` (one change every 1,024 bytes) | 681 ms | 28 ms |
| `lower-dense` (every byte changes) | 721 ms | 719 ms |
| `upper-unchanged` (already uppercase) | 693 ms | 18 ms |
| `count-prefix` (129-byte needle with a repeated prefix) | 422 ms | 31 ms |
| `count-byte` (single-byte needle) | 432 ms | 12 ms |

Checksums matched for all five workloads.

## Parse from pre-lexed tokens

[`parse_tokens.hls`](front_end/parse_tokens.hls) lexes one file, then parses its tokens 100 times. It reports the total number of expression nodes. Copy the benchmark to both checkouts and use the same input file for each binary:

```sh
bin/hlc benchmarks/front_end/parse_tokens.hls bin/parse_tokens.c
cc -O2 -o bin/parse_tokens bin/parse_tokens.c -lm -pthread
bin/parse_tokens /path/to/baseline/src/hlc/runtime.hls
```

On the same host and with the same measurement setup, parsing took 2,357 ms before and 2,307 ms after, with 1,321,500 expression nodes in both runs. Full C emission for `src/hlc.hls` stayed within about 1% of baseline across two runs of the comparison; the parser measurement isolates a smaller part of that work.

## Dense ASCII case conversion

Build [`scan.hls`](strings/scan.hls) in both checkouts as above. Against `e18c4af`, on Linux x86-64 (Intel Xeon, GCC 14.2, `-O2`), the median of interleaved runs was:

| Workload | Before | After |
| --- | ---: | ---: |
| `lower-dense` | 227 ms | 5.7 ms |
| `lower-sparse` | 4.1 ms | 4.0 ms |
| `upper-unchanged` | 2.3 ms | 2.3 ms |
| `count-prefix` | 9.3 ms | 9.3 ms |
| `count-byte` | 2.3 ms | 2.3 ms |

Checksums matched in both revisions. The conversion no longer builds one string per changed byte: it reuses one string per distinct converted byte, appends into a single buffer, and emits a run of the same letter through `str_repeat`, which is what removes the cost of a long run of one letter. On mixed text where neighbouring bytes differ the two revisions time the same.

## Byte codecs

Build [`codec.hls`](strings/codec.hls) in both checkouts:

```sh
bin/hlc benchmarks/strings/codec.hls bin/codec.c
cc -O2 -o bin/codec bin/codec.c -lm -pthread
bin/codec base64 4
bin/codec hex 4
```

The workload encodes and decodes one MiB that covers every byte value, four rounds. Against `e18c4af`, on the same host and toolchain, the median of 7 interleaved runs was:

| Workload | Before | After |
| --- | ---: | ---: |
| `base64` | 546 ms | 229 ms |
| `hex` | 721 ms | 304 ms |

Checksums matched in both revisions. The encoders and decoders keep one string per distinct output byte (`str_byte_unit`) instead of calling `chr` per byte; the remaining cost is one list push per byte and the final join.

## Integer sorting

Build [`sort_int.hls`](collections/sort_int.hls) in both checkouts:

```sh
bin/hlc benchmarks/collections/sort_int.hls bin/sort_int.c
cc -O2 -o bin/sort_int bin/sort_int.c -lm -pthread
bin/sort_int ordered
```

The benchmark sorts 16,385 integers 96 times, except `small-random`, which sorts 512 integers 3,072 times. The `nearly-ordered` input has its last element out of order. Against `e0d11ee`, on the same Windows Server x64 host with MinGW GCC 16.2 (`-O2`), the median of 11 alternating runs including startup was:

| Workload | Before | After |
| --- | ---: | ---: |
| `ordered` | 149 ms | 29 ms |
| `nearly-ordered` | 156 ms | 148 ms |
| `random` | 291 ms | 289 ms |
| `small-random` | 143 ms | 117 ms |

Checksums matched in both revisions.

The `full-width` and `cutoff-full-width` modes exercise signed values across the 64-bit range. The latter sorts 4,096 integers 384 times, at the size where the standard-library sort starts using radix passes.

Against `2c39c83`, the updated benchmark produced the following medians over 11 interleaved runs with the same Windows toolchain. Checksums matched in both revisions.

| Workload | Before radix passes | After |
| --- | ---: | ---: |
| `ordered` | 30 ms | 30 ms |
| `nearly-ordered` | 144 ms | 85 ms |
| `random` | 310 ms | 100 ms |
| `small-random` | 136 ms | 122 ms |
| `full-width` | 291 ms | 133 ms |
| `cutoff-full-width` | 209 ms | 89 ms |

## Checked list access

Build [`sieve.hls`](sieve.hls) in both checkouts and run the same workload:

```sh
bin/hlc benchmarks/sieve.hls bin/sieve.c
cc -O3 -o bin/sieve bin/sieve.c -lm -pthread
bin/sieve 5000000 20
```

On Windows Server x64 (Xeon Platinum 8171M, MinGW GCC 16.2), the median wall time of 11 interleaved runs fell from 1,146 ms at `2fe8b7e` to 1,017 ms. Both builds produced the count checksum `6970260`. The sieve exercises checked `list[bool]` reads and writes.

## Integer remainder

Build [`remainder.hls`](arithmetic/remainder.hls) in both checkouts:

```sh
bin/hlc benchmarks/arithmetic/remainder.hls bin/remainder.c
cc -O3 -o bin/remainder bin/remainder.c -lm -pthread
bin/remainder positive 80000000
bin/remainder mixed 80000000
```

Against `7f9f4e5`, on Windows Server x64 (Xeon Platinum 8171M, MinGW GCC 16.2), the median of 11 interleaved runs was:

| Workload | Before | After |
| --- | ---: | ---: |
| `positive` (dependent nonnegative recurrence) | 284 ms | 258 ms |
| `mixed` (a scan of positive and negative dividends) | 121 ms | 128 ms |

Both checksums matched. The optimization lowers latency on the dependent recurrence; the mixed-sign scan took longer on this host. A separate nine-sample `-O2` run measured 290 → 265 ms for `positive` and 154 → 156 ms for `mixed`.

## Compare two revisions

Build both revisions with the same compiler, optimization flags, target features, and workload. Compare the program outputs first. Time the compiled programs separately from compilation, alternate which revision runs first, and report the median and sample count. Keep the workload input and host information with the result so someone else can repeat the comparison.
