<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tense Escape Room: All-in-One Guide</title>
    <style>
        :root { --gold: #ffd700; --bg: #121212; --card: #252525; --accent: #e74c3c; }
        body { font-family: 'Pretendard', sans-serif; background: var(--bg); color: #fff; margin: 0; padding: 20px; line-height: 1.6; }
        .container { max-width: 650px; margin: 0 auto; }
        h1 { text-align: center; color: var(--gold); border-bottom: 2px solid var(--gold); padding-bottom: 15px; margin-bottom: 40px; }
        
        .room-section { background: var(--card); border-radius: 15px; padding: 25px; margin-bottom: 50px; border-left: 6px solid var(--gold); box-shadow: 0 10px 20px rgba(0,0,0,0.4); }
        .room-title { font-size: 1.5rem; font-weight: bold; color: var(--gold); margin-bottom: 20px; display: flex; align-items: center; }
        
        .clue-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 25px; }
        .furniture { background: #333; padding: 12px; border-radius: 8px; border: 1px solid #444; font-size: 0.9rem; }
        .furn-label { display: block; color: var(--gold); font-weight: bold; margin-bottom: 5px; font-size: 0.8rem; text-transform: uppercase; }
        
        .quiz-box { background: #1a1a1a; padding: 15px; border-radius: 10px; border: 1px dashed #666; position: relative; }
        .quiz-label { position: absolute; top: -10px; left: 15px; background: var(--accent); padding: 2px 10px; border-radius: 4px; font-size: 0.75rem; font-weight: bold; }
        
        .final-check-section { text-align: center; margin-top: 60px; padding-bottom: 100px; }
        #showAnsBtn { background: var(--gold); color: #000; border: none; padding: 18px 40px; border-radius: 30px; font-weight: bold; font-size: 1.1rem; cursor: pointer; transition: 0.3s; width: 100%; }
        #showAnsBtn:hover { background: #fff; transform: scale(1.02); }
        
        .answer-list { display: none; background: #2d5a27; text-align: left; padding: 25px; border-radius: 15px; margin-top: 25px; animation: slideUp 0.5s ease; }
        @keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        
        @media (max-width: 500px) { .clue-grid { grid-template-columns: 1fr; } }
    </style>
</head>
<body>

<div class="container">
    <h1>🚪 시제의 비밀 방탈출 가이드</h1>

    <section class="room-section">
        <div class="room-title">📍 1번방: 현재의 방</div>
        <div class="clue-grid">
            <div class="furniture"><span class="furn-label">Clue 1</span>현재 진행: 지금 일어나는 일시적 동작</div>
            <div class="furniture"><span class="furn-label">Clue 2</span>현재 진행: 상태 동사(감정, 소유 등) 사용 불가</div>
            <div class="furniture"><span class="furn-label">Clue 3</span>현재 완료: 과거부터 현재까지의 연결 (for, since)</div>
            <div class="furniture"><span class="furn-label">Clue 4</span>현재 완료: 시점이 불분명한 사건</div>
        </div>
        <div class="quiz-box">
            <span class="quiz-label">QUIZ</span>
            "I ___________ (listen) to the sounds now, and it __________ (be) quiet since I woke up."
        </div>
    </section>

    <section class="room-section">
        <div class="room-title">📍 2번방: 과거의 방</div>
        <div class="clue-grid">
            <div class="furniture"><span class="furn-label">Clue 1</span>과거 진행: 특정 시점에 진행 중이던 동작</div>
            <div class="furniture"><span class="furn-label">Clue 2</span>과거 진행: 진행 중 발생한 사건 & 동시 진행</div>
            <div class="furniture"><span class="furn-label">Clue 3</span>과거 완료: 과거보다 더 이전에 일어난 일 (대과거)</div>
            <div class="furniture"><span class="furn-label">Clue 4</span>과거 완료: 사건의 순서 / 원인 / 경험 표현</div>
        </div>
        <div class="quiz-box">
            <span class="quiz-label">QUIZ</span>
            “When I __________ (enter) the room, he __________ (look) for something, but he __________ already __________ (leave) before I could ask him.”
        </div>
    </section>

    <section class="room-section">
        <div class="room-title">📍 3번방: 완료의 방</div>
        <div class="clue-grid">
            <div class="furniture"><span class="furn-label">Clue 1</span>현재 완료 진행: 과거부터 지금까지의 기간 강조</div>
            <div class="furniture"><span class="furn-label">Clue 2</span>현재 완료 진행: 최근의 습관이나 반복적 활동 (상태 동사 불가)</div>
            <div class="furniture"><span class="furn-label">Clue 3</span>과거 완료 진행: 과거 특정 시점 직전까지의 지속</div>
            <div class="furniture"><span class="furn-label">Clue 4</span>간접 화법: 현재완료진행 → 과거완료진행으로 변화</div>
        </div>
        <div class="quiz-box">
            <span class="quiz-label">QUIZ</span>
            B: "I _________ for five hours, and I finally finished just now."<br>
            (①have been working ②had been working)
        </div>
    </section>

    <section class="room-section">
        <div class="room-title">📍 4번방: 거실 (최종)</div>
        <div class="clue-grid">
            <div class="furniture"><span class="furn-label">Clue 1</span>시제의 본질: 점(Point) vs 선(Line)</div>
            <div class="furniture"><span class="furn-label">Clue 2</span>진행형: 특정 시점의 생생함과 일시성</div>
            <div class="furniture"><span class="furn-label">Clue 3</span>완료형: 사건의 순서나 인과관계 명확성</div>
            <div class="furniture"><span class="furn-label">Clue 4</span>완료 진행형: 시간의 지속성 강조</div>
        </div>
        <div class="quiz-box">
            <span class="quiz-label">FINAL MISSION</span>
            사건 순서대로 나열하여 비밀번호를 완성하시오.<br>
            (A: had broken / B: am leaving / C: have been searching / D: was investigating)
        </div>
    </section>

    <div class="final-check-section">
        <button id="showAnsBtn" onclick="toggleAns()">🔒 모든 정답 확인하고 탈출하기</button>
        <div id="answerSheet" class="answer-list">
            <h3 style="margin-top:0; color:var(--gold);">🗝️ 탈출 성공! 정답 리스트</h3>
            <p><b>1번방:</b> am listening / has been</p>
            <p><b>2번방:</b> entered / was looking / had left</p>
            <p><b>3번방:</b> ① have been working</p>
            <hr style="border:0; border-top:1px solid rgba(255,255,255,0.2); margin:15px 0;">
            <p style="font-size:1.1rem;"><b>최종 비밀번호: A - D - C - B</b></p>
            <small>(대과거 → 과거진행 → 현재완료진행 → 현재진행 순서)</small>
        </div>
    </div>
</div>

<script>
    function toggleAns() {
        const sheet = document.getElementById('answerSheet');
        const btn = document.getElementById('showAnsBtn');
        if (sheet.style.display === 'block') {
            sheet.style.display = 'none';
            btn.innerText = '🔒 모든 정답 확인하고 탈출하기';
        } else {
            sheet.style.display = 'block';
            btn.innerText = '🔓 정답 숨기기';
            window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });
        }
    }
</script>

</body>
</html>
