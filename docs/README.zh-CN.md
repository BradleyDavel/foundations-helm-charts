<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Helm Charts</h1>

<p align="center">用于在 Kubernetes 上部署服务的可复用 Helm Chart。</p>

<p align="center">
  <a href="../README.md#render-the-chart"><img src="https://img.shields.io/badge/Helm-Kubernetes-0f1689?style=flat-square" alt="Helm · Kubernetes"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <strong>简体中文</strong>
</p>

## 快速开始

安装 Helm 和 Helmfile 后，在仓库根目录渲染清单。

~~~bash
region=uk env=dev helmfile template
~~~

省略环境变量时，默认使用 `uk` 和 `dev`。部署前，请替换示例 ECR 账号、镜像路径、主机名和 Secret 引用。

## 配置服务

通过 [Chart 的 values 文件](../chart/values.yaml) 配置工作负载、网络、应用配置、安全、自动扩缩容、任务和存储。各资源均可使用 `enabled: true` 启用，同一资源类型可配置多个命名条目。建议每个 Helm release 部署一个服务，以便独立部署、扩缩容和回滚。

Helmfile 按 `chart/values.yaml`、`chart/region/<region>.yaml`、`chart/environments/<environment>.yaml` 的顺序加载配置。映射按键合并，`env` 和 `ports` 等列表会被整体替换。

[Ingress 示例](../README.md#public-and-private-ingress-examples) 提供了内网和公网 ALB 配置，默认均已禁用。

[完整英文文档](../README.md)

## 参与贡献

欢迎贡献。请说明改动内容以及你是如何验证的。 [提交拉取请求](https://github.com/BradleyDavel/foundations-helm-charts/pulls).
