The HDR histograms are used to record both periodic and cumulative latency data. You can see the original repository for the HDR histogram [here](https://github.com/HdrHistogram/HdrHistogram_c).

## Enable period latency logging

To enable periodic latency logging to `stdout`, pass the `--latency` flag to the benchmark tool, i.e.
```sh
target/benchmark --latency
```

To specify the latency percentiles to show, also pass the `--percentiles` flag followed by a comma-separated list of percentiles (i.e. between 0 and 100, exclusive) in ascending order. For example:
```sh
target/benchmark --latency --percentiles 50,80,90,99,99.9
```

To specify how often to report periodic latency data, pass the `--outputPeriod` flag followed by the number of seconds to wait between successive prints (must be a whole number greater than 0). The latency data shown will have been accumulated since the last time it was printed. For example:
```sh
target/benchmark --latency --outputPeriod 5
```

