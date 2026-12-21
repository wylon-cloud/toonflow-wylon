# Changelog

[简体中文](CHANGELOG.zh-CN.md)

## 0.3.0

- Added MiniMax H3-Image-Biren for synchronous text-to-image generation with Wylon’s default settings.
- Qwen-Image-2.1 now defaults to synchronous generation. Both sync and async modes accept seeds from `0` to `4294967295`. Clear any old image negative prompt before generating. Synchronous image requests time out after 180 seconds.
- Retired Qwen-Image-2512 from the model picker. Select a new model explicitly for new images. Saved asynchronous tasks can still be rechecked.
- Ref2VA accepts video URLs without wired references through Toonflow’s “文生视频” mode, while keeping the Ref2VA model and reference-video payload. Native image/audio references continue to use mixed-reference mode and require a visual reference.
- Ref2VA checks the 12-file total across all references. The provider enforces the 64 MiB JSON request limit and uses decimal MB for image and audio input checks.
- Seed controls now cap values at `4294967295`. Inline `audio/wave` inputs are sent as `audio/wav`.
- Task queries and result downloads respect `Retry-After` on HTTP 429. Errors distinguish request rate from concurrency limits and show the affected input positions when provided.
- Corrected provider updates to use the existing provider’s code editor, and named the “复查任务” action for resuming accepted tasks without another generation.
- Rejects configured API keys reflected in result-download or reference-image URLs before fetching, and rejects credential-bearing task IDs before saving or polling. Error redaction covers task prefixes and recognizable encoded credentials.
- The optional host-patch script writes paths and diagnostics as UTF-8, including Unicode paths under redirected output.

## 0.2.0

- Standalone provider for Toonflow v2.0.10 with Qwen Image 2512/2.1 and MiniMax H3/Ref2VA, native binary results, image/audio references and public HTTPS video references.
- Standardized owned names and version-2 `task_id` recovery records while retaining version-1 recovery and exact host/Wylon protocol contracts. Generation POSTs are never automatically retried.
- Windows and macOS installation guidance, cross-platform Python tooling, Unicode paths, LF checksums and reparse-point protection.
- Optional version-guarded native reference-picker patch, bilingual installation and usage guides, and source packaging that excludes verification fixtures and credentials.
- MIT licensed; upstream HBAI-Ltd notices retained.
