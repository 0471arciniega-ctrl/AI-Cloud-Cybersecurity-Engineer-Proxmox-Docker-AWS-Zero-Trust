# 01 · Zero Trust edge with Cloudflare Tunnels

**Problem:** exposing a home server normally means opening router ports, which
puts the server directly on the internet.

**Solution:** `cloudflared` runs on the server and opens an *outbound* connection
to Cloudflare. Visitors reach Cloudflare; Cloudflare reaches the server through
that tunnel. The router keeps every inbound port closed.

```
visitor ─► Cloudflare (TLS, DNS) ─► tunnel ─► cloudflared ─► nginx :8080 ─► site container
```

## How it is set up on KERVER
1. Domains use Cloudflare DNS.
2. Zero Trust › Networks › Tunnels › create a tunnel, install `cloudflared` with its token.
3. Each public hostname points to `http://localhost:8080` (nginx).
4. nginx routes by hostname to the right container port, each bound to `127.0.0.1`.

## Rules I follow
- Services listen on `127.0.0.1` only; the tunnel is the single way in.
- Tunnel tokens live in `.env` files that are never committed.
- Next step: a Cloudflare Access policy (email login) in front of admin tools.
