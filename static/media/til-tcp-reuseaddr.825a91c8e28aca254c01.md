# TIL: TCP TIME_WAIT, SO_REUSEADDR, and Port Exhaustion

Why port exhaustion occurs under high connection churn and how socket flags mitigate it.

## The Problem: Ephemeral Port Depletion

When a client or proxy closes a TCP connection, the socket enters the `TIME_WAIT` state for 2 * MSL (Maximum Segment Lifetime, typically 60 seconds). Under high request volumes (e.g. 5,000 req/sec to an upstream microservice), ephemeral ports quickly deplete:

```bash
netstat -an | grep TIME_WAIT | wc -l
# 60,000+ connections in TIME_WAIT!
```

## Solution: `SO_REUSEADDR` & HTTP Keep-Alive

1. **Enable Connection Pooling:** Reuse existing TCP sockets rather than dialing a new connection per HTTP request.
2. **Enable `SO_REUSEADDR` / `SO_REUSEPORT`:**
   Allows the kernel to bind multiple sockets to the same local IP/port tuple as long as the remote endpoint tuple differs.

```go
// In Go:
dialer := &net.Dialer{
    Control: func(network, address string, c syscall.RawConn) error {
        return c.Control(func(fd uintptr) {
            syscall.SetsockoptInt(int(fd), syscall.SOL_SOCKET, syscall.SO_REUSEADDR, 1)
        })
    },
}
```

## Takeaway
Never spin up ad-hoc `http.Client{}` instances inside loop handlers. Always share a globally pooled `http.Transport` with idle connection reuse enabled!
