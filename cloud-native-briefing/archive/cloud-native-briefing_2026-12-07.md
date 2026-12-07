# ☁️ 云原生周报 · 2026-12-07

> 覆盖窗口：2026-11-30 10:55 UTC 至 2026-12-07 10:50 UTC（常规）

今日要闻：Istio 旧 GCP 镜像/制品托管将在 12-16 停服，最后一轮 24 小时 scream test 明天（12-08 15:00 UTC）开始。

## 需要行动

- 【续报】Istio GCP 托管退役：最后一轮 24 小时 scream test 为 12-08 15:00 UTC 至 12-09 15:00 UTC，gcr.io/istio-release、registry.istio.io/release、istio-release 存储桶 12-16 15:00 UTC 正式下线；1.30 是最后一个往这些地址发布镜像与 Helm chart 的 minor。影响：Flux 的 HelmRepository/OCIRepository、镜像拉取或 CI 中任何仍指向旧地址的 Istio chart/镜像在停服后会拉取失败。动作：排查并迁移到 docker.io/istio、blob.istio.io 与 ghcr.io/istio/release/charts（或自建拉取缓存），最好赶在 12-08 测试窗口前完成。来源：Istio 官方博客 https://istio.io/latest/blog/2026/retirement-of-gcp/

## 留意

- 【续报】Istio ISTIO-SECURITY-2026-010（12-02）：1.32.1/1.31.5/1.30.9 修复 8 项问题，含 istiod 无需凭据即可经 15010 端口崩溃（GHSA-r567-vfff-9c27，CVSS 8.6）、外部签名器（如 istio-csr）身份冒充（GHSA-jjv7-h974-mjch，8.2）等，页面未列 CVE 编号。影响：公告列出的受影响范围为 1.30.0–1.32.0，读者在用的 1.25 不在其列（1.25 已出支持窗口，是否同样受影响官方未评估）。动作：暂无，等 读者主集群升级到受支持 minor 或官方补充对旧版的结论。来源：Istio 安全公告 https://istio.io/latest/news/security/istio-security-2026-010/
- 【续报】Istio ISTIO-SECURITY-2026-009 中的 GHSA-rr2c-p22p-6r9r 已有 CVE-2026-145364（CVSS 8.2，Ambient 模式下 PeerAuthentication 端口级 STRICT 被跳过，已有公开 PoC）。影响：受影响范围 1.30.0–1.31.3，读者在用的 1.25 与未启用 Ambient 的部署不在其中。动作：暂无，等 读者升级到 1.30+ 或启用 Ambient 前核对。来源：GitLab Advisory Database https://advisories.gitlab.com/golang/istio.io/istio/CVE-2026-145364/

## 栈位差

| 组件 | 我在用 | 当前最新 | 落后 | 支持窗口 | 我方版本确认日 |
| --- | --- | --- | --- | --- | --- |
| AWS EKS | 跟随最新 GA 版本 | 1.37 | — | — | 2026-08-14 |
| Kubernetes | 同 EKS 控制面版本 | 1.37.3 | — | — | 2026-08-14 |
| Istio（主） | 1.25 | 1.32.1 | 7 档 | 已出窗口 | 2026-08-14 |
| Istio（遗留） | 1.16 | 1.32.1 | 16 档 | 已出窗口 | 2026-08-14 |
| Flux CD | 未确认 | v2.10.1 | — | — | — |
| Kustomize | 未确认 | 未确认 | — | — | — |
| Helm | 未确认 | 未确认 | — | — | — |
| Kyverno | 未确认 | v1.20.0 | — | — | — |
| SOPS | 未确认 | 未确认 | — | — | — |
| AWS Load Balancer Controller | 未确认 | v3.7.0 | — | — | — |

版本清单已 115 天未复核：AWS EKS、Kubernetes、Istio（主）、Istio（遗留），请确认后更新 MEMORY.md 第 4 节。
