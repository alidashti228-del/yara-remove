# yara-stars<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Yara 💗 — سماء النجوم</title>
  <style>
    :root {
      --bg-1: #090614;
      --bg-2: #170c2e;
      --bg-3: #2a103b;
      --glass: rgba(255, 255, 255, 0.08);
      --glass-border: rgba(255, 255, 255, 0.18);
      --pink: #ff6fb5;
      --pink-soft: #ff9ed0;
      --gold: #ffe29a;
      --text: #fff7fc;
      --muted: #e2c8dc;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      min-height: 100vh;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      color: var(--text);
      background: radial-gradient(circle at 50% 15%, var(--bg-3), var(--bg-2) 48%, var(--bg-1) 100%);
      overflow-x: hidden;
      position: relative;
    }

    /* خلفية النجوم المتحركة */
    .sky-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .bg-star {
      position: absolute;
      border-radius: 50%;
      background: #fff;
      opacity: 0.7;
      animation: twinkle var(--dur, 4s) ease-in-out infinite;
    }

    @keyframes twinkle {
      0%, 100% { opacity: 0.2; transform: scale(0.8); }
      50% { opacity: 1; transform: scale(1.3); }
    }

    /* بوابة كلمة السر */
    .gate {
      position: relative;
      z-index: 2;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      transition: opacity 0.6s ease, transform 0.6s ease;
    }

    .gate.hidden {
      opacity: 0;
      transform: scale(0.95);
      pointer-events: none;
      position: absolute;
      inset: 0;
    }

    .card {
      width: 100%;
      max-width: 420px;
      background: var(--glass);
      border: 1px solid var(--glass-border);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border-radius: 28px;
      padding: 36px 28px;
      text-align: center;
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.45), 0 0 40px rgba(255, 111, 181, 0.15);
    }

    .badge {
      display: inline-block;
      font-size: 13px;
      color: var(--pink-soft);
      background: rgba(255, 111, 181, 0.14);
      border: 1px solid rgba(255, 111, 181, 0.35);
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 16px;
    }

    h1 {
      font-size: 32px;
      font-weight: 700;
      letter-spacing: 0.5px;
      margin-bottom: 8px;
      text-shadow: 0 0 22px rgba(255, 111, 181, 0.55);
    }

    .subtitle {
      color: var(--muted);
      font-size: 15px;
      line-height: 1.7;
      margin-bottom: 24px;
    }

    .pin-input {
      width: 100%;
      text-align: center;
      font-size: 28px;
      letter-spacing: 12px;
      padding: 14px 18px;
      border-radius: 18px;
      border: 1px solid rgba(255, 255, 255, 0.22);
      background: rgba(0, 0, 0, 0.28);
      color: #fff;
      outline: none;
      transition: border-color 0.25s, box-shadow 0.25s;
    }

    .pin-input:focus {
      border-color: var(--pink);
      box-shadow: 0 0 0 4px rgba(255, 111, 181, 0.2);
    }

    .btn-primary {
      width: 100%;
      margin-top: 16px;
      padding: 14px 20px;
      border: none;
      border-radius: 18px;
      font-size: 17px;
      font-weight: 700;
      color: #fff;
      cursor: pointer;
      background: linear-gradient(135deg, #ff5ca8, #b84dff);
      box-shadow: 0 12px 28px rgba(255, 92, 168, 0.35);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 16px 34px rgba(255, 92, 168, 0.5);
    }

    .error-msg {
      min-height: 24px;
      margin-top: 12px;
      font-size: 14px;
      color: #ff9ab8;
    }

    .shake {
      animation: shake 0.42s ease;
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-10px); }
      40% { transform: translateX(10px); }
      60% { transform: translateX(-7px); }
      80% { transform: translateX(7px); }
    }

    /* الصفحة الرئيسية بعد الفتح */
    .universe {
      position: relative;
      z-index: 2;
      max-width: 760px;
      margin: 0 auto;
      padding: 36px 20px 80px;
      display: none;
      opacity: 0;
      transform: translateY(18px);
      transition: opacity 0.8s ease, transform 0.8s ease;
    }

    .universe.active {
      display: block;
      opacity: 1;
      transform: translateY(0);
    }

    .header {
      text-align: center;
      margin-bottom: 18px;
    }

    .header h2 {
      font-size: clamp(28px, 5vw, 40px);
      text-shadow: 0 0 26px rgba(255, 111, 181, 0.6);
    }

    .header p {
      color: var(--muted);
      margin-top: 8px;
      font-size: 15px;
    }

    .progress-wrap {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
      margin: 18px auto 12px;
      flex-wrap: wrap;
    }

    .counter-pill {
      background: var(--glass);
      border: 1px solid var(--glass-border);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 14px;
      color: var(--gold);
    }

    /* قلب النجوم */
    .heart-stage {
      position: relative;
      width: min(92vw, 460px);
      aspect-ratio: 1 / 0.94;
      margin: 16px auto 28px;
    }

    .constellation-svg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      filter: drop-shadow(0 0 8px rgba(255, 140, 205, 0.45));
    }

    .star-btn {
      position: absolute;
      transform: translate(-50%, -50%);
      width: 58px;
      height: 58px;
      border-radius: 50%;
      border: none;
      background: transparent;
      cursor: pointer;
      display: grid;
      place-items: center;
      transition: transform 0.25s ease;
    }

    .star-btn:hover {
      transform: translate(-50%, -50%) scale(1.18);
    }

    .star-icon {
      font-size: 34px;
      line-height: 1;
      color: var(--gold);
      filter: drop-shadow(0 0 12px rgba(255, 226, 154, 0.85));
      transition: transform 0.3s ease, filter 0.3s ease, color 0.3s ease;
    }

    .star-btn.opened .star-icon {
      color: #ff85c2;
      filter: drop-shadow(0 0 18px rgba(255, 111, 181, 1));
      transform: scale(1.08);
    }

    .star-check {
      position: absolute;
      top: 2px;
      right: 4px;
      width: 18px;
      height: 18px;
      border-radius: 50%;
      background: #ff5ca8;
      color: #fff;
      font-size: 11px;
      display: none;
      place-items: center;
      box-shadow: 0 0 10px rgba(255, 92, 168, 0.9);
    }

    .star-btn.opened .star-check {
      display: grid;
    }

    /* بطاقة الرسالة الختامية */
    .finale {
      display: none;
      background: linear-gradient(145deg, rgba(255, 111, 181, 0.18), rgba(184, 77, 255, 0.16));
      border: 1px solid rgba(255, 182, 222, 0.4);
      border-radius: 26px;
      padding: 28px 24px;
      text-align: center;
      margin-bottom: 24px;
      box-shadow: 0 20px 55px rgba(255, 92, 168, 0.22);
      animation: popIn 0.5s ease;
    }

    .finale.show {
      display: block;
    }

    @keyframes popIn {
      from { opacity: 0; transform: scale(0.94); }
      to { opacity: 1; transform: scale(1); }
    }

    .finale h3 {
      font-size: 24px;
      margin-bottom: 10px;
      color: #ffd6ec;
    }

    .finale p {
      color: var(--text);
      line-height: 1.8;
      font-size: 16px;
    }

    /* قسم التصويت */
    .vote-card {
      background: var(--glass);
      border: 1px solid var(--glass-border);
      backdrop-filter: blur(16px);
      border-radius: 26px;
      padding: 28px 22px;
      text-align: center;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.35);
    }

    .vote-card h3 {
      font-size: 23px;
      color: #ffe2f2;
      margin-bottom: 8px;
    }

    .vote-card p.vote-sub {
      color: var(--muted);
      font-size: 14px;
      margin-bottom: 20px;
    }

    .vote-actions {
      display: flex;
      justify-content: center;
      gap: 14px;
      flex-wrap: wrap;
    }

    .btn-yes {
      padding: 13px 32px;
      border: none;
      border-radius: 16px;
      font-size: 17px;
      font-weight: 700;
      color: #fff;
      cursor: pointer;
      background: linear-gradient(135deg, #ff4fa3, #ff85c2);
      box-shadow: 0 10px 26px rgba(255, 79, 163, 0.4);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-yes:hover {
      transform: translateY(-2px) scale(1.03);
    }

    .btn-no {
      padding: 13px 28px;
      border-radius: 16px;
      font-size: 16px;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.22);
      transition: transform 0.2s ease, background 0.2s ease;
    }

    .vote-result {
      margin-top: 18px;
      min-height: 28px;
      font-size: 17px;
      font-weight: 600;
      color: #ffd1ea;
      line-height: 1.7;
    }

    /* نافذة قراءة جملة النجمة */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(6, 3, 14, 0.72);
      backdrop-filter: blur(8px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 20;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      width: 100%;
      max-width: 430px;
      background: linear-gradient(160deg, rgba(44, 18, 66, 0.96), rgba(20, 10, 36, 0.98));
      border: 1px solid rgba(255, 166, 214, 0.35);
      border-radius: 26px;
      padding: 30px 24px;
      text-align: center;
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.6), 0 0 36px rgba(255, 111, 181, 0.25);
      animation: popIn 0.32s ease;
    }

    .modal-star {
      font-size: 42px;
      color: var(--gold);
      filter: drop-shadow(0 0 14px rgba(255, 226, 154, 0.9));
      margin-bottom: 8px;
    }

    .modal-title {
      font-size: 15px;
      color: var(--pink-soft);
      margin-bottom: 12px;
    }

    .modal-text {
      font-size: 20px;
      line-height: 1.85;
      color: #fff;
      margin-bottom: 24px;
    }

    .btn-close {
      padding: 11px 28px;
      border: none;
      border-radius: 14px;
      font-size: 15px;
      font-weight: 700;
      color: #fff;
      cursor: pointer;
      background: linear-gradient(135deg, #ff5ca8, #9d5cff);
    }

    /* قلوب متطايرة عند التصويت بنعم */
    .floating-heart {
      position: fixed;
      bottom: -30px;
      pointer-events: none;
      z-index: 30;
      animation: floatUp var(--d, 3.2s) linear forwards;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(0.8); opacity: 1; }
      100% { transform: translateY(-108vh) scale(1.35); opacity: 0; }
    }
  </style>
