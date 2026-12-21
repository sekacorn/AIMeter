# AIMeter

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**AI에 드는 비용과 성과, 그리고 컴퓨팅과 모델 사용을 성공적인 결과로 바꾸는 효율을 측정합니다.**

> 이 문서는 영어 [README](README.md)를 번역한 요약본이며, 내용은 영어판이 우선합니다. 마지막 동기화: 2026-12-21. 원어민의 번역 개선을 환영합니다.

Beta · Apache-2.0 · Python 3.11~3.13 · 최신 버전: [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/)

## 개요

AIMeter는 모델, 에이전트, 도구, 검색 시스템, 워크플로, 인프라를 위한 벤더 중립적이고 로컬 우선이며 오프라인에서도 쓸 수 있는 AI FinOps·측정 도구입니다. 토큰은 성과가 아닙니다. AIMeter는 이식 가능한 사용 기록을 저장하고 실측값, 제공자 보고값, 사용자 입력값, 계산값, 배분값, 추정값, 예측값을 구분합니다. 패키지 이름은 `aimeter-oss`입니다(이전 이름 `openaimeter`는 지원 중단된 호환 계층으로 남아 있습니다).

이 프로젝트는 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 생태계의 일부이며 단독으로도 사용할 수 있습니다. Linux of AI는 독립 오픈소스 프로젝트로, Linux Foundation과 제휴, 보증, 후원 관계가 없습니다.

## 기능

- 모델, 에이전트, 도구, 검색, 인프라, 결과, 예산, 가격, 최적화 이벤트를 위한 버전 지정 사용 기록
- `Decimal`을 이용한 정확한 비용 계산: 제공자 API 사용량, 로컬 추론 추정, 배분, 예산, 예측, 절감액
- 완전성을 고려한 집계: 비용이나 결과가 빠지면 '알 수 없음'으로 남으며 완전한 합계, 예산 판정, 성공당 비용이 되지 않습니다
- 성공한 결과당 비용, 제공자 보고서, 결과 보고서, 이상 징후 보고서, CSV 내보내기
- 로컬 JSONL 및 SQLite 저장소, 출처를 명시한 버전 지정 로컬 가격표
- OpenTelemetry 호환 필드 매핑 도우미(W3C trace/span 필드)와 FOCUS를 참고한 내보내기 도우미

## 설치

```bash
pip install aimeter-oss
```

## 빠른 시작

```bash
aimeter validate examples/provider_api/usage.json
aimeter ingest examples/provider_api/usage.json --database build/meter.db
aimeter summarize --database build/meter.db
aimeter report cost-per-success --database build/meter.db
```

## 한계

- 계산된 비용은 청구서로 확인된 비용이 아닙니다. 가격표는 오래될 수 있으며 Beta에는 가상의 예시 가격만 포함됩니다.
- 예상 절감액은 실현된 절감액이 아니며, API 성공이 곧 비즈니스 성공은 아닙니다.
- AIMeter는 예산을 평가할 뿐 스스로 집행하지 않습니다.
- OpenTelemetry나 FOCUS를 완전히 준수한다고 주장하지 않습니다. FOCUS 내보내기는 실험적입니다.
- 1.0 이전에 스키마와 API가 바뀔 수 있습니다.

## 보안

공개된 보안 권고가 없습니다.

취약점은 Security 탭의 **Report a vulnerability**(GitHub 비공개 취약점 보고)로 알려 주세요. 공개 issue는 사용하지 마세요. 자세한 내용은 [SECURITY.md](SECURITY.md)를 참고하세요.

## 전체 문서 (영어)

명령어, 설정, API, 전체 한계 목록은 영어 [README](README.md)를 참고하세요.

## 라이선스

[Apache License 2.0](LICENSE)을 따릅니다.
