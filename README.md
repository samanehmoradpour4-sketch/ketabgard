
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BOOKA | بوکا</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap');

:root{
--pink:#E9A6B5;
--pink-dark:#D97998;
--pink-light:#F8DDE4;
--lilac:#B9A4D8;
--lilac-light:#EEE8F7;
--cream:#FFF8F5;
--paper:#FFFCFA;
--ink:#51363F;
--muted:#927C84;
--line:#F0DDE1;
--white:#FFFFFF;
}

*{box-sizing:border-box}
body{
margin:0;
background:var(--cream);
color:var(--ink);
font-family:'Vazirmatn',Tahoma,sans-serif;
}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
header{
background:var(--paper);
border-bottom:1px solid var(--line);
padding:15px 5%;
position:sticky;
top:0;
z-index:10;
}
.header-inner{
max-width:1100px;
margin:auto;
display:flex;
align-items:center;
justify-content:center;
}
.logo{
font-family:Georgia,serif;
font-size:34px;
font-weight:900;
letter-spacing:3px;
color:var(--pink-dark);
text-shadow:1px 2px 0 var(--pink-light);
}
.logo span{color:var(--lilac)}
main{
max-width:1100px;
margin:25px auto;
padding:0 18px 100px;
}
nav{
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:10px;
margin-bottom:25px;
}
nav button,.tab{
border:0;
background:var(--pink-light);
color:var(--ink);
border-radius:24px;
padding:10px 19px;
font-weight:700;
}
nav button.active,.tab.active{
background:var(--pink-dark);
color:white;
}
.page{display:none}
.page.active{display:block}
h2{font-size:23px;margin:10px 0 18px}
h3{margin:8px 0}
.muted{color:var(--muted);font-size:13px}
.hero{
background:linear-gradient(120deg,var(--pink-dark),var(--lilac));
color:white;
padding:30px;
border-radius:22px;
margin-bottom:25px;
}
.hero h2{font-size:25px;margin:0 0 8px}
.hero p{margin:0;line-height:2}
.book-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(155px,1fr));
gap:16px;
}
.book-card{
background:var(--paper);
border:1px solid var(--line);
border-radius:17px;
padding:12px;
cursor:pointer;
transition:.2s;
}
.book-card:hover{
transform:translateY(-4px);
box-shadow:0 8px 22px #8D52601A;
}
.book-card img{
width:100%;
height:190px;
object-fit:cover;
border-radius:11px;
background:var(--pink-light);
}
.book-card h3{font-size:15px}
.price{color:var(--pink-dark);font-weight:800}
.small-btn,.primary-btn{
border:0;
border-radius:12px;
padding:10px 15px;
background:var(--lilac);
color:white;
font-weight:700;
}
.primary-btn{background:var(--pink-dark)}
input,textarea,select{
width:100%;
padding:12px;
border:1px solid var(--line);
border-radius:12px;
background:white;
outline:none;
margin:7px 0 12px;
color:var(--ink);
}
input:focus,textarea:focus{border-color:var(--pink-dark)}
.back-btn{
border:0;
background:var(--pink-light);
color:var(--ink);
padding:9px 16px;
border-radius:12px;
margin-bottom:15px;
}
.detail-card{
background:var(--paper);
border:1px solid var(--line);
border-radius:20px;
padding:22px;
}
.detail-top{
display:grid;
grid-template-columns:minmax(150px,240px) 1fr;
gap:25px;
}
.detail-top img{
width:100%;
max-height:330px;
object-fit:cover;
border-radius:14px;
}
.detail-info h2{margin-top:0}
.detail-list{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(145px,1fr));
gap:10px;
margin:20px 0;
}
.detail-item{
background:var(--pink-light);
border-radius:12px;
padding:12px;
}
.detail-item small{
display:block;
color:var(--muted);
margin-bottom:4px;
}
.detail-item strong{font-size:14px}
.description{
line-height:2;
background:#FFF4F5;
padding:15px;
border-radius:13px;
}
.seller{
display:flex;
align-items:center;
justify-content:space-between;
flex-wrap:wrap;
gap:12px;
border-top:1px solid var(--line);
padding-top:18px;
margin-top:20px;
}
.chat-open-button{
display:block;
width:100%;
padding:16px;
margin-top:20px;
border:0;
border-radius:13px;
background:var(--pink-dark);
color:white;
font-size:16px;
font-weight:800;
}
.chat-page-card{
background:var(--paper);
border:1px solid var(--line);
border-radius:20px;
overflow:hidden;
}
.chat-page-header{
background:var(--lilac);
color:white;
padding:20px;
display:flex;
align-items:center;
gap:12px;
}
.chat-avatar{
width:45px;
height:45px;
border-radius:50%;
background:var(--pink-light);
color:var(--pink-dark);
display:grid;
place-items:center;
font-size:22px;
font-weight:800;
}
.chat-page-messages{
padding:18px;
min-height:320px;
max-height:450px;
overflow-y:auto;
display:flex;
flex-direction:column;
gap:12px;
background:#FFF8F7;
}
.message{
background:var(--pink-light);
padding:11px 14px;
border-radius:13px 13px 3px 13px;
max-width:85%;
align-self:flex-start;
font-size:14px;
line-height:1.8;
overflow-wrap:anywhere;
}
.message.mine{
background:var(--lilac-light);
border-radius:13px 13px 13px 3px;
align-self:flex-end;
}
.chat-page-send{
display:flex;
gap:8px;
padding:13px;
border-top:1px solid var(--line);
background:white;
}
.chat-page-send input{margin:0}
.chat-page-send button{white-space:nowrap}
.community{
text-align:center;
background:var(--paper);
padding:35px 20px;
border-radius:20px;
border:1px solid var(--line);
}
.community-icon{
width:75px;
height:75px;
margin:auto;
display:grid;
place-items:center;
border-radius:50%;
background:var(--pink-light);
color:var(--pink-dark);
font-size:35px;
}
.member-list{
display:flex;
flex-wrap:wrap;
justify-content:center;
gap:9px;
margin-top:20px;
}
.member{
background:var(--pink-light);
border-radius:20px;
padding:7px 13px;
font-size:13px;
}
.post{
background:var(--paper);
padding:17px;
border-radius:16px;
border:1px solid var(--line);
margin-bottom:13px;
}
.profile-card{
background:var(--paper);
border:1px solid var(--line);
border-radius:20px;
padding:24px;
}
.profile-top{
display:flex;
align-items:center;
gap:20px;
}
.profile-avatar{
width:105px;
height:105px;
min-width:105px;
border-radius:50%;
object-fit:cover;
background:var(--pink-light);
border:3px solid var(--pink-light);
}
.profile-info{flex:1;min-width:0}
.profile-info h2{margin:0 0 5px}
.profile-bio{
line-height:1.9;
margin:10px 0;
overflow-wrap:anywhere;
}
.profile-stats{
display:flex;
justify-content:space-around;
text-align:center;
margin-top:23px;
padding-top:18px;
border-top:1px solid var(--line);
}
.profile-stat strong{
display:block;
font-size:19px;
color:var(--pink-dark);
}
.profile-stat span{
font-size:12px;
color:var(--muted);
}
.edit-profile-btn{
width:100%;
margin-top:18px;
padding:12px;
border:1px solid var(--line);
border-radius:12px;
background:var(--pink-light);
color:var(--pink-dark);
font-weight:800;
}
.profile-shortcuts{
display:grid;
grid-template-columns:repeat(4,1fr);
gap:12px;
margin-top:20px;
}
.profile-shortcut{
border:1px solid var(--line);
border-radius:16px;
background:var(--paper);
padding:16px 5px;
display:flex;
flex-direction:column;
align-items:center;
gap:9px;
color:var(--ink);
transition:.2s;
}
.profile-shortcut:hover{
transform:translateY(-3px);
box-shadow:0 6px 15px #8D52601A;
}
.shortcut-icon{
width:53px;
height:53px;
border-radius:15px;
display:grid;
place-items:center;
font-size:25px;
}
.shortcut-label{
font-size:12px;
font-weight:700;
text-align:center;
}
.profile-section-card{
background:var(--paper);
border:1px solid var(--line);
border-radius:18px;
padding:22px;
min-height:180px;
}
.empty-section{
text-align:center;
padding:35px 15px;
color:var(--muted);
line-height:2;
}
.empty-section .empty-icon{font-size:38px;margin-bottom:10px}
.edit-form-card{
background:var(--paper);
border:1px solid var(--line);
border-radius:18px;
padding:20px;
margin-top:18px;
}
.edit-form-card label{
font-size:13px;
font-weight:700;
}
.photo-upload{
display:flex;
align-items:center;
gap:12px;
flex-wrap:wrap;
margin-bottom:15px;
}
.photo-upload input{max-width:100%;font-size:12px}

