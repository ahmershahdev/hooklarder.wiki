# Operations

## Inspect and recover

Use the event archive to filter by source, type, date and delivery status. Inspect a redacted payload and delivery timeline before replaying an event. Format history shows a versioned baseline and field changes.

Bulk replay snapshots matching event IDs with a controlled dispatch rate. Pause or resume the preview through the authenticated API. See [API and bulk replay examples](https://github.com/ahmershahdev/hooklarder#bulk-replay).

## Pipeline and local debugging

- [Tekton replay task](https://github.com/ahmershahdev/hooklarder/tree/main/tekton/hooklarder-replay)
- [Local forwarding](https://github.com/ahmershahdev/hooklarder#forward-retained-events-to-a-local-handler)

## Recovery and maintenance

- [Backup, restore and upgrades](https://github.com/ahmershahdev/hooklarder/blob/main/docs/backup-restore.md)
- [Measured throughput and recovery](https://github.com/ahmershahdev/hooklarder/blob/main/docs/performance.md)
- [Changelog](https://github.com/ahmershahdev/hooklarder/blob/main/CHANGELOG.md)
- [Release archives and installation](https://github.com/ahmershahdev/hooklarder/releases/latest)
