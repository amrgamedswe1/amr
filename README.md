<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>رسالة من القلب</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-pink: #f8e8ec;
      --card-cream: #fff9fa;
      --white: #ffffff;
      --wine: #7d1532;
      --wine-dark: #570c21;
      --text: #2a141b;
      --muted: #7d5b65;
      --border: #edd7de;
      --err: #c62828;
      --err-bg: #fff1f2;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Cairo', sans-serif;
      background: linear-gradient(180deg, #fceef2 0%, var(--bg-pink) 100%);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
      padding: 24px 14px 110px;
      position: relative;
    }

    .bg-hearts {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .bg-heart {
      position: absolute;
      bottom: -40px;
      opacity: 0.22;
      animation: floatBg linear infinite;
    }

    @keyframes floatBg {
      0% { transform: translateY(0) scale(0.9); opacity: 0; }
      15% { opacity: 0.25; }
      85% { opacity: 0.2; }
      100% { transform: translateY(-110vh) scale(1.15); opacity: 0; }
    }

    .container {
      max-width: 540px;
      margin: 0 auto;
      position: relative;
      z-index: 2;
    }

    .lock-card, .letter-card {
      background: var(--card-cream);
      border: 1px solid var(--border);
      border-radius: 28px;
      padding: 26px 20px;
      box-shadow: 0 18px 45px rgba(125, 21, 50, 0.12);
    }

    .badge {
      display: inline-block;
      background: var(--white);
      color: var(--wine);
      border: 1px solid var(--border);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      margin: 0 auto 12px;
    }

    .header-center { text-align: center; }

    h1 {
      font-size: clamp(26px, 6vw, 34px);
      font-weight: 800;
      color: var(--wine-dark);
      line-height: 1.25;
      margin-bottom: 8px;
    }

    .subtitle {
      color: var(--muted);
      font-size: 14px;
      margin-bottom: 20px;
    }

    .envelope-wrap {
      background: #efe2e6;
      border-radius: 24px;
      padding: 22px 16px;
      margin-bottom: 18px;
    }

    .envelope {
      position: relative;
      background: var(--white);
      border-radius: 20px;
      padding: 58px 18px 26px;
      text-align: center;
      box-shadow: 0 12px 26px rgba(42, 20, 27, 0.08);
      overflow: hidden;
      transition: transform 0.6s ease, opacity 0.5s ease;
    }

    .envelope::before {
      content: "";
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 76px;
      background: #f6eff2;
      clip-path: polygon(0 0, 50% 100%, 100% 0);
      border-bottom: 1px solid var(--border);
    }

    .seal {
      position: relative;
      z-index: 2;
      width: 56px;
      height: 56px;
      margin: -34px auto 14px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #b5244c, var(--wine-dark));
      color: #fff;
      display: grid;
      place-items: center;
      font-size: 24px;
      box-shadow: 0 8px 18px rgba(87, 12, 33, 0.35);
    }

    .envelope-title {
      position: relative;
      z-index: 2;
      font-size: 19px;
      font-weight: 800;
      color: var(--wine-dark);
      margin-bottom: 6px;
    }

    .envelope-sub {
      position: relative;
      z-index: 2;
      font-size: 14px;
      color: var(--muted);
    }

    .envelope.open {
      transform: translateY(-18px) scale(0.96);
      opacity: 0;
      pointer-events: none;
    }

    .input-group { display: flex; flex-direction: column; gap: 12px; }

    input[type="text"] {
      width: 100%;
      padding: 15px 18px;
      border-radius: 16px;
      border: 1.5px solid var(--border);
      background: var(--white);
      font-family: inherit;
      font-size: 16px;
      text-align: center;
      outline: none;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    input[type="text"]:focus { border-color: var(--wine); }

    input[type="text"].wrong {
      border-color: var(--err);
      background: var(--err-bg);
      color: var(--err);
      animation: shake 0.36s ease;
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-8px); }
      40% { transform: translateX(8px); }
      60% { transform: translateX(-6px); }
      80% { transform: translateX(6px); }
    }

    .btn {
      width: 100%;
      padding: 15px 20px;
      border: none;
      border-radius: 16px;
      font-family: inherit;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.2s ease;
    }

    .btn:active { transform: scale(0.98); }

    .btn-primary {
      background: linear-gradient(135deg, var(--wine), var(--wine-dark));
      color: #fff;
      box-shadow: 0 10px 22px rgba(125, 21, 50, 0.25);
    }

    .hint {
      text-align: center;
      font-size: 13px;
      color: var(--muted);
      margin-top: 10px;
    }

    .error {
      text-align: center;
      color: var(--err);
      background: var(--err-bg);
      border: 1px solid #f5c2c7;
      border-radius: 12px;
      font-size: 14px;
      font-weight: 700;
      padding: 8px 12px;
      margin-top: 10px;
      display: none;
    }

    .error.show { display: block; }

    .letter-view { display: none; }
    .letter-view.active { display: block; animation: fadeIn 0.5s ease; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .counter-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      margin: 18px 0;
    }

    .counter-box {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 12px 6px;
      text-align: center;
    }

    .counter-num {
      font-size: 22px;
      font-weight: 800;
      color: var(--wine);
      display: block;
    }

    .counter-label { font-size: 12px; color: var(--muted); }

    .message-box {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 20px;
      font-size: 16px;
      line-height: 1.9;
      white-space: pre-line;
      margin-bottom: 18px;
    }

    .gallery-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .gallery-title { font-size: 18px; font-weight: 800; color: var(--wine-dark); }

    .pick-btn {
      background: var(--white);
      color: var(--wine);
      border: 1px solid var(--border);
      padding: 8px 12px;
      border-radius: 12px;
      font-family: inherit;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-bottom: 20px;
    }

    .photo-card {
      position: relative;
      aspect-ratio: 4 / 5;
      border-radius: 18px;
      overflow: hidden;
      background: #f2e4e8;
      border: 1px solid var(--border);
      cursor: pointer;
    }

    .photo-card img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .photo-missing {
      position: absolute;
      inset: 0;
      display: none;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 10px;
      text-align: center;
      font-size: 12px;
      color: var(--muted);
      background: #fff4f6;
    }

    .photo-card.missing .photo-missing { display: flex; }
    .photo-card.missing img { display: none; }

    .actions-box {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 20px;
      text-align: center;
    }

    .actions-box p {
      font-size: 15px;
      font-weight: 700;
      color: var(--wine-dark);
      margin-bottom: 14px;
    }

    .actions-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .btn-kiss {
      background: #ffe3ec;
      color: var(--wine-dark);
      border: 1px solid #f4bfd0;
    }

    .btn-heart {
      background: linear-gradient(135deg, #d92b5b, var(--wine-dark));
      color: #fff;
    }

    .tracker-box {
      margin-top: 16px;
      padding-top: 16px;
      border-top: 1px dashed var(--border);
      text-align: right;
    }

    .tracker-stats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 10px;
    }

    .stat-pill {
      background: var(--card-cream);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px;
      text-align: center;
      font-size: 13px;
      font-weight: 700;
      color: var(--wine-dark);
    }

    .stat-pill span {
      display: block;
      font-size: 20px;
      color: var(--wine);
    }

    .tracker-status {
      font-size: 13px;
      color: var(--wine-dark);
      background: #fff3f6;
      border: 1px solid #f4bfd0;
      border-radius: 12px;
      padding: 9px 12px;
      margin-bottom: 10px;
      font-weight: 700;
    }

    .log-list {
      list-style: none;
      max-height: 140px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-bottom: 10px;
    }

    .log-item {
      font-size: 12px;
      background: var(--card-cream);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 7px 10px;
      display: flex;
      justify-content: space-between;
      gap: 8px;
    }

    .tracker-actions {
      display: grid;
      grid-template-columns: 2fr 1fr;
      gap: 8px;
    }

    .btn-mini {
      padding: 10px 12px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--white);
      color: var(--wine-dark);
      font-family: inherit;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }

    .burst-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 50;
      overflow: hidden;
    }

    .burst-item {
      position: absolute;
      bottom: -50px;
      animation: burstUp var(--dur, 3.2s) ease-out forwards;
    }

    @keyframes burstUp {
      0% { transform: translateY(0) scale(0.7) rotate(0deg); opacity: 0; }
      15% { opacity: 1; }
      100% { transform: translateY(-115vh) scale(1.35) rotate(22deg); opacity: 0; }
    }

    .toast {
      position: fixed;
      bottom: 22px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: var(--wine-dark);
      color: #fff;
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: 700;
      opacity: 0;
      pointer-events: none;
      z-index: 60;
      transition: all 0.25s ease;
    }

    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    .lightbox {
      position: fixed;
      inset: 0;
      background: rgba(20, 8, 13, 0.88);
      display: none;
      place-items: center;
      padding: 18px;
      z-index: 70;
    }

    .lightbox.open { display: grid; }
    .lightbox img { max-width: 100%; max-height: 85vh; border-radius: 18px; }
  </style>
