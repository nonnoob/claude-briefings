# MEMORY

## 1. 本次运行时刻与实际覆盖窗口

- 运行时刻及检索截止：2026-12-07 10:50 UTC。
- 实际覆盖窗口：2026-11-30 10:55 UTC 至 2026-12-07 10:50 UTC（常规）。
- 方向 A：Kubernetes 仍 1.37.3（1.38 计划 12-16），Flux v2.10.1、Kyverno v1.20.0（无 1.20.1）、LBC v3.7.0 均无新版；Istio 1.32.1/1.31.5/1.30.9 与 ISTIO-SECURITY-2026-010 为新。
- 本期未覆盖：gh 对上游无访问权限，全部依赖 WebSearch/WebFetch；Kustomize、Helm、SOPS 未核实；方向 B/C 无达标事件（Calico CVE-2026-129109 不在 watchlist，未收）。
- 版本清单确认日（2026-08-14）距本期 115 天，已超 90 天，简报已附提示；第 4 节原样保留。

## 2. 已报条目清单（最近 21 天）
2026-11-23 | Istio 官方确认 GCP 旧镜像/制品托管 2026-12-16 15:00 UTC 停服（续报） | https://istio.io/latest/blog/2026/retirement-of-gcp/
2026-11-23 | Kyverno v1.20.0 下游出现升级破坏报告（Gardener 等，续报） | https://github.com/kyverno/kyverno/issues/17701
2026-11-24 | AWS Load Balancer Controller 发布 v3.7.0，新增 ec2:ValidateSecurityGroupQuotasForInterface 权限、GENEVE 目标组支持 | https://github.com/kubernetes-sigs/aws-load-balancer-controller/pull/4975
2026-12-02 | Istio 发布 ISTIO-SECURITY-2026-010（8 项问题，最高 CVSS 8.6）与 1.32.1/1.31.5/1.30.9 | https://istio.io/latest/news/security/istio-security-2026-010/
2026-12-04 | ISTIO-SECURITY-2026-009 的 GHSA-rr2c-p22p-6r9r 分配 CVE-2026-145364（CVSS 8.2） | https://advisories.gitlab.com/golang/istio.io/istio/CVE-2026-145364/
2026-12-07 | Istio GCP 退役最后一轮 scream test 定于 12-08 15:00 UTC 至 12-09 15:00 UTC（续报） | https://istio.io/latest/blog/2026/retirement-of-gcp/

## 3. 进行中事件表

- 事件：Istio GCP 制品托管退役（gcr.io/istio-release 等旧地址断供）| 最后进展日期：2026-12-07 | 下一步关注点：12-08 15:00 UTC 至 12-09 15:00 UTC 的 24 小时 scream test 有无异常报告；12-16 15:00 UTC 停服是否按期执行或更正日期。
- 事件：Istio ISTIO-SECURITY-2026-009 余下 7 项 GHSA 与 2026-010 的 8 项正式 CVE 编号分配 | 最后进展日期：2026-12-04（仅 GHSA-rr2c-p22p-6r9r 得 CVE-2026-145364；另见 CVE-2026-145368 等单源编号） | 下一步关注点：关注官方公告页补填 CVE 与 NVD 收录；官方是否对 1.25 等已出窗口版本给出结论。
- 事件：Kyverno v1.20.0 移除旧版策略引擎 | 最后进展日期：2026-11-23 | 下一步关注点：v1.20.1（里程碑 2026-12-18，尚未发布）及升级路径反馈。
- 事件：Kubernetes 1.38 发布（计划 2026-12-16）与 EKS 跟进 | 最后进展日期：2026-12-07 | 下一步关注点：等 1.38 上游发布，及 AWS 宣布 EKS 支持 1.38。

## 4. 读者在用的版本清单

栈位差表"我在用"一列的唯一数据源。**本节只由读者手动更新，定时任务不得改写其中的版本值与确认日期。**

| 组件 | 我在用 | 确认日期 | 备注 |
| --- | --- | --- | --- |
| AWS EKS | 跟随最新 GA 版本 | 2026-08-14 | 读者口径为"最新版"，未给具体控制面版本号；下次复核时填入实际版本，否则"距 EOL ≤ 3 个月"这条判定无法精确计算 |
| Kubernetes | 同 EKS 控制面版本 | 2026-08-14 | 不独立维护版本号 |
| Istio（主） | 1.25 | 2026-08-14 | |
| Istio（遗留） | 1.16 | 2026-08-14 | 已出官方支持窗口。只在栈位差表中列示，不为它单独检索、不做迁移追踪 |
| Flux CD | 未确认 | — | |
| Kustomize | 未确认 | — | |
| Helm | 未确认 | — | |
| Kyverno | 未确认 | — | |
| SOPS | 未确认 | — | |
| AWS Load Balancer Controller | 未确认 | — | |
