# AIMeter

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Português (Brasil)</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Mede quanto a IA custa, o que ela entrega e com que eficiência transforma computação e uso de modelos em resultados bem-sucedidos.**

> Este documento é um resumo traduzido do [README](README.md) em inglês; em caso de divergência, vale a versão em inglês. Última sincronização: 2026-12-21. Melhorias de falantes nativos são bem-vindas.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Versão mais recente: [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/)

## Visão geral

AIMeter é um kit de FinOps e medição de IA neutro em relação a fornecedores, local em primeiro lugar e utilizável offline, para modelos, agentes, ferramentas, sistemas de recuperação, fluxos de trabalho e infraestrutura. Tokens não são resultados: o AIMeter guarda registros de uso portáveis que distinguem valores medidos, informados pelo provedor, fornecidos pelo usuário, calculados, alocados, estimados e projetados. O pacote é `aimeter-oss` (o nome anterior, `openaimeter`, continua como camada de compatibilidade obsoleta).

Este projeto faz parte do ecossistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) e pode ser usado de forma independente. Linux of AI é um projeto independente e não é afiliado, endossado nem patrocinado pela Linux Foundation.

## Recursos

- Registros de uso versionados para eventos de modelos, agentes, ferramentas, recuperação, infraestrutura, resultados, orçamentos, preços e otimização
- Contabilidade exata com `Decimal` para uso de APIs de provedores, estimativas de inferência local, alocações, orçamentos, previsões e economias
- Agregados atentos à completude: um custo ou resultado ausente continua desconhecido e não vira um total completo, um resultado de orçamento nem um custo por sucesso
- Custo por resultado bem-sucedido, relatórios por provedor, de resultados e de anomalias, e exportação CSV
- Armazenamento local em JSONL e SQLite; tabelas de preços locais, versionadas e com a fonte indicada
- Auxiliares de mapeamento de campos compatíveis com OpenTelemetry (campos trace/span do W3C) e exportação inspirada no FOCUS

## Instalação

```bash
pip install aimeter-oss
```

## Início rápido

```bash
aimeter validate examples/provider_api/usage.json
aimeter ingest examples/provider_api/usage.json --database build/meter.db
aimeter summarize --database build/meter.db
aimeter report cost-per-success --database build/meter.db
```

## Limitações

- O custo calculado não é o custo confirmado em fatura; as tabelas de preços podem ficar desatualizadas e a Beta inclui apenas preços fictícios de exemplo.
- Economia projetada não é economia realizada, e uma chamada de API bem-sucedida não significa automaticamente sucesso de negócio.
- O AIMeter avalia orçamentos, mas não os impõe por conta própria.
- Não afirma conformidade total com OpenTelemetry nem com FOCUS; a exportação FOCUS é experimental.
- O esquema e a API podem mudar antes da 1.0.

## Segurança

Nenhum aviso de segurança foi publicado.

Para relatar uma vulnerabilidade, use **Report a vulnerability** na aba Security (relato privado de vulnerabilidades do GitHub), não uma issue pública. Veja [SECURITY.md](SECURITY.md).

## Documentação completa (em inglês)

Os comandos, a configuração, a API e a lista completa de limitações estão no [README](README.md) em inglês.

## Licença

Distribuído sob a [Apache License 2.0](LICENSE).
