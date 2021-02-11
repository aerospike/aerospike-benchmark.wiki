The raw latency histogram is used to record periodic latency data in a raw format that can be easily converted to other formats and combined with separate runs of the benchmark.

## Configuration

To enable raw latency tracing, pass the `--outputFile` flag followed by the name of the file to write the raw latency information to. For example
```sh
target/benchmark --outputFile raw_output.txt
```

Note that this file is opened in append mode.

The structure of the raw latency histogram is printed first in the file, in the format
```sh
write_hist:
    Total num buckets: <n>
    Range min: <lower bound of smallest bucket>
    Range max: <upper bound of largest bucket>
    Bucket range 0:
        Range min: <lower bound of smallest bucket>
        Range max: <upper bound of largest bucket>
        Num buckets: <number of buckets this range is divided into (each bucket will have the same width)>
    Bucket range 1:
        ...
    ...
    Bucket range <n>:
        ...
read_hist:
    ...
```

This is followed by the raw latency data recorded during the run. This is in the format
```sh
<histogram name> <UTC_time> <elapsed time in seconds since last record> <total number of records> <bucket 1 lower bound>:<bucket count> <bucket 2 lower bound>:<bucket count> ...
```
Note that only non-zero buckets are printed, i.e. buckets with at least one record. Also note that the lower bound of the bucket in milliseconds is used to identify the buckets.
