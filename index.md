---
title: "Backend Engineer - AI Integration & Reliable Systems"
page_description: "업무 요구사항을 안전한 백엔드 시스템으로 구현하고 AI 기능을 서버 검증과 실제 실행 증거로 연결하는 손기석의 엔지니어 포트폴리오"
permalink: /
---

<section class="hero" id="about" aria-labelledby="hero-title">
  <div class="shell hero__grid">
    <div>
      <p class="eyebrow">Backend / AI Integration / Reliable Systems</p>
      <h1 id="hero-title"><em>AI와 데이터로 실제 업무를 개선하는</em> 백엔드 개발자입니다.</h1>
      <p class="hero__lead">현업 요구를 분석하고 Python으로 데이터를 처리하며 AI, API, DB와 Java/Spring 웹서비스를 연결합니다. 기능 구현부터 결과 검증까지 책임 범위를 명확히 하고 업무에 활용할 수 있는 결과를 만듭니다.</p>
      <div class="button-row">
        <a class="button" href="{{ '/#flagship' | relative_url }}">대표 실무 프로젝트 보기</a>
        <a class="button button--secondary" href="{{ '/HOW_I_ENGINEER/' | relative_url }}">개발 방식 보기</a>
      </div>
    </div>

    <aside class="hero__panel" aria-label="핵심 엔지니어링 역량">
      <p>핵심 엔지니어링 역량</p>
      <dl>
        <div>
          <dt>Backend systems</dt>
          <dd>업무 규칙, 데이터와 권한을 API와 DB에 연결</dd>
        </div>
        <div>
          <dt>Controlled AI</dt>
          <dd>AI가 제안할 일과 서버 또는 사람이 책임질 일을 분리</dd>
        </div>
        <div>
          <dt>Reliable delivery</dt>
          <dd>정상 동작뿐 아니라 실패, 배포와 복구까지 실제로 검증</dd>
        </div>
      </dl>
    </aside>
  </div>
</section>

