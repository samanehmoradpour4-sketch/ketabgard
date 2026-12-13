
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BOOKA | بوکا</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap');

:root{
  --wine:#914557;
  --wine-dark:#713344;
  --olive:#777D50;
  --olive-dark:#5D633B;
  --coffee:#B88761;
  --cream:#F8F1E8;
  --paper:#FFFDF9;
  --ink:#382D29;
  --muted:#897B72;
  --line:#E9DED2;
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
  padding:18px 5%;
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
  position:relative;
}
.logo{
  font-family:Georgia,serif;
  font-size:34px;
  font-weight:900;
  letter-spacing:3px;
  color:var(--wine-dark);
  text-shadow:1px 2px 0 #E8D5CB;
}
.logo span{color:var(--olive-dark)}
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
  background:#E9DED2;
  color:var(--ink);
  border-radius:24px;
  padding:10px 19px;
  font-weight:700;
}
nav button.active,.tab.active{
  background:var(--wine);
  color:white;
}
.page{display:none}
.page.active{display:block}
h2{font-size:23px;margin:10px 0 18px}
h3{margin:8px 0}
.muted{color:var(--muted);font-size:13px}
.hero{
  background:linear-gradient(120deg,#914557,#777D50);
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
.book-card:hover{transform:translateY(-4px);box-shadow:0 8px 22px #59402A18}
.book-card img{
  width:100%;
  height:190px;
  object-fit:cover;
  border-radius:11px;
  background:#E9DED2;
}
.book-card h3{font-size:15px}
.price{color:var(--wine-dark);font-weight:800}
.small-btn,.primary-btn{
  border:0;
  border-radius:12px;
  padding:10px 15px;
  background:var(--olive);
  color:white;
  font-weight:700;
}
.primary-btn{background:var(--wine)}
input,textarea,select{
  width:100%;
  padding:12px;
  border:1px solid var(--line);
  border-radius:12px;
  background:white;
  outline:none;
  margin:7px 0 12px;
}
input:focus,textarea:focus{border-color:var(--wine)}
/* Book details */
.back-btn{
  border:0;
  background:#E9DED2;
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
  grid-template-columns: minmax(150px,240px) 1fr;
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
  background:#F3EAE0;
  border-radius:12px;
  padding:12px;
}
.detail-item small{display:block;color:var(--muted);margin-bottom:4px}
.detail-item strong{font-size:14px}
.description{
  line-height:2;
  background:#FAF5EF;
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
/* Chat */
.chat-box{
  background:white;
  border:1px solid var(--line);
  border-radius:16px;
  overflow:hidden;
  margin-top:20px;
}
.chat-head{
  background:var(--olive-dark);
  color:white;
  padding:14px 17px;
  font-weight:700;
}
.chat-messages{
  padding:15px;
  min-height:180px;
  max-height:300px;
  overflow-y:auto;
  display:flex;
  flex-direction:column;
  gap:10px;
}
.message{
  background:#F0E7DC;
  padding:10px 13px;
  border-radius:13px 13px 3px 13px;
  max-width:85%;
  align-self:flex-start;
  font-size:14px;
}
.message.mine{
  background:#E8EBD9;
  border-radius:13px 13px 13px 3px;
  align-self:flex-end;
}
.chat-send{
  display:flex;
  gap:8px;
  padding:12px;
  border-top:1px solid var(--line);
}
.chat-send input{margin:0}
.chat-send button{white-space:nowrap}
/* Community */
.community{
  text-align:center;
  background:var(--paper);
  padding:35px 20px;
  border-radius:20px;
  border:1px solid var(--line);
}
.community-icon{
  width:75px;height:75px;
  margin:auto;
  display:grid;
  place-items:center;
  border-radius:50%;
  background:#E8EBD9;
  color:var(--olive-dark);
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
  background:#F0E7DC;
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

  <section id="community" class="page">
    <div class="community">
      <div class="community-icon">♧</div>
      <h2>بوکایی‌ها</h2>
      <p>گروه عمومی اعضای BOOKA</p>
      <p class="muted">همه‌ی اعضای بوکا در این جمع کنار هم هستند؛ برای گفت‌وگو، معرفی کتاب و به اشتراک گذاشتن تجربه‌های کتاب‌خوانی.</p>
      <div class="member-list">
        <span class="member">اعضای بوکا</span>
        <span class="member">کتاب‌خوان‌ها</span>
        <span class="member">علاقه‌مندان کتاب</span>
      </div>
      <p class="muted">نمایش اعضا و گفت‌وگوی گروهی واقعی بعد از راه‌اندازی حساب کاربری و پایگاه داده فعال می‌شود.</p>
    </div>
  </section>

  <section id="profile" class="page">
    <h2>پروفایل من</h2>
    <div class="post">
      <h3 id="profileName">کتاب‌دوست بوکا</h3>
      <p class="muted">به دنیای کتاب‌ها خوش اومدی!</p>
      <button class="small-btn" onclick="editProfile()">ویرایش نام</button>
    </div>
    <h3>کتاب‌های مورد علاقه</h3>
    <p class="muted">کتاب‌هایی که دوست داری اینجا نمایش داده می‌شن.</p>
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
          <button class="primary-btn" onclick="document.getElementById('chatSection').scrollIntoView({behavior:'smooth'})">چت با فروشنده</button>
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
        <div>
          <strong id="sellerName"></strong>
          <div class="muted">فروشنده‌ی این کتاب</div>
        </div>
        <button class="primary-btn" onclick="document.getElementById('chatSection').scrollIntoView({behavior:'smooth'})">گفت‌وگو با فروشنده</button>
      </div>

      <div class="chat-box" id="chatSection">
        <div class="chat-head">چت با فروشنده 💬</div>
        <div class="chat-messages" id="chatMessages">
          <div class="message">سلام! اگر درباره‌ی این کتاب سؤالی داری، پیام بده.</div>
        </div>
        <div class="chat-send">
          <input id="chatInput" placeholder="پیامت رو بنویس..." onkeydown="if(event.key==='Enter')sendMessage()">
          <button class="primary-btn" onclick="sendMessage()">ارسال</button>
        </div>
      </div>
    </div>
  </section>
</main>

<footer>BOOKA | دنیای کتاب‌ها، دوباره و دوباره 📚</footer>

<script>
const books = [
 {
  id:1,
  title:"کتابخانه نیمه‌شب",
  author:"مت هیگ",
  publisher:"نشر کوله‌پشتی",
  pages:"۳۶۸ صفحه",
  genre:"فانتزی، فلسفی",
  price:"۲۲۰٬۰۰۰ تومان",
  condition:"دست‌دوم، تمیز",
  state:"خوب",
  seller:"مریم",
  damage:"گوشه‌ی جلد کمی ساییدگی دارد. صفحات سالم هستند.",
  description:"کتابی درباره‌ی انتخاب‌ها، فرصت‌های زندگی و مسیرهایی که ممکن بود تجربه کنیم. نسخه‌ی دست‌دوم با صفحات سالم و جلد نسبتاً تمیز.",
  image:"https://placehold.co/400x560/914557/ffffff?text=Midnight+Library"
 },
 {
  id:2,
  title:"ملت عشق",
  author:"الیف شافاک",
  publisher:"نشر ققنوس",
  pages:"۵۱۱ صفحه",
  genre:"رمان، عاشقانه",
  price:"۱۸۰٬۰۰۰ تومان",
  condition:"دست‌دوم، بسیار تمیز",
  state:"خیلی خوب",
  seller:"سارا",
  damage:"خرابی خاصی ندارد؛ فقط کمی رد استفاده روی جلد دیده می‌شود.",
  description:"رمانی درباره‌ی عشق، دوستی و نگاه متفاوت به زندگی. کتاب از نظر صفحات و صحافی در وضعیت خوبی قرار دارد.",
  image:"https://placehold.co/400x560/777D50/ffffff?text=The+Forty+Rules"
 },
 {
  id:3,
  title:"شازده کوچولو",
  author:"آنتوان دو سنت اگزوپری",
  publisher:"نشر نگاه",
  pages:"۱۲۰ صفحه",
  genre:"داستان، ادبیات",
  price:"۹۰٬۰۰۰ تومان",
  condition:"دست‌دوم",
  state:"متوسط",
  seller:"آراد",
  damage:"چند خط کوچک روی جلد وجود دارد؛ داخل کتاب سالم است.",
  description:"داستانی دوست‌داشتنی درباره‌ی دوستی، مهربانی و دیدن جهان از زاویه‌ای متفاوت.",
  image:"https://placehold.co/400x560/B88761/ffffff?text=Little+Prince"
 }
];

function bookCard(book){
 return `
 <article class="book-card" onclick="openBook(${book.id})">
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
 document.getElementById(id).classList.add('active');
 if(button){
  document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
  button.classList.add('active');
 }
 window.scrollTo({top:0,behavior:'smooth'});
}

function searchBooks(){
 const q=(document.getElementById('searchInput')?.value||'').trim().toLowerCase();
 const found=books.filter(b=>(b.title+' '+b.author+' '+b.genre).toLowerCase().includes(q));
 document.getElementById('searchResults').innerHTML=found.length
  ? found.map(bookCard).join('')
  : '<p class="muted">کتابی با این مشخصات پیدا نشد.</p>';
}

function openBook(id){
 const b=books.find(book=>book.id===id);
 if(!b)return;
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
 document.getElementById('chatMessages').innerHTML='<div class="message">سلام! اگر درباره‌ی این کتاب سؤالی داری، پیام بده.</div>';
 showPage('bookDetail');
}

function sendMessage(){
 const input=document.getElementById('chatInput');
 const value=input.value.trim();
 if(!value)return;
 const messages=document.getElementById('chatMessages');
 const msg=document.createElement('div');
 msg.className='message mine';
 msg.textContent=value;
 messages.appendChild(msg);
 input.value='';
 messages.scrollTop=messages.scrollHeight;
 const key='booka-chat-'+document.getElementById('detailTitle').textContent;
 const old=JSON.parse(localStorage.getItem(key)||'[]');
 old.push(value);
 localStorage.setItem(key,JSON.stringify(old));
}

function editProfile(){
 const current=document.getElementById('profileName').textContent;
 const name=prompt('نام نمایشی جدیدت رو بنویس:',current);
 if(name && name.trim()){
  document.getElementById('profileName').textContent=name.trim();
  localStorage.setItem('booka-profile-name',name.trim());
 }
}

const savedName=localStorage.getItem('booka-profile-name');
if(savedName)document.getElementById('profileName').textContent=savedName;

renderBooks();
</script>
</body>
</html>
