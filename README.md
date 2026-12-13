
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>کتاب‌گرد | بازار کتاب‌های دست دوم</title>

<style>
* { box-sizing: border-box; }

:root {
  --brown: #6b4632;
  --coffee: #a77b5b;
  --cream: #e9dcc9;
  --light: #f8f5ef;
  --white: #ffffff;
  --text: #49382e;
}

body {
  margin: 0;
  font-family: Tahoma, sans-serif;
  background: var(--light);
  color: var(--text);
}

header {
  background: var(--white);
  padding: 20px;
  border-bottom: 1px solid var(--cream);
}

.brand {
  text-align: center;
  font-size: 23px;
  font-weight: bold;
  color: var(--brown);
}

.subtitle {
  text-align: center;
  font-size: 12px;
  color: var(--coffee);
  margin-top: 8px;
}

main {
  max-width: 850px;
  margin: auto;
  padding: 20px;
  padding-bottom: 100px;
}

.page { display: none; }
.page.active { display: block; }

h3 {
  color: var(--brown);
  font-size: 18px;
  margin: 22px 0 15px;
}

.search {
  width: 100%;
  padding: 16px;
  border: 1px solid var(--cream);
  border-radius: 14px;
  background: white;
  font-size: 14px;
  font-family: inherit;
  outline-color: var(--coffee);
}

.books {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
}

.book {
  background: white;
  padding: 11px;
  border: 1px solid #eee5da;
  border-radius: 15px;
}

.cover {
  height: 145px;
  background: var(--cream);
  border-radius: 11px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 53px;
}

.book h4 {
  font-size: 14px;
  margin: 12px 0 7px;
}

.book p {
  font-size: 11px;
  color: #917c6c;
  line-height: 1.8;
}

.price {
  color: var(--brown);
  font-weight: bold;
  font-size: 13px;
  margin-top: 8px;
}

.status {
  display: inline-block;
  background: #f3eadf;
  color: var(--brown);
  padding: 6px 9px;
  border-radius: 7px;
  font-size: 10px;
  margin-top: 7px;
}

.group {
  background: white;
  border: 1px solid #eee5da;
  border-radius: 15px;
  padding: 17px;
  margin: 12px 0;
}

.group h4 { color: var(--brown); }

.group p {
  color: #917c6c;
  font-size: 12px;
}

.profile-card {
  background: #e9dcc9;
  border-radius: 20px;
  text-align: center;
  padding: 28px 15px;
}

.avatar {
  width: 85px;
  height: 85px;
  background: #fffaf3;
  border-radius: 50%;
  margin: auto;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 38px;
}

.profile-card h3 { margin-bottom: 5px; }

.profile-card p {
  color: #80634e;
  font-size: 12px;
}

.profile-options {
  display: grid;
  gap: 13px;
  margin-top: 22px;
}

.profile-button {
  background: white;
  border: 1px solid #eadfd1;
  padding: 19px;
  border-radius: 14px;
  text-align: right;
  font-family: inherit;
  font-size: 14px;
  color: var(--brown);
  cursor: pointer;
}

.profile-button.active {
  background: var(--brown);
  color: white;
}

.profile-button span {
  display: block;
  font-size: 11px;
  margin-top: 7px;
  opacity: .8;
}

.empty {
  color: #917c6c;
  font-size: 13px;
  text-align: center;
  padding: 25px 10px;
  grid-column: 1 / -1;
}

.back {
  border: none;
  background: none;
  color: var(--brown);
  font-family: inherit;
  cursor: pointer;
  padding: 10px 0;
}

nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: white;
  border-top: 1px solid var(--cream);
  display: flex;
  justify-content: space-around;
  padding: 13px 3px;
  z-index: 10;
}

nav button {
  background: none;
  border: none;
  color: #a28d7b;
  font-family: inherit;
  font-size: 11px;
  cursor: pointer;
  padding: 5px;
}

nav button.selected {
  color: var(--brown);
  font-weight: bold;
}

nav button span {
  display: block;
  font-size: 19px;
  margin-bottom: 5px;
}

</style>
</head>

<body>

<header>
  <div class="brand">📚 کتاب‌گرد</div>
  <div class="subtitle">کتاب‌های تازه، از کتابخانه‌های دیگران</div>
</header>

<main>

<!-- جستجو -->
<section id="searchPage" class="page active">

  <h3>دنبال چه کتابی می‌گردی؟ 🔎</h3>

  <input
    class="search"
    id="searchInput"
    placeholder="نام کتاب یا نویسنده..."
    oninput="searchBooks()"
  >

  <h3>پیشنهادهای کتاب‌گرد</h3>
  <div class="books" id="searchBooks"></div>

</section>

<!-- خانه -->
<section id="homePage" class="page">

  <h3>🏠 کتاب‌های موجود برای فروش</h3>

  <div class="books" id="sellingBooks"></div>

</section>

<!-- گروه ها -->
<section id="groupsPage" class="page">

  <h3>👥 گروه‌های کتاب‌فروشی</h3>

  <p style="font-size:13px;color:#917c6c">
    گروه فروشندگان مورد علاقه‌ات را پیدا کن.
  </p>

  <div class="group">
    <h4>📚 کتابخانه کوچک من</h4>
    <p>فروش کتاب‌های داستانی و رمان</p>
    <span class="status">گروه فروشنده</span>
  </div>

  <div class="group">
    <h4>🌿 دنیای فانتزی</h4>
    <p>کتاب‌های فانتزی و تخیلی</p>
    <span class="status">گروه فروشنده</span>
  </div>

  <div class="group">
    <h4>📖 کتاب‌های من</h4>
    <p>کتاب‌های خوانده‌شده و دست دوم</p>
    <span class="status">گروه فروشنده</span>
  </div>

