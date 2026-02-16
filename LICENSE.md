<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>رونمایی سایت خلاقانه گنگ</title>
<style>
  body, html {
    margin: 0;
    height: 100%;
    overflow: hidden;
    font-family: 'Roboto', sans-serif;
    background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
    color: #fff;
  }

  /* لایه‌های پس‌زمینه پارالاکس */
  .layer {
    position: absolute;
    width: 200%;
    height: 200%;
    top: -50%;
    left: -50%;
    background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
    animation: moveLayer 20s linear infinite;
  }

  .layer:nth-child(2) { animation-duration: 25s; }
  .layer:nth-child(3) { animation-duration: 30s; }

  @keyframes moveLayer {
    0% { transform: translate(0,0) rotate(0deg); }
    100% { transform: translate(50%,50%) rotate(360deg); }
  }

  /* متن مرکزی */
  .intro {
    position: relative;
    z-index: 10;
    text-align: center;
    top: 40%;
    transform: translateY(-50%);
  }

  .intro h1 {
    font-size: 4em;
    margin: 0;
    opacity: 0;
    animation: fadeInUp 2s forwards 0.5s;
  }

  .intro p {
    font-size: 1.5em;
    margin-top: 20px;
    opacity: 0;
    animation: fadeInUp 2s forwards 1.5s;
  }

  /* دکمه شروع */
  .intro a {
    display: inline-block;
    margin-top: 40px;
    padding: 15px 40px;
    background: rgba(255,255,255,0.2);
    color: #fff;
    border-radius: 12px;
    text-decoration: none;
    font-weight: bold;
    opacity: 0;
    animation: fadeInUp 2s forwards 2.5s;
    transition: 0.4s;
  }

  .intro a:hover {
    background: rgba(255,255,255,0.5);
    transform: scale(1.1);
  }

  @keyframes fadeInUp {
    0% { opacity: 0; transform: translateY(30px); }
    100% { opacity: 1; transform: translateY(0); }
  }

  /* افکت محو شدن بعد از 10 ثانیه */
  @keyframes fadeOutAll {
    0% { opacity: 1; }
    90% { opacity: 1; }
    100% { opacity: 0; }
  }
  .fade-out {
    animation: fadeOutAll 2s forwards 10s;
  }
</style>
</head>
<body>

<div class="layer"></div>
<div class="layer"></div>
<div class="layer"></div>

<div class="intro fade-out">
  <h1>سایت خلاقانه گنگ</h1>
  <p>مدرن، جذاب و تحت کنترل کامل شما</p>
  <a href="#main">شروع کنید</a>
</div>

</body>
</html>
