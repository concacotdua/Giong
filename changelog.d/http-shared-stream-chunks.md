### Added

- **giong-http**: `BodySender::send_shared` sends an immutable buffer shared by many response streams. HTTP/1 over TCP writes the bytes from the original allocation, keeping the existing backpressure and cancellation behavior, thanks to [@concacotdua](https://github.com/concacotdua).
