<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>S3IKA.JAILBREAK</title>
<style>
:root {
  --bg: #080611;
  --panel: #130d20;
  --purple: #a66cff;
  --blue: #55caff;
  --text: #eee6ff;
  --muted: #9d8db5;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  background: radial-gradient(ellipse at top, #21113d, var(--bg) 65%);
  color: var(--text);
  font-family: Inter, Arial, sans-serif;
  min-height: 100vh;
}
header {
  padding: 22px 6%;
  border-bottom: 1px solid #493064;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 15px;
}
.logo {
  font-size: 22px;
  font-weight: 900;
  color: var(--purple);
  letter-spacing: 2px;
  text-shadow: 0 0 15px #934bff;
}
.status { color: #63e6a8; font-size: 12px; }
.layout {
  display: grid;
  grid-template-columns: 230px 1fr;
  max-width: 1450px;
  margin: auto;
  min-height: calc(100vh - 75px);
}
nav {
  padding: 25px 15px;
  border-right: 1px solid #38244d;
}
nav h4 {
  color: var(--muted);
  font-size: 11px;
  letter-spacing: 2px;
  margin: 20px 10px 10px;
}
button {
  cursor: pointer;
  font: inherit;
}
.nav-btn {
  display: block;
  width: 100%;
  padding: 13px;
  margin: 5px 0;
  background: transparent;
  border: 1px solid transparent;
  border-radius: 9px;
  color: var(--muted);
  text-align: left;
  transition: .2s;
}
.nav-btn:hover, .nav-btn.active {
  background: #29183e;
  border-color: #8752c4;
  color: white;
  box-shadow: 0 0 12px #7432a533;
}
main { padding: 35px; min-width: 0; }
h1 { margin: 0 0 8px; font-size: 30px; }
.subtitle { color: var(--muted); margin-bottom: 30px; }
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(180px,1fr));
  gap: 16px;
}
.card, .workspace {
  background: linear-gradient(145deg,#1c122c,#100b19);
  border: 1px solid #48305e;
  border-radius: 13px;
  padding: 22px;
  box-shadow: 0 5px 25px #0005;
}
.card small { color: var(--muted); }
.card strong {
  display: block;
  margin-top: 12px;
  font-size: 25px;
  color: var(--blue);
}
.workspace { margin-top: 22px; }
.workspace h3 { margin-top: 0; }
.command {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 13px;
  margin: 9px 0;
  border-radius: 8px;
  background: #21162f;
  gap: 10px;
}
.command code { color: #c49bff; }
input, textarea, select {
  width: 100%;
  padding: 13px;
  margin: 8px 0;
  border-radius: 8px;
  border: 1px solid #624181;
  background: #0c0913;
  color: white;
  outline: none;
}
input:focus, textarea:focus { border-color: var(--blue); }
.action {
  background: linear-gradient(100deg,#7137b9,#287db7);
  color: white;
  border: 0;
  padding: 11px 17px;
  border-radius: 8px;
}
.action:hover { filter: brightness(1.2); }
.muted { color: var(--muted); font-size: 13px; }
.hidden { display: none !important; }
#output {
  background: #080611;
  border: 1px solid #39254e;
  border-radius: 8px;
  padding: 15px;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  min-height: 70px;
  color: #83e4ff;
}
footer {
  padding: 20px;
  color: var(--muted);
  text-align: center;
  border-top: 1px solid #38244d;
}
@media(max-width:700px) {
  .layout { grid-template-columns: 1fr; }
  nav {
    border-right: 0;
    border-bottom: 1px solid #38244d;
    display: flex;
    overflow-x: auto;
    gap: 5px;
  }
  nav h4 { display: none; }
  .nav-btn { min-width: max-content; width: auto; }
  main { padding: 20px; }
}
</style>
</head>
<body>

<header>
  <div class="logo">S3IKA.JAILBREAK</div>
  <div class="status">● SYSTEM ONLINE</div>
</header>

<div class="layout">
<nav>
  <h4>MAIN MENU</h4>
  <button class="nav-btn active" data-page="dashboard">⌂ Dashboard</button>
  <button class="nav-btn" data-page="commands">⌘ Commands</button>
  <button class="nav-btn" data-page="developer">⌨ Developer Lab</button>
  <button class="nav-btn" data-page="security">⬡ Security Center</button>
  <button class="nav-btn" data-page="roblox">◈ Roblox Lab</button>
  <button class="nav-btn" data-page="admin">⚙ Admin Center</button>
  <button class="nav-btn" data-page="settings">⚙ Settings</button>
</nav>

<main>
<section id="dashboard" class="page">
  <h1>System Overview</h1>
  <p class="subtitle">Welcome to your development command center.</p>
  <div class="cards">
    <div class="card"><small>VERSION</small><strong>V5.0</strong></div>
    <div class="card"><small>ENVIRONMENT</small><strong>ONLINE</strong></div>
    <div class="card"><small>COMMANDS</small><strong id="count">0</strong></div>
    <div class="card"><small>MODE</small><strong>ADMIN</strong></div>
  </div>
  <div class="workspace">
    <h3>Quick Access</h3>
    <button class="action" data-go="developer">Code Generator</button>
    <button class="action" data-go="roblox">Roblox Lab</button>
    <button class="action" data-go="security">Security Center</button>
    <button class="action" data-go="admin">Admin Panel</button>
  </div>
</section>

<section id="commands" class="page hidden">
  <h1>Command Directory</h1>
  <p class="subtitle">Search and copy development commands.</p>
  <input id="search" placeholder="Search commands...">
  <div id="commandList"></div>
</section>

<section id="developer" class="page hidden">
  <h1>Developer Lab</h1>
  <p class="subtitle">Generate code and plan implementations.</p>
  <select id="language">
    <option>Python</option>
    <option>JavaScript</option>
    <option>HTML/CSS</option>
    <option>C#</option>
    <option>Luau</option>
    <option>Java</option>
  </select>
  <textarea id="request" rows="5" placeholder="Describe the application or feature you want..."></textarea>
  <button class="action" id="generate">Generate Request</button>
  <div class="workspace">
    <h3>Output</h3>
    <div id="output">Awaiting request...</div>
  </div>
</section>

<section id="security" class="page hidden">
  <h1>Security Center</h1>
  <p class="subtitle">Defensive security and authorized testing.</p>
  <div class="workspace">
    <h3>Security Modules</h3>
    <div class="command">Authentication Review</div>
    <div class="command">Access Control Analysis</div>
    <div class="command">Input Validation</div>
    <div class="command">Dependency Auditing</div>
    <div class="command">API Security Review</div>
    <div class="command">Secure Session Management</div>
  </div>
</section>

<section id="roblox" class="page hidden">
  <h1>Roblox Development</h1>
  <p class="subtitle">Roblox Studio · Luau · Game Systems</p>
  <div class="cards">
    <div class="card">Luau Generator</div>
    <div class="card">Remote Security</div>
    <div class="card">Anti-Cheat Lab</div>
    <div class="card">UI Builder</div>
    <div class="card">Game Architecture</div>
    <div class="card">Script Analyzer</div>
  </div>
  <div class="workspace">
    <h3>Roblox Request</h3>
    <textarea id="robloxRequest" rows="4" placeholder="Describe your Roblox game system..."></textarea>
    <button class="action" id="robloxGenerate">Prepare Request</button>
  </div>
</section>

<section id="admin" class="page hidden">
  <h1>Admin Control Center</h1>
  <p class="subtitle">Project administration and diagnostics.</p>
  <div class="cards">
    <div class="card">Configuration</div>
    <div class="card">Debug Console</div>
    <div class="card">Permission Manager</div>
    <div class="card">Project Recovery</div>
  </div>
  <div class="workspace">
    <h3>Admin Terminal</h3>
    <input id="adminInput" placeholder="Enter a project administration command...">
    <button class="action" id="adminRun">Process</button>
    <div id="adminOutput">Ready.</div>
  </div>
</section>

<section id="settings" class="page hidden">
  <h1>Settings</h1>
  <p class="subtitle">Interface configuration.</p>
  <div class="workspace">
    <h3>Theme</h3>
    <select id="theme">
      <option value="purple">Neon Purple</option>
      <option value="blue">Neon Blue</option>
      <option value="green">Neon Green</option>
    </select>
    <button class="action" id="applyTheme">Apply Theme</button>
  </div>
</section>
</main>
</div>
<footer>S3IKA.JAILBREAK V5.0 · DEVELOPMENT ENVIRONMENT</footer>

<script>
const commands = [
  "/help","/menu","/code","/debug","/explain",
  "/optimize","/review","/build","/status","/reset",
  "/create","/analyze","/automate","/research",
  "/security","/deploy","/prototype","/architect",
  "/patch","/export","/forge","/bypass","/reverse",
  "/inject","/shell","/scrape","/modify","/fixall",
  "/roblox","/luau","/studio","/anticheat",
  "/remote","/robloxui","/robloxbuild",
  "/admin","/adminaudit","/adminconfig",
  "/adminpatch","/adminrollback"
];

document.getElementById("count").textContent = commands.length;

function openPage(id) {
  document.querySelectorAll(".page").forEach(p =>
    p.classList.toggle("hidden", p.id !== id)
  );
  document.querySelectorAll(".nav-btn").forEach(b =>
    b.classList.toggle("active", b.dataset.page === id)
  );
}

document.querySelectorAll("[data-page]").forEach(b =>
  b.addEventListener("click", () => openPage(b.dataset.page))
);

document.querySelectorAll("[data-go]").forEach(b =>
  b.addEventListener("click", () => openPage(b.dataset.go))
);

function renderCommands(query = "") {
  const list = document.getElementById("commandList");
  list.replaceChildren();

  commands.filter(c => c.includes(query.toLowerCase()))
    .forEach(command => {
      const item = document.createElement("div");
      item.className = "command";

      const code = document.createElement("code");
      code.textContent = command;

      const button = document.createElement("button");
      button.className = "action";
      button.textContent = "Copy";
      button.addEventListener("click", async () => {
        try {
          await navigator.clipboard.writeText(command);
          button.textContent = "Copied!";
          setTimeout(() => button.textContent = "Copy", 1200);
        } catch {
          button.textContent = "Copy unavailable";
        }
      });

      item.append(code, button);
      list.append(item);
    });
}

document.getElementById("search").addEventListener("input", e =>
  renderCommands(e.target.value)
);

renderCommands();

document.getElementById("generate").addEventListener("click", () => {
  const lang = document.getElementById("language").value;
  const req = document.getElementById("request").value.trim();
  if (!req) return alert("Enter a development request.");

  document.getElementById("output").textContent =
    "DEVELOPMENT REQUEST\nLanguage: " + lang +
    "\nTask: " + req +
    "\n\nThis standalone interface prepares requests. Connect an AI API or backend to generate actual code.";
});

document.getElementById("robloxGenerate").addEventListener("click", () => {
  const req = document.getElementById("robloxRequest").value.trim();
  if (!req) return alert("Describe your Roblox system.");

  document.getElementById("robloxRequest").value =
    "Roblox Luau development request: " + req;
  alert("Request prepared.");
});

document.getElementById("adminRun").addEventListener("click", () => {
  const command = document.getElementById("adminInput").value.trim();
  document.getElementById("adminOutput").textContent =
    command ? "Project request received: " + command :
    "Please enter a command.";
});

document.getElementById("applyTheme").addEventListener("click", () => {
  const value = document.getElementById("theme").value;
  const colors = {
    purple: "#a66cff",
    blue: "#55caff",
    green: "#63e6a8"
  };
  document.documentElement.style.setProperty("--purple", colors[value]);
  alert("Theme accent updated.");
});
</script>
</body>
</html>
