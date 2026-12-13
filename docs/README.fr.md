<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Helm Charts</h1>

<p align="center">Un chart Helm réutilisable pour déployer des services sur Kubernetes.</p>

<p align="center">
  <a href="../README.md#render-the-chart"><img src="https://img.shields.io/badge/Helm-Kubernetes-0f1689?style=flat-square" alt="Helm · Kubernetes"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

## Démarrage

Installez Helm et Helmfile. Depuis la racine du dépôt, générez les manifestes avec Helmfile.

~~~bash
region=uk env=dev helmfile template
~~~

Par défaut, la région est `uk` et l’environnement `dev`. Avant le déploiement, remplacez le compte ECR d’exemple, les chemins d’images, les noms d’hôte et les références aux secrets.

## Configurer un service

Définissez les charges de travail, le réseau, la configuration, la sécurité, la mise à l’échelle, les tâches et le stockage dans [les valeurs du chart](../chart/values.yaml). Chaque ressource peut être activée avec `enabled: true` et accepte plusieurs entrées nommées. Utilisez un service par release Helm pour gérer séparément les déploiements, la mise à l’échelle et les retours arrière.

Helmfile charge `chart/values.yaml`, puis `chart/region/<region>.yaml`, puis `chart/environments/<environment>.yaml`. Les dictionnaires fusionnent par clé. Les listes, comme `env` et `ports`, sont remplacées intégralement.

Les [exemples d’Ingress](../README.md#public-and-private-ingress-examples) incluent un ALB interne et un ALB public. Les deux sont désactivés par défaut.

[Documentation complète en anglais](../README.md)

## Contribuer

Les contributions sont les bienvenues. Décrivez le changement et comment vous l’avez vérifié. [Ouvrir une pull request](https://github.com/BradleyDavel/foundations-helm-charts/pulls).
