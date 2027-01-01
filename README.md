[Uploading tr_c_nghi_m_ti_ng_h_n_seoul_1a.html…]()
<!DOCTYPE html>
<html lang="vi" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trắc Nghiệm Từ Vựng Tiếng Hàn Seoul 1A</title>
  <!-- Google Fonts supporting Vietnamese & Korean -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* ================================
       CSS Variables & Theme Tokens
       ================================ */
    :root {
      --bg: #f4f7fb;
      --bg-card: #ffffff;
      --bg-elevated: #f8fafc;
      --bg-hover: #eef2ff;
      --text: #0f172a;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --primary-soft: #eff6ff;
      --success: #16a34a;
      --success-bg: #dcfce7;
      --success-border: #86efac;
      --danger: #dc2626;
      --danger-bg: #fee2e2;
      --danger-border: #fca5a5;
      --warning: #d97706;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06);
      --shadow-md: 0 10px 25px -5px rgba(15, 23, 42, 0.08), 0 4px 10px -6px rgba(15, 23, 42, 0.05);
      --radius: 16px;
      --radius-sm: 12px;
      --transition: 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    }

    [data-theme="dark"] {
      --bg: #0b1120;
      --bg-card: #131c31;
      --bg-elevated: #1b2742;
      --bg-hover: #1e2d4f;
      --text: #f1f5f9;
      --text-muted: #94a3b8;
      --border: #263554;
      --primary: #3b82f6;
      --primary-hover: #60a5fa;
      --primary-soft: rgba(59, 130, 246, 0.16);
      --success: #22c55e;
      --success-bg: rgba(34, 197, 94, 0.18);
      --success-border: rgba(34, 197, 94, 0.5);
      --danger: #ef4444;
      --danger-bg: rgba(239, 68, 68, 0.18);
      --danger-border: rgba(239, 68, 68, 0.5);
      --warning: #f59e0b;
      --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.3);
      --shadow-md: 0 12px 28px -6px rgba(0, 0, 0, 0.45);
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--bg);
      color: var(--text);
      font-family: 'Plus Jakarta Sans', 'Noto Sans KR', system-ui, -apple-system, sans-serif;
      line-height: 1.5;
      min-height: 100vh;
      transition: background-color var(--transition), color var(--transition);
    }

    .kr {
      font-family: 'Noto Sans KR', 'Plus Jakarta Sans', sans-serif;
    }

    /* ================================
       Header
       ================================ */
    .app-header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: var(--bg-card);
      border-bottom: 1px solid var(--border);
      backdrop-filter: blur(8px);
      box-shadow: var(--shadow-sm);
    }

    .header-inner {
      max-width: 960px;
      margin: 0 auto;
      padding: 12px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
      user-select: none;
    }

    .brand-badge {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      background: linear-gradient(135deg, #2563eb, #4f46e5);
      color: #fff;
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 1rem;
      letter-spacing: -0.5px;
      flex-shrink: 0;
    }

    .brand-text h1 {
      margin: 0;
      font-size: 1.05rem;
      font-weight: 800;
      line-height: 1.2;
    }

    .brand-text span {
      font-size: 0.78rem;
      color: var(--text-muted);
      font-weight: 500;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .icon-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 9px 14px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--bg-elevated);
      color: var(--text);
      font-family: inherit;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: all var(--transition);
    }

    .icon-btn:hover {
      background: var(--bg-hover);
      border-color: var(--primary);
      color: var(--primary);
    }

    /* ================================
       Main Container & Screens
       ================================ */
    .container {
      max-width: 960px;
      margin: 0 auto;
      padding: 24px 16px 60px;
    }

    .screen {
      display: none;
      animation: fadeIn 0.25s ease;
    }

    .screen.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ================================
       Home Screen
       ================================ */
    .hero {
      text-align: center;
      margin-bottom: 24px;
    }

    .hero h2 {
      margin: 0 0 8px;
      font-size: 1.7rem;
      font-weight: 800;
      letter-spacing: -0.02em;
    }

    .hero p {
      margin: 0;
      color: var(--text-muted);
      font-size: 0.96rem;
    }

    .settings-bar {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px 20px;
      margin-bottom: 24px;
      box-shadow: var(--shadow-sm);
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 16px;
      align-items: center;
    }

    .setting-group label.group-title {
      display: block;
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-muted);
      margin-bottom: 8px;
    }

    .segmented {
      display: flex;
      background: var(--bg-elevated);
      padding: 4px;
      border-radius: 10px;
      border: 1px solid var(--border);
      gap: 4px;
    }

    .segmented button {
      flex: 1;
      border: none;
      background: transparent;
      color: var(--text-muted);
      padding: 8px 10px;
      border-radius: 7px;
      font-family: inherit;
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
      transition: all var(--transition);
      white-space: nowrap;
    }

    .segmented button.active {
      background: var(--primary);
      color: #fff;
      box-shadow: 0 2px 6px rgba(37, 99, 235, 0.3);
    }

    .toggle-row {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      user-select: none;
    }

    .toggle-row input {
      width: 18px;
      height: 18px;
      accent-color: var(--primary);
      cursor: pointer;
    }

    /* Lesson Cards Grid */
    .lesson-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 16px;
    }

    .lesson-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      cursor: pointer;
      transition: all var(--transition);
      display: flex;
      flex-direction: column;
      gap: 10px;
      text-align: left;
      box-shadow: var(--shadow-sm);
    }

    .lesson-card:hover {
      border-color: var(--primary);
      transform: translateY(-3px);
      box-shadow: var(--shadow-md);
    }

    .lesson-card.all-card {
      grid-column: 1 / -1;
      background: linear-gradient(135deg, rgba(37, 99, 235, 0.1), rgba(79, 70, 229, 0.12));
      border-color: rgba(37, 99, 235, 0.35);
      flex-direction: row;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
    }

    .lesson-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      width: 100%;
    }

    .lesson-pill {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      background: var(--primary-soft);
      color: var(--primary);
    }

    .lesson-count {
      font-size: 0.78rem;
      color: var(--text-muted);
      font-weight: 600;
    }

    .lesson-title {
      margin: 0;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text);
    }

    .lesson-desc {
      margin: 0;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .lesson-cta {
      margin-top: auto;
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--primary);
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }

    /* ================================
       Quiz Screen
       ================================ */
    .quiz-topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 16px;
    }

    .score-badges {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .badge {
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.84rem;
      font-weight: 700;
      border: 1px solid var(--border);
      background: var(--bg-card);
    }

    .badge.ok {
      color: var(--success);
      background: var(--success-bg);
      border-color: var(--success-border);
    }

    .badge.err {
      color: var(--danger);
      background: var(--danger-bg);
      border-color: var(--danger-border);
    }

    .progress-wrap {
      background: var(--border);
      height: 10px;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 20px;
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #2563eb, #6366f1);
      border-radius: 999px;
      transition: width 0.3s ease;
    }

    .quiz-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px 24px;
      box-shadow: var(--shadow-md);
    }

    .q-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      color: var(--text-muted);
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 16px;
    }

    .q-prompt {
      text-align: center;
      padding: 24px 12px;
      margin-bottom: 20px;
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
    }

    .q-prompt small {
      display: block;
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-bottom: 8px;
      font-weight: 600;
    }

    .q-word {
      font-size: clamp(1.8rem, 5vw, 2.6rem);
      font-weight: 800;
      color: var(--text);
      line-height: 1.3;
      word-break: break-word;
    }

    .options-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    @media (max-width: 600px) {
      .options-grid {
        grid-template-columns: 1fr;
      }
      .quiz-card {
        padding: 20px 16px;
      }
    }

    .option-btn {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 15px 16px;
      border-radius: var(--radius-sm);
      border: 2px solid var(--border);
      background: var(--bg-card);
      color: var(--text);
      font-family: inherit;
      font-size: 1rem;
      font-weight: 600;
      text-align: left;
      cursor: pointer;
      transition: all var(--transition);
      min-height: 60px;
    }

    .option-btn:hover:not(:disabled) {
      border-color: var(--primary);
      background: var(--bg-hover);
      transform: translateY(-1px);
    }

    .option-btn:disabled {
      cursor: default;
    }

    .opt-key {
      width: 30px;
      height: 30px;
      border-radius: 8px;
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      display: grid;
      place-items: center;
      font-size: 0.85rem;
      font-weight: 800;
      flex-shrink: 0;
      color: var(--text-muted);
    }

    .option-btn.correct {
      border-color: var(--success);
      background: var(--success-bg);
      color: var(--text);
    }

    .option-btn.correct .opt-key {
      background: var(--success);
      border-color: var(--success);
      color: #fff;
    }

    .option-btn.wrong {
      border-color: var(--danger);
      background: var(--danger-bg);
      color: var(--text);
    }

    .option-btn.wrong .opt-key {
      background: var(--danger);
      border-color: var(--danger);
      color: #fff;
    }

    .feedback-bar {
      margin-top: 18px;
      padding: 14px 16px;
      border-radius: var(--radius-sm);
      display: none;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      font-weight: 600;
      font-size: 0.94rem;
    }

    .feedback-bar.show {
      display: flex;
    }

    .feedback-bar.ok {
      background: var(--success-bg);
      border: 1px solid var(--success-border);
      color: var(--success);
    }

    .feedback-bar.err {
      background: var(--danger-bg);
      border: 1px solid var(--danger-border);
      color: var(--danger);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 11px 18px;
      border-radius: 10px;
      border: 1px solid transparent;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 700;
      cursor: pointer;
      transition: all var(--transition);
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
      transform: translateY(-1px);
    }

    .btn-outline {
      background: var(--bg-elevated);
      border-color: var(--border);
      color: var(--text);
    }

    .btn-outline:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    /* ================================
       Result Screen
       ================================ */
    .result-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 32px 24px;
      text-align: center;
      box-shadow: var(--shadow-md);
      margin-bottom: 24px;
    }

    .score-circle {
      width: 128px;
      height: 128px;
      border-radius: 50%;
      margin: 0 auto 16px;
      display: grid;
      place-items: center;
      background: var(--primary-soft);
      border: 6px solid var(--primary);
    }

    .score-circle strong {
      display: block;
      font-size: 2rem;
      font-weight: 800;
      line-height: 1.1;
      color: var(--primary);
    }

    .score-circle span {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--text-muted);
    }

    .result-stats {
      display: flex;
      justify-content: center;
      gap: 16px;
      flex-wrap: wrap;
      margin: 18px 0 24px;
    }

    .stat-box {
      min-width: 110px;
      padding: 12px 16px;
      border-radius: var(--radius-sm);
      background: var(--bg-elevated);
      border: 1px solid var(--border);
    }

    .stat-box strong {
      display: block;
      font-size: 1.35rem;
      font-weight: 800;
    }

    .stat-box span {
      font-size: 0.8rem;
      color: var(--text-muted);
      font-weight: 600;
    }

    .result-actions {
      display: flex;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    /* Review Section */
    .review-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 14px;
    }

    .review-header h3 {
      margin: 0;
      font-size: 1.15rem;
      font-weight: 800;
    }

    .review-list {
      display: grid;
      gap: 10px;
    }

    .review-item {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-left: 5px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 14px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    .review-item.ok {
      border-left-color: var(--success);
    }

    .review-item.err {
      border-left-color: var(--danger);
    }

    .review-q {
      font-size: 1.05rem;
      font-weight: 700;
    }

    .review-ans {
      font-size: 0.88rem;
      color: var(--text-muted);
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .review-ans .chosen-err {
      color: var(--danger);
      font-weight: 600;
    }

    .review-ans .right-ok {
      color: var(--success);
      font-weight: 700;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header class="app-header">
    <div class="header-inner">
      <div class="brand" id="btnHomeLogo" title="Về trang chọn bài">
        <div class="brand-badge kr">가</div>
        <div class="brand-text">
          <h1>Tiếng Hàn Seoul 1A</h1>
          <span>Trắc nghiệm từ vựng Bài 1 – 8</span>
        </div>
      </div>
      <div class="header-actions">
        <button class="icon-btn" id="themeToggle" aria-label="Chuyển chế độ sáng tối">
          <span id="themeIcon">🌙</span>
          <span id="themeLabel">Tối</span>
        </button>
      </div>
    </div>
  </header>

  <main class="container">
    <!-- ==================== HOME SCREEN ==================== -->
    <section id="homeScreen" class="screen active">
      <div class="hero">
        <h2>Luyện Tập Từ Vựng Seoul 1A</h2>
        <p>Chọn bài học bên dưới để bắt đầu làm trắc nghiệm. Câu hỏi và đáp án luôn được đảo ngẫu nhiên!</p>
      </div>

      <div class="settings-bar">
        <div class="setting-group">
          <label class="group-title">Chế độ hỏi</label>
          <div class="segmented" id="modeSegmented">
            <button type="button" data-mode="kr-vi" class="active">Hàn → Việt</button>
            <button type="button" data-mode="vi-kr">Việt → Hàn</button>
          </div>
        </div>

        <div class="setting-group">
          <label class="group-title">Số lượng câu hỏi</label>
          <div class="segmented" id="countSegmented">
            <button type="button" data-count="10">10 câu</button>
            <button type="button" data-count="20" class="active">20 câu</button>
            <button type="button" data-count="all">Tất cả</button>
          </div>
        </div>

        <div class="setting-group">
          <label class="group-title">Tùy chọn nhanh</label>
          <label class="toggle-row">
            <input type="checkbox" id="autoNextToggle" />
            Tự chuyển câu sau 1 giây
          </label>
        </div>
      </div>

      <div class="lesson-grid" id="lessonGrid"></div>
    </section>

    <!-- ==================== QUIZ SCREEN ==================== -->
    <section id="quizScreen" class="screen">
      <div class="quiz-topbar">
        <button type="button" class="btn btn-outline" id="btnBackHome">← Chọn bài khác</button>
        <div class="score-badges">
          <span class="badge" id="quizLessonBadge">Bài 1</span>
          <span class="badge ok" id="liveCorrect">✓ 0 đúng</span>
          <span class="badge err" id="liveWrong">✕ 0 sai</span>
        </div>
      </div>

      <div class="progress-wrap">
        <div class="progress-bar" id="progressBar"></div>
      </div>

      <div class="quiz-card">
        <div class="q-meta">
          <span id="qCounter">Câu 1 / 20</span>
          <span id="qModeLabel">Hàn → Việt</span>
        </div>

        <div class="q-prompt">
          <small id="qInstruction">Chọn nghĩa tiếng Việt đúng cho từ sau:</small>
          <div class="q-word kr" id="qWord">한국</div>
        </div>

        <div class="options-grid" id="optionsGrid"></div>

        <div class="feedback-bar" id="feedbackBar">
          <span id="feedbackText">Chính xác!</span>
          <button type="button" class="btn btn-primary" id="btnNext">Câu tiếp theo →</button>
        </div>
      </div>
    </section>

    <!-- ==================== RESULT SCREEN ==================== -->
    <section id="resultScreen" class="screen">
      <div class="result-card">
        <div class="score-circle">
          <div>
            <strong id="finalScore10">10</strong>
            <span id="finalPercent">100%</span>
          </div>
        </div>
        <h2 id="resultHeading" style="margin: 0 0 6px;">Xuất sắc!</h2>
        <p id="resultSub" style="margin: 0; color: var(--text-muted);"></p>

        <div class="result-stats">
          <div class="stat-box">
            <strong id="statTotal">20</strong>
            <span>Tổng số câu</span>
          </div>
          <div class="stat-box">
            <strong id="statCorrect" style="color: var(--success);">0</strong>
            <span>Câu đúng</span>
          </div>
          <div class="stat-box">
            <strong id="statWrong" style="color: var(--danger);">0</strong>
            <span>Câu sai</span>
          </div>
        </div>

        <div class="result-actions">
          <button type="button" class="btn btn-primary" id="btnRetry">↻ Làm lại bài này (Đảo câu mới)</button>
          <button type="button" class="btn btn-outline" id="btnResultHome">Chọn bài khác</button>
        </div>
      </div>

      <div class="review-header">
        <h3>Xem lại đáp án</h3>
        <div class="segmented" id="reviewFilter">
          <button type="button" data-filter="wrong" class="active">Chỉ câu sai</button>
          <button type="button" data-filter="all">Tất cả câu</button>
        </div>
      </div>

      <div class="review-list" id="reviewList"></div>
    </section>
  </main>

  <script>
    /* ================================
       Vocabulary Data (Seoul 1A: Bài 1–8)
       ================================ */
    const LESSONS = [
      {
        id: 1,
        name: "Bài 1",
        title: "Giới thiệu, Quốc gia & Nghề nghiệp",
        desc: "Chào hỏi, tên quốc gia, nghề nghiệp, thông tin cá nhân cơ bản.",
        words: [
          { kr: "한국", vi: "Hàn Quốc" },
          { kr: "베트남", vi: "Việt Nam" },
          { kr: "말레이시아", vi: "Malaysia" },
          { kr: "일본", vi: "Nhật Bản" },
          { kr: "미국", vi: "Mỹ" },
          { kr: "중국", vi: "Trung Quốc" },
          { kr: "태국", vi: "Thái Lan" },
          { kr: "호주", vi: "Úc" },
          { kr: "몽골", vi: "Mông Cổ" },
          { kr: "인도네시아", vi: "Indonesia" },
          { kr: "필리핀", vi: "Philippines" },
          { kr: "인도", vi: "Ấn Độ" },
          { kr: "영국", vi: "Anh" },
          { kr: "독일", vi: "Đức" },
          { kr: "프랑스", vi: "Pháp" },
          { kr: "러시아", vi: "Nga" },
          { kr: "학생", vi: "học sinh" },
          { kr: "회사원", vi: "nhân viên công ty" },
          { kr: "은행원", vi: "nhân viên ngân hàng" },
          { kr: "선생님", vi: "giáo viên" },
          { kr: "공무원", vi: "công chức" },
          { kr: "의사", vi: "bác sĩ" },
          { kr: "관광 가이드", vi: "hướng dẫn viên du lịch" },
          { kr: "주부", vi: "nội trợ" },
          { kr: "약사", vi: "dược sĩ" },
          { kr: "운전기사", vi: "tài xế lái xe" },
          { kr: "한국어", vi: "tiếng Hàn" },
          { kr: "국적", vi: "quốc tịch" },
          { kr: "이름", vi: "tên" },
          { kr: "이메일", vi: "thư điện tử, email" },
          { kr: "전화", vi: "điện thoại" },
          { kr: "주소", vi: "địa chỉ" },
          { kr: "직업", vi: "nghề nghiệp" },
          { kr: "학과", vi: "bộ môn, khoa" },
          { kr: "학번", vi: "mã số sinh viên" },
          { kr: "학생증", vi: "thẻ sinh viên" },
          { kr: "학교", vi: "trường học" },
          { kr: "대학교", vi: "trường đại học" },
          { kr: "대학생", vi: "sinh viên" },
          { kr: "안녕하세요", vi: "xin chào" },
          { kr: "안녕히 가세요", vi: "tạm biệt (đi về bình an)" },
          { kr: "안녕히 계세요", vi: "tạm biệt (ở lại bình an)" },
          { kr: "처음 뵙겠습니다", vi: "rất hân hạnh (lần đầu gặp mặt)" },
          { kr: "반갑습니다", vi: "rất vui được gặp" },
          { kr: "네", vi: "vâng" },
          { kr: "아니요", vi: "không" }
        ]
      },
      {
        id: 2,
        name: "Bài 2",
        title: "Trường học & Đồ vật",
        desc: "Địa điểm trong trường, nơi công cộng, đồ dùng học tập và chỉ từ.",
        words: [
          { kr: "도서관", vi: "thư viện" },
          { kr: "식당", vi: "nhà ăn, nhà hàng" },
          { kr: "호텔", vi: "khách sạn" },
          { kr: "극장", vi: "nhà hát, rạp chiếu phim" },
          { kr: "우체국", vi: "bưu điện" },
          { kr: "병원", vi: "bệnh viện" },
          { kr: "은행", vi: "ngân hàng" },
          { kr: "백화점", vi: "cửa hàng bách hóa" },
          { kr: "약국", vi: "hiệu thuốc" },
          { kr: "가게", vi: "cửa tiệm, cửa hàng" },
          { kr: "사무실", vi: "văn phòng" },
          { kr: "강의실", vi: "giảng đường" },
          { kr: "교실", vi: "phòng học" },
          { kr: "화장실", vi: "nhà vệ sinh" },
          { kr: "휴게실", vi: "phòng nghỉ" },
          { kr: "랩실", vi: "phòng lab" },
          { kr: "동아리방", vi: "phòng câu lạc bộ" },
          { kr: "체육관", vi: "nhà thi đấu thể thao" },
          { kr: "운동장", vi: "sân vận động" },
          { kr: "강당", vi: "hội trường lớn" },
          { kr: "학생 식당", vi: "nhà ăn sinh viên" },
          { kr: "세미나실", vi: "phòng hội thảo" },
          { kr: "서점", vi: "hiệu sách" },
          { kr: "텔레비전", vi: "ti vi" },
          { kr: "휴대전화", vi: "điện thoại di động" },
          { kr: "책상", vi: "bàn học" },
          { kr: "의자", vi: "cái ghế" },
          { kr: "칠판", vi: "bảng" },
          { kr: "문", vi: "cửa" },
          { kr: "창문", vi: "cửa sổ" },
          { kr: "시계", vi: "đồng hồ" },
          { kr: "가방", vi: "cặp sách" },
          { kr: "컴퓨터", vi: "máy vi tính" },
          { kr: "책", vi: "sách" },
          { kr: "공책", vi: "vở" },
          { kr: "사전", vi: "từ điển" },
          { kr: "지우개", vi: "cục tẩy" },
          { kr: "지도", vi: "bản đồ" },
          { kr: "펜", vi: "bút, viết" },
          { kr: "필통", vi: "hộp bút" },
          { kr: "여기", vi: "ở đây" },
          { kr: "거기", vi: "ở đó" },
          { kr: "저기", vi: "ở kia" },
          { kr: "이것", vi: "cái này" },
          { kr: "그것", vi: "cái đó" },
          { kr: "저것", vi: "cái kia" },
          { kr: "라디오", vi: "đài, radio" }
        ]
      },
      {
        id: 3,
        name: "Bài 3",
        title: "Sinh hoạt hàng ngày & Động từ / Tính từ",
        desc: "Các hoạt động thường nhật, tính từ miêu tả và địa điểm giải trí.",
        words: [
          { kr: "가다", vi: "đi" },
          { kr: "오다", vi: "đến" },
          { kr: "자다", vi: "ngủ" },
          { kr: "먹다", vi: "ăn" },
          { kr: "마시다", vi: "uống" },
          { kr: "이야기하다", vi: "nói chuyện" },
          { kr: "읽다", vi: "đọc" },
          { kr: "듣다", vi: "nghe" },
          { kr: "보다", vi: "nhìn, xem" },
          { kr: "일하다", vi: "làm việc" },
          { kr: "공부하다", vi: "học" },
          { kr: "운동하다", vi: "tập thể thao, vận động" },
          { kr: "쉬다", vi: "nghỉ ngơi" },
          { kr: "만나다", vi: "gặp gỡ" },
          { kr: "사다", vi: "mua" },
          { kr: "좋아하다", vi: "thích" },
          { kr: "크다", vi: "to, lớn" },
          { kr: "작다", vi: "nhỏ" },
          { kr: "많다", vi: "nhiều" },
          { kr: "적다", vi: "ít" },
          { kr: "좋다", vi: "tốt" },
          { kr: "나쁘다", vi: "xấu, tồi" },
          { kr: "재미있다", vi: "hay, thú vị" },
          { kr: "재미없다", vi: "không hay, chán" },
          { kr: "여행", vi: "du lịch" },
          { kr: "옷", vi: "quần áo" },
          { kr: "자주", vi: "thường xuyên" },
          { kr: "전화하다", vi: "gọi điện thoại" },
          { kr: "카페", vi: "quán cà phê" },
          { kr: "차", vi: "trà" },
          { kr: "커피", vi: "cà phê" },
          { kr: "빵", vi: "bánh mì" },
          { kr: "우유", vi: "sữa" },
          { kr: "영화", vi: "phim" },
          { kr: "음악", vi: "âm nhạc" },
          { kr: "친구", vi: "bạn bè" },
          { kr: "공원", vi: "công viên" },
          { kr: "노래", vi: "bài hát" },
          { kr: "산책하다", vi: "đi dạo" },
          { kr: "쇼핑하다", vi: "mua sắm" },
          { kr: "시내", vi: "nội thành, trung tâm" },
          { kr: "시장", vi: "chợ" },
          { kr: "식사하다", vi: "dùng bữa" },
          { kr: "신문", vi: "báo" },
          { kr: "아이스크림", vi: "kem" },
          { kr: "축구를 하다", vi: "đá bóng" }
        ]
      },
      {
        id: 4,
        name: "Bài 4",
        title: "Ngày tháng & Thời gian",
        desc: "Thứ trong tuần, ngày tháng năm, mốc thời gian và kế hoạch.",
        words: [
          { kr: "월요일", vi: "thứ hai" },
          { kr: "화요일", vi: "thứ ba" },
          { kr: "수요일", vi: "thứ tư" },
          { kr: "목요일", vi: "thứ năm" },
          { kr: "금요일", vi: "thứ sáu" },
          { kr: "토요일", vi: "thứ bảy" },
          { kr: "일요일", vi: "chủ nhật" },
          { kr: "년", vi: "năm" },
          { kr: "월", vi: "tháng" },
          { kr: "일", vi: "ngày" },
          { kr: "시", vi: "giờ" },
          { kr: "그저께", vi: "hôm kia" },
          { kr: "어제", vi: "hôm qua" },
          { kr: "오늘", vi: "hôm nay" },
          { kr: "내일", vi: "ngày mai" },
          { kr: "모레", vi: "ngày kia" },
          { kr: "작년", vi: "năm ngoái" },
          { kr: "올해", vi: "năm nay" },
          { kr: "내년", vi: "năm sau" },
          { kr: "지난달", vi: "tháng trước" },
          { kr: "이번 달", vi: "tháng này" },
          { kr: "다음 달", vi: "tháng sau" },
          { kr: "지난주", vi: "tuần trước" },
          { kr: "이번 주", vi: "tuần này" },
          { kr: "다음 주", vi: "tuần sau" },
          { kr: "강사", vi: "giảng viên" },
          { kr: "계획표", vi: "bảng kế hoạch" },
          { kr: "구경하다", vi: "ngắm, xem, tham quan" },
          { kr: "그리고", vi: "và" },
          { kr: "등산", vi: "việc leo núi" },
          { kr: "명절", vi: "ngày lễ" },
          { kr: "방학", vi: "kỳ nghỉ (học sinh)" },
          { kr: "언제", vi: "khi nào, bao giờ" },
          { kr: "지금", vi: "bây giờ" }
        ]
      },
      {
        id: 5,
        name: "Bài 5",
        title: "Đời sống thường nhật & Gia đình",
        desc: "Các thành viên trong gia đình, buổi trong ngày và sinh hoạt nhà.",
        words: [
          { kr: "가족", vi: "gia đình" },
          { kr: "부모님", vi: "bố mẹ" },
          { kr: "아버지", vi: "bố, cha" },
          { kr: "어머니", vi: "mẹ" },
          { kr: "형", vi: "anh trai (nam gọi)" },
          { kr: "오빠", vi: "anh trai (nữ gọi)" },
          { kr: "누나", vi: "chị gái (nam gọi)" },
          { kr: "언니", vi: "chị gái (nữ gọi)" },
          { kr: "동생", vi: "em (trai / gái)" },
          { kr: "할아버지", vi: "ông" },
          { kr: "할머니", vi: "bà" },
          { kr: "아침", vi: "buổi sáng" },
          { kr: "점심", vi: "buổi trưa" },
          { kr: "저녁", vi: "buổi tối" },
          { kr: "일어나다", vi: "thức dậy" },
          { kr: "씻다", vi: "rửa, tắm rửa" },
          { kr: "출근하다", vi: "đi làm" },
          { kr: "퇴근하다", vi: "tan làm" },
          { kr: "청소하다", vi: "dọn dẹp" },
          { kr: "빨래하다", vi: "giặt giũ" },
          { kr: "요리하다", vi: "nấu ăn" },
          { kr: "숙제하다", vi: "làm bài tập về nhà" },
          { kr: "세수하다", vi: "rửa mặt" },
          { kr: "샤워하다", vi: "tắm vòi sen" }
        ]
      },
      {
        id: 6,
        name: "Bài 6",
        title: "Ẩm thực & Mua sắm",
        desc: "Món ăn Hàn Quốc, trái cây, đồ uống, hương vị và giá cả.",
        words: [
          { kr: "김치", vi: "kim chi" },
          { kr: "불고기", vi: "thịt bò nướng Bulgogi" },
          { kr: "비빔밥", vi: "cơm trộn Bibimbap" },
          { kr: "냉면", vi: "mì lạnh" },
          { kr: "삼겹살", vi: "thịt ba chỉ nướng" },
          { kr: "떡볶이", vi: "bánh gạo cay" },
          { kr: "김밥", vi: "cơm cuộn rong biển" },
          { kr: "사과", vi: "quả táo" },
          { kr: "바나나", vi: "quả chuối" },
          { kr: "오렌지", vi: "quả cam" },
          { kr: "포도", vi: "quả nho" },
          { kr: "수박", vi: "dưa hấu" },
          { kr: "물", vi: "nước" },
          { kr: "주스", vi: "nước ép" },
          { kr: "콜라", vi: "coca" },
          { kr: "식당", vi: "nhà hàng" },
          { kr: "메뉴", vi: "thực đơn" },
          { kr: "주문하다", vi: "gọi món" },
          { kr: "맛있다", vi: "ngon" },
          { kr: "맛없다", vi: "không ngon" },
          { kr: "맵다", vi: "cay" },
          { kr: "달다", vi: "ngọt" },
          { kr: "짜다", vi: "mặn" },
          { kr: "쓰다", vi: "đắng" },
          { kr: "시다", vi: "chua" },
          { kr: "비싸다", vi: "đắt" },
          { kr: "싸다", vi: "rẻ" },
          { kr: "얼마", vi: "bao nhiêu (tiền)" },
          { kr: "원", vi: "Won (tiền Hàn)" }
        ]
      },
      {
        id: 7,
        name: "Bài 7",
        title: "Thời tiết & Bốn mùa",
        desc: "Xuân hạ thu đông, trạng thái thời tiết và trang phục theo mùa.",
        words: [
          { kr: "봄", vi: "mùa xuân" },
          { kr: "여름", vi: "mùa hè" },
          { kr: "가을", vi: "mùa thu" },
          { kr: "겨울", vi: "mùa đông" },
          { kr: "날씨", vi: "thời tiết" },
          { kr: "맑다", vi: "trong xanh, quang đãng" },
          { kr: "흐리다", vi: "âm u, nhiều mây" },
          { kr: "비가 오다", vi: "trời mưa" },
          { kr: "눈이 오다", vi: "tuyết rơi" },
          { kr: "바람이 불다", vi: "gió thổi" },
          { kr: "덥다", vi: "nóng" },
          { kr: "춥다", vi: "lạnh" },
          { kr: "따뜻하다", vi: "ấm áp" },
          { kr: "시원하다", vi: "mát mẻ" },
          { kr: "우산", vi: "ô, dù" },
          { kr: "선글라스", vi: "kính râm" },
          { kr: "코트", vi: "áo khoác dài" },
          { kr: "장갑", vi: "găng tay" },
          { kr: "목도리", vi: "khăn quàng cổ" },
          { kr: "계절", vi: "mùa" },
          { kr: "쌀쌀하다", vi: "se lạnh" },
          { kr: "구름", vi: "mây" }
        ]
      },
      {
        id: 8,
        name: "Bài 8",
        title: "Thời gian, Giao thông & Hẹn hò",
        desc: "Phương tiện đi lại, chỉ đường, vị trí và cuộc hẹn.",
        words: [
          { kr: "버스", vi: "xe buýt" },
          { kr: "지하철", vi: "tàu điện ngầm" },
          { kr: "택시", vi: "xe taxi" },
          { kr: "기차", vi: "tàu hỏa" },
          { kr: "비행기", vi: "máy bay" },
          { kr: "자전거", vi: "xe đạp" },
          { kr: "타다", vi: "đi, lên (xe)" },
          { kr: "내리다", vi: "xuống (xe)" },
          { kr: "갈아타다", vi: "chuyển tuyến" },
          { kr: "걸리다", vi: "mất (thời gian)" },
          { kr: "약", vi: "khoảng, chừng" },
          { kr: "약속", vi: "cuộc hẹn, lời hứa" },
          { kr: "기다리다", vi: "chờ đợi" },
          { kr: "늦다", vi: "muộn, trễ" },
          { kr: "빠르다", vi: "nhanh" },
          { kr: "멀다", vi: "xa" },
          { kr: "가깝다", vi: "gần" },
          { kr: "오른쪽", vi: "bên phải" },
          { kr: "왼쪽", vi: "bên trái" },
          { kr: "똑바로", vi: "đi thẳng" },
          { kr: "앞", vi: "phía trước" },
          { kr: "뒤", vi: "phía sau" },
          { kr: "옆", vi: "bên cạnh" },
          { kr: "위", vi: "phía trên" },
          { kr: "아래", vi: "phía dưới" }
        ]
      }
    ];

    /* ================================
       App State
       ================================ */
    const state = {
      mode: "kr-vi",        // "kr-vi" or "vi-kr"
      countPref: "20",      // "10", "20", "all"
      autoNext: false,
      selectedLessonId: 1,  // 1..8 or "all"
      questions: [],
      currentIndex: 0,
      correctCount: 0,
      wrongCount: 0,
      history: [],
      answered: false,
      autoNextTimer: null,
      reviewFilter: "wrong"
    };

    const ALL_WORDS = LESSONS.flatMap(l => l.words.map(w => ({ ...w, lesson: l.name })));

    /* ================================
       DOM Elements
       ================================ */
    const homeScreen = document.getElementById("homeScreen");
    const quizScreen = document.getElementById("quizScreen");
    const resultScreen = document.getElementById("resultScreen");
    const lessonGrid = document.getElementById("lessonGrid");

    const themeToggle = document.getElementById("themeToggle");
    const themeIcon = document.getElementById("themeIcon");
    const themeLabel = document.getElementById("themeLabel");

    const quizLessonBadge = document.getElementById("quizLessonBadge");
    const liveCorrect = document.getElementById("liveCorrect");
    const liveWrong = document.getElementById("liveWrong");
    const progressBar = document.getElementById("progressBar");
    const qCounter = document.getElementById("qCounter");
    const qModeLabel = document.getElementById("qModeLabel");
    const qInstruction = document.getElementById("qInstruction");
    const qWord = document.getElementById("qWord");
    const optionsGrid = document.getElementById("optionsGrid");
    const feedbackBar = document.getElementById("feedbackBar");
    const feedbackText = document.getElementById("feedbackText");
    const btnNext = document.getElementById("btnNext");

    /* ================================
       Utilities
       ================================ */
    // Fisher-Yates shuffle
    function shuffle(arr) {
      const a = arr.slice();
      for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [a[i], a[j]] = [a[j], a[i]];
      }
      return a;
    }

    function showScreen(screenEl) {
      clearTimeout(state.autoNextTimer);
      [homeScreen, quizScreen, resultScreen].forEach(s => s.classList.remove("active"));
      screenEl.classList.add("active");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    /* ================================
       Theme (Light / Dark Mode)
       ================================ */
    function applyTheme(theme) {
      document.documentElement.setAttribute("data-theme", theme);
      localStorage.setItem("seoul1a_theme", theme);
      if (theme === "dark") {
        themeIcon.textContent = "☀️";
        themeLabel.textContent = "Sáng";
      } else {
        themeIcon.textContent = "🌙";
        themeLabel.textContent = "Tối";
      }
    }

    const savedTheme = localStorage.getItem("seoul1a_theme") ||
      (window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");
    applyTheme(savedTheme);

    themeToggle.addEventListener("click", () => {
      const current = document.documentElement.getAttribute("data-theme");
      applyTheme(current === "dark" ? "light" : "dark");
    });

    /* ================================
       Home Screen Rendering
       ================================ */
    function renderLessons() {
      lessonGrid.innerHTML = "";

      // All lessons combined card
      const allCard = document.createElement("button");
      allCard.type = "button";
      allCard.className = "lesson-card all-card";
      allCard.innerHTML = `
        <div>
          <span class="lesson-pill">Ôn tập tổng hợp</span>
          <h3 class="lesson-title" style="margin-top: 8px;">Tất cả các bài (Bài 1 – Bài 8)</h3>
          <p class="lesson-desc">Trộn ngẫu nhiên từ vựng của toàn bộ giáo trình Tiếng Hàn Seoul 1A.</p>
        </div>
        <div style="text-align: right;">
          <div class="lesson-count" style="margin-bottom: 6px;">${ALL_WORDS.length} từ vựng</div>
          <span class="lesson-cta">Bắt đầu ôn tổng hợp →</span>
        </div>
      `;
      allCard.addEventListener("click", () => startQuiz("all"));
      lessonGrid.appendChild(allCard);

      // Individual lessons
      LESSONS.forEach(lesson => {
        const card = document.createElement("button");
        card.type = "button";
        card.className = "lesson-card";
        card.innerHTML = `
          <div class="lesson-top">
            <span class="lesson-pill">${lesson.name}</span>
            <span class="lesson-count">${lesson.words.length} từ</span>
          </div>
          <h3 class="lesson-title">${lesson.title}</h3>
          <p class="lesson-desc">${lesson.desc}</p>
          <span class="lesson-cta">Làm trắc nghiệm →</span>
        `;
        card.addEventListener("click", () => startQuiz(lesson.id));
        lessonGrid.appendChild(card);
      });
    }

    // Segmented controls
    document.querySelectorAll("#modeSegmented button").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("#modeSegmented button").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        state.mode = btn.dataset.mode;
      });
    });

    document.querySelectorAll("#countSegmented button").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("#countSegmented button").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        state.countPref = btn.dataset.count;
      });
    });

    document.getElementById("autoNextToggle").addEventListener("change", (e) => {
      state.autoNext = e.target.checked;
    });

    /* ================================
       Quiz Logic
       ================================ */
    function startQuiz(lessonId) {
      state.selectedLessonId = lessonId;
      state.currentIndex = 0;
      state.correctCount = 0;
      state.wrongCount = 0;
      state.history = [];
      state.answered = false;

      let pool = [];
      let label = "";
      if (lessonId === "all") {
        pool = ALL_WORDS.slice();
        label = "Tổng hợp (Bài 1–8)";
      } else {
        const found = LESSONS.find(l => l.id === lessonId);
        pool = found.words.slice();
        label = `${found.name}: ${found.title}`;
      }

      // Shuffle questions
      const shuffledPool = shuffle(pool);
      const limit = state.countPref === "all"
        ? shuffledPool.length
        : Math.min(parseInt(state.countPref, 10), shuffledPool.length);

      const selected = shuffledPool.slice(0, limit);

      // Build questions with 4 shuffled options
      state.questions = selected.map(word => {
        const distractors = shuffle(
          ALL_WORDS.filter(w => w.kr !== word.kr && w.vi !== word.vi)
        ).slice(0, 3);
        const options = shuffle([word, ...distractors]);
        return { word, options };
      });

      quizLessonBadge.textContent = label;
      qModeLabel.textContent = state.mode === "kr-vi" ? "Hàn → Việt" : "Việt → Hàn";
      updateLiveScore();
      showScreen(quizScreen);
      renderQuestion();
    }

    function updateLiveScore() {
      liveCorrect.textContent = `✓ ${state.correctCount} đúng`;
      liveWrong.textContent = `✕ ${state.wrongCount} sai`;
    }

    function renderQuestion() {
      clearTimeout(state.autoNextTimer);
      state.answered = false;
      feedbackBar.className = "feedback-bar";

      const total = state.questions.length;
      const q = state.questions[state.currentIndex];
      const pct = Math.round(((state.currentIndex) / total) * 100);
      progressBar.style.width = `${pct}%`;
      qCounter.textContent = `Câu ${state.currentIndex + 1} / ${total}`;

      if (state.mode === "kr-vi") {
        qInstruction.textContent = "Chọn nghĩa tiếng Việt đúng cho từ sau:";
        qWord.textContent = q.word.kr;
      } else {
        qInstruction.textContent = "Chọn từ tiếng Hàn đúng cho nghĩa sau:";
        qWord.textContent = q.word.vi;
      }

      const keys = ["A", "B", "C", "D"];
      optionsGrid.innerHTML = "";
      q.options.forEach((opt, idx) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "option-btn";
        const displayText = state.mode === "kr-vi" ? opt.vi : opt.kr;
        btn.innerHTML = `
          <span class="opt-key">${keys[idx]}</span>
          <span class="${state.mode === "vi-kr" ? "kr" : ""}">${displayText}</span>
        `;
        btn.addEventListener("click", () => handleAnswer(btn, opt, q.word));
        optionsGrid.appendChild(btn);
      });
    }

    function handleAnswer(clickedBtn, chosenOpt, correctWord) {
      if (state.answered) return;
      state.answered = true;

      const isCorrect = chosenOpt.kr === correctWord.kr;
      const buttons = Array.from(optionsGrid.querySelectorAll(".option-btn"));
      const q = state.questions[state.currentIndex];

      buttons.forEach((btn, idx) => {
        btn.disabled = true;
        if (q.options[idx].kr === correctWord.kr) {
          btn.classList.add("correct");
        }
      });

      if (isCorrect) {
        state.correctCount++;
        feedbackBar.className = "feedback-bar show ok";
        feedbackText.textContent = "✓ Chính xác! Tuyệt vời!";
      } else {
        state.wrongCount++;
        clickedBtn.classList.add("wrong");
        const correctAnswerText = state.mode === "kr-vi" ? correctWord.vi : correctWord.kr;
        feedbackBar.className = "feedback-bar show err";
        feedbackText.textContent = `✕ Chưa đúng! Đáp án đúng là: ${correctAnswerText}`;
      }

      state.history.push({
        prompt: state.mode === "kr-vi" ? correctWord.kr : correctWord.vi,
        chosen: state.mode === "kr-vi" ? chosenOpt.vi : chosenOpt.kr,
        correct: state.mode === "kr-vi" ? correctWord.vi : correctWord.kr,
        isCorrect
      });

      updateLiveScore();
      btnNext.textContent = state.currentIndex + 1 >= state.questions.length
        ? "Xem kết quả →"
        : "Câu tiếp theo →";

      if (state.autoNext) {
        state.autoNextTimer = setTimeout(goNext, 1000);
      }
    }

    function goNext() {
      clearTimeout(state.autoNextTimer);
      if (state.currentIndex + 1 >= state.questions.length) {
        progressBar.style.width = "100%";
        showResults();
      } else {
        state.currentIndex++;
        renderQuestion();
      }
    }

    btnNext.addEventListener("click", goNext);
    document.getElementById("btnBackHome").addEventListener("click", () => showScreen(homeScreen));
    document.getElementById("btnHomeLogo").addEventListener("click", () => showScreen(homeScreen));

    /* ================================
       Result Screen
       ================================ */
    function showResults() {
      const total = state.questions.length;
      const correct = state.correctCount;
      const wrong = state.wrongCount;
      const percent = Math.round((correct / total) * 100);
      const score10 = ((correct / total) * 10).toFixed(1).replace(/\.0$/, "");

      document.getElementById("finalScore10").textContent = score10;
      document.getElementById("finalPercent").textContent = `${percent}%`;
      document.getElementById("statTotal").textContent = total;
      document.getElementById("statCorrect").textContent = correct;
      document.getElementById("statWrong").textContent = wrong;

      const heading = document.getElementById("resultHeading");
      const sub = document.getElementById("resultSub");
      if (percent >= 90) {
        heading.textContent = "Xuất sắc! 🎉";
        sub.textContent = "Bạn đã nắm rất vững từ vựng bài này. Tiếp tục phát huy nhé!";
      } else if (percent >= 70) {
        heading.textContent = "Làm tốt lắm! 👍";
        sub.textContent = "Kết quả rất tích cực. Ôn lại vài câu sai bên dưới để đạt điểm tối đa!";
      } else if (percent >= 50) {
        heading.textContent = "Khá ổn! 💪";
        sub.textContent = "Bạn đã nhớ được hơn một nửa số từ. Thử làm lại để cải thiện nhé.";
      } else {
        heading.textContent = "Cố gắng lên! 📚";
        sub.textContent = "Đừng nản nhé! Xem lại các từ sai bên dưới rồi luyện tập thêm lần nữa.";
      }

      // Default review filter: wrong if any wrong answers, otherwise all
      state.reviewFilter = wrong > 0 ? "wrong" : "all";
      document.querySelectorAll("#reviewFilter button").forEach(b => {
        b.classList.toggle("active", b.dataset.filter === state.reviewFilter);
      });

      renderReview();
      showScreen(resultScreen);
    }

    function renderReview() {
      const listEl = document.getElementById("reviewList");
      const items = state.reviewFilter === "wrong"
        ? state.history.filter(h => !h.isCorrect)
        : state.history;

      if (items.length === 0) {
        listEl.innerHTML = `<div class="review-item ok"><div class="review-q">Bạn không làm sai câu nào cả! 🎉</div></div>`;
        return;
      }

      listEl.innerHTML = items.map(item => `
        <div class="review-item ${item.isCorrect ? "ok" : "err"}">
          <div class="review-q kr">${item.prompt}</div>
          <div class="review-ans">
            ${!item.isCorrect ? `<span class="chosen-err">Bạn chọn: ${item.chosen}</span>` : ""}
            <span class="right-ok">Đáp án đúng: ${item.correct}</span>
          </div>
        </div>
      `).join("");
    }

    document.querySelectorAll("#reviewFilter button").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("#reviewFilter button").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        state.reviewFilter = btn.dataset.filter;
        renderReview();
      });
    });

    document.getElementById("btnRetry").addEventListener("click", () => startQuiz(state.selectedLessonId));
    document.getElementById("btnResultHome").addEventListener("click", () => showScreen(homeScreen));

    // Initial render
    renderLessons();
  </script>
</body>
</html>
