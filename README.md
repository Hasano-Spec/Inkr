[inkr.html](https://github.com/user-attachments/files/35683577/inkr.html)
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Inkr</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;600;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#0b0c11;--panel:#14161e;--line:#262a37;--text:#eceef5;--mute:#8b90a3;--ink:#a094ff;--ink2:#ff7ab8;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--text);font:400 16px/1.5 "Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",sans-serif}
button,input,select{font:inherit;color:inherit}
button{cursor:pointer}
:focus-visible{outline:2px solid var(--ink);outline-offset:2px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;display:flex;align-items:center;gap:16px;padding:14px clamp(16px,4vw,48px);background:rgba(11,12,17,.82);backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
.logo{font-weight:800;font-size:28px;letter-spacing:-.04em;display:flex;align-items:center;gap:8px}
.logo i{width:12px;height:16px;background:linear-gradient(160deg,var(--ink),var(--ink2));border-radius:50% 50% 50% 50%/62% 62% 38% 38%;display:inline-block}
.sp{flex:1}
.btn{border:1px solid var(--line);background:var(--panel);padding:8px 16px;border-radius:999px;transition:border-color .15s,background .15s}
.btn:hover{border-color:var(--ink)}
.btn.pri{background:var(--ink);border-color:var(--ink);color:#0b0c11;font-weight:600}
.who{color:var(--mute);font-size:14px}
.badge{background:var(--ink2);color:#0b0c11;font-size:12px;font-weight:600;padding:2px 8px;border-radius:999px;margin-left:6px}
.hero{padding:clamp(40px,9vw,110px) clamp(16px,4vw,48px) 28px;max-width:1200px;margin:auto}
.hero h1{font-size:clamp(44px,9vw,116px);line-height:.92;letter-spacing:-.05em;margin:0 0 18px;font-weight:800}
.hero h1 span{background:linear-gradient(100deg,var(--ink),var(--ink2));-webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{max-width:46ch;color:var(--mute);margin:0}
.bar{display:flex;gap:8px;flex-wrap:wrap;padding:12px clamp(16px,4vw,48px);max-width:1200px;margin:auto}
.chip{border:1px solid var(--line);background:transparent;padding:8px 18px;border-radius:999px;color:var(--mute)}
.chip[aria-pressed=true]{background:var(--text);color:#0b0c11;border-color:var(--text);font-weight:600}
main{max-width:1200px;margin:auto;padding:12px clamp(16px,4vw,48px) 80px}
.grid{columns:260px;column-gap:18px}
.card{break-inside:avoid;margin:0 0 18px;background:var(--panel);border:1px solid var(--line);border-radius:14px;overflow:hidden;cursor:pointer;position:relative;width:100%;text-align:left;padding:0;display:block}
.card:hover{border-color:var(--ink)}
.card img{display:block;width:100%;height:auto}
.card.locked img{filter:blur(18px) brightness(.55);transform:scale(1.06)}
.card .imgw{overflow:hidden;position:relative}
.lock{position:absolute;inset:0;display:grid;place-items:center;text-align:center;font-weight:600;font-size:14px}
.lock svg{display:block;margin:0 auto 6px}
.meta{padding:12px 14px}
.meta b{display:block;font-weight:600}
.meta small{color:var(--mute)}
.tag{position:absolute;top:10px;left:10px;font-size:12px;background:rgba(11,12,17,.75);padding:2px 10px;border-radius:999px;border:1px solid var(--line)}
h2.ar{font-size:22px;letter-spacing:-.02em;margin:34px 0 14px;display:flex;gap:10px;align-items:baseline}
h2.ar small{color:var(--mute);font-weight:400;font-size:14px}
.empty{color:var(--mute);padding:60px 0;text-align:center}
dialog{background:var(--panel);color:var(--text);border:1px solid var(--line);border-radius:18px;padding:24px;width:min(420px,92vw);max-height:92vh}
dialog::backdrop{background:rgba(0,0,0,.7);backdrop-filter:blur(4px)}
dialog.wide{width:min(900px,96vw);padding:16px}
dialog h3{margin:0 0 14px;font-size:22px;letter-spacing:-.02em}
label{display:block;font-size:14px;color:var(--mute);margin:12px 0 4px}
input[type=text],input[type=email],input[type=password],select{width:100%;background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px 12px}
input[type=file]{width:100%;color:var(--mute)}
.row{display:flex;gap:8px;justify-content:flex-end;margin-top:20px;align-items:center}
.chk{display:flex;gap:8px;align-items:center;color:var(--text);margin-top:14px}
.err{color:var(--ink2);font-size:14px;min-height:20px;margin-top:8px}
.pages img{display:block;width:100%;margin:0 0 6px;border-radius:8px}
.pages{overflow:auto;max-height:76vh}
.viewhead{display:flex;align-items:center;gap:12px;margin-bottom:12px}
.link{background:none;border:0;color:var(--ink);padding:0;text-decoration:underline}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<header>
  <div class="logo"><i></i>Inkr</div>
  <div class="sp"></div>
  <span class="who" id="who"></span>
  <button class="btn" id="upBtn" hidden>Upload</button>
  <button class="btn pri" id="authBtn">Sign in</button>
</header>

<section class="hero">
  <h1>Art that <span>stays</span> on the page.</h1>
  <p>Illustrations and manga from independent artists. Some work is members only. Sign in to read it.</p>
</section>

<nav class="bar" id="filters" aria-label="Filter works"></nav>
<main id="out"></main>

<dialog id="authDlg">
  <h3 id="authTitle">Sign in</h3>
  <label for="em">Email</label><input type="email" id="em" autocomplete="email">
  <label for="pw">Password</label><input type="password" id="pw" autocomplete="current-password">
  <div class="err" id="authErr" role="alert"></div>
  <div class="row">
    <button class="link" id="authSwap" type="button">Create an account</button>
    <div class="sp"></div>
    <button class="btn" id="authCancel" type="button">Cancel</button>
    <button class="btn pri" id="authGo" type="button">Sign in</button>
  </div>
</dialog>

<dialog id="upDlg">
  <h3>Upload work</h3>
  <label for="ut">Title</label><input type="text" id="ut">
  <label for="ua">Artist</label><input type="text" id="ua">
  <label for="uk">Type</label>
  <select id="uk"><option value="illustration">Illustration</option><option value="manga">Manga</option></select>
  <label for="uf">Images (select several pages for manga)</label>
  <input type="file" id="uf" accept="image/*" multiple>
  <label class="chk"><input type="checkbox" id="ul"> Members only</label>
  <div class="err" id="upErr" role="alert"></div>
  <div class="row">
    <button class="btn" id="upCancel" type="button">Cancel</button>
    <button class="btn pri" id="upGo" type="button">Publish</button>
  </div>
</dialog>

<dialog id="viewDlg" class="wide">
  <div class="viewhead"><h3 id="vt" style="margin:0"></h3><small id="vm" style="color:var(--mute)"></small><div class="sp"></div>
    <button class="btn" id="delBtn" hidden>Delete</button><button class="btn" id="vClose">Close</button></div>
  <div class="pages" id="vp"></div>
</dialog>

<script>
"use strict";
// ---- Config ----
// Whoever signs up with this email becomes admin automatically.
const OWNER_EMAIL = "owner@inkr.dev";

// ---- Storage helpers ----
const store = {
  get(k, d) { try { const v = localStorage.getItem(k); return v ? JSON.parse(v) : d; } catch { return d; } },
  set(k, v) { try { localStorage.setItem(k, JSON.stringify(v)); return true; } catch { return false; } }
};
const $ = id => document.getElementById(id);
const esc = s => String(s).replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));

// ---- Generated artwork for seed content ----
function art(seed, h = 400) {
  let s = seed * 9301 + 49297;
  const r = () => (s = (s * 9301 + 49297) % 233280) / 233280;
  const hue = Math.floor(r() * 360);
  let g = "";
  for (let i = 0; i < 7; i++) {
    const x = r() * 300, y = r() * h, rad = 30 + r() * 110;
    g += `<circle cx="${x|0}" cy="${y|0}" r="${rad|0}" fill="hsl(${(hue + r() * 80) % 360} 70% ${35 + r() * 30}%)" opacity=".65"/>`;
  }
  g += `<path d="M0 ${h*.7|0} Q150 ${h*(.4+r()*.3)|0} 300 ${h*.65|0} V${h} H0Z" fill="#0b0c11" opacity=".55"/>`;
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 ${h}"><rect width="300" height="${h}" fill="hsl(${hue} 40% 14%)"/>${g}</svg>`;
  return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
}
const SEED = [
  ["Tidewater", "Mira Okonkwo", "illustration", false, 1, 420],
  ["Paper Lanterns, Ch. 1", "Haru Sato", "manga", false, 2, 520],
  ["Night Market", "Mira Okonkwo", "illustration", true, 3, 360],
  ["Glass Orchard", "Lena Voss", "illustration", false, 4, 480],
  ["Paper Lanterns, Ch. 2", "Haru Sato", "manga", true, 5, 520],
  ["Static Bloom", "Lena Voss", "illustration", true, 6, 400],
  ["Ash & Ember, Ch. 1", "Dae-jun Park", "manga", false, 7, 540],
  ["Low Orbit", "Dae-jun Park", "illustration", false, 8, 340]
].map(([title, artist, type, locked, n, h], i) => ({
  id: "seed" + i, title, artist, type, locked, seed: true,
  pages: type === "manga" ? [art(n, h), art(n + 20, h), art(n + 40, h)] : [art(n, h)]
}));

// ---- State ----
let uploads = store.get("inkr.items", []);
let users = store.get("inkr.users", {});
let session = store.get("inkr.session", null);
let filter = "all";
let authMode = "in";
let openId = null;
const items = () => [...uploads, ...SEED];
const isAdmin = () => session && session.admin;

// ---- Auth ----
async function hash(t) {
  if (!crypto.subtle) return btoa(t);
  const b = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(t));
  return [...new Uint8Array(b)].map(x => x.toString(16).padStart(2, "0")).join("");
}
function setAuthMode(m) {
  authMode = m;
  $("authTitle").textContent = m === "in" ? "Sign in" : "Create account";
  $("authGo").textContent = m === "in" ? "Sign in" : "Create account";
  $("authSwap").textContent = m === "in" ? "Create an account" : "I already have an account";
  $("pw").autocomplete = m === "in" ? "current-password" : "new-password";
  $("authErr").textContent = "";
}
function openAuth(m = "in") { setAuthMode(m); $("em").value = ""; $("pw").value = ""; $("authDlg").showModal(); $("em").focus(); }
$("authSwap").onclick = () => setAuthMode(authMode === "in" ? "up" : "in");
$("authCancel").onclick = () => $("authDlg").close();
$("authGo").onclick = async () => {
  const email = $("em").value.trim().toLowerCase(), pw = $("pw").value;
  const err = m => ($("authErr").textContent = m);
  if (!/^\S+@\S+\.\S+$/.test(email)) return err("Enter a valid email address.");
  if (pw.length < 6) return err("Password must be at least 6 characters.");
  const h = await hash(pw);
  if (authMode === "up") {
    if (users[email]) return err("That email already has an account.");
    users[email] = { h, admin: email === OWNER_EMAIL };
    if (!store.set("inkr.users", users)) return err("Could not save your account (storage unavailable).");
  } else if (!users[email] || users[email].h !== h) {
    return err("Email or password is incorrect.");
  }
  session = { email, admin: !!users[email].admin };
  store.set("inkr.session", session);
  $("authDlg").close();
  render();
};
$("authBtn").onclick = () => {
  if (session) { session = null; store.set("inkr.session", null); render(); }
  else openAuth("in");
};

// ---- Render ----
const FILTERS = [["all", "All"], ["illustration", "Illustrations"], ["manga", "Manga"], ["members", "Members only"]];
const LOCK = '<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="4" y="11" width="16" height="10" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg>';

function render() {
  $("who").innerHTML = session ? esc(session.email) + (session.admin ? '<span class="badge">admin</span>' : "") : "";
  $("authBtn").textContent = session ? "Sign out" : "Sign in";
  $("authBtn").className = session ? "btn" : "btn pri";
  $("upBtn").hidden = !session;

  $("filters").innerHTML = FILTERS.map(([k, l]) =>
    `<button class="chip" type="button" data-f="${k}" aria-pressed="${filter === k}">${l}</button>`).join("");

  const list = items().filter(it => filter === "all" || (filter === "members" ? it.locked : it.type === filter));
  if (!list.length) { $("out").innerHTML = '<div class="empty">Nothing here yet.</div>'; return; }

  const groups = {};
  list.forEach(it => (groups[it.artist] = groups[it.artist] || []).push(it));
  $("out").innerHTML = Object.entries(groups).map(([artist, arr]) => `
    <h2 class="ar">${esc(artist)}<small>${arr.length} work${arr.length > 1 ? "s" : ""}</small></h2>
    <div class="grid">${arr.map(it => {
      const lk = it.locked && !session;
      return `<button class="card${lk ? " locked" : ""}" type="button" data-id="${esc(it.id)}">
        <div class="imgw"><img src="${it.pages[0]}" alt="${esc(it.title)}" loading="lazy">
          <span class="tag">${it.type === "manga" ? "Manga · " + it.pages.length + "p" : "Illustration"}${it.locked ? " · Members" : ""}</span>
          ${lk ? `<div class="lock"><div>${LOCK}Members only</div></div>` : ""}</div>
        <div class="meta"><b>${esc(it.title)}</b><small>${esc(it.artist)}</small></div></button>`;
    }).join("")}</div>`).join("");
}
$("filters").onclick = e => { const b = e.target.closest("[data-f]"); if (b) { filter = b.dataset.f; render(); } };
$("out").onclick = e => {
  const c = e.target.closest("[data-id]"); if (!c) return;
  const it = items().find(x => x.id === c.dataset.id); if (!it) return;
  if (it.locked && !session) return openAuth("in");
  openId = it.id;
  $("vt").textContent = it.title;
  $("vm").textContent = it.artist;
  $("vp").innerHTML = it.pages.map((p, i) => `<img src="${p}" alt="${esc(it.title)} page ${i + 1}">`).join("");
  $("delBtn").hidden = it.seed || !(isAdmin() || (session && it.owner === session.email));
  $("viewDlg").showModal();
};
$("vClose").onclick = () => $("viewDlg").close();
$("delBtn").onclick = () => {
  if (!confirm("Delete this work?")) return;
  uploads = uploads.filter(u => u.id !== openId);
  store.set("inkr.items", uploads);
  $("viewDlg").close();
  render();
};

// ---- Upload ----
$("upBtn").onclick = () => { $("upErr").textContent = ""; $("upDlg").showModal(); };
$("upCancel").onclick = () => $("upDlg").close();
function shrink(file, max = 900) {
  return new Promise((res, rej) => {
    const url = URL.createObjectURL(file), img = new Image();
    img.onload = () => {
      const k = Math.min(1, max / Math.max(img.width, img.height));
      const c = document.createElement("canvas");
      c.width = Math.round(img.width * k); c.height = Math.round(img.height * k);
      c.getContext("2d").drawImage(img, 0, 0, c.width, c.height);
      URL.revokeObjectURL(url);
      res(c.toDataURL("image/jpeg", .8));
    };
    img.onerror = () => { URL.revokeObjectURL(url); rej(new Error("bad image")); };
    img.src = url;
  });
}
$("upGo").onclick = async () => {
  const err = m => ($("upErr").textContent = m);
  const title = $("ut").value.trim(), artist = $("ua").value.trim(), files = [...$("uf").files];
  if (!title || !artist) return err("Add a title and an artist.");
  if (!files.length) return err("Choose at least one image.");
  const type = $("uk").value;
  try {
    const pages = await Promise.all((type === "manga" ? files : files.slice(0, 1)).map(f => shrink(f)));
    uploads.unshift({ id: "u" + Date.now(), title, artist, type, locked: $("ul").checked, pages, owner: session.email });
    if (!store.set("inkr.items", uploads)) { uploads.shift(); return err("Storage is full. Try fewer or smaller images."); }
    $("upDlg").close();
    ["ut", "ua", "uf"].forEach(i => ($(i).value = ""));
    $("ul").checked = false;
    render();
  } catch { err("One of those files could not be read as an image."); }
};

// ---- Boot ----
if (session && !users[session.email]) session = null;
render();
</script>
</body>
</html>
