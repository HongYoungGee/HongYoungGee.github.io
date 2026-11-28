---
layout: default
title: Home
---

<style>
:root { --portfolio-ink:#172033; --portfolio-muted:#64748b; --portfolio-line:#e5eaf1; --portfolio-accent:#315efb; --portfolio-paper:#f7f9fc; }
.portfolio { color:var(--portfolio-ink); max-width:1080px; margin:0 auto; padding:34px 22px 80px; font-family:Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif; }
.portfolio * { box-sizing:border-box; }
.portfolio a { color:inherit; }
.portfolio-hero { position:relative; overflow:hidden; padding:64px 56px; border:1px solid var(--portfolio-line); border-radius:28px; background:linear-gradient(135deg,#fff 0%,#f0f4ff 100%); }
.portfolio-hero:after { content:""; position:absolute; width:310px;height:310px;border-radius:50%;right:-105px;top:-130px;background:radial-gradient(circle,#cdd8ff 0%,rgba(205,216,255,0) 70%); }
.portfolio-kicker { color:var(--portfolio-accent); font-size:12px; font-weight:750; letter-spacing:.16em; text-transform:uppercase; }
.portfolio-hero h1 { margin:18px 0 14px; font-size:clamp(38px,6vw,66px); line-height:1.04; letter-spacing:-.055em; font-weight:800; }
.portfolio-hero p { max-width:600px; margin:0; color:#536176; font-size:17px; line-height:1.8; }
.portfolio-actions { display:flex; flex-wrap:wrap; gap:10px; margin-top:28px; }
.portfolio-button { display:inline-flex; align-items:center; gap:8px; padding:11px 16px; border-radius:999px; background:var(--portfolio-ink); color:white!important; text-decoration:none!important; font-size:13px; font-weight:650; }
.portfolio-button.secondary { background:white; color:var(--portfolio-ink)!important; border:1px solid var(--portfolio-line); }
.portfolio-section-head { display:flex; align-items:end; justify-content:space-between; gap:18px; margin:64px 0 22px; }
.portfolio-section-head h2 { margin:0; font-size:28px; letter-spacing:-.04em; }
.portfolio-section-head p { margin:0; color:var(--portfolio-muted); font-size:13px; }
.portfolio-timeline { display:grid; gap:16px; }
.portfolio-card { display:grid; grid-template-columns:205px minmax(0,1fr); gap:28px; padding:28px; border:1px solid var(--portfolio-line); border-radius:22px; background:#fff; transition:transform .18s ease,border-color .18s ease,box-shadow .18s ease; }
.portfolio-card:hover { transform:translateY(-3px); border-color:#cbd5e1; box-shadow:0 14px 36px rgba(23,32,51,.06); }
.portfolio-meta { border-right:1px solid var(--portfolio-line); padding-right:20px; }
.portfolio-period { display:block; color:var(--portfolio-accent); font-size:12px; font-weight:750; letter-spacing:.05em; margin-bottom:10px; }
.portfolio-meta h3 { margin:0 0 7px; font-size:17px; line-height:1.45; letter-spacing:-.025em; }
.portfolio-degree { color:var(--portfolio-muted); font-size:13px; line-height:1.6; }
.portfolio-content h4 { margin:0 0 13px; font-size:16px; font-weight:750; }
.portfolio-list { list-style:none; padding:0; margin:0; display:grid; gap:11px; }
.portfolio-list li { position:relative; padding-left:16px; color:#475569; font-size:14px; line-height:1.7; }
.portfolio-list li:before { content:""; position:absolute; left:0; top:.72em; width:5px; height:5px; border-radius:50%; background:#94a3b8; }
.portfolio-list strong { color:#1e293b; font-weight:650; }
.portfolio-tag { display:inline-block; margin:4px 5px 0 0; padding:4px 8px; border:1px solid #e3e9f2; border-radius:7px; background:#f8fafc; color:#64748b; font-size:11px; font-weight:650; }
.portfolio-footer { margin-top:28px; padding:22px 4px 0; border-top:1px solid var(--portfolio-line); display:flex; justify-content:space-between; gap:12px; color:var(--portfolio-muted); font-size:12px; }
@media(max-width:700px) { .portfolio{padding:18px 14px 56px}.portfolio-hero{padding:38px 25px;border-radius:22px}.portfolio-hero p{font-size:15px}.portfolio-section-head{margin:44px 0 16px;align-items:start;flex-direction:column}.portfolio-card{grid-template-columns:1fr;gap:18px;padding:22px}.portfolio-meta{border-right:0;border-bottom:1px solid var(--portfolio-line);padding:0 0 16px}.portfolio-meta h3{font-size:16px}.portfolio-footer{flex-direction:column} }
@media(prefers-reduced-motion:reduce){.portfolio-card{transition:none}.portfolio-card:hover{transform:none}}
</style>

<main class="portfolio">
  <section class="portfolio-hero">
    <div class="portfolio-kicker">Engineer · Researcher · Builder</div>
    <h1>Hong<br>YoungGee.</h1>
    <p>삼성전자 설비기술연구소 Staff Engineer.<br>FAB 생산성과 설비 운영을 더 잘 이해하고, 데이터와 소프트웨어로 현장의 문제를 해결합니다.</p>
    <div class="portfolio-actions">
      <a class="portfolio-button" href="https://github.com/HongYoungGee" target="_blank" rel="noopener">GitHub ↗</a>
      <a class="portfolio-button secondary" href="#career">Career &amp; Research ↓</a>
    </div>
  </section>

  <div class="portfolio-section-head" id="career">
    <h2>Career &amp; Research</h2>
    <p>Selected experience, education &amp; achievements</p>
  </div>

  <div class="portfolio-timeline">
    <section class="portfolio-card">
      <div class="portfolio-meta">
        <span class="portfolio-period">2024 — PRESENT</span>
        <h3>삼성전자<br>설비기술연구소</h3>
        <div class="portfolio-degree">Staff Engineer</div>
      </div>
      <div class="portfolio-content">
        <h4>FAB 생산성 분석 시스템 개발</h4>
        <ul class="portfolio-list">
          <li>FAB 생산성 분석 시스템 개발</li>
        </ul>
        <span class="portfolio-tag">FAB Productivity</span><span class="portfolio-tag">Software Engineering</span>
      </div>
    </section>

    <section class="portfolio-card">
      <div class="portfolio-meta">
        <span class="portfolio-period">2019 — 2023</span>
        <h3>삼성전자<br>설비기술연구소</h3>
        <div class="portfolio-degree">Engineer</div>
      </div>
      <div class="portfolio-content">
        <h4>설비 생산성 분석 시스템 개발</h4>
        <ul class="portfolio-list">
          <li>2019–2023 <strong>설비 생산성 분석 시스템</strong> 개발</li>
          <li>2020 · SW Certificate <strong>Expert Programmer</strong> 등급 자격 취득</li>
          <li>2021 · <strong>Code Review Agent</strong> 양성 과정 인증</li>
          <li>2021 · 생산기술연구소 하반기 <strong>Best Reviewer</strong> 수상</li>
          <li>2022 · SW <strong>Associate Architect</strong> 양성 과정 인증</li>
          <li>2023 · SVP 선배 양성 과정 수료, 2024 SVP 신입입문 지도선배 진행</li>
        </ul>
      </div>
    </section>

    <section class="portfolio-card">
      <div class="portfolio-meta">
        <span class="portfolio-period">2017 — 2018</span>
        <h3>고려대학교</h3>
        <div class="portfolio-degree">컴퓨터학과 석사</div>
      </div>
      <div class="portfolio-content">
        <h4>Research · Publications &amp; Intellectual Property</h4>
        <ul class="portfolio-list">
          <li>ACM BCC 2018 · <strong>A Practical De-mixing Algorithm for Bitcoin Mixing Services</strong> <span class="portfolio-tag">논문</span></li>
          <li>Springer WISA 2019 · <strong>An In-Depth Analysis and Profiling of the Dark Web in Korea</strong> <span class="portfolio-tag">논문</span></li>
          <li>IEEE S&amp;P 2018 Poster · <strong>De-mixing Bitcoin Mixing Services</strong> <span class="portfolio-tag">발표자료</span></li>
          <li>정보보호학회지 제28권 3호 · <strong>비트코인 익명화 기술 연구 동향</strong> <span class="portfolio-tag">논문</span></li>
          <li>특허등록 · <strong>비트코인 혼합 서비스의 혼합해제 방법</strong> <span class="portfolio-tag">1020916250000</span></li>
          <li>프로그램 등록 · <strong>비트코인 믹싱 서비스 분석(De-mixing) 알고리즘</strong> <span class="portfolio-tag">C-2018-017483</span></li>
        </ul>
      </div>
    </section>

    <section class="portfolio-card">
      <div class="portfolio-meta">
        <span class="portfolio-period">2013 — 2016</span>
        <h3>한국항공대학교</h3>
        <div class="portfolio-degree">소프트웨어공학과 학사</div>
      </div>
      <div class="portfolio-content">
        <h4>Projects &amp; Activities</h4>
        <ul class="portfolio-list">
          <li>종합설계 프로젝트 3등 수상 · <strong>머신러닝 학습을 통한 단어 번역기능 개발</strong> <span class="portfolio-tag">발표자료</span></li>
          <li>알고리즘 문제 해결 · <strong>BaekJoon</strong></li>
          <li>국가기술자격증 <strong>정보처리기사</strong> 취득</li>
          <li>2015 · 항공대학교 <strong>오디냅스 장학금</strong> 수혜</li>
          <li>Mensa International test <span class="portfolio-tag">결과</span></li>
        </ul>
      </div>
    </section>

    <section class="portfolio-card">
      <div class="portfolio-meta">
        <span class="portfolio-period">2010 — 2012</span>
        <h3>청담고등학교</h3>
        <div class="portfolio-degree">High School</div>
      </div>
      <div class="portfolio-content">
        <h4>Leadership &amp; Early Development</h4>
        <ul class="portfolio-list">
          <li>청담고등학교 1학년 <strong>학급회장</strong> <span class="portfolio-tag">임명장</span></li>
          <li>청담고등학교 3학년 <strong>학급부회장</strong> <span class="portfolio-tag">임명장</span></li>
          <li>프로그램 개발 <span class="portfolio-tag">등록증</span></li>
        </ul>
      </div>
    </section>
  </div>

  <footer class="portfolio-footer">
    <span>Hong YoungGee · Personal Portfolio</span>
    <span>Built with Jekyll &amp; GitHub Pages</span>
  </footer>
</main>
