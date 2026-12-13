<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Helm Charts</h1>

<p align="center">Un chart reutilizable de Helm para desplegar servicios en Kubernetes.</p>

<p align="center">
  <a href="../README.md#render-the-chart"><img src="https://img.shields.io/badge/Helm-Kubernetes-0f1689?style=flat-square" alt="Helm · Kubernetes"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <strong>Español</strong> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

## Primeros pasos

Instala Helm y Helmfile. Desde la raíz del repositorio, genera los manifiestos con Helmfile.

~~~bash
region=uk env=dev helmfile template
~~~

Si omites las variables, se usan `uk` y `dev`. Antes de desplegar, sustituye la cuenta de ejemplo de ECR, las rutas de imagen, los nombres de host y las referencias a secretos.

## Configurar un servicio

Define las cargas de trabajo, la red, la configuración, la seguridad, el escalado, los trabajos y el almacenamiento en [los valores del chart](../chart/values.yaml). Cada recurso puede activarse con `enabled: true` y admite varias entradas con nombre. Usa un servicio por release de Helm para gestionar sus despliegues, escalado y reversiones por separado.

Helmfile carga primero `chart/values.yaml`, después `chart/region/<region>.yaml` y por último `chart/environments/<environment>.yaml`. Los mapas se fusionan por clave. Las listas, como `env` y `ports`, se reemplazan por completo.

Los [ejemplos de Ingress](../README.md#public-and-private-ingress-examples) incluyen un ALB interno y otro público. Ambos están desactivados de forma predeterminada.

[Documentación completa en inglés](../README.md)

## Contribuir

Las contribuciones son bienvenidas. Describe el cambio y cómo lo comprobaste. [Abrir una solicitud de cambios](https://github.com/BradleyDavel/foundations-helm-charts/pulls).
