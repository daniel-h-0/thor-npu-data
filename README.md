# Thor NPU Kit — Community Hardware & Benchmark Dataset

Opt-in, anonymized compatibility checks and Hexagon V73 NPU benchmark summaries contributed by handheld owners via [Thor NPU Kit](https://github.com/daniel-h-0/thor-npu-kit).

- **Live dashboard:** https://daniel-h-0.github.io/thor-npu-data/
- **Primary dataset (AYN Thor):** [`data/thor-reports.jsonl`](data/thor-reports.jsonl) · [`data/thor-reports.csv`](data/thor-reports.csv)
- **Secondary dataset (other arm64 Android devices):** [`data/other-devices.jsonl`](data/other-devices.jsonl) · [`data/other-devices.csv`](data/other-devices.csv)
- **Aggregated stats:** [`data/summary.json`](data/summary.json)

## Privacy, Anonymization & Schema

Every entry conforms to [`schema/report-v1.schema.json`](https://github.com/daniel-h-0/thor-npu-kit/blob/main/schema/report-v1.schema.json) and follows the policy in [`docs/PRIVACY.md`](https://github.com/daniel-h-0/thor-npu-kit/blob/main/docs/PRIVACY.md):

- Built on-device by a strict allow-list serializer — raw logs, serial numbers, accounts, file paths, install tokens, `Lossless.dll`, screenshots, IP addresses, and exact tensor die coordinates are never included.
- Duplicate prevention uses a private server-peppered hash of Android's app-scoped ID (`ANDROID_ID`) on the intake worker so repeat runs enrich one unit in place rather than duplicating counts; no hash is ever exported to this repository.
- Every incoming batch lands via Pull Request for review before merging into `main` and deploying to GitHub Pages.

## Caveats

Volunteer reports are self-selected and may not mirror the full shipped hardware population (for example, rooted vs. stock firmware ratios). Benchmark timings reflect controlled synthetic scenes (1080p LSFG motion estimation and 540p -> 1080p QNN upscaling) rather than end-to-end game latency.

## Licence

All dataset files under `data/` are dedicated to the public domain under **CC0 1.0 Universal** (`LICENSE`).
