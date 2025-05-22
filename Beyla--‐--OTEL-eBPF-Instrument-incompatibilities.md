Some incompatibilities Between Beyla and [OTEL eBPF Instrumentation](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation) that need to be addressed when we incorporate it as a library from Beyla (or mark it as a breaking change).

## Configuration

* Env vars: replaced `BEYLA_` prefix by `OTEL_EBPF_`: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/17
* Grafana Cloud endpoint configuration removed from OTEL eBPF: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/32
* Removed routes > ignored_patterns configuration: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/33
  - To be removed also in Beyla: https://github.com/grafana/beyla/issues/1905
* Services discovery section uses globs instead of regular expressions: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/31

## Features to be ported from upstream to Beyla

* Support for `k8s.job` and `k8s.cronjob` attributes: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/46

## Changed filenames

Some files have been moved or renamed. Keeping track of them might be useful for preprocessing patch files and simplify porting patches from Beyla to OBI:

* [Folder: pkg/internal/request/ to pkg/app/request/](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/64/files)
* [pkg/components/beyla.go → pkg/instrumenter/instrumenter.go](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/64/files#diff-e0f4da6d4f7660824a03d81de3777a2c22a4073879c1aaed366196154328f747)
* [pkg/components/beyla_test.go → pkg/instrumenter/instrumenter_test.go](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/64/files#diff-f962b326e7a3c76ec3088ad977bbdee8e589842b66c5ff2f0d3cf44eeacaced5)

