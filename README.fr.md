# AIMeter

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Mesure ce que coûte l'IA, ce qu'elle accomplit et avec quelle efficacité elle transforme le calcul et l'usage des modèles en résultats réussis.**

> Ce document est un résumé traduit du [README](README.md) anglais ; en cas de divergence, la version anglaise fait foi. Dernière synchronisation : 2026-12-21. Les améliorations de locuteurs natifs sont les bienvenues.

Beta · Apache-2.0 · Python 3.11 à 3.13 · Dernière version : [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/)

## Présentation

AIMeter est une boîte à outils de FinOps et de mesure de l'IA, neutre vis-à-vis des fournisseurs, locale d'abord et utilisable hors ligne, pour les modèles, agents, outils, systèmes de recherche, workflows et infrastructures. Les jetons ne sont pas des résultats : AIMeter conserve des enregistrements d'usage portables qui distinguent les valeurs mesurées, déclarées par le fournisseur, fournies par l'utilisateur, calculées, réparties, estimées et projetées. Le paquet s'appelle `aimeter-oss` (l'ancien nom, `openaimeter`, reste disponible comme couche de compatibilité obsolète).

Ce projet fait partie de l'écosystème [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) et s'utilise aussi seul. Linux of AI est un projet indépendant, ni affilié à la Linux Foundation, ni approuvé, ni parrainé par elle.

## Fonctionnalités

- Enregistrements d'usage versionnés pour les événements de modèles, d'agents, d'outils, de recherche, d'infrastructure, de résultats, de budgets, de tarifs et d'optimisation
- Comptabilité exacte en `Decimal` pour l'usage des API, les estimations d'inférence locale, les répartitions, les budgets, les prévisions et les économies
- Agrégats tenant compte de la complétude : un coût ou un résultat manquant reste inconnu et ne devient ni un total complet, ni un verdict budgétaire, ni un coût par réussite
- Coût par résultat réussi, rapports par fournisseur, rapports de résultats et d'anomalies, export CSV
- Stockage local JSONL et SQLite ; grilles tarifaires locales, versionnées et sourcées
- Aides de correspondance de champs compatibles OpenTelemetry (champs trace/span du W3C) et export inspiré de FOCUS

## Installation

```bash
pip install aimeter-oss
```

## Démarrage rapide

```bash
aimeter validate examples/provider_api/usage.json
aimeter ingest examples/provider_api/usage.json --database build/meter.db
aimeter summarize --database build/meter.db
aimeter report cost-per-success --database build/meter.db
```

## Limites

- Le coût calculé n'est pas le coût confirmé par facture ; les grilles tarifaires peuvent devenir obsolètes et la Beta ne contient que des tarifs fictifs d'exemple.
- Les économies projetées ne sont pas des économies réalisées, et un appel d'API réussi ne signifie pas automatiquement un succès métier.
- AIMeter évalue les budgets mais ne les applique pas lui-même.
- Aucune conformité complète à OpenTelemetry ou à FOCUS n'est revendiquée ; l'export FOCUS est expérimental.
- Le schéma et l'API peuvent évoluer avant la 1.0.

## Sécurité

Aucun avis de sécurité n'a été publié.

Pour signaler une vulnérabilité, utilisez **Report a vulnerability** dans l'onglet Security (signalement privé de vulnérabilités de GitHub), et non une issue publique. Voir [SECURITY.md](SECURITY.md).

## Documentation complète (en anglais)

Les commandes, la configuration, l'API et la liste complète des limites figurent dans le [README](README.md) anglais.

## Licence

Distribué sous [Apache License 2.0](LICENSE).