<section class="section section--soft" id="flagship" aria-labelledby="flagship-title">
  <div class="shell">
    <div class="section-heading"><div><p class="eyebrow">대표 실무 프로젝트</p><h2 id="flagship-title">AI와 데이터를 실제 업무에 연결한 경험</h2></div><p>본인 담당 기능과 업무 기여를 먼저 소개합니다. 고객명과 내부 자료는 비공개로 유지합니다.</p></div>
    <article class="project-panel" id="research-project">
      <div class="project-panel__main">
        <p class="eyebrow">제조 연구개발 / 실무</p>
        <h3>논문과 특허 검색 및 검토 업무를 자동화</h3>
        <p><strong>업무 문제:</strong> 연구자가 소재 개발에 필요한 자료를 찾아 검토해야 했습니다.</p>
        <p><strong>직접 수행:</strong> 자연어 검색 조건을 구조화하고 외부 문헌 API, AI 관련성 검토, 사용자 선택과 원문 확보 기능을 연결했습니다.</p>
        <p class="case-card__focus"><strong>업무 기여:</strong> 연구 자료 수집과 검토를 지원하여 소재 개발 및 검증 업무 효율 개선에 기여했습니다.</p>
        <p><strong>사용 기술:</strong> Python, LLM, 외부 API, SQL</p>
        <a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#research">담당 범위와 검증 보기</a>
      </div>
      <div class="project-panel__flow">
        <h4>업무 처리 흐름</h4>
        <ol class="flow-list"><li>자연어 요구</li><li>문헌 검색</li><li>AI 관련성 검토</li><li>사용자 선택</li></ol>
      </div>
    </article>

    <article class="project-panel" id="education-project">
      <div class="project-panel__main">
        <p class="eyebrow">대학 학생 관리 / 실무</p>
        <h3>교직원의 자연어 질문을 학생 데이터 조회로 연결</h3>
        <p><strong>업무 문제:</strong> 교직원이 SQL 작성 없이 필요한 학생 정보를 확인할 수 있어야 했습니다.</p>
        <p><strong>직접 수행:</strong> Python/FastAPI 기반 Text2SQL을 구현하고 업무 질문 13개로 모델 4종을 비교한 뒤 별도 질문 29개로 재검증했습니다.</p>
        <p class="case-card__focus"><strong>업무 기여:</strong> 학생 정보 활용과 맞춤형 지원 업무에 기여했습니다.</p>
        <p><strong>사용 기술:</strong> Python, FastAPI, LLM, PostgreSQL</p>
        <a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#education">담당 범위와 검증 보기</a>
      </div>
      <div class="project-panel__flow">
        <h4>업무 처리 흐름</h4>
        <ol class="flow-list"><li>자연어 질문</li><li>SQL 생성</li><li>읽기 전용 검증</li><li>조회 결과 제공</li></ol>
      </div>
    </article>

    <article class="project-panel" id="parking-project">
      <div class="project-panel__main">
        <p class="eyebrow">교통시설 운영 / 주차수요예측 실무</p>
        <h3>Excel 입력부터 주차수요예측 웹서비스까지 연결</h3>
        <p><strong>업무 문제:</strong> 주차수요예측 업무 데이터를 Excel로 입력하고 웹에서 활용할 수 있는 연계 기능이 필요했습니다.</p>
        <p><strong>직접 수행:</strong> 업로드 데이터를 Python으로 처리하고 SQL로 DB에 저장하도록 구현했습니다. Java/Spring 웹서비스에서 데이터를 활용하도록 연계했습니다.</p>
        <p class="case-card__focus"><strong>업무 기여:</strong> 담당자가 Excel로 입력한 데이터를 DB에 저장하고 웹에서 활용할 수 있는 업무 흐름을 구현했습니다.</p>
        <p><strong>추가 검증 경험:</strong> 같은 데이터 분석 사업의 화면, 다운로드 파일, 이력 조회 및 DB 결과를 비교하고 불일치 원인을 분석해 담당 기능을 수정했습니다.</p>
        <p><strong>사용 기술:</strong> Python, Excel, SQL, Java, Spring</p>
        <a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#parking">담당 범위와 검증 보기</a>
      </div>
      <div class="project-panel__flow">
        <h4>업무 처리 흐름</h4>
        <ol class="flow-list"><li>Excel 업로드</li><li>Python 데이터 처리</li><li>SQL / DB 저장</li><li>Java/Spring 웹서비스</li></ol>
      </div>
    </article>

    <article class="project-panel" id="agent-project">
      <div class="project-panel__main">
        <p class="eyebrow">AI 분석 서비스 / 실무 구성요소</p>
        <h3>AI 분석 작업과 결과 파일을 분리하고 추적</h3>
        <p><strong>업무 문제:</strong> 분석 결과가 섞이거나 생성 경위를 확인할 수 없는 문제를 예방해야 했습니다.</p>
        <p><strong>직접 수행:</strong> 작업별 workspace, 안전한 저장 경로, artifact 및 manifest 저장 구조를 구현하고 경로 탈출 방지 관련 테스트를 수행했습니다.</p>
        <p class="case-card__focus"><strong>업무 기여:</strong> 작업별 산출물과 생성 이력을 추적할 수 있는 구성요소를 마련했습니다.</p>
        <p><strong>사용 기술:</strong> Python, FastAPI 계열 schema, pytest</p>
        <a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#agent">담당 범위와 검증 보기</a>
      </div>
      <div class="project-panel__flow">
        <h4>업무 처리 흐름</h4>
        <ol class="flow-list"><li>분석 작업</li><li>작업 공간 분리</li><li>산출물 저장</li><li>생성 이력 추적</li></ol>
      </div>
    </article>
  </div>
</section>

<section class="section" id="additional-work" aria-labelledby="additional-work-title">
  <div class="shell">
    <div class="section-heading"><div><p class="eyebrow">업무시스템 개발</p><h2 id="additional-work-title">데이터 품질과 안전한 업무 연계</h2></div><p>AI 서비스 개발에도 필요한 기존 업무시스템과 데이터 처리 경험입니다.</p></div>
    <div class="card-grid">
      <article class="case-card"><p class="eyebrow">물류관리</p><h3>입출고 수량의 정확성 개선</h3><p>Oracle 데이터와 SQL을 분석해 수량 오류를 수정하고 일별 입출고 통계 화면을 개발했습니다.</p><a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#logistics">업무 기여 보기</a></article>
      <article class="case-card"><p class="eyebrow">대학 업무시스템</p><h3>사용자별 안전한 데이터 접근</h3><p>Spring Security와 SSO 연계, 역할별 화면 접근 및 데이터 조회 조건을 구현하고 확인했습니다.</p><a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#access">업무 기여 보기</a></article>
      <article class="case-card"><p class="eyebrow">공공 데이터</p><h3>외부 데이터 수집부터 API 제공까지</h3><p>Python으로 외부 API를 수집하고 DB에 적재한 뒤 Java/Spring 조회 API로 제공했습니다.</p><a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#data-api">업무 기여 보기</a></article>
    </div>
  </div>
