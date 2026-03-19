# Production Upgrade Checklist

**Last Updated:** 2026-03-04 | **For:** System administrators

Use this checklist for routine production upgrades.

## Checklist

1. Pre-check
- Confirm maintenance window and stakeholder notice.
- Confirm you can access server, compose files, and reverse proxy.

2. Backup
- Run Mongo backup and verify archive integrity.
- Confirm latest backup is copied off-host if required.

3. Pull new release
- Pull updated image/tag or updated source branch.
- Confirm `.env` and runtime settings still match target environment (`/app/settings.json` default or `METEOR_SETTINGS_PATH` override).

4. Restart services
- Apply compose update (`pull`, then `up -d`).
- Confirm containers are healthy and not restart-looping.

5. Verify application
- Check app URL over HTTPS.
- Check health endpoint (`/health`).
- Check login path, one instructor flow, and one student flow.
- Check `mofacts` and `mongodb` logs for startup errors.

6. Rollback (if needed)
- Revert image/tag or branch to last known good release.
- Restore database only if upgrade introduced data-level incompatibility.
- Re-verify key flows after rollback.

## Command Skeleton (from `.deploy`)

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
docker compose -f docker-compose.yml -f docker-compose.prod.yml ps
docker compose logs --tail=100 mofacts
docker compose logs --tail=100 mongodb
curl -fsS https://your-domain.example.edu/health
```

## See Also

- [Deployment Guide](Deployment-Guide.md#production-deployment)
- [Settings.json Reference](Settings-json-Reference)
- [Admin Reference](Admin-Reference)
- [Troubleshooting](Troubleshooting)

