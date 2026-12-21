# AIMeter

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <strong>Español</strong> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Mide cuánto cuesta la IA, qué consigue y con qué eficiencia convierte el cómputo y el uso de modelos en resultados exitosos.**

> Este documento es un resumen traducido del [README](README.md) en inglés; en caso de diferencia, prevalece la versión en inglés. Última sincronización: 2026-12-21. Se agradecen mejoras de hablantes nativos.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Última versión: [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/)

## Resumen

AIMeter es un kit de FinOps y medición de IA neutral respecto al proveedor, local primero y utilizable sin conexión, para modelos, agentes, herramientas, sistemas de recuperación, flujos de trabajo e infraestructura. Los tokens no son resultados: AIMeter guarda registros de uso portables que distinguen valores medidos, informados por el proveedor, aportados por el usuario, calculados, asignados, estimados y proyectados. El paquete es `aimeter-oss` (el nombre anterior, `openaimeter`, se mantiene como capa de compatibilidad obsoleta).

Este proyecto forma parte del ecosistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) y se puede usar por separado. Linux of AI es un proyecto independiente y no está afiliado, respaldado ni patrocinado por la Linux Foundation.

## Funciones

- Registros de uso versionados para eventos de modelos, agentes, herramientas, recuperación, infraestructura, resultados, presupuestos, precios y optimización
- Contabilidad exacta con `Decimal` para uso de API de proveedores, estimaciones de inferencia local, asignaciones, presupuestos, previsiones y ahorros
- Agregados conscientes de la completitud: un coste o resultado ausente sigue siendo desconocido y no se convierte en un total completo, un resultado de presupuesto ni un coste por éxito
- Coste por resultado exitoso, informes por proveedor, de resultados y de anomalías, y exportación CSV
- Almacenamiento local en JSONL y SQLite; tablas de precios locales, versionadas y con su fuente indicada
- Ayudas de correspondencia de campos compatibles con OpenTelemetry (campos trace/span de W3C) y exportación inspirada en FOCUS

## Instalación

```bash
pip install aimeter-oss
```

## Inicio rápido

```bash
aimeter validate examples/provider_api/usage.json
aimeter ingest examples/provider_api/usage.json --database build/meter.db
aimeter summarize --database build/meter.db
aimeter report cost-per-success --database build/meter.db
```

## Limitaciones

- El coste calculado no es el coste confirmado por factura; las tablas de precios pueden quedar obsoletas y la Beta solo incluye precios ficticios de ejemplo.
- El ahorro proyectado no es ahorro realizado, y que una llamada a la API tenga éxito no implica automáticamente éxito de negocio.
- AIMeter evalúa los presupuestos, pero no los hace cumplir por sí mismo.
- No afirma una conformidad completa con OpenTelemetry ni con FOCUS; la exportación FOCUS es experimental.
- El esquema y la API pueden cambiar antes de la 1.0.

## Seguridad

No se ha publicado ningún aviso de seguridad.

Para informar de una vulnerabilidad, usa **Report a vulnerability** en la pestaña Security (informe privado de vulnerabilidades de GitHub), no un issue público. Consulta [SECURITY.md](SECURITY.md).

## Documentación completa (en inglés)

Los comandos, la configuración, la API y la lista completa de limitaciones están en el [README](README.md) en inglés.

## Licencia

Distribuido bajo la [Apache License 2.0](LICENSE).
