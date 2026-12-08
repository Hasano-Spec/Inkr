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

// =========================================================================
// PASTE YOUR SUPABASE URL & ANON KEY HERE (from Supabase > Settings > Data API)
// =========================================================================
var SUPABASE_URL = "https://iydaqeqwffkozshkfqed.supabase.co/rest/v1/";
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
  if (!/^\S+@\S+\.\S+$/.test(email)) {
    $("authErr").textContent = "Enter a valid email address.";
    return;
  }
  if (pw.length < 6) {
    $("authErr").textContent = "Password must be at least 6 characters.";
    return;
  }

  $("authGo").disabled = true;
  $("authGo").textContent = authMode === "up" ? "Creating…" : "Signing in…";
  $("authErr").textContent = "";

  var computedHash = "";
  hash(pw)
    .then(function (h) {
      computedHash = h;
      return sb.from("inkr_users").select("email, pw_hash").eq("email", email).maybeSingle();
    })
    .then(function (res) {
      if (res.error) {
        $("authErr").textContent = res.error.message;
        return null;
      }
      var existing = res.data;
      if (authMode === "up") {
        if (existing) {
          $("authErr").textContent = "That email already has an account. Sign in instead.";
          return null;
        }
        return sb.from("inkr_users").insert({
          email: email,
          pw_hash: computedHash,
          created_at: Date.now()
        }).then(function (insRes) {
          if (insRes.error) {
            $("authErr").textContent = insRes.error.message;
            return null;
          }
          return true;
        });
      } else {
        if (!existing) {
          $("authErr").textContent = "No account found with this email. Click 'Create an account' below.";
          return null;
        }
        if (existing.pw_hash !== computedHash) {
          $("authErr").textContent = "Incorrect password.";
          return null;
        }
        return true;
      }
    })
    .then(function (ok) {
      if (!ok) return;
      session = { email: email };
      store.set("inkr.session", session);
      $("authDlg").close();
      $("pw").value = "";
      paint();
    })
    .finally(function () {
      $("authGo").disabled = false;
      $("authGo").textContent = authMode === "in" ? "Sign in" : "Create account";
    });
};

$("authBtn").onclick = function () {
  if (session) {
    session = null;
    store.set("inkr.session", null);
    paint();
  } else {
    openAuth("in");
  }
};

// --- Gallery Rendering ---
var FILTERS = [
  ["all", "All"],
  ["artists", "Artists"],
  ["illustration", "Illustrations"],
  ["manga", "Manga"]
];

function paintFilters() {
  $("filters").innerHTML = FILTERS.map(function (f) {
    return "<button class=\"chip\" type=\"button\" data-k=\"" + f[0] + "\" aria-pressed=\"" + (filter === f[0]) + "\">" + f[1] + "</button>";
  }).join("");
  var btns = $("filters").querySelectorAll("button");
  Array.prototype.forEach.call(btns, function (b) {
    b.onclick = function () {
      filter = b.getAttribute("data-k");
      paint();
    };
  });
}

var LOCK = "<svg width=\"26\" height=\"26\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\"><rect x=\"4\" y=\"10\" width=\"16\" height=\"11\" rx=\"2\"/><path d=\"M8 10V7a4 4 0 0 1 8 0v3\"/></svg>";

function cardHTML(it) {
  var lk = it.locked && !session;
  var cnt = it.pages.length > 1 ? " · " + it.pages.length + " pages" : "";
  return "<button class=\"card" + (lk ? " locked" : "") + "\" type=\"button\" data-id=\"" + esc(it.id) + "\">" +
    "<span class=\"imgw\"><img src=\"" + it.pages[0] + "\" alt=\"" + (lk ? "" : esc(it.title)) + "\" loading=\"lazy\">" +
    "<span class=\"tag\">" + (it.type === "manga" ? "Manga" : "Illustration") + "</span>" +
    (lk ? "<span class=\"lock\"><span>" + LOCK + "Sign in to view</span></span>" : "") + "</span>" +
    "<span class=\"meta\"><b>" + esc(it.title) + "</b><small>" + esc(it.artist) + cnt + "</small></span></button>";
}

function paint() {
  $("who").textContent = session ? session.email : "";
  $("authBtn").textContent = session ? "Sign out" : "Sign in";
  $("upBtn").hidden = !session;
  paintFilters();

  if (loading) return;

  var html = "";
  if (!uploads.length) {
    html = "<div class=\"empty\">No work yet. " + (session ? "Press Upload to share the first piece." : "Sign in to upload the first piece.") + "</div>";
  } else if (filter === "artists") {
    var by = {};
    uploads.forEach(function (i) {
      by[i.artist] = by[i.artist] || [];
      by[i.artist].push(i);
    });
    html = Object.keys(by).sort().map(function (a) {
      return "<h2 class=\"ar\">" + esc(a) + "<small>" + by[a].length + " works</small></h2><div class=\"grid\">" + by[a].map(cardHTML).join("") + "</div>";
    }).join("");
  } else {
    var list = filter === "all" ? uploads : uploads.filter(function (i) { return i.type === filter; });
    html = list.length ? "<div class=\"grid\">" + list.map(cardHTML).join("") + "</div>" : "<div class=\"empty\">Nothing here yet.</div>";
  }
  $("out").innerHTML = html;
  var cards = $("out").querySelectorAll(".card");
  Array.prototype.forEach.call(cards, function (c) {
    c.onclick = function () {
      openItem(c.getAttribute("data-id"));
    };
  });
}

