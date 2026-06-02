<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>PICKEAT</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*{ margin:0; padding:0; box-sizing:border-box; }
body{ font-family:'Noto Sans KR',sans-serif; background:#f7f4ef; color:#2d2d2d; -webkit-tap-highlight-color:transparent; }
.container{ max-width:430px; margin:0 auto; min-height:100vh; background:#fffdf9; position:relative; overflow:hidden; }
.page{ display:none; min-height:100vh; }
.page.active{ display:block; }
.hero{ padding:32px 24px 26px; background:linear-gradient(180deg,#f6e8dc 0%,#fffdf9 100%); }
.logo{ display:inline-flex; align-items:center; gap:8px; background:#ffffffcc; backdrop-filter:blur(10px); padding:10px 16px; border-radius:999px; font-weight:700; font-size:14px; color:#d67b5b; margin-bottom:22px; box-shadow:0 6px 20px rgba(0,0,0,0.05); }
.hero h1{ font-size:32px; line-height:1.3; margin-bottom:14px; font-weight:700; }
.hero p{ font-size:15px; line-height:1.7; color:#777; }
.quick-wrap{ padding:0 20px; margin-top:-10px; }
.quick-menu{ display:flex; gap:10px; overflow-x:auto; padding-bottom:6px; scrollbar-width:none; }
.quick-menu::-webkit-scrollbar{ display:none; }
.quick-btn{ white-space:nowrap; border:none; background:#fff; border-radius:999px; padding:10px 16px; box-shadow:0 4px 14px rgba(0,0,0,0.06); cursor:pointer; transition:.2s; font-family:'Noto Sans KR',sans-serif; font-size:13px; font-weight:600; color:#555; display:flex; align-items:center; gap:6px; }
.quick-btn.active{ background:#d67b5b; color:white; }
.quick-icon{ font-size:16px; }
.search-area{ padding:24px 20px 18px; }
.search-box{ background:#f4f1eb; border-radius:18px; padding:16px; display:flex; align-items:center; gap:12px; cursor:pointer; }
.search-box span{ color:#aaa; font-size:15px; }
.filters{ display:flex; gap:10px; overflow-x:auto; padding:0 20px 22px; scrollbar-width:none; }
.filters::-webkit-scrollbar{ display:none; }
.chip{ white-space:nowrap; border:none; padding:10px 14px; border-radius:999px; background:#f4f1eb; color:#666; font-weight:500; cursor:pointer; font-family:'Noto Sans KR',sans-serif; font-size:13px; }
.chip.active{ background:#ffe9df; color:#d67b5b; }
.section-title{ padding:0 22px; margin-bottom:18px; font-size:22px; font-weight:700; }
.cards{ display:flex; flex-direction:column; gap:18px; padding:0 20px 110px; }
.card{ background:white; border-radius:30px; overflow:hidden; box-shadow:0 10px 30px rgba(0,0,0,0.06); transition:.25s; cursor:pointer; }
.card:hover{ transform:translateY(-3px); }
.card-image{ height:190px; background-size:cover; background-position:center; background-color:#f0ece5; display:flex; align-items:center; justify-content:center; color:#bbb; font-size:13px; }
.card-content{ padding:18px; }
.top{ display:flex; justify-content:space-between; align-items:center; margin-bottom:10px; }
.name{ font-size:20px; font-weight:700; }
.rating{ background:#fff3df; color:#d88a00; padding:8px 12px; border-radius:999px; font-size:13px; font-weight:600; }
.meta{ color:#8a8a8a; margin-bottom:16px; font-size:14px; }
.badges{ display:flex; gap:8px; flex-wrap:wrap; }
.badge{ padding:9px 12px; border-radius:999px; font-size:12px; font-weight:600; }
.badge.green{ background:#eaf7ef; color:#3b8b61; }
.badge.orange{ background:#fff1e7; color:#d67b5b; }
.badge.blue{ background:#edf5ff; color:#5b84c9; }
.page-search{ background:#fff; }
.search-header{ display:flex; align-items:center; gap:12px; padding:52px 20px 14px; border-bottom:1px solid #f0ece5; position:sticky; top:0; background:#fff; z-index:10; }
.back-btn{ background:none; border:none; font-size:22px; cursor:pointer; color:#444; padding:4px; }
.search-input-wrap{ flex:1; background:#f4f1eb; border-radius:14px; padding:12px 14px; display:flex; align-items:center; gap:8px; }
.search-input-wrap input{ border:none; outline:none; background:transparent; font-size:14px; font-family:'Noto Sans KR',sans-serif; width:100%; }
.map-link-btn{ background:none; border:1px solid #d67b5b; border-radius:10px; padding:8px 12px; color:#d67b5b; font-size:12px; font-weight:600; cursor:pointer; white-space:nowrap; font-family:'Noto Sans KR',sans-serif; display:flex; align-items:center; gap:4px; }
.filter-pills{ display:flex; gap:8px; overflow-x:auto; padding:14px 20px 10px; scrollbar-width:none; border-bottom:1px solid #f0ece5; }
.filter-pills::-webkit-scrollbar{ display:none; }
.filter-pill{ white-space:nowrap; border:1px solid #e0dbd4; border-radius:999px; padding:8px 14px; background:#fff; font-size:13px; font-weight:500; color:#555; cursor:pointer; font-family:'Noto Sans KR',sans-serif; }
.filter-pill.on{ background:#fff1e7; border-color:#d67b5b; color:#d67b5b; }
.filter-body{ padding:0 20px; overflow-y:auto; padding-bottom:120px; }
.filter-section{ padding:20px 0; border-bottom:1px solid #f4f1eb; }
.filter-section-title{ font-size:15px; font-weight:700; margin-bottom:14px; }
.option-row{ display:flex; gap:10px; flex-wrap:wrap; }
.opt-btn{ border:1.5px solid #e0dbd4; border-radius:12px; padding:10px 18px; background:#fff; font-size:13px; font-weight:600; cursor:pointer; font-family:'Noto Sans KR',sans-serif; color:#555; transition:.15s; }
.opt-btn.sel{ background:#e8f5ee; border-color:#3b8b61; color:#3b8b61; }
.atmos-grid{ display:flex; gap:10px; flex-wrap:wrap; }
.atmos-btn{ border:1.5px solid #e0dbd4; border-radius:16px; padding:12px 14px; background:#fff; font-size:12px; font-weight:600; cursor:pointer; font-family:'Noto Sans KR',sans-serif; color:#555; text-align:center; transition:.15s; display:flex; flex-direction:column; align-items:center; gap:4px; min-width:60px; }
.atmos-btn .a-icon{ font-size:20px; }
.atmos-btn.sel{ background:#e8f5ee; border-color:#3b8b61; color:#3b8b61; }
.filter-footer{ position:fixed; bottom:18px; left:50%; transform:translateX(-50%); width:90%; max-width:390px; background:#fff; border-radius:24px; padding:16px 20px; box-shadow:0 12px 30px rgba(0,0,0,0.1); display:flex; align-items:center; justify-content:space-between; z-index:50; }
.result-count{ font-size:13px; color:#888; }
.result-count strong{ color:#2d2d2d; font-size:15px; }
.search-cta{ background:#3b8b61; color:#fff; border:none; border-radius:16px; padding:13px 22px; font-size:14px; font-weight:700; cursor:pointer; font-family:'Noto Sans KR',sans-serif; }
.reset-btn{ background:none; border:none; color:#d67b5b; font-size:13px; font-weight:600; cursor:pointer; font-family:'Noto Sans KR',sans-serif; }
.page-map{ background:#fff; }
.map-header{ display:flex; align-items:center; gap:12px; padding:52px 20px 14px; border-bottom:1px solid #f0ece5; position:sticky; top:0; background:#fff; z-index:10; }
.map-search-wrap{ flex:1; background:#f4f1eb; border-radius:14px; padding:12px 14px; display:flex; align-items:center; gap:8px; }
.map-search-wrap input{ border:none; outline:none; background:transparent; font-size:14px; font-family:'Noto Sans KR',sans-serif; width:100%; }
.list-link-btn{ background:none; border:1px solid #3b8b61; border-radius:10px; padding:8px 12px; color:#3b8b61; font-size:12px; font-weight:600; cursor:pointer; white-space:nowrap; font-family:'Noto Sans KR',sans-serif; }
.map-pills{ display:flex; gap:8px; overflow-x:auto; padding:12px 20px 10px; scrollbar-width:none; }
.map-pills::-webkit-scrollbar{ display:none; }
.map-pill{ white-space:nowrap; border:1px solid #e0dbd4; border-radius:999px; padding:8px 14px; background:#fff; font-size:13px; font-weight:500; color:#555; cursor:pointer; font-family:'Noto Sans KR',sans-serif; }
.map-pill.on{ background:#e8f5ee; border-color:#3b8b61; color:#3b8b61; }
.map-canvas{ height:280px; background:linear-gradient(135deg,#dceedd 0%,#b8d9c8 40%,#e8d9b8 100%); position:relative; overflow:hidden; }
.map-canvas-inner{ width:100%; height:100%; background:repeating-linear-gradient(0deg,transparent,transparent 39px,#c5d9be 39px,#c5d9be 40px),repeating-linear-gradient(90deg,transparent,transparent 39px,#c5d9be 39px,#c5d9be 40px),linear-gradient(135deg,#dceedd,#c8e0d2); position:relative; }
.road-h{ position:absolute; background:#e8e0c8; height:14px; left:0; right:0; }
.road-v{ position:absolute; background:#e8e0c8; width:14px; top:0; bottom:0; }
.river{ position:absolute; background:rgba(100,160,200,0.35); border-radius:40px; }
.map-pin{ position:absolute; background:#3b8b61; color:#fff; border-radius:50%; width:36px; height:36px; display:flex; align-items:center; justify-content:center; font-size:16px; box-shadow:0 4px 12px rgba(59,139,97,0.4); cursor:pointer; transition:.2s; }
.map-pin:hover{ transform:scale(1.15); }
.map-pin.num{ font-size:13px; font-weight:700; }
.my-loc{ position:absolute; width:18px; height:18px; background:#4a90e2; border-radius:50%; border:3px solid #fff; box-shadow:0 0 0 6px rgba(74,144,226,0.2); }
.region-btn{ position:absolute; top:12px; left:50%; transform:translateX(-50%); background:#fff; border:none; border-radius:999px; padding:10px 18px; font-size:13px; font-weight:600; color:#444; box-shadow:0 4px 14px rgba(0,0,0,0.12); cursor:pointer; font-family:'Noto Sans KR',sans-serif; }
.compass-btn{ position:absolute; bottom:14px; right:14px; background:#fff; border:none; border-radius:50%; width:36px; height:36px; display:flex; align-items:center; justify-content:center; box-shadow:0 4px 14px rgba(0,0,0,0.12); cursor:pointer; }
.map-results{ padding:16px 20px 110px; display:flex; flex-direction:column; gap:14px; }
.map-result-row{ background:#fff; border-radius:20px; display:flex; overflow:hidden; box-shadow:0 6px 20px rgba(0,0,0,0.06); }
.map-result-img{ width:90px; height:90px; flex-shrink:0; background-size:cover; background-position:center; background-color:#f0ece5; display:flex; align-items:center; justify-content:center; color:#bbb; font-size:11px; }
.map-result-body{ padding:12px 14px; flex:1; }
.map-result-top{ display:flex; justify-content:space-between; align-items:flex-start; }
.map-result-name{ font-size:15px; font-weight:700; margin-bottom:3px; }
.bookmark-btn{ background:none; border:none; font-size:18px; cursor:pointer; color:#ccc; }
.map-result-stars{ color:#f5a623; font-size:12px; font-weight:700; }
.map-result-count{ color:#aaa; font-size:11px; margin-left:3px; }
.map-result-meta{ font-size:12px; color:#aaa; margin:4px 0 8px; }
.map-result-tags{ display:flex; gap:6px; flex-wrap:wrap; }
.tag{ font-size:11px; font-weight:600; padding:5px 10px; border-radius:999px; }
.tag.green{ background:#e8f5ee; color:#3b8b61; }
.tag.orange{ background:#fff1e7; color:#d67b5b; }
.tag.blue{ background:#edf5ff; color:#5b84c9; }
.page-saved .saved-empty{ display:flex; flex-direction:column; align-items:center; justify-content:center; min-height:60vh; color:#ccc; font-size:15px; gap:14px; }
.page-saved .saved-empty span{ font-size:52px; }
.profile-hero{ padding:40px 24px 28px; background:linear-gradient(180deg,#f6e8dc 0%,#fffdf9 100%); text-align:center; }
.profile-avatar{ width:80px; height:80px; border-radius:50%; background:#d67b5b; display:flex; align-items:center; justify-content:center; font-size:34px; margin:0 auto 14px; box-shadow:0 8px 24px rgba(214,123,91,0.3); }
.profile-name{ font-size:22px; font-weight:700; margin-bottom:4px; }
.profile-sub{ font-size:14px; color:#999; }
.profile-stats{ display:flex; justify-content:center; gap:32px; padding:22px 24px; border-bottom:1px solid #f0ece5; }
.stat-item{ text-align:center; }
.stat-num{ font-size:22px; font-weight:700; color:#d67b5b; }
.stat-label{ font-size:12px; color:#999; margin-top:2px; }
.profile-menu{ padding:20px 20px 110px; display:flex; flex-direction:column; gap:12px; }
.menu-row{ background:white; border-radius:18px; padding:16px 20px; display:flex; align-items:center; gap:14px; box-shadow:0 4px 16px rgba(0,0,0,0.05); cursor:pointer; }
.menu-row-icon{ font-size:20px; }
.menu-row-label{ font-size:15px; font-weight:600; }
.menu-row-arrow{ margin-left:auto; color:#ccc; }
.nav{ position:fixed; bottom:18px; left:50%; transform:translateX(-50%); width:90%; max-width:390px; background:rgba(255,255,255,0.93); backdrop-filter:blur(18px); border-radius:28px; display:flex; justify-content:space-around; padding:14px 0; box-shadow:0 12px 30px rgba(0,0,0,0.08); z-index:100; }
.nav-item{ text-align:center; font-size:11px; color:#9b9b9b; cursor:pointer; padding:4px 8px; border-radius:999px; transition:.15s; user-select:none; font-family:'Noto Sans KR',sans-serif; }
.nav-item.active{ color:#d67b5b; font-weight:700; }
.nav-icon{ font-size:20px; display:block; margin-bottom:3px; }
</style>
</head>
<body>
<div class="container">


<!-- =====================================================
     ★ 홈 화면
     ===================================================== -->
<div class="page active" id="page-home">

  <section class="hero">
    <!-- 로고 텍스트 -->
    <div class="logo">🍽 PICKEAT</div>

    <!-- 메인 타이틀 (줄바꿈은 <br>로) -->
    <h1>오사카 난바에서<br>딱 맞는 맛집 찾기</h1>

    <!-- 서브 설명 문구 -->
    <p>흡연·금연·아이 동반까지.<br>나에게 맞는 식당을 쉽게 찾아보세요.</p>
  </section>

  <!-- 빠른 선택 버튼 (아이콘 + 텍스트) -->
  <div class="quick-wrap">
    <div class="quick-menu">
      <button class="quick-btn active"><span class="quick-icon">🚬</span>흡연 가능</button>
      <button class="quick-btn"><span class="quick-icon">🚭</span>완전 금연</button>
      <button class="quick-btn"><span class="quick-icon">👶</span>아이 동반 OK</button>
      <!-- 버튼 추가 시 위 형식 복사 -->
    </div>
  </div>

  <!-- 검색창 (탭하면 검색 화면으로 이동) -->
  <section class="search-area">
    <div class="search-box" id="home-search-box">
      <span>🔍</span>
      <!-- 검색창 플레이스홀더 텍스트 -->
      <span>라멘·야키니쿠·이자카야</span>
    </div>
  </section>

  <!-- 필터 칩 (홈) -->
  <section class="filters">
    <button class="chip active">🚭 금연</button>
    <button class="chip">🚬 흡연 가능</button>
    <button class="chip">🪑 분리석</button>
    <button class="chip">👶 가족 동반</button>
    <!-- 칩 추가 시 위 형식 복사 -->
  </section>

  <!-- 섹션 제목 -->
  <h2 class="section-title">추천 맛집</h2>

  <!-- 카드 목록 (JS로 자동 생성 → 아래 RESTAURANT_DATA 편집) -->
  <section class="cards" id="card-list"></section>

</div>
<!-- /홈 화면 -->


<!-- =====================================================
     ★ 검색·필터 화면
     ===================================================== -->
<div class="page page-search" id="page-search">

  <div class="search-header">
    <button class="back-btn" onclick="showPage('home')">‹</button>
    <div class="search-input-wrap">
      <span>🔍</span>
      <!-- 검색창 플레이스홀더 -->
      <input type="text" placeholder="지역·음식명·가게명">
    </div>
    <!-- 지도 이동 버튼 텍스트 -->
    <button class="map-link-btn" onclick="showPage('map')">🗺 지도에서 찾기</button>
  </div>

  <!-- 상단 필터 칩 -->
  <div class="filter-pills">
    <button class="filter-pill">⚙️ 필터</button>
    <button class="filter-pill on">🚭 금연 ∨</button>
    <button class="filter-pill">👶 어린이 동반 가능 ∨</button>
    <button class="filter-pill">🌿 분위기 ∨</button>
  </div>

  <div class="filter-body">

    <!-- ─── 필터 항목: 흡연 여부 ─── -->
    <div class="filter-section">
      <div class="filter-section-title">흡연 여부</div>
      <div class="option-row">
        <button class="opt-btn" onclick="toggleOpt(this)">전체</button>
        <button class="opt-btn sel" onclick="toggleOpt(this)">금연 ✓</button>
        <button class="opt-btn" onclick="toggleOpt(this)">흡연 가능</button>
      </div>
    </div>

    <!-- ─── 필터 항목: 어린이 동반 ─── -->
    <div class="filter-section">
      <div class="filter-section-title">어린이 동반</div>
      <div class="option-row">
        <button class="opt-btn" onclick="toggleOpt(this)">전체</button>
        <button class="opt-btn sel" onclick="toggleOpt(this)">가능 ✓</button>
        <button class="opt-btn" onclick="toggleOpt(this)">불가</button>
      </div>
    </div>

    <!-- ─── 필터 항목: 분위기 ─── -->
    <div class="filter-section">
      <div class="filter-section-title">분위기</div>
      <div class="atmos-grid">
        <button class="atmos-btn sel" onclick="toggleOpt(this)"><span class="a-icon">🍽</span>전체</button>
        <button class="atmos-btn" onclick="toggleOpt(this)"><span class="a-icon">📖</span>조용한</button>
        <button class="atmos-btn" onclick="toggleOpt(this)"><span class="a-icon">☕</span>캐주얼</button>
        <button class="atmos-btn" onclick="toggleOpt(this)"><span class="a-icon">🍷</span>고급스러운</button>
        <button class="atmos-btn" onclick="toggleOpt(this)"><span class="a-icon">🎨</span>이색적</button>
      </div>
    </div>

    <!-- ─── 필터 항목: 좌석·개인실 ─── -->
    <div class="filter-section">
      <div class="filter-section-title">좌석·개인실</div>
      <div class="option-row">
        <button class="opt-btn sel" onclick="toggleOpt(this)">전체</button>
        <button class="opt-btn" onclick="toggleOpt(this)">테이블석</button>
        <button class="opt-btn" onclick="toggleOpt(this)">개인실 있음</button>
        <button class="opt-btn" onclick="toggleOpt(this)">카운터석</button>
      </div>
    </div>

    <!-- ─── 필터 항목: 배리어프리 ─── -->
    <div class="filter-section">
      <div class="filter-section-title">배리어프리</div>
      <div class="option-row">
        <button class="opt-btn sel" onclick="toggleOpt(this)">전체</button>
        <button class="opt-btn" onclick="toggleOpt(this)">휠체어 출입 가능</button>
        <button class="opt-btn" onclick="toggleOpt(this)">화장실 배리어프리</button>
        <button class="opt-btn" onclick="toggleOpt(this)">기타 지원 있음</button>
      </div>
    </div>

    <!-- ─── 필터 항목: 테이크아웃 ─── -->
    <div class="filter-section">
      <div class="filter-section-title">테이크아웃</div>
      <div class="option-row">
        <button class="opt-btn sel" onclick="toggleOpt(this)">전체</button>
        <button class="opt-btn" onclick="toggleOpt(this)">가능</button>
        <button class="opt-btn" onclick="toggleOpt(this)">불가</button>
      </div>
    </div>

    <!-- ─── 필터 항목: 어린이 의자 ─── -->
    <div class="filter-section">
      <div class="filter-section-title">어린이 의자</div>
      <div class="option-row">
        <button class="opt-btn sel" onclick="toggleOpt(this)">전체</button>
        <button class="opt-btn" onclick="toggleOpt(this)">있음</button>
        <button class="opt-btn" onclick="toggleOpt(this)">없음</button>
      </div>
    </div>

    <!-- ─── 필터 항목 추가 시 아래에 복사 ───
    <div class="filter-section">
      <div class="filter-section-title">항목 이름</div>
      <div class="option-row">
        <button class="opt-btn sel" onclick="toggleOpt(this)">전체</button>
        <button class="opt-btn" onclick="toggleOpt(this)">선택지 1</button>
        <button class="opt-btn" onclick="toggleOpt(this)">선택지 2</button>
      </div>
    </div>
    ─────────────────────────────────── -->

  </div><!-- /filter-body -->

  <!-- 하단 결과 수 + CTA -->
  <div class="filter-footer">
    <div>
      <!-- 결과 수 텍스트 -->
      <div class="result-count">조건에 맞는 가게 <strong>128개</strong></div>
      <button class="reset-btn" style="margin-top:4px">초기화</button>
    </div>
    <!-- CTA 버튼 텍스트 -->
    <button class="search-cta" onclick="showPage('home')">검색 결과 보기</button>
  </div>

</div>
<!-- /검색·필터 화면 -->


<!-- =====================================================
     ★ 지도 화면
     ===================================================== -->
<div class="page page-map" id="page-map">

  <div class="map-header">
    <button class="back-btn" onclick="showPage('home')">‹</button>
    <div class="map-search-wrap">
      <span>🔍</span>
      <!-- 검색창 플레이스홀더 -->
      <input type="text" placeholder="지역·음식명·가게명">
    </div>
    <!-- 목록 이동 버튼 텍스트 -->
    <button class="list-link-btn" onclick="showPage('search')">☰ 목록보기</button>
  </div>

  <!-- 지도 상단 필터 칩 -->
  <div class="map-pills">
    <button class="map-pill">⚙️ 필터</button>
    <button class="map-pill on">🚭 금연 ∨</button>
    <button class="map-pill">👶 어린이 동반 가능 ∨</button>
    <button class="map-pill">🥡 테이크아웃</button>
  </div>

  <!-- 지도 영역 (실제 지도 API 연동 시 이 div를 교체) -->
  <div class="map-canvas">
    <div class="map-canvas-inner">
      <div class="road-h" style="top:38%;"></div>
      <div class="road-h" style="top:65%;"></div>
      <div class="road-v" style="left:30%;"></div>
      <div class="road-v" style="left:62%;"></div>
      <div class="river" style="top:22%;left:18%;width:55%;height:18%;transform:rotate(-8deg);"></div>
      <div class="my-loc" style="top:52%;left:47%;"></div>
      <!-- 지도 핀 (top/left로 위치 조정) -->
      <div class="map-pin" style="top:18%;left:14%;">🍽</div>
      <div class="map-pin" style="top:25%;left:48%;">🍽</div>
      <div class="map-pin num" style="top:30%;left:60%;">3</div>
      <div class="map-pin num" style="top:60%;left:14%;">2</div>
      <div class="map-pin" style="top:55%;left:52%;">🍽</div>
      <div class="map-pin num" style="top:70%;left:72%;">4</div>
      <div class="map-pin" style="top:12%;left:72%;">🍽</div>
      <!-- 이 지역 검색 버튼 텍스트 -->
      <button class="region-btn">↑ 이 지역 검색</button>
      <button class="compass-btn">◎</button>
    </div>
  </div>

  <!-- 지도 하단 가게 리스트 (JS로 자동 생성 → 아래 RESTAURANT_DATA 편집) -->
  <div class="map-results" id="map-result-list"></div>

</div>
<!-- /지도 화면 -->


<!-- =====================================================
     ★ 찜한 가게 화면
     ===================================================== -->
<div class="page page-saved" id="page-saved">
  <section class="hero">
    <div class="logo">🍽 PICKEAT</div>
    <!-- 타이틀 -->
    <h1>찜한<br>가게</h1>
  </section>
  <!-- 빈 상태 메시지 -->
  <div class="saved-empty">
    <span>❤️</span>
    아직 저장한 가게가 없어요
  </div>
</div>
<!-- /찜한 가게 화면 -->


<!-- =====================================================
     ★ 마이페이지 화면
     ===================================================== -->
<div class="page page-profile" id="page-profile">
  <div class="profile-hero">
    <div class="logo">🍽 PICKEAT</div>
    <!-- 아바타 이모지 -->
    <div class="profile-avatar">😊</div>
    <!-- 유저 이름 -->
    <div class="profile-name">게스트 유저</div>
    <!-- 유저 위치 설명 -->
    <div class="profile-sub">오사카 난바 주변</div>
  </div>
  <!-- 통계 수치 -->
  <div class="profile-stats">
    <div class="stat-item"><div class="stat-num">0</div><div class="stat-label">방문 완료</div></div>
    <div class="stat-item"><div class="stat-num">0</div><div class="stat-label">저장한 곳</div></div>
    <div class="stat-item"><div class="stat-num">0</div><div class="stat-label">리뷰</div></div>
  </div>
  <!-- 메뉴 항목 -->
  <div class="profile-menu">
    <div class="menu-row"><span class="menu-row-icon">⚙️</span><span class="menu-row-label">설정</span><span class="menu-row-arrow">›</span></div>
    <div class="menu-row"><span class="menu-row-icon">🔔</span><span class="menu-row-label">알림</span><span class="menu-row-arrow">›</span></div>
    <div class="menu-row"><span class="menu-row-icon">🌐</span><span class="menu-row-label">언어 / Language</span><span class="menu-row-arrow">›</span></div>
    <div class="menu-row"><span class="menu-row-icon">❓</span><span class="menu-row-label">도움말</span><span class="menu-row-arrow">›</span></div>
    <!-- 메뉴 추가 시:
    <div class="menu-row"><span class="menu-row-icon">아이콘</span><span class="menu-row-label">메뉴명</span><span class="menu-row-arrow">›</span></div>
    -->
  </div>
</div>
<!-- /마이페이지 화면 -->


</div><!-- /container -->

<!-- 하단 네비게이션 -->
<nav class="nav">
  <div class="nav-item active" data-page="home"><span class="nav-icon">🏠</span>홈</div>
  <div class="nav-item" data-page="saved"><span class="nav-icon">❤️</span>찜한 가게</div>
  <div class="nav-item" data-page="search"><span class="nav-icon">🔍</span>검색</div>
  <div class="nav-item" data-page="map"><span class="nav-icon">🗺️</span>지도</div>
  <div class="nav-item" data-page="profile"><span class="nav-icon">👤</span>마이페이지</div>
</nav>


<script>
/* =====================================================
   ★★★ 가게 데이터 ★★★
   여기를 수정하면 홈 카드와 지도 목록이 자동으로 업데이트됩니다.

   각 항목 설명:
     name    : 가게 이름
     genre   : 장르 (예: "라멘", "야키니쿠")
     walk    : 도보 시간 (예: "도보 5분")
     dist    : 거리 (예: "120m")
     price   : 가격대 (예: "¥1,200~")
     rating  : 평점 (0.0 ~ 5.0)
     reviews : 리뷰 수
     image   : 사진 URL
               ※ 로컬 파일: "images/shop1.jpg" (같은 폴더에 images 폴더 생성)
               ※ 사진 없음: "" (빈칸으로 두면 회색 플레이스홀더 표시)
     badges  : 태그 배열
               type → "green" (금연계), "orange" (흡연계), "blue" (기타)
               icon → 이모지
               label → 태그 텍스트
   ===================================================== */

const RESTAURANT_DATA = [

  /* ─── 가게 1 ─── */
  {
    "name":    "이치란 라멘",
    "genre":   "라멘",
    "walk":    "도보 5분",
    "dist":    "120m",
    "price":   "¥1,200~",
    "rating":  4.8,
    "reviews": 328,
    "image":   "https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?q=80&w=600",
    "badges": [
      { "type": "green",  "icon": "🚭", "label": "금연" },
      { "type": "blue",   "icon": "👶", "label": "어린이 동반 가능" }
    ]
  },

  /* ─── 가게 2 ─── */
  {
    "name":    "카페 소라",
    "genre":   "카페·디저트",
    "walk":    "도보 3분",
    "dist":    "250m",
    "price":   "¥800~",
    "rating":  4.3,
    "reviews": 156,
    "image":   "https://images.unsplash.com/photo-1554118811-1e0d58224f24?q=80&w=600",
    "badges": [
      { "type": "green",  "icon": "🚭", "label": "금연" },
      { "type": "blue",   "icon": "👶", "label": "어린이 동반 가능" },
      { "type": "orange", "icon": "🥡", "label": "테이크아웃 가능" }
    ]
  },

  /* ─── 가게 3 ─── */
  {
    "name":    "난바 야키니쿠",
    "genre":   "야키니쿠",
    "walk":    "도보 7분",
    "dist":    "300m",
    "price":   "¥3,000~",
    "rating":  4.7,
    "reviews": 201,
    "image":   "https://images.unsplash.com/photo-1544025162-d76694265947?q=80&w=600",
    "badges": [
      { "type": "orange", "icon": "🚬", "label": "흡연 가능" },
      { "type": "blue",   "icon": "🪑", "label": "개인실 있음" },
      { "type": "blue",   "icon": "👶", "label": "어린이 의자" }
    ]
  }

  /* ─── 가게 추가 시 아래에 복사 ───
  ,{
    "name":    "가게 이름",
    "genre":   "장르",
    "walk":    "도보 X분",
    "dist":    "XXXm",
    "price":   "¥X,XXX~",
    "rating":  4.0,
    "reviews": 100,
    "image":   "사진 URL 또는 로컬 경로",
    "badges": [
      { "type": "green",  "icon": "🚭", "label": "태그1" },
      { "type": "blue",   "icon": "🪑", "label": "태그2" }
    ]
  }
  ─────────────────────────────────── */

];
/* ===================================================== */


/* ─── 페이지 전환 ─── */
const NAV_PAGES = ['home','saved','search','map','profile'];
function showPage(id) {
  NAV_PAGES.forEach(p => {
    document.getElementById('page-' + p).classList.toggle('active', p === id);
  });
  document.querySelectorAll('.nav-item').forEach(el => {
    el.classList.toggle('active', el.dataset.page === id);
  });
  if (id === 'map') renderMapList();
}
document.querySelectorAll('.nav-item').forEach(el => {
  el.addEventListener('click', () => showPage(el.dataset.page));
});
document.getElementById('home-search-box').addEventListener('click', () => showPage('search'));

/* ─── 홈 카드 렌더링 ─── */
function renderCards(data) {
  const c = document.getElementById('card-list');
  c.innerHTML = '';
  c.style.paddingBottom = '110px';
  data.forEach(r => {
    const imgStyle = r.image
      ? `background-image:url('${r.image}')`
      : '';
    const imgInner = r.image ? '' : '📷 사진 없음';
    const b = r.badges.map(b =>
      `<div class="badge ${b.type}">${b.icon} ${b.label}</div>`
    ).join('');
    c.innerHTML += `
      <div class="card">
        <div class="card-image" style="${imgStyle}">${imgInner}</div>
        <div class="card-content">
          <div class="top">
            <div class="name">${r.name}</div>
            <div class="rating">⭐ ${r.rating}</div>
          </div>
          <div class="meta">${r.genre} · ${r.walk} · ${r.price}</div>
          <div class="badges">${b}</div>
        </div>
      </div>`;
  });
}

/* ─── 지도 결과 리스트 렌더링 ─── */
function renderMapList() {
  const list = document.getElementById('map-result-list');
  list.innerHTML = '';
  const data = window._currentData || RESTAURANT_DATA;
  data.forEach(r => {
    const stars = '★'.repeat(Math.round(r.rating)) + '☆'.repeat(5 - Math.round(r.rating));
    const tags = r.badges.map(b =>
      `<span class="tag ${b.type}">${b.icon} ${b.label}</span>`
    ).join('');
    const imgStyle = r.image ? `background-image:url('${r.image}')` : '';
    const imgInner = r.image ? '' : '📷';
    list.innerHTML += `
      <div class="map-result-row">
        <div class="map-result-img" style="${imgStyle}">${imgInner}</div>
        <div class="map-result-body">
          <div class="map-result-top">
            <div>
              <div class="map-result-name">${r.name}</div>
              <div>
                <span class="map-result-stars">${stars} ${r.rating}</span>
                <span class="map-result-count">(${r.reviews || '—'})</span>
              </div>
            </div>
            <button class="bookmark-btn">🔖</button>
          </div>
          <div class="map-result-meta">${r.genre} | ${r.dist || r.walk}</div>
          <div class="map-result-tags">${tags}</div>
        </div>
      </div>`;
  });
}

/* ─── 필터 옵션 토글 ─── */
function toggleOpt(btn) {
  const row = btn.closest('.option-row, .atmos-grid');
  if (row) row.querySelectorAll('button').forEach(b => {
    b.classList.remove('sel');
    b.textContent = b.textContent.replace(' ✓', '');
  });
  btn.classList.add('sel');
  if (!btn.textContent.includes('✓')) btn.textContent = btn.textContent.trim() + ' ✓';
}

/* ─── 퀵 버튼 ─── */
document.querySelectorAll('.quick-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.quick-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
  });
});

/* ─── 필터 칩 (홈) ─── */
document.querySelectorAll('.chip').forEach(c =>
  c.addEventListener('click', () => c.classList.toggle('active'))
);

/* ─── 초기 렌더링 ─── */
renderCards(RESTAURANT_DATA);
</script>
</body>
</html>
