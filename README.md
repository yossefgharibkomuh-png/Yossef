<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>الأستاذ غريب حسن قميح</title>
<meta name="description" content="مرشد سياحي — رافال للسياحة والحج والعمرة">
<meta property="og:title" content="الأستاذ غريب حسن قميح">
<meta property="og:description" content="مرشد سياحي — رافال للسياحة والحج والعمرة">
<meta property="og:image" content="photo.jpg">
<meta name="theme-color" id="tc" content="#0b0b0c">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<style>
:root{--bg:#0b0b0c;--card:#151517;--bd:rgba(255,255,255,.09);--tx:#f5f5f6;--mu:#9a9aa3;--ac:#d4af37;--on:#0b0b0c}
html[data-mode=light]{--bg:#f3f3f1;--card:#ffffff;--bd:rgba(0,0,0,.08);--tx:#161618;--mu:#6b6b73;--ac:#a8841a;--on:#ffffff}
html{font-size:16px}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{font-family:Cairo,system-ui,sans-serif;background:var(--bg);color:var(--tx);min-height:100vh;display:flex;justify-content:center;padding:18px 16px 40px;transition:background .3s,color .3s}
body::before{content:"";position:fixed;inset:0;z-index:-1;background:radial-gradient(600px 380px at 50% -10%,color-mix(in srgb,var(--ac) 14%,transparent),transparent)}
.wrap{width:100%;max-width:440px}
.top{display:flex;gap:8px;margin-bottom:14px}
.top .sp{flex:1}
.ib{height:40px;padding:0 14px;border-radius:99px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font:600 .82rem Cairo;display:inline-flex;align-items:center;gap:7px;cursor:pointer;transition:.2s}
.ib:hover{border-color:var(--ac)}
.card{background:var(--card);border:1px solid var(--bd);border-radius:28px;overflow:hidden;box-shadow:0 30px 70px -40px rgba(0,0,0,.6)}
.cover{height:110px;background:linear-gradient(135deg,color-mix(in srgb,var(--ac) 55%,var(--card)),color-mix(in srgb,var(--ac) 8%,var(--card)))}
.body{padding:0 20px 26px;text-align:center}
.av{width:132px;height:132px;margin:-66px auto 14px;border-radius:50%;border:5px solid var(--card);background:var(--bg);overflow:hidden;display:grid;place-items:center;box-shadow:0 12px 30px -12px rgba(0,0,0,.5)}
.av img{width:100%;height:100%;object-fit:cover}
.av span{font-size:46px;font-weight:800;color:var(--ac)}
h1{font-size:1.55rem;font-weight:800;line-height:1.45}
.role{color:var(--ac);font-weight:700;font-size:.92rem;margin-top:2px}
.stats{display:flex;justify-content:center;gap:0;margin:20px 0 4px;border:1px solid var(--bd);border-radius:18px;overflow:hidden}
.stats div{flex:1;padding:12px 6px}
.stats div+div{border-inline-start:1px solid var(--bd)}
.stats b{display:block;font-size:1.3rem;font-weight:800;line-height:1.4}
.stats span{font-size:.76rem;color:var(--mu);font-weight:600}
.about{color:var(--mu);font-size:.9rem;line-height:2;margin:18px 0 6px}
.tags{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:14px 0 6px}
.tag{display:inline-flex;align-items:center;gap:7px;padding:7px 14px;border-radius:99px;background:color-mix(in srgb,var(--ac) 10%,transparent);border:1px solid color-mix(in srgb,var(--ac) 28%,transparent);font-size:.78rem;font-weight:600}
.tag i{color:var(--ac)}
.btns{display:grid;gap:10px;margin-top:22px}
.btn{display:flex;align-items:center;gap:14px;padding:12px 16px;border-radius:16px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);text-decoration:none;font:700 .95rem Cairo;transition:.2s;cursor:pointer;width:100%;text-align:start}
.btn:hover{transform:translateY(-2px);border-color:var(--c,var(--ac))}
.btn .ic{width:42px;height:42px;border-radius:12px;display:grid;place-items:center;font-size:18px;color:#fff;background:var(--c,var(--ac));flex:none}
.btn small{display:block;color:var(--mu);font-weight:500;font-size:.76rem;direction:ltr;text-align:start}
.btn .ar{margin-inline-start:auto;color:var(--mu);font-size:13px}
.btn.main{background:var(--ac);color:var(--on);border-color:transparent;justify-content:center}
.btn.main:hover{filter:brightness(1.08)}
footer{text-align:center;color:var(--mu);font-size:.78rem;margin-top:18px}
.toast{position:fixed;bottom:24px;left:50%;transform:translate(-50%,90px);background:var(--ac);color:var(--on);padding:10px 22px;border-radius:99px;font-weight:700;font-size:.88rem;transition:.35s}
.toast.show{transform:translate(-50%,0)}
.in{animation:in .6s cubic-bezier(.2,.7,.2,1) both}
@keyframes in{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
@media(prefers-reduced-motion:reduce){.in{animation:none}}
</style>
</head>
<body>
<div class="wrap">
  <div class="top">
    <button class="ib" id="mode"></button>
    <button class="ib" id="lang"></button>
  </div>
  <main class="card in">
    <div class="cover"></div>
    <div class="body">
      <div class="av" id="av"></div>
      <h1 id="name"></h1>
      <div class="role" id="role"></div>
      <div class="stats">
        <div><b id="fol"></b><span id="folL"></span></div>
        <div><b id="fri"></b><span id="friL"></span></div>
      </div>
      <p class="about" id="about"></p>
      <div class="tags" id="tags"></div>
      <div class="btns" id="btns"></div>
    </div>
  </main>
  <footer id="foot"></footer>
</div>
<div class="toast" id="toast"></div>

<script>
/* ===== عدّل هنا فقط ===== */
const D = {
  photo: "photo.jpg",          // اسم ملف الصورة (جنب index.html)
  followers: 50000,                // عدد المتابعين
  friends: 4991,                  // عدد الأصدقاء
  facebook: "https://www.facebook.com/share/1A5eNUdNEB/?mibextid=wwXIfr",
  whatsapp: "01155155161",
  phone: "01017172656",
  ar: {
    name: "الأستاذ غريب حسن قميح",
    role: "مرشد سياحي | رافال للسياحة والحج والعمرة",
    about: "مدير مدرسة فردوس المسيري سابقاً، ومعلم أول لغة عربية، وصاحب شركة رافال للسياحة والحج والعمرة، ومرشد سياحي.",
    tags: [["fa-school", "مدير مدرسة سابقاً"], ["fa-book", "معلم أول لغة عربية"], ["fa-kaaba", "الحج والعمرة"], ["fa-map", "مرشد سياحي"]],
    fol: "متابع", fri: "صديق", fb: "فيسبوك", wa: "واتساب", call: "اتصال", save: "حفظ جهة الاتصال",
    dark: "داكن", light: "فاتح", other: "English", saved: "تم تنزيل جهة الاتصال", foot: "جميع الحقوق محفوظة"
  },
  en: {
    name: "Mr. Gharib Hassan Komuh",
    role: "Tour Guide | Rafal Tourism, Hajj & Umrah",
    about: "Former principal of Ferdous El-Mesiry School, senior Arabic language teacher, owner of Rafal Tourism, Hajj & Umrah company, and tour guide.",
    tags: [["fa-school", "Former school principal"], ["fa-book", "Senior Arabic teacher"], ["fa-kaaba", "Hajj & Umrah"], ["fa-map", "Tour guide"]],
    fol: "Followers", fri: "Friends", fb: "Facebook", wa: "WhatsApp", call: "Call", save: "Save contact",
    dark: "Dark", light: "Light", other: "العربية", saved: "Contact downloaded", foot: "All rights reserved"
  }
};
/* ======================== */

const $ = id => document.getElementById(id);
const esc = s => String(s).replace(/[&<>"']/g, m => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[m]));
const intl = n => { const d = String(n).replace(/\D/g, ""); return d.startsWith("0") ? "20" + d.slice(1) : d; };
let L = "ar", M = "dark";
try { L = localStorage.getItem("g_lang") || "ar"; M = localStorage.getItem("g_mode") || "dark"; } catch (e) {}
const keep = (k, v) => { try { localStorage.setItem(k, v); } catch (e) {} };
function toast(m) { const t = $("toast"); t.textContent = m; t.classList.add("show"); setTimeout(() => t.classList.remove("show"), 2200); }

function render() {
  const T = D[L], ar = L === "ar";
  document.documentElement.lang = L; document.documentElement.dir = ar ? "rtl" : "ltr";
  document.documentElement.dataset.mode = M;
  $("tc").content = M === "dark" ? "#0b0b0c" : "#f3f3f1";
  document.title = T.name;
  $("mode").innerHTML = `<i class="fa-solid ${M === "dark" ? "fa-moon" : "fa-sun"}"></i> ${M === "dark" ? T.dark : T.light}`;
  $("lang").innerHTML = `<i class="fa-solid fa-globe"></i> ${T.other}`;
  const ini = esc(T.name.replace(/^(الأستاذ|Mr\.)\s*/, "").charAt(0));
  $("av").innerHTML = `<img src="${esc(D.photo)}" alt="${esc(T.name)}">`;
  $("av").firstChild.onerror = () => { $("av").innerHTML = `<span>${ini}</span>`; };
  $("name").textContent = T.name; $("role").textContent = T.role; $("about").textContent = T.about;
  const f = v => Number(v).toLocaleString(ar ? "ar-EG" : "en-US");
  $("fol").textContent = f(D.followers); $("folL").textContent = T.fol;
  $("fri").textContent = f(D.friends); $("friL").textContent = T.fri;
  $("tags").innerHTML = T.tags.map(t => `<span class="tag"><i class="fa-solid ${t[0]}"></i>${esc(t[1])}</span>`).join("");
  $("btns").innerHTML =
    `<a class="btn" style="--c:#1877F2" href="${esc(D.facebook)}" target="_blank" rel="noopener"><span class="ic"><i class="fa-brands fa-facebook-f"></i></span><span>${T.fb}</span><i class="fa-solid fa-arrow-up-right-from-square ar"></i></a>` +
    `<a class="btn" style="--c:#25D366" href="https://wa.me/${intl(D.whatsapp)}" target="_blank" rel="noopener"><span class="ic"><i class="fa-brands fa-whatsapp"></i></span><span>${T.wa}<small>${esc(D.whatsapp)}</small></span><i class="fa-solid fa-arrow-up-right-from-square ar"></i></a>` +
    `<a class="btn" style="--c:#ef4444" href="tel:+${intl(D.phone)}"><span class="ic"><i class="fa-solid fa-phone"></i></span><span>${T.call}<small>${esc(D.phone)}</small></span><i class="fa-solid fa-phone-volume ar"></i></a>` +
    `<button class="btn main" id="vc"><i class="fa-solid fa-address-card"></i> ${T.save}</button>`;
  $("vc").onclick = vcard;
  $("foot").textContent = `© ${new Date().getFullYear()} ${T.name} — ${T.foot}`;
}

function vcard() {
  const T = D[L], e2 = v => String(v).replace(/\\/g, "\\\\").replace(/\r?\n/g, "\\n").replace(/;/g, "\\;").replace(/,/g, "\\,");
  const v = ["BEGIN:VCARD", "VERSION:3.0", "N:;" + e2(T.name) + ";;;", "FN:" + e2(T.name), "TITLE:" + e2(T.role),
    "TEL;TYPE=CELL,VOICE:+" + intl(D.phone), "TEL;TYPE=CELL:+" + intl(D.whatsapp), "URL:" + D.facebook, "NOTE:" + e2(T.about), "END:VCARD"].join("\r\n") + "\r\n";
  const ua = navigator.userAgent || "", ios = /iPad|iPhone|iPod/.test(ua) || (/Macintosh/.test(ua) && navigator.maxTouchPoints > 1);
  const inApp = /FBAN|FBAV|Instagram|WhatsApp|TikTok|Snapchat|Telegram|; wv\)/i.test(ua);
  const url = URL.createObjectURL(new Blob([v], { type: "text/vcard;charset=utf-8" }));
  if (inApp) location.href = "data:text/vcard;charset=utf-8," + encodeURIComponent(v);
  else if (ios) location.href = url;
  else { const a = document.createElement("a"); a.href = url; a.download = "contact.vcf"; document.body.appendChild(a); a.click(); a.remove(); toast(T.saved); }
  setTimeout(() => URL.revokeObjectURL(url), 60000);
}

$("mode").onclick = () => { M = M === "dark" ? "light" : "dark"; keep("g_mode", M); render(); };
$("lang").onclick = () => { L = L === "ar" ? "en" : "ar"; keep("g_lang", L); render(); };
render();
</script>
</body>
</html>