</section>

<!-- پروفایل -->
<section id="profilePage" class="page">

  <div class="profile-card">
    <div class="avatar">👤</div>
    <h3>پروفایل من</h3>
    <p>به کتاب‌گرد خوش آمدی!</p>
  </div>

  <h3>📚 کتابخانه من</h3>

  <div class="profile-options">

    <button class="profile-button"
      onclick="showProfileBooks('bought',this)">
      🛍️ کتاب‌هایی که خریدم
      <span>مشاهده کتاب‌های خریداری‌شده</span>
    </button>

    <button class="profile-button"
      onclick="showProfileBooks('sold',this)">
      📦 کتاب‌هایی که فروختم
      <span>مشاهده کتاب‌های فروخته‌شده</span>
    </button>

  </div>

  <div id="profileResults" style="display:none">

    <button class="back" onclick="closeProfileBooks()">
      ← بازگشت به پروفایل
    </button>

    <h3 id="profileTitle"></h3>
    <div class="books" id="profileBooks"></div>

  </div>

</section>

</main>

<!-- منوی پایین -->
<nav>

  <button class="selected"
    onclick="showPage('searchPage',this)">
    <span>🔎</span>
    جستجو
  </button>

  <button onclick="showPage('homePage',this)">
    <span>🏠</span>
    خانه
  </button>

  <button onclick="showPage('groupsPage',this)">
    <span>👥</span>
    گروه‌ها
  </button>

  <button onclick="showPage('profilePage',this)">
    <span>👤</span>
    پروفایل
  </button>

</nav>

<script>

const books = [
  {
    name:"ملت عشق",
    author:"الیف شافاک",
    price:"۱۸۰٬۰۰۰ تومان",
    seller:"سارا",
    status:"selling",
    emoji:"📕"
  },
  {
    name:"شازده کوچولو",
    author:"آنتوان دوسنت اگزوپری",
    price:"۹۰٬۰۰۰ تومان",
    seller:"مینا",
    status:"selling",
    emoji:"📘"
  },
  {
    name:"کتابخانه نیمه شب",
    author:"مت هیگ",
    price:"۱۵۰٬۰۰۰ تومان",
    seller:"نگار",
    status:"selling",
    emoji:"📗"
  },
  {
    name:"غرور و تعصب",
    author:"جین آستن",
    price:"۱۲۰٬۰۰۰ تومان",
    seller:"سارا",
    status:"bought",
    emoji:"📙"
  }
];

const boughtBooks = [
  books[3]
];

const soldBooks = [
  {
    name:"شازده کوچولو",
    author:"آنتوان دوسنت اگزوپری",
    price:"۷۰٬۰۰۰ تومان",
    seller:"من",
    status:"sold",
    emoji:"📘"
  }
];

function bookCard(book) {
  return `
    <div class="book">
      <div class="cover">${book.emoji}</div>
      <h4>${book.name}</h4>
      <p>${book.author}</p>
      <p>فروشنده: ${book.seller}</p>
      <div class="price">${book.price}</div>
      <span class="status">${
        book.status === "selling" ? "موجود برای فروش" :
        book.status === "bought" ? "خریداری شده" :
        "فروخته شده"
      }</span>
    </div>
  `;
}

function showBooks() {
  document.getElementById("searchBooks").innerHTML =
    books.filter(b => b.status === "selling")
    .map(bookCard).join("");

  document.getElementById("sellingBooks").innerHTML =
    books.filter(b => b.status === "selling")
    .map(bookCard).join("");
}

function searchBooks() {
  const value = document.getElementById("searchInput").value.trim();

  const results = books.filter(b =>
    b.status === "selling" &&
    (b.name.includes(value) || b.author.includes(value))
  );

  document.getElementById("searchBooks").innerHTML =
    results.length
    ? results.map(bookCard).join("")
    : '<div class="empty">کتابی پیدا نشد!</div>';
}

function showPage(id,button) {
  document.querySelectorAll(".page").forEach(p =>
    p.classList.remove("active")
  );

  document.getElementById(id).classList.add("active");

  document.querySelectorAll("nav button").forEach(b =>
    b.classList.remove("selected")
  );

  button.classList.add("selected");
}

function showProfileBooks(type,button) {
  document.querySelectorAll(".profile-button").forEach(b =>
    b.classList.remove("active")
  );

  button.classList.add("active");

  document.getElementById("profileResults").style.display = "block";

  const list = type === "bought" ? boughtBooks : soldBooks;

  document.getElementById("profileTitle").textContent =
    type === "bought" ? "کتاب‌هایی که خریدم" : "کتاب‌هایی که فروختم";

  document.getElementById("profileBooks").innerHTML =
    list.length
    ? list.map(bookCard).join("")
    : '<div class="empty">هنوز کتابی در این قسمت وجود ندارد.</div>';
}

function closeProfileBooks() {
  document.getElementById("profileResults").style.display = "none";

  document.querySelectorAll(".profile-button").forEach(b =>
    b.classList.remove("active")
  );
}

showBooks();

</script>

</body>
</html>