</section>

<section class="section section--soft" id="capabilities" aria-labelledby="capabilities-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">제가 잘하는 일</p>
        <h2 id="capabilities-title">백엔드 역할을 중심으로 데이터, AI, 보안과 운영을 연결합니다.</h2>
      </div>
      <p>먼저 쉽게 이해할 수 있는 결과를 설명하고, 필요한 경우 아래에 구현 기술과 검증 근거를 붙입니다.</p>
    </div>

    <div class="link-grid">
      <article class="link-card">
        <span class="link-card__label">Problem framing</span>
        <h3>모호한 요청을 구현 가능한 범위로 정리합니다.</h3>
        <p>누가 사용하는지, 어떤 처리가 필요한지, 무엇을 성공과 실패로 볼지 먼저 정리합니다. 기술적으로는 system boundary, state, transaction과 acceptance criteria를 다룹니다.</p>
      </article>
      <article class="link-card">
        <span class="link-card__label">Backend & data</span>
        <h3>업무 규칙과 데이터를 실제 기능으로 연결합니다.</h3>
        <p>화면, API, DB와 분석 결과가 하나의 사용자 흐름으로 이어지게 만듭니다. Spring Boot, FastAPI, SQL, Oracle과 PostgreSQL을 사용해 왔습니다.</p>
      </article>
      <article class="link-card">
        <span class="link-card__label">AI integration</span>
        <h3>AI를 쓰되 중요한 결정은 시스템이 통제합니다.</h3>
        <p>LLM은 초안, 검색과 질의를 돕고, 권한, 상태와 업무 규칙은 서버가 최종 확인합니다. Text2SQL/NL2SQL과 structured output 검증을 적용했습니다.</p>
      </article>
      <article class="link-card">
        <span class="link-card__label">Verification</span>
        <h3>만들었다는 설명보다 실제 동작을 확인합니다.</h3>
        <p>정상 상황뿐 아니라 실패, 권한, 중복, 잘못된 입력과 외부 시스템 장애를 테스트하고 가능한 경우 실제 실행 환경에서 E2E로 다시 확인합니다.</p>
      </article>
      <article class="link-card">
        <span class="link-card__label">Security</span>
        <h3>잘못된 사용자와 잘못된 결과가 중요한 처리로 이어지지 않게 합니다.</h3>
        <p>인증과 권한, 사용자별 작업 분리, 감사 기록과 안전한 실패 처리를 백엔드 설계에 함께 반영합니다.</p>
      </article>
      <article class="link-card">
        <span class="link-card__label">Operations</span>
        <h3>배포하고 상태를 확인하고 다시 복구할 수 있게 합니다.</h3>
        <p>Linux, Docker, Tomcat, Nginx와 CI/CD 환경에서 health check, rollback, network boundary와 복구 절차를 확인합니다.</p>
      </article>
    </div>
  </div>
</section>

<section class="section" id="evidence" aria-labelledby="evidence-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">공개 검증</p>
        <h2 id="evidence-title">공개 코드로 구현 역량을 추가 확인할 수 있습니다.</h2>
      </div>
      <p>합성 데이터를 사용한 독립 재현 및 테스트 자료입니다. 실제 기업 도입 성과가 아닙니다.</p>
    </div>

    <div class="card-grid">
      <article class="case-card">
        <div class="case-card__topline"><span class="status-badge status-badge--sample-verified">Python / PostgreSQL E2E</span></div>
        <h3>Text2SQL Workspace: 사용자 격리와 읽기 전용 DB 경계를 실제 runtime에서 검증</h3>
        <p>Python/FastAPI 멀티사용자 API에서 자연어 질문을 SQL로 연결하고 PostgreSQL Docker runtime에서 사용자별 workspace, SQL 정책과 DB 권한을 함께 확인했습니다.</p>
        <p class="case-card__focus"><strong>실패 경계:</strong> 다른 사용자 접근 차단, 위험 SQL 실행 전 차단, analytics reader의 write 거부</p>
      </article>
      <article class="case-card">
        <div class="case-card__topline"><span class="status-badge status-badge--sample-verified">독립 재현 사례</span></div>
        <h3>업무에서 자주 발생하는 실패 조건을 합성 샘플로 재현</h3>
        <p>로그인과 권한, 데이터 정합성, 배포와 복구, 업무 규칙 일관성 문제를 회사 코드와 독립된 Java/Spring 샘플로 다시 구현했습니다.</p>
        <p class="case-card__focus"><strong>검증:</strong> 정상 흐름과 함께 권한 오류, 기간 경계, 잘못된 설정과 상태 불일치를 자동 테스트</p>
      </article>
    </div>
  </div>
