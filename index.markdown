---
layout: default
title: FAB Layout System Development
---

<style>
:root{--ink:#182230;--muted:#687586;--line:#e7ebf0;--accent:#315efb;--soft:#f5f7fa}
.site-header,.site-footer{display:none}
.page-content{padding:0!important}
.wrapper{max-width:none!important;padding:0!important}
.portfolio{max-width:1040px;margin:0 auto;padding:64px 28px 72px;color:var(--ink);font-family:Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
.portfolio *{box-sizing:border-box}
.portfolio a{color:inherit;text-decoration:none}
.portfolio-top{display:flex;justify-content:space-between;align-items:center;padding-bottom:22px;border-bottom:1px solid var(--line);font-size:12px;color:var(--muted);letter-spacing:.04em}
.portfolio-mark{font-weight:700;color:var(--ink);letter-spacing:.01em}
.portfolio-hero{padding:64px 0 58px}
.portfolio-eyebrow{font-size:12px;letter-spacing:.13em;text-transform:uppercase;color:var(--accent);font-weight:700}
.portfolio-hero h1{font-size:clamp(34px,5.2vw,58px);line-height:1.14;letter-spacing:-.055em;font-weight:750;margin:17px 0 15px;max-width:790px}
.portfolio-hero p{margin:0;color:var(--muted);font-size:16px;line-height:1.8;max-width:680px}
.portfolio-section-title{display:flex;align-items:baseline;gap:16px;margin:0 0 20px}
.portfolio-section-title h2{font-size:20px;letter-spacing:-.035em;margin:0;font-weight:750}
.portfolio-section-title span{font-size:12px;color:var(--muted)}
.portfolio-list{border-top:1px solid var(--line)}
.portfolio-entry{display:grid;grid-template-columns:190px minmax(0,1fr);gap:34px;padding:30px 0;border-bottom:1px solid var(--line)}
.portfolio-side .period{font-size:12px;color:var(--accent);font-weight:700;letter-spacing:.04em;display:block;margin-bottom:9px}
.portfolio-side h3{font-size:16px;line-height:1.55;margin:0;font-weight:700;letter-spacing:-.02em}
.portfolio-side .degree{font-size:13px;color:var(--muted);line-height:1.6;margin-top:5px}
.portfolio-main h4{font-size:15px;font-weight:700;margin:0 0 13px;letter-spacing:-.01em}
.portfolio-main ul{list-style:none;padding:0;margin:0;display:grid;gap:10px}
.portfolio-main li{font-size:13.5px;color:#536174;line-height:1.7;padding-left:13px;position:relative}
.portfolio-main li:before{content:"";position:absolute;left:0;top:.78em;width:4px;height:4px;border-radius:50%;background:#a0adbd}
.portfolio-main strong{color:#263243;font-weight:650}
.portfolio-main a{color:var(--accent);border-bottom:1px solid #cbd5ff}
.portfolio-main a:hover{border-color:var(--accent)}
.portfolio-resource{display:inline-block;font-size:11px;margin-left:7px;color:#65748a;background:var(--soft);border:1px solid var(--line);padding:2px 6px;border-radius:4px;white-space:nowrap}
.portfolio-foot{display:flex;justify-content:space-between;gap:14px;margin-top:24px;font-size:11px;color:#8a95a4}
@media(max-width:650px){.portfolio{padding:28px 20px 50px}.portfolio-hero{padding:45px 0}.portfolio-hero p{font-size:14px}.portfolio-entry{grid-template-columns:1fr;gap:17px;padding:23px 0}.portfolio-side{display:grid;grid-template-columns:auto 1fr;column-gap:13px;align-items:baseline}.portfolio-side .period{grid-row:1/3;margin:0;min-width:92px}.portfolio-side h3{font-size:15px}.portfolio-side .degree{margin:2px 0 0}.portfolio-foot{flex-direction:column}}
@media(prefers-reduced-motion:reduce){*{scroll-behavior:auto!important}}
</style>

<main class="portfolio">
  <header class="portfolio-top">
    <span class="portfolio-mark">Hong YoungGee</span>
    <span>Software Engineer · Researcher</span>
  </header>

  <section class="portfolio-hero">
    <div class="portfolio-eyebrow">Samsung Electronics · Staff Engineer</div>
    <h1>FAB 설비 Layout<br>배치 시스템 개발</h1>
    <p>설비 생산성과 현장 레이아웃 문제를 소프트웨어로 해결합니다.</p>
  </section>

  <section>
    <div class="portfolio-section-title"><h2>Experience &amp; Education</h2><span>Career · Research · Achievements</span></div>
    <div class="portfolio-list">
      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2024 — PRESENT</span><h3>삼성전자 설비기술연구소</h3><div class="degree">Staff Engineer</div></div>
        <div class="portfolio-main"><h4>FAB 생산성 분석 시스템 개발</h4><ul><li>FAB 생산성 분석 시스템 개발</li></ul></div>
      </article>

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2019 — 2023</span><h3>삼성전자 설비기술연구소</h3><div class="degree">Engineer</div></div>
        <div class="portfolio-main"><h4>설비 생산성 분석 시스템 개발</h4><ul>
          <li>2019–2023 · 설비 생산성 분석 시스템 개발</li>
          <li>2020 · SW Certificate <strong>Expert Programmer</strong> 등급 자격 취득</li>
          <li>2021 · <strong>Code Review Agent</strong> 양성 과정 인증</li>
          <li>2021 · 생산기술연구소 하반기 <strong>Best Reviewer</strong> 수상</li>
          <li>2022 · SW <strong>Associate Architect</strong> 양성 과정 인증</li>
          <li>2023 · SVP 선배 양성 과정 수료</li>
          <li>2024 · SVP 신입입문 지도선배 진행</li>
        </ul></div>
      </article>

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2017 — 2018</span><h3>고려대학교</h3><div class="degree">컴퓨터학과 석사</div></div>
        <div class="portfolio-main"><h4>Research &amp; Publications</h4><ul>
          <li>2018 · ACM BCC · <a href="https://dl.acm.org/doi/10.1145/3205230.3205234" target="_blank" rel="noopener"><strong>A Practical De-mixing Algorithm for Bitcoin Mixing Services</strong></a> <span class="portfolio-resource">Paper ↗</span></li>
          <li>2018 · IEEE S&amp;P Poster · <a href="/assets/2018-snp-poster.pdf" target="_blank" rel="noopener"><strong>De-mixing Bitcoin Mixing Services</strong></a> <span class="portfolio-resource">Poster ↗</span></li>
          <li>2018 · 정보보호학회지 제28권 3호 · <a href="https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE07484326" target="_blank" rel="noopener"><strong>비트코인 익명화 기술 연구 동향</strong></a> <span class="portfolio-resource">논문 ↗</span></li>
          <li>2019 · Springer WISA · <a href="https://link.springer.com/chapter/10.1007/978-3-030-39303-8_27" target="_blank" rel="noopener"><strong>Shedding Light: An In-Depth Analysis and Profiling of the Dark Web in Korea</strong></a> <span class="portfolio-resource">Paper ↗</span></li>
          <li>특허등록 · <strong>비트코인 혼합 서비스의 혼합해제 방법</strong> <span class="portfolio-resource">1020916250000</span></li>
          <li>프로그램 등록 · <strong>비트코인 믹싱 서비스 분석(De-mixing) 알고리즘</strong> <span class="portfolio-resource">C-2018-017483</span></li>
        </ul></div>
      </article>

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2013 — 2016</span><h3>한국항공대학교</h3><div class="degree">소프트웨어공학과 학사</div></div>
        <div class="portfolio-main"><h4>Projects &amp; Activities</h4><ul>
          <li>2015 · 항공대학교 <strong>오디냅스 장학금</strong> 수혜</li>
          <li>2016 · 종합설계 프로젝트 3등 · <strong>머신러닝 학습을 통한 단어 번역기능 개발</strong> <span class="portfolio-resource">발표자료</span></li>
          <li>2016 · <strong>Mensa International test</strong> <a href="/assets/2016-mensa-acceptance-notice.pdf" target="_blank" rel="noopener">결과 확인 ↗</a></li>
          <li>알고리즘 문제 해결 · <a href="https://www.acmicpc.net/" target="_blank" rel="noopener"><strong>BaekJoon</strong></a></li>
          <li>국가기술자격증 <strong>정보처리기사</strong> 취득</li>
        </ul></div>
      </article>

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2010 — 2012</span><h3>청담고등학교</h3><div class="degree">High School</div></div>
        <div class="portfolio-main"><h4>Leadership &amp; Early Development</h4><ul>
          <li>2010 · 1학년 학급회장 <a href="/assets/2010-high-school-student-council-president.jpg" target="_blank" rel="noopener">임명장 보기 ↗</a></li>
          <li>2012 · 3학년 학급부회장 <span class="portfolio-resource">임명장</span></li>
          <li>프로그램 개발 <span class="portfolio-resource">등록증</span></li>
        </ul></div>
      </article>
    </div>
  </section>
  <footer class="portfolio-foot"><span>Hong YoungGee</span><span><a href="https://github.com/HongYoungGee" target="_blank" rel="noopener">GitHub ↗</a></span></footer>
</main>
