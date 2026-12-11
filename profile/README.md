<div align="center">

  <img src="./assets/hero.svg" width="100%" alt="goldfinger. From transactions to trusted decisions." />
  <h3>법인카드 이상거래, 확인할 거래부터 보여드립니다.</h3>
  <p><strong>GOLDFINGER</strong>는 거래 점검부터 증빙 확인, 소명 요청, 신규 패턴 등록까지 이어지는<br />
  <strong>사람 중심의 윤리경영 감사 플랫폼</strong>입니다.</p>
  <p>
    <img src="https://img.shields.io/badge/SKALA-4th%20Final%20Project-635BFF?style=flat-square" alt="SKALA 4th Final Project" />
    <img src="https://img.shields.io/badge/Team-007-171B30?style=flat-square" alt="Team 007" />
    <img src="https://img.shields.io/badge/Approach-Human%20in%20the%20loop-635BFF?style=flat-square" alt="Human in the loop" />
  </p>
  <p>
    <a href="https://github.com/007-Gold-Finger/Goldfinger_FE"><strong>Frontend</strong></a> &nbsp; / &nbsp;
    <a href="https://github.com/007-Gold-Finger/Goldfinger_BE"><strong>Backend</strong></a> &nbsp; / &nbsp;
    <a href="https://github.com/007-Gold-Finger/Goldfinger_AI"><strong>AI &amp; Audit Engine</strong></a>
  </p>

</div>

<br />

## Why Goldfinger?

> 연간 약 **30만 건**의 법인카드 거래. 사람이 모든 거래와 증빙을 하나씩 대조하기에는 너무 많습니다.

Goldfinger는 **먼저 확인할 거래를 찾고, 왜 확인해야 하는지 설명**합니다. 룰에 걸렸다는 사실만 보여주는 데 그치지 않고 증빙 분석, 거래 맥락, 정상일 수 있는 정황을 함께 제시합니다. 최종 판정은 사람이 내립니다.

<br />

## From signal to decision

| 01 / Detect | 02 / Explain | 03 / Decide |
| :--- | :--- | :--- |
| 거래와 출입기록을 업로드하면 룰북으로 전건을 점검하고 새로운 패턴 후보를 탐색합니다. | 걸린 조건, 증빙 대조 결과, 겹치는 룰과 정상일 수 있는 정황을 한 화면에서 확인합니다. | 감사 담당자가 소명을 요청하고 거래를 판정합니다. 윤리경영 담당자는 새 패턴의 룰 등록을 결정합니다. |

```mermaid
flowchart LR
    A[거래 / 출입기록 / 증빙] --> B[전건 룰 점검]
    B --> C[확인할 거래와 근거]
    C --> D[소명 및 사람의 판정]
    B --> E[새 패턴 탐색]
    E --> F[재현 검증과 승인]
    F -. 승인된 룰 .-> B
```

<br />

## What we built

| Feature | Experience |
| :--- | :--- |
| **🔎 거래 검토** | 규칙에 걸린 거래를 먼저 보여주고, 상세 근거와 판정 이력을 연결합니다. |
| **🧾 증빙 분석** | OCR로 거래와 증빙을 대조하고 파일 재사용과 메타데이터를 확인합니다. 지원 대상 증빙에는 픽셀 분석도 수행합니다. |
| **💬 소명 요청** | Slack으로 직원에게 확인을 요청하고 답변과 첨부 증빙을 검토 흐름에 연결합니다. |
| **✨ 신규 패턴** | 기존 룰 밖의 후보를 탐색하고 재현 검증합니다. 실행 가능한 후보는 윤리경영 담당자 승인 후 룰로 등록합니다. |
| **📚 AI에게 묻기** | 규정과 점검 현황을 자연어로 묻고 조회 결과와 출처를 확인합니다. |

룰로 실행할 수 있는 신규 패턴은 승인 후 **발견된 업로드 단위부터 소급 점검**되며, 이후 업로드에도 적용됩니다.

<br />

## Built across three repositories

| Repository | Stack | Responsibility |
| :--- | :--- | :--- |
| **[Goldfinger_FE](https://github.com/007-Gold-Finger/Goldfinger_FE)** | React, Vite | 거래 검토, 소명, 패턴 검토, 룰북, 자료 업로드 화면 |
| **[Goldfinger_BE](https://github.com/007-Gold-Finger/Goldfinger_BE)** | Java 21, Spring Boot | 인증과 권한, 판정 및 소명 API, Slack 연동, 서비스 연결 |
| **[Goldfinger_AI](https://github.com/007-Gold-Finger/Goldfinger_AI)** | Python, FastAPI | 데이터 정제, 룰 엔진, 증빙 분석, 신규 패턴 탐색 |

<br />

## Team operations

| Platform | 팀에서 하는 일 |
| :--- | :--- |
| [Goldfinger Deploy](https://github.com/007-Gold-Finger/Goldfinger_Deploy) | 서비스별 배포 버전과 준비 상태를 확인하고, 빌드·배포 실행 기록을 살펴봅니다. |
| [DB_Check](https://github.com/007-Gold-Finger/DB_Check) | S3·EFS에서 업로드한 파일을 찾고, RDS에서 거래가 예상대로 적재됐는지 확인합니다. |
| [Goldfinger Delivery Ops](https://github.com/007-Gold-Finger/goldfinger-delivery-ops) | PM이 버전별 QA 결과와 운영 지표를 검토하고 납품 승인·보류 사유를 기록합니다. |

<div align="center">

  <p>
    <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/Spring_Boot-20232A?style=for-the-badge&amp;logo=springboot&amp;logoColor=6DB33F" alt="Spring Boot" />
    <img src="https://img.shields.io/badge/FastAPI-20232A?style=for-the-badge&amp;logo=fastapi&amp;logoColor=009688" alt="FastAPI" />
    <img src="https://img.shields.io/badge/PostgreSQL-20232A?style=for-the-badge&amp;logo=postgresql&amp;logoColor=4169E1" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Redis-20232A?style=for-the-badge&amp;logo=redis&amp;logoColor=FF4438" alt="Redis" />
  </p>
  <p><strong>AI finds the signal. People make the call.</strong></p>
  <sub>SKALA 4th Final Project / Team 007</sub>

</div>
