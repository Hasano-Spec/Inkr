<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Inkr</title>
<meta name="claude:search" content="Inkr is a gallery website for sharing human-made art. Visitors browse illustrations and manga from independent artists, create an account, sign in and upload their own work. Dark theme with a purple-pink accent, similar to an art portfolio community.">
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
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;display:flex;align-items:center;gap:12px;padding:14px clamp(16px,4vw,48px);background:rgba(11,12,17,.88);backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
.logo{font-weight:800;font-size:28px;letter-spacing:-.04em;display:flex;align-items:center;gap:8px}
.logo i{width:12px;height:16px;background:linear-gradient(160deg,var(--ink),var(--ink2));border-radius:50% 50% 50% 50%/62% 62% 38% 38%;display:inline-block}
.sp{flex:1}
.btn{border:1px solid var(--line);background:var(--panel);padding:8px 16px;border-radius:999px;transition:border-color .15s}
.btn:hover{border-color:var(--ink)}
.btn.pri{background:var(--ink);border-color:var(--ink);color:#0b0c11;font-weight:600}
.who{color:var(--mute);font-size:14px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;max-width:30vw}
.hero{padding:clamp(40px,8vw,96px) clamp(16px,4vw,48px) 20px;max-width:1200px;margin:auto}
.hero h1{font-size:clamp(44px,9vw,110px);line-height:.92;letter-spacing:-.05em;margin:0 0 20px;font-weight:800}
.hero h1 span{background:linear-gradient(100deg,var(--ink),var(--ink2));-webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{max-width:56ch;color:var(--mute);margin:0 0 8px}
.hero p b{color:var(--text)}
.bar{display:flex;gap:8px;flex-wrap:wrap;padding:12px clamp(16px,4vw,48px);max-width:1200px;margin:auto}
.chip{border:1px solid var(--line);background:transparent;padding:8px 18px;border-radius:999px;color:var(--mute)}
.chip[aria-pressed=true]{background:var(--text);color:#0b0c11;border-color:var(--text);font-weight:600}
main{max-width:1200px;margin:auto;padding:12px clamp(16px,4vw,48px) 80px}
.grid{columns:260px;column-gap:18px}
.card{break-inside:avoid;margin:0 0 18px;background:var(--panel);border:1px solid var(--line);border-radius:14px;overflow:hidden;cursor:pointer;position:relative;width:100%;text-align:left;padding:0;display:block}
.card:hover{border-color:var(--ink)}
.card img{display:block;width:100%;height:auto}
.card.locked img{filter:blur(18px) brightness(.55);transform:scale(1.06)}
.imgw{overflow:hidden;position:relative}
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
dialog::backdrop{background:rgba(0,0,0,.7)}
dialog.wide{width:min(900px,96vw);padding:16px}
dialog h3{margin:0 0 14px;font-size:22px;letter-spacing:-.02em}
label{display:block;font-size:14px;color:var(--mute);margin:12px 0 4px}
input[type=text],input[type=email],input[type=password],select{width:100%;background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px 12px}
input[type=file]{width:100%;color:var(--mute)}
.row{display:flex;gap:8px;justify-content:flex-end;margin-top:20px;align-items:center}
.chk{display:flex;gap:8px;align-items:center;color:var(--text);margin-top:14px}
.err{color:var(--ink2);font-size:14px;min-height:20px;margin-top:8px}
.pages{overflow:auto;max-height:76vh}
.pages img{display:block;width:100%;margin:0 0 6px;border-radius:8px}
.viewhead{display:flex;align-items:center;gap:12px;margin-bottom:12px;flex-wrap:wrap}
.link{background:none;border:0;color:var(--ink);padding:0;text-decoration:underline}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<header>
  <div class="logo"><i></i>Inkr</div>
  <div class="sp"></div>
  <span class="who" id="who"></span>
  <button class="btn pri" id="upBtn" type="button" hidden>Upload</button>
  <button class="btn" id="authBtn" type="button">Sign in</button>
</header>

<section class="hero">
  <h1>Arts by <span>Humans</span></h1>
  <p><b>Inkr</b> is a website for sharing art made by human hands. Illustrators and manga artists can publish their work here, and anyone can browse it.</p>
  <p>Create an account or sign in to upload your own illustrations and manga, and to read members-only work.</p>
  <p>Inkr คือเว็บไซต์สำหรับแชร์งานอาร์ตโดยฝีมือมนุษย์ สมัครสมาชิกหรือเข้าสู่ระบบเพื่ออัปโหลดงาน Illustration และ Manga ของคุณได้เลย</p>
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
  <label for="ua">Artist name</label><input type="text" id="ua">
  <label for="uk">Type</label>
  <select id="uk"><option value="illustration">Illustration</option><option value="manga">Manga</option></select>
  <label for="uf">Images (select several pages for manga)</label>
  <input type="file" id="uf" accept="image/*" multiple>
  <label class="chk" for="ul"><input type="checkbox" id="ul"> Members only</label>
  <div class="err" id="upErr" role="alert"></div>
  <div class="row">
    <button class="btn" id="upCancel" type="button">Cancel</button>
    <button class="btn pri" id="upGo" type="button">Publish</button>
  </div>
</dialog>

<dialog id="viewDlg" class="wide">
  <div class="viewhead"><h3 id="vt" style="margin:0"></h3><small id="vm" style="color:var(--mute)"></small><div class="sp"></div>
    <button class="btn" id="delBtn" type="button" hidden>Delete</button><button class="btn" id="vClose" type="button">Close</button></div>
  <div class="pages" id="vp"></div>
</dialog>

<script>
"use strict";
var store = {
  get: function (k, d) { try { var v = localStorage.getItem(k); return v ? JSON.parse(v) : d; } catch (e) { return d; } },
  set: function (k, v) { try { localStorage.setItem(k, JSON.stringify(v)); return true; } catch (e) { return false; } }
};
var $ = function (id) { return document.getElementById(id); };
var ESC = { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" };
function esc(s) { return String(s).replace(/[&<>"']/g, function (c) { return ESC[c]; }); }

var uploads = store.get("inkr.items", []);
var users = store.get("inkr.users", {});
var session = store.get("inkr.session", null);
var filter = "all";
var authMode = "in";
var current = null;

async function hash(t) {
  if (!(window.crypto && crypto.subtle)) return btoa(unescape(encodeURIComponent(t)));
  var b = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(t));
  return Array.from(new Uint8Array(b)).map(function (x) { return x.toString(16).padStart(2, "0"); }).join("");
}

function setAuthMode(m) {
  authMode = m;
  $("authTitle").textContent = m === "in" ? "Sign in" : "Create account";
  $("authGo").textContent = m === "in" ? "Sign in" : "Create account";
  $("authSwap").textContent = m === "in" ? "Create an account" : "I have an account";
  $("pw").autocomplete = m === "in" ? "current-password" : "new-password";
  $("authErr").textContent = "";
}
function openAuth(m) { setAuthMode(m || "in"); $("authDlg").showModal(); }
$("authSwap").onclick = function () { setAuthMode(authMode === "in" ? "up" : "in"); };
$("authCancel").onclick = function () { $("authDlg").close(); };
$("authGo").onclick = async function () {
  var email = $("em").value.trim().toLowerCase(), pw = $("pw").value;
  if (!/^\S+@\S+\.\S+$/.test(email)) { $("authErr").textContent = "Enter a valid email address."; return; }
  if (pw.length < 6) { $("authErr").textContent = "Password must be at least 6 characters."; return; }
  var h = await hash(pw);
  if (authMode === "up") {
    if (users[email]) { $("authErr").textContent = "That email already has an account. Sign in instead."; return; }
    users[email] = { h: h };
    store.set("inkr.users", users);
  } else if (!users[email] || users[email].h !== h) {
    $("authErr").textContent = "Email or password is incorrect."; return;
  }
  session = { email: email };
  store.set("inkr.session", session);
  $("authDlg").close(); $("pw").value = "";
  paint();
};
$("authBtn").onclick = function () {
  if (session) { session = null; store.set("inkr.session", null); paint(); } else openAuth("in");
};

var FILTERS = [["all", "All"], ["artists", "Artists"], ["illustration", "Illustrations"], ["manga", "Manga"]];
function paintFilters() {
  $("filters").innerHTML = FILTERS.map(function (f) {
    return '<button class="chip" type="button" data-k="' + f[0] + '" aria-pressed="' + (filter === f[0]) + '">' + f[1] + "</button>";
  }).join("");
  Array.prototype.forEach.call($("filters").querySelectorAll("button"), function (b) {
    b.onclick = function () { filter = b.dataset.k; paint(); };
  });
}
var LOCK = '<svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="4" y="10" width="16" height="11" rx="2"/><path d="M8 10V7a4 4 0 0 1 8 0v3"/></svg>';
function cardHTML(it) {
  var lk = it.locked && !session;
  var cnt = it.pages.length > 1 ? " · " + it.pages.length + " pages" : "";
  return '<button class="card' + (lk ? " locked" : "") + '" type="button" data-id="' + esc(it.id) + '">' +
    '<span class="imgw"><img src="' + it.pages[0] + '" alt="' + (lk ? "" : esc(it.title)) + '" loading="lazy">' +
    '<span class="tag">' + (it.type === "manga" ? "Manga" : "Illustration") + "</span>" +
    (lk ? '<span class="lock"><span>' + LOCK + "Sign in to view</span></span>" : "") + "</span>" +
    '<span class="meta"><b>' + esc(it.title) + "</b><small>" + esc(it.artist) + cnt + "</small></span></button>";
}
function paint() {
  $("who").textContent = session ? session.email : "";
  $("authBtn").textContent = session ? "Sign out" : "Sign in";
  $("upBtn").hidden = !session;
  paintFilters();
  var html = "";
  if (!uploads.length) {
    html = '<div class="empty">No work yet. ' + (session ? "Press Upload to share the first piece." : "Sign in to upload the first piece.") + "</div>";
  } else if (filter === "artists") {
    var by = {};
    uploads.forEach(function (i) { (by[i.artist] = by[i.artist] || []).push(i); });
    html = Object.keys(by).sort().map(function (a) {
      return '<h2 class="ar">' + esc(a) + "<small>" + by[a].length + " works</small></h2><div class=\"grid\">" + by[a].map(cardHTML).join("") + "</div>";
    }).join("");
  } else {
    var list = filter === "all" ? uploads : uploads.filter(function (i) { return i.type === filter; });
    html = list.length ? '<div class="grid">' + list.map(cardHTML).join("") + "</div>" : '<div class="empty">Nothing here yet.</div>';
  }
  $("out").innerHTML = html;
  Array.prototype.forEach.call($("out").querySelectorAll(".card"), function (c) {
    c.onclick = function () { openItem(c.dataset.id); };
  });
}

function openItem(id) {
  var it = uploads.filter(function (i) { return i.id === id; })[0];
  if (!it) return;
  if (it.locked && !session) { openAuth("in"); return; }
  current = it;
  $("vt").textContent = it.title;
  $("vm").textContent = it.artist;
  $("vp").innerHTML = it.pages.map(function (p, i) {
    return '<img src="' + p + '" alt="' + esc(it.title) + ', page ' + (i + 1) + '">';
  }).join("");
  $("delBtn").hidden = !(session && it.owner === session.email);
  $("viewDlg").showModal();
}
$("vClose").onclick = function () { $("viewDlg").close(); };
$("delBtn").onclick = function () {
  if (!current || !window.confirm) return;
  // alert/confirm are blocked in published pages, so delete directly
  uploads = uploads.filter(function (i) { return i.id !== current.id; });
  store.set("inkr.items", uploads);
  $("viewDlg").close(); paint();
};

$("upBtn").onclick = function () {
  if (!session) return;
  $("upErr").textContent = "";
  if (!$("ua").value) $("ua").value = session.email.split("@")[0];
  $("upDlg").showModal();
};
$("upCancel").onclick = function () { $("upDlg").close(); };
function shrink(file, max) {
  max = max || 1400;
  return new Promise(function (res, rej) {
    var img = new Image(), url = URL.createObjectURL(file);
    img.onload = function () {
      var k = Math.min(1, max / Math.max(img.width, img.height));
      var c = document.createElement("canvas");
      c.width = Math.round(img.width * k); c.height = Math.round(img.height * k);
      c.getContext("2d").drawImage(img, 0, 0, c.width, c.height);
      URL.revokeObjectURL(url);
      res(c.toDataURL("image/jpeg", 0.8));
    };
    img.onerror = function () { rej(new Error("bad image")); };
    img.src = url;
  });
}
$("upGo").onclick = async function () {
  if (!session) return;
  var title = $("ut").value.trim(), artist = $("ua").value.trim(), files = Array.prototype.slice.call($("uf").files);
  if (!title || !artist || !files.length) { $("upErr").textContent = "Add a title, an artist name and at least one image."; return; }
  $("upGo").disabled = true;
  try {
    var pages = [];
    for (var i = 0; i < files.length; i++) pages.push(await shrink(files[i]));
    var it = { id: "u" + Date.now(), title: title, artist: artist, type: $("uk").value, locked: $("ul").checked, owner: session.email, pages: pages };
    var next = [it].concat(uploads);
    if (!store.set("inkr.items", next)) { $("upErr").textContent = "Browser storage is full. Upload fewer or smaller images."; return; }
    uploads = next;
    $("upDlg").close();
    ["ut", "ua", "uf"].forEach(function (k) { $(k).value = ""; });
    $("ul").checked = false;
    paint();
  } catch (e) {
    $("upErr").textContent = "One of the files could not be read as an image.";
  } finally { $("upGo").disabled = false; }
};

paint();
</script>
</body>
</html>
