# Aerospike Benchmark Tool

The Aerospike benchmark tool is used to benchmark the performance of an Aerospike server cluster.

The benchmark tool has the following features
 * [Raw histogram](Histogram) latency recording
 * [HDR histogram](HDR-histogram) latency recording
 * [Workload stages](Workloads), which can emulate real-world usage patterns
 * [Enhanced object-spec](Object-spec) to allow for complex record structures

For a full list of usage options, see [usage](Usage).

Supported OS's:
 * Linux

External dependencies:
 * [Aerospike C Client](https://github.com/aerospike/aerospike-client-c)
 * libyaml
 * libev, libuv, or libevent, if an event library is used

## Get started

### Dependencies

Before building, you need to have a local copy of the [Aerospike C Client](https://github.com/aerospike/aerospike-client-c) and to have built it. After this, set the environment variable `CLIENTREPO` to point to the directory containing the built C client.

Additional external dependencies:
 * libyaml

### Build

To build the benchmark tool, run:
```sh
make [EVENT_LIB=libev|libuv|libevent]
```
with `EVENT_LIB` matching the event library used when the C client was compiled, if one was used (it is necessary to build with an event library to use async commands). If an event library is defined, it must be installed separately. Event libraries usually install into `/usr/local/lib`. Most operating systems do not search `/usr/local/lib` by default. Therefore, the following `LD_LIBRARY_PATH` setting may be necessary:
```sh
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```

After this, run the tests with:
```sh
make test [EVENT_LIB=libev|libuv|libevent]
```

Now, the benchmark executable will be located at `target/benchmark`.

