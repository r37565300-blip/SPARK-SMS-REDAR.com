
<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#090d1c">
<title>SPARK SMS READER</title>
<style>
:root{--bg:#080d1b;--panel:#111a2e;--panel2:#17223a;--line:#263553;--text:#f4f7ff;--muted:#98a8c7;--gold:#ffc857;--green:#25d695;--red:#ff647c;--blue:#5da9ff}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% 0,#1c2450 0,transparent 36%),var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Noto Sans Bengali",sans-serif}
.wrap{max-width:760px;margin:auto;padding:18px 14px 40px}.top{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:18px}
.brand{display:flex;align-items:center;gap:11px}.logo{width:48px;height:48px;border-radius:15px;background:linear-gradient(145deg,#ffdf7e,#e99b23);display:grid;place-items:center;color:#10172a;font-size:25px;font-weight:900;box-shadow:0 7px 24px #ffbd4540}
h1{font-size:19px;line-height:1.2;margin:0;letter-spacing:.4px}.sub{font-size:12px;color:var(--muted);margin-top:4px}.pill{font-size:11px;padding:7px 10px;border:1px solid #315c50;border-radius:30px;color:#7ef0bd;background:#12362d}
.hero{padding:18px;border:1px solid #3b4160;border-radius:22px;background:linear-gradient(120deg,#1b2445,#141b32 65%,#28213c);margin-bottom:14px}
.hero small{color:#b9c6e3}.hero h2{margin:7px 0;font-size:22px}.hero p{margin:0;color:#b4c1dc;font-size:13px;line-height:1.6}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin:13px 0}.stat,.card{background:linear-gradient(160deg,var(--panel2),var(--panel));border:1px solid var(--line);border-radius:17px;padding:14px}.stat span{font-size:11px;color:var(--muted)}.stat b{display:block;font-size:23px;margin-top:4px}
.card{margin-top:13px}.cardhead{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}.card h3{font-size:15px;margin:0}.hint{font-size:11px;color:var(--muted)}
.providers{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}.provider{padding:12px 7px;border-radius:15px;background:#0d1527;border:1px solid var(--line);text-align:center}.provider strong{display:block;font-size:13px;margin:6px 0}.provider small{font-size:10px;color:var(--muted)}.dot{display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--green);margin-right:5px}
button{border:0;border-radius:12px;padding:12px 14px;font-weight:700;font-size:13px;cursor:pointer;color:#08101d;background:linear-gradient(100deg,#ffdc7a,#f3a52e)}button.secondary{background:#202e4a;color:#e8efff;border:1px solid #344767}button.danger{background:#492332;color:#ffb2bf;border:1px solid #743447}.actions{display:flex;gap:8px;flex-wrap:wrap}
.row{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:10px 0;border-bottom:1px solid #25324c}.row:last-child{border:0}.row label{font-size:13px}.row small{display:block;color:var(--muted);font-size:11px;margin-top:3px}
.switch{position:relative;width:44px;height:25px;flex:none}.switch input{display:none}.slider{position:absolute;inset:0;background:#34415b;border-radius:30px;transition:.2s}.slider:before{content:"";position:absolute;width:19px;height:19px;left:3px;top:3px;background:white;border-radius:50%;transition:.2s}.switch input:checked+.slider{background:#159d72}.switch input:checked+.slider:before{transform:translateX(19px)}
input[type=text],input[type=password],textarea{width:100%;background:#0a1222;border:1px solid #30415f;border-radius:11px;color:#fff;padding:12px;font:inherit;font-size:13px;outline:none}textarea{min-height:85px;resize:vertical}.field{margin:10px 0}.field label{display:block;color:#b8c6e1;font-size:12px;margin-bottom:6px}
.log{font-size:12px;color:#bdcbe5;line-height:1.6;max-height:190px;overflow:auto}.log p{margin:5px 0;padding:8px 10px;background:#0b1425;border-radius:9px}.warn{color:#ffd27b}.good{color:#75e7b5}.bad{color:#ff8798}
.foot{text-align:center;color:#7283a4;font-size:11px;margin-top:18px;line-height:1.7}
@media(max-width:420px){.stats{gap:6px}.stat{padding:11px}.stat b{font-size:20px}.hero h2{font-size:19px}.top{align-items:flex-start}}
</style></head>
<body><main class="wrap">
<header class="top"><div class="brand"><div class="logo">S</div><div><h1>SPARK SMS READER</h1><div class="sub">SPARK GAME SHOP · ব্যক্তিগত পেমেন্ট মনিটর</div></div></div><div class="pill">● PRIVATE</div></header>
<section class="hero"><small>PAYMENT SMS MONITOR</small><h2>পেমেন্ট যাচাইয়ের কেন্দ্র</h2><p>শুধু বিকাশ, নগদ ও রকেটের পেমেন্ট SMS শনাক্ত করার জন্য তৈরি। এই HTML স্ক্রিনটি এখন ডেমো মোডে; বাস্তব SMS পড়তে Android APK-তে অনুমতিসহ Native SMS Bridge লাগবে।</p></section>
<section class="stats"><div class="stat"><span>আজ শনাক্ত</span><b id="todayCount">০</b></div><div class="stat"><span>যাচাই অপেক্ষায়</span><b id="pendingCount">০</b></div><div class="stat"><span>ডুপ্লিকেট আটকানো</span><b id="duplicateCount">০</b></div></section>
<section class="card"><div class="cardhead"><h3>পেমেন্ট সার্ভিস</h3><span class="hint">শুধু এই ৩টি</span></div><div class="providers">
<div class="provider"><span style="font-size:22px">💗</span><strong>bKash</strong><small><i class="dot"></i>ফিল্টার চালু</small></div>
<div class="provider"><span style="font-size:22px">🟠</span><strong>Nagad</strong><small><i class="dot"></i>ফিল্টার চালু</small></div>
<div class="provider"><span style="font-size:22px">🔵</span><strong>Rocket</strong><small><i class="dot"></i>ফিল্টার চালু</small></div></div>
<div class="row"><div><label>SMS Bridge সংযোগ</label><small id="bridgeStatus">Android Bridge পাওয়া যায়নি</small></div><span class="hint" id="bridgeBadge">OFFLINE</span></div>
<div class="row"><div><label>স্বয়ংক্রিয় পর্যবেক্ষণ</label><small>APK Bridge যুক্ত হলে কাজ করবে</small></div><label class="switch"><input id="monitorToggle" type="checkbox"><span class="slider"></span></label></div>
<div class="actions"><button class="secondary" onclick="checkBridge()">Bridge পরীক্ষা</button><button onclick="demoSMS()">ডেমো SMS পরীক্ষা</button></div></section>
<section class="card"><div class="cardhead"><h3>Firebase সংযোগ</h3><span class="hint">কনফিগ যোগ করা হয়েছে · সার্ভার সংযোগ বাকি</span></div>
<div class="field"><label>Firebase Project ID</label><input id="projectId" type="text"></div>
<div class="field"><label>Firebase Auth Domain</label><input id="authDomain" type="text"></div>
<div class="field"><label>Firebase Web API Key</label><input id="apiKey" type="password"></div>
<div class="field"><label>Realtime Database URL</label><input id="databaseURL" type="text"></div>
<div class="field"><label>Storage Bucket</label><input id="storageBucket" type="text"></div>
<div class="field"><label>Messaging Sender ID</label><input id="messagingSenderId" type="text"></div>
<div class="field"><label>Firebase App ID</label><input id="appId" type="text"></div>
<div class="field"><label>Measurement ID</label><input id="measurementId" type="text"></div>
<div class="actions"><button class="secondary" onclick="saveConfig()">সেটিংস সংরক্ষণ</button><button class="secondary" onclick="clearConfig()">মুছুন</button></div>
<p class="hint warn">কনফিগটি বসানো হয়েছে, কিন্তু Firebase-এ এখনো কোনো অর্ডার যাচাই/আপডেট হচ্ছে না। বাস্তব SMS পড়তে Native Android Bridge এবং Transaction ID নিরাপদে যাচাই করতে Cloud Functions/বিশ্বস্ত সার্ভার লাগবে। Service Account Private Key কখনো এখানে দেবেন না।</p></section>
<section class="card"><div class="cardhead"><h3>SMS পরীক্ষা (ডেমো)</h3><span class="hint">বাস্তব SMS নয়</span></div>
<div class="field"><label>SMS-এর নমুনা লিখুন</label><textarea id="smsText" placeholder="উদাহরণ: bKash payment received Tk 100.00 TxnID ABC123..."></textarea></div>
<div class="actions"><button onclick="parseSMS()">SMS বিশ্লেষণ</button></div><div id="parseResult" class="hint" style="margin-top:12px">এখানে পরীক্ষার ফলাফল দেখা যাবে।</div></section>
<section class="card"><div class="cardhead"><h3>সাম্প্রতিক কার্যক্রম</h3><span class="hint">এই ডিভাইসের ডেমো লগ</span></div><div class="log" id="activity"><p>সিস্টেম প্রস্তুত। বাস্তব SMS Bridge এখনো যুক্ত হয়নি।</p></div></section>
<div class="foot">SPARK GAME SHOP · SPARK SMS READER<br>SMS permission শুধু অনুমোদিত পেমেন্ট SMS ফিল্টার করার জন্য ব্যবহার হবে।</div>
</main>
<script>
const $=id=>document.getElementById(id);let counts={today:0,pending:0,duplicate:0};const seen=new Set();
function log(s,cls=""){const p=document.createElement("p");p.className=cls;p.textContent=new Date().toLocaleTimeString()+" · "+s;$("activity").prepend(p)}
function render(){ $("todayCount").textContent=counts.today.toLocaleString("bn-BD");$("pendingCount").textContent=counts.pending.toLocaleString("bn-BD");$("duplicateCount").textContent=counts.duplicate.toLocaleString("bn-BD")}
function checkBridge(){const ok=!!(window.AndroidSmsBridge&&typeof window.AndroidSmsBridge.getStatus==="function");$("bridgeStatus").textContent=ok?"Android Bridge পাওয়া গেছে":"Android Bridge পাওয়া যায়নি";$("bridgeBadge").textContent=ok?"CONNECTED":"OFFLINE";$("bridgeBadge").style.color=ok?"#75e7b5":"#ff8798";log(ok?"Native SMS Bridge পাওয়া গেছে":"Native SMS Bridge নেই; HTML একা SMS পড়তে পারে না",ok?"good":"warn")}
function demoSMS(){ $("smsText").value="bKash Payment received Tk 100.00. TrxID DEMO8X29ABC. From 01XXXXXXXXX";parseSMS()}
function parseSMS(){const s=$("smsText").value.trim();if(!s){$("parseResult").textContent="আগে SMS নমুনা লিখুন।";return}
const low=s.toLowerCase();let provider=low.includes("bkash")?"bKash":low.includes("nagad")?"Nagad":(low.includes("rocket")||low.includes("dbbl"))?"Rocket":null;
const txn=(s.match(/(?:trx\s?id|transaction\s?id|txn\s?id)\s*[:#\-]?\s*([A-Z0-9]{6,})/i)||[])[1];
const amount=(s.match(/(?:tk|৳|bdt)\s*([0-9,]+(?:\.[0-9]{1,2})?)/i)||[])[1];
if(!provider||!txn||!amount){$("parseResult").innerHTML='<span class="bad">শনাক্ত করা যায়নি। সার্ভিস, Transaction ID ও Amount মিলিয়ে দেখুন।</span>';log("ডেমো SMS শনাক্ত হয়নি","bad");return}
if(seen.has(txn)){counts.duplicate++;render();$("parseResult").innerHTML='<span class="bad">ডুপ্লিকেট Transaction ID — প্রত্যাখ্যান করা হয়েছে: '+txn+'</span>';log("ডুপ্লিকেট Txn ID আটকানো: "+txn,"bad");return}
seen.add(txn);counts.today++;counts.pending++;render();$("parseResult").innerHTML='<span class="good">ডেমোতে শনাক্ত হয়েছে</span><br>সার্ভিস: '+provider+'<br>পরিমাণ: ৳'+amount+'<br>Transaction ID: '+txn+'<br><span class="warn">এটি শুধু লোকাল ডেমো; Firebase/ব্যাংক যাচাই হয়নি এবং অর্ডার কনফার্ম হয়নি।</span>';log("ডেমো পেমেন্ট শনাক্ত: "+provider+" · ৳"+amount+" · "+txn,"good")}
const defaultFirebaseConfig={projectId:"spark-game-shup",authDomain:"spark-game-shup.firebaseapp.com",apiKey:"AIzaSyAYohjio57fdLgcyBFHYor1NmGUKu2wmZc",databaseURL:"https://spark-game-shup-default-rtdb.firebaseio.com",storageBucket:"spark-game-shup.firebasestorage.app",messagingSenderId:"805546610087",appId:"1:805546610087:web:f411f2ee230294536ffa82",measurementId:"G-3LX3T2DBZE"};
const configFields=["projectId","authDomain","apiKey","databaseURL","storageBucket","messagingSenderId","appId","measurementId"];
function saveConfig(){const c={};configFields.forEach(k=>c[k]=$(k).value.trim());localStorage.setItem("sparkSmsReaderConfig",JSON.stringify(c));log("Firebase কনফিগারেশন এই ডিভাইসে সংরক্ষিত হয়েছে; সার্ভার সংযোগ এখনো চালু হয়নি","good")}
function clearConfig(){localStorage.removeItem("sparkSmsReaderConfig");configFields.forEach(k=>$(k).value="");log("লোকাল Firebase config মুছে ফেলা হয়েছে")}
try{const saved=JSON.parse(localStorage.getItem("sparkSmsReaderConfig")||"null");const c=saved||defaultFirebaseConfig;configFields.forEach(k=>$(k).value=c[k]||"")}catch(e){configFields.forEach(k=>$(k).value=defaultFirebaseConfig[k]||"")}
$("monitorToggle").addEventListener("change",e=>{if(e.target.checked){e.target.checked=false;alert("বাস্তব SMS monitoring চালু করতে Android APK ও SMS permission প্রয়োজন।");log("HTML থেকে SMS monitoring চালু করা যায়নি","warn")}});
render();checkBridge();
</script></body></html>
