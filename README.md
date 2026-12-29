<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dedicated Painter — Team Skills Review</title>
  <style>
    :root { --bg:#f7f5f0; --card:#fff; --ink:#172536; --muted:#5b6775; --line:#d9e0e7; --accent:#145369; }
    * { box-sizing: border-box; }
    body { margin:0; font-family: system-ui, -apple-system, sans-serif; background:var(--bg); color:var(--ink); padding:24px; }
    .wrap { max-width:860px; margin:0 auto; }
    .top { display:flex; flex-wrap:wrap; justify-content:space-between; gap:12px; align-items:center; margin-bottom:16px; }
    h1 { margin:0; font-size:24px; }
    .sub { color:var(--muted); font-size:13px; margin-top:4px; }
    .actions { display:flex; gap:8px; flex-wrap:wrap; }
    button { border:1px solid var(--line); background:var(--card); color:var(--ink); padding:8px 12px; border-radius:8px; cursor:pointer; font-size:13px; }
    button.primary { background:var(--accent); color:#fff; border-color:var(--accent); }
    .group-title { margin:20px 0 8px; font-size:14px; font-weight:700; color:var(--accent); text-transform:uppercase; letter-spacing:.04em; }
    .row { display:flex; justify-content:space-between; align-items:center; background:var(--card); border:1px solid var(--line); border-radius:10px; padding:12px 16px; margin-bottom:8px; cursor:pointer; }
    .row:hover { border-color:var(--accent); }
    .badge { font-size:13px; font-weight:600; color:#b45309; }
    .badge.done { color:var(--accent); }
    .panel { background:var(--card); border:1px solid var(--line); border-radius:12px; padding:20px; }
    .skill { margin:14px 0; }
    .skill-label { font-weight:600; margin-bottom:6px; font-size:14px; }
    .scale { display:grid; grid-template-columns:repeat(10, 1fr); gap:6px; }
    .scale button { padding:8px 0; text-align:center; }
    .scale button.active { background:var(--accent); color:#fff; border-color:var(--accent); }
    textarea { width:100%; min-height:110px; border:1px solid var(--line); border-radius:8px; padding:10px; font:inherit; }
    .status { margin-left:10px; font-size:13px; color:var(--accent); }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="top">
      <div>
        <h1>Team Skills Review</h1>
        <div class="sub">Saved locally on this browser (localStorage). Export JSON regularly for backup.</div>
      </div>
      <div class="actions">
        <button onclick="exportJson()">Export JSON</button>
        <button onclick="document.getElementById('importFile').click()">Import JSON</button>
        <input id="importFile" type="file" accept="application/json" style="display:none" onchange="importJson(event)" />
      </div>
    </div>
    <div id="app"></div>
  </div>

  <script>
    const STORAGE_KEY = "dedicated_painter_skills_v1";
    const SKILLS = [
      "Interior painting", "Exterior painting", "Roof painting",
      "Plastering", "GIB fixing", "GIB stopping",
      "House washing", "Leading and advising others"
    ];
    const TEAM = [
      { id:"erik", group:"Painting", name:"Phat Vien Tran (Erik)", role:"Leading Hand / Painting Lead" },
      { id:"tan", group:"Painting", name:"Anh Tan Nguyen (Tan)", role:"Painter" },
      { id:"van", group:"Painting", name:"Nghia Nguyen (Van)", role:"Painter" },
      { id:"agga", group:"Painting", name:"Dinh Hoang Tran (Agga)", role:"Painter" },
      { id:"quok", group:"Plastering & GIB", name:"Tran Nguyen Quoc Dang (Quok)", role:"Lead Plasterer & GIB Stopper" },
      { id:"tony", group:"Subcontractors", name:"Tony Tran - Viet Brothers Ltd", role:"Sub-Contractor Lead" },
      { id:"bi", group:"Subcontractors", name:"Duy Huy Bui (Bi)", role:"Individual Subcontractor" },
      { id:"victor1", group:"Subcontractors", name:"Van Thang Tran (Victor 1)", role:"Individual Subcontractor" },
      { id:"victor2", group:"Subcontractors", name:"Van Hoan Pham (Victor 2)", role:"Individual Subcontractor" }
    ];

    let data = JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
    let currentId = null;

    function avgScore(entry) {
      if (!entry || !entry.scores) return null;
      const vals = Object.values(entry.scores).filter(v => typeof v === "number");
      if (!vals.length) return null;
      return (vals.reduce((a,b) => a+b, 0) / vals.length).toFixed(1);
    }

    function render() {
      const app = document.getElementById("app");
      if (!currentId) {
        const groups = [...new Set(TEAM.map(t => t.group))];
        app.innerHTML = groups.map(g => `
          <div class="group-title">${g}</div>
          ${TEAM.filter(t => t.group === g).map(person => {
            const avg = avgScore(data[person.id]);
            return `
              <div class="row" onclick="openPerson('${person.id}')">
                <div><strong>${person.name}</strong><div class="sub">${person.role}</div></div>
                <div class="badge ${avg ? "done" : ""}">${avg ? avg + " / 10" : "Not scored"}</div>
              </div>`;
          }).join("")}
        `).join("");
        return;
      }

      const person = TEAM.find(t => t.id === currentId);
      const entry = data[currentId] || { scores:{}, notes:"" };
      app.innerHTML = `
        <div class="panel">
          <button onclick="currentId=null;render()">← All team members</button>
          <h2 style="margin:12px 0 2px">${person.name}</h2>
          <div class="sub">${person.role}</div>
          <div class="sub" style="margin-top:6px">1–3 learning · 4–6 needs checking · 7–8 independent · 9–10 can train others. Tap a score again to clear.</div>
          ${SKILLS.map(skill => `
            <div class="skill">
              <div class="skill-label">${skill}</div>
              <div class="scale">
                ${Array.from({length:10}, (_,i) => i+1).map(n => `
                  <button class="${entry.scores[skill] === n ? "active" : ""}" onclick="setScore('${skill}', ${n})">${n}</button>
                `).join("")}
              </div>
            </div>`).join("")}
          <div class="skill">
            <div class="skill-label">Scope of work and notes</div>
            <textarea id="notesInput" placeholder="What work can they do on their own? What work do you usually assign them?">${entry.notes || ""}</textarea>
          </div>
          <button class="primary" onclick="savePerson()">Save review</button>
          <span id="saveMsg" class="status"></span>
        </div>`;
    }

    function openPerson(id) { currentId = id; render(); }

    function setScore(skill, n) {
      const entry = data[currentId] || { scores:{}, notes:"" };
      entry.scores[skill] = entry.scores[skill] === n ? null : n;
      data[currentId] = entry;
      render();
    }
const WEB_APP_URL = "https://script.google.com/macros/s/AKfycbyNZHGvnqE2EkMHlG0JopzkDXFNxC--kNIKiBIPu96g5LEKzlNPYpPmXyX63Q2vbsA/exec";
    async function savePerson() {
  const entry = data[currentId] || { scores: {}, notes: "" };
  entry.notes = document.getElementById("notesInput").value;
  entry.updatedAt = new Date().toISOString();
  data[currentId] = entry;
  localStorage.setItem(STORAGE_KEY, JSON.stringify(data));

  const statusEl = document.getElementById("saveMsg");
  statusEl.textContent = "Saving...";

  const person = TEAM.find(t => t.id === currentId);
  const payload = {
    personId: currentId,
    personName: person ? person.name : currentId,
    role: person ? person.role : "",
    scores: entry.scores,
    notes: entry.notes,
    updatedAt: entry.updatedAt
  };

  try {
    await fetch(WEB_APP_URL, {
      method: "POST",
      mode: "no-cors",
      headers: { "Content-Type": "text/plain;charset=utf-8" },
      body: JSON.stringify(payload)
    });
    statusEl.textContent = "Saved locally & sent to Sheet";
  } catch (err) {
    statusEl.textContent = "Saved locally only (check network)";
  }
}
    const entry = data[currentId] || { scores:{}, notes:"" };
      entry.notes = document.getElementById("notesInput").value;
      entry.updatedAt = new Date().toISOString();
      data[currentId] = entry;
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      document.getElementById("saveMsg").textContent = "Saved on this device";
    }

    function exportJson() {
      const blob = new Blob([JSON.stringify(data, null, 2)], { type:"application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = `dedicated-painter-reviews-${new Date().toISOString().slice(0,10)}.json`;
      a.click();
    }

    function importJson(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        data = JSON.parse(reader.result);
        localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
        render();
      };
      reader.readAsText(file);
    }

    render();
  </script>
</body>
</html>
