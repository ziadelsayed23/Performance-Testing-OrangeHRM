# Performance Testing – OrangeHRM

Apache JMeter test plans for the public [OrangeHRM demo](https://opensource-demo.orangehrmlive.com).

## Project structure

| File | Description |
|---|---|
| `review-lab.jmx` | End-to-end HR user scenario |
| `View Results Tree.jmx` | Basic login page test (3 users, 6 s ramp-up, 2 loops) |
| `data/employee-data.csv` | Test data: `firstName`, `lastName`, `searchWord` |

## Scenario (`review-lab.jmx`)

| Transaction | Action |
|---|---|
| T01 | Open login page |
| T02 | Log in |
| T03 | Search employees |
| T04 | Add employee |
| T05 | View employee details |
| T06 | Delete employee |
| T07 | Log out |

T04–T06 sit under a Throughput Controller set to 50%.

The plan also uses an HTTP Cookie Manager, Uniform Random Timers, response assertions, a 3-second duration assertion and CSV-driven data. It is currently configured for 1 user and 1 loop.

## How to run

1. Install Java and [Apache JMeter](https://jmeter.apache.org/).
2. Clone the repository.
3. In **CSV Data Set Config**, set the filename to `data/employee-data.csv`.
4. Run from the GUI for debugging, or from the command line:

```bash
jmeter -n -t review-lab.jmx -l results.jtl -e -o report
```

## Known limitations

- The login `_token` is a recorded, hard-coded value. It needs to be extracted from the login page response (correlation).
- `empNumber` is used by the delete request, but no extractor sets it.
- The CSV path in the plan points to a local machine.

## Note

The target is a shared public demo, so keep the load very low. Do not run stress tests against it.
