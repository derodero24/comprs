---
'@derodero24/comprs': patch
---

The native addons and the WebAssembly builds bundle zstd 1.6.0 (zstd-sys 2.2.0, zstd-safe 8.4.0, zstd 0.14.5), up from zstd 1.5.7. This release of the C library fixes bugs found in reports, among them one where streaming decompression of malformed data could expose uninitialized memory. The compression levels and their defaults are unchanged. The native addons also use napi 3.16.3, and the builds crc32fast 1.5.6.
