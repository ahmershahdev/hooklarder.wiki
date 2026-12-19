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

## Verification

Run `npm run test:compose` for service-failure recovery and five independent client containers. Each client checks signed intake, duplicate and replay concurrency, format baselines, access permissions, export and bulk replay. Run `npm run test:load` for measured throughput and outage recovery, or `npm run test:load -- --stress` for 64 concurrent clients and 2,250 events. The [v1.0.3 stress run](https://github.com/ahmershahdev/hooklarder/actions/runs/50511609065) recovered all 250 outage events in 4.33 seconds, with zero observed repeat deliveries.
