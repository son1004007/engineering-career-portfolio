---
title: "실무 및 기술 사례"
page_description: "AI 서비스, 데이터 처리, 업무시스템 연계의 개인 담당 기능과 검증 사례"
permalink: /blog/
---

<header class="page-hero shell">
  <p class="eyebrow">Work experience</p>
  <h1>실무 및 기술 사례</h1>
  <p>실제 업무에서 직접 해결한 문제와 업무 기여를 먼저 소개하고, 공개 코드로 재현한 기술 사례를 별도로 제공합니다.</p>
</header>

<section class="section section--soft" id="work-experience" aria-labelledby="experience-title">
  <div class="shell">
    <div class="section-heading"><div><p class="eyebrow">대표 실무 경험</p><h2 id="experience-title">AI와 데이터를 업무에 연결한 사례</h2></div><p>고객 식별자와 회사 내부 자료는 공개하지 않습니다.</p></div>
    <div class="card-grid">
      <article class="case-card">
        <p class="eyebrow">제조 연구개발 / 실무</p>
        <h3><a href="{{ '/cases/work-projects/' | relative_url }}#research">논문 및 특허 검색과 검토 자동화</a></h3>
        <p>연구 자료 수집과 검토를 지원하여 소재 개발 및 검증 업무 개선에 기여했습니다.</p>
        <a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#research">직접 수행한 업무와 기여 보기</a>
      </article>
      <article class="case-card">
        <p class="eyebrow">대학 학생 관리 / 실무</p>
        <h3><a href="{{ '/cases/work-projects/' | relative_url }}#education">자연어 기반 학생 정보 조회</a></h3>
        <p>Python/FastAPI 기반 조회 서비스를 개발하고 모델 비교와 SQL 검증을 수행해 맞춤형 학생 지원을 도왔습니다.</p>
        <a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#education">직접 수행한 업무와 기여 보기</a>
      </article>
      <article class="case-card">
        <p class="eyebrow">교통시설 운영 / 실무</p>
        <h3><a href="{{ '/cases/work-projects/' | relative_url }}#parking">주차수요예측 데이터 입력 및 웹 연계</a></h3>
        <p>Excel 업로드, Python 처리, SQL 저장, Java/Spring 웹 제공을 하나의 흐름으로 연결했습니다.</p>
        <a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#parking">직접 수행한 업무와 기여 보기</a>
      </article>
      <article class="case-card">
        <p class="eyebrow">AI 분석 서비스 구성요소 / 실무</p>
        <h3><a href="{{ '/cases/work-projects/' | relative_url }}#agent">AI 작업별 산출물 추적</a></h3>
        <p>작업 공간과 저장 경로를 분리하고 산출물의 생성 이력을 관리하는 구성요소를 구현했습니다.</p>
        <a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#agent">직접 수행한 업무와 기여 보기</a>
      </article>
    </div>
    <p><a class="text-link" href="{{ '/cases/work-projects/' | relative_url }}#additional">물류, 인증, 외부 데이터 연계 경험 더 보기</a></p>
  </div>
</section>

<section class="section" id="independent-samples" aria-labelledby="implemented-title">
  <div class="shell">
    <div class="section-heading"><div><p class="eyebrow">독립 공개 기술 검증</p><h2 id="implemented-title">코드와 테스트로 확인하는 구현 역량</h2></div><p>실제 기업 도입 성과가 아닌 합성 데이터 기반의 별도 구현입니다.</p></div>
    <div class="card-grid">
      {% include case-card.html id="CS-AI-01" status="published" title="Text2SQL의 안전한 실행" description="모델이 만든 SQL의 검증, 읽기 전용 DB 실행, 사용자 분리와 결과 기반 평가" href="/cases/text2sql-validation/" %}
      {% include case-card.html id="CS-JAVA-01" status="published" title="사용자 로그인 및 권한 통합" description="인증 및 인가의 정상과 실패 조건을 독립 샘플로 검증" href="/cases/spring-security-auth-bridge/" %}
      {% include case-card.html id="CS-JAVA-02" status="published" title="복잡한 기간 조회의 정합성" description="기간 경계, 데이터 누락 및 중복을 독립 샘플로 검증" href="/cases/mybatis-query-correctness/" %}
      {% include case-card.html id="CS-JAVA-03" status="published" title="배포 및 복구 구조" description="환경 설정, health check 및 rollback 흐름 검증" href="/cases/war-deployment-portability/" %}
      {% include case-card.html id="CS-JAVA-06" status="published" title="업무 규칙의 일관성" description="화면, 서비스와 데이터 접근의 사용자 식별 및 기준 일관성 검증" href="/cases/business-rule-consistency/" %}
    </div>
  </div>
</section>

{% if site.posts.size > 0 %}
<section class="section section--soft" aria-labelledby="notes-title">
  <div class="shell">
    <div class="section-heading">
      <div>
        <p class="eyebrow">Technical notes</p>
        <h2 id="notes-title">기술 메모</h2>
      </div>
      <p>구현 과정에서 선택한 책임 경계와 trade-off를 설명합니다.</p>
    </div>
    <div class="post-list">
      {% for post in site.posts %}
        {% include post-card.html post=post %}
      {% endfor %}
    </div>
  </div>
</section>
{% endif %}