</section>

<section class="section" id="text2sql" aria-labelledby="text2sql-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">Python / Data & AI Backend</p>
        <h2 id="text2sql-title">모델이 만든 SQL을 여러 사용자가 안전하게 쓰는 백엔드 기능으로 연결했습니다.</h2>
      </div>
      <p>`Text2SQL Workspace`는 Python/FastAPI, PostgreSQL과 Docker로 구현한 독립 공개 멀티사용자 데이터 질의 서비스입니다.</p>
    </div>

    <article class="project-panel">
      <div class="project-panel__main">
        <p class="eyebrow">Multi-user Text2SQL</p>
        <h3>SQL 생성보다 사용자 격리, 실행 권한과 정답 검증을 먼저 설계했습니다.</h3>
        <p>사용자가 workspace에서 자연어 질문을 보내면 모델은 SQL 후보만 제안합니다. 서버가 사용자 소유권과 SQL 정책을 확인한 뒤 전용 PostgreSQL reader로만 실행하며, 결과 평가는 SQL 문자열이 아니라 실제 columns와 rows를 기준으로 합니다.</p>
        <p><strong>기술적으로:</strong> Python, FastAPI, SQLAlchemy, SQLGlot, PostgreSQL, psycopg, Docker Compose, result-based evaluation을 적용했습니다.</p>
        <div class="button-row">
          <a class="button" href="{{ '/cases/text2sql-validation/' | relative_url }}">사례와 검증 보기</a>
          <a class="text-link" href="https://github.com/son1004007/text2sql-workspace">독립 공개 소스 보기</a>
        </div>
      </div>
      <div class="project-panel__flow">
        <h4>검증한 경계</h4>
        <ol class="flow-list">
          <li>사용자별 workspace와 query history 분리</li>
          <li>위험 SQL을 DB 실행 전에 차단</li>
          <li>PostgreSQL 전용 reader로 SELECT만 허용</li>
          <li>동일 reader의 write 시도 거부</li>
          <li>generation / validation / execution / correctness 분리</li>
          <li>Docker/PostgreSQL E2E에서 runtime 경계 재검증</li>
        </ol>
        <p class="status-note"><strong>한계:</strong> 현재 실제 LLM의 통계적 정확도, production IdP, 대규모 동시 사용자와 SLA는 검증하거나 주장하지 않습니다.</p>
      </div>
    </article>
  </div>
</section>

<section class="section section--soft" id="case-studies" aria-labelledby="cases-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">독립 공개 기술 검증</p>
        <h2 id="cases-title">프레임워크보다 해결한 문제와 실패 조건을 먼저 설명합니다.</h2>
      </div>
      <p>회사 코드와 데이터를 공개하지 않고 직접 담당한 문제를 일반화해 독립 샘플과 테스트로 재현했습니다.</p>
    </div>

    <div class="card-grid">
      {% include case-card.html id="CS-AI-01" status="sample-verified" title="Text2SQL을 다중사용자 백엔드 기능으로 안전하게 실행" description="사용자별 작업을 분리하고 모델이 만든 SQL을 서버 정책과 PostgreSQL read-only 권한 안에서만 실행하도록 구현했습니다." focus="기술: Python, FastAPI, SQLGlot, PostgreSQL, Docker" href="/cases/text2sql-validation/" %}

      {% include case-card.html id="CS-JAVA-01" status="published" title="사용자 로그인과 권한을 안전하게 통합" description="서로 다른 인증 경로에서도 사용자와 권한이 잘못 연결되지 않는지 정상 흐름과 권한 오류를 함께 검증했습니다." focus="기술: Spring Security, RBAC, session/CSRF, assertion 검증" href="/cases/spring-security-auth-bridge/" %}

      {% include case-card.html id="CS-JAVA-02" status="published" title="복잡한 기간 조회에서 데이터 정합성 유지" description="여러 연도와 월을 함께 조회할 때 조건이 겹치거나 빠지지 않는지 기간 경계와 중복 조건을 검증했습니다." focus="기술: Spring Boot, MyBatis, SQL, H2" href="/cases/mybatis-query-correctness/" %}

      {% include case-card.html id="CS-JAVA-03" status="published" title="환경이 달라도 배포하고 복구할 수 있는 구조" description="서버 설정이 달라져도 같은 애플리케이션을 배포하고 상태를 확인한 뒤 문제가 생기면 되돌릴 수 있는지 검증했습니다." focus="기술: Spring Boot WAR, Tomcat, profile, rollback" href="/cases/war-deployment-portability/" %}

      {% include case-card.html id="CS-JAVA-06" status="published" title="사용자 식별과 업무 기준을 여러 계층에서 일관되게 유지" description="사용자 식별과 최신 기준이 화면, service와 data access에서 다르게 적용되지 않는지 검증했습니다." focus="기술: Spring Boot, MockMvc, service/mapper boundary" href="/cases/business-rule-consistency/" %}
    </div>
  </div>
