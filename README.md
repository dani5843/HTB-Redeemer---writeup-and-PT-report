# HTB-Redeemer---writeup-and-PT-report

# HTB-Redeemer---writeup-and-PT-report
# HTB — Redeemer

| | |
|---|---|
| **Difficulty** | Very Easy |
| **OS** | Linux |
| **Date** | 2026-03-28 |

## Machine Info

| Field | Details |
|-------|---------|
| IP | 10.129.136.187 |
| OS | Linux |
| Difficulty | Very Easy |

## Summary
Redis service (redis-server 5.0.7) on port 6379/TCP configured with no authentication. Database contains 4 keys with hash values. No credentials required for access.

## Steps
1. Nmap scan → port 6379/tcp open (Redis)
2. Connect: `redis-cli -h 10.129.136.187`
3. `INFO` → redis_version: 5.0.7, db0: keys=4
4. `KEYS *` → found keys: numb, stor, flag, temp
5. `GET flag` → retrieve flag value
6. Submit flag to HTB platform

## Files
- `PT_Report_Redeemer_Public.docx` — Full penetration test report
- `screenshots/` - Evidence screenshots
- `notes/` - Notes from the assessment

## Additional Findings
- No authentication required for Redis service
- Redis running as standalone master
- Configuration file located at `/etc/redis/redis.conf`
- Potential for further exploitation via Redis write capabilities
