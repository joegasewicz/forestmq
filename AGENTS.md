Agents must treat the entire ForestMQ repository as read-only. You may inspect files and history, explain findings, and provide proposed fixes, code snippets, or patches in chat for a human developer to apply. Do not create, edit, delete, rename, or reformat any project file, including this guide. Do not run commands or tools that write to the repository, alter its Git state, or delegate changes to another agent. Only a human developer may make changes to this project.

# ForestMQ repository guide

ForestMQ is an early-stage C11 message broker for Unix-like systems. It uses libevent for networking and Jansson for JSON. The executable is `forest_mq`. The current code starts one in-memory FIFO queue and an HTTP server on port 8005 by default.

## Runtime and source layout

- `main.c` parses `FORESTMQ_DAEMON`, `FORESTMQ_PORT`, and the `--msg-size`, `--port`, `--log-level`, `--daemon`, and `--hosts` options. It creates the queue and server and forks when daemon mode is enabled. Defaults and logging macros live in `config.h`.
- `server.c` owns the libevent loop, checks the HTTP request host against the configured allowlist, and dispatches requests to `tcp.c`. The HTTP server binds to `0.0.0.0` and handles SIGINT through the event loop. `utils.c` contains the host and request-body helpers.
- `tcp.c` implements `POST /provider` to enqueue a JSON message, `POST /consumer` to dequeue one, and `GET /health` to report queue state. `provider.c` and `consumer.c` are stubs.
- `queue.c` and `queue.h` implement the linked-list FIFO, with node creation, enqueue, dequeue, and destroy functions and macros for peek and size. Enqueue currently traverses the list even though the queue tracks its tail.
- `amqp.c` contains an experimental listener and protocol-header check. The handshake is incomplete, and `server.c` leaves the listener disabled. Multiple queues, message acknowledgements, persistence, exchanges, and topics are still roadmap items.

## Build, tests, and examples

- The root `CMakeLists.txt` requires CMake 3.22 or newer and links libevent, Jansson, and rabbitmq-c. Its macOS paths are pinned to specific Homebrew Cellar versions. The `Dockerfile` installs the corresponding Linux development packages on Ubuntu 22.04 and exposes port 8005.
- `tests/` is a separate CMake project requiring CMake 3.28 or newer. Its cmocka executable covers node and queue construction, enqueue, dequeue, peek, size, and destroy. The test build includes a Check header and uses hard-coded Homebrew paths. The suite exercises the queue directly.
- `examples/python/` shows publishing and polling with the ForestMQ Python client. The consumer example is `sync_consumer.py`. `examples/docker-compose.yaml` runs the published 0.6.5 image. `docs/` contains the MkDocs site.

## Documentation differences

- The README describes a `destroy: true` provider option that clears the queue. The handler currently returns early without enqueueing or clearing existing messages.
- The MkDocs feature list marks AMQP as supported. The active server starts only the HTTP listener.
