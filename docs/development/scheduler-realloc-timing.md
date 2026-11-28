# Measure scheduler reallocation time

Set `LLAMA_SCHED_REALLOC_TIMING=1` before you start a llama.cpp process. For example, in PowerShell:

```powershell
$env:LLAMA_SCHED_REALLOC_TIMING = "1"
llama-server -m model.gguf
```

Only the value `1` enables timing. Remove the variable to restore the default. Each microbatch that enters the graph reallocation path can emit an info log line that starts with `sched_realloc_timing:`.

| Field | Meaning |
| --- | --- |
| `pos_first`, `n_tokens` | First position and token count for the microbatch. A missing position gives `-1`. |
| `backend_changed`, `size_changed` | A backend buffer type changed, or the graph size changed, respectively. |
| `sync_us` | Wall time on the host while it waits for all scheduler backends. The wait can include work that the GPU started earlier. |
| `reserve_us` | Host time in the graph buffer reservation call. |
| `alloc_us` | Host time in the allocation retry after reservation. |
| `ok` | Allocation succeeded (`1`) or failed (`0`). |

All durations use microseconds. A phase that did not run has a value of `-1`. A successful first allocation emits no record. The three intervals exclude the first allocation attempt, graph splitting, and log output. They occur inside the request wall time. Adding them to prompt time would count that time twice.

To measure prompt processing, start with an empty slot. Select records for the request before its first generated token. Exclude startup, warmup, and later token generation. With multiple slots, positions alone cannot identify a request.
