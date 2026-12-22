# Codebase Change Statement: sing

**Current Codebase:** `zhfreal/sing` (`dev-possible-patched`)  
**Original Upstream Baseline:** `MetaCubeX/sing` (Branch `dev-possible`, Tag `v0.5.9`, Commit `d9dc96d1ce3ac4f2c2fe0596bdec36137f9a18b9`)  
**Repository Location:** `./sing-mine`  
**Supported Targets:** Windows (`386`, `amd64`, `arm64`), Linux (`386`, `amd64`, `arm` `GOARM=5,6,7`, `arm64`), macOS (`darwin/amd64`, `darwin/arm64`)

---

### Executive Summary

This document describes the complete delta between `zhfreal/sing` and the upstream baseline `MetaCubeX/sing @ v0.5.9` (`d9dc96d1ce3ac4f2c2fe0596bdec36137f9a18b9`).

The modifications focus on concurrency safety, resource cleanup, protocol/cryptographic hardening, bounded wire parsing, Windows `wininet` pointer liveness, and dependency alignment (`go 1.26.0`, `github.com/stretchr/testify v1.12.1`, `golang.org/x/sys v0.50.0`).

---

## New Features

None beyond upstream `MetaCubeX/sing @ v0.5.9`.

---

## Bugfixes

### 1. Constant-Time Credential Verification (`common/auth/auth.go`)
* Replaced non-constant-time slice membership lookup in `(*Authenticator).Verify` with `subtle.ConstantTimeCompare`, accumulating match status across all passwords registered for a username to prevent timing side-channels.

### 2. Buffer Pool & Unsafe Pointer Safety (`common/buf/alloc.go`, `common/cond.go`)
* Added lower-bound capacity guard `cap(buf) < 64` (alongside `cap(buf) > 65536`) in `(*defaultAllocator).Put`, preventing bit-shift index underflow and panics when callers pass undersized or nil slices.
* Removed the intermediate `uintptr` conversion in `Dup` (`common/cond.go`) so `*(*T)(unsafe.Pointer(&obj))` complies with Go `unsafe.Pointer` rules and passes `go vet`.

### 3. Bounded Varint/String Decoding & Encoding (`common/rw/varint.go`)
* Added `MaxVStringLen` (1 MiB) and `ReadVStringLimit(reader, maxLen)` as the default bound for `ReadVString`, rejecting oversized or negative-cast varint lengths (`length > uint64(maxLen) || length > math.MaxInt`) before allocation.
* Extended `UvarintLen` to return 9 and 10 bytes for values `>= 1<<56`, and sized the stack buffer in `WriteUVariant` to `[binary.MaxVarintLen64]byte` to prevent slice-bounds panics on 64-bit values.

### 4. Connection Cache & Packet Binding Safety (`common/bufio/cache.go`, `common/bufio/bind.go`, `common/bufio/bind_wait.go`)
* Updated `(*CachedConn).WriteTo` to unconditionally release `c.buffer` (`DecRef()`, `Release()`, `c.buffer = nil`) and return the written byte count even when writing the cached prefix fails.
* Added `NewServerPacketConnWithSource(conn, expectedSource)` to filter incoming UDP packets by source IP, and converted `serverPacketConn.remoteAddr` to `atomic.Pointer[M.Socksaddr]` to eliminate data races across concurrent reads and writes.
* Updated `(*serverPacketReadWaiter).WaitReadBuffer` to release buffers from disallowed sources and update `remoteAddr` atomically.

### 5. UDP NAT Capacity, Concurrency & Shutdown Cleanup (`common/udpnat/service.go`)
* Bounded default NAT table capacity via `defaultMaxNATEntries` (4096) in `New` / `NewWithSize`.
* Synchronized `conn.source` and `conn.closed` with `sourceMu` (`WritePacket` returns `io.ErrClosedPipe` and releases the buffer if `source == nil`), converted `conn.localAddr` to `atomic.Pointer[M.Socksaddr]`, made packet enqueueing in `NewContextPacket` non-blocking with cancellation/drain guards so stalled entries drop packets cleanly and release buffers, and drained `c.data` in `Close()`.

### 6. NTP Validation, Concurrency & Resource Cleanup (`common/ntp/ntp.go`, `common/ntp/service.go`)
* Updated `Exchange` to honor `ctx.Deadline()`, verify `response.OriginTime == request.TransmitTime` and `response.getMode() == server`, and call `parsed.Validate()` before returning parsed time responses.
* Updated `(*Service).Close` to unregister `s.pauseCallback` from `pause.Manager`, and converted `Service.clockOffset` to `atomic.Int64` to eliminate data races between sync updates and `TimeFunc()`.

### 7. HTTP & SOCKS Protocol Hardening (`protocol/http/addr.go`, `protocol/http/handshake.go`, `protocol/socks/handshake.go`, `protocol/socks/packet.go`, `protocol/socks/packet_vectorised.go`, `protocol/socks/packet_wait.go`)
* Updated `http.SourceAddress` to parse `request.RemoteAddr` directly without trusting unverified `X-Forwarded-For` headers (moving forwarded-header parsing to explicit `SourceAddressFromForwarded`).
* Updated `http.HandleConnection` to decode Basic credentials with `base64.StdEncoding.DecodeString` and check decode errors, strip `Proxy-Authorization` and `Proxy-Connection` on Upgrade requests, close pipe connections on Upgrade write/copy errors, close `response.Body` via `defer` in `handleHTTPConnection`, and redact plaintext passwords and raw `Proxy-Authorization` headers from authentication errors.
* Updated `socks.HandleConnection0` to return an error immediately after sending `AuthTypeNoAcceptedMethods`, bind UDP Associate sockets to the TCP client's source IP via `bufio.NewServerPacketConnWithSource`, and omit plaintext passwords from SOCKS5 auth errors.
* Updated `AssociatePacketConn` (`ReadFrom`, `ReadPacket`, `WaitReadPacket`) to reject non-zero SOCKS5 `FRAG` fields (`!= 0`) with `ErrInvalidPacket`, and converted `remoteAddr` to `atomic.Pointer[M.Socksaddr]`.

