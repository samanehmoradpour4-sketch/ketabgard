# ketabgard

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>کتاب‌گرد | خرید و فروش کتاب دست دوم</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Tahoma, sans-serif;
  background: #f7f6f3;
  color: #333;
}

header {
  background: white;
  padding: 20px;
  text-align: center;
  border-bottom: 1px solid #eee;
}

header h2 {
  margin: 0;
}

header p {
  color: #888;
  font-size: 13px;
}

main {
  padding: 20px;
  padding-bottom: 90px;
  max-width: 850px;
  margin: auto;
}

.page {
  display: none;
}

.page.active {
  display: block;
}

h3 {
  margin-top: 25px;
}

.search {
  width: 100%;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 12px;
  font-size: 15px;
  margin: 15px 0;
}

.books {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
}

.book {
  background: white;
  padding: 12px;
  border-radius: 14px;
  border: 1px solid #eee;
}

.cover {
  height: 145px;
  background: #e9e5dc;
  border-radius: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 55px;
}

.book h4 {
  margin: 12px 0 6px;
}

.book p {
  font-size: 12px;
  color: #777;
}

.price {
  color: #55745c;
  font-weight: bold;
  font-size: 14px;
}

.status {
  display: inline-block;
  background: #edf3ed;
  color: #55745c;
  padding: 6px 9px;
  border-radius: 7px;
  font-size: 11px;
}

.group {
  background: white;
  border-radius: 14px;
  padding: 17px;
  margin: 12px 0;
  border: 1px solid #eee;
}

.group p {
  color: #777;
  font-size: 13px;
}

nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: white;
  display: flex;
  justify-content: space-around;
  padding: 12px 5px;
  border-top: 1px solid #eee;
}

nav button {
  background: none;
  border: none;
  font-family: inherit;
  color: #888;
  font-size: 13px;
  cursor: pointer;
}

nav button.selected {
  color: #55745c;
  font-weight: bold;
}

.empty {
  color: #888;
  font-size: 14px;
  text-align: center;
  padding: 25px;
}
</style>
</head>

<body>

<header>
  <h2>📚 کتاب‌گرد</h2>
  <p>کتاب‌های تازه، از کتابخانه‌های دیگران</p>
</header>

<main>

<!-- صفحه جستجو -->
<section id="searchPage" class="page active">
  <h3>دنبال چه کتابی می‌گردی؟ 🔎</h3>

  <input
    class="search"
    id="searchInput"
    placeholder="نام کتاب یا نویسنده را جستجو کن..."
    oninput="searchBooks()"
  >

  <h3>کتاب‌های پیشنهادی</h3>
  <div class="books" id="searchBooks"></div>
</section>

<!-- صفحه خانه -->
<section id="homePage" class="page">
  <h3>🏠 کتاب‌های موجود برای فروش</h3>
  <div class="books" id="sellingBooks"></div>

  <h3>🛍️ کتاب‌های خریداری‌شده</h3>
  <div class="books" id="boughtBooks"></div>
</section>

<!-- صفحه گروه ها -->
<section id="groupsPage" class="page">
  <h3>👥 گروه‌های کتاب‌فروشی</h3>
  <p>گروه فروشندگان مورد علاقه‌ات را پیدا کن.</p>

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

</main>

<!-- منوی پایین سایت -->
<nav>
  <button onclick="showPage('searchPage', this)" class="selected">
    🔎 جستجو
  </button>

  <button onclick="showPage('homePage', this)">
    🏠 خانه
  </button>

  <button onclick="showPage('groupsPage', this)">
    👥 گروه‌ها
  </button>
</nav>

<script>

const books = [
  {
    name: "ملت عشق",
    author: "الیف شافاک",
    price: "۱۸۰٬۰۰۰ تومان",
    seller: "کتابخانه سارا",
    status: "فروش",
    emoji: "📕"
  },
  {
    name: "شازده کوچولو",
    author: "آنتوان دوسنت اگزوپری",
    price: "۹۰٬۰۰۰ تومان",
    seller: "مینا",
    status: "فروش",
    emoji: "📘"
  },
  {
    name: "کتابخانه نیمه شب",
    author: "مت هیگ",
    price: "۱۵۰٬۰۰۰ تومان",
    seller: "کتاب‌های من",
    status: "فروش",
    emoji: "📗"
  },
  {
    name: "غرور و تعصب",
    author: "جین آستن",
    price: "۱۲۰٬۰۰۰ تومان",
    seller: "نگار",
    status: "خرید",
    emoji: "📙"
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
      <p><span class="status">${
        book.status === "فروش" ? "موجود برای فروش" : "خریداری شده"
      }</span></p>
    </div>
  `;
}

function showBooks() {
  document.getElementById("searchBooks").innerHTML =
    books.filter(b => b.status === "فروش").map(bookCard).join("");

  document.getElementById("sellingBooks").innerHTML =
    books.filter(b => b.status === "فروش").map(bookCard).join("");

  document.getElementById("boughtBooks").innerHTML =
    books.filter(b => b.status === "خرید").map(bookCard).join("");
}

function searchBooks() {
  const value = document.getElementById("searchInput").value.trim();

  const results = books.filter(book =>
    book.status === "فروش" &&
    (book.name.includes(value) || book.author.includes(value))
  );

  document.getElementById("searchBooks").innerHTML =
    results.length
      ? results.map(bookCard).join("")
      : '<p class="empty">کتابی پیدا نشد!</p>';
}

function showPage(id, button) {
  document.querySelectorAll(".page").forEach(page => {
    page.classList.remove("active");
  });

  document.getElementById(id).classList.add("active");

  document.querySelectorAll("nav button").forEach(btn => {
    btn.classList.remove("selected");
  });

  button.classList.add("selected");
}

showBooks();

</script>

</body>
</html>
