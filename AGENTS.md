# Agent notes for dart-udt

## Porting and compatibility

- Keep the default implementation pure Dart, with minimal dependencies. Any FFI must be optional.
- Port incrementally with line-by-line upstream traceability. Retain `lib/src/upstream_udt_comment/` reference scaffolds until the complete observable behavior has a typed replacement and deterministic tests, including error branches. Follow [translation status and retirement policy](doc/translation_status.md); maintain [C++ migration mappings](doc/migration.md) when public wrappers change. Explicitly document temporary scaffolding and outstanding parity in README and the port backlog.
- Preserve wire layout with explicit fixed-word constants and `ByteData` offsets; use immutable typed packet/header/payload wrappers and separate typed control variants rather than pointer aliases or dynamic maps.
- Use deterministic pure-Dart async primitives for upstream thread/lock semantics. Epoll permits one concurrent waiter per poll ID and completes it only once. Mixed local/system descriptor parity remains a tracked gap.
- Inject clocks, random sources, signals and side effects for timing, congestion control and protocol state. Model socket options, dual-stack, MTU, mobile constraints, lifecycle, transitions, fallback attempts, recovery and circuit-breaking before live integration. Preserve explicit required/optional option handling and shared typed runtime target boundaries.

## Tests and documentation

- Prefer fake clocks/event sources, protocol-state and codec tests without network/filesystem effects; cover upstream branch parity, RFC1321 MD5 vectors and incremental hashing, queue ordering/collisions, IPv4/IPv6 and cache/buffer transitions.
- Follow [trace-fixture provenance and versioning](doc/upstream_trace_fixture_corpus.md) for seeded impairments.
- Run `dart format .`, `dart analyze`, `dart test`. Analyze every push; heavier format/test/doc CI checks may depend on event/ref.
- Keep README centered on runnable `example/pub_quickstart.dart` and distinguish shipped features from outstanding parity. Prefer network-free examples unless live socket behavior is explicitly required.