</section>

<section class="section" id="ai-engineering" aria-labelledby="ai-engineering-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">AI를 활용해 개발하는 방식</p>
        <h2 id="ai-engineering-title">AI가 빨라져도 완료 기준은 테스트와 실제 실행입니다.</h2>
      </div>
      <p>AI를 조사, 계획, 구현과 리뷰에 활용하지만 결과를 그대로 완료로 보지 않습니다.</p>
    </div>

    <article class="project-panel">
      <div class="project-panel__main">
        <h3>사람이 목표와 제약을 유지하고, AI는 탐색과 구현을 가속합니다.</h3>
        <p>다른 개발자나 AI가 작업을 이어받아도 현재 상태, 제한과 검증 기준을 파악할 수 있도록 작업 규칙과 검증 근거를 함께 관리합니다.</p>
        <p><strong>쉽게 말하면:</strong> AI가 만든 코드와 설명도 다시 테스트하고 실제로 실행해 확인합니다.</p>
        <div class="button-row">
          <a class="button button--secondary" href="{{ '/HOW_I_ENGINEER/' | relative_url }}">개발 방식 자세히 보기</a>
        </div>
      </div>
      <div class="project-panel__flow">
        <h4>기본 workflow</h4>
        <ol class="flow-list">
          <li>문제와 제약 정의</li>
          <li>구현 계획</li>
          <li>AI를 활용한 탐색과 구현</li>
          <li>자동 테스트와 리뷰</li>
          <li>실제 실행 환경 검증</li>
          <li>결과와 한계 기록</li>
        </ol>
      </div>
    </article>
  </div>
</section>

<section class="section section--soft" id="technology" aria-labelledby="technology-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">사용하는 기술</p>
        <h2 id="technology-title">백엔드 시스템을 만들기 위해 목적에 맞는 도구를 선택합니다.</h2>
      </div>
      <p>기술 이름은 역할 자체가 아니라 문제를 해결하기 위한 구현 도구로 설명합니다.</p>
    </div>
    <div class="link-grid">
      <article class="link-card">
        <span class="link-card__label">Backend</span>
        <h3>업무 서비스와 API</h3>
        <p>Java, Spring Boot, Spring Security, JPA, MyBatis, Python, FastAPI</p>
      </article>
      <article class="link-card">
        <span class="link-card__label">Data & AI Integration</span>
        <h3>데이터와 AI 기능 연결</h3>
        <p>Oracle, PostgreSQL, SQL, Text2SQL/NL2SQL, LLM integration, structured output validation</p>
      </article>
      <article class="link-card">
        <span class="link-card__label">Operations & Delivery</span>
        <h3>실행, 배포와 복구</h3>
        <p>Linux, Docker, Tomcat, Nginx, Jenkins, GitHub Actions, health check, rollback</p>
      </article>
    </div>
  </div>
</section>

<section class="section" id="scope" aria-labelledby="scope-title">
  <div class="shell section-heading">
    <div>
      <p class="eyebrow">공개 범위</p>
      <h2 id="scope-title">확인한 사실과 공개 가능한 코드만 담았습니다.</h2>
    </div>
    <div>
      <p>실무 사례에는 회사 코드, 고객 데이터와 내부 식별자를 포함하지 않습니다. 독립 재현 샘플과 검증된 공개 evidence를 구분하며, 확인하지 않은 장기 운영, 성능과 팀 전체 성과는 주장하지 않습니다.</p>
      <div class="button-row">
        <a class="button button--secondary" href="https://github.com/{{ site.repository }}">GitHub에서 전체 소스 보기</a>
        <a class="text-link" href="{{ '/03_portfolio/evidence-index/' | relative_url }}">구현과 테스트 기록</a>
      </div>
    </div>
  </div>
</section>
