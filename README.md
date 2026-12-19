<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  </title>HAPPY BIRTHDAY MY LOVE </title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Tahoma, sans-serif;
      background: linear-gradient(135deg, #ffe4ec, #fff6e5);
      color: #4a2c3d;
      overflow: hidden;
      padding: 20px;
    }
    .card {
      background: rgba(255, 255, 255, 0.9);
      border-radius: 24px;
      padding: 40px 28px;
      max-width: 460px;
      width: 100%;
      text-align: center;
      box-shadow: 0 18px 40px rgba(214, 93, 134, 0.18);
      position: relative;
      z-index: 2;
    }
    .emoji {
      font-size: 56px;
      margin-bottom: 12px;
      display: inline-block;
      animation: bounce 1.8s infinite;
    }
    h1 {
      font-size: 28px;
      color: #d6336c;
      margin-bottom: 10px;
    }
    p {
      font-size: 16px;
      line-height: 1.7;
      margin-bottom: 24px;
      color: #6b4c5e;
    }
    button {
      background: linear-gradient(135deg, #ff6b9d, #d6336c);
      color: #fff;
      border: none;
      padding: 12px 26px;
      font-size: 16px;
      border-radius: 999px;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(214, 51, 108, 0.28);
      transition: transform 0.2s ease;
    }
    button:active { transform: scale(0.96); }
    #wish {
      display: none;
      margin-top: 20px;
      padding: 14px;
      border-radius: 14px;
      background: #fff0f6;
      color: #a61e4d;
      font-weight: 600;
      line-height: 1.7;
    }
    .confetti {
      position: fixed;
      top: -12px;
      width: 10px;
      height: 14px;
      border-radius: 3px;
      opacity: 0.9;
      animation: fall linear forwards;
      z-index: 1;
    }
    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    @keyframes fall {
      to {
        transform: translateY(105vh) rotate(540deg);
        opacity: 0.2;
      }
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="emoji">🎂</div>
    <h1> كل عام وأنتِ بخير فهودي !</h1>
    <p>
      يوم ميلاد سعيد مليء بالفرح، الضحك، وتحقيق كل الأمنيات الجميلة.
    </p>
    <button onclick="celebrate()">press here ✨</button>
    <div id="wish">
      أتمنى لكِ سنة جديدة كلها توفيق وسعادة وأيام حلوة تشبه قلبك 💖
    </div>
  </div>

  <script>
    function celebrate() {
      document.getElementById("wish").style.display = "block";
      const colors = ["#ff6b9d", "#ffd43b", "#74c0fc", "#b197fc", "#63e6be"];
      for (let i = 0; i < 45; i++) {
        const c = document.createElement("div");
        c.className = "confetti";
        c.style.left = Math.random() * 100 + "vw";
        c.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
        c.style.animationDuration = (Math.random() * 2 + 2.2) + "s";
        document.body.appendChild(c);
        setTimeout(() => c.remove(), 4500);
      }
    }
  </script>
</body>
</html>
