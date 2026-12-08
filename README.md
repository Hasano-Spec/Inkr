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
