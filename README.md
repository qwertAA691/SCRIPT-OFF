<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Secret Panel</title>
  <style id="theme-style">
    /* ==== БАЗА (темная) ==== */
    body {
      margin: 0;
      font-family: "Segoe UI", Arial, sans-serif;
      background: #0a0a0f;
      color: #e0e0e0;
    }
    .container {
      max-width: 520px;
      margin: 60px auto;
      padding: 30px;
      background: rgba(20,20,30,0.95);
      border-radius: 14px;
      border: 1px solid #222;
      text-align: center;
      box-shadow: 0 0 25px rgba(0, 255, 200, 0.15);
      animation: fadeIn 0.8s ease;
    }
    h1 {
      margin-bottom: 20px;
      font-size: 22px;
    }
    input, button, select {
      width: 100%;
      padding: 12px;
      margin: 10px 0;
      border-radius: 8px;
      border: 1px solid #333;
      background: #111;
      color: #e0e0e0;
      font-size: 15px;
      transition: all 0.3s ease;
    }
    input:focus, select:focus {
      outline: none;
    }
    button {
      cursor: pointer;
      font-weight: bold;
    }
    .hidden { display: none; }
    .error { color: #ff5555; margin-top: 10px; }
    .status {
      margin-top: 15px;
      padding: 10px;
      border-radius: 8px;
      background: #111;
      font-size: 14px;
    }
    .session {
      background: #141422;
      padding: 8px;
      margin: 6px 0;
      border-radius: 6px;
      font-size: 13px;
      border: 1px solid #222;
      animation: fadeIn 0.5s ease;
    }
    @keyframes fadeIn {
      from {opacity:0; transform: translateY(10px);}
      to {opacity:1; transform: translateY(0);}
    }
  </style>
</head>
<body>
  <div class="container">

    <!-- Вход -->
    <div id="loginPage">
      <h1>🔒 Вход</h1>
      <input type="password" id="password" placeholder="Введите пароль">
      <button onclick="login()">Войти</button>
      <p id="loginError" class="error"></p>
    </div>

    <!-- Главное меню -->
    <div id="menuPage" class="hidden">
      <h1>📂 Главное меню</h1>
      <button onclick="showPage('activationPage')">⚡ Активировать сессию</button>
      <button onclick="showPage('interfacePage')">🎨 Интерфейс</button>
      <button onclick="window.open('https://t.me/+aaDc8uk7AZRiMGE0','_blank')">📢 Наш канал</button>
      <button onclick="showPage('supportPage')">🧑‍💻 Поддержка</button>
      <button onclick="logout()">🚪 Выйти</button>
    </div>

    <!-- Активация -->
    <div id="activationPage" class="hidden">
      <h1>⚡ Сессия</h1>
      <button onclick="showPage('configPage')">Активировать</button>
      <button onclick="deactivateSession()">⛔ Деактивировать</button>
      <div class="status">Статус: <span id="sessionStatus">Не активирована</span></div>
      <h3 style="margin-top:20px;">Прошлые сессии:</h3>
      <div id="pastSessions"></div>
      <button onclick="showPage('menuPage')">⬅ Назад</button>
    </div>

    <!-- Конфигурация -->
    <div id="configPage" class="hidden">
      <h1>⚙️ Настройка</h1>
      <label>Интервал проверок (секунды):</label>
      <input type="number" id="interval" placeholder="например 60">

      <label>Рандомное время от (секунды):</label>
      <input type="number" id="randFrom" placeholder="от">

      <label>Рандомное время до (секунды):</label>
      <input type="number" id="randTo" placeholder="до">

      <button onclick="activateSession()">✅ Активировать</button>
      <button onclick="showPage('activationPage')">⬅ Назад</button>
    </div>

    <!-- Интерфейс -->
    <div id="interfacePage" class="hidden">
      <h1>🎨 Интерфейс</h1>
      <select id="themeSelect">
        <option value="default">Обычный</option>
        <option value="neon-cyan">Неон бирюзовый</option>
        <option value="neon-pink">Неон розовый</option>
        <option value="neon-blue">Неон синий</option>
      </select>
      <button onclick="applyTheme()">Применить</button>
      <button onclick="showPage('menuPage')">⬅ Назад</button>
    </div>

    <!-- Поддержка -->
    <div id="supportPage" class="hidden">
      <h1>🧑‍💻 Поддержка</h1>
      <p>@lartemi7</p>
      <p>@arh_h</p>
      <p>@juilly</p>
      <button onclick="showPage('menuPage')">⬅ Назад</button>
    </div>

  </div>

  <script>
    const PASSWORD = "SOSISKA";

    function showPage(id){
      ["loginPage","menuPage","activationPage","configPage","supportPage","interfacePage"].forEach(p=>{
        document.getElementById(p).classList.add("hidden");
      });
      document.getElementById(id).classList.remove("hidden");
    }

    function login(){
      const val=document.getElementById("password").value;
      if(val===PASSWORD){
        localStorage.setItem("auth","true");
        showPage("menuPage");
      } else {
        document.getElementById("loginError").textContent="Неверный пароль!";
      }
    }

    function logout(){
      localStorage.removeItem("auth");
      showPage("loginPage");
    }

    function activateSession(){
      const interval=document.getElementById("interval").value;
      const randFrom=document.getElementById("randFrom").value;
      const randTo=document.getElementById("randTo").value;

      if(!interval){ alert("Введите интервал!"); return; }

      const session={
        time:new Date().toLocaleString(),
        interval:interval,
        from:randFrom,
        to:randTo
      };

      localStorage.setItem("sessionStatus","Активирована");
      let past=JSON.parse(localStorage.getItem("pastSessions")||"[]");
      past.push(session);
      localStorage.setItem("pastSessions",JSON.stringify(past));

      document.getElementById("sessionStatus").textContent="Активирована";
      alert("Сессия активирована!");
      showPastSessions();
      showPage("activationPage");
    }

    function deactivateSession(){
      localStorage.setItem("sessionStatus","Не активирована");
      document.getElementById("sessionStatus").textContent="Не активирована";
      alert("Сессия деактивирована!");
    }

    function showPastSessions(){
      const container=document.getElementById("pastSessions");
      container.innerHTML="";
      let past=JSON.parse(localStorage.getItem("pastSessions")||"[]");
      past.slice(-5).forEach(s=>{
        const div=document.createElement("div");
        div.className="session";
        div.textContent=`${s.time} | интервал: ${s.interval}с | от ${s.from || "-"} до ${s.to || "-"}`;
        container.appendChild(div);
      });
    }

    function applyTheme(){
      const theme=document.getElementById("themeSelect").value;
      localStorage.setItem("theme",theme);
      loadTheme();
      alert("Тема применена!");
    }

    function loadTheme(){
      const theme=localStorage.getItem("theme")||"default";
      const style=document.getElementById("theme-style");
      if(theme==="default"){
        style.innerHTML=style.innerHTML.replace(/.*/, ""); // сброс
        location.reload(); // перезагрузка чтобы вернуть базовый стиль
      } else if(theme==="neon-cyan"){
        style.innerHTML+=`
          h1, button { color:#00ffc8; text-shadow:0 0 6px rgba(0,255,200,0.7);}
          button {border:1px solid #00ffc8; box-shadow:0 0 10px rgba(0,255,200,0.4);}
          button:hover {background:#0f0f1a; box-shadow:0 0 15px rgba(0,255,200,0.7);}
        `;
      } else if(theme==="neon-pink"){
        style.innerHTML+=`
          h1, button { color:#ff3ec9; text-shadow:0 0 6px rgba(255,62,201,0.7);}
          button {border:1px solid #ff3ec9; box-shadow:0 0 10px rgba(255,62,201,0.4);}
          button:hover {background:#1a0f1a; box-shadow:0 0 15px rgba(255,62,201,0.7);}
        `;
      } else if(theme==="neon-blue"){
        style.innerHTML+=`
          h1, button { color:#3ecbff; text-shadow:0 0 6px rgba(62,203,255,0.7);}
          button {border:1px solid #3ecbff; box-shadow:0 0 10px rgba(62,203,255,0.4);}
          button:hover {background:#0f1a2a; box-shadow:0 0 15px rgba(62,203,255,0.7);}
        `;
      }
      document.getElementById("themeSelect").value=theme;
    }

    window.onload=()=>{
      if(localStorage.getItem("auth")==="true") showPage("menuPage");
      else showPage("loginPage");
      document.getElementById("sessionStatus").textContent=localStorage.getItem("sessionStatus")||"Не активирована";
      showPastSessions();
      loadTheme();
    }
  </script>
</body>
</html>
