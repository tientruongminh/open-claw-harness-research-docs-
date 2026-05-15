# AP-19 -- No Audit Retention Policy

**Severity**: Medium

## What

Audit logs accumulate on disk without rotation, archival, or expiration.

```
/var/log/openclaw/
├── audit-2024-01-01.jsonl  (100 MB)
├── audit-2024-01-02.jsonl  (110 MB)
├── audit-2024-01-03.jsonl  (105 MB)
├── ...                     (700 files)
└── audit-2026-05-16.jsonl  (currently appending)

Total: 75 GB and growing
```

## Why it's tempting

- "Logs are cheap, just keep them"
- "We might need them"
- Disk seems infinite (until it isn't)

## What breaks

- Disk fills (audit log = #1 disk consumer in busy gateway)
- Slow grep / search (huge file)
- Backup costs balloon
- Compliance gaps (no proof of retention policy)
- New audit writes start failing (disk full) -> can't operate

## Real-world

Production gateway, 6 months in. Disk 95% full. Latest backup fails. SOC2 auditor asks: "what is your retention policy?" Team: blank look.

## Fix

Define retention tiers + automate:

```yaml
audit:
    retention:
        hot:
            days: 30
            storage: local_disk
            access: fast_query
        warm:
            days: 90
            storage: s3_standard
            access: medium_query
        cold:
            days: 2555     # 7 years (SOC2 / GDPR / finance)
            storage: s3_glacier
            access: slow_retrieval
        delete_after_days: 2555
```

Daily job:

```python
async def daily_archive():
    # move >30 day files to S3 warm
    for f in local_audit_dir.glob("audit-*.jsonl"):
        if file_age_days(f) > 30:
            await upload_s3(f, bucket="warm")
            f.unlink()
    
    # move >90 day from warm to glacier
    for obj in s3_warm.list():
        if obj_age_days(obj) > 90:
            await s3_warm.copy_to(obj, bucket="cold")
            await s3_warm.delete(obj)
    
    # delete >7 year from cold
    for obj in s3_cold.list():
        if obj_age_days(obj) > 2555:
            await s3_cold.delete(obj)
```

## Compliance considerations

| Cert | Retention |
|------|-----------|
| GDPR | "as long as needed for purpose" (typically 1-3 years) |
| HIPAA | 6 years |
| PCI-DSS | 1 year minimum, 3-7 years industry standard |
| SOX | 7 years (financial) |
| SOC2 | Documented policy, retention applies |

Pick MAX of applicable. Document. Automate.

## Right-to-delete (GDPR)

User requests data deletion -> must delete their audit records too.

```sql
DELETE FROM audit WHERE user_id = 'alice' AND tenant_id = 'acme';
```

Need per-user indexing in audit. Plan structure for this.

## Audit integrity

While retaining: ensure logs immutable:

- File: chmod 0444 after rotate
- S3: bucket policy "object lock" (Glacier supports)
- Hash chain: each entry includes hash of previous

Detect tampering at restore.

## Monitor

```yaml
alerts:
    audit_disk_full:
        condition: "audit_disk_usage_percent > 80"
        page: oncall
    archive_lag:
        condition: "audit_archive_lag_hours > 48"
        warn: slack
```

Detect before disaster.

## Related ADR

- [ADR-017 hook for cross-cutting](../12-adr/adr-017-hook-for-cross-cutting.md)

## Source pins

- See [chapter 10 audit-and-observability](../10-governance-hooks/audit-and-observability.md)
