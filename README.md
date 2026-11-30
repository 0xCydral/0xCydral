<div align="center">

<img src="assets/banner.svg" alt="Adrian Castellar, 0xCydral. Platform and AI infrastructure engineer, with a terminal listing of six projects." width="100%">

[![X](https://img.shields.io/badge/X-@Cydr4l-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Cydr4l)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-adriancastellar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adriancastellar)
[![Email](https://img.shields.io/badge/Email-adriancst16@gmail.com-e0457b?style=for-the-badge&logo=gmail&logoColor=white)](mailto:adriancst16@gmail.com)

</div>

## About

I've spent six years running production platforms on Azure, as a DevOps and platform engineer. Today I build and run a self-hosted LLM platform on Kubernetes, and I write my own tools in Rust and Python.

I also test new AI tools and models in public and post what works, what breaks and what it costs on [X](https://x.com/Cydr4l). The projects below came out of that testing. Afterhear, xq, spacemap, namecheck, web-extract and toolbook each ship a recorded demo of the real tool, a test suite and CI.

## What I do

- **AI infrastructure.** I serve models with vLLM and KServe, slice A100 GPUs with MIG so several models share a card safely, and run evals as Kubernetes Jobs. I also build sandboxed code execution with gVisor and deny-all egress.
- **Platform and cloud.** I design Azure networks, AKS clusters and Terraform modules that build dev, QA and production the same way. Releases ship through gated pipelines with approvals and rollback.
- **Observability.** I write Prometheus, Grafana and DCGM dashboards as code, and trace LLM calls with Langfuse and OpenTelemetry. On one platform this work cut active alerts from 18 to 3.
- **Security.** Releases pass SAST, dependency, image and IaC scanning. I also handle RBAC, Pod Security, secret handling, and compliance runs that delete old card data.
- **Software.** I build desktop and Android apps in Rust, with Tauri, GPUI, axum and UniFFI, plus agent tooling: multi-model routing, shared agent memory and MCP servers.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/0xCydral/afterhear"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xCydral/afterhear/main/docs/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/0xCydral/afterhear/main/docs/assets/banner.svg" alt="Afterhear banner" width="100%"></picture></a>
<br><b><a href="https://github.com/0xCydral/afterhear">Afterhear</a></b> · Python, Rust
<br><sub>Records your meetings, transcribes them on your own GPU, and lets you search and ask across all of them, with citations.</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/0xCydral/xq"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xCydral/xq/main/docs/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/0xCydral/xq/main/docs/assets/banner.svg" alt="xq banner" width="100%"></picture></a>
<br><b><a href="https://github.com/0xCydral/xq">xq</a></b> · Python
<br><sub>Reads X from the terminal through a local cache. People get a readable view. AI agents get one line per post and a status footer.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/0xCydral/spacemap"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xCydral/spacemap/main/docs/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/0xCydral/spacemap/main/docs/assets/banner.svg" alt="spacemap banner" width="100%"></picture></a>
<br><b><a href="https://github.com/0xCydral/spacemap">spacemap</a></b> · Rust
<br><sub>Parallel disk-usage mapper. An allocated-size tree, an interactive terminal browser and an MCP server for AI agents.</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/0xCydral/namecheck"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xCydral/namecheck/main/docs/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/0xCydral/namecheck/main/docs/assets/banner.svg" alt="namecheck banner" width="100%"></picture></a>
<br><b><a href="https://github.com/0xCydral/namecheck">namecheck</a></b> · Python
<br><sub>Ranks brand names TAKEN, RISKY or CLEAR from public records: USPTO trademarks, domains, handles, packages and search. No language model.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/0xCydral/web-extract"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xCydral/web-extract/main/docs/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/0xCydral/web-extract/main/docs/assets/banner.svg" alt="web-extract banner" width="100%"></picture></a>
<br><b><a href="https://github.com/0xCydral/web-extract">web-extract</a></b> · Python
<br><sub>Asks a language model for quotes from a page or files, and keeps only the ones it verifies character by character against the source.</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/0xCydral/toolbook"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xCydral/toolbook/main/docs/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/0xCydral/toolbook/main/docs/assets/banner.svg" alt="toolbook banner" width="100%"></picture></a>
<br><b><a href="https://github.com/0xCydral/toolbook">toolbook</a></b> · Rust
<br><sub>Tracks your command-line tools against their upstream releases from one TOML manifest, with a live terminal view and updates you confirm first.</sub>
</td>
</tr>
</table>

**Also:** [skillsonar](https://github.com/0xCydral/skillsonar), which finds the right agent skill from a plain description of your task, and [AMDLSS](https://github.com/0xCydral/AMDLSS), a one-click HelixSR installer that runs the DLSS model on AMD in DX12 DLSS games.

## Stack

- **Cloud and IaC:** Azure (AKS, networking, Entra ID, GPU VMs), Terraform, OpenTofu, Helm
- **Delivery:** Azure DevOps, GitHub Actions, ArgoCD, Istio, Velero
- **AI serving:** vLLM, KServe, NVIDIA MIG, Ollama, Langfuse
- **Monitoring:** Prometheus, Grafana, DCGM, Datadog, OpenTelemetry
- **Languages:** Rust, Python, TypeScript, Go, Kotlin, C++

## Contact

[X](https://x.com/Cydr4l) · [LinkedIn](https://www.linkedin.com/in/adriancastellar) · [Email](mailto:adriancst16@gmail.com)

If you build dev or AI tools and want one tested in public, email me.
