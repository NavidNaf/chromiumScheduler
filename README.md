# chromiumScheduler

Selected Chromium source files for studying GPU/WebGL scheduling. Paths below are relative to `chromium-webgl-scheduling/`; related `.cc` and `.h` files are grouped together.

| Tier | Files | Scheduling role |
|---|---|---|
| 1: Main policy | `gpu/command_buffer/service/scheduler.{cc,h}` | Selects eligible sequences, compares priority then task order, and manages yielding and execution. |
| 2: Direct support | `gpu/command_buffer/common/scheduling_priority.h` | Defines high, normal, and low priorities. |
| 2 | `gpu/command_buffer/service/task_graph.{cc,h}` | Maintains task queues, dependencies, and continuations. |
| 2 | `gpu/command_buffer/service/sync_point_manager.{cc,h}` | Tracks synchronization, readiness, and order numbers. |
| 2 | `gpu/ipc/service/command_buffer_stub.cc`, `gpu_channel.cc` | Checks yielding, adjusts priorities for waits, and routes work to sequences. |
| 2 | `gpu/command_buffer/service/scheduler_sequence.{cc,h}`, `scheduler_task_runner.{cc,h}` | Wraps scheduler sequences and task submission. |
| 2 | `gpu/command_buffer/service/scheduler_unittest.cc` | Tests priority, ordering, dependencies, and yielding. |
| 3: Execution and context | `gpu/command_buffer/service/command_buffer_service.{cc,h}` | Processes command batches and enforces pauses. |
| 3 | `services/viz/public/cpp/gpu/context_provider_command_buffer.cc` | Creates WebGL contexts with stream ID 0 and normal priority. |
| 3 | `gpu/ipc/client/command_buffer_proxy_impl.cc`, `gpu/ipc/service/gles2_command_buffer_stub.cc` | Passes initialization settings and connects WebGL to command-buffer execution. |
| 3 | `gpu/config/gpu_finch_features.{cc,h}` | Configures command-batch size, affecting yield-check frequency. |
| 3 | `gpu/command_buffer/service/sequence_id.h` | Defines sequence identifiers. |
| 3 | `content/renderer/renderer_blink_platform_impl.cc` | Provides the renderer-side WebGL context entry point. |
| 3 | `docs/gpu/sync_token_internals.md` | Documents synchronization and cooperative scheduling. |

The root `.gitignore` excludes common OS metadata, editor files, local environment files, caches, logs, and build artifacts.

![Chromium WebGL scheduling connections](chromium-webgl-connections-clear.png)