/* گروه تمام صفحه بوکایی‌ها */

body.group-open header,
body.group-open nav,
body.group-open footer{display:none}
body.group-open main{
max-width:none;
margin:0;
padding:0;
}
.group-page{
position:fixed;
inset:0;
z-index:100;
background:#FFF8F7;
overflow:hidden;
}
.group-page.active{
display:flex;
flex-direction:column;
}
.group-header{
background:linear-gradient(110deg,var(--pink-dark),var(--lilac));
color:white;
padding:13px 17px;
display:flex;
align-items:center;
gap:12px;
box-shadow:0 3px 12px #7C50601A;
}
.group-back{
border:0;
background:transparent;
color:white;
font-size:24px;
padding:4px 8px;
}
.group-avatar{
width:46px;
height:46px;
border-radius:50%;
background:#FFFFFF55;
display:grid;
place-items:center;
font-size:24px;
}
.group-title{
font-size:17px;
font-weight:900;
}
.group-subtitle{
font-size:11px;
opacity:.9;
}
.group-header-actions{
margin-right:auto;
display:flex;
gap:13px;
}
.group-header-actions button{
background:transparent;
border:0;
color:white;
font-size:20px;
}
.group-pinned{
background:#F7E7EF;
padding:9px 16px;
font-size:12px;
border-bottom:1px solid var(--line);
color:var(--ink);
}
.group-pinned strong{color:var(--pink-dark)}
.group-tabs{
display:flex;
background:white;
border-bottom:1px solid var(--line);
}
.group-tabs button{
flex:1;
border:0;
background:transparent;
padding:13px 5px;
font-weight:700;
color:var(--muted);
border-bottom:3px solid transparent;
}
.group-tabs button.active{
color:var(--pink-dark);
border-bottom-color:var(--pink-dark);
}
.group-content{
flex:1;
min-height:0;
display:none;
flex-direction:column;
}
.group-content.active{display:flex}
.group-messages{
flex:1;
overflow-y:auto;
padding:15px;
display:flex;
flex-direction:column;
gap:12px;
background:
radial-gradient(#E9A6B51A 1px,transparent 1px);
background-size:18px 18px;
}
.group-date{
align-self:center;
background:#F1E8EF;
color:var(--muted);
font-size:11px;
padding:5px 13px;
border-radius:20px;
}
.group-message{
max-width:min(85%,430px);
background:white;
border:1px solid var(--line);
border-radius:15px 15px 4px 15px;
padding:10px 12px;
box-shadow:0 2px 5px #9A64700C;
align-self:flex-start;
overflow-wrap:anywhere;
}
.group-message.mine{
align-self:flex-end;
background:#F8EAF0;
border-radius:15px 15px 15px 4px;
}
.group-message-author{
font-size:11px;
font-weight:800;
color:var(--pink-dark);
margin-bottom:4px;
}
.group-message-text{
font-size:14px;
line-height:1.9;
white-space:pre-wrap;
}
.group-message img{
display:block;
max-width:100%;
max-height:260px;
border-radius:10px;
margin-top:7px;
}
.group-message-time{
font-size:10px;
color:var(--muted);
text-align:left;
margin-top:5px;
}
.group-message-actions{
display:flex;
gap:12px;
margin-top:7px;
}
.group-message-actions button{
border:0;
background:transparent;
color:var(--muted);
font-size:11px;
padding:2px;
}
.group-message-actions button.delete-message{color:#C45E78}
.group-send{
display:flex;
align-items:center;
gap:7px;
padding:10px;
background:white;
border-top:1px solid var(--line);
}
.group-send input{
margin:0;
border-radius:22px;
min-width:0;
}
.group-send button{
border:0;
background:var(--pink-dark);
color:white;
width:42px;
height:42px;
min-width:42px;
border-radius:50%;
font-size:18px;
}
.group-send .attach-button{
background:var(--lilac);
}
.group-image-input{display:none}
.group-members,.group-media{
padding:18px;
overflow-y:auto;
}
.group-member-row{
display:flex;
align-items:center;
gap:12px;
background:white;
border:1px solid var(--line);
border-radius:14px;
padding:12px;
margin-bottom:10px;
}
.group-member-avatar{
width:42px;
height:42px;
border-radius:50%;
background:var(--pink-light);
display:grid;
place-items:center;
font-weight:800;
color:var(--pink-dark);
}
.group-media-grid{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:8px;
}
.group-media-grid img{
width:100%;
aspect-ratio:1;
object-fit:cover;
border-radius:10px;
background:var(--pink-light);
}
.group-empty{
text-align:center;
padding:35px 15px;
color:var(--muted);
line-height:2;
}
.group-search{
padding:9px 14px;
background:white;
border-bottom:1px solid var(--line);
}
.group-search input{margin:0}

/* فرم قوانین */

.rules-overlay{
position:absolute;
inset:0;
z-index:5;
background:#51363F99;
display:flex;
align-items:center;
justify-content:center;
padding:18px;
}
.rules-card{
background:var(--paper);
border-radius:22px;
padding:23px;
width:100%;
max-width:480px;
max-height:90%;
overflow-y:auto;
box-shadow:0 12px 40px #382D2930;
}
.rules-icon{
width:62px;
height:62px;
border-radius:20px;
background:var(--pink-light);
display:grid;
place-items:center;
font-size:30px;
margin:0 auto 12px;
}
.rules-card h2{text-align:center;margin:5px 0}
.rules-card ol{
padding-right:22px;
line-height:2.1;
font-size:13px;
}
.rules-check{
display:flex;
align-items:flex-start;
gap:9px;
padding:12px;
background:var(--pink-light);
border-radius:12px;
font-size:13px;
line-height:1.8;
margin:15px 0;
}
.rules-check input{
width:18px;
height:18px;
margin:3px 0 0;
}
.rules-card button{width:100%}
.rules-card button:disabled{opacity:.45;cursor:not-allowed}

footer{
text-align:center;
color:var(--muted);
font-size:12px;
padding:25px;
}

@media(max-width:600px){
.logo{font-size:30px}
.detail-top{grid-template-columns:1fr}
.detail-top img{max-width:210px;margin:auto}
nav{gap:7px}
nav button{padding:9px 13px;font-size:13px}
.hero{padding:23px}
.profile-card{padding:17px}
.profile-top{gap:13px}
.profile-avatar{width:82px;height:82px;min-width:82px}
.profile-shortcuts{gap:7px}
.profile-shortcut{padding:13px 3px}
.shortcut-icon{width:45px;height:45px;font-size:22px}
.shortcut-label{font-size:11px}
.group-header{padding:10px}
.group-message{max-width:90%}
.group-media-grid{grid-template-columns:repeat(3,1fr)}
}
</style>
</head>

<body>
<header>
<div class="header-inner">
<div class="logo">BOO<span>KA</span></div>
</div>
</header>

<main>
<nav>
<button class="active" onclick="showPage('home',this)">خانه</button>
<button onclick="showPage('search',this)">جستجو</button>
<button onclick="showPage('explore',this)">اکسپلور</button>
<button onclick="showPage('community',this)">بوکایی‌ها</button>
<button onclick="showPage('profile',this)">پروفایل</button>
</nav>

<section id="home" class="page active">
<div class="hero">
<h2>به دنیای بوکا خوش اومدی! 📚</h2>
<p>اینجا کتاب‌ها دوباره زندگی می‌کنن؛ کتاب مورد علاقه‌ات رو پیدا کن یا به کتاب‌هات فرصت دوباره بده.</p>
</div>
<h2>کتاب‌های پیشنهادی</h2>
<div class="book-grid" id="homeBooks"></div>
</section>

<section id="search" class="page">
<h2>جستجوی کتاب 🔎</h2>
<input id="searchInput" placeholder="نام کتاب یا نویسنده را بنویس..." oninput="searchBooks()">
<div class="book-grid" id="searchResults"></div>
</section>

<section id="explore" class="page">
<h2>اکسپلور بوکا ✨</h2>
<div class="post">
<strong>معرفی کتاب</strong>
<p>هر کتاب می‌تونه شروع یک ماجرای تازه باشه. اینجا کتاب‌های محبوبت رو با بقیه به اشتراک بذار!</p>
<button class="small-btn" onclick="alert('بخش انتشار پست در نسخه بعدی کامل می‌شود.')">انتشار پست</button>
</div>
<div class="post">
<strong>دنیای کتاب‌خوانی</strong>
<p>شما این روزها مشغول خوندن چه کتابی هستید؟ 📖</p>
</div>
</section>

<!-- گروه بوکایی‌ها -->
<section id="community" class="page group-page">
<div class="group-header">
<button class="group-back" onclick="closeCommunity()">‹</button>
<div class="group-avatar">📚</div>
<div>
<div class="group-title">بوکایی‌ها | BOOKAIES</div>
<div class="group-subtitle">گروه عمومی اعضای بوکا</div>
</div>
<div class="group-header-actions">
<button onclick="toggleGroupSearch()" title="جستجو">⌕</button>
<button onclick="showGroupTab('members')" title="اعضا">⋮</button>
</div>
</div>

<div class="group-pinned">
<strong>📌 پیام گروه:</strong> به بوکایی‌ها خوش اومدید! اینجا کنار هم درباره کتاب‌ها صحبت می‌کنیم. 💗
</div>

<div class="group-search" id="groupSearchBox" style="display:none">
<input id="groupSearchInput" placeholder="جستجو در پیام‌ها..." oninput="renderGroupMessages()">
</div>

<div class="group-tabs">
<button class="active" id="tabChat" onclick="showGroupTab('chat')">چت</button>
<button id="tabMembers" onclick="showGroupTab('members')">اعضا</button>
<button id="tabMedia" onclick="showGroupTab('media')">رسانه‌ها</button>
</div>

<div class="group-content active" id="groupChatTab">
<div class="group-messages" id="groupMessages">
<div class="group-date">به گروه بوکایی‌ها خوش اومدی 🌷</div>
</div>
<div class="group-send">
<label class="group-send attach-button" for="groupImageInput" title="ارسال عکس">＋</label>
<input class="group-image-input" type="file" id="groupImageInput" accept="image/*" onchange="sendGroupImage(event)">
<input id="groupMessageInput" placeholder="پیامت رو بنویس..." onkeydown="if(event.key==='Enter')sendGroupMessage()">
<button onclick="sendGroupMessage()" title="ارسال">➤</button>
</div>
</div>

<div class="group-content" id="groupMembersTab">
<div class="group-members">
<h3>اعضای بوکایی‌ها</h3>
<p class="muted">اعضای ثبت‌نام‌شده گروه</p>
<div id="groupMemberList"></div>
</div>
</div>

<div class="group-content" id="groupMediaTab">
<div class="group-media">
<h3>رسانه‌های گروه 🖼️</h3>
<div class="group-media-grid" id="groupMediaGrid"></div>
<div class="group-empty" id="groupMediaEmpty">هنوز عکسی در گروه ارسال نشده است.</div>
</div>
</div>

<div class="rules-overlay" id="groupRules">
<div class="rules-card">
<div class="rules-icon">📚</div>
<h2>قوانین بوکایی‌ها</h2>
<p class="muted" style="text-align:center">قبل از ورود به گروه، لطفاً قوانین رو بخون.</p>
<ol>
<li>به تمام اعضا احترام بگذارید.</li>
<li>توهین، تمسخر و آزار دیگران ممنوع است.</li>
<li>ارسال تبلیغات و پیام‌های اسپم ممنوع است.</li>
<li>از ارسال محتوای نامناسب خودداری کنید.</li>
<li>حریم خصوصی اعضا را رعایت کنید.</li>
<li>از ایجاد بحث و دعوا و مزاحمت خودداری کنید.</li>
<li>برای اسپویل داستان کتاب‌ها هشدار بگذارید.</li>
<li>موضوع گروه را در فضای کتاب و کتاب‌خوانی نگه دارید.</li>
</ol>
<label class="rules-check">
<input type="checkbox" id="rulesAgree" onchange="updateRulesButton()">
<span>قوانین گروه را خواندم و با آن‌ها موافقم.</span>
</label>
<button class="primary-btn" id="rulesEnterButton" disabled onclick="acceptGroupRules()">موافقم و ورود به گروه</button>
</div>
</div>
</section>

<!-- پروفایل شخصی -->
<section id="profile" class="page">
<h2>پروفایل من</h2>
<div class="profile-card">
<div class="profile-top">
<img id="profileAvatar" class="profile-avatar"
src="https://placehold.co/200x200/F8DDE4/D97998?text=BOOKA"
alt="عکس پروفایل">
<div class="profile-info">
<h2 id="profileName">کتاب‌دوست بوکا</h2>
<div class="muted" id="profileUsername">@booka_user</div>
<p class="profile-bio" id="profileBio">به دنیای کتاب‌ها خوش اومدی! 📚</p>
</div>
</div>
<div class="profile-stats">
<div class="profile-stat"><strong id="profilePostCount">۰</strong><span>پست‌ها</span></div>
<div class="profile-stat"><strong>۰</strong><span>دنبال‌کننده</span></div>
<div class="profile-stat"><strong>۰</strong><span>دنبال‌شونده</span></div>
</div>
<button class="edit-profile-btn" onclick="toggleEditProfile()">✏️ ویرایش پروفایل</button>

<div id="editProfileForm" class="edit-form-card" style="display:none">
<h3>ویرایش اطلاعات شخصی</h3>
<label>عکس پروفایل</label>
<div class="photo-upload">
<input type="file" id="profilePhotoInput" accept="image/*" onchange="changeProfilePhoto(event)">
</div>
<label for="editName">نام و نام خانوادگی</label>
<input id="editName" placeholder="نام خودت رو بنویس">
<label for="editUsername">نام کاربری</label>
<input id="editUsername" placeholder="مثلاً booka_user">
<label for="editBio">بیو</label>
<textarea id="editBio" rows="3" placeholder="چند خط درباره خودت بنویس..."></textarea>
<button class="primary-btn" onclick="saveProfile()">ذخیره تغییرات</button>
<button class="back-btn" onclick="toggleEditProfile()">انصراف</button>
</div>
</div>

<div class="profile-shortcuts">
<button class="profile-shortcut" onclick="showPage('purchasedPage')">
<span class="shortcut-icon" style="background:#F8DDE4;color:#D97998">🛍️</span>
<span class="shortcut-label">کتاب‌های خریداری‌شده</span>
</button>
<button class="profile-shortcut" onclick="showPage('soldPage')">
<span class="shortcut-icon" style="background:#EEE8F7;color:#9275B8">📚</span>
<span class="shortcut-label">کتاب‌های فروخته‌شده</span>
</button>
<button class="profile-shortcut" onclick="showPage('myPostsPage')">
<span class="shortcut-icon" style="background:#FCEBD9;color:#B88761">▦</span>
<span class="shortcut-label">پست‌های من</span>
</button>
<button class="profile-shortcut" onclick="showPage('favoritesPage')">
<span class="shortcut-icon" style="background:#F8DDE4;color:#D97998">♥</span>
<span class="shortcut-label">علاقه‌مندی‌ها</span>
</button>
</div>
</section>

<section id="purchasedPage" class="page">
<button class="back-btn" onclick="showPage('profile')">← بازگشت به پروفایل</button>
<div class="profile-section-card">
<h2>کتاب‌های خریداری‌شده 🛍️</h2>
<div class="empty-section"><div class="empty-icon">📚</div>هنوز کتابی به فهرست خریدها اضافه نکردی.</div>
</div>
</section>

<section id="soldPage" class="page">
<button class="back-btn" onclick="showPage('profile')">← بازگشت به پروفایل</button>
<div class="profile-section-card">
<h2>کتاب‌های فروخته‌شده 📚</h2>
<div class="empty-section"><div class="empty-icon">📖</div>کتاب‌هایی که فروختی در این قسمت نمایش داده می‌شن.</div>
</div>
</section>

<section id="myPostsPage" class="page">
<button class="back-btn" onclick="showPage('profile')">← بازگشت به پروفایل</button>
<div class="profile-section-card">
<h2>پست‌های من ▦</h2>
<div class="empty-section"><div class="empty-icon">✍️</div>هنوز پستی منتشر نکردی.</div>
</div>
</section>

<section id="favoritesPage" class="page">
<button class="back-btn" onclick="showPage('profile')">← بازگشت به پروفایل</button>
<div class="profile-section-card">
<h2>علاقه‌مندی‌ها ♥</h2>
<div class="empty-section"><div class="empty-icon">♡</div>کتاب‌ها و پست‌هایی که ذخیره می‌کنی اینجا نمایش داده می‌شن.</div>
</div>
</section>

<section id="bookDetail" class="page">
<button class="back-btn" onclick="showPage('home')">← بازگشت به کتاب‌ها</button>
<div class="detail-card">
<div class="detail-top">
<img id="detailImage" src="" alt="جلد کتاب">
<div class="detail-info">
<h2 id="detailTitle"></h2>
<p id="detailAuthor" class="muted"></p>
<div class="price" id="detailPrice"></div>
<p id="detailCondition"></p>
</div>
</div>
<div class="detail-list">
<div class="detail-item"><small>انتشارات</small><strong id="detailPublisher"></strong></div>
<div class="detail-item"><small>تعداد صفحات</small><strong id="detailPages"></strong></div>
<div class="detail-item"><small>موضوع کتاب</small><strong id="detailGenre"></strong></div>
<div class="detail-item"><small>وضعیت ظاهری</small><strong id="detailState"></strong></div>
<div class="detail-item"><small>قیمت</small><strong id="detailPrice2"></strong></div>
<div class="detail-item"><small>فروشنده</small><strong id="detailSeller"></strong></div>
</div>
<h3>توضیحات کتاب</h3>
<div class="description" id="detailDescription"></div>
<h3 style="margin-top:22px">ایرادها و خرابی‌های کتاب</h3>
<div class="description" id="detailDamage"></div>
<div class="seller">
<div><strong id="sellerName"></strong><div class="muted">فروشنده‌ی این کتاب</div></div>
</div>
<button class="chat-open-button" onclick="openChatPage()">💬 چت با فروشنده</button>
</div>
</section>

<section id="chatPage" class="page">
<button class="back-btn" onclick="showPage('bookDetail')">← بازگشت به مشخصات کتاب</button>
<div class="chat-page-card">
<div class="chat-page-header">
<div class="chat-avatar">ب</div>
<div>
<strong id="chatSellerName">فروشنده</strong>
<div class="muted" style="color:white">گفت‌وگو درباره‌ی کتاب</div>
</div>
</div>
<div class="chat-page-messages" id="chatPageMessages"></div>
<div class="chat-page-send">
<input id="chatPageInput" placeholder="پیامت رو بنویس..." onkeydown="if(event.key==='Enter')sendChatPageMessage()">
<button class="primary-btn" onclick="sendChatPageMessage()">ارسال</button>
</div>
</div>
</section>
</main>

<footer>BOOKA | دنیای کتاب‌ها، دوباره و دوباره 📚</footer>

<script>
const books=[
{id:1,title:"کتابخانه نیمه‌شب",author:"مت هیگ",publisher:"نشر کوله‌پشتی",pages:"۳۶۸ صفحه",genre:"فانتزی، فلسفی",price:"۲۲۰٬۰۰۰ تومان",condition:"دست‌دوم، تمیز",state:"خوب",seller:"مریم",damage:"گوشه‌ی جلد کمی ساییدگی دارد. صفحات سالم هستند.",description:"کتابی درباره‌ی انتخاب‌ها، فرصت‌های زندگی و مسیرهایی که ممکن بود تجربه کنیم. نسخه‌ی دست‌دوم با صفحات سالم و جلد نسبتاً تمیز.",image:"https://placehold.co/400x560/E9A6B5/ffffff?text=Midnight+Library"},
{id:2,title:"ملت عشق",author:"الیف شافاک",publisher:"نشر ققنوس",pages:"۵۱۱ صفحه",genre:"رمان، عاشقانه",price:"۱۸۰٬۰۰۰ تومان",condition:"دست‌دوم، بسیار تمیز",state:"خیلی خوب",seller:"سارا",damage:"خرابی خاصی ندارد؛ فقط کمی رد استفاده روی جلد دیده می‌شود.",description:"رمانی درباره‌ی عشق، دوستی و نگاه متفاوت به زندگی. کتاب از نظر صفحات و صحافی در وضعیت خوبی قرار دارد.",image:"https://placehold.co/400x560/B9A4D8/ffffff?text=The+Forty+Rules"},
{id:3,title:"شازده کوچولو",author:"آنتوان دو سنت اگزوپری",publisher:"نشر نگاه",pages:"۱۲۰ صفحه",genre:"داستان، ادبیات",price:"۹۰٬۰۰۰ تومان",condition:"دست‌دوم",state:"متوسط",seller:"آراد",damage:"چند خط کوچک روی جلد وجود دارد؛ داخل کتاب سالم است.",description:"داستانی دوست‌داشتنی درباره‌ی دوستی، مهربانی و دیدن جهان از زاویه‌ای متفاوت.",image:"https://placehold.co/400x560/D9B7C7/ffffff?text=Little+Prince"}
];

let currentBook=null;

function bookCard(book){
return `<article class="book-card" onclick="openBook(${book.id})">
<img src="${book.image}" alt="${book.title}">
<h3>${book.title}</h3>
<div class="muted">${book.author}</div>
<p class="price">${book.price}</p>
<button class="small-btn">مشاهده کتاب</button>
</article>`;
}

function renderBooks(){
document.getElementById('homeBooks').innerHTML=books.map(bookCard).join('');
searchBooks();
}

function showPage(id,button){
document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
const page=document.getElementById(id);
if(!page)return;
page.classList.add('active');

document.body.classList.toggle('group-open',id==='community');

if(button){
document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
button.classList.add('active');
}
if(id==='community')openCommunity();
window.scrollTo({top:0,behavior:'smooth'});
}

function searchBooks(){
const q=(document.getElementById('searchInput')?.value||'').trim().toLowerCase();
const found=books.filter(b=>(b.title+' '+b.author+' '+b.genre).toLowerCase().includes(q));
document.getElementById('searchResults').innerHTML=found.length
?found.map(bookCard).join('')
:'<p class="muted">کتابی با این مشخصات پیدا نشد.</p>';
}

function openBook(id){
const b=books.find(book=>book.id===id);
if(!b)return;
currentBook=b;
document.getElementById('detailImage').src=b.image;
document.getElementById('detailTitle').textContent=b.title;
document.getElementById('detailAuthor').textContent='نویسنده: '+b.author;
document.getElementById('detailPrice').textContent=b.price;
document.getElementById('detailPrice2').textContent=b.price;
document.getElementById('detailCondition').textContent='وضعیت کلی: '+b.condition;
document.getElementById('detailPublisher').textContent=b.publisher;
document.getElementById('detailPages').textContent=b.pages;
document.getElementById('detailGenre').textContent=b.genre;
document.getElementById('detailState').textContent=b.state;
document.getElementById('detailSeller').textContent=b.seller;
document.getElementById('detailDescription').textContent=b.description;
document.getElementById('detailDamage').textContent=b.damage;
document.getElementById('sellerName').textContent='فروشنده: '+b.seller;
showPage('bookDetail');
}

function chatStorageKey(){return currentBook?'booka-chat-'+currentBook.id:''}
function openChatPage(){
if(!currentBook)return;
document.getElementById('chatSellerName').textContent=currentBook.seller;
loadChatMessages();
showPage('chatPage');
}
function loadChatMessages(){
const container=document.getElementById('chatPageMessages');
const messages=JSON.parse(localStorage.getItem(chatStorageKey())||'[]');
container.innerHTML='';
const welcome=document.createElement('div');
welcome.className='message';
welcome.textContent='سلام! اگر درباره‌ی این کتاب سؤالی داری، می‌تونی پیامت رو اینجا بنویسی.';
container.appendChild(welcome);
messages.forEach(text=>{
const msg=document.createElement('div');
msg.className='message mine';
msg.textContent=text;
container.appendChild(msg);
});
container.scrollTop=container.scrollHeight;
}
function sendChatPageMessage(){
const input=document.getElementById('chatPageInput');
const value=input.value.trim();
if(!value||!currentBook)return;
const messages=JSON.parse(localStorage.getItem(chatStorageKey())||'[]');
messages.push(value);
localStorage.setItem(chatStorageKey(),JSON.stringify(messages));
input.value='';
loadChatMessages();
}

/* پروفایل */
function loadProfile(){
const savedName=localStorage.getItem('booka-profile-name');
const savedUsername=localStorage.getItem('booka-profile-username');
const savedBio=localStorage.getItem('booka-profile-bio');
const savedPhoto=localStorage.getItem('booka-profile-photo');
if(savedName)document.getElementById('profileName').textContent=savedName;
if(savedUsername)document.getElementById('profileUsername').textContent='@'+savedUsername;
if(savedBio)document.getElementById('profileBio').textContent=savedBio;
if(savedPhoto)document.getElementById('profileAvatar').src=savedPhoto;
}
function toggleEditProfile(){
const form=document.getElementById('editProfileForm');
const isHidden=form.style.display==='none';
form.style.display=isHidden?'block':'none';
if(isHidden){
document.getElementById('editName').value=document.getElementById('profileName').textContent;
document.getElementById('editUsername').value=document.getElementById('profileUsername').textContent.replace('@','');
document.getElementById('editBio').value=document.getElementById('profileBio').textContent;
}
}
function saveProfile(){
const name=document.getElementById('editName').value.trim();
const username=document.getElementById('editUsername').value.trim().replace('@','');
const bio=document.getElementById('editBio').value.trim();
if(!name||!username){alert('لطفاً نام و نام کاربری را وارد کن.');return}
document.getElementById('profileName').textContent=name;
document.getElementById('profileUsername').textContent='@'+username;
document.getElementById('profileBio').textContent=bio;
localStorage.setItem('booka-profile-name',name);
localStorage.setItem('booka-profile-username',username);
localStorage.setItem('booka-profile-bio',bio);
document.getElementById('editProfileForm').style.display='none';
renderGroupMembers();
alert('اطلاعات پروفایلت ذخیره شد!');
}
function changeProfilePhoto(event){
const file=event.target.files[0];
if(!file)return;
if(!file.type.startsWith('image/')){alert('لطفاً یک عکس انتخاب کن.');return}
if(file.size>2*1024*1024){alert('حجم عکس باید کمتر از ۲ مگابایت باشد.');return}
const reader=new FileReader();
reader.onload=function(e){
document.getElementById('profileAvatar').src=e.target.result;
localStorage.setItem('booka-profile-photo',e.target.result);
};
reader.readAsDataURL(file);
}

/* گروه بوکایی‌ها */
const GROUP_KEY='booka-group-messages-v1';
const RULES_KEY='booka-group-rules-accepted-v1';
const USER_ID_KEY='booka-local-user-id';

function getUserId(){
let id=localStorage.getItem(USER_ID_KEY);
if(!id){
id='user-'+Date.now()+'-'+Math.random().toString(36).slice(2,8);
localStorage.setItem(USER_ID_KEY,id);
}
return id;
}
const localUserId=getUserId();

function getProfileName(){
return localStorage.getItem('booka-profile-name')||'کتاب‌دوست بوکا';
}
function getGroupMessages(){
try{return JSON.parse(localStorage.getItem(GROUP_KEY)||'[]')}
catch(e){return []}
}
function saveGroupMessages(messages){
try{
localStorage.setItem(GROUP_KEY,JSON.stringify(messages));
return true;
}catch(e){
alert('فضای ذخیره‌سازی مرورگر پر شده است. لطفاً بعضی عکس‌های قبلی را حذف کن.');
return false;
}
}
function openCommunity(){
document.body.classList.add('group-open');
const accepted=localStorage.getItem(RULES_KEY)==='yes';
document.getElementById('groupRules').style.display=accepted?'none':'flex';
renderGroupMessages();
renderGroupMembers();
renderGroupMedia();
}
function closeCommunity(){
document.body.classList.remove('group-open');
document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
document.getElementById('home').classList.add('active');
document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
document.querySelector('nav button').classList.add('active');
}
function updateRulesButton(){
document.getElementById('rulesEnterButton').disabled=!document.getElementById('rulesAgree').checked;
}
function acceptGroupRules(){
if(!document.getElementById('rulesAgree').checked)return;
localStorage.setItem(RULES_KEY,'yes');
document.getElementById('groupRules').style.display='none';
renderGroupMessages();
}
function showGroupTab(tab){
document.querySelectorAll('.group-content').forEach(el=>el.classList.remove('active'));
document.querySelectorAll('.group-tabs button').forEach(el=>el.classList.remove('active'));
const content=document.getElementById(tab==='chat'?'groupChatTab':tab==='members'?'groupMembersTab':'groupMediaTab');
content.classList.add('active');
document.getElementById(tab==='chat'?'tabChat':tab==='members'?'tabMembers':'tabMedia').classList.add('active');
if(tab==='members')renderGroupMembers();
if(tab==='media')renderGroupMedia();
}
function toggleGroupSearch(){
const box=document.getElementById('groupSearchBox');
box.style.display=box.style.display==='none'?'block':'none';
if(box.style.display==='block')document.getElementById('groupSearchInput').focus();
}
function renderGroupMessages(){
const container=document.getElementById('groupMessages');
const query=(document.getElementById('groupSearchInput')?.value||'').trim().toLowerCase();
const messages=getGroupMessages();
container.innerHTML='';
const date=document.createElement('div');
date.className='group-date';
date.textContent='گفت‌وگوی بوکایی‌ها 💗';
container.appendChild(date);

const filtered=messages.filter(m=>(m.text||'').toLowerCase().includes(query));
if(!filtered.length){
const empty=document.createElement('div');
empty.className='group-empty';
empty.textContent=query?'پیامی با این عبارت پیدا نشد.':'هنوز پیامی ارسال نشده؛ اولین پیام رو تو بفرست! 🌷';
container.appendChild(empty);
}
filtered.forEach(message=>{
const bubble=document.createElement('div');
bubble.className='group-message'+(message.userId===localUserId?' mine':'');
const author=document.createElement('div');
author.className='group-message-author';
author.textContent=message.userId===localUserId?'شما':message.sender;
bubble.appendChild(author);
if(message.text){
const text=document.createElement('div');
text.className='group-message-text';
text.textContent=message.text;
bubble.appendChild(text);
}
if(message.image){
const img=document.createElement('img');
img.src=message.image;
img.alt='تصویر ارسال‌شده در گروه';
bubble.appendChild(img);
}
const time=document.createElement('div');
time.className='group-message-time';
time.textContent=message.time||'';
bubble.appendChild(time);

if(message.userId===localUserId){
const actions=document.createElement('div');
actions.className='group-message-actions';
const del=document.createElement('button');
del.className='delete-message';
del.textContent='حذف پیام من';
del.onclick=()=>deleteOwnGroupMessage(message.id);
actions.appendChild(del);
bubble.appendChild(actions);
}
container.appendChild(bubble);
});
container.scrollTop=container.scrollHeight;
}
function sendGroupMessage(){
const input=document.getElementById('groupMessageInput');
const text=input.value.trim();
if(!text)return;
addGroupMessage({text});
input.value='';
}
function addGroupMessage(data){
const messages=getGroupMessages();
messages.push({
id:'msg-'+Date.now()+'-'+Math.random().toString(36).slice(2,6),
userId:localUserId,
sender:getProfileName(),
text:data.text||'',
image:data.image||'',
time:new Date().toLocaleTimeString('fa-IR',{hour:'2-digit',minute:'2-digit'})
});
if(saveGroupMessages(messages)){
renderGroupMessages();
renderGroupMedia();
}
}
function sendGroupImage(event){
const file=event.target.files[0];
if(!file)return;
if(!file.type.startsWith('image/')){
alert('لطفاً یک فایل تصویری انتخاب کن.');
event.target.value='';
return;
}
if(file.size>2*1024*1024){
alert('حجم عکس باید کمتر از ۲ مگابایت باشد.');
event.target.value='';
return;
}
const reader=new FileReader();
reader.onload=function(e){
addGroupMessage({image:e.target.result});
event.target.value='';
};
reader.readAsDataURL(file);
}
function deleteOwnGroupMessage(id){
if(!confirm('از پاک کردن این پیام مطمئنی؟'))return;
const messages=getGroupMessages();
const updated=messages.filter(m=>!(m.id===id&&m.userId===localUserId));
saveGroupMessages(updated);
renderGroupMessages();
renderGroupMedia();
}
function renderGroupMembers(){
const list=document.getElementById('groupMemberList');
list.innerHTML='';
const row=document.createElement('div');
row.className='group-member-row';
const avatar=document.createElement('div');
avatar.className='group-member-avatar';
avatar.textContent=getProfileName().trim().charAt(0)||'ب';
const info=document.createElement('div');
info.innerHTML='<strong></strong><div class="muted">عضو بوکا</div>';
info.querySelector('strong').textContent=getProfileName();
row.append(avatar,info);
list.appendChild(row);
}
function renderGroupMedia(){
const grid=document.getElementById('groupMediaGrid');
const empty=document.getElementById('groupMediaEmpty');
grid.innerHTML='';
const images=getGroupMessages().filter(m=>m.image);
images.forEach(m=>{
const img=document.createElement('img');
img.src=m.image;
img.alt='عکس گروه';
grid.appendChild(img);
});
empty.style.display=images.length?'none':'block';
}

loadProfile();
renderBooks();
</script>
</body>
</html>
