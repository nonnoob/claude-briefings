# ☁️ 云原生周报 · 2026-11-30

> 覆盖窗口：2026-11-23 10:50 UTC 至 2026-11-30 10:50 UTC（常规）

今日要闻：AWS Load Balancer Controller v3.7.0 发布，新增一项 IAM 权限，升级前需核对控制器 IAM 策略。

## 留意

- 【单源】AWS Load Balancer Controller v3.7.0（11-24）：新增 IAM 权限 ec2:ValidateSecurityGroupQuotasForInterface，TargetGroupBinding 支持 GENEVE 目标组，静态清单加入 readiness probe。影响：读者 LBC 版本未确认；该权限是否为必需项未能从官方发布说明核实，现在不必动。动作：暂无，等读者确认 LBC 在用版本，并核对官方 v3.7.0 发布说明是否要求更新 IAM 策略。来源：GitHub kubernetes-sigs/aws-load-balancer-controller PR #4975 https://github.com/kubernetes-sigs/aws-load-balancer-controller/pull/4975

## 栈位差

| 组件 | 我在用 | 当前最新 | 落后 | 支持窗口 | 我方版本确认日 |
| --- | --- | --- | --- | --- | --- |
| AWS EKS | 跟随最新 GA 版本 | 1.37（10 月起支持） | — | — | 2026-08-14 |
| Kubernetes | 同 EKS 控制面版本 | 1.37.3 | — | — | 2026-08-14 |
| Istio（主） | 1.25 | 1.32.0 | 7 档 | 已出窗口 | 2026-08-14 |
| Istio（遗留） | 1.16 | 1.32.0 | — | 已出窗口 | 2026-08-14 |
| Flux CD | 未确认 | v2.10.1 | — | — | — |
| Kustomize | 未确认 | v5.8.3 | — | — | — |
| Helm | 未确认 | v4.3.2 / v3.22.1 | — | — | — |
| Kyverno | 未确认 | v1.20.0 | — | — | — |
| SOPS | 未确认 | v3.13.3 | — | — | — |
| AWS Load Balancer Controller | 未确认 | v3.7.0 | — | — | — |

版本清单已 108 天未复核：AWS EKS、Kubernetes、Istio（主）、Istio（遗留），请确认后更新 MEMORY.md 第 4 节。
