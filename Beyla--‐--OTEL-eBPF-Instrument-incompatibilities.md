Some incompatibilities Between Beyla and [OTEL eBPF Instrumentation](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation) that need to be addressed when we incorporate it as a library from Beyla (or mark it as a breaking change).

## Configuration

* Env vars: replaced `BEYLA_` prefix by `OTEL_EBPF_`: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/17
* Grafana Cloud endpoint configuration removed from OTEL eBPF: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/32
* Removed routes > ignored_patterns configuration: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/33
  - To be removed also in Beyla: https://github.com/grafana/beyla/issues/1905
* Services discovery section uses globs instead of regular expressions: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/31

## Features to be ported from upstream to Beyla

* Support for `k8s.job` and `k8s.cronjob` attributes: https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/46