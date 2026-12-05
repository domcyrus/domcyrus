### Hi, I'm Marco (`@domcyrus`)

Systems, Kubernetes, and networking engineer building fast, security-conscious open-source tools in **Rust** and **Go**.

#### Featured Projects

- **[RustNet](https://github.com/domcyrus/rustnet)** — Cross-platform, passive, sandboxed terminal network monitor (eBPF/PKTAP/ETW process attribution, deep protocol inspection, Kubernetes & container awareness, Landlock/Seatbelt). Shipped in Homebrew Core, Arch Linux `extra`, Void Linux, Alpine, Nixpkgs, and WinGet.
- **[kubectl-rustnet](https://github.com/domcyrus/kubectl-rustnet)** — `kubectl` plugin to run RustNet as a debug pod on Kubernetes nodes.
- **[FFmpeg Exporter](https://github.com/domcyrus/ffmpeg_exporter)** — Prometheus exporter for media stream metrics.

#### Security Disclosures

- **[CVE-2026-145372](https://www.cve.org/CVERecord?id=CVE-2026-145372) / [GHSA-vwc3-94w5-r373](https://github.com/advisories/GHSA-vwc3-94w5-r373) / [ISTIO-SECURITY-2026-010](https://istio.io/latest/news/security/istio-security-2026-010/)** *(CVSS 7.7 · High)* — Discovered and reported a namespace-scoped `istiod` crash-loop (DoS) vulnerability in Istio when Gateway API is disabled (fixed in Istio 1.30.9, 1.31.5, and 1.32.1).

#### Selected Open-Source Contributions (since 2018)

- **Kubernetes & Service Mesh:** [Istio](https://github.com/istio/istio/pull/30679) (JWKS resolver), [ingress-nginx](https://github.com/kubernetes/ingress-nginx/pull/9770), [Kubebuilder](https://github.com/kubernetes-sigs/kubebuilder/pull/3786), [Google Cloud Foundation Fabric](https://github.com/GoogleCloudPlatform/cloud-foundation-fabric/pull/2993) (GKE), [Lagoon DBaaS Operator](https://github.com/uselagoon/dbaas-controller)
- **Observability:** [Grafana Mimir](https://github.com/grafana/mimir/pull/16159), [Grafana Loki](https://github.com/grafana/loki/pull/6164), [Prometheus YACE](https://github.com/prometheus-community/yet-another-cloudwatch-exporter/pull/530)
- **Infrastructure & Networking:** [Apache Cassandra (`gocql`)](https://github.com/apache/cassandra-gocql-driver/pull/1196), [Fastly `go-fastly`](https://github.com/fastly/go-fastly/pull/543), [GitLab Terraform Provider](https://github.com/gitlabhq/terraform-provider-gitlab/pull/706), [Sniffnet](https://github.com/GyulyVGC/sniffnet/pull/735), [Maddy](https://github.com/foxcpp/maddy/pull/559), [conda-forge](https://github.com/conda-forge/staged-recipes/pull/35955)

#### Focus Areas

`Rust` · `Go` · `Linux / eBPF` · `Kubernetes & Istio` · `Network Security` · `Observability` · `Terraform`
