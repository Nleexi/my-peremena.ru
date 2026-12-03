<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Моя перемена — школьное медиа</title>
<style>
  :root {
    --blue: #1d4ed8;
    --blue-dark: #1e3a8a;
    --blue-light: #eaf1ff;
    --text: #1b2437;
    --muted: #5b6785;
    --line: #d8e2f5;
    --bg: #ffffff;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body { font-family: "Segoe UI", Roboto, Arial, sans-serif; color: var(--text); background: var(--bg); line-height: 1.6; }
  a { color: inherit; text-decoration: none; }
  .wrap { max-width: 1080px; margin: 0 auto; padding: 0 20px; }

  header { background: var(--bg); border-bottom: 3px solid var(--blue); position: sticky; top: 0; z-index: 10; }
  .bar { display: flex; align-items: center; justify-content: space-between; padding: 14px 0; flex-wrap: wrap; gap: 10px; }
  .logo { font-size: 26px; font-weight: 800; color: var(--blue); letter-spacing: -0.5px; }
  .logo span { color: var(--blue-dark); }
  nav { display: flex; gap: 22px; flex-wrap: wrap; }
  nav a { font-weight: 600; color: var(--muted); padding: 4px 0; border-bottom: 2px solid transparent; }
  nav a:hover { color: var(--blue); border-color: var(--blue); }

  .hero { background: linear-gradient(135deg, var(--blue-dark), var(--blue)); color: #fff; padding: 56px 0; }
  .hero h1 { font-size: 38px; line-height: 1.2; max-width: 680px; }
  .hero p { margin-top: 14px; max-width: 560px; opacity: .9; font-size: 18px; }
  .hero .btn { display: inline-block; margin-top: 24px; background: #fff; color: var(--blue); font-weight: 700; padding: 11px 24px; border-radius: 8px; }

  section { padding: 48px 0; }
  h2 { font-size: 28px; color: var(--blue-dark); margin-bottom: 24px; padding-left: 14px; border-left: 5px solid var(--blue); }

  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 22px; }
  .card { border: 1px solid var(--line); border-radius: 12px; overflow: hidden; background: #fff; transition: box-shadow .2s, transform .2s; }
  .card:hover { box-shadow: 0 8px 22px rgba(29,78,216,.15); transform: translateY(-3px); }
  .thumb { height: 150px; background: linear-gradient(135deg, #bcd3ff, var(--blue-light)); display: flex; align-items: center; justify-content: center; font-size: 44px; }
  .card-body { padding: 18px; }
  .tag { display: inline-block; font-size: 12px; font-weight: 700; color: var(--blue); background: var(--blue-light); padding: 3px 10px; border-radius: 20px; margin-bottom: 10px; }
  .card h3 { font-size: 18px; line-height: 1.35; margin-bottom: 8px; }
  .card p { color: var(--muted); font-size: 15px; }
  .date { display: block; margin-top: 12px; font-size: 13px; color: var(--muted); }

  .alt { background: var(--blue-light); }
  .about { max-width: 720px; font-size: 17px; }
  .team { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 20px; margin-top: 8px; }
  .member { background: #fff; border: 1px solid var(--line); border-radius: 12px; padding: 22px; text-align: center; }
  .avatar { width: 76px; height: 76px; border-radius: 50%; background: var(--blue); color: #fff; font-size: 30px; font-weight: 700; display: flex; align-items: center; justify-content: center; margin: 0 auto 12px; }
  .member b { display: block; }
  .member span { color: var(--muted); font-size: 14px; }

  form { max-width: 520px; display: grid; gap: 12px; }
  input, textarea { font: inherit; padding: 11px 14px; border: 1px solid var(--line); border-radius: 8px; width: 100%; }
  input:focus, textarea:focus { outline: 2px solid var(--blue); border-color: transparent; }
  button { font: inherit; font-weight: 700; background: var(--blue); color: #fff; border: 0; padding: 12px; border-radius: 8px; cursor: pointer; }
  button:hover { background: var(--blue-dark); }
  #msg { color: var(--blue); font-weight: 600; min-height: 22px; }

  footer { background: var(--blue-dark); color: #cfdcff; padding: 28px 0; text-align: center; font-size: 14px; }
  footer b { color: #fff; }

  @media (max-width: 600px) { .hero h1 { font-size: 28px; } nav { gap: 14px; } }
</style>
</head>
<body>

<header>
  <div class="wrap bar">
    <a href="#top" class="logo">Моя <span>перемена</span></a>
    <nav>
      <a href="#news">Новости</a>
      <a href="#about">О нас</a>
      <a href="#team">Редакция</a>
      <a href="#contacts">Контакты</a>
    </nav>
  </div>
</header>

<div class="hero" id="top">
  <div class="wrap">
    <h1>Всё самое интересное — в одной перемене</h1>
    <p>Школьное медиа: новости, события, интервью и истории от ребят и для ребят.</p>
    <a class="btn" href="#news">Читать новости</a>
  </div>
</div>

<section id="news">
  <div class="wrap">
    <h2>Свежие новости</h2>
    <div class="grid" id="newsGrid"></div>
  </div>
</section>

<section class="alt" id="about">
  <div class="wrap">
    <h2>О нас</h2>
    <p class="about">«Моя перемена» — это медиа, где каждый может рассказать о том, что происходит вокруг. Мы пишем о событиях, достижениях, школьной жизни и интересных людях. Наша цель — честно, ярко и вовремя рассказывать о главном.</p>
  </div>
</section>

<section id="team">
  <div class="wrap">
    <h2>Редакция</h2>
    <div class="team">
      <div class="member"><div class="avatar">А</div><b>Имя Фамилия</b><span>Главный редактор</span></div>
      <div class="member"><div class="avatar">Б</div><b>Имя Фамилия</b><span>Корреспондент</span></div>
      <div class="member"><div class="avatar">В</div><b>Имя Фамилия</b><span>Фотограф</span></div>
      <div class="member"><div class="avatar">Г</div><b>Имя Фамилия</b><span>Дизайнер</span></div>
    </div>
  </div>
</section>

<section class="alt" id="contacts">
  <div class="wrap">
    <h2>Напишите нам</h2>
    <form id="contactForm">
      <input type="text" placeholder="Ваше имя" required>
      <input type="email" placeholder="Email" required>
      <textarea rows="4" placeholder="Сообщение или идея для новости" required></textarea>
      <button type="submit">Отправить</button>
      <div id="msg"></div>
    </form>
  </div>
</section>

<footer>
  <div class="wrap">
    <p><b>Моя перемена</b> · школьное медиа</p>
    <p>© <span id="year"></span> Все права защищены</p>
  </div>
</footer>

<script>
  // Новости: пока хранятся здесь. Позже их можно будет добавлять через вход для администратора.
  const news = [
    { tag: "Школа", icon: "🏫", title: "Заголовок первой новости", text: "Короткое описание новости: что произошло, где и когда.", date: "2026-12-01" },
    { tag: "События", icon: "🎉", title: "Заголовок второй новости", text: "Короткое описание новости: что произошло, где и когда.", date: "2026-11-28" },
    { tag: "Достижения", icon: "🏆", title: "Заголовок третьей новости", text: "Короткое описание новости: что произошло, где и когда.", date: "2026-11-25" },
    { tag: "Интервью", icon: "🎤", title: "Заголовок четвёртой новости", text: "Короткое описание новости: что произошло, где и когда.", date: "2026-11-20" }
  ];

  const grid = document.getElementById("newsGrid");
  news.forEach(n => {
    const d = new Date(n.date).toLocaleDateString("ru-RU", { day: "numeric", month: "long", year: "numeric" });
    const el = document.createElement("article");
    el.className = "card";
    el.innerHTML = `<div class="thumb">${n.icon}</div>
      <div class="card-body">
        <span class="tag">${n.tag}</span>
        <h3>${n.title}</h3>
        <p>${n.text}</p>
        <span class="date">${d}</span>
      </div>`;
    grid.appendChild(el);
  });

  document.getElementById("year").textContent = new Date().getFullYear();

  document.getElementById("contactForm").addEventListener("submit", e => {
    e.preventDefault();
    document.getElementById("msg").textContent = "Спасибо! Сообщение отправлено.";
    e.target.reset();
  });
</script>
</body>
</html>
