<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<!-- Aucune connexion réseau autorisée, aucun gestionnaire d'événement injecté ne peut s'exécuter -->
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'nonce-bpjeps'; style-src 'nonce-bpjeps'; img-src data: 'self' file:; connect-src 'none'; base-uri 'none'; form-action 'none'">
<meta name="referrer" content="no-referrer">
<title>AGGOUNE KHELIFA | Mon espace</title>
<style nonce="bpjeps">
:root{
 --bg:#eef5f8;--card:#fff;--soft:#f4f9fb;--ink:#0d2433;--muted:#536b7c;--line:#d8e6ed;
 --deep:#06283d;--deep2:#0a4563;--water:#08758f;--foam:#dff5f8;--coral:#c23b47;--ok:#14704f;
 --shadow:0 10px 30px #06283d14;
}
[data-theme=dark]{
 --bg:#061722;--card:#0c2534;--soft:#102d3e;--ink:#e6f4f8;--muted:#9bb8c7;--line:#1d4156;
 --water:#3cc4da;--foam:#123b4d;--coral:#ff8b93;--ok:#57d3a6;--shadow:0 10px 30px #0006;
}
*{box-sizing:border-box}
[hidden]{display:none!important}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.55 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
button,input,textarea,select{font:inherit;color:inherit}
button{cursor:pointer}
:focus-visible{outline:3px solid var(--water);outline-offset:2px}
h1,h2,h3{line-height:1.2;letter-spacing:-.01em;margin:0 0 8px;overflow-wrap:anywhere}
h2{font-size:28px}h3{font-size:17px}
.lane{height:8px;background:repeating-linear-gradient(90deg,#e5525d 0 26px,#fff 26px 52px)}

/* Verrou */
#lock{min-height:100vh;display:grid;place-items:center;padding:20px;background:radial-gradient(circle at 20% 10%,#0f7d97,transparent 55%),linear-gradient(160deg,#06283d,#031520)}
.lockbox{width:min(420px,100%);background:var(--card);border-radius:22px;overflow:hidden;box-shadow:0 30px 70px #0008}
.lockbox form{padding:28px;display:grid;gap:14px}
.error{color:var(--coral);font-weight:600;min-height:1.5em;margin:0}

/* Structure */
header{background:linear-gradient(120deg,var(--deep),var(--deep2));color:#fff;padding:16px 24px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
header strong{font-size:21px;font-weight:800}
header small{display:block;color:#a9d8e4}
.layout{display:grid;grid-template-columns:220px minmax(0,1fr);gap:24px;max-width:1400px;margin:auto;padding:24px}
nav{display:flex;flex-direction:column;gap:4px;position:sticky;top:16px;height:max-content}
nav button{border:0;background:none;text-align:left;padding:11px 14px;border-radius:12px;color:var(--muted);font-weight:600}
nav button:hover{background:var(--foam);color:var(--ink)}
nav button[aria-current=page]{background:var(--deep2);color:#fff}
main{min-width:0}
.head{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin:0 0 18px}
.sub{color:var(--muted);margin:0}

/* Composants */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:14px;margin-bottom:20px}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:18px;box-shadow:var(--shadow);min-width:0;margin-bottom:14px}
.grid .card{margin:0}
.big{display:block;font-size:34px;font-weight:800;color:var(--water);font-variant-numeric:tabular-nums}
.btn{border:1px solid transparent;background:var(--deep2);color:#fff;border-radius:11px;padding:10px 15px;font-weight:700;transition:transform .15s,filter .15s}
.btn:hover{filter:brightness(1.15);transform:translateY(-1px)}
.btn.alt{background:var(--card);color:var(--ink);border-color:var(--line)}
.btn.danger{background:none;color:var(--coral);border-color:currentColor}
.btn.small{font-size:13px;padding:6px 11px}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.between{justify-content:space-between}
form.fields{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
label{display:grid;gap:5px;font-weight:600;font-size:13px;color:var(--muted);align-content:start}
input,select,textarea{width:100%;padding:11px 12px;border:1px solid var(--line);border-radius:11px;background:var(--soft);font-size:15px}
textarea{min-height:200px;resize:vertical}
.wide{grid-column:1/-1}
.tag{display:inline-block;padding:3px 10px;border-radius:30px;background:var(--foam);font-size:12px;font-weight:700}
.tag.ok{color:var(--ok)}.tag.late{color:var(--coral)}
.text{white-space:pre-wrap;overflow-wrap:anywhere;max-height:340px;overflow:auto}
.keep{border-left:4px solid var(--water);padding-left:12px}
.empty{border:2px dashed var(--line);border-radius:18px;padding:28px;text-align:center;color:var(--muted);margin-bottom:14px}
progress{width:100%;height:12px;appearance:none;border:0;border-radius:20px;overflow:hidden;background:var(--foam)}
progress::-webkit-progress-bar{background:var(--foam)}
progress::-webkit-progress-value{background:var(--water)}
progress::-moz-progress-bar{background:var(--water)}
dialog{width:min(680px,94vw);max-height:92vh;border:1px solid var(--line);border-radius:20px;background:var(--card);color:var(--ink);padding:22px}
dialog::backdrop{background:#031520cc}
#toast{position:fixed;right:18px;bottom:18px;background:var(--deep);color:#fff;padding:12px 18px;border-radius:12px;max-width:min(380px,90vw);box-shadow:var(--shadow)}
.flash{text-align:center;padding:36px 18px;font-size:19px}


/* ================= Effets 3D ================= */
body{background:radial-gradient(1000px 500px at 90% -5%,color-mix(in srgb,var(--water) 18%,transparent),transparent),var(--bg);background-repeat:no-repeat;min-height:100vh}
.card{background:linear-gradient(155deg,var(--card),var(--soft));box-shadow:0 1px 0 #fff3 inset,0 6px 0 var(--line),0 20px 35px #06283d22}
.enter .card,.enter .pool{animation:rise .6s cubic-bezier(.2,.8,.2,1) backwards}
.enter .card:nth-child(2){animation-delay:.07s}.enter .card:nth-child(3){animation-delay:.14s}.enter .card:nth-child(4){animation-delay:.21s}
@keyframes rise{from{opacity:0;transform:perspective(900px) rotateX(-22deg) translateY(30px)}}
.tilt{transform-style:preserve-3d;transition:transform .15s ease-out}
.tilt:not(.pool)>*{transform:translateZ(28px)}
.btn{box-shadow:0 5px 0 #021521,0 10px 18px #06283d40;transform:translateY(0)}
.btn:hover{transform:translateY(-2px);box-shadow:0 7px 0 #021521,0 14px 22px #06283d40}
.btn:active{transform:translateY(4px);box-shadow:0 1px 0 #021521}
.btn.alt{box-shadow:0 5px 0 #9fb9c7,0 10px 16px #06283d22}
.btn.danger{box-shadow:0 3px 0 currentColor}
nav button{transition:transform .2s,background .2s}
nav button:hover{transform:perspective(500px) rotateY(12deg) translateX(5px)}
nav button[aria-current=page]{box-shadow:0 5px 0 #021521,0 10px 18px #06283d40;transform:perspective(500px) rotateY(8deg) translateX(4px)}
header h1,header strong{text-shadow:0 1px 0 #6fb7c9,0 2px 0 #3d8ba0,0 3px 0 #226579,0 6px 10px #0008}

/* Cube du logo */
.cube{width:54px;height:54px;position:relative;transform-style:preserve-3d;animation:spin 12s linear infinite;margin:8px}
.cube b{position:absolute;inset:0;display:grid;place-items:center;font-size:27px;background:linear-gradient(145deg,#19b4cc,#0a4563);border:1px solid #ffffff70;border-radius:8px}
.cube b:nth-child(1){transform:translateZ(27px)}.cube b:nth-child(2){transform:rotateY(180deg) translateZ(27px)}
.cube b:nth-child(3){transform:rotateY(90deg) translateZ(27px)}.cube b:nth-child(4){transform:rotateY(-90deg) translateZ(27px)}
.cube b:nth-child(5){transform:rotateX(90deg) translateZ(27px)}.cube b:nth-child(6){transform:rotateX(-90deg) translateZ(27px)}
@keyframes spin{from{transform:rotateX(-18deg) rotateY(0)}to{transform:rotateX(-18deg) rotateY(360deg)}}
.brand{display:flex;align-items:center;gap:12px}

/* Piscine en perspective */
.pool{position:relative;height:250px;perspective:550px;overflow:hidden;border-radius:22px;background:linear-gradient(#04192a,#0a4563);margin-bottom:26px;box-shadow:0 8px 0 var(--line),0 24px 40px #06283d40;color:#fff}
.water{transform-style:preserve-3d;position:absolute;left:-10%;right:-10%;bottom:-45px;height:270px;transform:rotateX(60deg);transform-origin:bottom;background:repeating-linear-gradient(115deg,#ffffff14 0 18px,transparent 18px 52px),linear-gradient(#0a7894,#27c3d6);animation:flow 5s linear infinite;border:12px solid #d9eef2}
@keyframes flow{to{background-position:146px 0,0 0}}
.line{position:absolute;left:0;right:0;height:7px;background:repeating-linear-gradient(90deg,#e5525d 0 22px,#fff 22px 44px);box-shadow:0 6px 4px #0004}
.line:nth-child(1){top:25%}.line:nth-child(2){top:50%}.line:nth-child(3){top:75%}
.swimmer{position:absolute;top:52%;font-size:46px;transform:rotateX(-60deg);transform-origin:bottom;transition:left 1.2s ease-out}
.swimmer span{display:block;animation:bob 1.4s ease-in-out infinite alternate;scale:-1 1}
@keyframes bob{to{translate:0 -9px;rotate:-5deg}}
.board{position:absolute;top:16px;left:20px;right:20px;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;text-shadow:0 2px 6px #000a}

/* Graphique en volume */
.chart{display:flex;align-items:flex-end;gap:22px;height:250px;overflow-x:auto;padding:25px 20px 0}
.col{flex:1;min-width:48px;display:grid;justify-items:center;gap:7px;font-size:12px;text-align:center}
.bar{position:relative;width:30px;background:linear-gradient(#25c2d8,#08758f);transform-origin:bottom;animation:grow .9s cubic-bezier(.2,.8,.2,1) backwards;margin-right:10px}
.bar:before{content:"";position:absolute;left:0;bottom:100%;width:100%;height:10px;background:#8ce6f0;transform-origin:bottom;transform:skewX(-45deg)}
.bar:after{content:"";position:absolute;left:100%;top:0;width:10px;height:100%;background:#05546a;transform-origin:left;transform:skewY(-45deg)}
@keyframes grow{from{scale:1 0}}

/* Badges et fiches retournables */
.medal{font-size:44px;display:block;filter:drop-shadow(0 8px 4px #0005);animation:turn 4s ease-in-out infinite alternate;width:max-content}
.locked{opacity:.5}.locked .medal{filter:grayscale(1);animation:none}
@keyframes turn{from{transform:perspective(300px) rotateY(-35deg)}to{transform:perspective(300px) rotateY(35deg)}}
.flip{perspective:1100px;margin-bottom:20px}
.faces{display:grid;transform-style:preserve-3d;transition:transform .7s}
.faces>div{grid-area:1/1;backface-visibility:hidden;min-height:280px;display:grid;align-content:center;justify-items:center;margin:0}
.faces>div:last-child{transform:rotateY(180deg)}
.flip.on .faces{transform:rotateY(180deg)}

/* Écran de connexion */
#lock{perspective:900px}
.lockbox{animation:door .9s cubic-bezier(.2,.8,.2,1)}
@keyframes door{from{opacity:0;transform:rotateY(-55deg) scale(.8)}}

/* ================= Boutons clairs, taille moyenne ================= */
.btn,.btn.alt{background:linear-gradient(#fff,#d7f1f6);color:#08384d;border:1px solid #a8d8e3;padding:8px 14px;font-size:14px;border-radius:12px;box-shadow:0 4px 0 #86bfce,0 8px 14px #06283d26}
.btn:hover{box-shadow:0 6px 0 #86bfce,0 12px 18px #06283d30;filter:brightness(1.03)}
.btn:active{box-shadow:0 1px 0 #86bfce}
.btn.danger{background:linear-gradient(#fff,#ffe3e5);color:#a82d38;border-color:#f0b4ba;box-shadow:0 4px 0 #dc9299}
.btn.small{font-size:13px;padding:5px 11px}
.btn:disabled{opacity:.5;cursor:wait}

/* ================= Encore plus de 3D, animé par la carte graphique ================= */
.water{animation:none;overflow:visible}
.water:before{content:"";position:absolute;inset:0;background:radial-gradient(ellipse at center,#ffffff30,transparent 65%);animation:shine 4s ease-in-out infinite alternate}
@keyframes shine{from{transform:translateX(-25%);opacity:.3}to{transform:translateX(25%);opacity:1}}
.bubbles{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:-1}
.bubbles i{position:absolute;bottom:-80px;width:38px;height:38px;border-radius:50%;background:radial-gradient(circle at 30% 28%,#fff,#7fdcea55 35%,#08758f33 70%,#08758f66);animation:up 14s linear infinite}
.bubbles i:nth-child(1){left:6%}.bubbles i:nth-child(2){left:22%;animation-delay:-5s;scale:.5}
.bubbles i:nth-child(3){left:43%;animation-delay:-9s;scale:.8}.bubbles i:nth-child(4){left:64%;animation-delay:-2s;scale:.4}
.bubbles i:nth-child(5){left:79%;animation-delay:-11s;scale:1.3}.bubbles i:nth-child(6){left:93%;animation-delay:-7s;scale:.7}
@keyframes up{to{transform:translateY(-130vh)}}
#lock{position:relative;z-index:0}
.paused *{animation-play-state:paused!important}

@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation:none!important;transition:none!important}}

@media(max-width:800px){
 .layout{grid-template-columns:minmax(0,1fr);padding:14px}
 nav{position:static;flex-direction:row;overflow-x:auto}
 nav button{white-space:nowrap}
}
@media print{header,nav,.lane,.btn,#toast{display:none!important}.layout{display:block}.text{max-height:none}}

/* ================= Portail, argent, tâches ================= */
.tiles{grid-template-columns:repeat(auto-fill,minmax(160px,1fr))}
.tile{position:relative;text-align:center}
.tile a{display:grid;justify-items:center;gap:10px;color:inherit;text-decoration:none}
.tile:hover{border-color:var(--water)}
.ico{position:relative;width:62px;height:62px;display:grid;place-items:center;font-size:32px;border-radius:18px;background:var(--foam);box-shadow:0 6px 0 var(--line)}
.ico img{position:absolute;inset:6px;width:50px;height:50px;object-fit:contain;background:#fff;border-radius:12px}
.tools{position:absolute;top:6px;right:6px;opacity:.55}
.finished{opacity:.55}.finished b{text-decoration:line-through}
.plus{color:var(--ok)}.minus{color:var(--coral)}
.tag.off{opacity:.4}
.pair{display:flex;align-items:flex-end;gap:14px}.pair .bar{width:18px}
.bar.red{background:linear-gradient(#ff8b93,#c23b47)}.bar.red:before{background:#ffc0c5}.bar.red:after{background:#8d2630}
#moneySearch{flex:2;min-width:180px}#typeFilter,#monthFilter{flex:1;width:auto}
nav .group{font-size:11px;font-weight:800;letter-spacing:.12em;color:var(--muted);padding:12px 14px 2px}
nav{max-height:calc(100vh - 32px);overflow-y:auto;overflow-x:hidden}
@media(max-width:800px){nav{overflow-x:auto}nav .group{display:none}}
</style>
</head>
<body>

<div class="bubbles" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i></div>
<div id="lock">
 <div class="lockbox">
  <div class="lane"></div>
  <form id="lockForm" autocomplete="off">
   <div class="cube" aria-hidden="true"><b>🏊</b><b>🛟</b><b>🤿</b><b>📚</b><b>🌊</b><b>🌊</b></div><div><h2>AGGOUNE KHELIFA</h2><p class="sub" id="lockHelp"></p></div>
   <label>Mot de passe<input type="password" id="pw" required></label>
   <label id="pw2Label">Confirme le mot de passe<input type="password" id="pw2"></label>
   <p class="error" id="lockError" role="alert"></p>
   <button class="btn" id="lockBtn">Ouvrir</button>
   <label>Ou restaurer une sauvegarde chiffrée<input type="file" id="lockRestore" accept=".json"></label>
   <button type="button" class="btn danger small" id="reset">Code oublié ? Réinitialiser</button>
  </form>
 </div>
</div>

<div id="app" hidden>
 <header>
  <div class="brand"><div class="cube" aria-hidden="true"><b>🏊</b><b>🛟</b><b>🤿</b><b>📚</b><b>🌊</b><b>🌊</b></div><div><strong>AGGOUNE KHELIFA</strong><small id="status">Données chiffrées sur cet appareil</small></div></div>
  <div class="row">
   <button class="btn alt small" data-a="study" id="studyBtn">▶ Démarrer mes études</button>
   <button class="btn alt small" data-a="theme">🌓 Thème</button>
   <button class="btn alt small" data-a="export">⬇ Sauvegarder</button>
   <button class="btn alt small" data-a="lock">🔒 Verrouiller</button>
  </div>
 </header>
 <div class="lane"></div>
 <div class="layout">
  <nav id="nav"></nav>
  <main id="main"></main>
 </div>
</div>

<dialog id="dlg"></dialog>
<div id="toast" role="status" hidden></div>

<script nonce="bpjeps">
"use strict";
/* ================= Outils ================= */
const $ = s => document.querySelector(s);
const enc = new TextEncoder(), dec = new TextDecoder();
const uid = () => crypto.randomUUID();
const today = () => { const d = new Date(); return new Date(d - d.getTimezoneOffset()*60000).toISOString().slice(0,10); };
const frDate = s => s ? s.split("-").reverse().join("/") : "Sans date";

/* HTML sûr : toute valeur insérée avec h`` est échappée automatiquement */
class Safe { constructor(s){ this.s = s; } }
const escapeHtml = v => String(v ?? "").replace(/[&<>"']/g, c => "&#" + c.charCodeAt(0) + ";");
const render = v => v instanceof Safe ? v.s : Array.isArray(v) ? v.map(render).join("") : escapeHtml(v);
const h = (parts, ...vals) => new Safe(parts.reduce((out, p, i) => out + p + (i < vals.length ? render(vals[i]) : ""), ""));

let toastTimer;
function notify(msg){
 const t = $("#toast"); t.textContent = msg; t.hidden = false;
 (dlg.open ? dlg : document.body).append(t);
 clearTimeout(toastTimer); toastTimer = setTimeout(() => t.hidden = true, 3500);
}

/* ================= Base IndexedDB ================= */
let idb;
function openDB(){
 return new Promise((ok, ko) => {
  const r = indexedDB.open("bpjeps-aan", 1);
  r.onupgradeneeded = () => r.result.createObjectStore("kv");
  r.onsuccess = () => ok(r.result); r.onerror = () => ko(r.error);
 });
}
const get = key => new Promise((ok, ko) => {
 const r = idb.transaction("kv").objectStore("kv").get(key);
 r.onsuccess = () => ok(r.result); r.onerror = () => ko(r.error);
});
/* Écriture atomique : tout est enregistré, ou rien. Une valeur undefined supprime la clé. */
const write = (entries, clear) => new Promise((ok, ko) => {
 const tx = idb.transaction("kv", "readwrite"), s = tx.objectStore("kv");
 if (clear) s.clear();
 for (const [k, v] of entries) v === undefined ? s.delete(k) : s.put(v, k);
 tx.oncomplete = () => ok(); tx.onabort = tx.onerror = () => ko(tx.error);
});

/* ================= Chiffrement ================= */
const ITERATIONS = 600000;
const b64 = buf => { const u = new Uint8Array(buf); let s = ""; for (let i = 0; i < u.length; i += 32768) s += String.fromCharCode(...u.subarray(i, i + 32768)); return btoa(s); };
const unb64 = s => Uint8Array.from(atob(s), c => c.charCodeAt(0));

async function passwordKey(password, salt, iterations){
 const base = await crypto.subtle.importKey("raw", enc.encode(password), "PBKDF2", false, ["deriveKey"]);
 return crypto.subtle.deriveKey({name:"PBKDF2", salt, iterations, hash:"SHA-256"}, base, {name:"AES-GCM", length:256}, false, ["encrypt","decrypt"]);
}
async function seal(key, name, bytes){
 const iv = crypto.getRandomValues(new Uint8Array(12));
 const ct = await crypto.subtle.encrypt({name:"AES-GCM", iv, additionalData:enc.encode(name)}, key, bytes);
 return {iv:b64(iv), ct:b64(ct)};
}
const unseal = (key, name, box) => crypto.subtle.decrypt({name:"AES-GCM", iv:unb64(box.iv), additionalData:enc.encode(name)}, key, unb64(box.ct));

/* La clé des données est aléatoire ; le mot de passe ne sert qu'à la protéger. */
async function wrapDataKey(password, raw){
 const salt = crypto.getRandomValues(new Uint8Array(16));
 const kek = await passwordKey(password, salt, ITERATIONS);
 return {salt:b64(salt), iterations:ITERATIONS, box:await seal(kek, "key", raw)};
}
async function unwrapDataKey(password, rec){
 const n = Number(rec.iterations);
 if (!(n >= 100000 && n <= 2000000)) throw new Error("Paramètres invalides");
 const kek = await passwordKey(password, unb64(rec.salt), n);
 return new Uint8Array(await unseal(kek, "key", rec.box));
}
const importDataKey = raw => crypto.subtle.importKey("raw", raw, "AES-GCM", false, ["encrypt","decrypt"]);

/* ================= Données ================= */
const DEFAULT_PROFS = [
 ["gabriel","Gabriel","Plongeon","🤿"],["patrick","Patrick","Les handicaps","♿"],
 ["brice","Brice","EPMSP et encadrement","🏊"],["anna","Anna","PSE1 et PSE2","🚑"],
 ["sandie","Sandie","Éducation","📖"],["pascal","Pascal","Rédaction de projet","✍️"],
 ["emilie","Emilie","ASNS et TPE et les scolaires","🎓"],["elena","Elena","Femme enceinte et bébé nageur","👶"],
 ["stephan","Stephan","Anatomie, entraînement, EPMSP et test 400 m NL","💪"],
 ["axel","Axel","POSS","🛟"],["monique","Monique","Chimie","🧪"]
].map(([id,name,subject,emoji]) => ({id,name,subject,emoji}));
const STATUSES = ["À réviser","En cours","Maîtrisé"];
const emptyData = () => ({professors:structuredClone(DEFAULT_PROFS), courses:[], grades:[], documents:[], events:[], swims:[], goals:{courses:30, grades:20, swim:0}, draft:null, ...cleanExtra({})});

/* Tout ce qui vient d'un fichier est filtré : types, longueurs et identifiants */
function clean(src){
 if (!src || !["professors","courses","grades","documents"].every(k => Array.isArray(src[k]))) throw new Error("Format inconnu");
 const str = (v, max=200) => typeof v === "string" ? v.slice(0, max) : "";
 const id = v => /^[\w-]{1,60}$/.test(v) ? v : uid();
 const date = v => /^\d{4}-\d{2}-\d{2}$/.test(v) ? v : "";
 const num = (v, d=0) => Number.isFinite(Number(v)) && Number(v) >= 0 ? Number(v) : d;
 const list = (a, fn) => (Array.isArray(a) ? a : []).filter(x => x && typeof x === "object").map(fn);
 const prof = v => v == null ? null : id(v);
 return {
  ...cleanExtra(src),
  professors: list(src.professors, p => ({id:id(p.id), name:str(p.name), subject:str(p.subject), emoji:str(p.emoji,8) || "👤"})),
  courses: list(src.courses, c => ({id:id(c.id), profId:prof(c.profId), title:str(c.title), subject:str(c.subject), date:date(c.date),
    status:STATUSES.includes(c.status) ? c.status : STATUSES[0], content:str(c.content,200000), important:str(c.important,20000)})),
  grades: list(src.grades, g => ({id:id(g.id), profId:prof(g.profId), title:str(g.title), value:num(g.value), max:num(g.max,20) || 20, date:date(g.date), comment:str(g.comment,2000)})),
  documents: list(src.documents, d => ({id:id(d.id), profId:prof(d.profId), name:str(d.name) || "document", size:num(d.size)})),
  events: list(src.events, e => ({id:id(e.id), title:str(e.title), date:date(e.date), done:e.done === true})),
  swims: list(src.swims, s => ({id:id(s.id), date:date(s.date), seconds:num(s.seconds)})),
  goals: {courses:num(src.goals?.courses,30) || 30, grades:num(src.goals?.grades,20) || 20, swim:num(src.goals?.swim)},
  draft: src.draft && typeof src.draft === "object" ? {id:str(src.draft.id,60), profId:str(src.draft.profId,60), title:str(src.draft.title),
    subject:str(src.draft.subject), date:date(src.draft.date), status:str(src.draft.status,20), content:str(src.draft.content,200000), important:str(src.draft.important,20000)} : null
 };
}

let db = null, key = null, queue = Promise.resolve();
const profName = id => db.professors.find(p => p.id === id)?.name ?? "Sans professeur";

/* Les enregistrements passent l'un après l'autre pour ne jamais s'écraser */
function save(extra = []){
 const k = key, snapshot = JSON.stringify(db);
 $("#status").textContent = "Enregistrement…";
 const job = queue.then(async () => {
  await write([["data", await seal(k, "data", enc.encode(snapshot))], ...extra]);
  $("#status").textContent = "✓ Enregistré et chiffré";
 });
 queue = job.catch(() => { $("#status").textContent = "⚠ Échec de l'enregistrement"; notify("Enregistrement impossible : stockage plein ou bloqué."); });
 return job;
}

/* ================= Verrouillage ================= */
let firstRun = false;
const channel = new BroadcastChannel("bpjeps-aan");
channel.onmessage = () => { if (key) location.reload(); }; // un seul onglet ouvert à la fois

async function showLock(){
 firstRun = !(await get("key"));
 $("#lockHelp").textContent = firstRun
  ? "Crée un mot de passe (12 caractères minimum). Il chiffre tes données et ne peut pas être récupéré."
  : "Tes données sont chiffrées. Entre ton mot de passe.";
 $("#pw2Label").hidden = !firstRun;
 $("#pw").autocomplete = firstRun ? "new-password" : "current-password";
 $("#lockBtn").textContent = firstRun ? "Créer mon espace" : "Déverrouiller";
}

$("#lockForm").addEventListener("submit", async e => {
 e.preventDefault();
 const pw = $("#pw").value, err = $("#lockError"), btn = $("#lockBtn");
 err.textContent = "";
 if (firstRun && pw.length < 12) return err.textContent = "12 caractères minimum (une phrase de passe est idéale).";
 if (firstRun && pw !== $("#pw2").value) return err.textContent = "Les deux mots de passe sont différents.";
 btn.disabled = true;
 try {
  if (firstRun) await createVault(pw);
  else {
   const raw = await unwrapDataKey(pw, await get("key"));
   key = await importDataKey(raw);
   db = clean(JSON.parse(dec.decode(await unseal(key, "data", await get("data")))));
  }
  enter();
 } catch (ex) {
  console.error(ex); key = null;
  err.textContent = firstRun ? "Création impossible : " + ex.message : "Mot de passe incorrect ou données abîmées.";
 } finally { btn.disabled = false; }
});

/* Premier lancement : création, avec reprise de l'ancienne version non chiffrée */
async function createVault(pw){
 const raw = crypto.getRandomValues(new Uint8Array(32));
 key = await importDataKey(raw);
 let old = null;
 try { old = JSON.parse(localStorage.getItem("BPJEPS_PRO_2026")); } catch {}
 const {data, files, lost} = old ? await fromLegacy(old, key) : {data:emptyData(), files:[], lost:0};
 db = data;
 await write([["key", await wrapDataKey(pw, raw)], ["data", await seal(key, "data", enc.encode(JSON.stringify(db)))], ...files], true);
 if (old && !lost) { localStorage.removeItem("BPJEPS_PRO_2026"); setTimeout(() => notify("Anciennes données reprises et chiffrées."), 100); }
 if (lost) setTimeout(() => notify(lost + " document(s) illisible(s) : l'ancienne copie est conservée."), 100);
}
async function fromLegacy(old, k){
 const data = clean(old), files = []; let lost = 0;
 const docs = [];
 for (let i = 0; i < data.documents.length; i++) {
  const meta = data.documents[i], url = old.documents.filter(x => x && typeof x === "object")[i]?.data;
  try {
   const bytes = unb64(url.slice(url.indexOf(",") + 1));
   meta.size = bytes.length;
   files.push(["file:" + meta.id, await seal(k, "file:" + meta.id, bytes)]);
   docs.push(meta);
  } catch { lost++; }
 }
 data.documents = docs;
 return {data, files, lost};
}

function enter(){
 $("#pw").value = $("#pw2").value = "";
 $("#lock").hidden = true; $("#app").hidden = false;
 channel.postMessage("open");
 navigator.storage?.persist?.().catch(() => {});
 activity(); go("home");
 if (db.draft) { openCourse(db.draft); notify("Brouillon récupéré."); }
}

/* Recharger la page efface la clé et les données de la mémoire */
async function lock(){
 const f = $("#courseForm");
 if (dlg.open && f) { db.draft = Object.fromEntries(new FormData(f)); save(); }
 await queue; location.reload();
}
let idle;
function activity(){ clearTimeout(idle); if (key && !studyEnd) idle = setTimeout(lock, 10*60000); }
let studyEnd = 0, studyTimer;
function stopStudy(){ clearInterval(studyTimer); studyEnd = 0; $("#studyBtn").textContent = "▶ Démarrer mes études"; activity(); }
function toggleStudy(){
 if (studyEnd) return stopStudy();
 studyEnd = Date.now() + 25*60000; clearTimeout(idle);
 const tick = () => {
  const left = Math.round((studyEnd - Date.now()) / 1000);
  if (left <= 0) { stopStudy(); notify("Séance terminée. Fais une pause de 5 minutes."); }
  else $("#studyBtn").textContent = "⏹ " + Math.floor(left/60) + ":" + String(left%60).padStart(2,"0");
 };
 tick(); studyTimer = setInterval(tick, 1000);
 notify("Séance de 25 minutes lancée. Bon travail !");
}
["pointerdown","keydown","scroll"].forEach(t => addEventListener(t, activity, true));

/* Sans le mot de passe, rien n'est déchiffrable : réinitialiser efface donc tout */
$("#reset").addEventListener("click", async () => {
 const word = await ask("Tout sera effacé définitivement (cours, notes, documents). Tape EFFACER pour confirmer.", "text");
 if (word !== "EFFACER") return;
 await write([], true);
 try { localStorage.removeItem("BPJEPS_PRO_2026"); } catch {}
 location.reload();
});

/* ================= Sauvegarde / restauration ================= */
function download(name, blob){
 const a = document.createElement("a"), url = URL.createObjectURL(blob);
 a.href = url; a.download = name; a.click();
 setTimeout(() => URL.revokeObjectURL(url), 5000);
}
async function exportBackup(){
 await queue;
 const out = {format:"bpjeps-chiffre-v1", key:await get("key"), data:await get("data"), files:{}};
 for (const d of db.documents) out.files[d.id] = await get("file:" + d.id);
 download("BPJEPS_AAN_sauvegarde_" + today() + ".json", new Blob([JSON.stringify(out)], {type:"application/json"}));
 notify("Sauvegarde chiffrée téléchargée.");
}
async function restore(file){
 const src = JSON.parse(await file.text());
 if (src.format === "bpjeps-chiffre-v1") {
  const pw = await ask("Mot de passe de la sauvegarde", "password");
  if (pw === null) return;
  const k = await importDataKey(await unwrapDataKey(pw, src.key));
  const data = clean(JSON.parse(dec.decode(await unseal(k, "data", src.data))));
  const files = [];
  for (const d of data.documents) {
   await unseal(k, "file:" + d.id, src.files[d.id]); // vérifie que chaque document est intact
   files.push(["file:" + d.id, src.files[d.id]]);
  }
  if (!firstRun && !confirm("Remplacer toutes les données actuelles ?")) return;
  await queue;
  await write([["key", src.key], ["data", src.data], ...files], true);
  key = null; location.reload();
 } else {
  if (!key) throw new Error("Crée d'abord ton mot de passe, puis restaure cet ancien fichier.");
  const {data, files, lost} = await fromLegacy(src, key);
  if (!confirm("Remplacer toutes les données actuelles ?" + (lost ? "\n" + lost + " document(s) illisible(s) seront ignorés." : ""))) return;
  const removed = db.documents.map(d => ["file:" + d.id, undefined]);
  for (const k of ["tasks","rdv","checks","links","money"]) if (src[k] === undefined) data[k] = db[k];
  db = data; await save([...removed, ...files]);
  go("home"); notify("Restauré. Supprime l'ancien fichier JSON : il n'est pas chiffré.");
 }
}

/* ================= Boîtes de dialogue ================= */
const dlg = $("#dlg");
function open(content){ document.body.append($("#toast")); dlg.innerHTML = content.s; if (!dlg.open) dlg.showModal(); }
function ask(label, type){
 return new Promise(ok => {
  open(h`<form method="dialog" id="askForm"><label>${label}<input type="${type}" name="v" required autofocus></label>
   <p class="row"><button class="btn" value="ok">Valider</button><button class="btn alt" value="no" formnovalidate>Annuler</button></p></form>`);
  dlg.returnValue = "";
  const input = dlg.querySelector("input");
  dlg.addEventListener("close", () => ok(dlg.returnValue === "ok" ? input.value : null), {once:true});
 });
}
const options = (items, selected) => items.map(([v,l]) => h`<option value="${v}" ${new Safe(v === selected ? "selected" : "")}>${l}</option>`);
const profOptions = selected => options([["", "— Aucun —"], ...db.professors.map(p => [p.id, p.name + " — " + p.subject])], selected || "");

function openCourse(c){
 open(h`<h3>${c.id ? "Modifier le cours" : "Nouveau cours"}</h3>
 <form class="fields" id="courseForm">
  <input type="hidden" name="id" value="${c.id || ""}">
  <label class="wide">Titre<input name="title" required maxlength="200" value="${c.title}"></label>
  <label>Professeur<select name="profId">${profOptions(c.profId)}</select></label>
  <label>Matière / chapitre<input name="subject" maxlength="200" value="${c.subject}"></label>
  <label>Date<input type="date" name="date" value="${c.date ?? today()}"></label>
  <label>Statut<select name="status">${options(STATUSES.map(s => [s,s]), c.status)}</select></label>
  <label class="wide">Contenu<textarea name="content" required>${"\n" + (c.content ?? "")}</textarea></label>
  <label class="wide">À retenir (une fiche par ligne : « question : réponse »)<textarea name="important">${"\n" + (c.important ?? "")}</textarea></label>
  <div class="row wide"><button class="btn">Enregistrer</button><button type="button" class="btn alt" data-a="closeCourse">Annuler</button></div>
 </form>`);
}

/* ================= Vues ================= */
const PAGES = {home:"🏠 Accueil", links:"🔗 Mes sites", tasks:"✅ Tâches", rdv:"🤝 Rendez-vous", checks:"☑ À valider", planning:"📅 Planning",
 profs:"👥 Professeurs", courses:"📚 Cours", cards:"🧠 Révision", swim:"⏱ 400 m", grades:"📊 Notes", docs:"📁 Documents", progress:"📈 Progression", security:"🔐 Sécurité"};
const MENU = [["MON ESPACE",["home","links"]],["ORGANISATION",["tasks","rdv","checks","planning"]],["ARGENT",["money"]],
 ["FORMATION",["profs","courses","cards","swim","grades","docs","progress"]],["RÉGLAGES",["security"]]];
let view = {page:"home", prof:null, q:"", status:"", card:0, shown:false};

function go(page, more = {}){
 view = {page, prof:null, q:"", status:"", card:0, shown:false, ...more};
 draw(); scrollTo(0,0);
 const main = $("#main"); main.classList.remove("enter"); void main.offsetWidth; main.classList.add("enter");
}
function draw(){
 $("#nav").innerHTML = MENU.map(([group,pages]) => h`<span class="group">${group}</span>${pages.map(p => h`<button data-a="go" data-id="${p}" aria-current="${view.page === p ? "page" : "false"}">${PAGES[p]}</button>`)}`.s).join("");
 $("#main").innerHTML = VIEWS[view.page]().s;
 document.querySelectorAll("[data-height]").forEach(el => el.style.height = el.dataset.height + "px");
 document.querySelectorAll("[data-left]").forEach(el => el.style.left = el.dataset.left + "%");
}
const title = (t, sub, action="") => h`<div class="head"><div><h2>${t}</h2><p class="sub">${sub}</p></div>${action}</div>`;
const empty = t => h`<div class="empty">${t}</div>`;
const or = (arr, fn, text) => arr.length ? arr.map(fn) : empty(text);
const del = (kind, id) => h`<button class="btn danger small" data-a="del" data-kind="${kind}" data-id="${id}">Supprimer</button>`;
const average = list => list.length ? (list.reduce((s,g) => s + g.value/g.max*20, 0) / list.length).toFixed(2) + " / 20" : "—";
const clock = s => Math.floor(s/60) + ":" + String(Math.round(s%60)).padStart(2,"0");

const courseCard = c => h`<article class="card">
 <div class="row between"><h3>${c.title}</h3><span class="tag ${c.status === "Maîtrisé" ? "ok" : ""}">${c.status}</span></div>
 <p class="sub">${[profName(c.profId), c.subject, frDate(c.date)].filter(Boolean).join(" • ")}</p>
 <details><summary>Lire le cours</summary><p class="text">${c.content}</p>${c.important ? h`<div class="keep"><b>⭐ À retenir</b><p class="text">${c.important}</p></div>` : ""}</details>
 <p class="row"><button class="btn small alt" data-a="editCourse" data-id="${c.id}">✏ Modifier</button>${del("courses", c.id)}</p></article>`;
const gradeCard = g => h`<article class="card"><div class="row between"><h3>${g.title}</h3><span class="tag">${g.value} / ${g.max}</span></div>
 <p class="sub">${profName(g.profId)} • ${frDate(g.date)}</p><p class="text">${g.comment}</p>${del("grades", g.id)}</article>`;
const docRow = d => h`<div class="card row between"><span>📄 <b>${d.name}</b> <small class="sub">${Math.ceil(d.size/1024)} Ko</small></span>
 <span class="row"><button class="btn small alt" data-a="download" data-id="${d.id}">Télécharger</button>${del("documents", d.id)}</span></div>`;
const uploader = profId => h`<form class="card" id="docForm" data-prof="${profId || ""}"><label>Ajouter des documents (20 Mo maximum chacun)<input type="file" name="files" multiple required></label><p><button class="btn">Importer</button></p></form>`;
const eventRow = e => h`<div class="card row between"><span><b>${e.title}</b><br><span class="tag ${e.done ? "ok" : e.date < today() ? "late" : ""}">${frDate(e.date)}${e.done ? " • fait" : e.date < today() ? " • en retard" : ""}</span></span>
 <span class="row"><button class="btn small alt" data-a="toggle" data-id="${e.id}">${e.done ? "Rouvrir" : "✓ Fait"}</button>${del("events", e.id)}</span></div>`;
const sortedEvents = () => [...db.events].sort((a,b) => a.done - b.done || a.date.localeCompare(b.date));

function courseResults(){
 const q = view.q.toLowerCase();
 const list = db.courses.filter(c => (!view.status || c.status === view.status) &&
  [c.title, c.subject, c.content, c.important, profName(c.profId)].join(" ").toLowerCase().includes(q));
 return h`${or(list, courseCard, "Aucun cours trouvé.")}`;
}
function flashcards(){
 return db.courses.filter(c => c.status !== "Maîtrisé").flatMap(c => c.important.split("\n").filter(l => l.trim()).map(line => {
  const i = line.indexOf(" : ");
  return i > 0 ? {q:line.slice(0,i), a:line.slice(i+3), from:c.title} : {q:"Que faut-il retenir de « " + c.title + " » ?", a:line, from:c.title};
 }));
}

function chart(items, format){
 const max = Math.max(1, ...items.map(x => x[1]));
 return h`<div class="card chart">${items.map(([label,n]) => h`<div class="col"><b>${format(n)}</b><div class="bar" data-height="${n / max * 140 + 4}"></div><span>${label}</span></div>`)}</div>`;
}

const VIEWS = {
 home: () => {
  const done = db.courses.filter(c => c.status === "Maîtrisé").length, pct = db.courses.length ? Math.round(done / db.courses.length * 100) : 0;
  const next = sortedEvents().find(e => !e.done && e.date >= today());
  const days = next ? Math.round((Date.parse(next.date) - Date.parse(today())) / 86400000) : null;
  const best = db.swims.length ? Math.min(...db.swims.map(s => s.seconds)) : 0;
  return h`<div class="pool tilt"><div class="water"><i class="line"></i><i class="line"></i><i class="line"></i><div class="swimmer" data-left="${4 + pct * 0.82}"><span>🏊</span></div></div>
   <div class="board"><div><h2>Mon espace</h2>${pct} % des cours maîtrisés</div>
   <div>${next ? h`<span class="big">${days === 0 ? "Jour J" : "J-" + days}</span>${next.title}` : "Aucune échéance à venir"}</div></div></div>
  <div class="row"><button class="btn" data-a="newCourse">＋ Nouveau cours</button><button class="btn alt" data-a="go" data-id="cards">🧠 Réviser</button><button class="btn alt" data-a="go" data-id="swim">⏱ Noter un 400 m</button></div><br>
  <div class="grid">
   <div class="card tilt"><span class="big">${db.courses.length}</span>cours, dont ${done} maîtrisés</div>
   <div class="card tilt"><span class="big">${flashcards().length}</span>fiches à réviser</div>
   <div class="card tilt"><span class="big">${average(db.grades)}</span>moyenne sur ${db.grades.length} évaluations</div>
   <div class="card tilt"><span class="big">${best ? clock(best) : "—"}</span>meilleur 400 m${db.goals.swim ? " (objectif " + clock(db.goals.swim) + ")" : ""}</div>
  </div>
  <div class="grid">${[["tasks",db.tasks.filter(t => !t.done).length,"tâches à faire"],["rdv",db.rdv.filter(r => !r.done && r.date >= today()).length,"rendez-vous à venir"],["checks",db.checks.filter(c => c.status !== "Validé").length,"objets à valider"],["money",euro(cashNow()),"argent disponible"]]
   .map(([p,n,l]) => h`<div class="card tilt"><span class="big">${n}</span>${l}<p><button class="btn small" data-a="go" data-id="${p}">Ouvrir →</button></p></div>`)}</div>
  <h3>Prochains rendez-vous</h3>${or(byDate(db.rdv).filter(r => !r.done && r.date >= today()).slice(0,3), rdvRow, "Aucun rendez-vous prévu.")}
  <h3>Cours par professeur</h3>${chart(db.professors.map(p => [p.emoji + " " + p.name, db.courses.filter(c => c.profId === p.id).length]), String)}
  <h3>Mes badges</h3><div class="grid">${[["🥉","Premier plongeon","1 cours enregistré",db.courses.length >= 1],["📚","Bibliothèque","10 cours enregistrés",db.courses.length >= 10],
   ["🥇","Maîtrise","10 cours maîtrisés",done >= 10],["⏱","Objectif 400 m","temps visé atteint",best > 0 && db.goals.swim > 0 && best <= db.goals.swim]]
   .map(([icon,name,how,ok]) => h`<div class="card tilt ${ok ? "" : "locked"}"><span class="medal">${icon}</span><b>${name}</b><p class="sub">${how} — ${ok ? "obtenu" : "à débloquer"}</p></div>`)}</div>
  <h3>Prochaines échéances</h3>${or(sortedEvents().filter(e => !e.done).slice(0,3), eventRow, "Rien de prévu. Ajoute tes examens dans Planning.")}
  <h3>Derniers cours</h3>${or(db.courses.slice(0,3), courseCard, "Tes cours apparaîtront ici.")}`;
 },

 profs: () => h`${title("Professeurs", "Un espace pour chaque matière.", h`<button class="btn" data-a="editProf" data-id="">＋ Ajouter</button>`)}
  <div class="grid">${db.professors.map(p => h`<article class="card tilt"><span class="medal">${p.emoji}</span><h3>${p.name}</h3><p class="sub">${p.subject}</p>
   <p>${db.courses.filter(c => c.profId === p.id).length} cours</p><button class="btn small" data-a="prof" data-id="${p.id}">Ouvrir →</button></article>`)}</div>`,

 prof: () => {
  const p = db.professors.find(x => x.id === view.prof), mine = x => x.profId === p.id;
  return h`${title(p.emoji + " " + p.name, p.subject, h`<span class="row"><button class="btn" data-a="newCourse">＋ Cours</button><button class="btn alt" data-a="editProf" data-id="${p.id}">Modifier</button>${del("professors", p.id)}</span>`)}
   <h3>Cours</h3>${or(db.courses.filter(mine), courseCard, "Aucun cours.")}
   <h3>Documents</h3>${uploader(p.id)}${db.documents.filter(mine).map(docRow)}
   <h3>Évaluations (moyenne : ${average(db.grades.filter(mine))})</h3>${or(db.grades.filter(mine), gradeCard, "Aucune évaluation.")}`;
 },

 courses: () => h`${title("Tous mes cours", "Cherche dans les titres, le contenu et les points à retenir.", h`<button class="btn" data-a="newCourse">＋ Nouveau cours</button>`)}
  <div class="card row"><input id="search" type="search" placeholder="Rechercher…" aria-label="Rechercher" value="${view.q}">
  <select id="statusFilter" aria-label="Statut">${options([["","Tous les statuts"], ...STATUSES.map(s => [s,s])], view.status)}</select></div>
  <div id="results">${courseResults()}</div>`,

 cards: () => {
  const all = flashcards(), c = all[view.card % (all.length || 1)];
  return h`${title("Révision", "Fiches tirées de « À retenir » dans les cours non maîtrisés.")}
   ${c ? h`<div class="flip"><div class="faces">
    <div class="card flash"><p class="sub">Fiche ${view.card % all.length + 1} / ${all.length} • ${c.from}</p><h3>${c.q}</h3><button class="btn" data-a="show">Retourner la fiche ↻</button></div>
    <div class="card flash"><p class="sub">Réponse</p><p class="text">${c.a}</p><button class="btn" data-a="next">Fiche suivante →</button></div></div></div>`
    : empty("Ajoute des lignes « question : réponse » dans le champ À retenir d'un cours.")}`;
 },

 planning: () => h`${title("Planning", "Examens, dossiers à rendre, stages.")}
  <form class="card fields" id="eventForm"><label>Quoi ?<input name="title" required maxlength="200"></label><label>Date<input type="date" name="date" required></label><button class="btn wide">Ajouter</button></form>
  ${or(sortedEvents(), eventRow, "Aucune échéance.")}`,

 swim: () => {
  const list = [...db.swims].sort((a,b) => b.date.localeCompare(a.date)), best = list.length ? Math.min(...list.map(s => s.seconds)) : 0, goal = db.goals.swim;
  return h`${title("Test 400 m nage libre", "Note tes temps et suis ton objectif (à vérifier auprès de ton centre).")}
   <form class="card fields" id="swimForm"><label>Date<input type="date" name="date" value="${today()}" required></label>
   <label>Temps (min:sec)<input name="time" pattern="[0-9]{1,2}:[0-5][0-9]" placeholder="7:30" required></label><button class="btn wide">Enregistrer le temps</button></form>
   <form class="card fields" id="swimGoalForm"><label>Mon objectif (min:sec)<input name="time" pattern="[0-9]{1,2}:[0-5][0-9]" value="${goal ? clock(goal) : ""}" required></label><button class="btn alt">Définir</button></form>
   ${goal && best ? h`<div class="card"><b>${best <= goal ? "✅ Objectif atteint" : "Encore " + clock(best - goal) + " à gagner"}</b><progress max="1" value="${Math.min(goal/best,1)}"></progress></div>` : ""}
   ${list.length ? h`<h3>Mes 8 derniers temps (barre plus basse = plus rapide)</h3>${chart(list.slice(0,8).reverse().map(x => [frDate(x.date).slice(0,5), x.seconds]), clock)}` : ""}
   ${or(list, s => h`<div class="card row between"><span><b>${clock(s.seconds)}</b> — ${frDate(s.date)} ${s.seconds === best ? h`<span class="tag ok">record</span>` : ""}</span>${del("swims", s.id)}</div>`, "Aucun temps enregistré.")}`;
 },

 grades: () => h`${title("Carnet de notes", "Moyenne générale : " + average(db.grades))}
  <form class="card fields" id="gradeForm"><label>Évaluation<input name="title" required maxlength="200"></label><label>Professeur<select name="profId">${profOptions()}</select></label>
  <label>Note<input type="number" name="value" min="0" step="0.01" required></label><label>Sur<input type="number" name="max" min="1" step="0.01" value="20" required></label>
  <label>Date<input type="date" name="date" value="${today()}"></label><label>Commentaire<input name="comment" maxlength="2000"></label><button class="btn wide">Ajouter la note</button></form>
  ${or(db.grades, gradeCard, "Aucune évaluation.")}`,

 docs: () => h`${title("Documents", "Tous tes fichiers, chiffrés.")}${uploader("")}
  ${or(db.documents, d => h`<p class="sub">${d.profId ? profName(d.profId) : "Général"}</p>${docRow(d)}`, "Aucun document.")}`,

 progress: () => {
  const bar = (label, n, max) => h`<div class="card"><div class="row between"><b>${label}</b><span>${n} / ${max}</span></div><progress max="${max}" value="${Math.min(n,max)}"></progress></div>`;
  return h`${title("Progression", "Tes objectifs et la maîtrise par professeur.")}
   ${bar("Cours enregistrés", db.courses.length, db.goals.courses)}${bar("Évaluations", db.grades.length, db.goals.grades)}
   <form class="card fields" id="goalForm"><label>Objectif de cours<input type="number" min="1" name="courses" value="${db.goals.courses}" required></label>
   <label>Objectif d'évaluations<input type="number" min="1" name="grades" value="${db.goals.grades}" required></label><button class="btn alt">Mettre à jour</button></form>
   <h3>Cours maîtrisés</h3>${db.professors.map(p => { const l = db.courses.filter(c => c.profId === p.id); return l.length ? bar(p.name, l.filter(c => c.status === "Maîtrisé").length, l.length) : ""; })}`;
 },

 security: () => h`${title("Sécurité et sauvegarde", "Verrouillage automatique après 10 minutes d'inactivité.")}
  <div class="card"><h3>Sauvegarde chiffrée</h3><p class="sub">Elle s'ouvre avec le mot de passe en vigueur au moment de son téléchargement. Fais-en une chaque semaine et garde-la sur un autre support.</p><button class="btn" data-a="export">Télécharger</button></div>
  <div class="card"><h3>Restaurer</h3><label>Fichier JSON (nouvelle ou ancienne version)<input type="file" id="restore" accept=".json"></label></div>
  <form class="card fields" id="pwForm"><h3 class="wide">Changer de mot de passe</h3><label>Actuel<input type="password" name="old" required autocomplete="current-password"></label>
  <label>Nouveau (12 caractères min.)<input type="password" name="new" minlength="12" required autocomplete="new-password"></label><button class="btn wide">Changer</button></form>`
};

/* ================= Actions ================= */
const ACTIONS = {
 go: id => go(id),
 prof: id => go("prof", {prof:id}),
 lock, export: exportBackup, study: toggleStudy,
 theme: () => setTheme(document.documentElement.dataset.theme === "dark" ? "light" : "dark"),
 newCourse: () => openCourse({profId:view.prof}),
 editCourse: id => openCourse(db.courses.find(c => c.id === id)),
 closeCourse: async () => { dlg.close(); if (db.draft) { db.draft = null; await save(); } },
 show: (_, el) => el.closest(".flip").classList.add("on"),
 next: () => { view.card++; view.shown = false; draw(); },
 toggle: async id => { const e = db.events.find(x => x.id === id); e.done = !e.done; await save(); draw(); },
 editProf: id => {
  const p = db.professors.find(x => x.id === id) || {};
  open(h`<h3>Professeur</h3><form class="fields" id="profForm"><input type="hidden" name="id" value="${p.id}">
   <label>Prénom<input name="name" value="${p.name}" required maxlength="200"></label><label>Matière<input name="subject" value="${p.subject}" required maxlength="200"></label>
   <label>Emoji<input name="emoji" value="${p.emoji || "👤"}" maxlength="8"></label>
   <div class="row wide"><button class="btn">Enregistrer</button><button type="button" class="btn alt" data-a="closeCourse">Annuler</button></div></form>`);
 },
 async del(id, el){
  const kind = el.dataset.kind;
  if (!confirm("Supprimer définitivement ?")) return;
  db[kind] = db[kind].filter(x => x.id !== id);
  if (kind === "professors") [...db.courses, ...db.grades, ...db.documents].forEach(x => { if (x.profId === id) x.profId = null; });
  await save(kind === "documents" ? [["file:" + id, undefined]] : []);
  kind === "professors" ? go("profs") : draw();
 },
 async download(id){
  const d = db.documents.find(x => x.id === id);
  const bytes = await unseal(key, "file:" + id, await get("file:" + id));
  download(d.name, new Blob([bytes], {type:"application/octet-stream"}));
 }
};

const seconds = t => { const [m,s] = t.split(":").map(Number); return m*60 + s; };
const FORMS = {
 async courseForm(v){
  const i = db.courses.findIndex(c => c.id === v.id);
  const course = clean({...emptyData(), courses:[{...v, id:v.id || uid(), profId:v.profId || null}]}).courses[0];
  course.subject ||= db.professors.find(x => x.id === course.profId)?.subject || "";
  i >= 0 ? db.courses[i] = course : db.courses.unshift(course);
  db.draft = null; await save(); dlg.close(); draw(); notify("Cours enregistré.");
 },
 async profForm(v){
  const p = db.professors.find(x => x.id === v.id);
  p ? Object.assign(p, v, {id:p.id}) : db.professors.push({...v, id:uid()});
  await save(); dlg.close(); draw();
 },
 async eventForm(v){ db.events.push({...v, id:uid(), done:false}); await save(); draw(); },
 async swimForm(v){ db.swims.push({id:uid(), date:v.date, seconds:seconds(v.time)}); await save(); draw(); },
 async swimGoalForm(v){ db.goals.swim = seconds(v.time); await save(); draw(); },
 async goalForm(v){ db.goals.courses = Number(v.courses); db.goals.grades = Number(v.grades); await save(); draw(); },
 async gradeForm(v){
  if (Number(v.value) > Number(v.max)) return notify("La note dépasse le maximum.");
  db.grades.unshift({...v, id:uid(), profId:v.profId || null, value:Number(v.value), max:Number(v.max)});
  await save(); draw();
 },
 async docForm(_, form){
  const added = [], metas = [];
  for (const f of form.elements.files.files) {
   if (f.size > 20*1024*1024) { notify(f.name + " dépasse 20 Mo."); continue; }
   const id = uid();
   added.push(["file:" + id, await seal(key, "file:" + id, await f.arrayBuffer())]);
   metas.push({id, name:f.name.slice(0,200), size:f.size, profId:form.dataset.prof || null});
  }
  if (!metas.length) return;
  db.documents.push(...metas);
  try { await save(added); } catch (ex) { db.documents = db.documents.filter(d => !metas.includes(d)); throw ex; }
  draw(); notify(metas.length + " document(s) ajouté(s).");
 },
 async pwForm(v){
  let raw;
  try { raw = await unwrapDataKey(v.old, await get("key")); } catch { return notify("Mot de passe actuel incorrect."); }
  await write([["key", await wrapDataKey(v.new, raw)]]);
  draw(); notify("Mot de passe changé. Télécharge une nouvelle sauvegarde.");
 }
};

const fail = ex => { console.error(ex); notify(ex.message || "Une erreur est survenue."); };
document.addEventListener("click", e => {
 const el = e.target.closest("[data-a]");
 if (el && key) Promise.resolve(ACTIONS[el.dataset.a](el.dataset.id, el)).catch(fail);
});
document.addEventListener("submit", e => {
 const f = e.target, fn = FORMS[f.getAttribute("id")];
 if (!fn || !key) return;
 e.preventDefault();
 const button = e.submitter; if (button) button.disabled = true; // évite les doubles clics
 fn(Object.fromEntries(new FormData(f)), f).catch(fail).finally(() => { if (button) button.disabled = false; });
});
document.addEventListener("input", e => {
 if (e.target.id === "search") { view.q = e.target.value; $("#results").innerHTML = courseResults().s; }
});
document.addEventListener("change", e => {
 const t = e.target;
 if (t.id === "statusFilter") { view.status = t.value; $("#results").innerHTML = courseResults().s; }
 if ((t.id === "restore" || t.id === "lockRestore") && t.files[0]) {
  restore(t.files[0]).catch(ex => {
   const msg = ex.name === "OperationError" ? "Mot de passe incorrect ou fichier modifié." : ex.message;
   key ? notify(msg) : $("#lockError").textContent = msg;
  }).finally(() => t.value = "");
 }
});
dlg.addEventListener("cancel", e => { if ($("#courseForm")) e.preventDefault(); }); // Échap ne fait pas perdre un cours

function setTheme(t){
 document.documentElement.dataset.theme = t;
 try { localStorage.setItem("bpjeps-theme", t); } catch {}
}

/* ================= Liens, tâches, rendez-vous, validations, argent ================= */
const LINK_GROUPS = ["Mes sites","Mes boîtes e-mail","Mes comptes sport"];
const DEFAULT_LINKS = [
 [0,"ANEF","https://administration-etrangers-en-france.interieur.gouv.fr/particuliers/#/","🏛","anef.png"],
 [0,"FFSS","https://www.ffss.fr/coffre/","🛟","ffss.png"],
 [0,"Protection civile bénévole","https://benevolat.protection-civile.org/user","⛑","protection.jfif"],
 [0,"Compte protection civile","https://admin-formations.protection-civile.org/my-account","⛑","protection.jfif"],
 [0,"France Travail","https://candidat.francetravail.fr/profil-professionnel/#/profil/synthese","💼","france travail.png"],
 [0,"Page Facebook Polyvalent","https://web.facebook.com/profile.php?id=100063597277944","👍","p.png"],
 [0,"Ameli","https://assure.ameli.fr/","🩺","ameli.png"],
 [0,"Impôts","https://cfspart.impots.gouv.fr/","🧾","impo.png"],
 [0,"CPF","https://www.moncompteformation.gouv.fr/espace-prive/html/#/utilisateur/mon-compte","🎓","CPF.jpg"],
 [0,"Parcoursup","https://authentification.parcoursup.fr/Authentification/connexion","🏫","prc.png"],
 [0,"GitHub","https://github.com/settings/profile","💻","s.png"],
 [0,"Social Blade","https://socialblade.com/account","📊","sosial balade.jpg"],
 [0,"QR officiel 2026","https://goqr.me/","🔳","download.jpg"],
 [1,"E-mail entraîneur","https://mail.google.com/mail/u/1/#inbox","📧","email khelifa entraineur.webp"],
 [1,"Outlook","https://outlook.live.com/","📨",""],
 [1,"Yahoo","https://mail.yahoo.com/","📩",""],
 [1,"ProtonMail","https://mail.proton.me/","🔏",""],
 [2,"Garmin","https://connect.garmin.com/modern/home","⌚","download.jpg"],
 [2,"Ahotu","https://www.ahotu.com/fr/p/profil/accueil","🏃","ahoto.jpg"],
 [2,"FSGT","https://monespace.fsgt.org/auth/login","🏅","fsgt.png"],
 [2,"FFA","https://www.athle.fr/espace-personnel/","👟","FFA.svg"],
 [2,"FF Triathlon","https://espacetri.fftri.com/users/user/login","🚴","FF Triathlon.png"],
 [2,"USOB","https://usob.monclub.app/app","🏊","USOB.png"]
].map(([g,name,url,emoji,img],i) => ({id:"lien-" + i, group:LINK_GROUPS[g], name, url, emoji, img}));
const DEFAULT_CHECKS = ["Test 400 m nage libre","PSE1","PSE2"].map((t,i) => ({id:"val-" + i, title:t, category:"Formation", status:"À valider", date:"", note:""}));
const CHECK_STATUS = ["À valider","En cours","Validé"];
const PRIORITIES = ["Haute","Normale","Basse"];
const TYPES = {expense:["Dépense","🛒",-1], income:["Travail / salaire","💼",1], gift:["Argent reçu","💰",1], bonus:["Bonus / prime","⭐",1],
 lend:["Crédit donné","📤",-1], borrow:["Crédit reçu","🤝",1], repayIn:["Remboursement reçu","↙️",1], repayOut:["Remboursement payé","↗️",-1]};
const NEEDS_PERSON = ["gift","lend","borrow","repayIn","repayOut"];
const emptyMoney = () => ({people:[], ops:[], deleted:[], goal:500, goalName:"Mon objectif d'épargne", hide:false});

const txt = (v, max=200) => typeof v === "string" ? v.slice(0, max) : "";
const okId = v => typeof v === "string" && /^[\w-]{1,64}$/.test(v);
const safeId = v => okId(v) ? v : uid();
const isDate = v => /^\d{4}-\d{2}-\d{2}$/.test(v) ? v : "";
const rows = a => (Array.isArray(a) ? a : []).filter(x => x && typeof x === "object");
/* Seules les adresses https sont acceptées (pas de javascript: ni data:) */
const safeUrl = v => { try { const u = new URL(v); return u.protocol === "https:" ? u.href : ""; } catch { return ""; } };
const safeImg = v => /^[\w .-]{1,80}\.(png|jpe?g|jfif|webp|svg|gif)$/i.test(v) ? v : "";

function cleanMoney(m){
 const ops = a => rows(a).filter(o => okId(o.id) && Object.hasOwn(TYPES, o.type) && Number(o.amount) > 0 && Number.isFinite(Number(o.amount)) && isDate(o.date))
  .map(o => ({id:o.id, type:o.type, amount:Number(o.amount), date:o.date, personId:okId(o.personId) ? o.personId : "", description:txt(o.description,500), created:Number(o.created) || 0}));
 return {people:rows(m?.people).filter(p => okId(p.id) && p.name).map(p => ({id:p.id, name:txt(p.name), phone:txt(p.phone,40), note:txt(p.note,2000)})),
  ops:ops(m?.ops ?? m?.operations), deleted:ops(m?.deleted), goal:Number(m?.goal) > 0 ? Number(m.goal) : 500,
  goalName:txt(m?.goalName,40) || "Mon objectif d'épargne", hide:m?.hide === true};
}
function cleanExtra(src){
 return {
  tasks: rows(src.tasks).map(t => ({id:safeId(t.id), title:txt(t.title), date:isDate(t.date), priority:PRIORITIES.includes(t.priority) ? t.priority : "Normale", done:t.done === true})),
  rdv: rows(src.rdv).map(r => ({id:safeId(r.id), title:txt(r.title), date:isDate(r.date), time:/^\d{2}:\d{2}$/.test(r.time) ? r.time : "", place:txt(r.place), note:txt(r.note,1000), done:r.done === true})),
  checks: src.checks === undefined ? structuredClone(DEFAULT_CHECKS) : rows(src.checks).map(c => ({id:safeId(c.id), title:txt(c.title), category:txt(c.category,60), status:CHECK_STATUS.includes(c.status) ? c.status : CHECK_STATUS[0], date:isDate(c.date), note:txt(c.note,1000)})),
  links: src.links === undefined ? structuredClone(DEFAULT_LINKS) : rows(src.links).filter(l => safeUrl(l.url)).map(l => ({id:safeId(l.id), group:LINK_GROUPS.includes(l.group) ? l.group : LINK_GROUPS[0], name:txt(l.name,80), url:safeUrl(l.url), emoji:txt(l.emoji,8) || "🔗", img:safeImg(l.img)})),
  money: cleanMoney(src.money)
 };
}

/* ---------- Vues : liens, tâches, rendez-vous, validations ---------- */
const linkTile = l => h`<div class="tile card tilt"><a href="${l.url}" target="_blank" rel="noopener noreferrer"><span class="ico">${l.emoji}${l.img ? h`<img src="${l.img}" alt="">` : ""}</span><b>${l.name}</b></a>
 <span class="tools"><button class="btn small alt" data-a="editLink" data-id="${l.id}" aria-label="Modifier">✏</button></span></div>`;
const taskRow = t => h`<div class="card row between ${t.done ? "finished" : ""}"><span><b>${t.title}</b><br><span class="tag ${t.priority === "Haute" ? "late" : ""}">${t.priority}</span>
 ${t.date ? h`<span class="tag ${!t.done && t.date < today() ? "late" : ""}">${frDate(t.date)}</span>` : ""}</span>
 <span class="row"><button class="btn small alt" data-a="doneTask" data-id="${t.id}">${t.done ? "Rouvrir" : "✓ Fait"}</button>${del("tasks", t.id)}</span></div>`;
const rdvRow = r => h`<div class="card row between ${r.done ? "finished" : ""}"><span><b>📍 ${r.title}</b><br><span class="tag ${!r.done && r.date < today() ? "late" : ""}">${frDate(r.date)} ${r.time}</span> <span class="sub">${r.place}</span><br><span class="sub">${r.note}</span></span>
 <span class="row"><button class="btn small alt" data-a="doneRdv" data-id="${r.id}">${r.done ? "Rouvrir" : "✓ Passé"}</button>${del("rdv", r.id)}</span></div>`;
const checkRow = c => h`<article class="card"><div class="row between"><h3>${c.title}</h3><span class="tag ${c.status === "Validé" ? "ok" : c.status === "En cours" ? "" : "late"}">${c.status}</span></div>
 <p class="sub">${[c.category, c.date ? "validé le " + frDate(c.date) : "", c.note].filter(Boolean).join(" • ")}</p>
 <p class="row">${CHECK_STATUS.filter(s => s !== c.status).map(s => h`<button class="btn small alt" data-a="setCheck" data-id="${c.id}" data-status="${s}">→ ${s}</button>`)}${del("checks", c.id)}</p></article>`;
const byDate = list => [...list].sort((a,b) => a.done - b.done || (a.date || "9999").localeCompare(b.date || "9999") || (a.time || "").localeCompare(b.time || ""));

/* ---------- Argent ---------- */
const sum = list => list.reduce((s,o) => s + Math.round(o.amount*100), 0) / 100;
const euro = n => db.money.hide ? "•••• €" : new Intl.NumberFormat("fr-FR", {style:"currency", currency:"EUR"}).format(n || 0);
const cents = n => Math.round(n*100) / 100;
const person = id => db.money.people.find(p => p.id === id);
const personName = o => person(o.personId)?.name || (o.personId ? "Personne supprimée" : "Moi");
function balance(id, ops = db.money.ops){
 const s = t => sum(ops.filter(o => o.personId === id && o.type === t));
 return {owesMe:cents(s("lend") - s("repayIn")), iOwe:cents(s("borrow") - s("repayOut"))};
}
/* Refuse une modification qui rendrait un solde de crédit négatif */
const breaks = (next, ids) => ids.some(id => { const a = balance(id), b = balance(id, next); return (b.owesMe < 0 && b.owesMe < a.owesMe) || (b.iOwe < 0 && b.iOwe < a.iOwe); });
const cashNow = () => cents(sum(db.money.ops.filter(o => TYPES[o.type][2] > 0)) - sum(db.money.ops.filter(o => TYPES[o.type][2] < 0)));
const ofType = (types, key="") => sum(db.money.ops.filter(o => types.includes(o.type) && o.date.startsWith(key)));
const IN = ["income","gift","bonus"];

function historyRows(){
 const q = view.q.toLowerCase();
 const list = db.money.ops.filter(o => (!view.status || o.type === view.status) && (!view.month || o.date.startsWith(view.month)) && (personName(o) + " " + o.description).toLowerCase().includes(q))
  .sort((a,b) => b.date.localeCompare(a.date) || b.created - a.created);
 return h`<p class="sub">${list.length} opération(s)</p>${or(list, o => { const [label,icon,s] = TYPES[o.type]; return h`<div class="card row between"><span>${icon} <b>${label}</b><br><span class="sub">${personName(o)} • ${frDate(o.date)} ${o.description}</span></span>
  <span class="row"><b class="${s > 0 ? "plus" : "minus"}">${s > 0 ? "+" : "−"}${euro(o.amount)}</b><button class="btn small alt" data-a="editOp" data-id="${o.id}" aria-label="Modifier">✏</button><button class="btn danger small" data-a="delOp" data-id="${o.id}" aria-label="Supprimer">🗑</button></span></div>`; }, "Aucune opération.")}`;
}
function moneyView(){
 const m = db.money, cash = cashNow(), bal = m.people.map(p => balance(p.id));
 const owed = sum(bal.map(b => ({amount:Math.max(0,b.owesMe)}))), debts = sum(bal.map(b => ({amount:Math.max(0,b.iOwe)})));
 const saved = Math.max(0, cents(cash - debts)), pct = Math.min(100, saved / m.goal * 100);
 const n = m.ops.length, level = Math.floor(n/10) + 1;
 const days = new Set(m.ops.filter(o => o.created).map(o => dayOf(new Date(o.created))));
 let streak = 0; const d = new Date(); if (!days.has(dayOf(d))) d.setDate(d.getDate()-1);
 while (days.has(dayOf(d))) { streak++; d.setDate(d.getDate()-1); }
 const now = new Date();
 const six = [...Array(6)].map((_,i) => new Date(now.getFullYear(), now.getMonth()-5+i, 1)).map(x => ({label:x.toLocaleDateString("fr-FR",{month:"short"}), i:ofType(IN, dayOf(x).slice(0,7)), e:ofType(["expense"], dayOf(x).slice(0,7))}));
 const max = Math.max(1, ...six.flatMap(x => [x.i, x.e]));
 const months = [...new Set(m.ops.map(o => o.date.slice(0,7)))].sort().reverse();
 const recap = (label, k) => h`<div class="card tilt"><b>${label}</b><br>Revenus <b class="plus">${euro(ofType(IN,k))}</b><br>Dépenses <b class="minus">${euro(ofType(["expense"],k))}</b><br>Dont bonus ${euro(ofType(["bonus"],k))}<br>Résultat <b>${euro(ofType(IN,k) - ofType(["expense"],k))}</b></div>`;
 const paidBack = m.people.some(p => m.ops.some(o => o.personId === p.id && o.type.startsWith("repay")) && !balance(p.id).owesMe && !balance(p.id).iOwe);
 return h`${title("Mon argent", "Revenus, dépenses et crédits, chiffrés avec le reste.", h`<span class="row"><button class="btn" data-a="newOp">＋ Opération</button><button class="btn alt" data-a="eye">👁 Masquer</button><button class="btn alt" data-a="csv">📊 CSV</button></span>`)}
  <div class="grid">${[["Disponible",cash],["Revenus (hors crédits)",ofType(IN)],["Dépenses",ofType(["expense"])],["On me doit",owed],["Je dois",debts]].map(([l,v]) => h`<div class="card tilt"><span class="big">${euro(v)}</span>${l}</div>`)}</div>
  <div class="card"><div class="row between"><b>🎯 ${m.goalName}</b><button class="btn small alt" data-a="moneyGoal">Modifier</button></div><progress max="100" value="${pct}"></progress><p class="sub">${Math.floor(pct)} % • ${euro(saved)} sur ${euro(m.goal)} (dettes déduites)</p></div>
  <div class="card"><b>🎮 Niveau ${level}</b> • 🔥 ${streak} jour(s) d'affilée<p class="row">${[["🌱","1re opération",n>=1],["📚","25 opérations",n>=25],["🔥","3 jours d'affilée",streak>=3],["👥","3 personnes",m.people.length>=3],["🤝","Crédit remboursé",paidBack],["🎯","Objectif atteint",pct>=100]].map(([i,t,on]) => h`<span class="tag ${on ? "ok" : "off"}">${i} ${t}</span>`)}</p></div>
  <div class="row">${Object.entries(TYPES).map(([k,v]) => h`<button class="btn alt small" data-a="newOp" data-id="${k}">${v[1]} ${v[0]}</button>`)}</div><br>
  <h3>6 derniers mois (bleu : revenus, rouge : dépenses)</h3><div class="card chart">${six.map(x => h`<div class="col"><div class="pair"><div class="bar" title="${euro(x.i)}" data-height="${x.i/max*140+4}"></div><div class="bar red" title="${euro(x.e)}" data-height="${x.e/max*140+4}"></div></div><span>${x.label}</span></div>`)}</div>
  <div class="grid">${recap("Ce mois-ci", today().slice(0,7))}${recap("Année " + today().slice(0,4), today().slice(0,4))}</div>
  <div class="head"><h3>👥 Mes personnes</h3><button class="btn small" data-a="editPerson">＋ Ajouter</button></div>
  <div class="grid">${m.people.map(p => { const b = balance(p.id); return h`<div class="card"><h3>${p.name}</h3><p class="sub">${p.phone} ${p.note}</p><p>Me doit <b>${euro(b.owesMe)}</b><br>Je dois <b>${euro(b.iOwe)}</b></p>
   <p class="row">${b.owesMe > 0 ? h`<button class="btn small" data-a="settle" data-id="${p.id}" data-type="repayIn">Il me rembourse</button>` : ""}${b.iOwe > 0 ? h`<button class="btn small" data-a="settle" data-id="${p.id}" data-type="repayOut">Je rembourse</button>` : ""}<button class="btn small alt" data-a="editPerson" data-id="${p.id}">✏</button>${m.ops.some(o => o.personId === p.id) || m.deleted.some(o => o.personId === p.id) ? "" : h`<button class="btn danger small" data-a="delPerson" data-id="${p.id}">🗑</button>`}</p></div>`; })}</div>
  <h3>📜 Historique</h3><div class="card row"><input id="moneySearch" type="search" placeholder="Nom ou description…" value="${view.q}">
   <select id="typeFilter">${options([["","Tous les types"], ...Object.entries(TYPES).map(([k,v]) => [k,v[0]])], view.status)}</select>
   <select id="monthFilter">${options([["","Tous les mois"], ...months.map(x => [x,x])], view.month || "")}</select></div>
  <div id="history">${historyRows()}</div>
  <details class="card"><summary>🗑 Corbeille (${m.deleted.length})</summary>${m.deleted.slice().reverse().map(o => h`<p class="row between"><span>${TYPES[o.type][0]} • ${euro(o.amount)} • ${personName(o)} • ${frDate(o.date)}</span><button class="btn small alt" data-a="undoOp" data-id="${o.id}">↩ Récupérer</button></p>`)}</details>
  <div class="card"><h3>Reprendre mon ancien ARGENT 3D</h3><p class="sub">Choisis ton fichier de sauvegarde « argent-3d-sauvegarde », ou reprends les données de ce navigateur.</p><label>Fichier de sauvegarde<input type="file" id="argentFile" accept=".json"></label><p><button class="btn alt" data-a="argentLocal">Reprendre depuis ce navigateur</button></p></div>`;
}
function dayOf(d){ return new Date(d - d.getTimezoneOffset()*60000).toISOString().slice(0,10); }

function openOp(o){
 const type = o.type || "expense";
 open(h`<h3>${o.id ? "Modifier l'opération" : "Nouvelle opération"}</h3><form class="fields" id="opForm"><input type="hidden" name="id" value="${o.id || ""}">
  <label>Type<select name="type">${options(Object.entries(TYPES).map(([k,v]) => [k, v[1] + " " + v[0]]), type)}</select></label>
  <label>Montant (€)<input name="amount" type="number" min="0.01" step="0.01" value="${o.amount || ""}" required></label>
  <label>Personne (obligatoire pour crédits et argent reçu)<select name="personId">${options([["","— Aucune —"], ...db.money.people.map(p => [p.id,p.name])], o.personId || "")}</select></label>
  <label>Ou nouvelle personne<input name="newName" maxlength="200"></label>
  <label>Date<input name="date" type="date" value="${o.date || today()}" required></label>
  <label>Description<input name="description" maxlength="500" value="${o.description}"></label>
  <div class="row wide"><button class="btn">Enregistrer</button><button type="button" class="btn alt" data-a="closeCourse">Annuler</button></div></form>`);
}
const redraw = async () => { await save(); draw(); };

async function importArgent(src){
 const data = src.data || src;
 if (!Array.isArray(data.people) || !Array.isArray(data.operations)) throw new Error("Ce n'est pas une sauvegarde ARGENT 3D.");
 if (db.money.ops.length && !confirm("Remplacer les données d'argent actuelles ?")) return false;
 db.money = cleanMoney({...data, goal:src.prefs?.goal, goalName:src.prefs?.goalName});
 await redraw(); notify("Données ARGENT 3D reprises et chiffrées."); return true;
}

Object.assign(PAGES, {money:"💶 Argent"});
Object.assign(VIEWS, {
 money: moneyView,
 links: () => h`${title("Mes sites et comptes", "Tous tes accès au même endroit.", h`<button class="btn" data-a="editLink">＋ Ajouter un lien</button>`)}
  ${LINK_GROUPS.map(g => h`<h3>${g}</h3><div class="grid tiles">${db.links.filter(l => l.group === g).map(linkTile)}</div>`)}`,
 tasks: () => h`${title("Mes tâches", db.tasks.filter(t => !t.done).length + " à faire")}
  <form class="card fields" id="taskForm"><label>Tâche<input name="title" required maxlength="200"></label><label>Pour le<input type="date" name="date"></label><label>Priorité<select name="priority">${options(PRIORITIES.map(p => [p,p]), "Normale")}</select></label><button class="btn wide">Ajouter</button></form>
  ${or(byDate(db.tasks), taskRow, "Aucune tâche.")}`,
 rdv: () => h`${title("Mes rendez-vous", "Date, heure et lieu.")}
  <form class="card fields" id="rdvForm"><label>Avec qui / quoi<input name="title" required maxlength="200"></label><label>Date<input type="date" name="date" required></label><label>Heure<input type="time" name="time" required></label><label>Lieu<input name="place" maxlength="200"></label><label class="wide">Note<input name="note" maxlength="1000"></label><button class="btn wide">Ajouter</button></form>
  ${or(byDate(db.rdv), rdvRow, "Aucun rendez-vous.")}`,
 checks: () => { const ok = db.checks.filter(c => c.status === "Validé").length; return h`${title("À valider", ok + " / " + db.checks.length + " validés")}
  <div class="card"><progress max="${db.checks.length || 1}" value="${ok}"></progress></div>
  <form class="card fields" id="checkForm"><label>Objet à valider<input name="title" required maxlength="200"></label><label>Catégorie<input name="category" maxlength="60" value="Formation"></label><label>Note<input name="note" maxlength="1000"></label><button class="btn wide">Ajouter</button></form>
  ${or([...db.checks].sort((a,b) => (a.status === "Validé") - (b.status === "Validé")), checkRow, "Rien à valider.")}`; }
});

Object.assign(ACTIONS, {
 doneTask: async id => { const t = db.tasks.find(x => x.id === id); t.done = !t.done; await redraw(); },
 doneRdv: async id => { const r = db.rdv.find(x => x.id === id); r.done = !r.done; await redraw(); },
 setCheck: async (id, el) => { const c = db.checks.find(x => x.id === id); c.status = el.dataset.status; c.date = c.status === "Validé" ? today() : ""; await redraw(); },
 editLink: id => {
  const l = db.links.find(x => x.id === id) || {};
  open(h`<h3>Lien</h3><form class="fields" id="linkForm"><input type="hidden" name="id" value="${l.id || ""}">
   <label>Nom<input name="name" required maxlength="80" value="${l.name}"></label><label>Adresse (https://)<input name="url" type="url" required value="${l.url}"></label>
   <label>Groupe<select name="group">${options(LINK_GROUPS.map(g => [g,g]), l.group)}</select></label><label>Emoji<input name="emoji" maxlength="8" value="${l.emoji || "🔗"}"></label>
   <label class="wide">Image placée à côté de ce fichier (facultatif)<input name="img" maxlength="80" value="${l.img}" placeholder="logo.png"></label>
   <div class="row wide"><button class="btn">Enregistrer</button><button type="button" class="btn alt" data-a="closeCourse">Annuler</button>${l.id ? h`<button type="button" class="btn danger" data-a="delLink" data-id="${l.id}">Supprimer</button>` : ""}</div></form>`);
 },
 delLink: async id => { if (!confirm("Supprimer ce lien ?")) return; db.links = db.links.filter(x => x.id !== id); dlg.close(); await redraw(); },
 newOp: id => openOp({type:id}),
 editOp: id => openOp(db.money.ops.find(o => o.id === id)),
 delOp: async id => {
  const o = db.money.ops.find(x => x.id === id), next = db.money.ops.filter(x => x !== o);
  if (breaks(next, [o.personId].filter(Boolean))) return notify("Supprime d'abord les remboursements liés à ce crédit.");
  db.money.ops = next; db.money.deleted.push(o); await redraw(); notify("Placée dans la corbeille.");
 },
 undoOp: async id => {
  const o = db.money.deleted.find(x => x.id === id), next = db.money.ops.concat(o);
  if (breaks(next, [o.personId].filter(Boolean))) return notify("Récupère d'abord le crédit lié.");
  db.money.ops = next; db.money.deleted = db.money.deleted.filter(x => x !== o); await redraw();
 },
 settle: (id, el) => { const b = balance(id), t = el.dataset.type; openOp({type:t, personId:id, amount:t === "repayIn" ? b.owesMe : b.iOwe}); },
 editPerson: id => {
  const p = person(id) || {};
  open(h`<h3>Personne</h3><form class="fields" id="personForm"><input type="hidden" name="id" value="${p.id || ""}">
   <label>Nom<input name="name" required maxlength="200" value="${p.name}"></label><label>Téléphone<input name="phone" type="tel" maxlength="40" value="${p.phone}"></label><label class="wide">Informations<input name="note" maxlength="2000" value="${p.note}"></label>
   <div class="row wide"><button class="btn">Enregistrer</button><button type="button" class="btn alt" data-a="closeCourse">Annuler</button></div></form>`);
 },
 delPerson: async id => { if (!confirm("Supprimer cette personne ?")) return; db.money.people = db.money.people.filter(p => p.id !== id); await redraw(); },
 eye: async () => { db.money.hide = !db.money.hide; await redraw(); },
 moneyGoal: () => open(h`<h3>Mon objectif</h3><form class="fields" id="moneyGoalForm"><label>Nom<input name="name" required maxlength="40" value="${db.money.goalName}"></label><label>Montant (€)<input name="goal" type="number" min="1" required value="${db.money.goal}"></label><div class="row wide"><button class="btn">Enregistrer</button><button type="button" class="btn alt" data-a="closeCourse">Annuler</button></div></form>`),
 csv: () => {
  const cell = v => { v = String(v ?? ""); if (/^[=+\-@\t\r]/.test(v)) v = "'" + v; return '"' + v.replace(/"/g,'""') + '"'; };
  const lines = [["Date","Opération","Personne","Description","Montant"].map(cell), ...db.money.ops.map(o => [...[o.date, TYPES[o.type][0], personName(o), o.description].map(cell), (TYPES[o.type][2]*o.amount).toFixed(2).replace(".",",")])];
  if (confirm("Le fichier CSV n'est PAS chiffré. Continuer ?")) download("argent-" + today() + ".csv", new Blob(["\ufeff" + lines.map(l => l.join(";")).join("\r\n")], {type:"text/csv"}));
 },
 argentLocal: async () => {
  let old = null, prefs = {};
  try { old = JSON.parse(localStorage.getItem("ARGENT_3D_DATABASE_V2")); prefs = JSON.parse(localStorage.getItem("ARGENT_3D_PREFS_V3") || "{}"); } catch {}
  if (!old) return notify("Aucune ancienne donnée ici : utilise ton fichier de sauvegarde.");
  if (await importArgent({data:old, prefs}) && confirm("Effacer l'ancienne copie NON chiffrée de ce navigateur ?"))
   ["ARGENT_3D_DATABASE_V2","ARGENT_3D_PIN_V2","ARGENT_3D_PREFS_V3"].forEach(k => localStorage.removeItem(k));
 }
});

Object.assign(FORMS, {
 async taskForm(v){ db.tasks.push({...v, id:uid(), done:false}); await redraw(); },
 async rdvForm(v){ db.rdv.push({...v, id:uid(), done:false}); await redraw(); },
 async checkForm(v){ db.checks.push({...v, id:uid(), status:"À valider", date:""}); await redraw(); },
 async linkForm(v){
  const url = safeUrl(v.url);
  if (!url) return notify("L'adresse doit commencer par https://");
  if (v.img && !safeImg(v.img)) return notify("Nom d'image invalide.");
  const l = {...v, id:v.id || uid(), url}, i = db.links.findIndex(x => x.id === l.id);
  i >= 0 ? db.links[i] = l : db.links.push(l); dlg.close(); await redraw();
 },
 async opForm(v){
  const m = db.money, old = m.ops.find(o => o.id === v.id), amount = cents(Number(v.amount)), name = v.newName.trim();
  if (!(amount > 0)) return notify("Montant invalide.");
  let personId = v.personId, added = null;
  if (name) { const same = m.people.find(p => p.name.toLowerCase() === name.toLowerCase()); if (same) personId = same.id; else { added = {id:uid(), name, phone:"", note:""}; personId = added.id; } }
  if (!personId && NEEDS_PERSON.includes(v.type)) return notify("Choisis ou crée une personne.");
  const op = {id:old?.id || uid(), type:v.type, amount, date:v.date, personId, description:v.description.trim(), created:old?.created || Date.now()};
  const next = m.ops.filter(o => o !== old).concat(op);
  if (breaks(next, [...new Set([old?.personId, personId].filter(Boolean))])) return notify("Impossible : le remboursement dépasserait le crédit restant.");
  if (added) m.people.push(added);
  m.ops = next; dlg.close(); await redraw(); notify("Opération enregistrée.");
 },
 async personForm(v){
  const p = person(v.id);
  p ? Object.assign(p, v, {id:p.id}) : db.money.people.push({...v, id:uid()});
  dlg.close(); await redraw();
 },
 async moneyGoalForm(v){ db.money.goalName = v.name.trim() || "Mon objectif"; db.money.goal = Number(v.goal); dlg.close(); await redraw(); }
});

document.addEventListener("input", e => {
 if (key && e.target.id === "moneySearch") { view.q = e.target.value; $("#history").innerHTML = historyRows().s; }
});
document.addEventListener("change", e => {
 const t = e.target;
 if (!key) return;
 if (t.id === "typeFilter") { view.status = t.value; $("#history").innerHTML = historyRows().s; }
 if (t.id === "monthFilter") { view.month = t.value; $("#history").innerHTML = historyRows().s; }
 if (t.id === "argentFile" && t.files[0]) t.files[0].text().then(s => importArgent(JSON.parse(s))).catch(fail).finally(() => t.value = "");
});
/* Image absente : on garde l'emoji */
document.addEventListener("error", e => { if (e.target.matches?.(".ico img")) e.target.remove(); }, true);

/* ================= Inclinaison 3D à la souris ================= */
if (matchMedia("(pointer:fine) and (prefers-reduced-motion:no-preference)").matches) {
 let tilted, last, frame = 0;
 function apply(){
  frame = 0;
  const el = last.target.closest?.(".tilt");
  if (tilted && tilted !== el) tilted.style.transform = "";
  tilted = el;
  if (!el) return;
  const r = el.getBoundingClientRect(), x = (last.clientX - r.left) / r.width - .5, y = (last.clientY - r.top) / r.height - .5;
  const force = el.classList.contains("pool") ? 6 : 14;
  el.style.transform = `perspective(700px) rotateX(${-y*force}deg) rotateY(${x*force}deg) translateY(-4px)`;
 }
 document.addEventListener("pointermove", e => { last = e; frame ||= requestAnimationFrame(apply); }, {passive:true});
}
document.addEventListener("visibilitychange", () => document.body.classList.toggle("paused", document.hidden));

/* ================= Démarrage ================= */
(async () => {
 let theme = matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
 try { theme = localStorage.getItem("bpjeps-theme") || theme; } catch {}
 document.documentElement.dataset.theme = theme;
 try {
  if (!crypto.subtle) throw new Error("Ouvre le fichier directement ou en https : le chiffrement est indisponible ici.");
  idb = await openDB(); await showLock();
 } catch (ex) { $("#lockError").textContent = ex.message; $("#lockBtn").disabled = true; }
})();
</script>
</body>
</html>
