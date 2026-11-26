### Issues
1. Failures in product inbound integration prevent product data from being synced. Gateway timeout. (PC-836)
2. Inbound benchmark price integration configured for the RFX module. 502 Bad Gateway (1493338) (1593833) (PC-833).
3. Users unable to view the Single PO history when the request fails. (1253412).

### 502 - Bad Gateway
- Gateway got a bad/no response from upstream
- The upstream responded, but with something invalid.
	- Example:
	- App server crashed mid-connection
	- Upstream sent a malformed HTTP response
	- Backend process isn't running at all (connection refused)
- In theory TVA should never see a 502 during redeploy because PM2 always keeps one instance alive and routes traffic to it.
- The surviving instance gets overwhelmed handling all traffic alone during the restart window resulting in a 504.
- What is a `ECONNRESET`.
### 504 - Gateway timeout
- Upstream responded too slowly
- The upstream server didn't respond in time. The gateway waited, the clock ran out, just silence
	- Examples:
		- Slow DB query
		- Upstream is alive but overwhelmed and processing too slowly.



What is OOM kills in system logs (dmesg /var/log/syslog)


---

100 records

---
where is this thrown:

0|jarvis  | Sync Customer Events Error: Request failed with status code 502
