[index (18).htm](https://github.com/user-attachments/files/36301301/index.18.htm)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>손빈아 라디오 신청곡 원클릭</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", sans-serif; }
    body { background-color: #f4f5f7; color: #111; display: flex; justify-content: center; }
    .container { width: 100%; max-width: 480px; background-color: #fff; min-height: 100vh; padding: 20px 16px 40px; box-shadow: 0 0 10px rgba(0,0,0,0.05); }
    .header { text-align: center; margin-bottom: 18px; }
    .artist-title { font-size: 32px; font-weight: 900; color: #4a1c7c; letter-spacing: -1px; margin-bottom: 6px; }
    .badge-title { display: inline-block; background-color: #111; color: #fff; font-size: 13px; font-weight: 700; padding: 5px 14px; border-radius: 20px; }
    .fee-notice-top { margin-top: 10px; font-size: 12.5px; color: #d93025; font-weight: 600; background-color: #fff3f2; padding: 6px 10px; border-radius: 6px; }
    .control-box { border: 1px solid #e5e7eb; border-radius: 12px; padding: 14px; margin-bottom: 16px; background-color: #fafafa; }
    .info-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .info-row:last-child { margin-bottom: 0; }
    .info-label { font-size: 13px; color: #555; font-weight: 600; }
    .current-time { font-size: 14px; font-weight: 700; color: #111; }
    .song-select { width: 65%; padding: 8px 10px; font-size: 14px; font-weight: 700; border: 1px solid #ccc; border-radius: 8px; background-color: #fff; color: #111; }
    .schedule-header { display: flex; justify-content: space-between; align-items: center; margin: 20px 0 12px; }
    .schedule-title { font-size: 17px; font-weight: 800; }
    .timezone-tag { font-size: 11px; color: #888; }
    .view-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 12px; }
    .view-tab-btn { padding: 10px; border-radius: 8px; border: 1px solid #ddd; background-color: #fff; font-size: 13.5px; font-weight: 700; color: #555; cursor: pointer; }
    .view-tab-btn.active { background-color: #111; color: #fff; border-color: #111; }
    .day-tabs { display: flex; justify-content: space-between; margin-bottom: 14px; gap: 4px; }
    .day-btn { flex: 1; aspect-ratio: 1 / 1; max-width: 42px; border-radius: 50%; border: 1px solid #e5e7eb; background-color: #fff; font-size: 13px; font-weight: 700; color: #555; cursor: pointer; }
    .day-btn.active { background-color: #4a1c7c; color: #fff; border-color: #4a1c7c; }
    .summary-text { font-size: 12.5px; color: #666; margin-bottom: 10px; }
    .program-list { display: flex; flex-direction: column; gap: 10px; }
    .program-card { border: 1px solid #e5e7eb; border-radius: 12px; padding: 14px; display: flex; justify-content: space-between; align-items: center; background-color: #fff; }
    .program-card.live { border: 1.5px solid #4a1c7c; background-color: #faf7ff; }
    .prog-info { flex: 1; padding-right: 10px; }
    .station-name { font-size: 11.5px; color: #777; font-weight: 600; margin-bottom: 3px; }
    .prog-title { font-size: 15px; font-weight: 800; color: #111; margin-bottom: 4px; line-height: 1.3; }
    .prog-time { font-size: 12.5px; color: #555; font-weight: 500; }
    .prog-number { color: #4a1c7c; font-weight: 700; margin-left: 4px; }
    .prog-action { display: flex; flex-direction: column; align-items: center; min-width: 84px; }
    .status-label { font-size: 11px; font-weight: 700; margin-bottom: 5px; color: #888; }
    .status-label.live { color: #4a1c7c; }
    .sms-btn { width: 100%; padding: 9px 10px; border-radius: 8px; font-size: 13px; font-weight: 700; text-align: center; text-decoration: none; border: none; cursor: pointer; display: block; }
    .sms-btn.live { background-color: #111; color: #fff; }
    .sms-btn.upcoming { background-color: #f1f3f5; color: #868e96; pointer-events: none; }
    .sms-btn.ended { background-color: #f1f3f5; color: #adb5bd; pointer-events: none; }
    .empty-msg { text-align: center; padding: 30px 10px; color: #888; font-size: 13.5px; background: #fafafa; border-radius: 12px; border: 1px dashed #ddd; }
    .footer-notice { margin-top: 20px; font-size: 12px; color: #777; line-height: 1.6; border-top: 1px solid #eee; padding-top: 14px; }
    .fancafe-banner-wrap { margin-top: 20px; text-align: center; }
    .fancafe-banner-link { display: block; text-decoration: none; border-radius: 12px; overflow: hidden; border: 1px solid #ddd; box-shadow: 0 4px 10px rgba(0,0,0,0.08); }
    .fancafe-banner-img { width: 100%; display: block; }
    .fancafe-banner-caption { background-color: #4a1c7c; color: #fff; font-size: 14px; font-weight: 700; padding: 12px; }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <div class="artist-title">손빈아</div>
      <div class="badge-title">라디오 신청곡 원클릭</div>
      <div class="fee-notice-top">※ 단문 50원, 장문 100원 정보이용료가 발생합니다.</div>
    </div>

    <div class="control-box">
      <div class="info-row">
        <span class="info-label">현재 시각</span>
        <span class="current-time" id="clock">로딩 중...</span>
      </div>
      <div class="info-row">
        <span class="info-label">현재 신청곡</span>
        <select class="song-select" id="songSelect" onchange="renderPrograms()">
          <option value="나 그대를">나 그대를</option>
        </select>
      </div>
    </div>

    <div class="schedule-header">
      <span class="schedule-title">📻 라디오 편성표</span>
      <span class="timezone-tag">KST · 한국 시간</span>
    </div>

    <div class="view-tabs">
      <button class="view-tab-btn" id="btnLiveOnly" onclick="setViewMode('live')">현재 / 다음 방송 보기</button>
      <button class="view-tab-btn active" id="btnAllDay" onclick="setViewMode('all')">요일별 전체 보기</button>
    </div>

    <div class="day-tabs" id="dayTabs">
      <button class="day-btn" data-day="0" onclick="selectDay(0)">일</button>
      <button class="day-btn" data-day="1" onclick="selectDay(1)">월</button>
      <button class="day-btn" data-day="2" onclick="selectDay(2)">화</button>
      <button class="day-btn" data-day="3" onclick="selectDay(3)">수</button>
      <button class="day-btn" data-day="4" onclick="selectDay(4)">목</button>
      <button class="day-btn" data-day="5" onclick="selectDay(5)">금</button>
      <button class="day-btn" data-day="6" onclick="selectDay(6)">토</button>
    </div>

    <div class="summary-text" id="summaryText"></div>
    <div class="program-list" id="programList"></div>

    <div class="footer-notice">
      ※ 단문 50원, 장문 100원의 정보이용료가 발생합니다.<br />
      ※ 이 편성표는 팬덤 안내용 일정으로, 실제 방송 편성과 다를 수 있습니다.<br />
      ※ 방송 중이 아닌 시간에는 버튼이 '신청 대기' 또는 '방송 종료'로 표시됩니다.
    </div>

    <div class="fancafe-banner-wrap">
      <a href="https://cafe.naver.com/sonbinah?tc=shared_link" target="_blank" rel="noopener noreferrer" class="fancafe-banner-link">
        <img src="banner.jpg" alt="손빈아 1ST MINI ALBUM 나 그대를" class="fancafe-banner-img" onerror="this.style.display='none'" />
        <div class="fancafe-banner-caption">💜 손빈아 공식 팬카페 바로가기 (클릭) 💜</div>
      </a>
    </div>
  </div>

  <script>
    const DAY_NAMES = ["일", "월", "화", "수", "목", "금", "토"];

    const PROGRAMS = [
      { station: "KBS 쿨FM", title: "상쾌한 아침", number: "#8910", start: "05:00", end: "07:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "상쾌한 아침", number: "#1061", start: "05:00", end: "07:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "이인권의 펀펀 투데이", number: "#1077", start: "05:00", end: "07:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC 표준FM", title: "가요1999", number: "#8001", start: "05:05", end: "06:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "세상을 여는 아침", number: "#8000", start: "06:00", end: "07:00", days: [0,1,2,3,4,5,6] },
      { station: "CBS 음악FM", title: "정민아의 Amazing Grace", number: "#9390", start: "06:00", end: "07:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "굿모닝FM 테이입니다", number: "#8000", start: "07:00", end: "09:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "김영철의 파워 FM", number: "#1077", start: "07:00", end: "09:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "김태훈의 프리웨이", number: "#1061", start: "07:00", end: "09:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 쿨FM", title: "이현우의 음악앨범", number: "#8910", start: "09:00", end: "11:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "오늘아침 윤상입니다", number: "#8000", start: "09:00", end: "11:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "아름다운 이 아침 봉태규입니다", number: "#1077", start: "09:00", end: "11:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "주현미의 러브레터", number: "#1061", start: "09:00", end: "11:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC 표준FM", title: "여성시대 양희은, 김일중입니다", number: "#8001", start: "09:05", end: "11:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 러브FM", title: "이숙영의 러브FM", number: "#1035", start: "09:05", end: "11:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 쿨FM", title: "박명수의 라디오쇼", number: "#8910", start: "11:00", end: "12:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "브런치카페", number: "#8000", start: "11:00", end: "12:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "박하선의 씨네타운", number: "#1077", start: "11:00", end: "12:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "박준형의 출발! 해피타임", number: "#1061", start: "11:00", end: "12:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 쿨FM", title: "이은지의 가요광장", number: "#8910", start: "12:00", end: "14:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "정오의 희망곡 김신영입니다", number: "#8000", start: "12:00", end: "14:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "12시엔 주현영", number: "#1077", start: "12:00", end: "14:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "임백천의 백뮤직", number: "#1061", start: "12:00", end: "14:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC 표준FM", title: "손태진의 트로트 라디오", number: "#8001", start: "12:20", end: "14:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 러브FM", title: "유민상의 배고픈 라디오", number: "#1035", start: "12:05", end: "14:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 쿨FM", title: "하하의 슈퍼라디오", number: "#8910", start: "14:00", end: "16:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "두시의 데이트 안영미입니다", number: "#8000", start: "14:00", end: "16:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "두시탈출 컬투쇼", number: "#1077", start: "14:00", end: "16:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "은가은의 빛나는 트로트", number: "#1061", start: "14:00", end: "16:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC 표준FM", title: "박준형, 박영진의 2시만세", number: "#8001", start: "14:05", end: "16:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 러브FM", title: "그대의 밤, 정엽입니다 / 드라이브 뮤직", number: "#1035", start: "14:05", end: "16:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 쿨FM", title: "윤정수, 남창희의 미스터 라디오", number: "#8910", start: "16:00", end: "18:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "완벽한 하루 이상순입니다", number: "#8000", start: "16:00", end: "18:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "황제성의 황제파워", number: "#1077", start: "16:00", end: "18:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "이본의 라라랜드", number: "#1061", start: "16:00", end: "18:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC 표준FM", title: "지금은 라디오 시대", number: "#8001", start: "16:05", end: "18:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 쿨FM", title: "사랑하기 좋은 날 이금희입니다", number: "#8910", start: "18:00", end: "20:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "배철수의 음악캠프", number: "#8000", start: "18:00", end: "20:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "박소현의 러브게임", number: "#1077", start: "18:00", end: "20:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "스윗 드라이브 인호진입니다", number: "#1061", start: "18:00", end: "20:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 쿨FM", title: "오마이걸 효정의 볼륨을 높여요", number: "#8910", start: "20:00", end: "22:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "김이나의 별이 빛나는 밤에", number: "#8000", start: "20:00", end: "22:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "웬디의 영스트리트", number: "#1077", start: "20:00", end: "22:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "이상호의 드림팝", number: "#1061", start: "20:00", end: "22:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC 표준FM", title: "원더풀 라디오", number: "#8001", start: "20:05", end: "22:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 쿨FM", title: "몬스타엑스 아이엠의 키스 더 라디오", number: "#8910", start: "22:00", end: "24:00", days: [0,1,2,3,4,5,6] },
      { station: "MBC FM4U", title: "친한친구", number: "#8000", start: "22:00", end: "24:00", days: [0,1,2,3,4,5,6] },
      { station: "SBS 파워FM", title: "배성재의 텐", number: "#1077", start: "22:00", end: "23:00", days: [0,1,2,3,4,5,6] },
      { station: "KBS 해피FM", title: "유지원의 밤을 잊은 그대에게", number: "#1061", start: "22:00", end: "24:00", days: [0,1,2,3,4,5,6] }
    ];

    let viewMode = "all";
    let selectedDay = getKSTDate().getDay();

    function getKSTDate() {
      const now = new Date();
      const utc = now.getTime() + (now.getTimezoneOffset() * 60000);
      return new Date(utc + (9 * 3600000));
    }

    function timeToMinutes(timeStr) {
      const [h, m] = timeStr.split(":").map(Number);
      return h * 60 + m;
    }

    function updateClock() {
      const kst = getKSTDate();
      const month = String(kst.getMonth() + 1).padStart(2, "0");
      const date = String(kst.getDate()).padStart(2, "0");
      const dayName = DAY_NAMES[kst.getDay()];
      const hours = String(kst.getHours()).padStart(2, "0");
      const minutes = String(kst.getMinutes()).padStart(2, "0");
      const seconds = String(kst.getSeconds()).padStart(2, "0");

      const clockEl = document.getElementById("clock");
      if (clockEl) {
        clockEl.textContent = `${month}.${date} (${dayName}) ${hours}:${minutes}:${seconds}`;
      }
    }

    function setViewMode(mode) {
      viewMode = mode;
      document.getElementById("btnLiveOnly").classList.toggle("active", mode === "live");
      document.getElementById("btnAllDay").classList.toggle("active", mode === "all");
      document.getElementById("dayTabs").style.display = mode === "all" ? "flex" : "none";
      if (mode === "live") {
        selectedDay = getKSTDate().getDay();
      }
      renderPrograms();
    }

    function selectDay(day) {
      selectedDay = day;
      renderPrograms();
    }

    function getSmsLink(number, song) {
      const cleanNumber = number.replace("#", "");
      const body = encodeURIComponent(`손빈아 - ${song} 신청합니다!`);
      const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent);
      return isIOS ? `sms:${cleanNumber}&body=${body}` : `sms:${cleanNumber}?body=${body}`;
    }

    function renderPrograms() {
      const kst = getKSTDate();
      const today = kst.getDay();
      const nowMinutes = kst.getHours() * 60 + kst.getMinutes();
      const song = document.getElementById("songSelect").value;

      document.querySelectorAll(".day-btn").forEach(btn => {
        btn.classList.toggle("active", Number(btn.dataset.day) === selectedDay);
      });

      const targetDay = viewMode === "live" ? today : selectedDay;
      let filtered = PROGRAMS.filter(p => p.days.includes(targetDay));

      const items = filtered.map(prog => {
        const startMin = timeToMinutes(prog.start);
        const endMin = timeToMinutes(prog.end);
        let status = "upcoming";

        if (targetDay === today) {
          if (nowMinutes >= startMin && nowMinutes < endMin) {
            status = "live";
          } else if (nowMinutes >= endMin) {
            status = "ended";
          } else {
            status = "upcoming";
          }
        } else {
          status = "upcoming";
        }
        return { ...prog, status };
      });

      let displayItems = items;
      if (viewMode === "live") {
        displayItems = items.filter(item => item.status === "live" || item.status === "upcoming");
      }

      const summaryEl = document.getElementById("summaryText");
      const listEl = document.getElementById("programList");

      if (viewMode === "live") {
        const liveCount = displayItems.filter(i => i.status === "live").length;
        summaryEl.textContent = `현재 방송 중 ${liveCount}개 · 신청 가능 방송부터 순서대로 표시됩니다.`;
      } else {
        summaryEl.textContent = `${DAY_NAMES[targetDay]}요일 전체 편성표 (총 ${displayItems.length}개 프로그램)`;
      }

      if (displayItems.length === 0) {
        listEl.innerHTML = `<div class="empty-msg">오늘 예정된 잔여 방송이 없습니다.<br/>상단 '요일별 전체 보기'를 눌러 다른 요일을 확인해 주세요.</div>`;
        return;
      }

      listEl.innerHTML = displayItems.map(item => {
        const isLive = item.status === "live";
        const isEnded = item.status === "ended";
        const statusText = isLive ? "● 방송 중" : (isEnded ? "방송 종료" : "방송 예정");
        const btnText = isLive ? "문자 신청" : (isEnded ? "방송 종료" : "신청 대기");
        const hrefAttr = isLive ? `href="${getSmsLink(item.number, song)}"` : "";

        return `
          <div class="program-card ${isLive ? "live" : ""}">
            <div class="prog-info">
              <div class="station-name">${item.station}</div>
              <div class="prog-title">${item.title}</div>
              <div class="prog-time">${item.start} ~ ${item.end} <span class="prog-number">${item.number}</span></div>
            </div>
            <div class="prog-action">
              <div class="status-label ${isLive ? "live" : ""}">${statusText}</div>
              <a ${hrefAttr} class="sms-btn ${item.status}">${btnText}</a>
            </div>
          </div>
        `;
      }).join("");
    }

    updateClock();
    renderPrograms();
    setInterval(() => {
      updateClock();
      renderPrograms();
    }, 1000);
  </script>
</body>
</html>
