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

### Coverage and CI

The [December 19, 2026 CI run](https://github.com/ahmershahdev/hooklarder/actions/runs/50536665610)
passed 393 tests in 49 test files with 100% coverage of branches (1,604), statements (1,837), functions (375)
and lines (1,571) across all 53 measured application source files. The CI workflow requires all four metrics
at 100% per file, including previously untested application files. Reports are published as the
`coverage-report` workflow artifact (HTML and JSON).

Install Node.js 24 and run:

```sh
npm ci --ignore-scripts
npx playwright install --only-shell chromium
npm run lint
npm run typecheck
npm test
npm run test:coverage
npm run build
npm run test:browser
```

Set `HOOKLARDER_TEST_MONGODB_URI` and `HOOKLARDER_TEST_NATS_URL` to isolated test services for the full
integration coverage gate. CI provisions MongoDB and NATS JetStream and runs both Node.js and Chromium tests.
The separate Playwright suite checks desktop and mobile keyboard navigation, accessible control names,
contrast and viewer/operator access. See its [passing run](https://github.com/ahmershahdev/hooklarder/actions/runs/50536665594).

### Docker and recovery checks

Run `npm run test:compose` for service-failure recovery and five independent client containers. Each client checks signed intake, duplicate and replay concurrency, format baselines, access permissions, export and bulk replay. Run `npm run test:load` for measured throughput and outage recovery, or `npm run test:load -- --stress` for 64 concurrent clients and 2,250 events. The [December 19, 2026 stress run](https://github.com/ahmershahdev/hooklarder/actions/runs/50511609065) recovered all 250 outage events in 4.33 seconds, with zero observed repeat deliveries.
The 64-client run measured 819.40 accepted events per second and verified all 2,250 original deliveries.
See [full benchmark conditions and results](https://github.com/ahmershahdev/hooklarder/blob/main/docs/performance.md).

| Check | Verified result |
| --- | --- |
| Five-client and service-restart Compose test | [Passed](https://github.com/ahmershahdev/hooklarder/actions/runs/50536665641) |
| Helm installation and rendering | [Passed](https://github.com/ahmershahdev/hooklarder/actions/runs/50536665657) |
| MongoDB and JetStream backup and restore | [Passed](https://github.com/ahmershahdev/hooklarder/actions/runs/50536665581) |
