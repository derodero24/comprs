---
"@derodero24/comprs": patch
---

The Linux musl builds now allocate with mimalloc 3 (the `mimalloc` crate 3.7.3) instead of mimalloc 2. Throughput on Alpine is unchanged, and loading the addon with the local-dynamic TLS model still works.
