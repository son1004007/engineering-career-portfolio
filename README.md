# Backend Engineer - AI Integration & Reliable Systems

[공개 포트폴리오 보기](https://son1004007.github.io/engineering-career-portfolio/) | [문서 목차](DOC_INDEX.md)

업무 요구사항을 **데이터, 권한, 처리 상태와 실패 조건이 명확한 백엔드 시스템으로 구현**합니다.

AI 기능은 결과를 그대로 신뢰하지 않고 서버의 검증과 사람의 승인 안에서 실제 업무와 연결합니다. Java/Spring과 Python/FastAPI를 업무 특성에 따라 사용해 왔으며, 두 기술 축 모두 회사 코드와 독립된 공개 재현 프로젝트로 검증합니다. SQL, PostgreSQL, Docker와 LLM은 필요한 문제를 해결하기 위한 도구로 사용하며, 자동 테스트와 실제 실행 환경 검증으로 동작 범위와 실패 조건을 확인합니다.

## 대표 실무 프로젝트

- [논문과 특허 검색 및 검토 업무를 자동화](03_portfolio/case-studies/work-projects.md#research)
- [교직원의 자연어 질문을 학생 데이터 조회로 연결](03_portfolio/case-studies/work-projects.md#education)
- [Excel 입력부터 주차수요예측 웹서비스까지 연결](03_portfolio/case-studies/work-projects.md#parking)
- [AI 분석 작업과 결과 파일을 분리하고 추적](03_portfolio/case-studies/work-projects.md#agent)

실무에서 직접 담당한 기능과 업무 기여를 먼저 소개합니다. 개인 프로젝트 및 독립 공개 검증은 기업 도입 성과가 아닌 보조 자료입니다.

## 제가 잘하는 일

| 역량 | 쉽게 설명하면 | 기술적으로는 |
|---|---|---|
| 업무 요구사항을 시스템으로 구조화 | 모호한 요청을 구현 범위, 처리 단계와 완료 조건으로 정리합니다 | system boundary, state, transaction, acceptance criteria |
| 백엔드와 데이터 연결 | 화면이나 AI 기능이 실제 업무 데이터와 안전하게 연결되도록 만듭니다 | API, SQL, Oracle, PostgreSQL, Spring Boot, FastAPI |
| AI 기능 통합 | AI가 제안할 일과 서버 또는 사람이 최종 책임질 일을 분리합니다 | LLM integration, structured output validation, Text2SQL/NL2SQL |
| 잘못된 처리 차단 | 권한이 없거나 입력과 결과가 잘못되면 중요한 처리가 진행되지 않게 합니다 | RBAC, validation, idempotency, fail-closed |
| 실제 동작 검증 | 정상 상황뿐 아니라 실패, 권한, 중복과 외부 장애까지 확인합니다 | unit/integration/E2E, regression, eval |
| 배포와 복구 | 개발한 시스템을 실행하고 상태를 확인하며 문제가 생기면 복구할 수 있게 합니다 | Linux, Docker, Tomcat, Nginx, CI/CD, health check, rollback |

## 보조 자료: 공개 검증으로 확인한 것

- `OpsMate Local`: 실제 Ollama `gemma3:12b` 모델로 9개 핵심 업무 시나리오 E2E 전건 성공
- `OpsMate Local`: `2026-08-29` 실제 Internet HTTPS 경로에서 사용자 작업 분리, rate limit, DB/model 비노출, close/reopen 검증
- `Text2SQL Workspace`: Python/FastAPI 멀티사용자 API에서 사용자별 workspace/query 격리, 생성 SQL의 서버 검증, PostgreSQL read-only 실행과 결과 기반 평가를 독립 공개 샘플로 구현
- `Text2SQL Workspace`: Docker/PostgreSQL E2E에서 안전한 조회, 다른 사용자 접근 차단, 위험 SQL 차단, 전용 DB reader의 `SELECT` 성공/쓰기 실패, DB host 비노출을 검증
- 인증과 권한, 데이터 정합성, 배포와 복구, 업무 규칙 일관성 문제를 회사 코드와 독립된 합성 Java/Spring 샘플로 재현하고 정상, 실패, 경계 조건을 자동 테스트로 검증

각 결과는 해당 프로젝트의 공개 evidence와 테스트 결과에서 다시 확인할 수 있습니다. 작은 합성 평가 결과나 실제 모델 응답시간 같은 수치는 검증 범위 안에서만 사용하고, 장기 SLA, 대규모 사용자 운영, 실제 회사 운영 성능처럼 확인하지 않은 범위는 주장하지 않습니다.

## 독립 공개 프로젝트 (구현 검증 자료)

### 1. 개인 기술 검증 사례 - OpsMate Local

자연어 구매 요청에 AI가 초안을 제안하되, 권한 확인, 업무 상태 변경, 승인과 발주는 서버가 최종 통제하도록 만든 Spring Boot 프로젝트입니다.

쉽게 말하면 **AI는 도와주지만 중요한 업무 결정은 기존 시스템의 규칙과 사람의 승인 안에서만 일어나도록 만든 것**입니다.

기술적으로는 다음을 검증했습니다.

- 역할과 상태에 따른 승인, 반려, 발주 통제
- 중복 발주 방지와 감사 이벤트 기록
- 잘못된 모델 결과와 모델 장애 시 저장 전 안전 중단
- 사용자별 session workspace 격리와 rate limit
- PostgreSQL 역할 분리, Docker network와 외부 노출 제한
- 실제 로컬 LLM E2E와 public HTTPS 경계 검증
- normal close, same-digest reopen, emergency close와 recovery 절차

[프로젝트 설명과 코드](02_projects/opsmate-local/README.md) | [실제 모델 E2E 증거](02_projects/opsmate-local/docs/REAL_MODEL_E2E_EVIDENCE.md) | [공개 배포 E2E 증거](02_projects/opsmate-local/docs/PUBLIC_DEPLOYMENT_E2E_EVIDENCE.md)

### 2. 여러 사용자의 자연어 데이터 조회를 안전하게 분리 - Text2SQL Workspace

Python/FastAPI로 여러 사용자가 각자의 workspace에서 자연어로 데이터를 조회하고, 모델이 제안한 SQL을 서버와 데이터베이스가 함께 통제하는 독립 공개 서비스를 구현했습니다.

핵심은 단순한 LLM 호출이 아니라 **모델 출력은 신뢰하지 않고, 사용자 소유권과 SQL 정책을 확인한 뒤 읽기 전용 DB 권한으로만 실행하는 것**입니다.

- Python / FastAPI 기반 멀티사용자 API
- 사용자별 workspace, query history와 retry attempt 분리
- replaceable `Text2SqlModel`과 외부 API가 필요 없는 deterministic fixture
- SQLGlot 기반 single-statement, SELECT-only, table allowlist 검증
- PostgreSQL 전용 analytics reader와 application metadata 권한 분리
- generation / validation / execution / correctness 단계별 결과 분리
- SQL 문자열이 아니라 실제 columns/rows를 비교하는 result-based evaluation
- Docker Compose에서 API loopback 노출, PostgreSQL host 비노출, DB reader write 거부를 E2E로 검증

현재 합성 evaluation fixture는 2건이며 deterministic model과 PostgreSQL runtime에서 generation/validation/execution/correctness 전 단계를 통과했습니다. 이는 **평가 파이프라인 검증**이지 실제 LLM 정확도 100%를 의미하지 않습니다.

[공개 저장소](https://github.com/son1004007/text2sql-workspace) | [PostgreSQL/Docker 검증 근거](https://github.com/son1004007/text2sql-workspace/blob/main/docs/POSTGRES_DOCKER_EVIDENCE.md) | [공개 범위 검토](https://github.com/son1004007/text2sql-workspace/blob/main/docs/SECURITY_DISCLOSURE_REVIEW.md)

### 3. 기존 시스템의 문제를 작게 재현하고 검증 - Engineering Case Studies

회사 코드를 공개하지 않고, 실제 업무에서 다뤘던 문제를 일반화한 합성 샘플로 다시 구현해 판단 과정과 테스트를 보여줍니다.

| 문제 | 쉽게 설명하면 | 검증 초점 |
|---|---|---|
| [사용자 로그인과 권한 통합](03_portfolio/case-studies/spring-security-auth-bridge.md) | 서로 다른 로그인 방식에서도 사용자와 권한이 잘못 연결되지 않게 함 | 인증 위조, 권한 오류, session 경계 |
| [복잡한 기간 조회의 데이터 정합성](03_portfolio/case-studies/mybatis-query-correctness.md) | 여러 연도와 월을 조회할 때 빠지거나 겹치는 데이터가 없도록 함 | 기간 경계, 중복, 누락 |
| [배포와 복구를 환경에 덜 의존하게 구성](03_portfolio/case-studies/war-deployment-portability.md) | 서버 환경이 달라도 같은 애플리케이션을 안전하게 배포하고 복구할 수 있게 함 | 설정 분리, health check, rollback |
| [업무 규칙을 여러 계층에서 일관되게 유지](03_portfolio/case-studies/business-rule-consistency.md) | 사용자 식별과 최신 기준이 화면, API, DB에서 다르게 적용되지 않게 함 | 계층 간 규칙 일관성, 잘못된 상태 차단 |

## AI를 개발에 활용하는 방식

AI는 조사, 구현과 리뷰를 빠르게 만드는 도구로 사용합니다. 완료 여부는 AI의 설명이 아니라 테스트와 실제 실행 결과로 판단합니다.

```text
문제와 제약 정리
-> 구현 계획
-> AI를 활용한 탐색과 구현
-> 자동 테스트와 독립 검토
-> 실제 실행 환경 검증
-> 결과와 한계 기록
```

사람은 목표, 제약, 허용 범위와 최종 판단을 맡고, AI는 탐색, 구현과 검토를 가속합니다. 다른 AI나 개발자가 작업을 이어받아도 현재 상태와 검증 기준을 복원할 수 있도록 repository 규칙, 상태 문서와 evidence를 함께 관리합니다.

자세한 방식은 [How I Engineer](HOW_I_ENGINEER.md)에서 설명합니다.

## 실무 경험 하이라이트

- 백엔드 웹 서비스와 API, 데이터베이스 조회와 업무 규칙 구현
- Python/FastAPI 기반 데이터와 AI 응용 서비스 구현과 검증
- 데이터 분석 결과를 실제 사용자 화면과 API로 서비스화
- AI 작업의 사용자별 공간 분리와 결과물 추적 구조 구현
- 인증, 권한, 감사와 실패 처리 관점을 반영한 시스템 설계
- Linux, Docker, Tomcat, Nginx와 CI/CD 기반 배포와 운영
- 테스트, 로그, 실행 결과와 문서를 연결한 검증 중심 업무 방식

비공개 업무 사례는 회사 자산을 공개하지 않는 범위에서 [기술 사례](03_portfolio/case-studies/README.md)로 정리했습니다.

## 사용하는 기술

기술은 목적에 따라 선택합니다. 아래는 실제 프로젝트에서 사용하거나 공개 샘플로 검증한 주요 도구입니다.

| 영역 | 사용 경험 |
|---|---|
| Backend | Java, Spring Boot, Spring MVC, Spring Security, JPA, MyBatis, Python, FastAPI |
| Data | Oracle, PostgreSQL, SQL, CSV/Excel 처리 |
| AI integration | Text2SQL/NL2SQL, LLM integration, structured output validation |
| Operations | Linux, Docker, Tomcat, Nginx, Jenkins, GitHub Actions |
| Engineering | 인증, 권한, 상태 전이, 멱등성, 트랜잭션, 감사 이벤트, 테스트와 evidence 관리 |

## 테스트 실행

대표 공개 Java 구현은 각 프로젝트의 Maven Wrapper로 재현할 수 있습니다.

```powershell
cd 02_projects\opsmate-local
.\mvnw.cmd -q clean verify

cd ..\case-study-samples\spring-security-auth-bridge
.\mvnw.cmd -q clean verify
```

Python/FastAPI Text2SQL 공개 구현은 별도 저장소에서 재현할 수 있습니다.

```bash
git clone https://github.com/son1004007/text2sql-workspace.git
cd text2sql-workspace
python -m pip install -e '.[dev]'
python -m pytest
python scripts/docker_e2e.py
```

저장소 전체 링크, 공개 문구와 상태 정합성 검사는 다음 명령으로 확인합니다.

```powershell
python -B -m unittest discover -s tests -p "test_*.py" -v
```

## 공개 범위

이 저장소와 연결된 공개 샘플에는 회사 코드, 고객 데이터, 내부 URL, 접속 정보와 실제 업무 규칙을 포함하지 않습니다. 실무 사례는 본인이 담당한 문제를 일반화해 설명하고, 공개 코드는 합성 데이터로 별도 구현합니다. 검증하지 않은 성능, 장기 운영이나 팀 전체 성과를 개인 성과로 확대해서 표현하지 않습니다.
