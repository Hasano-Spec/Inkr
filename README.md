<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Inkr — Arts by Humans</title>
<meta name="description" content="Inkr is a gallery website for sharing art made by human hands. Browse illustrations and manga from independent artists, create an account, and publish your own work.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;600;800&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
:root{color-scheme:dark;--bg:#0b0c11;--panel:#14161e;--line:#262a37;--text:#eceef5;--mute:#8b90a3;--ink:#a094ff;--ink2:#ff7ab8;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--text);font:400 16px/1.5 "Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",sans-serif}
button,input,select{font:inherit;color:inherit}
button{cursor:pointer}
button:disabled{opacity:.5;cursor:not-allowed}
:focus-visible{outline:2px solid var(--ink);outline-offset:2px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;display:flex;align-items:center;gap:12px;padding:14px clamp(16px,4vw,48px);background:rgba(11,12,17,.88);backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
.logo{font-weight:800;font-size:28px;letter-spacing:-.04em;display:flex;align-items:center;gap:8px}
.logo i{width:12px;height:16px;background:linear-gradient(160deg,var(--ink),var(--ink2));border-radius:50% 50% 50% 50%/62% 62% 38% 38%;display:inline-block}
.sp{flex:1}
.btn{border:1px solid var(--line);background:var(--panel);padding:8px 16px;border-radius:999px;transition:border-color .15s}
.btn:hover:not(:disabled){border-color:var(--ink)}
.btn.pri{background:var(--ink);border-color:var(--ink);color:#0b0c11;font-weight:600}
.who{color:var(--mute);font-size:14px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;max-width:30vw}
.hero{padding:clamp(40px,8vw,96px) clamp(16px,4vw,48px) 20px;max-width:1200px;margin:auto}
.hero h1{font-size:clamp(44px,9vw,110px);line-height:.92;letter-spacing:-.05em;margin:0 0 20px;font-weight:800}
.hero h1 span{background:linear-gradient(100deg,var(--ink),var(--ink2));-webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{max-width:56ch;color:var(--mute);margin:0 0 8px}
.hero p b{color:var(--text)}
.bar{display:flex;gap:8px;flex-wrap:wrap;padding:12px clamp(16px,4vw,48px);max-width:1200px;margin:auto}
.chip{border:1px solid var(--line);background:transparent;padding:8px 18px;border-radius:999px;color:var(--mute)}
.chip[aria-pressed="true"]{background:var(--text);color:#0b0c11;border-color:var(--text);font-weight:600}
main{max-width:1200px;margin:auto;padding:12px clamp(16px,4vw,48px) 80px}
.grid{columns:260px;column-gap:18px}
.card{break-inside:avoid;margin:0 0 18px;background:var(--panel);border:1px solid var(--line);border-radius:14px;overflow:hidden;cursor:pointer;position:relative;width:100%;text-align:left;padding:0;display:block}
.card:hover{border-color:var(--ink)}
.card img{display:block;width:100%;height:auto}
.card.locked img{filter:blur(18px) brightness(.55);transform:scale(1.06)}
.imgw{overflow:hidden;position:relative;display:block}
.lock{position:absolute;inset:0;display:grid;place-items:center;text-align:center;font-weight:600;font-size:14px}
.lock svg{display:block;margin:0 auto 6px}
.meta{padding:12px 14px;display:block}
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
input[type="text"],input[type="email"],input[type="password"],select{width:100%;background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px 12px}
input[type="file"]{width:100%;color:var(--mute)}
.row{display:flex;gap:8px;justify-content:flex-end;margin-top:20px;align-items:center}
.chk{display:flex;gap:8px;align-items:center;color:var(--text);margin-top:14px}
.err{color:var(--ink2);font-size:14px;min-height:20px;margin-top:8px}
.pages{overflow:auto;max-height:76vh}
.pages img{display:block;width:100%;margin:0 0 6px;border-radius:8px}
.viewhead{display:flex;align-items:center;gap:12px;margin-bottom:12px;flex-wrap:wrap}
.viewhead h3{margin:0}
.viewhead small{color:var(--mute)}
.link{background:none;border:0;color:var(--ink);padding:0;text-decoration:underline}
.status{font-size:12px;padding:3px 10px;border-radius:999px;border:1px solid var(--line);color:var(--mute)}
.status.ok{color:#6ee7b7;border-color:rgba(110,231,183,.35)}
.status.bad{color:var(--ink2);border-color:rgba(255,122,184,.4)}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<header>
  <div class="logo"><i></i>Inkr</div>
  <span class="status" id="dbStatus">Connecting…</span>
  <div class="sp"></div>
  <span class="who" id="who"></span>
  <button class="btn pri" id="upBtn" type="button" hidden>Upload</button>
  <button class="btn" id="authBtn" type="button">Sign in</button>
</header>

<section class="hero">
  <h1>Arts by <span>Humans</span></h1>
  <p><b>Inkr</b> is a website for sharing art made by human hands. Illustrators and manga artists can publish their work here, and anyone can browse it.</p>
  <p>Create an account or sign in to upload your own illustrations and manga, and to read members-only work.</p>
</section>

<nav class="bar" id="filters" aria-label="Filter works"></nav>
<main id="out"><div class="empty">Loading shared gallery…</div></main>

<dialog id="authDlg">
  <form id="authForm" novalidate>
    <h3 id="authTitle">Sign in</h3>
    <label for="em">Email</label><input type="email" id="em" autocomplete="email" required>
    <label for="pw">Password</label><input type="password" id="pw" autocomplete="current-password" required>
    <div class="err" id="authErr" role="alert"></div>
    <div class="row">
      <button class="link" id="authSwap" type="button">Create an account</button>
      <div class="sp"></div>
      <button class="btn" id="authCancel" type="button">Cancel</button>
      <button class="btn pri" id="authGo" type="submit">Sign in</button>
    </div>
  </form>
</dialog>

<dialog id="upDlg">
  <form id="upForm" novalidate>
    <h3>Upload work</h3>
    <label for="ut">Title</label><input type="text" id="ut" required>
    <label for="ua">Artist name</label><input type="text" id="ua" required>
    <label for="uk">Type</label>
    <select id="uk"><option value="illustration">Illustration</option><option value="manga">Manga</option></select>
    <label for="uf">Images (select several pages for manga)</label>
    <input type="file" id="uf" accept="image/*" multiple required>
    <label class="chk" for="ul"><input type="checkbox" id="ul"> Members only</label>
    <div class="err" id="upErr" role="alert"></div>
    <div class="row">
      <button class="btn" id="upCancel" type="button">Cancel</button>
      <button class="btn pri" id="upGo" type="submit">Publish</button>
    </div>
  </form>
</dialog>

<dialog id="viewDlg" class="wide">
  <div class="viewhead">
    <h3 id="vt"></h3>
    <small id="vm"></small>
    <div class="sp"></div>
    <button class="btn" id="delBtn" type="button" hidden>Delete</button>
    <button class="btn" id="vClose" type="button">Close</button>
  </div>
  <div class="pages" id="vp"></div>
</dialog>

<script>
"use strict";

var SUPABASE_URL = "https://iydaqeqwffkozshkfqed.supabase.co";
var SUPABASE_ANON_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Iml5ZGFxZXF3ZmZrb3pzaGtmcWVkIiwicm9sZSI6ImFub24iLCJpYXQiOjE3OTY3MzUzNTYsImV4cCI6MjExMjMxMTM1Nn0.FtIF9zhrJbVcdW25aCwktgoBcHIJ5ItZsYlsT1QVEz8";

function $(id) {
  return document.getElementById(id);
}

var ESC = { "&": "&amp;", "<": "&lt;", ">": "&gt;", "\"": "&quot;", "'": "&#39;" };
function esc(s) {
  return String(s).replace(/[&<>"']/g, function (c) { return ESC[c]; });
}

var store = {
  get: function (k, d) {
    try {
      var v = localStorage.getItem(k);
      return v ? JSON.parse(v) : d;
    } catch (e) {
      return d;
    }
  },
  set: function (k, v) {
    try {
      localStorage.setItem(k, JSON.stringify(v));
      return true;
    } catch (e) {
      return false;
    }
  }
};

var isConfigured = SUPABASE_URL.indexOf("https://") === 0 && SUPABASE_ANON_KEY.length > 20;
var sb = (isConfigured && window.supabase) ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;

var uploads = [];
var loading = true;
var session = store.get("inkr.session", null);
var filter = "all";
var authMode = "in";
var current = null;

function setStatus(text, ok) {
  var el = $("dbStatus");
  el.textContent = text;
  el.className = "status " + (ok ? "ok" : "bad");
}

function hash(t) {
  if (!(window.crypto && window.crypto.subtle)) {
    return Promise.resolve(btoa(unescape(encodeURIComponent(t))));
  }
  return window.crypto.subtle.digest("SHA-256", new TextEncoder().encode(t)).then(function (b) {
    var arr = Array.prototype.slice.call(new Uint8Array(b));
    return arr.map(function (x) {
      var hex = x.toString(16);
      return hex.length < 2 ? "0" + hex : hex;
    }).join("");
  });
}

// --- Load Gallery from Cloud Database ---
function loadGallery() {
  if (!sb) {
    loading = false;
    setStatus("Setup needed", false);
    $("out").innerHTML = "<div class=\"empty\">Paste your <b>SUPABASE_URL</b> and <b>SUPABASE_ANON_KEY</b> into the script to connect your gallery.</div>";
    return Promise.resolve();
  }

  return sb
    .from("inkr_works")
    .select("*")
    .order("created_at", { ascending: false })
    .then(function (res) {
      loading = false;
      if (res.error) {
        setStatus("DB Error", false);
        $("out").innerHTML = "<div class=\"empty\">Database error: " + esc(res.error.message) + "</div>";
        return;
      }
      uploads = res.data || [];
      setStatus("Live · " + uploads.length + " works", true);
      paint();
    });
}

// --- Authentication ---
function setAuthMode(m) {
  authMode = m;
  $("authTitle").textContent = m === "in" ? "Sign in" : "Create account";
  $("authGo").textContent = m === "in" ? "Sign in" : "Create account";
  $("authSwap").textContent = m === "in" ? "Create an account" : "I have an account";
  $("pw").autocomplete = m === "in" ? "current-password" : "new-password";
  $("authErr").textContent = "";
}

function openAuth(m) {
  setAuthMode(m || "in");
  $("authDlg").showModal();
  setTimeout(function () { $("em").focus(); }, 30);
}

$("authSwap").onclick = function () {
  setAuthMode(authMode === "in" ? "up" : "in");
};
$("authCancel").onclick = function () {
  $("authDlg").close();
};

$("authForm").onsubmit = function (e) {
  e.preventDefault();
  if (!sb) {
    $("authErr").textContent = "Configure SUPABASE_URL and SUPABASE_ANON_KEY first.";
    return;
  }

  var email = $("em").value.trim().toLowerCase();
  var pw = $("pw").value;
  if (!/^\S+@\S+\.\S+$/.test
