
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>All in One Media</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      display: flex;
      height: 100vh;
      background-color: #0f172a;
      color: #f8fafc;
      overflow: hidden;
    }

    /* Left Side Navigation Bar */
    nav {
      width: 280px;
      background-color: #1e293b;
      border-right: 1px solid #334155;
      display: flex;
      flex-direction: column;
      padding: 20px 14px;
      overflow-y: auto;
    }

    .brand {
      font-size: 20px;
      font-weight: bold;
      color: #38bdf8;
      text-align: center;
      padding-bottom: 16px;
      margin-bottom: 16px;
      border-bottom: 1px solid #334155;
      letter-spacing: 0.5px;
    }

    .nav-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 10px;
      flex: 1;
    }

    .nav-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 14px;
      border-radius: 10px;
      background-color: #0f172a;
      cursor: pointer;
      transition: all 0.2s ease;
      border: 1px solid transparent;
    }

    .nav-item:hover {
      background-color: #334155;
    }

    .nav-item.active {
      background-color: #0284c7;
      border-color: #38bdf8;
    }

    .app-name {
      font-size: 15px;
      font-weight: 500;
    }

    .app-timer {
      font-size: 12px;
      background-color: rgba(255, 255, 255, 0.12);
      padding: 4px 8px;
      border-radius: 6px;
      font-family: monospace;
      color: #e2e8f0;
    }

    .nav-item.active .app-timer {
      background-color: rgba(0, 0, 0, 0.3);
      color: #fff;
    }

    .total-box {
      margin-top: 20px;
      padding: 14px;
      background-color: #0f172a;
      border-radius: 10px;
      text-align: center;
      border: 1px solid #334155;
    }

    .total-box p {
      font-size: 12px;
      color: #94a3b8;
      margin-bottom: 6px;
    }

    .total-box span {
      font-size: 18px;
      font-weight: bold;
      color: #4ade80;
      font-family: monospace;
    }

    /* Main Content Area */
    main {
      flex: 1;
      display: flex;
      flex-direction: column;
      background-color: #0f172a;
    }

    .top-bar {
      height: 60px;
      background-color: #1e293b;
      border-bottom: 1px solid #334155;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0 24px;
    }

    .top-bar h2 {
      font-size: 18px;
    }

    .status {
      font-size: 13px;
      color: #4ade80;
    }

    .viewer {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 30px;
    }

    .card {
      background-color: #1e293b;
      padding: 36px;
      border-radius: 16px;
      max-width: 480px;
      width: 100%;
      border: 1px solid #334155;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
    }

    .card h3 {
      font-size: 24px;
      margin-bottom: 12px;
      color: #38bdf8;
    }

    .card p {
      font-size: 14px;
      color: #cbd5e1;
      line-height: 1.6;
      margin-bottom: 24px;
    }

    .btn {
      display: inline-block;
      padding: 12px 24px;
      background-color: #38bdf8;
      color: #0f172a;
      font-weight: bold;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 15px;
      text-decoration: none;
      transition: background 0.2s;
    }

    .btn:hover {
      background-color: #7dd3fc;
    }

    .reset-btn {
      margin-top: 10px;
      width: 100%;
      padding: 8px;
      background-color: transparent;
      color: #f87171;
      border: 1px solid #f87171;
      border-radius: 8px;
      cursor: pointer;
      font-size: 12px;
    }

    .reset-btn:hover {
      background-color: rgba(248, 113, 113, 0.1);
    }
  </style>
