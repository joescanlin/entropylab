# EntropyLab

Live workbench: https://joescanlin.github.io/entropylab/

EntropyLab is a client-side compression diagnostic tool for sensor telemetry and text wire formats (`Sensor/ADC`, `JSON`, `SVG`, `NDJSON`, `CSV`, and `GeoJSON`). It visualizes live LZ77 sliding-window backreferences, Canonical Huffman bit costs, 12-bit LZW dictionaries, and native browser `CompressionStream('gzip')` byte counts.

## Motivation

Most pipelines serialize records first and pipe the bytes blindly into `gzip`. When bandwidth or flash storage becomes expensive, teams often migrate to heavier codecs such as `brotli -q 11` or binary schemas.

Sparked by [jordanful/supergif](https://github.com/jordanful/supergif) (which reduced GIF sizes by 26% to 32% inside standard 1989 GIF89a by guiding pixel choices with LZW bit cost), EntropyLab tests that same principle on everyday telemetry and wire formats.

## Spotlight Finding: 50Hz 4-Channel Sensor Burst

A 2.4-second burst of 120 readings sampled at `50 Hz` across 4 multiplexed microcontroller ADC channels takes `8,851 B` as arrival-ordered JSON:

- **Unshaped JSON + `gzip`:** `1,014 B`
- **Unshaped JSON + `brotli -q 11`:** `571 B`
- **Channel-grouped integer deltas + 1996 `gzip`:** `231 B` (`77.2%` smaller than naive `gzip`, `59.5%` smaller than `brotli -q 11`, and `100%` lossless)

Because `brotli -q 11` requires megabytes of ring-buffer RAM, it cannot run on bare-metal `STM32`, `ESP32`, or `nRF52` firmware. De-interleaving channels and taking integer deltas requires ~15 lines of zero-malloc C, enabling a `32 KB` `DEFLATE` encoder (`miniz`) to outperform server-grade `brotli -q 11` by `60%` while cutting cellular/satellite radio TX airtime and flash wear by `4x`.

## Benchmarks Across 6 Formats (100% Lossless in Tier 2)

| Format (100-120 items) | Raw | Naive Gzip | Brotli -q 11 | Tier 1 Gzip (0 Client Code) | Tier 2 Gzip (LZ77 Envelope) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 4-Ch Sensor / ADC Burst (50Hz) | 8,851 B | 1,014 B | 571 B | 1,036 B | **231 B** (-60% vs Br11) |
| SVG Vector Path (120 vertices) | 2,267 B | 519 B | 458 B | **215 B** (-53% vs Br11, native `l`) | 244 B |
| JSON API Array (120 objects) | 9,832 B | 632 B | 418 B | 590 B | **262 B** (-37% vs Br11) |
| CSV Time-Series (120 rows) | 3,877 B | 573 B | 374 B | 538 B | **270 B** (-28% vs Br11) |
| NDJSON Server Logs (100 events) | 9,349 B | 600 B | 422 B | 563 B | **324 B** (-23% vs Br11) |
| GeoJSON LineString (120 GPS pts) | 2,897 B | 890 B | 593 B | 763 B (5-dec trim) | **486 B** (-18% vs Br11) |

## Test Your Own Files

Open https://joescanlin.github.io/entropylab/ and drop any local `.json`, `.jsonl`, `.csv`, `.geojson`, or `.svg` file into the buffer. Everything runs locally in browser memory with zero network uploads.
