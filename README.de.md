# AIMeter

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.ar.md">العربية</a>
</p>

**Misst, was KI kostet, was sie erreicht und wie effizient sie Rechenleistung und Modellnutzung in erfolgreiche Ergebnisse umsetzt.**

> Dieses Dokument ist eine übersetzte Zusammenfassung der englischen [README](README.md); maßgeblich ist die englische Fassung. Zuletzt abgeglichen: 2026-12-21. Verbesserungen von Muttersprachlern sind willkommen.

Beta · Apache-2.0 · Python 3.11 bis 3.13 · Neueste Version: [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/)

## Überblick

AIMeter ist ein anbieterneutrales, local-first und offline nutzbares Werkzeug für KI-FinOps und Messung, für Modelle, Agenten, Werkzeuge, Retrieval-Systeme, Workflows und Infrastruktur. Tokens sind keine Ergebnisse: AIMeter speichert portable Nutzungsdatensätze und unterscheidet gemessene, vom Anbieter gemeldete, vom Nutzer gelieferte, berechnete, zugeordnete, geschätzte und prognostizierte Werte. Das Paket heißt `aimeter-oss` (der frühere Name `openaimeter` bleibt als veraltete Kompatibilitätsschicht erhalten).

Dieses Projekt gehört zum Ökosystem [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) und ist auch einzeln nutzbar. Linux of AI ist ein unabhängiges Projekt und steht in keiner Verbindung zur Linux Foundation; es wird von ihr weder unterstützt noch gesponsert.

## Funktionen

- Versionierte Nutzungsdatensätze für Ereignisse zu Modellen, Agenten, Werkzeugen, Retrieval, Infrastruktur, Ergebnissen, Budgets, Preisen und Optimierung
- Exakte Kostenrechnung mit `Decimal` für API-Nutzung, Schätzungen lokaler Inferenz, Zuordnungen, Budgets, Prognosen und Einsparungen
- Vollständigkeitsbewusste Aggregate: Fehlen Kosten oder Ergebnisse, bleiben sie unbekannt und werden weder zur vollständigen Summe noch zum Budgetergebnis oder zu Kosten pro Erfolg
- Kosten pro erfolgreichem Ergebnis, Berichte nach Anbieter, Ergebnis- und Anomalieberichte sowie CSV-Export
- Lokale Speicherung in JSONL und SQLite; lokale, versionierte Preistabellen mit Quellenangabe
- OpenTelemetry-kompatible Feldzuordnungen (W3C-trace/span-Felder) und ein an FOCUS angelehnter Export

## Installation

```bash
pip install aimeter-oss
```

## Schnellstart

```bash
aimeter validate examples/provider_api/usage.json
aimeter ingest examples/provider_api/usage.json --database build/meter.db
aimeter summarize --database build/meter.db
aimeter report cost-per-success --database build/meter.db
```

## Grenzen

- Berechnete Kosten sind keine durch Rechnungen bestätigten Kosten; Preistabellen können veralten, und die Beta enthält nur fiktive Beispielpreise.
- Prognostizierte Einsparungen sind keine realisierten Einsparungen, und ein erfolgreicher API-Aufruf bedeutet nicht automatisch geschäftlichen Erfolg.
- AIMeter bewertet Budgets, setzt sie aber nicht selbst durch.
- Volle Konformität mit OpenTelemetry oder FOCUS wird nicht behauptet; der FOCUS-Export ist experimentell.
- Schema und API können sich vor 1.0 noch ändern.

## Sicherheit

Es wurden keine Sicherheitshinweise veröffentlicht.

Melden Sie eine Schwachstelle über **Report a vulnerability** im Security-Tab (private Schwachstellenmeldung von GitHub), nicht über ein öffentliches Issue. Siehe [SECURITY.md](SECURITY.md).

## Vollständige Dokumentation (Englisch)

Befehle, Konfiguration, API und die vollständige Liste der Grenzen stehen in der englischen [README](README.md).

## Lizenz

Veröffentlicht unter der [Apache License 2.0](LICENSE).