### 8. Windows `wininet` Pointer Liveness (`common/wininet/wininet_windows.go`)
* Passed `lpBuffer` as `unsafe.Pointer` into `internetSetOption` (converting to `uintptr` directly inside `syscall.SyscallN`), guarded empty `options` in `setOptions`, and retained `options`, `&optionList`, `proxyPtr`, and `bypassPtr` via `runtime.KeepAlive` across `InternetSetOptionW` so Go's garbage collector cannot reclaim option slices or UTF-16 buffers stored as `uintptr` before the Win32 call completes.

---

### Modified and Added Files Matrix

| File Path | Status | Category | Summary of Delta Relative to Upstream `v0.5.9` (`d9dc96d1`) |
| :--- | :--- | :--- | :--- |
| `common/auth/auth.go` | **Modified** | Bugfix | Constant-time password verification with `subtle.ConstantTimeCompare`. |
| `common/auth/auth_security_test.go` | **Added** | Testing | Regression tests for constant-time auth verification. |
| `common/buf/alloc.go` | **Modified** | Bugfix | Lower capacity guard `cap(buf) < 64` in `defaultAllocator.Put`. |
| `common/buf/alloc_security_test.go` | **Added** | Testing | Regression tests for invalid buffer capacities in `buf.Put`. |
| `common/bufio/bind.go` | **Modified** | Bugfix | `NewServerPacketConnWithSource` source filtering and atomic `remoteAddr`. |
| `common/bufio/bind_wait.go` | **Modified** | Bugfix | Source filtering and buffer release in `serverPacketReadWaiter.WaitReadBuffer`. |
| `common/bufio/cache.go` | **Modified** | Bugfix | Unconditional buffer release and byte-count return on error in `CachedConn.WriteTo`. |
| `common/bufio/cache_security_test.go` | **Added** | Testing | Regression tests for `CachedConn.WriteTo` error propagation and buffer release. |
| `common/cond.go` | **Modified** | Bugfix | Direct `unsafe.Pointer(&obj)` dereference in `Dup` without intermediate `uintptr`. |
| `common/ntp/ntp.go` | **Modified** | Bugfix | Context deadline propagation, `OriginTime`/mode verification, and `Validate()` check. |
| `common/ntp/ntp_security_test.go` | **Added** | Testing | Regression tests rejecting spoofed/invalid NTP responses. |
| `common/ntp/service.go` | **Modified** | Bugfix | `pauseCallback` unregistration in `Close()` and atomic `clockOffset`. |
| `common/rw/varint.go` | **Modified** | Bugfix | `ReadVStringLimit` (1 MiB default), 10-byte `UvarintLen`, and `MaxVarintLen64` buffer in `WriteUVariant`. |
| `common/rw/varint_security_test.go` | **Added** | Testing | Regression tests for bounded `ReadVString` and 64-bit `WriteUVariant`/`UvarintLen`. |
| `common/udpnat/service.go` | **Modified** | Bugfix | Bounded default NAT capacity (`defaultMaxNATEntries`), non-blocking dispatch, `Close()` drain, and mutex/atomic hardening. |
| `common/udpnat/service_security_test.go` | **Added** | Testing | Regression tests for non-blocking NAT dispatch under full/evicted entries. |
| `common/wininet/wininet_windows.go` | **Modified** | Bugfix | `unsafe.Pointer` `lpBuffer` passing, empty-options guard, and `runtime.KeepAlive` for `options`, `optionList`, and UTF-16 proxy/bypass pointers across `InternetSetOptionW`. |
| `protocol/http/addr.go` | **Modified** | Bugfix | `SourceAddress` ignores untrusted `X-Forwarded-For`; added opt-in `SourceAddressFromForwarded`. |
| `protocol/http/handshake.go` | **Modified** | Bugfix | `StdEncoding` Basic auth, Upgrade header stripping and pipe close on error, `response.Body.Close()`, and password redaction. |
| `protocol/http/handshake_security_test.go` | **Added** | Testing | Regression tests for Upgrade header stripping, `XFF` handling, password redaction, and Upgrade error cleanup. |
| `protocol/socks/handshake.go` | **Modified** | Bugfix | Early return on `AuthTypeNoAcceptedMethods`, source-IP UDP filtering, and password redaction. |
| `protocol/socks/handshake_security_test.go` | **Added** | Testing | Regression tests for auth method rejection, password redaction, source filtering, and `FRAG` rejection. |
| `protocol/socks/packet.go` | **Modified** | Bugfix | Non-zero `FRAG` rejection and atomic `remoteAddr` in `AssociatePacketConn`. |
| `protocol/socks/packet_vectorised.go` | **Modified** | Bugfix | Atomic `remoteAddr` initialization in `NewVectorisedAssociateConn`. |
| `protocol/socks/packet_wait.go` | **Modified** | Bugfix | Non-zero `FRAG` rejection and atomic `remoteAddr` in `AssociatePacketReadWaiter`. |
| `go.mod` / `go.sum` | **Modified** | Dependencies | Updated toolchain to `go 1.26.0`, `github.com/stretchr/testify v1.12.1`, and `golang.org/x/sys v0.50.0`. |