</head>
<body>
  <div class="bg-hearts" id="bgHearts"></div>
  <div class="burst-layer" id="burstLayer"></div>
  <div class="toast" id="toast"></div>

  <div class="lightbox" id="lightbox" onclick="closeLightbox()">
    <img id="lightboxImg" src="" alt="صورة مكبرة" />
  </div>

  <main class="container">
    <section class="lock-card" id="lockView">
      <div class="header-center">
        <div class="badge">✨ مفاجأة معمولة مخصوص ليكي</div>
        <h1>عندي ليكي رسالة من القلب</h1>
        <p class="subtitle">اكتبي الكلمة السرية عشان الظرف يتفتح</p>
      </div>

      <div class="envelope-wrap">
        <div class="envelope" id="envelope">
          <div class="seal">♥</div>
          <div class="envelope-title">إلى حبيبتي وأغلى ناسي</div>
          <div class="envelope-sub">أكتر حد بحبه في حياتي ❤️</div>
        </div>
      </div>

      <div class="input-group">
        <input type="text" id="passwordInput" placeholder="اكتبي كلمة السر هنا..." autocomplete="off" />
        <button class="btn btn-primary" id="unlockBtn">افتحي الرسالة ✨</button>
      </div>

      <div class="error" id="errorMsg"></div>
      <div class="hint">كلمة واحدة بتعبر عن كل اللي في قلبي ❤️</div>
    </section>

    <section class="letter-view" id="letterView">
      <div class="letter-card">
        <div class="header-center">
          <div class="badge">من 29 مايو 2025</div>
          <h1>إلى أغلى إنسانة في حياتي</h1>
          <p class="subtitle">كل ثانية معاكي هي أحلى حاجة حصلتلي</p>
        </div>

        <div class="counter-grid">
          <div class="counter-box"><span class="counter-num" id="days">0</span><span class="counter-label">يوم</span></div>
          <div class="counter-box"><span class="counter-num" id="hours">0</span><span class="counter-label">ساعة</span></div>
          <div class="counter-box"><span class="counter-num" id="minutes">0</span><span class="counter-label">دقيقة</span></div>
          <div class="counter-box"><span class="counter-num" id="seconds">0</span><span class="counter-label">ثانية</span></div>
        </div>

        <div class="message-box" id="messageBox"></div>

        <div class="gallery-header">
          <h2 class="gallery-title">ذكرياتنا 📸</h2>
          <label class="pick-btn">
            اختيار صور من التلفون
            <input type="file" id="filePicker" accept="image/*" multiple hidden />
          </label>
        </div>

        <div class="gallery" id="gallery"></div>

        <div class="actions-box">
          <p>تحبي تبعتيلي إيه دلوقتي؟</p>
          <div class="actions-row">
            <button class="btn btn-kiss" id="kissBtn">ابعتي بوسة 💋</button>
            <button class="btn btn-heart" id="heartBtn">ابعتي قلب ❤️</button>
          </div>

          <div class="tracker-box">
            <div class="tracker-status" id="trackerStatus">لسه مفيش تفاعل متسجل النهاردة</div>
            <div class="tracker-stats">
              <div class="stat-pill"><span id="kissCount">0</span>بوسات 💋</div>
              <div class="stat-pill"><span id="heartCount">0</span>قلوب ❤️</div>
            </div>
            <ul class="log-list" id="logList"></ul>
            <div class="tracker-actions">
              <button class="btn-mini" id="copyReportBtn">نسخ التقرير ليك 📋</button>
              <button class="btn-mini" id="resetLogBtn">تصفير</button>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <script>
    const CONFIG = {
      password: "بحبك",
      startDate: "2025-05-29T00:00:00",
      message:
`إنتي أكتر حد بحبه في حياتي، والوجود جنبك بيخلي كل حاجة أهدى وأجمل.
عمري ما أتمنى إننا نسيب بعض في يوم من الأيام، مهما حصل ومهما عدّى بينا وقت.
شكراً على كل ضحكة، وكل لحظة، وكل ذكرى جميلة بنعملها سوا.`,
      photos: [
        "https://i.postimg.cc/3r9YRb9X/IMG-9465.jpg",
        "https://i.postimg.cc/9X1CMN1G/IMG-9473.jpg",
        "https://i.postimg.cc/KcQxzsQ8/IMG-9474.jpg",
        "https://i.postimg.cc/mZVBD6VL/IMG-9475.jpg",
        "https://i.postimg.cc/pVkRT1kV/IMG-9476.jpg",
        "https://i.postimg.cc/HW3dxP3J/IMG-9478.jpg",
        "https://i.postimg.cc/nVTpzwTf/IMG-9479.jpg"
      ],
      webhookUrl: ""
    };

    const STORAGE_KEY = "love_letter_reactions_v1";

    const lockView = document.getElementById("lockView");
    const letterView = document.getElementById("letterView");
    const envelope = document.getElementById("envelope");
    const passwordInput = document.getElementById("passwordInput");
    const errorMsg = document.getElementById("errorMsg");
    const messageBox = document.getElementById("messageBox");
    const gallery = document.getElementById("gallery");
    const burstLayer = document.getElementById("burstLayer");
    const toast = document.getElementById("toast");

    let wrongAttempts = 0;

    function showToast(text) {
      toast.textContent = text;
      toast.classList.add("show");
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => toast.classList.remove("show"), 2400);
    }

    function clearWrongState() {
      passwordInput.classList.remove("wrong");
      errorMsg.classList.remove("show");
      errorMsg.textContent = "";
    }

    function unlock() {
      const val = passwordInput.value.trim();
      if (val === CONFIG.password) {
        clearWrongState();
        envelope.classList.add("open");
        launchBurst(["❤️", "💖", "✨"], 28);
        setTimeout(() => {
          lockView.style.display = "none";
          letterView.classList.add("active");
          typeMessage(CONFIG.message);
        }, 550);
      } else {
        wrongAttempts += 1;
        passwordInput.classList.remove("wrong");
        void passwordInput.offsetWidth;
        passwordInput.classList.add("wrong");
        errorMsg.textContent = `❌ كلمة السر غلط (محاولة رقم ${wrongAttempts}) — جرّبي تاني`;
        errorMsg.classList.add("show");
        passwordInput.focus();
      }
    }

    document.getElementById("unlockBtn").addEventListener("click", unlock);
    passwordInput.addEventListener("input", clearWrongState);
    passwordInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter") unlock();
    });

    function typeMessage(text) {
      messageBox.textContent = "";
      let i = 0;
      const timer = setInterval(() => {
        messageBox.textContent += text[i];
        i++;
        if (i >= text.length) clearInterval(timer);
      }, 22);
    }

    function updateCounter() {
      const start = new Date(CONFIG.startDate).getTime();
      const diff = Math.max(0, Date.now() - start);
      document.getElementById("days").textContent = Math.floor(diff / 86400000);
      document.getElementById("hours").textContent = Math.floor((diff / 3600000) % 24);
      document.getElementById("minutes").textContent = Math.floor((diff / 60000) % 60);
      document.getElementById("seconds").textContent = Math.floor((diff / 1000) % 60);
    }
    updateCounter();
    setInterval(updateCounter, 1000);

    function renderGallery(srcs) {
      gallery.innerHTML = "";
      srcs.forEach((src, idx) => {
        const card = document.createElement("div");
        card.className = "photo-card";

        const img = document.createElement("img");
        img.src = src;
        img.alt = `ذكرى ${idx + 1}`;
        img.addEventListener("click", () => openLightbox(src));

        const missing = document.createElement("div");
        missing.className = "photo-missing";
        missing.textContent = `مش لاقي ${src}`;

        img.addEventListener("error", () => card.classList.add("missing"));

        card.appendChild(img);
        card.appendChild(missing);
        gallery.appendChild(card);
      });
    }
    renderGallery(CONFIG.photos);

    document.getElementById("filePicker").addEventListener("change", (e) => {
      const files = Array.from(e.target.files || []);
      if (!files.length) return;
      const urls = files.map((f) => URL.createObjectURL(f));
      renderGallery(urls);
      showToast("تم عرض الصور من التلفون 📸");
    });

    function openLightbox(src) {
      document.getElementById("lightboxImg").src = src;
      document.getElementById("lightbox").classList.add("open");
    }
    function closeLightbox() {
      document.getElementById("lightbox").classList.remove("open");
    }

    function launchBurst(emojis, count = 45) {
      for (let i = 0; i < count; i++) {
        const el = document.createElement("div");
        el.className = "burst-item";
        el.textContent = emojis[i % emojis.length];
        el.style.left = Math.random() * 100 + "%";
        el.style.fontSize = (22 + Math.random() * 24) + "px";
        el.style.setProperty("--dur", (2.4 + Math.random() * 1.8) + "s");
        el.style.animationDelay = (Math.random() * 0.6) + "s";
        burstLayer.appendChild(el);
        setTimeout(() => el.remove(), 4600);
      }
    }

    function loadReactions() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || { kisses: 0, hearts: 0, logs: [] };
      } catch {
        return { kisses: 0, hearts: 0, logs: [] };
      }
    }

    function renderReactions(state) {
      document.getElementById("kissCount").textContent = state.kisses;
      document.getElementById("heartCount").textContent = state.hearts;

      const status = document.getElementById("trackerStatus");
      const list = document.getElementById("logList");
      list.innerHTML = "";

      if (!state.logs.length) {
        status.textContent = "لسه مفيش تفاعل متسجل النهاردة";
        return;
      }

      const last = state.logs[0];
      status.textContent = `✅ عملت ${last.label} في ${last.time}`;

      state.logs.slice(0, 12).forEach((item) => {
        const li = document.createElement("li");
        li.className = "log-item";
        li.innerHTML = `<span>${item.label}</span><span>${item.time}</span>`;
        list.appendChild(li);
      });
    }

    async function sendReactionToOwner(payload) {
      if (!CONFIG.webhookUrl) return;
      try {
        await fetch(CONFIG.webhookUrl, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        });
      } catch {
        // تجاهل خطأ الشبكة حتى لا يعطل التجربة
      }
    }

    function recordReaction(type) {
      const state = loadReactions();
      const isKiss = type === "kiss";
      if (isKiss) state.kisses += 1;
      else state.hearts += 1;

      const time = new Date().toLocaleTimeString("ar-EG", { hour: "2-digit", minute: "2-digit", second: "2-digit" });
      const entry = { type, label: isKiss ? "بوسة 💋" : "قلب ❤️", time };
      state.logs.unshift(entry);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      renderReactions(state);

      sendReactionToOwner({
        event: entry.label,
        time,
        totalKisses: state.kisses,
        totalHearts: state.hearts
      });
    }

    renderReactions(loadReactions());

    document.getElementById("kissBtn").addEventListener("click", () => {
      launchBurst(["💋", "😘", "💕"], 50);
      recordReaction("kiss");
      showToast("اتسجلت بوسة 💋");
    });

    document.getElementById("heartBtn").addEventListener("click", () => {
      launchBurst(["❤️", "💖", "💘", "💗"], 55);
      recordReaction("heart");
      showToast("اتسجل قلب ❤️");
    });

    document.getElementById("copyReportBtn").addEventListener("click", async () => {
      const state = loadReactions();
      const last = state.logs[0] ? `${state.logs[0].label} (${state.logs[0].time})` : "لا يوجد";
      const report = `تقرير الرسالة:\nبوسات: ${state.kisses}\nقلوب: ${state.hearts}\nآخر تفاعل: ${last}`;
      try {
        await navigator.clipboard.writeText(report);
        showToast("اتنسخ التقرير 📋");
      } catch {
        showToast("انسخ من السجل مباشرة");
      }
    });

    document.getElementById("resetLogBtn").addEventListener("click", () => {
      const empty = { kisses: 0, hearts: 0, logs: [] };
      localStorage.setItem(STORAGE_KEY, JSON.stringify(empty));
      renderReactions(empty);
      showToast("تم التصفير");
    });

    const bgHearts = document.getElementById("bgHearts");
    for (let i = 0; i < 12; i++) {
      const h = document.createElement("div");
      h.className = "bg-heart";
      h.textContent = "♥";
      h.style.left = Math.random() * 100 + "%";
      h.style.fontSize = (16 + Math.random() * 18) + "px";
      h.style.color = "#b5244c";
      h.style.animationDuration = (9 + Math.random() * 8) + "s";
      h.style.animationDelay = (-Math.random() * 10) + "s";
      bgHearts.appendChild(h);
    }
  </script>
</body>
</html>