</head>
<body>

  <!-- Left Navigation Sidebar -->
  <nav>
    <div class="brand">All in One Media</div>
    <ul class="nav-list" id="appList"></ul>

    <div class="total-box">
      <p>Total Usage Time</p>
      <span id="totalTime">00:00:00</span>
      <button class="reset-btn" onclick="resetTimers()">Reset All Timers</button>
    </div>
  </nav>

  <!-- Main Workspace -->
  <main>
    <div class="top-bar">
      <h2 id="currentAppTitle">Welcome to All in One Media</h2>
      <div class="status" id="timerStatus">● Ready</div>
    </div>

    <div class="viewer" id="viewerArea">
      <div class="card">
        <h3>Select an App</h3>
        <p>Left side menu-la irundhu Instagram, YouTube, Claude, Grok illa vera social media app-ah select pannunga. Oru ovvoru app-oda usage time automatic-ah track aagum.</p>
      </div>
    </div>
  </main>

  <script>
    const apps = [
      { id: 'instagram', name: 'Instagram', url: 'https://www.instagram.com/' },
      { id: 'youtube', name: 'YouTube', url: 'https://www.youtube.com/' },
      { id: 'claude', name: 'Claude AI', url: 'https://claude.ai/' },
      { id: 'grok', name: 'Grok', url: 'https://grok.com/' },
      { id: 'whatsapp', name: 'WhatsApp Web', url: 'https://web.whatsapp.com/' },
      { id: 'twitter', name: 'X (Twitter)', url: 'https://x.com/' },
      { id: 'facebook', name: 'Facebook', url: 'https://www.facebook.com/' },
      { id: 'reddit', name: 'Reddit', url: 'https://www.reddit.com/' }
    ];

    // Load saved time from localStorage
    let usageTimes = JSON.parse(localStorage.getItem('mediaUsageTimes')) || {};
    apps.forEach(app => {
      if (!usageTimes[app.id]) usageTimes[app.id] = 0;
    });

    let activeAppId = null;
    let timerInterval = null;

    function formatTime(totalSeconds) {
      const hrs = String(Math.floor(totalSeconds / 3600)).padStart(2, '0');
      const mins = String(Math.floor((totalSeconds % 3600) / 60)).padStart(2, '0');
      const secs = String(totalSeconds % 60).padStart(2, '0');
      return `${hrs}:${mins}:${secs}`;
    }

    function renderNav() {
      const appList = document.getElementById('appList');
      appList.innerHTML = '';

      let totalSecs = 0;
      apps.forEach(app => {
        totalSecs += usageTimes[app.id];

        const li = document.createElement('li');
        li.className = `nav-item ${activeAppId === app.id ? 'active' : ''}`;
        li.onclick = () => selectApp(app.id);

        li.innerHTML = `
          <span class="app-name">${app.name}</span>
          <span class="app-timer" id="time-${app.id}">${formatTime(usageTimes[app.id])}</span>
        `;
        appList.appendChild(li);
      });

      document.getElementById('totalTime').textContent = formatTime(totalSecs);
    }

    function selectApp(appId) {
      const app = apps.find(a => a.id === appId);
      if (!app) return;

      activeAppId = appId;
      document.getElementById('currentAppTitle').textContent = app.name;
      document.getElementById('timerStatus').textContent = `● Tracking ${app.name}`;

      document.getElementById('viewerArea').innerHTML = `
        <div class="card">
          <h3>${app.name}</h3>
          <p>Security kaaranamaaga ${app.name} indha page-kulla direct-ah embed aaga vidaadhu. Keela irukura button click panni open pannunga — unga usage timer inga automatic-ah run aagum!</p>
          <a href="${app.url}" target="_blank" class="btn">Open ${app.name}</a>
        </div>
      `;

      renderNav();

      if (timerInterval) clearInterval(timerInterval);
      timerInterval = setInterval(() => {
        usageTimes[activeAppId]++;
        localStorage.setItem('mediaUsageTimes', JSON.stringify(usageTimes));

        document.getElementById(`time-${activeAppId}`).textContent = formatTime(usageTimes[activeAppId]);
        const total = Object.values(usageTimes).reduce((a, b) => a + b, 0);
        document.getElementById('totalTime').textContent = formatTime(total);
      }, 1000);
    }

    function resetTimers() {
      if (confirm('Ella usage timers-aiyum reset pannava?')) {
        apps.forEach(app => usageTimes[app.id] = 0);
        localStorage.setItem('mediaUsageTimes', JSON.stringify(usageTimes));
        renderNav();
      }
    }

    renderNav();
  </script>
</body>
</html>
