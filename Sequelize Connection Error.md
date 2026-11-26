The root cause was **Node v24's Happy Eyeballs algorithm** (RFC 8305).

Your RDS hostname resolved to two addresses:

- IPv4: `35.166.36.134` ✓ works
- IPv6: `64:ff9b::23a6:2486` (NAT64) ✗ broken on your network

Node v24 tries **both simultaneously** and throws `AggregateError` if both fail. The IPv6 attempt was poisoning the whole connection attempt even though IPv4 was fine.

Two flags fixed it:

- `--dns-result-order=ipv4first` — puts IPv4 first in DNS results
- `--no-network-family-autoselection` — disables Happy Eyeballs entirely, so Node only tries the first address (IPv4) instead of racing both

This is a common gotcha when upgrading to Node v17+ and especially v24. The deployed server doesn't hit it because AWS infrastructure has proper IPv6/NAT64 routing.