</head>
<body>
  <div class="sky-bg" id="skyBg"></div>

  <!-- بوابة كلمة السر -->
  <section class="gate" id="gate">
    <div class="card" id="gateCard">
      <div class="badge">سماء خاصة لـ Yara 💗</div>
      <h1>Yara 💗</h1>
      <p class="subtitle">أدخلي الرقم السري لفتح عالمج الخاص واكتشاف النجوم العشر.</p>
      <form id="pinForm">
        <input
          type="password"
          inputmode="numeric"
          maxlength="4"
          class="pin-input"
          id="pinInput"
          placeholder="••••"
          autocomplete="off"
          required
        />
        <button type="submit" class="btn-primary">افتحي النجوم ✨</button>
      </form>
      <div class="error-msg" id="errorMsg"></div>
    </div>
  </section>

  <!-- عالم النجوم -->
  <main class="universe" id="universe">
    <header class="header">
      <h2>سماء Yara 💗</h2>
      <p>اضغطي على كل نجمة في القلب واقرأي اللي بقلبي لج</p>
      <div class="progress-wrap">
        <div class="counter-pill" id="counterPill">0 / 10 نجوم مفتوحة</div>
      </div>
    </header>

    <div class="heart-stage" id="heartStage">
      <svg class="constellation-svg" viewBox="0 0 100 100" id="constellationSvg"></svg>
    </div>

    <section class="finale" id="finaleBox">
      <h3>فتحتي كل النجوم العشر 💗</h3>
      <p>كل نجمة من هذول جزء صغير من محبتي لج يا يارا، وأتمنى يظل قلبنا دايم قريب ومليان خير.</p>
    </section>

    <section class="vote-card">
      <h3>تكملين معاي حياتج؟</h3>
      <p class="vote-sub">اختاري جوابج بكل صراحة 💗</p>
      <div class="vote-actions">
        <button type="button" class="btn-yes" id="btnYes">نعم 💗</button>
        <button type="button" class="btn-no" id="btnNo">لا</button>
      </div>
      <div class="vote-result" id="voteResult"></div>
    </section>
  </main>

  <!-- نافذة عرض جملة النجمة -->
  <div class="modal-backdrop" id="modalBackdrop" role="dialog" aria-modal="true">
    <div class="modal">
      <div class="modal-star">✦</div>
      <div class="modal-title" id="modalTitle">النجمة 1</div>
      <p class="modal-text" id="modalText"></p>
      <button type="button" class="btn-close" id="btnCloseModal">إغلاق</button>
    </div>
  </div>

  <script>
    const PASSWORD = "1802";

    const STAR_MESSAGES = [
      { title: "النجمة 1", text: "اول مره تكلمنا مع بعض كان في شعور معاج و ليلحين موجود لين ماصرتي اقرب شخص لي" },
      { title: "النجمة 2", text: "كل مايرجع الزمن باختارج لي اخر يوم بحياتي" },
      { title: "النجمة 3", text: "احبج يارا يا اجمل صديقه و حبيبه بالدنيا كلها" },
      { title: "النجمة 4", text: "ضحكتج تسوى الدنيا ومافيها احبج" },
      { title: "النجمة 5", text: "صح مشاكلنا وايد بس والله احبج حتى مع المشاكل اتمنى نتخاطها كلها احبج" },
      { title: "النجمة 6", text: "ليلحين استانس لما اشوف مسج منج جنه اول مره نكلم بعض" },
      { title: "النجمة 7", text: "وجودج بحياتي من اجمل الاشياء الي صارت لي" },
      { title: "النجمة 8", text: "اتمنى اكون الشخص الي ترتاحين معاه و تقدرين تكونين على طبيعتج" },
      { title: "النجمة 9", text: "حتى لو مر علينا اكثر من يوم صعب اتمنى نتخطاه و نكون مع بعض" },
      { title: "النجمة 10", text: "اتمنى كل ماتحسين انه الدنيا مو حلوه تذكري انه في شخص يحبج" }
    ];

    // إحداثيات 10 نجوم مرتبة على شكل قلب (نسب مئوية x, y)
    const HEART_POINTS = [
      { x: 50, y: 27 },
      { x: 35, y: 15 },
      { x: 18, y: 21 },
      { x: 13, y: 40 },
      { x: 24, y: 60 },
      { x: 50, y: 86 },
      { x: 76, y: 60 },
      { x: 87, y: 40 },
      { x: 82, y: 21 },
      { x: 65, y: 15 }
    ];

    const openedStars = new Set();

    // إنشاء نجوم الخلفية
    const skyBg = document.getElementById("skyBg");
    for (let i = 0; i < 65; i++) {
      const s = document.createElement("span");
      s.className = "bg-star";
      const size = Math.random() * 2.6 + 1;
      s.style.width = size + "px";
      s.style.height = size + "px";
      s.style.left = Math.random() * 100 + "%";
      s.style.top = Math.random() * 100 + "%";
      s.style.setProperty("--dur", (Math.random() * 4 + 2.5).toFixed(1) + "s");
      s.style.animationDelay = (Math.random() * 4).toFixed(1) + "s";
      skyBg.appendChild(s);
    }

    // التحقق من كلمة السر
    const pinForm = document.getElementById("pinForm");
    const pinInput = document.getElementById("pinInput");
    const errorMsg = document.getElementById("errorMsg");
    const gate = document.getElementById("gate");
    const gateCard = document.getElementById("gateCard");
    const universe = document.getElementById("universe");

    pinForm.addEventListener("submit", (e) => {
      e.preventDefault();
      if (pinInput.value.trim() === PASSWORD) {
        errorMsg.textContent = "";
        gate.classList.add("hidden");
        setTimeout(() => {
          gate.style.display = "none";
          universe.classList.add("active");
          renderHeartStars();
        }, 420);
      } else {
        errorMsg.textContent = "الرقم السري مو صحيح، جربي مرة ثانية";
        gateCard.classList.remove("shake");
        void gateCard.offsetWidth;
        gateCard.classList.add("shake");
        pinInput.value = "";
        pinInput.focus();
      }
    });

    // رسم خطوط القلب والنجوم الـ 10
    const heartStage = document.getElementById("heartStage");
    const svg = document.getElementById("constellationSvg");
    const counterPill = document.getElementById("counterPill");
    const finaleBox = document.getElementById("finaleBox");

    function renderHeartStars() {
      if (heartStage.querySelector(".star-btn")) return;

      for (let i = 0; i < HEART_POINTS.length; i++) {
        const a = HEART_POINTS[i];
        const b = HEART_POINTS[(i + 1) % HEART_POINTS.length];
        const line = document.createElementNS("http://www.w3.org/2000/svg", "line");
        line.setAttribute("x1", a.x);
        line.setAttribute("y1", a.y);
        line.setAttribute("x2", b.x);
        line.setAttribute("y2", b.y);
        line.setAttribute("stroke", "rgba(255, 166, 214, 0.35)");
        line.setAttribute("stroke-width", "0.65");
        line.setAttribute("stroke-dasharray", "1.6 1.6");
        svg.appendChild(line);
      }

      HEART_POINTS.forEach((pt, idx) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "star-btn";
        btn.style.left = pt.x + "%";
        btn.style.top = pt.y + "%";
        btn.setAttribute("aria-label", STAR_MESSAGES[idx].title);
        btn.innerHTML = `<span class="star-icon">★</span><span class="star-check">✓</span>`;
        btn.addEventListener("click", () => openStar(idx, btn));
        heartStage.appendChild(btn);
      });
    }

    // نافذة الرسالة
    const modalBackdrop = document.getElementById("modalBackdrop");
    const modalTitle = document.getElementById("modalTitle");
    const modalText = document.getElementById("modalText");
    const btnCloseModal = document.getElementById("btnCloseModal");

    function openStar(idx, btn) {
      openedStars.add(idx);
      btn.classList.add("opened");
      counterPill.textContent = `${openedStars.size} / 10 نجوم مفتوحة`;

      if (openedStars.size === STAR_MESSAGES.length) {
        finaleBox.classList.add("show");
      }

      modalTitle.textContent = STAR_MESSAGES[idx].title;
      modalText.textContent = STAR_MESSAGES[idx].text;
      modalBackdrop.classList.add("open");
    }

    btnCloseModal.addEventListener("click", () => modalBackdrop.classList.remove("open"));
    modalBackdrop.addEventListener("click", (e) => {
      if (e.target === modalBackdrop) modalBackdrop.classList.remove("open");
    });

    // التصويت
    const btnYes = document.getElementById("btnYes");
    const btnNo = document.getElementById("btnNo");
    const voteResult = document.getElementById("voteResult");
    let noClicks = 0;

    btnYes.addEventListener("click", () => {
      voteResult.textContent = "أحلى قرار بالدنيا 💗 الله يخليج لي ولا يحرمني منج.";
      spawnHearts(26);
    });

    btnNo.addEventListener("click", () => {
      noClicks++;
      const messages = [
        "متأكدة؟ جربي تفكرين مرة ثانية 🥺💗",
        "الزر مو راضي يقتنع، جربي تضغطين نعم ✨",
        "ترى قلبي اختارج من زمان 💗"
      ];
      voteResult.textContent = messages[Math.min(noClicks - 1, messages.length - 1)];
      const shiftX = (Math.random() * 60 - 30).toFixed(0);
      const shiftY = (Math.random() * 24 - 12).toFixed(0);
      btnNo.style.transform = `translate(${shiftX}px, ${shiftY}px)`;
    });

    function spawnHearts(count) {
      const emojis = ["💗", "💖", "✨", "🩷", "💕"];
      for (let i = 0; i < count; i++) {
        const h = document.createElement("span");
        h.className = "floating-heart";
        h.textContent = emojis[i % emojis.length];
        h.style.left = Math.random() * 100 + "vw";
        h.style.fontSize = (Math.random() * 18 + 18) + "px";
        h.style.setProperty("--d", (Math.random() * 2 + 2.4).toFixed(1) + "s");
        document.body.appendChild(h);
        setTimeout(() => h.remove(), 4600);
      }
    }
  </script>
</body>
</html>
