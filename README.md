<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Task Earning Pro - Full HTML</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card2: #111827;
      --text: #ffffff;
      --muted: #94a3b8;
      --primary: #38bdf8;
      --success: #22c55e;
      --danger: #ef4444;
      --warning: #f59e0b;
      --border: #334155;
    }

    body.light {
      --bg: #f1f5f9;
      --card: #ffffff;
      --card2: #e2e8f0;
      --text: #0f172a;
      --muted: #475569;
      --primary: #0284c7;
      --success: #16a34a;
      --danger: #dc2626;
      --warning: #d97706;
      --border: #cbd5e1;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      transition: .3s;
    }

    .container {
      max-width: 1250px;
      margin: auto;
      padding: 16px;
    }

    .header {
      background: linear-gradient(135deg, var(--card), var(--bg));
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 20px;
      margin-bottom: 18px;
    }

    .header-top {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      align-items: center;
    }

    .header h1 {
      color: var(--primary);
      font-size: 30px;
      margin-bottom: 8px;
    }

    .header p {
      color: var(--muted);
    }

    .controls {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn {
      border: none;
      padding: 10px 14px;
      border-radius: 10px;
      cursor: pointer;
      font-weight: bold;
      transition: .2s;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-primary { background: var(--primary); color: #00111a; }
    .btn-success { background: var(--success); color: white; }
    .btn-danger { background: var(--danger); color: white; }
    .btn-warning { background: var(--warning); color: white; }
    .btn-dark { background: var(--card2); color: var(--text); border: 1px solid var(--border); }

    .notice {
      background: rgba(56,189,248,.08);
      border-left: 4px solid var(--primary);
      border-radius: 12px;
      padding: 14px;
      color: var(--muted);
      margin-bottom: 18px;
    }

    .grid {
      display: grid;
      gap: 16px;
    }

    .stats {
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      margin-bottom: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 18px;
    }

    .stat-card {
      text-align: center;
    }

    .stat-card h2 {
      font-size: 28px;
      color: var(--primary);
      margin-bottom: 6px;
    }

    .stat-card p {
      color: var(--muted);
      font-size: 14px;
    }

    .section {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 18px;
      margin-bottom: 18px;
    }

    .section h3 {
      color: var(--primary);
      margin-bottom: 14px;
      font-size: 22px;
    }

    .task-list {
      display: grid;
      gap: 14px;
    }

    .task {
      background: var(--card2);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
    }

    .task h4 {
      margin-bottom: 8px;
      font-size: 18px;
    }

    .task p {
      color: var(--muted);
      font-size: 14px;
      margin-bottom: 12px;
    }

    .task-buttons {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .ad-box {
      margin-top: 14px;
      border: 2px dashed var(--primary);
      border-radius: 12px;
      padding: 16px;
      background: rgba(56,189,248,.04);
      color: var(--muted);
      text-align: center;
      overflow: auto;
    }

    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }

    .three-col {
      display: grid;
      grid-template-columns: 1.1fr 1fr 1fr;
      gap: 16px;
    }

    .form-grid {
      display: grid;
      gap: 12px;
    }

    input, select, textarea {
      width: 100%;
      padding: 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--card2);
      color: var(--text);
      outline: none;
      resize: vertical;
    }

    textarea {
      min-height: 110px;
    }

    .history-list, .admin-list {
      display: grid;
      gap: 10px;
    }

    .history-item, .admin-item {
      padding: 12px;
      border-radius: 12px;
      background: var(--card2);
      border: 1px solid var(--border);
      font-size: 14px;
    }

    .success-box, .error-box {
      padding: 12px;
      border-radius: 10px;
      margin-top: 10px;
      font-size: 14px;
    }

    .success-box {
      background: rgba(34,197,94,.12);
      color: #86efac;
      border: 1px solid rgba(34,197,94,.25);
    }

    .error-box {
      background: rgba(239,68,68,.12);
      color: #fecaca;
      border: 1px solid rgba(239,68,68,.25);
    }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: bold;
      margin-left: 6px;
    }

    .badge-success {
      background: rgba(34,197,94,.15);
      color: #86efac;
    }

    .badge-warning {
      background: rgba(245,158,11,.15);
      color: #fcd34d;
    }

    .footer {
      text-align: center;
      color: var(--muted);
      padding: 24px 10px;
      font-size: 14px;
    }

    .modal {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,.65);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 1000;
    }

    .modal-content {
      width: 100%;
      max-width: 430px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 20px;
    }

    .modal-content h3 {
      margin-bottom: 14px;
      color: var(--primary);
    }

    .close-row {
      display: flex;
      justify-content: flex-end;
      margin-top: 10px;
    }

    .small {
      font-size: 12px;
      color: var(--muted);
      margin-top: 6px;
    }

    .code-preview {
      white-space: pre-wrap;
      word-break: break-word;
      font-size: 12px;
      text-align: left;
    }

    @media (max-width: 1000px) {
      .three-col {
        grid-template-columns: 1fr;
      }
      .two-col {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 600px) {
      .header h1 {
        font-size: 24px;
      }
      .section h3 {
        font-size: 18px;
      }
      .task h4 {
        font-size: 16px;
      }
    }
  </style>
</head>
<body>

  <div class="container">

    <!-- Header -->
    <div class="header">
      <div class="header-top">
        <div>
          <h1 id="appTitle">💸 Task Earning Pro</h1>
          <p id="appDesc">Complete tasks, manage ads, earn coins, and use the admin demo panel.</p>
        </div>

        <div class="controls">
          <button class="btn btn-primary" onclick="openModal('loginModal')" id="loginBtn">Login</button>
          <button class="btn btn-success" onclick="openModal('registerModal')" id="registerBtn">Register</button>
          <button class="btn btn-dark" onclick="toggleLanguage()" id="langBtn">বাংলা</button>
          <button class="btn btn-warning" onclick="toggleTheme()" id="themeBtn">Light</button>
          <button class="btn btn-danger" onclick="toggleAdminPanel()" id="adminBtn">Admin</button>
        </div>
      </div>
    </div>

    <!-- Notice -->
    <div class="notice" id="noticeText">
      ⚠️ Full HTML demo with browser-saved admin settings. This is not server-side PHP/MySQL. Ads, rewards, and settings are saved in this browser only.
    </div>

    <!-- Stats -->
    <div class="grid stats">
      <div class="card stat-card">
        <h2 id="userCoins">0</h2>
        <p id="coinsLabel">Total Coins</p>
      </div>
      <div class="card stat-card">
        <h2 id="taskDone">0</h2>
        <p id="tasksLabel">Tasks Completed</p>
      </div>
      <div class="card stat-card">
        <h2 id="userBalance">৳0.00</h2>
        <p id="balanceLabel">Estimated Balance</p>
      </div>
      <div class="card stat-card">
        <h2 id="refCount">0</h2>
        <p id="refLabel">Referrals</p>
      </div>
    </div>

    <!-- Tasks -->
    <div class="section">
      <h3 id="taskSectionTitle">🔥 User Task Dashboard</h3>

      <div class="task-list">

        <div class="task">
          <h4 id="task1Title">📺 Adsterra Task</h4>
          <p id="task1Desc">Open Adsterra SmartLink or use banner area below.</p>
          <div class="task-buttons">
            <button class="btn btn-primary" onclick="openAdsterraTask()" id="task1Btn">Open Adsterra Task</button>
            <button class="btn btn-success" onclick="claimTaskReward('adsterra')" id="task1ClaimBtn">Claim Reward</button>
          </div>

          <div class="ad-box">
            <div id="adsterraBannerRender">
              <p id="adsterraBannerPlaceholder">👇 Adsterra Banner Code will appear here after admin save</p>
            </div>
          </div>
        </div>

        <div class="task">
          <h4 id="task2Title">🌍 Monetag Task</h4>
          <p id="task2Desc">Open Monetag SmartLink and claim reward after visit.</p>
          <div class="task-buttons">
            <button class="btn btn-success" onclick="openMonetagTask()" id="task2Btn">Open Monetag Task</button>
            <button class="btn btn-primary" onclick="claimTaskReward('monetag')" id="task2ClaimBtn">Claim Reward</button>
          </div>

          <div class="ad-box">
            <div id="monetagBannerRender">
              <p id="monetagBannerPlaceholder">👇 Monetag Banner / Native code will appear here after admin save</p>
            </div>
          </div>
        </div>

        <div class="task">
          <h4 id="task3Title">🎁 Daily Bonus</h4>
          <p id="task3Desc">Claim your daily bonus once every 24 hours.</p>
          <div class="task-buttons">
            <button class="btn btn-warning" onclick="claimDailyBonus()" id="task3Btn">Claim Bonus</button>
          </div>
        </div>

        <div class="task">
          <h4 id="task4Title">👥 Referral Bonus</h4>
          <p id="task4Desc">Add demo referral and earn bonus coins.</p>
          <div class="task-buttons">
            <button class="btn btn-success" onclick="addReferral()" id="task4Btn">Add Referral</button>
            <button class="btn btn-dark" onclick="copyReferralLink()" id="copyRefBtn">Copy Referral Link</button>
          </div>
          <div class="ad-box">
            <div id="refLinkBox" class="code-preview">https://yourdomain.com/?ref=SAGOR123</div>
          </div>
        </div>

      </div>
    </div>

    <!-- Withdraw + History -->
    <div class="two-col">
      <div class="section">
        <h3 id="withdrawTitle">💰 Withdrawal Request</h3>
        <div class="form-grid">
          <select id="method">
            <option value="Bkash">Bkash</option>
            <option value="Nagad">Nagad</option>
            <option value="Rocket">Rocket</option>
            <option value="Binance">Binance</option>
          </select>

          <input type="text" id="account" placeholder="Enter account number / wallet ID" />
          <input type="number" id="amount" placeholder="Enter withdrawal amount (BDT)" />

          <button class="btn btn-success" onclick="submitWithdraw()" id="withdrawBtn">Request Withdraw</button>

          <div id="withdrawMessage"></div>
        </div>
      </div>

      <div class="section">
        <h3 id="historyTitle">📜 Claim History</h3>
        <div class="history-list" id="historyList">
          <div class="history-item">No history yet.</div>
        </div>
      </div>
    </div>

    <!-- Admin Panel -->
    <div class="section" id="adminPanel" style="display:none;">
      <h3 id="adminTitle">🛠️ Full HTML Admin Panel</h3>

      <div class="grid stats" style="margin-bottom:16px;">
        <div class="card stat-card">
          <h2 id="adminUsers">1</h2>
          <p id="adminUsersLabel">Total Users</p>
        </div>
        <div class="card stat-card">
          <h2 id="adminTasks">0</h2>
          <p id="adminTasksLabel">Total Tasks</p>
        </div>
        <div class="card stat-card">
          <h2 id="adminWithdraws">0</h2>
          <p id="adminWithdrawsLabel">Withdraw Requests</p>
        </div>
        <div class="card stat-card">
          <h2 id="adminAds">0</h2>
          <p id="adminAdsLabel">Active Ads</p>
        </div>
      </div>

      <div class="three-col">

        <!-- Reward Settings -->
        <div class="card">
          <h3 id="rewardSettingsTitle" style="font-size:18px;">🎯 Reward Settings</h3>
          <div class="form-grid">
            <input type="number" id="rewardAdsterra" placeholder="Adsterra reward (coins)" />
            <input type="number" id="rewardMonetag" placeholder="Monetag reward (coins)" />
            <input type="number" id="rewardDaily" placeholder="Daily bonus (coins)" />
            <input type="number" id="rewardReferral" placeholder="Referral bonus (coins)" />
            <input type="number" id="minWithdraw" placeholder="Minimum withdraw (BDT)" />
            <input type="number" step="0.01" id="coinRate" placeholder="1 coin = ? BDT" />
            <button class="btn btn-success" onclick="saveRewardSettings()" id="saveRewardBtn">Save Reward Settings</button>
          </div>
        </div>

        <!-- Ad Settings -->
        <div class="card">
          <h3 id="adSettingsTitle" style="font-size:18px;">📢 Ad Settings</h3>
          <div class="form-grid">
            <input type="text" id="adsterraLinkInput" placeholder="Adsterra SmartLink URL" />
            <textarea id="adsterraBannerInput" placeholder="Paste Adsterra Banner / Script code here"></textarea>

            <input type="text" id="monetagLinkInput" placeholder="Monetag SmartLink URL" />
            <textarea id="monetagBannerInput" placeholder="Paste Monetag Banner / Native / Script code here"></textarea>

            <button class="btn btn-primary" onclick="saveAdSettings()" id="saveAdsBtn">Save Ad Settings</button>
          </div>
        </div>

        <!-- Site Settings -->
        <div class="card">
          <h3 id="siteSettingsTitle" style="font-size:18px;">⚙️ Site Settings</h3>
          <div class="form-grid">
            <input type="text" id="siteNameInput" placeholder="Site Name" />
            <select id="defaultLangInput">
              <option value="en">English</option>
              <option value="bn">Bangla</option>
            </select>
            <select id="currencyModeInput">
              <option value="both">Coins + BDT</option>
              <option value="coins">Coins Only</option>
              <option value="bdt">BDT Only</option>
            </select>

            <button class="btn btn-warning" onclick="saveSiteSettings()" id="saveSiteBtn">Save Site Settings</button>
            <button class="btn btn-danger" onclick="resetAllData()" id="resetAllBtn">Reset All Demo Data</button>
          </div>
        </div>

      </div>

      <div class="two-col" style="margin-top:16px;">
        <div class="card">
          <h3 id="withdrawRequestsTitle" style="font-size:18px;">💸 Withdraw Requests</h3>
          <div class="admin-list" id="adminList">
            <div class="admin-item">No withdraw requests yet.</div>
          </div>
        </div>

        <div class="card">
          <h3 id="adPreviewTitle" style="font-size:18px;">🧾 Saved Ad Preview</h3>

          <div class="ad-box">
            <strong id="previewAdsterraLabel">Adsterra SmartLink:</strong>
            <div id="previewAdsterraLink" class="code-preview">Not set</div>
          </div>

          <div class="ad-box">
            <strong id="previewMonetagLabel">Monetag SmartLink:</strong>
            <div id="previewMonetagLink" class="code-preview">Not set</div>
          </div>

          <div class="ad-box">
            <strong id="previewBannerLabel">Saved Script Info:</strong>
            <div id="previewBannerInfo" class="code-preview">No banner code saved yet.</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Extra Ads Area -->
    <div class="section">
      <h3 id="extraAdsTitle">📦 Extra Ad Render Zone</h3>

      <div class="ad-box" style="margin-bottom:12px;">
        <div id="extraAdsterraRender">
          <p id="extraAdsterraPlaceholder">👇 Extra Adsterra ad zone</p>
        </div>
      </div>

      <div class="ad-box">
        <div id="extraMonetagRender">
          <p id="extraMonetagPlaceholder">👇 Extra Monetag ad zone</p>
        </div>
      </div>
    </div>

    <div class="footer" id="footerText">
      © 2026 Task Earning Pro | Full HTML Demo by Sagor Vai 😎
    </div>
  </div>

  <!-- Login Modal -->
  <div class="modal" id="loginModal">
    <div class="modal-content">
      <h3 id="loginModalTitle">Login</h3>
      <div class="form-grid">
        <input type="text" id="loginUser" placeholder="Username / Email" />
        <input type="password" id="loginPass" placeholder="Password" />
        <button class="btn btn-primary" onclick="demoLogin()" id="loginSubmitBtn">Login Now</button>
      </div>
      <div class="close-row">
        <button class="btn btn-danger" onclick="closeModal('loginModal')" id="closeLoginBtn">Close</button>
      </div>
    </div>
  </div>

  <!-- Register Modal -->
  <div class="modal" id="registerModal">
    <div class="modal-content">
      <h3 id="registerModalTitle">Register</h3>
      <div class="form-grid">
        <input type="text" id="regName" placeholder="Full Name" />
        <input type="text" id="regUser" placeholder="Username" />
        <input type="password" id="regPass" placeholder="Password" />
        <button class="btn btn-success" onclick="demoRegister()" id="registerSubmitBtn">Create Account</button>
      </div>
      <div class="close-row">
        <button class="btn btn-danger" onclick="closeModal('registerModal')" id="closeRegisterBtn">Close</button>
      </div>
    </div>
  </div>

  <script>
    // =========================
    // STORAGE / DEFAULTS
    // =========================
    let coins = parseInt(localStorage.getItem("coins")) || 0;
    let tasks = parseInt(localStorage.getItem("tasks")) || 0;
    let refs = parseInt(localStorage.getItem("refs")) || 0;
    let history = JSON.parse(localStorage.getItem("history")) || [];
    let withdraws = JSON.parse(localStorage.getItem("withdraws")) || [];
    let lastDaily = localStorage.getItem("lastDaily") || "";
    let lang = localStorage.getItem("lang") || "en";
    let theme = localStorage.getItem("theme") || "dark";
    let adminVisible = localStorage.getItem("adminVisible") === "true";

    let settings = JSON.parse(localStorage.getItem("settings")) || {
      siteName: "Task Earning Pro",
      defaultLang: "en",
      currencyMode: "both",
      rewards: {
        adsterra: 10,
        monetag: 15,
        daily: 12,
        referral: 20
      },
      minWithdraw: 50,
      coinRate: 0.10,
      ads: {
        adsterraLink: "",
        adsterraBanner: "",
        monetagLink: "",
        monetagBanner: ""
      }
    };

    // =========================
    // LANGUAGE TEXTS
    // =========================
    const texts = {
      en: {
        appDesc: "Complete tasks, manage ads, earn coins, and use the admin demo panel.",
        loginBtn: "Login",
        registerBtn: "Register",
        langBtn: "বাংলা",
        themeBtnLight: "Light",
        themeBtnDark: "Dark",
        adminBtn: "Admin",
        noticeText: "⚠️ Full HTML demo with browser-saved admin settings. This is not server-side PHP/MySQL. Ads, rewards, and settings are saved in this browser only.",
        coinsLabel: "Total Coins",
        tasksLabel: "Tasks Completed",
        balanceLabel: "Estimated Balance",
        refLabel: "Referrals",
        taskSectionTitle: "🔥 User Task Dashboard",
        task1Title: "📺 Adsterra Task",
        task1Desc: "Open Adsterra SmartLink or use banner area below.",
        task1Btn: "Open Adsterra Task",
        task1ClaimBtn: "Claim Reward",
        task2Title: "🌍 Monetag Task",
        task2Desc: "Open Monetag SmartLink and claim reward after visit.",
        task2Btn: "Open Monetag Task",
        task2ClaimBtn: "Claim Reward",
        task3Title: "🎁 Daily Bonus",
        task3Desc: "Claim your daily bonus once every 24 hours.",
        task3Btn: "Claim Bonus",
        task4Title: "👥 Referral Bonus",
        task4Desc: "Add demo referral and earn bonus coins.",
        task4Btn: "Add Referral",
        copyRefBtn: "Copy Referral Link",
        withdrawTitle: "💰 Withdrawal Request",
        withdrawBtn: "Request Withdraw",
        historyTitle: "📜 Claim History",
        adminTitle: "🛠️ Full HTML Admin Panel",
        adminUsersLabel: "Total Users",
        adminTasksLabel: "Total Tasks",
        adminWithdrawsLabel: "Withdraw Requests",
        adminAdsLabel: "Active Ads",
        rewardSettingsTitle: "🎯 Reward Settings",
        saveRewardBtn: "Save Reward Settings",
        adSettingsTitle: "📢 Ad Settings",
        saveAdsBtn: "Save Ad Settings",
        siteSettingsTitle: "⚙️ Site Settings",
        saveSiteBtn: "Save Site Settings",
        resetAllBtn: "Reset All Demo Data",
        withdrawRequestsTitle: "💸 Withdraw Requests",
        adPreviewTitle: "🧾 Saved Ad Preview",
        previewAdsterraLabel: "Adsterra SmartLink:",
        previewMonetagLabel: "Monetag SmartLink:",
        previewBannerLabel: "Saved Script Info:",
        extraAdsTitle: "📦 Extra Ad Render Zone",
        footerText: "© 2026 Task Earning Pro | Full HTML Demo by Sagor Vai 😎",
        loginModalTitle: "Login",
        loginSubmitBtn: "Login Now",
        closeLoginBtn: "Close",
        registerModalTitle: "Register",
        registerSubmitBtn: "Create Account",
        closeRegisterBtn: "Close",
        noHistory: "No history yet.",
        noWithdraws: "No withdraw requests yet.",
        adsterraBannerPlaceholder: "👇 Adsterra Banner Code will appear here after admin save",
        monetagBannerPlaceholder: "👇 Monetag Banner / Native code will appear here after admin save",
        extraAdsterraPlaceholder: "👇 Extra Adsterra ad zone",
        extraMonetagPlaceholder: "👇 Extra Monetag ad zone"
      },
      bn: {
        appDesc: "টাস্ক করুন, অ্যাড ম্যানেজ করুন, কয়েন আয় করুন, এবং অ্যাডমিন ডেমো প্যানেল ব্যবহার করুন।",
        loginBtn: "লগইন",
        registerBtn: "রেজিস্টার",
        langBtn: "English",
        themeBtnLight: "লাইট",
        themeBtnDark: "ডার্ক",
        adminBtn: "অ্যাডমিন",
        noticeText: "⚠️ এটি একটি Full HTML demo যেখানে browser এ settings save হয়। এটা PHP/MySQL real server version না। Ads, rewards, settings এই browser এ save থাকবে।",
        coinsLabel: "মোট কয়েন",
        tasksLabel: "সম্পন্ন টাস্ক",
        balanceLabel: "আনুমানিক ব্যালেন্স",
        refLabel: "রেফারেল",
        taskSectionTitle: "🔥 ইউজার টাস্ক ড্যাশবোর্ড",
        task1Title: "📺 Adsterra টাস্ক",
        task1Desc: "Adsterra SmartLink ওপেন করুন অথবা নিচের banner area use করুন।",
        task1Btn: "Adsterra টাস্ক ওপেন",
        task1ClaimBtn: "রিওয়ার্ড নিন",
        task2Title: "🌍 Monetag টাস্ক",
        task2Desc: "Monetag SmartLink ওপেন করে reward claim করুন।",
        task2Btn: "Monetag টাস্ক ওপেন",
        task2ClaimBtn: "রিওয়ার্ড নিন",
        task3Title: "🎁 ডেইলি বোনাস",
        task3Desc: "প্রতি ২৪ ঘণ্টায় একবার bonus নিন।",
        task3Btn: "বোনাস নিন",
        task4Title: "👥 রেফারেল বোনাস",
        task4Desc: "ডেমো রেফারেল যোগ করে bonus coins নিন।",
        task4Btn: "রেফারেল যোগ করুন",
        copyRefBtn: "রেফারেল লিংক কপি",
        withdrawTitle: "💰 উইথড্র রিকোয়েস্ট",
        withdrawBtn: "উইথড্র দিন",
        historyTitle: "📜 ক্লেইম হিস্টোরি",
        adminTitle: "🛠️ Full HTML অ্যাডমিন প্যানেল",
        adminUsersLabel: "মোট ইউজার",
        adminTasksLabel: "মোট টাস্ক",
        adminWithdrawsLabel: "উইথড্র রিকোয়েস্ট",
        adminAdsLabel: "একটিভ অ্যাড",
        rewardSettingsTitle: "🎯 রিওয়ার্ড সেটিংস",
        saveRewardBtn: "রিওয়ার্ড সেটিংস সেভ",
        adSettingsTitle: "📢 অ্যাড সেটিংস",
        saveAdsBtn: "অ্যাড সেটিংস সেভ",
        siteSettingsTitle: "⚙️ সাইট সেটিংস",
        saveSiteBtn: "সাইট সেটিংস সেভ",
        resetAllBtn: "সব ডেমো ডাটা রিসেট",
        withdrawRequestsTitle: "💸 উইথড্র রিকোয়েস্টসমূহ",
        adPreviewTitle: "🧾 সেভ করা অ্যাড প্রিভিউ",
        previewAdsterraLabel: "Adsterra SmartLink:",
        previewMonetagLabel: "Monetag SmartLink:",
        previewBannerLabel: "সেভ করা স্ক্রিপ্ট তথ্য:",
        extraAdsTitle: "📦 এক্সট্রা অ্যাড রেন্ডার জোন",
        footerText: "© 2026 টাস্ক আর্নিং প্রো | Full HTML Demo by Sagor Vai 😎",
        loginModalTitle: "লগইন",
        loginSubmitBtn: "এখন লগইন করুন",
        closeLoginBtn: "বন্ধ করুন",
        registerModalTitle: "রেজিস্টার",
        registerSubmitBtn: "অ্যাকাউন্ট তৈরি করুন",
        closeRegisterBtn: "বন্ধ করুন",
        noHistory: "এখনও কোনো হিস্টোরি নেই।",
        noWithdraws: "এখনও কোনো উইথড্র রিকোয়েস্ট নেই।",
        adsterraBannerPlaceholder: "👇 Admin save করার পর এখানে Adsterra banner code দেখা যাবে",
        monetagBannerPlaceholder: "👇 Admin save করার পর এখানে Monetag banner / native code দেখা যাবে",
        extraAdsterraPlaceholder: "👇 Extra Adsterra ad zone",
        extraMonetagPlaceholder: "👇 Extra Monetag ad zone"
      }
    };

    // =========================
    // HELPERS
    // =========================
    function saveAll() {
      localStorage.setItem("coins", coins);
      localStorage.setItem("tasks", tasks);
      localStorage.setItem("refs", refs);
      localStorage.setItem("history", JSON.stringify(history));
      localStorage.setItem("withdraws", JSON.stringify(withdraws));
      localStorage.setItem("lastDaily", lastDaily);
      localStorage.setItem("lang", lang);
      localStorage.setItem("theme", theme);
      localStorage.setItem("adminVisible", adminVisible);
      localStorage.setItem("settings", JSON.stringify(settings));
    }

    function showAlert(msg) {
      alert(msg);
    }

    function getBalance() {
      return coins * settings.coinRate;
    }

    function formatMoney(amount) {
      return "৳" + amount.toFixed(2);
    }

    function addHistory(text) {
      history.unshift({
        text,
        time: new Date().toLocaleString()
      });
      if (history.length > 30) history = history.slice(0, 30);
      saveAll();
      renderHistory();
    }

    function updateStats() {
      document.getElementById("userCoins").innerText = coins;
      document.getElementById("taskDone").innerText = tasks;

      // Currency mode
      if (settings.currencyMode === "coins") {
        document.getElementById("userBalance").innerText = coins + " Coins";
      } else if (settings.currencyMode === "bdt") {
        document.getElementById("userBalance").innerText = formatMoney(getBalance());
      } else {
        document.getElementById("userBalance").innerText = `${coins} Coins | ${formatMoney(getBalance())}`;
      }

      document.getElementById("refCount").innerText = refs;

      document.getElementById("adminUsers").innerText = 1 + refs;
      document.getElementById("adminTasks").innerText = tasks;
      document.getElementById("adminWithdraws").innerText = withdraws.length;

      let activeAds = 0;
      if (settings.ads.adsterraLink) activeAds++;
      if (settings.ads.adsterraBanner) activeAds++;
      if (settings.ads.monetagLink) activeAds++;
      if (settings.ads.monetagBanner) activeAds++;
      document.getElementById("adminAds").innerText = activeAds;
    }

    function renderHistory() {
      const box = document.getElementById("historyList");
      const t = texts[lang];

      if (history.length === 0) {
        box.innerHTML = `<div class="history-item">${t.noHistory}</div>`;
        return;
      }

      box.innerHTML = history.map(item => `
        <div class="history-item">
          <strong>${item.text}</strong><br>
          <small style="color:var(--muted)">${item.time}</small>
        </div>
      `).join("");
    }

    function renderWithdraws() {
      const box = document.getElementById("adminList");
      const t = texts[lang];

      if (withdraws.length === 0) {
        box.innerHTML = `<div class="admin-item">${t.noWithdraws}</div>`;
        return;
      }

      box.innerHTML = withdraws.map((w, i) => `
        <div class="admin-item">
          <strong>#${i + 1}</strong> | ${w.method} | ${w.account} | ${formatMoney(w.amount)}
          <span class="badge badge-warning">Pending</span>
          <div class="small">${w.date}</div>
        </div>
      `).join("");
    }

    function applyTheme() {
      if (theme === "light") document.body.classList.add("light");
      else document.body.classList.remove("light");

      const t = texts[lang];
      document.getElementById("themeBtn").innerText = theme === "dark" ? t.themeBtnLight : t.themeBtnDark;
    }

    function applyLanguage() {
      const t = texts[lang];

      document.getElementById("appTitle").innerText = "💸 " + settings.siteName;
      document.getElementById("appDesc").innerText = t.appDesc;
      document.getElementById("loginBtn").innerText = t.loginBtn;
      document.getElementById("registerBtn").innerText = t.registerBtn;
      document.getElementById("langBtn").innerText = t.langBtn;
      document.getElementById("adminBtn").innerText = t.adminBtn;
      document.getElementById("noticeText").innerText = t.noticeText;

      document.getElementById("coinsLabel").innerText = t.coinsLabel;
      document.getElementById("tasksLabel").innerText = t.tasksLabel;
      document.getElementById("balanceLabel").innerText = t.balanceLabel;
      document.getElementById("refLabel").innerText = t.refLabel;

      document.getElementById("taskSectionTitle").innerText = t.taskSectionTitle;
      document.getElementById("task1Title").innerText = t.task1Title;
      document.getElementById("task1Desc").innerText = t.task1Desc;
      document.getElementById("task1Btn").innerText = t.task1Btn;
      document.getElementById("task1ClaimBtn").innerText = t.task1ClaimBtn;

      document.getElementById("task2Title").innerText = t.task2Title;
      document.getElementById("task2Desc").innerText = t.task2Desc;
      document.getElementById("task2Btn").innerText = t.task2Btn;
      document.getElementById("task2ClaimBtn").innerText = t.task2ClaimBtn;

      document.getElementById("task3Title").innerText = t.task3Title;
      document.getElementById("task3Desc").innerText = t.task3Desc;
      document.getElementById("task3Btn").innerText = t.task3Btn;

      document.getElementById("task4Title").innerText = t.task4Title;
      document.getElementById("task4Desc").innerText = t.task4Desc;
      document.getElementById("task4Btn").innerText = t.task4Btn;
      document.getElementById("copyRefBtn").innerText = t.copyRefBtn;

      document.getElementById("withdrawTitle").innerText = t.withdrawTitle;
      document.getElementById("withdrawBtn").innerText = t.withdrawBtn;
      document.getElementById("historyTitle").innerText = t.historyTitle;

      document.getElementById("adminTitle").innerText = t.adminTitle;
      document.getElementById("adminUsersLabel").innerText = t.adminUsersLabel;
      document.getElementById("adminTasksLabel").innerText = t.adminTasksLabel;
      document.getElementById("adminWithdrawsLabel").innerText = t.adminWithdrawsLabel;
      document.getElementById("adminAdsLabel").innerText = t.adminAdsLabel;

      document.getElementById("rewardSettingsTitle").innerText = t.rewardSettingsTitle;
      document.getElementById("saveRewardBtn").innerText = t.saveRewardBtn;

      document.getElementById("adSettingsTitle").innerText = t.adSettingsTitle;
      document.getElementById("saveAdsBtn").innerText = t.saveAdsBtn;

      document.getElementById("siteSettingsTitle").innerText = t.siteSettingsTitle;
      document.getElementById("saveSiteBtn").innerText = t.saveSiteBtn;
      document.getElementById("resetAllBtn").innerText = t.resetAllBtn;

      document.getElementById("withdrawRequestsTitle").innerText = t.withdrawRequestsTitle;
      document.getElementById("adPreviewTitle").innerText = t.adPreviewTitle;
      document.getElementById("previewAdsterraLabel").innerText = t.previewAdsterraLabel;
      document.getElementById("previewMonetagLabel").innerText = t.previewMonetagLabel;
      document.getElementById("previewBannerLabel").innerText = t.previewBannerLabel;

      document.getElementById("extraAdsTitle").innerText = t.extraAdsTitle;
      document.getElementById("footerText").innerText = `© 2026 ${settings.siteName} | Full HTML Demo by Sagor Vai 😎`;

      document.getElementById("loginModalTitle").innerText = t.loginModalTitle;
      document.getElementById("loginSubmitBtn").innerText = t.loginSubmitBtn;
      document.getElementById("closeLoginBtn").innerText = t.closeLoginBtn;

      document.getElementById("registerModalTitle").innerText = t.registerModalTitle;
      document.getElementById("registerSubmitBtn").innerText = t.registerSubmitBtn;
      document.getElementById("closeRegisterBtn").innerText = t.closeRegisterBtn;

      document.getElementById("adsterraBannerPlaceholder").innerText = t.adsterraBannerPlaceholder;
      document.getElementById("monetagBannerPlaceholder").innerText = t.monetagBannerPlaceholder;
      document.getElementById("extraAdsterraPlaceholder").innerText = t.extraAdsterraPlaceholder;
      document.getElementById("extraMonetagPlaceholder").innerText = t.extraMonetagPlaceholder;

      // placeholders
      document.getElementById("account").placeholder = lang === "en" ? "Enter account number / wallet ID" : "অ্যাকাউন্ট নাম্বার / ওয়ালেট আইডি লিখুন";
      document.getElementById("amount").placeholder = lang === "en" ? "Enter withdrawal amount (BDT)" : "উইথড্র এমাউন্ট লিখুন (BDT)";

      document.getElementById("rewardAdsterra").placeholder = lang === "en" ? "Adsterra reward (coins)" : "Adsterra reward (coins)";
      document.getElementById("rewardMonetag").placeholder = lang === "en" ? "Monetag reward (coins)" : "Monetag reward (coins)";
      document.getElementById("rewardDaily").placeholder = lang === "en" ? "Daily bonus (coins)" : "Daily bonus (coins)";
      document.getElementById("rewardReferral").placeholder = lang === "en" ? "Referral bonus (coins)" : "Referral bonus (coins)";
      document.getElementById("minWithdraw").placeholder = lang === "en" ? "Minimum withdraw (BDT)" : "Minimum withdraw (BDT)";
      document.getElementById("coinRate").placeholder = lang === "en" ? "1 coin = ? BDT" : "1 coin = ? BDT";

      document.getElementById("adsterraLinkInput").placeholder = lang === "en" ? "Adsterra SmartLink URL" : "Adsterra SmartLink URL";
      document.getElementById("adsterraBannerInput").placeholder = lang === "en" ? "Paste Adsterra Banner / Script code here" : "এখানে Adsterra banner / script code দিন";
      document.getElementById("monetagLinkInput").placeholder = lang === "en" ? "Monetag SmartLink URL" : "Monetag SmartLink URL";
      document.getElementById("monetagBannerInput").placeholder = lang === "en" ? "Paste Monetag Banner / Native / Script code here" : "এখানে Monetag banner / native / script code দিন";

      document.getElementById("siteNameInput").placeholder = lang === "en" ? "Site Name" : "সাইটের নাম";
      document.getElementById("loginUser").placeholder = lang === "en" ? "Username / Email" : "ইউজারনেম / ইমেইল";
      document.getElementById("loginPass").placeholder = lang === "en" ? "Password" : "পাসওয়ার্ড";
      document.getElementById("regName").placeholder = lang === "en" ? "Full Name" : "পুরো নাম";
      document.getElementById("regUser").placeholder = lang === "en" ? "Username" : "ইউজারনেম";
      document.getElementById("regPass").placeholder = lang === "en" ? "Password" : "পাসওয়ার্ড";

      renderHistory();
      renderWithdraws();
      applyTheme();
    }

    function fillAdminFields() {
      document.getElementById("rewardAdsterra").value = settings.rewards.adsterra;
      document.getElementById("rewardMonetag").value = settings.rewards.monetag;
      document.getElementById("rewardDaily").value = settings.rewards.daily;
      document.getElementById("rewardReferral").value = settings.rewards.referral;
      document.getElementById("minWithdraw").value = settings.minWithdraw;
      document.getElementById("coinRate").value = settings.coinRate;

      document.getElementById("adsterraLinkInput").value = settings.ads.adsterraLink;
      document.getElementById("adsterraBannerInput").value = settings.ads.adsterraBanner;
      document.getElementById("monetagLinkInput").value = settings.ads.monetagLink;
      document.getElementById("monetagBannerInput").value = settings.ads.monetagBanner;

      document.getElementById("siteNameInput").value = settings.siteName;
      document.getElementById("defaultLangInput").value = settings.defaultLang;
      document.getElementById("currencyModeInput").value = settings.currencyMode;
    }

    function updateAdPreview() {
      document.getElementById("previewAdsterraLink").innerText = settings.ads.adsterraLink || "Not set";
      document.getElementById("previewMonetagLink").innerText = settings.ads.monetagLink || "Not set";

      let info = [];
      if (settings.ads.adsterraBanner) info.push("Adsterra banner code saved");
      if (settings.ads.monetagBanner) info.push("Monetag banner code saved");
      document.getElementById("previewBannerInfo").innerText = info.length ? info.join(" | ") : "No banner code saved yet.";
    }

    function renderAdZones() {
      const adsterraRender = document.getElementById("adsterraBannerRender");
      const monetagRender = document.getElementById("monetagBannerRender");
      const extraAdsterraRender = document.getElementById("extraAdsterraRender");
      const extraMonetagRender = document.getElementById("extraMonetagRender");

      const t = texts[lang];

      if (settings.ads.adsterraBanner.trim()) {
        adsterraRender.innerHTML = settings.ads.adsterraBanner;
        extraAdsterraRender.innerHTML = settings.ads.adsterraBanner;
      } else {
        adsterraRender.innerHTML = `<p id="adsterraBannerPlaceholder">${t.adsterraBannerPlaceholder}</p>`;
        extraAdsterraRender.innerHTML = `<p id="extraAdsterraPlaceholder">${t.extraAdsterraPlaceholder}</p>`;
      }

      if (settings.ads.monetagBanner.trim()) {
        monetagRender.innerHTML = settings.ads.monetagBanner;
        extraMonetagRender.innerHTML = settings.ads.monetagBanner;
      } else {
        monetagRender.innerHTML = `<p id="monetagBannerPlaceholder">${t.monetagBannerPlaceholder}</p>`;
        extraMonetagRender.innerHTML = `<p id="extraMonetagPlaceholder">${t.extraMonetagPlaceholder}</p>`;
      }
    }

    // =========================
    // USER FEATURES
    // =========================
    function openAdsterraTask() {
      if (!settings.ads.adsterraLink) {
        showAlert(lang === "en" ? "❌ Adsterra SmartLink not added by admin yet." : "❌ Admin এখনও Adsterra SmartLink দেয়নি।");
        return;
      }
      window.open(settings.ads.adsterraLink, "_blank");
    }

    function openMonetagTask() {
      if (!settings.ads.monetagLink) {
        showAlert(lang === "en" ? "❌ Monetag SmartLink not added by admin yet." : "❌ Admin এখনও Monetag SmartLink দেয়নি।");
        return;
      }
      window.open(settings.ads.monetagLink, "_blank");
    }

    function claimTaskReward(type) {
      let reward = 0;
      let label = "";

      if (type === "adsterra") {
        reward = settings.rewards.adsterra;
        label = "Adsterra";
      } else {
        reward = settings.rewards.monetag;
        label = "Monetag";
      }

      coins += reward;
      tasks += 1;
      updateStats();
      saveAll();
      addHistory(`${label} +${reward} coins`);
      showAlert(lang === "en" ? `✅ Reward claimed! +${reward} coins` : `✅ রিওয়ার্ড নেওয়া হয়েছে! +${reward} কয়েন`);
    }

    function claimDailyBonus() {
      const today = new Date().toDateString();

      if (lastDaily === today) {
        showAlert(lang === "en" ? "⏳ You already claimed today's daily bonus." : "⏳ আজকের ডেইলি বোনাস আগে থেকেই নেওয়া হয়েছে।");
        return;
      }

      lastDaily = today;
      coins += settings.rewards.daily;
      tasks += 1;

      updateStats();
      saveAll();
      addHistory(`Daily Bonus +${settings.rewards.daily} coins`);
      showAlert(lang === "en" ? `🎁 Daily bonus claimed! +${settings.rewards.daily} coins` : `🎁 ডেইলি বোনাস নেওয়া হয়েছে! +${settings.rewards.daily} কয়েন`);
    }

    function addReferral() {
      refs += 1;
      coins += settings.rewards.referral;

      updateStats();
      saveAll();
      addHistory(`Referral +${settings.rewards.referral} coins`);
      showAlert(lang === "en" ? `👥 Referral added! +${settings.rewards.referral} coins` : `👥 রেফারেল যোগ হয়েছে! +${settings.rewards.referral} কয়েন`);
    }

    function copyReferralLink() {
      const text = document.getElementById("refLinkBox").innerText;
      navigator.clipboard.writeText(text).then(() => {
        showAlert(lang === "en" ? "🔗 Referral link copied!" : "🔗 রেফারেল লিংক কপি হয়েছে!");
      }).catch(() => {
        showAlert(lang === "en" ? "❌ Copy failed." : "❌ কপি হয়নি।");
      });
    }

    function submitWithdraw() {
      const method = document.getElementById("method").value;
      const account = document.getElementById("account").value.trim();
      const amount = parseFloat(document.getElementById("amount").value);
      const box = document.getElementById("withdrawMessage");

      if (!account) {
        box.innerHTML = `<div class="error-box">${lang === "en" ? "❌ Please enter account number / wallet ID." : "❌ অ্যাকাউন্ট নাম্বার / ওয়ালেট আইডি লিখুন।"}</div>`;
        return;
      }

      if (!amount || amount <= 0) {
        box.innerHTML = `<div class="error-box">${lang === "en" ? "❌ Please enter valid amount." : "❌ সঠিক এমাউন্ট লিখুন।"}</div>`;
        return;
      }

      if (amount < settings.minWithdraw) {
        box.innerHTML = `<div class="error-box">${lang === "en" ? `❌ Minimum withdraw is ${settings.minWithdraw} BDT.` : `❌ সর্বনিম্ন উইথড্র ${settings.minWithdraw} টাকা।`}</div>`;
        return;
      }

      if (amount > getBalance()) {
        box.innerHTML = `<div class="error-box">${lang === "en" ? "❌ Insufficient balance." : "❌ পর্যাপ্ত ব্যালেন্স নেই।"}</div>`;
        return;
      }

      const deductCoins = Math.ceil(amount / settings.coinRate);
      coins -= deductCoins;
      tasks += 1;

      withdraws.unshift({
        method,
        account,
        amount,
        date: new Date().toLocaleString()
      });

      updateStats();
      saveAll();
      renderWithdraws();
      addHistory(`Withdraw Request ${formatMoney(amount)}`);

      box.innerHTML = `<div class="success-box">${lang === "en" ? "✅ Withdraw request submitted successfully!" : "✅ উইথড্র রিকোয়েস্ট সফলভাবে জমা হয়েছে!"}</div>`;

      document.getElementById("account").value = "";
      document.getElementById("amount").value = "";
    }

    // =========================
    // ADMIN FEATURES
    // =========================
    function toggleAdminPanel() {
      adminVisible = !adminVisible;
      document.getElementById("adminPanel").style.display = adminVisible ? "block" : "none";
      saveAll();
    }

    function saveRewardSettings() {
      const adsterra = parseInt(document.getElementById("rewardAdsterra").value) || settings.rewards.adsterra;
      const monetag = parseInt(document.getElementById("rewardMonetag").value) || settings.rewards.monetag;
      const daily = parseInt(document.getElementById("rewardDaily").value) || settings.rewards.daily;
      const referral = parseInt(document.getElementById("rewardReferral").value) || settings.rewards.referral;
      const minWithdraw = parseFloat(document.getElementById("minWithdraw").value) || settings.minWithdraw;
      const coinRate = parseFloat(document.getElementById("coinRate").value) || settings.coinRate;

      settings.rewards.adsterra = adsterra;
      settings.rewards.monetag = monetag;
      settings.rewards.daily = daily;
      settings.rewards.referral = referral;
      settings.minWithdraw = minWithdraw;
      settings.coinRate = coinRate;

      saveAll();
      updateStats();
      showAlert(lang === "en" ? "✅ Reward settings saved." : "✅ রিওয়ার্ড সেটিংস সেভ হয়েছে।");
    }

    function saveAdSettings() {
      settings.ads.adsterraLink = document.getElementById("adsterraLinkInput").value.trim();
      settings.ads.adsterraBanner = document.getElementById("adsterraBannerInput").value.trim();
      settings.ads.monetagLink = document.getElementById("monetagLinkInput").value.trim();
      settings.ads.monetagBanner = document.getElementById("monetagBannerInput").value.trim();

      saveAll();
      updateStats();
      updateAdPreview();
      renderAdZones();

      showAlert(lang === "en" ? "✅ Ad settings saved in browser successfully." : "✅ অ্যাড সেটিংস browser এ সেভ হয়েছে।");
    }

    function saveSiteSettings() {
      const siteName = document.getElementById("siteNameInput").value.trim() || settings.siteName;
      const defaultLang = document.getElementById("defaultLangInput").value;
      const currencyMode = document.getElementById("currencyModeInput").value;

      settings.siteName = siteName;
      settings.defaultLang = defaultLang;
      settings.currencyMode = currencyMode;

      lang = defaultLang;

      saveAll();
      updateStats();
      applyLanguage();

      showAlert(lang === "en" ? "✅ Site settings saved." : "✅ সাইট সেটিংস সেভ হয়েছে।");
    }

    function resetAllData() {
      const ok = confirm(lang === "en" ? "Are you sure you want to reset ALL demo data?" : "আপনি কি সব ডেমো ডাটা রিসেট করতে চান?");
      if (!ok) return;

      localStorage.clear();
      location.reload();
    }

    // =========================
    // DEMO LOGIN/REGISTER
    // =========================
    function openModal(id) {
      document.getElementById(id).style.display = "flex";
    }

    function closeModal(id) {
      document.getElementById(id).style.display = "none";
    }

    function demoLogin() {
      const user = document.getElementById("loginUser").value.trim();
      const pass = document.getElementById("loginPass").value.trim();

      if (!user || !pass) {
        showAlert(lang === "en" ? "❌ Please fill all login fields." : "❌ লগইনের সব ঘর পূরণ করুন।");
        return;
      }

      closeModal("loginModal");
      showAlert(lang === "en" ? "✅ Demo login successful!" : "✅ ডেমো লগইন সফল!");
    }

    function demoRegister() {
      const name = document.getElementById("regName").value.trim();
      const user = document.getElementById("regUser").value.trim();
      const pass = document.getElementById("regPass").value.trim();

      if (!name || !user || !pass) {
        showAlert(lang === "en" ? "❌ Please fill all register fields." : "❌ রেজিস্টারের সব ঘর পূরণ করুন।");
        return;
      }

      closeModal("registerModal");
      showAlert(lang === "en" ? "✅ Demo account created successfully!" : "✅ ডেমো অ্যাকাউন্ট সফলভাবে তৈরি হয়েছে!");
    }

    window.onclick = function(e) {
      const loginModal = document.getElementById("loginModal");
      const registerModal = document.getElementById("registerModal");

      if (e.target === loginModal) closeModal("loginModal");
      if (e.target === registerModal) closeModal("registerModal");
    }

    function toggleLanguage() {
      lang = lang === "en" ? "bn" : "en";
      saveAll();
      applyLanguage();
    }

    function toggleTheme() {
      theme = theme === "dark" ? "light" : "dark";
      saveAll();
      applyTheme();
    }

    // =========================
    // INIT
    // =========================
    function init() {
      document.getElementById("adminPanel").style.display = adminVisible ? "block" : "none";
      fillAdminFields();
      updateStats();
      updateAdPreview();
      renderAdZones();
      renderHistory();
      renderWithdraws();
      applyLanguage();
      applyTheme();
    }

    init();
  </script>
</body>
</html>
