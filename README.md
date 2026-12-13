
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BOOKA | بوکا</title>
<style>
:root{
 --wine:#A66B7A;
 --olive:#A3A58A;
 --mocha:#D2B69D;
 --cream:#F7F1E8;
 --white:#FFFCF8;
 --ink:#51443C;
 --muted:#8D8178;
 --line:#E9DED2;
}
*{box-sizing:border-box}
body{
 margin:0;background:var(--cream);color:var(--ink);
 font-family:Tahoma,Arial,sans-serif;
 padding-bottom:85px;
}
button,input,textarea{font:inherit}
button{cursor:pointer}
header{
 background:var(--white);padding:16px 5%;
 display:flex;align-items:center;justify-content:space-between;
 border-bottom:1px solid var(--line);position:sticky;top:0;z-index:5;
}
.logo{font-size:27px;font-weight:900;color:var(--wine);letter-spacing:2px}
.tagline{font-size:11px;color:var(--muted);margin-top:4px}
main{max-width:950px;margin:25px auto;padding:0 16px}
.page{display:none}
.page.active{display:block}
h2{font-size:22px;margin:10px 0 18px}
h3{font-size:16px}
p{line-height:1.9}
.muted{color:var(--muted);font-size:13px}
.card{
 background:var(--white);border:1px solid var(--line);
 border-radius:18px;padding:17px;margin-bottom:15px;
}
.btn{
 border:0;border-radius:12px;padding:11px 17px;
 background:var(--wine);color:white;
}
.btn.olive{background:var(--olive);color:#fff}
.btn.light{background:#F1E5DA;color:var(--ink)}
input,textarea{
 width:100%;border:1px solid var(--line);background:#fff;
 border-radius:12px;padding:12px;color:var(--ink);outline:none;
 margin:7px 0;
}
textarea{min-height:90px;resize:vertical}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:13px}
.book{
 background:var(--white);border:1px solid var(--line);
 border-radius:15px;overflow:hidden;
}
.book img{width:100%;height:155px;object-fit:cover;background:#E9DED2}
.book-info{padding:10px}
.book-info strong{font-size:13px}
.book-info p{font-size:11px;color:var(--muted);margin:5px 0}
.pills{display:flex;gap:8px;flex-wrap:wrap;margin:15px 0}
.pill{
 border:1px solid var(--line);border-radius:30px;
 padding:9px 14px;background:var(--white);color:var(--ink);
}
.pill.active{background:var(--wine);color:white}
.bottom-nav{
 position:fixed;bottom:0;left:0;right:0;z-index:10;
 background:var(--white);border-top:1px solid var(--line);
 display:flex;justify-content:space-around;padding:10px 4px;
}
.bottom-nav button{
 border:0;background:transparent;color:var(--muted);
 display:flex;flex-direction:column;align-items:center;gap:4px;
 font-size:11px;
}
.bottom-nav button span{font-size:20px}
.bottom-nav button.active{color:var(--wine);font-weight:bold}
.hero{
 background:linear-gradient(120deg,#F0E2D6,#E9D9CF);
 border-radius:22px;padding:25px;margin-bottom:20px;
}
.hero h2{color:var(--wine);font-size:25px}
.profile-head{display:flex;gap:18px;align-items:center;flex-wrap:wrap}
.avatar{
 width:88px;height:88px;border-radius:50%;
 background:var(--mocha);display:grid;place-items:center;
 font-size:35px;color:white;overflow:hidden;
}
.avatar img{width:100%;height:100%;object-fit:cover}
.stats{display:flex;gap:28px;margin:18px 0}
.stats div{text-align:center;font-size:12px;color:var(--muted)}
.stats strong{display:block;color:var(--wine);font-size:19px}
.post{background:var(--white);border:1px solid var(--line);
 border-radius:18px;padding:16px;margin-bottom:15px}
.post img{width:100%;max-height:350px;object-fit:cover;border-radius:12px;margin-top:10px}
.post-actions{display:flex;gap:17px;margin-top:12px}
.post-actions button{border:0;background:transparent;color:var(--muted)}
.post-actions button.selected{color:var(--wine)}
.post-user{font-weight:bold;font-size:14px}
.post-kind{font-size:11px;color:var(--wine);margin-top:4px}
.empty{text-align:center;padding:35px 10px;color:var(--muted)}
.group-item{display:flex;justify-content:space-between;align-items:center;gap:10px}
.hidden{display:none!important}
@media(max-width:600px){
 main{margin:16px auto}
 .grid{grid-template-columns:repeat(2,1fr);gap:9px}
 .book img{height:135px}
 .stats{gap:17px}
 header{padding:13px 17px}
}
</style>
</head>
<body>

<header>
 <div>
  <div class="logo">BOOKA</div>
  <div class="tagline">دنیای کتاب‌خوان‌ها</div>
 </div>
 <button class="btn light" onclick="showPage('profile')">پروفایل من</button>
</header>

<main>

<!-- خانه -->
<section class="page active" id="home">
 <div class="hero">
  <h2>به دنیای بوکا خوش اومدی! 📚</h2>
  <p>کتاب‌های تازه پیدا کن، کتاب‌هات رو بفروش و با کتاب‌خوان‌های دیگه آشنا شو.</p>
  <button class="btn" onclick="showPage('explore')">کشف دنیای کتاب‌ها</button>
 </div>
 <h2>کتاب‌های پیشنهادی</h2>
 <div class="grid" id="homeBooks"></div>
 <h2 style="margin-top:28px">تازه‌ترین آگهی‌ها</h2>
 <div class="card">
  <p>📖 اینجا می‌تونی کتاب‌هایی رو ببینی که کاربران برای فروش گذاشته‌اند.</p>
  <button class="btn olive" onclick="showPage('search')">مشاهده کتاب‌ها</button>
 </div>
</section>

<!-- جستجو -->
<section class="page" id="search">
 <h2>جستجوی کتاب‌ها 🔍</h2>
 <input id="searchInput" placeholder="نام کتاب یا نویسنده را بنویس..." oninput="searchBooks()">
 <div class="grid" id="searchBooks"></div>
 <div id="noSearch" class="empty hidden">کتابی پیدا نشد.</div>
</section>

<!-- اکسپلور -->
<section class="page" id="explore">
 <h2>اکسپلور بوکا ✨</h2>
 <p class="muted">اینجا دنیای کتاب‌خوان‌ها رو کشف کن.</p>
 <div class="pills">
  <button class="pill active" onclick="filterPosts('all',this)">برای تو</button>
  <button class="pill" onclick="filterPosts('intro',this)">معرفی کتاب</button>
  <button class="pill" onclick="filterPosts('video',this)">ویدئوها</button>
  <button class="pill" onclick="filterPosts('photo',this)">عکس‌ها</button>
 </div>
 <div class="card">
  <h3>چیزی برای اشتراک‌گذاری داری؟</h3>
  <textarea id="postText" placeholder="درباره کتابی که خوندی بنویس..."></textarea>
  <select id="postType" class="pill">
   <option value="intro">معرفی کتاب</option>
   <option value="photo">پست تصویری</option>
   <option value="video">ویدئو (فعلاً فقط لینک)</option>
  </select>
  <input id="postImage" type="file" accept="image/*">
  <input id="postVideo" placeholder="لینک ویدئو (اختیاری)">
  <button class="btn" onclick="addPost()">انتشار پست</button>
 </div>
 <div id="posts"></div>
</section>

<!-- گروه ها -->
<section class="page" id="groups">
 <h2>گروه‌های کتاب‌خوانی 👥</h2>
 <div class="card">
  <h3>ساخت گروه جدید</h3>
  <input id="groupName" placeholder="نام گروه">
  <textarea id="groupDesc" placeholder="درباره گروه بنویس..."></textarea>
  <button class="btn olive" onclick="addGroup()">ساخت گروه</button>
 </div>
 <div id="groupsList"></div>
</section>

<!-- پروفایل -->
<section class="page" id="profile">
 <h2>پروفایل من</h2>
 <div class="card">
  <div class="profile-head">
   <div class="avatar" id="avatar">📚</div>
   <div>
    <h3 id="profileName">کتاب‌خوان بوکا</h3>
    <div class="muted" id="profileUsername">@booka_reader</div>
    <p id="profileBio" class="muted">عاشق داستان‌ها و دنیاهای تازه‌ام.</p>
   </div>
  </div>
  <div class="stats">
   <div><strong id="bookCount">3</strong>کتاب‌ها</div>
   <div><strong>0</strong>دنبال‌کننده</div>
   <div><strong>0</strong>دنبال‌شونده</div>
  </div>
  <button class="btn light" onclick="toggleEdit()">ویرایش پروفایل</button>
  <button class="btn olive" onclick="showPage('search')">جستجوی کتاب</button>
  <div id="editBox" class="hidden" style="margin-top:15px">
   <input id="editName" placeholder="نام">
   <input id="editUsername" placeholder="نام کاربری">
   <textarea id="editBio" placeholder="بیوگرافی"></textarea>
   <input id="editAvatar" type="file" accept="image/*">
   <button class="btn" onclick="saveProfile()">ذخیره تغییرات</button>
  </div>
 </div>
 <div class="pills">
  <button class="pill active" onclick="profileTab('mybooks',this)">معرفی کتاب‌ها</button>
  <button class="pill" onclick="profileTab('myposts',this)">پست‌های من</button>
  <button class="pill" onclick="profileTab('favorites',this)">علاقه‌مندی‌ها</button>
  <button class="pill" onclick="profileTab('bought',this)">خریدها</button>
  <button class="pill" onclick="profileTab('sold',this)">فروخته‌شده</button>
 </div>
 <div id="profileContent"></div>
</section>

</main>

<nav class="bottom-nav">
 <button class="active" onclick="showPage('home',this)"><span>⌂</span>خانه</button>
 <button onclick="showPage('search',this)"><span>⌕</span>جستجو</button>
 <button onclick="showPage('explore',this)"><span>✧</span>اکسپلور</button>
 <button onclick="showPage('groups',this)"><span>♧</span>گروه‌ها</button>
 <button onclick="showPage('profile',this)"><span>♙</span>پروفایل</button>
</nav>

<script>
const demoBooks=[
 {id:1,title:"بلادونا",author:"آدالین گریس",price:"۲۵۰٬۰۰۰ تومان",image:"https://placehold.co/300x420/E9D9CF/76515A?text=Belladonna"},
 {id:2,title:"کاراول",author:"استفانی گاربر",price:"۱۸۰٬۰۰۰ تومان",image:"https://placehold.co/300x420/E4E5D8/68704F?text=Caraval"},
 {id:3,title:"تاج نفرین‌شده",author:"نویسنده کتاب",price:"۲۰۰٬۰۰۰ تومان",image:"https://placehold.co/300x420/E7D7C8/765B49?text=Cursed+Crown"}
];
let posts=JSON.parse(localStorage.getItem("bookaPosts")||"[]");
let groups=JSON.parse(localStorage.getItem("bookaGroups")||"[]");
let favorites=JSON.parse(localStorage.getItem("bookaFavorites")||"[]");
let profile=JSON.parse(localStorage.getItem("bookaProfile")||"{}");
let currentFilter="all";
let currentTab="mybooks";

function showPage(id,btn){
 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
 document.getElementById(id).classList.add("active");
 document.querySelectorAll(".bottom-nav button").forEach(b=>b.classList.remove("active"));
 if(btn)btn.classList.add("active");
 else{
  const index={home:0,search:1,explore:2,groups:3,profile:4}[id];
  document.querySelectorAll(".bottom-nav button")[index].classList.add("active");
 }
 window.scrollTo(0,0);
}

function bookCard(b){
 return `<div class="book">
 <img src="${b.image}" alt="جلد کتاب">
 <div class="book-info"><strong>${escapeHTML(b.title)}</strong>
 <p>${escapeHTML(b.author)}</p><p>${escapeHTML(b.price)}</p></div></div>`;
}
function renderBooks(){
 document.getElementById("homeBooks").innerHTML=demoBooks.map(bookCard).join("");
 searchBooks();
}
function searchBooks(){
 const q=(document.getElementById("searchInput").value||"").trim().toLowerCase();
 const found=demoBooks.filter(b=>(b.title+" "+b.author).toLowerCase().includes(q));
 document.getElementById("searchBooks").innerHTML=found.map(bookCard).join("");
 document.getElementById("noSearch").classList.toggle("hidden",found.length>0);
}

function addPost(){
 const text=document.getElementById("postText").value.trim();
 const type=document.getElementById("postType").value;
 const file=document.getElementById("postImage").files[0];
 const video=document.getElementById("postVideo").value.trim();
 if(!text&&!file&&!video){alert("لطفاً متن یا تصویر یا لینک ویدئو اضافه کن.");return;}
 const save=(image="")=>{
  posts.unshift({id:Date.now(),text,type,image,video,likes:[],saved:false});
  localStorage.setItem("bookaPosts",JSON.stringify(posts));
  document.getElementById("postText").value="";
  document.getElementById("postImage").value="";
  document.getElementById("postVideo").value="";
  renderPosts();renderProfile();
  alert("پست در همین مرورگر ذخیره شد.");
 };
 if(file){
  if(file.size>1500000){alert("حجم تصویر بهتر است کمتر از ۱.۵ مگابایت باشد.");return;}
  const reader=new FileReader();
  reader.onload=()=>save(reader.result);
  reader.readAsDataURL(file);
 }else save("");
}
function filterPosts(type,btn){
 currentFilter=type;
 document.querySelectorAll("#explore .pill").forEach(p=>p.classList.remove("active"));
 btn.classList.add("active");renderPosts();
}
function renderPosts(){
 const list=posts.filter(p=>currentFilter==="all"||p.type===currentFilter);
 document.getElementById("posts").innerHTML=list.length?list.map(p=>`
 <article class="post">
 <div class="post-user">${escapeHTML(profile.name||"کتاب‌خوان بوکا")}</div>
 <div class="post-kind">${p.type==="intro"?"معرفی کتاب":p.type==="video"?"ویدئو":"پست تصویری"}</div>
 <p>${escapeHTML(p.text||"")}</p>
 ${p.image?`<img src="${p.image}" alt="تصویر پست">`:""}
 ${p.video?`<p><a href="${safeURL(p.video)}" target="_blank" rel="noopener">مشاهده ویدئو</a></p>`:""}
 <div class="post-actions">
 <button class="${p.likes.includes('me')?'selected':''}" onclick="likePost(${p.id})">♡ ${p.likes.length} پسند</button>
 <button onclick="savePost(${p.id})">${p.saved?"★ ذخیره‌شده":"☆ ذخیره"}</button>
 <button onclick="alert('بخش دیدگاه‌ها در نسخه بعدی تکمیل می‌شود.')">◯ نظر</button>
 </div>
 </article>`).join(""):'<div class="empty">هنوز پستی منتشر نشده. اولین پست بوکا رو تو منتشر کن! 📚</div>';
}
function likePost(id){
 const p=posts.find(x=>x.id===id);if(!p)return;
 p.likes=p.likes.includes("me")?p.likes.filter(x=>x!=="me"):[...p.likes,"me"];
 savePosts();renderPosts();renderProfile();
}
function savePost(id){
 const p=posts.find(x=>x.id===id);if(!p)return;
 p.saved=!p.saved;savePosts();renderPosts();renderProfile();
}
function savePosts(){localStorage.setItem("bookaPosts",JSON.stringify(posts));}

function addGroup(){
 const name=document.getElementById("groupName").value.trim();
 const desc=document.getElementById("groupDesc").value.trim();
 if(!name){alert("نام گروه را وارد کن.");return;}
 groups.unshift({id:Date.now(),name,desc});
 localStorage.setItem("bookaGroups",JSON.stringify(groups));
 document.getElementById("groupName").value="";
 document.getElementById("groupDesc").value="";
 renderGroups();
}
function renderGroups(){
 document.getElementById("groupsList").innerHTML=groups.length?groups.map(g=>`
 <div class="card group-item"><div><strong>${escapeHTML(g.name)}</strong><p class="muted">${escapeHTML(g.desc)}</p></div>
 <button class="btn light" onclick="alert('عضویت واقعی در گروه در نسخه بعدی اضافه می‌شود.')">مشاهده</button></div>`).join(""):'<div class="empty">هنوز گروهی ساخته نشده است.</div>';
}

function toggleEdit(){
 document.getElementById("editBox").classList.toggle("hidden");
 document.getElementById("editName").value=profile.name||"";
 document.getElementById("editUsername").value=profile.username||"booka_reader";
 document.getElementById("editBio").value=profile.bio||"عاشق داستان‌ها و دنیاهای تازه‌ام.";
}
function saveProfile(){
 profile.name=document.getElementById("editName").value.trim()||"کتاب‌خوان بوکا";
 profile.username=document.getElementById("editUsername").value.trim()||"booka_reader";
 profile.bio=document.getElementById("editBio").value.trim();
 const file=document.getElementById("editAvatar").files[0];
 const finish=()=>{
  localStorage.setItem("bookaProfile",JSON.stringify(profile));
  renderProfile();document.getElementById("editBox").classList.add("hidden");
 };
 if(file){
  if(file.size>1000000){alert("حجم عکس باید کمتر از یک مگابایت باشد.");return;}
  const reader=new FileReader();
  reader.onload=()=>{profile.avatar=reader.result;finish();};
  reader.readAsDataURL(file);
 }else finish();
}
function renderProfile(){
 document.getElementById("profileName").textContent=profile.name||"کتاب‌خوان بوکا";
 document.getElementById("profileUsername").textContent="@"+(profile.username||"booka_reader");
 document.getElementById("profileBio").textContent=profile.bio||"عاشق داستان‌ها و دنیاهای تازه‌ام.";
 document.getElementById("avatar").innerHTML=profile.avatar?`<img src="${profile.avatar}" alt="عکس پروفایل">`:"📚";
 document.getElementById("bookCount").textContent=demoBooks.length;
 renderProfileTab();
}
function profileTab(tab,btn){
 currentTab=tab;
 document.querySelectorAll("#profile .pill").forEach(p=>p.classList.remove("active"));
 btn.classList.add("active");renderProfileTab();
}
function renderProfileTab(){
 const box=document.getElementById("profileContent");
 if(currentTab==="mybooks"){
  box.innerHTML='<div class="grid">'+demoBooks.map(bookCard).join("")+'</div>';
 }else if(currentTab==="myposts"){
  const mine=posts;
  box.innerHTML=mine.length?mine.map(p=>`<div class="card"><strong>${p.type==="intro"?"معرفی کتاب":p.type==="video"?"ویدئو":"پست تصویری"}</strong><p>${escapeHTML(p.text||"")}</p></div>`).join(""):'<div class="empty">هنوز پستی منتشر نکردی.</div>';
 }else if(currentTab==="favorites"){
  const saved=posts.filter(p=>p.saved);
  box.innerHTML=saved.length?saved.map(p=>`<div class="card">${escapeHTML(p.text||"پست ذخیره‌شده")}</div>`).join(""):'<div class="empty">هنوز پستی ذخیره نکردی.</div>';
 }else{
  box.innerHTML='<div class="empty">این بخش با راه‌اندازی سیستم خریدوفروش واقعی فعال می‌شود.</div>';
 }
}

function escapeHTML(value){
 return String(value).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function safeURL(value){
 try{const u=new URL(value);return ["https:","http:"].includes(u.protocol)?u.href:"#";}
 catch{return "#";}
}
renderBooks();renderPosts();renderGroups();renderProfile();
</script>
</body>
</html>


