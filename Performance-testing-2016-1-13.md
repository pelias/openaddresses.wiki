## Results

- no deduper, no admin lookup: 115k/sec, 1m42s total
- deduper, no admin lookup: 20-8k/sec, 8m59s total
- deduper, quattroshapes admin lookup: 18-8k/sec, 10m15s total
- deduper, async WOF admin lookup: [not run yet]
- no deduper, async WOF admin lookup: was around 20k/sec yesterday
- no deduper, no admin lookup, 5 shards: 95-75k/sec 2m10s total

## notes

- Tests were run using the San Diego County CSV, which has 1154493 records
- The address deduplicator removes about 302k records
- ES index was recreated and ES was restarted before each test
- address deduper was restarted between tests
- quattroshapes admin lookup takes time to spin up which is counted in the test, whereas WOF admin lookup is spun up separately

