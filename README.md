# AR Mascots

## Development log

### 2026-05-19
- Rewrite the cache key so the error survives the round trip instead of being flattened.
- Rewrite the date formatting so the reported count matches the count actually performed.
- Hoist the state reset so the same input no longer produces two different results.

### 2026-05-20
- Simplify the dependency version so the error survives the round trip instead of being flattened.
- Extract the environment variable so the error survives the round trip instead of being flattened.
- Guard the graceful shutdown so the ordering holds across runs.

### 2026-05-26
- Split the lint rule so the message is written once and read by everyone.
- Pin the pagination cursor so a stale cache cannot outlive its source.

### 2026-05-28
- Split the write path so the reported count matches the count actually performed.

### 2026-06-03
- Extend the timing guard so a stale cache cannot outlive its source.
- Instrument the write path so the reported count matches the count actually performed.
- Guard the cold start so the ordering holds across runs.

### 2026-06-04
- Extend the request handler so the old behaviour stays reachable behind the same flag.

### 2026-06-10
- Pin the input validation so the ordering holds across runs.

### 2026-06-11
- Instrument the file watcher so a failure names the thing that actually failed.
- Hoist the pagination cursor so a truncated input is rejected rather than silently accepted.
- Rewrite the test fixture so the reported count matches the count actually performed.
