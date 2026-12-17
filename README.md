
<!DOCTYPE html>
<html lang="ur">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#17120d">
<title>History of Rai Ahmad Khan Kharal</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#17120d;color:#f7edda;font-family:Arial,sans-serif;line-height:1.8}
header{text-align:center;padding:32px 16px;background:linear-gradient(135deg,#100e0b,#42201a,#100e0b);border-bottom:3px solid #c9a34e}
h1{color:#e5c16d;font-size:27px;line-height:1.4}
.subtitle{color:#f3dfb4}
nav{display:flex;flex-wrap:wrap;justify-content:center;background:#791d1b;position:sticky;top:0;z-index:5}
nav button{background:none;border:0;color:white;padding:12px 14px;font-size:14px;cursor:pointer}
nav button:hover{background:#a42a25}
main{max-width:850px;margin:auto;padding:16px}
.hero{padding:25px 15px;text-align:center;border:1px solid #b48a39;border-radius:14px;background:linear-gradient(145deg,#302018,#17120d)}
.hero h2{color:#e7c36f;font-size:25px}
.gold{color:#e5c16d}
.card{background:#282019;border:1px solid #71532b;border-radius:13px;padding:18px;margin:16px 0}
.card h2,.card h3{color:#e5c16d}
p{font-size:16px}
select,input{width:100%;padding:12px;border:1px solid #bd974c;border-radius:8px;background:#282019;color:white;margin:8px 0}
button.action{background:#8c211d;color:white;border:1px solid #d5ae58;padding:11px 18px;border-radius:8px;margin:5px;cursor:pointer}
.timeline{border-left:3px solid #c9a34e;padding-left:18px;margin-left:8px}
footer{text-align:center;background:#0e0c09;color:#d8bb79;padding:22px;margin-top:30px}
small{color:#d8c7a6}
</style>
</head>
<body>

<header>
<h1>History of Rai Ahmad Khan Kharal</h1>
<div class="subtitle">رائے احمد خان کھرل</div>
<p class="gold">A Historical Journey Through Punjab</p>
</header>

<nav>
<button onclick="showPage('home')">Home</button>
<button onclick="showPage('bio')">Biography</button>
<button onclick="showPage('history')">History</button>
<button onclick="showPage('timeline')">Timeline</button>
<button onclick="showPage('gallery')">Gallery</button>
</nav>

<main>
<div class="card">
<label for="language" class="gold">زبان منتخب کریں / Select Language</label>
<select id="language" onchange="showPage(currentPage)">
<option value="ur">اردو</option>
<option value="pa">پنجابی</option>
<option value="en">English</option>
</select>
<input id="search" placeholder="Search this page..." oninput="searchPage()">
</div>

<div id="content"></div>
</main>

<footer>
<div class="gold">History of Rai Ahmad Khan Kharal</div>
<p>پنجاب کی تاریخ کو محفوظ رکھنے کی ایک کوشش</p>
<small>Educational historical project</small>
</footer>

<script>
let currentPage="home";

const data={
home:{
ur:["تاریخ میں خوش آمدید","یہ ایپ رائے احمد خان کھرل کی زندگی، پنجاب کی تاریخ اور برطانوی دور میں مزاحمت کے واقعات کو سمجھنے کے لیے تیار کی گئی ہے۔","تاریخ پڑھیں","اس ایپ کا مقصد تاریخی معلومات کو اردو، پنجابی اور انگریزی میں محفوظ کرنا اور نئی نسل تک پہنچانا ہے۔"],
pa:["تاریخ وچ جی آیاں نوں","ایہ ایپ رائے احمد خان کھرل دی زندگی، پنجاب دی تاریخ تے انگریز راج دے دور دی مزاحمت بارے جانکاری لئی تیار کیتی گئی اے۔","تاریخ پڑھو","ساڈا مقصد تاریخی معلومات نوں تین زباناں وچ محفوظ کرنا اے۔"],
en:["Welcome to History","Explore the life of Rai Ahmad Khan Kharal, the history of Punjab, and accounts of resistance during British rule.","Explore History","This project aims to preserve historical knowledge in Urdu, Punjabi and English."]
},
bio:{
ur:["سوانح حیات","رائے احمد خان کھرل پنجاب کی معروف تاریخی شخصیات میں شمار کیے جاتے ہیں۔ انہیں برطانوی اقتدار کے خلاف مزاحمت کی تاریخ میں ایک اہم مقام حاصل ہے۔ ان کی زندگی کے ابتدائی حالات، تاریخ پیدائش اور بعض خاندانی تفصیلات کے بارے میں تاریخی روایات میں اختلاف پایا جاتا ہے۔ اس لیے غیر مصدقہ معلومات کو حتمی حقیقت کے طور پر پیش نہیں کیا گیا۔","تاریخی اہمیت","ان کا نام پنجاب کی مقامی مزاحمت، آزادی کی جدوجہد اور عوامی یادداشت میں نمایاں طور پر لیا جاتا ہے۔"],
pa:["سوانح حیات","رائے احمد خان کھرل پنجاب دیاں مشہور تاریخی شخصیات وچوں ہن۔ انہاں نوں انگریز راج دے خلاف مزاحمت دی تاریخ وچ اہم مقام حاصل اے۔ انہاں دی پیدائش تے ابتدائی زندگی بارے مختلف روایتاں ملدیاں نیں، ایس لئی غیر مصدقہ گل نوں پکی حقیقت نہیں بنایا گیا۔","تاریخی اہمیت","اوہ پنجاب دی مقامی مزاحمت تے آزادی دی جدوجہد دی یاد وچ اہم ناں نیں۔"],
en:["Biography","Rai Ahmad Khan Kharal is remembered as a notable historical figure of Punjab. He is associated with resistance to British colonial rule. Historical accounts differ on some details of his early life and birth, so uncertain claims should not be treated as established facts.","Historical significance","His name remains important in the history and public memory of local resistance in Punjab."]
},
history:{
ur:["برطانوی دور اور مزاحمت","انیسویں صدی میں پنجاب برطانوی اقتدار کے زیرِ اثر آ گیا۔ اس دور میں مقامی سرداروں، قبائلی گروہوں اور دیہی آبادی کے مختلف حصوں نے نوآبادیاتی انتظام کے خلاف مزاحمت کی۔ رائے احمد خان کھرل کو اسی تاریخی پس منظر میں یاد کیا جاتا ہے۔","تاریخی پس منظر","اس دور کے واقعات کو سمجھنے کے لیے سرکاری ریکارڈ، تحقیقی کتابوں اور مقامی روایات کا باہمی موازنہ ضروری ہے۔"],
pa:["انگریز راج تے مزاحمت","انیسویں صدی وچ پنجاب انگریز راج دے زیرِ اثر آ گیا۔ اس دور وچ مقامی سرداراں تے پنڈاں دے لوکاں نے نوآبادیاتی حکومت دے خلاف مزاحمت کیتی۔ رائے احمد خان کھرل نوں ایس تاریخی پس منظر وچ یاد کیتا جاندا اے۔","تاریخی پس منظر","واقعات دی تصدیق لئی تحقیقی کتاباں تے تاریخی ریکارڈ ویکھنا ضروری اے۔"],
en:["British Rule and Resistance","During the nineteenth century, Punjab came under British rule. Different local leaders and rural communities resisted aspects of colonial administration. Rai Ahmad Khan Kharal is remembered within this wider historical context.","Historical context","Understanding this period requires comparing archival records, scholarly research and local traditions."]
},
timeline:{
ur:["تاریخی ٹائم لائن","انیسویں صدی — پنجاب میں برطانوی اقتدار مضبوط ہوا۔","1857 — برصغیر میں برطانوی حکومت کے خلاف بڑی بغاوت اور مزاحمت کی تحریکیں سامنے آئیں۔","تاریخی تحقیق — رائے احمد خان کھرل سے متعلق واقعات کی تاریخوں اور تفصیلات کو مستند حوالوں سے مزید جانچنا ضروری ہے۔"],
pa:["تاریخی ٹائم لائن","انیسویں صدی — پنجاب وچ انگریز راج مضبوط ہویا۔","1857 — برصغیر وچ انگریز حکومت دے خلاف وڈی بغاوت ہوئی۔","تحقیق — رائے احمد خان کھرل نال متعلق واقعات دیاں تاریخاں مستند حوالیاں نال پرکھنیاں ضروری نیں۔"],
en:["Historical Timeline","Nineteenth century — British authority expanded across Punjab.","1857 — A major uprising against British rule took place across parts of the subcontinent.","Research note — Dates and details specifically associated with Rai Ahmad Khan Kharal should be checked against reliable historical sources."]
},
gallery:{
ur:["تصاویر کی گیلری","اس حصے میں رائے احمد خان کھرل، ان کے دور اور تاریخی پنجاب سے متعلق مستند تصاویر شامل کی جائیں گی۔ فی الحال تصدیق شدہ تصاویر شامل نہیں کی گئیں۔"],
pa:["تصویراں دی گیلری","ایتھے رائے احمد خان کھرل تے تاریخی پنجاب دیاں مستند تصویراں شامل کیتیاں جان گیاں۔"],
en:["Photo Gallery","Verified images related to Rai Ahmad Khan Kharal and historical Punjab will be added here. No unverified portrait is presented as an authentic photograph."]
}
};

function showPage(page){
currentPage=page;
let lang=document.getElementById("language").value;
let d=data[page][lang];
let html="<section class='hero'><h2>"+d[0]+"</h2><p>"+d[1]+"</p></section>";
for(let i=2;i<d.length;i++){
html+="<section class='card'><h3>"+(i===2?(lang==="ur"?"مزید معلومات":lang==="pa"?"ہور معلومات":"More information"):"")+"</h3><p>"+d[i]+"</p></section>";
}
if(page==="timeline"){
html="<section class='card'><h2>"+d[0]+"</h2><div class='timeline'>"+d.slice(1).map(x=>"<p>"+x+"</p>").join("")+"</div></section>";
}
document.getElementById("content").innerHTML=html;
document.getElementById("search").value="";
}
function searchPage(){
let q=document.getElementById("search").value.toLowerCase();
document.querySelectorAll("#content .card,#content .hero").forEach(el=>{
el.style.display=el.innerText.toLowerCase().includes(q)?"":"none";
});
}
showPage("home");
</script>
</body>
</html>