// --- Reader & Delete ---
function openItem(id) {
  var it = null;
  for (var i = 0; i < uploads.length; i++) {
    if (uploads[i].id === id) {
      it = uploads[i];
      break;
    }
  }
  if (!it) return;
  if (it.locked && !session) {
    openAuth("in");
    return;
  }
  current = it;
  $("vt").textContent = it.title;
  $("vm").textContent = it.artist;
  $("vp").innerHTML = it.pages.map(function (p, idx) {
    return "<img src=\"" + p + "\" alt=\"" + esc(it.title) + ", page " + (idx + 1) + "\">";
  }).join("");
  $("delBtn").hidden = !(session && it.owner === session.email);
  $("viewDlg").showModal();
}

$("vClose").onclick = function () {
  $("viewDlg").close();
};

$("delBtn").onclick = function () {
  if (!current || !session || !sb) return;
  $("delBtn").disabled = true;
  sb.from("inkr_works").delete().eq("id", current.id).then(function (res) {
    if (res.error) {
      alert("Delete failed: " + res.error.message);
      return;
    }
    $("viewDlg").close();
    return loadGallery();
  }).finally(function () {
    $("delBtn").disabled = false;
  });
};

// --- Upload ---
$("upBtn").onclick = function () {
  if (!session) return;
  $("upErr").textContent = "";
  if (!$("ua").value) $("ua").value = session.email.split("@")[0];
  $("upDlg").showModal();
};

$("upCancel").onclick = function () {
  $("upDlg").close();
};

function shrink(file, max, quality) {
  max = max || 1100;
  quality = quality || 0.78;
  return new Promise(function (res, rej) {
    var img = new Image();
    var url = URL.createObjectURL(file);
    img.onload = function () {
      var k = Math.min(1, max / Math.max(img.width, img.height));
      var c = document.createElement("canvas");
      c.width = Math.round(img.width * k);
      c.height = Math.round(img.height * k);
      c.getContext("2d").drawImage(img, 0, 0, c.width, c.height);
      URL.revokeObjectURL(url);
      res(c.toDataURL("image/jpeg", quality));
    };
    img.onerror = function () {
      URL.revokeObjectURL(url);
      rej(new Error("bad image"));
    };
    img.src = url;
  });
}

$("upForm").onsubmit = function (e) {
  e.preventDefault();
  if (!session || !sb) return;
  var title = $("ut").value.trim();
  var artist = $("ua").value.trim();
  var files = Array.prototype.slice.call($("uf").files);
  if (!title || !artist || !files.length) {
    $("upErr").textContent = "Add a title, an artist name and at least one image.";
    return;
  }

  $("upGo").disabled = true;
  $("upGo").textContent = "Publishing…";
  $("upErr").textContent = "";

  var tasks = files.map(function (f) { return shrink(f); });
  Promise.all(tasks)
    .then(function (pages) {
      var row = {
        id: "u" + Date.now() + "_" + Math.random().toString(36).slice(2, 7),
        title: title,
        artist: artist,
        type: $("uk").value,
        locked: $("ul").checked,
        owner: session.email,
        pages: pages,
        created_at: Date.now()
      };
      return sb.from("inkr_works").insert(row);
    })
    .then(function (res) {
      if (res.error) {
        $("upErr").textContent = "Upload failed: " + res.error.message;
        return;
      }
      $("upDlg").close();
      ["ut", "ua", "uf"].forEach(function (k) { $(k).value = ""; });
      $("ul").checked = false;
      return loadGallery();
    })
    .catch(function () {
      $("upErr").textContent = "One of the files could not be read as an image.";
    })
    .finally(function () {
      $("upGo").disabled = false;
      $("upGo").textContent = "Publish";
    });
};

// Backdrop click to close modals
["authDlg", "upDlg", "viewDlg"].forEach(function (id) {
  var dlg = $(id);
  dlg.addEventListener("click", function (e) {
    if (e.target === dlg) dlg.close();
  });
});

// Initialize & keep synced across devices
paint();
loadGallery();
if (sb) {
  sb.channel("inkr-live")
    .on("postgres_changes", { event: "*", schema: "public", table: "inkr_works" }, function () {
      loadGallery();
    })
    .subscribe();
  setInterval(loadGallery, 15000);
}
</script>
</body>
</html>
