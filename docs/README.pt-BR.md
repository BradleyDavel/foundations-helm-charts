<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Helm Charts</h1>

<p align="center">Um chart Helm reutilizável para implantar serviços no Kubernetes.</p>

<p align="center">
  <a href="../README.md#render-the-chart"><img src="https://img.shields.io/badge/Helm-Kubernetes-0f1689?style=flat-square" alt="Helm · Kubernetes"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <strong>Português (Brasil)</strong> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

## Primeiros passos

Instale o Helm e o Helmfile. Na raiz do repositório, gere os manifestos com o Helmfile.

~~~bash
region=uk env=dev helmfile template
~~~

Se você omitir as variáveis, serão usados `uk` e `dev`. Antes da implantação, substitua a conta de exemplo do ECR, os caminhos das imagens, os nomes de host e as referências a segredos.

## Configurar um serviço

Defina workloads, rede, configuração, segurança, escalabilidade, jobs e armazenamento nos [valores do chart](../chart/values.yaml). Cada recurso pode ser ativado com `enabled: true` e aceita várias entradas nomeadas. Use um serviço por release do Helm para gerenciar implantações, escalabilidade e rollbacks de forma independente.

O Helmfile carrega `chart/values.yaml`, depois `chart/region/<region>.yaml` e, por último, `chart/environments/<environment>.yaml`. Os mapas são mesclados por chave. Listas como `env` e `ports` são substituídas por inteiro.

Os [exemplos de Ingress](../README.md#public-and-private-ingress-examples) incluem um ALB interno e outro público. Ambos vêm desativados.

[Documentação completa em inglês](../README.md)

## Contribuir

Contribuições são bem-vindas. Descreva a mudança e como você a verificou. [Abrir um pull request](https://github.com/BradleyDavel/foundations-helm-charts/pulls).
