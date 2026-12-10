# CPU Scheduling Simulator

Compare **SJF**, **SRTF** and **preemptive Best-Job-First** scheduling through a browser interface or Node.js command line.

[Live demo](https://cpu-scheduling-simulator-bay.vercel.app) · [Full documentation](cpu-scheduling-simulator/README.md) · [Sample inputs](cpu-scheduling-simulator/sample_inputs)

## Start here

The application lives in the `cpu-scheduling-simulator/` subdirectory.

### Browser

Open [cpu-scheduling-simulator/index.html](cpu-scheduling-simulator/index.html) in a modern browser.

### Command line

Requires Node.js 18 or newer according to the package manifest.

```sh
cd cpu-scheduling-simulator
npm test
node cli.js --sample review1
```

The GUI and CLI share the algorithm, validation and metrics modules. The repository audit on 10 December 2026 ran the existing algorithm and validation tests: **36 passed, 0 failed**. This does not cover a full GUI acceptance test.

## Scope

This is an educational simulator with input limits and documented tie-breaking rules. See the [application README](cpu-scheduling-simulator/README.md) for algorithm definitions, the BJF paper reference and supported CSV format.

**Category:** operating systems / interactive learning tool
