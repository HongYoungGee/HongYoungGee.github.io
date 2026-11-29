---
layout: default
title: Hong YoungGee — Portfolio
description: 삼성전자 Staff Engineer 홍영기의 포트폴리오. 플랫폼 아키텍처, DevOps, 데이터 플랫폼 개발.
---

<style>
:root{--ink:#182230;--body:#475467;--muted:#687586;--line:#e7ebf0;--accent:#315efb;--soft:#f5f7fa}
.site-header,.site-footer{display:none}
.page-content{padding:0!important}
.wrapper{max-width:none!important;padding:0!important}

.portfolio{max-width:1040px;margin:0 auto;padding:64px 28px 72px;color:var(--ink);word-break:keep-all;font-family:Inter,Pretendard,-apple-system,BlinkMacSystemFont,"Apple SD Gothic Neo","Noto Sans KR","Malgun Gothic","Segoe UI",sans-serif}
.portfolio *{box-sizing:border-box}
.portfolio a{color:inherit;text-decoration:none}
.portfolio a:focus-visible{outline:2px solid var(--accent);outline-offset:3px;border-radius:2px}

.portfolio-top{display:flex;justify-content:space-between;align-items:center;padding-bottom:22px;border-bottom:1px solid var(--line);font-size:13px;color:var(--muted)}
.portfolio-mark{font-weight:700;color:var(--ink)}

.portfolio-hero{padding:64px 0 58px}
.portfolio-eyebrow{font-size:13px;color:var(--accent);font-weight:700}
.portfolio-hero h1{font-size:clamp(32px,5vw,54px);line-height:1.25;letter-spacing:-.03em;font-weight:750;margin:16px 0 18px;max-width:790px}
.portfolio-hero p{margin:0;color:var(--muted);font-size:16px;line-height:1.8;max-width:640px}

.portfolio-section-title{display:flex;align-items:baseline;gap:16px;margin:0 0 20px}
.portfolio-section-title h2{font-size:20px;letter-spacing:-.02em;margin:0;font-weight:750}
.portfolio-section-title span{font-size:13px;color:var(--muted)}

.portfolio-list{border-top:1px solid var(--line)}
.portfolio-entry{display:grid;grid-template-columns:190px minmax(0,1fr);gap:34px;padding:30px 0;border-bottom:1px solid var(--line)}
.portfolio-side .period{font-size:13px;color:var(--accent);font-weight:700;display:block;margin-bottom:9px}
.portfolio-side h3{font-size:16px;line-height:1.55;margin:0;font-weight:700;letter-spacing:-.01em}
.portfolio-side .degree{font-size:13px;color:var(--muted);line-height:1.6;margin-top:5px}

.portfolio-main h4{font-size:15px;font-weight:700;margin:0 0 13px}
.portfolio-main ul{list-style:none;padding:0;margin:0;display:grid;gap:10px}
.portfolio-main li{font-size:14px;color:var(--body);line-height:1.75;padding-left:13px;position:relative}
.portfolio-main li:before{content:"";position:absolute;left:0;top:.8em;width:4px;height:4px;border-radius:50%;background:#a0adbd}
.portfolio-main strong{color:#263243;font-weight:650}
.portfolio-main a{color:var(--accent);border-bottom:1px solid #cbd5ff}
.portfolio-main a:hover{border-color:var(--accent)}

/* 보조 표기: 번호는 span, 링크는 a.portfolio-resource */
.portfolio-resource{display:inline-block;font-size:12px;margin-left:7px;color:#65748a;background:var(--soft);border:1px solid var(--line);padding:2px 6px;border-radius:4px;white-space:nowrap;line-height:1.5}
.portfolio-main a.portfolio-resource{color:#65748a;border:1px solid var(--line)}
.portfolio-main a.portfolio-resource:hover{color:var(--accent);border-color:var(--accent)}

.portfolio-foot{display:flex;justify-content:space-between;gap:14px;margin-top:24px;font-size:12px;color:#6b7787}

@media(max-width:650px){
  .portfolio{padding:28px 20px 50px}
  .portfolio-hero{padding:45px 0}
  .portfolio-hero p{font-size:14px}
  .portfolio-entry{grid-template-columns:1fr;gap:17px;padding:23px 0}
  .portfolio-side{display:grid;grid-template-columns:auto 1fr;column-gap:13px;align-items:baseline}
  .portfolio-side .period{grid-row:1/3;margin:0;min-width:92px}
  .portfolio-side h3{font-size:15px}
  .portfolio-side .degree{margin:2px 0 0}
  .portfolio-foot{flex-direction:column}
}
</style>

<main class="portfolio" lang="ko">
  <header class="portfolio-top">
    <span class="portfolio-mark">Hong YoungGee</span>
    <span>Software Engineer · Researcher</span>
  </header>

  <section class="portfolio-hero">
    <div class="portfolio-eyebrow">Samsung Electronics · Staff Engineer</div>
    <h1>확장 가능한 플랫폼과<br>인프라를 설계하고 구축합니다</h1>
    <p>클라우드 네이티브 플랫폼, 배포 자동화, 분산 데이터 인프라를 다룹니다.</p>
  </section>

  <section>
    <div class="portfolio-section-title"><h2>Experience &amp; Education</h2><span>경력 · 연구 · 활동</span></div>
    <div class="portfolio-list">

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2024 – 현재</span><h3>삼성전자 메모리라인기획그룹</h3><div class="degree">Staff Engineer</div></div>
        <div class="portfolio-main"><h4>FAB 설비 Layout 배치 시스템 개발</h4><ul>
          <li><strong>Platform Architecture</strong> · Kubernetes 기반 플랫폼 아키텍처와 서비스별 인프라·공통 시스템을 설계·구축하고, API Gateway 및 인증·인가·네트워크 구조를 설계해 서비스 간 일관된 접근·보안 체계를 마련했습니다.</li>
          <li><strong>Platform Engineering</strong> · CI/CD·GitOps 기반 배포 체계를 구축해 개발·운영 환경과 서비스 배포를 자동화하고, 모니터링·로깅·장애 감지 체계를 구현했습니다.</li>
          <li><strong>Software &amp; Data Engineering</strong> · Backend API와 서비스 연동 구조를 개발하고, 확장성과 가용성을 고려한 YugabyteDB 데이터 플랫폼 및 업무 애플리케이션 공통 라이브러리·템플릿을 구축했습니다.</li>
          <li>2024 · SVP 신입 입문 과정 멘토(지도선배) 수행</li>
        </ul></div>
      </article>

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2019 – 2023</span><h3>삼성전자 설비기술연구소</h3><div class="degree">Engineer</div></div>
        <div class="portfolio-main"><h4>설비 생산성 분석 시스템 개발</h4><ul>
          <li><strong>설비 생산성 분석 시스템</strong> · 삼성반도체 전 설비 데이터를 분석·시각화하는 시스템을 개발·운영했습니다.</li>
        </ul><h4 style="margin-top:22px">설비 생산성 분석 소프트웨어 개발</h4><ul>
          <li><strong>설비 생산성 분석 소프트웨어</strong> · 현업 분석 및 조회 기능을 제공하고 월 사용자 1,000명 이상이 활용하는 시스템을 운영했습니다.</li>
          <li><strong>MS SQL 데이터 처리</strong> · 대용량 데이터를 다루는 다수 조회 기능의 쿼리·인덱스 최적화 및 집계 로직 설계</li>
          <li><strong>DevOps·서버 운영</strong> · 서버 수십 대 운영, Jenkins·GitHub Actions 기반 빌드·배포 자동화, 모니터링 및 장애 대응</li>
          <li>2020 · SW Certificate <strong>Expert Programmer</strong> 등급 취득</li>
          <li>2021 · <strong>Code Review Agent</strong> 양성 과정 인증</li>
          <li>2021 · 생산기술연구소 하반기 <strong>Best Reviewer</strong> 수상</li>
          <li>2022 · SW <strong>Associate Architect</strong> 양성 과정 인증</li>
        </ul></div>
      </article>

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2017 – 2018</span><h3>고려대학교</h3><div class="degree">컴퓨터학과 석사</div></div>
        <div class="portfolio-main"><h4>Research &amp; Publications</h4><ul>
          <li>2018 · ACM BCC · <a href="https://dl.acm.org/doi/10.1145/3205230.3205234" target="_blank" rel="noopener"><strong>A Practical De-mixing Algorithm for Bitcoin Mixing Services</strong></a> <span class="portfolio-resource">Paper ↗</span></li>
          <li>2018 · IEEE S&amp;P Poster · <a href="/assets/2018-snp-poster.pdf" target="_blank" rel="noopener"><strong>De-mixing Bitcoin Mixing Services</strong></a> <span class="portfolio-resource">Poster ↗</span></li>
          <li>2018 · 정보보호학회지 제28권 3호 · <a href="https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE07484326" target="_blank" rel="noopener"><strong>비트코인 익명화 기술 연구 동향</strong></a> <span class="portfolio-resource">논문 ↗</span></li>
          <li>2018 · 프로그램 등록 · <strong>비트코인 믹싱 서비스 분석(De-mixing) 알고리즘</strong> <span class="portfolio-resource">C-2018-017483</span></li>
          <li>2019 · Springer WISA · <a href="https://link.springer.com/chapter/10.1007/978-3-030-39303-8_27" target="_blank" rel="noopener"><strong>Shedding Light: An In-Depth Analysis and Profiling of the Dark Web in Korea</strong></a> <span class="portfolio-resource">Paper ↗</span></li>
          <li>2020 · 특허 등록 · <a href="https://tlo.korea.ac.kr/patent/70832" target="_blank" rel="noopener"><strong>비트코인 혼합 서비스의 혼합해제 방법</strong></a> <span class="portfolio-resource">10-2091625</span></li>
        </ul></div>
      </article>

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2013 – 2016</span><h3>한국항공대학교</h3><div class="degree">소프트웨어공학과 학사</div></div>
        <div class="portfolio-main"><h4>Projects &amp; Activities</h4><ul>
          <li><strong>Word2vec Architecture Analysis</strong> · 종합설계 프로젝트</li>
          <li>알고리즘 문제 <strong>400+</strong> 해결 · <a href="https://github.com/HongYoungGee/Algorithm" target="_blank" rel="noopener"><strong>BaekJoon / GitHub</strong></a></li>
          <li><strong>오디냅스 장학금</strong> 수혜</li>
          <li><strong>Mensa International</strong> test <a class="portfolio-resource" href="/assets/2016-mensa-acceptance-notice.pdf" target="_blank" rel="noopener">결과 ↗</a></li>
          <li>국가기술자격증 <strong>정보처리기사</strong> 취득</li>
        </ul></div>
      </article>

      <article class="portfolio-entry">
        <div class="portfolio-side"><span class="period">2010 – 2012</span><h3>청담고등학교</h3><div class="degree">High School</div></div>
        <div class="portfolio-main"><h4>Leadership &amp; Early Development</h4><ul>
          <li>1학년 학급회장 <a class="portfolio-resource" href="/assets/2010-high-school-student-council-president.jpg" target="_blank" rel="noopener">임명장 ↗</a></li>
          <li>3학년 학급부회장</li>
          <li>프로그램 개발 및 등록</li>
          <li>2012 · 프로그램 등록 <strong>운리매크로</strong> <span class="portfolio-resource">C-2012-008745</span></li>
        </ul></div>
      </article>

    </div>
  </section>

  <footer class="portfolio-foot"><span>Hong YoungGee</span><span><a href="https://github.com/HongYoungGee" target="_blank" rel="noopener">GitHub ↗</a></span></footer>
</main>
