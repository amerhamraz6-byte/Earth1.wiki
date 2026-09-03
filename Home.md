<!doctype html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>3D Earth Visualization | Explore Our Planet</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"
      rel="stylesheet"
    />
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #0c2461, #1e3799);
        color: #fff;
        overflow: hidden;
        height: 100vh;
      }

      /* Overlay */
      #introOverlay {
        position: fixed;
        inset: 0;
        background: rgba(0, 0, 0, 0.85);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 9999;
        backdrop-filter: blur(8px);
        transition: opacity 0.5s ease;
      }

      /* Intro Box - با طراحی زیبا و متقارن */
      .intro-box {
        position: relative;
        width: 750px;
        height: 320px;
        border-radius: 28px;
        background: linear-gradient(
          135deg,
          rgba(10, 30, 70, 0.85),
          rgba(0, 20, 50, 0.9)
        );
        backdrop-filter: blur(20px);
        box-shadow:
          0 0 50px rgba(0, 170, 255, 0.5),
          inset 0 0 60px rgba(255, 255, 255, 0.05);
        overflow: hidden;
        animation: introIn 0.7s cubic-bezier(0.2, 0.9, 0.4, 1.1);
        direction: rtl;
        border: 1px solid rgba(75, 207, 250, 0.3);
      }

      @keyframes introIn {
        from {
          opacity: 0;
          transform: scale(0.85) translateY(30px);
        }
        to {
          opacity: 1;
          transform: scale(1) translateY(0);
        }
      }

      /* Content - راست: متن | چپ: عکس/لوگو */
      .intro-content {
        position: relative;
        z-index: 2;
        height: 100%;
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 0 45px;
        gap: 30px;
      }

      /* سمت راست: متن و شعار */
      .intro-text {
        flex: 1.2;
        text-align: right;
        direction: rtl;
      }

      .intro-text h1 {
        margin: 0;
        font-size: 38px;
        font-weight: 700;
        background: linear-gradient(135deg, #fff, #4bcffa);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        letter-spacing: 1px;
      }

      .intro-text .slogan {
        font-size: 18px;
        margin-top: 12px;
        color: #b8e1fc;
        opacity: 0.9;
        font-weight: 300;
        line-height: 1.5;
      }

      .intro-text .sub {
        font-size: 14px;
        margin-top: 15px;
        color: #7ab3c8;
        border-right: 2px solid #4bcffa;
        padding-right: 12px;
      }

      /* سمت چپ: تصویر */
      .intro-logo {
        flex: 0.8;
        display: flex;
        justify-content: center;
        align-items: center;
      }

      .intro-logo img {
        width: 140px;
        height: 140px;
        border-radius: 35px;
        object-fit: cover;
        box-shadow: 0 0 35px rgba(75, 207, 250, 0.5);
        border: 2px solid rgba(75, 207, 250, 0.4);
        transition: transform 0.3s ease;
      }

      .intro-logo img:hover {
        transform: scale(1.02);
      }

      /* دکمه بستن */
      .close-intro {
        position: absolute;
        top: 14px;
        left: 14px;
        width: 36px;
        height: 36px;
        border-radius: 50%;
        background: rgba(0, 0, 0, 0.6);
        border: 1px solid #4bcffa;
        color: #4bcffa;
        font-size: 22px;
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: 0.3s;
        z-index: 10;
      }

      .close-intro:hover {
        background: #4bcffa;
        color: #0c2461;
        transform: scale(1.1);
        box-shadow: 0 0 20px #4bcffa;
      }

      /* ===== SIDEBAR STYLES - کاملاً اصلاح شده ===== */
      .sidebar {
        position: fixed;
        top: 18px;
        right: 18px;
        height: calc(100vh - 36px);
        width: 60px;
        background: linear-gradient(180deg, #0a1f44, #0c2a5e);
        transition: width 0.35s cubic-bezier(0.4, 0, 0.2, 1);
        overflow: hidden;
        color: #fff;
        border-radius: 20px;
        z-index: 1000;
        box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        backdrop-filter: blur(5px);
      }

      .sidebar.open {
        width: 280px;
      }

      .toggle-btn {
        background: rgba(75, 207, 250, 0.12);
        border: none;
        color: #fff;
        font-size: 24px;
        padding: 18px;
        cursor: pointer;
        width: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: 0.3s;
        border-radius: 20px 20px 0 0;
      }

      .toggle-btn:hover {
        background: rgba(75, 207, 250, 0.3);
      }

      .sidebar ul {
        list-style: none;
        padding: 0;
        margin-top: 10px;
      }

      .sidebar li {
        display: flex;
        align-items: center;
        padding: 14px 18px;
        cursor: pointer;
        transition: all 0.25s;
        border-right: 3px solid transparent;
        gap: 14px;
      }

      .sidebar li:hover {
        background: rgba(75, 207, 250, 0.15);
        border-right-color: #4bcffa;
      }

      .sidebar li.active {
        background: rgba(75, 207, 250, 0.2);
        border-right-color: #4bcffa;
      }

      .sidebar i {
        font-size: 20px;
        width: 28px;
        text-align: center;
        flex-shrink: 0;
      }

      .menu-text {
        font-size: 14px;
        white-space: nowrap;
        opacity: 0;
        visibility: hidden;
        transition:
          opacity 0.25s ease,
          visibility 0.25s ease;
        flex-shrink: 0;
        font-weight: 500;
      }

      .sidebar.open .menu-text {
        opacity: 1;
        visibility: visible;
      }

      /* ===== MAIN EARTH CONTAINER ===== */
      #container {
        position: relative;
        width: 100%;
        height: 100%;
      }

      #earthCanvas {
        display: block;
        width: 100%;
        height: 100%;
      }

      #ui {
        position: absolute;
        bottom: 20px;
        left: 20px;
        z-index: 10;
        background: rgba(0, 0, 0, 0.75);
        backdrop-filter: blur(10px);
        padding: 18px 22px;
        border-radius: 16px;
        max-width: 280px;
        border: 1px solid rgba(75, 207, 250, 0.2);
      }

      #ui h1 {
        margin-bottom: 8px;
        font-size: 18px;
        color: #4bcffa;
      }

      #ui p {
        margin-bottom: 12px;
        line-height: 1.4;
        font-size: 11px;
        color: #dff9fb;
      }

      .controls {
        margin-top: 12px;
      }

      .control-group {
        margin-bottom: 10px;
      }

      label {
        display: block;
        margin-bottom: 5px;
        font-size: 11px;
        color: #aaa;
      }

      input[type="range"] {
        width: 100%;
        cursor: pointer;
        background: #2c3e66;
        height: 3px;
        border-radius: 3px;
      }

      button {
        background: rgba(75, 207, 250, 0.2);
        border: 1px solid #4bcffa;
        color: #4bcffa;
        padding: 6px 12px;
        border-radius: 8px;
        cursor: pointer;
        font-weight: bold;
        margin-top: 8px;
        margin-left: 8px;
        font-size: 11px;
        transition: 0.3s;
      }

      button:hover {
        background: #4bcffa;
        color: #0c2461;
      }

      #instructions {
        position: absolute;
        bottom: 20px;
        right: 90px;
        background: rgba(0, 0, 0, 0.7);
        backdrop-filter: blur(8px);
        padding: 10px 18px;
        border-radius: 12px;
        font-size: 11px;
        border: 1px solid rgba(75, 207, 250, 0.2);
      }

      #instructions h3 {
        color: #4bcffa;
        margin-bottom: 5px;
        font-size: 12px;
      }

      #instructions ul {
        padding-right: 18px;
      }

      #instructions li {
        margin-bottom: 3px;
      }

      #loading {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        font-size: 18px;
        color: #4bcffa;
        z-index: 20;
        background: rgba(0, 0, 0, 0.6);
        padding: 15px 30px;
        border-radius: 50px;
        backdrop-filter: blur(5px);
      }

      @media (max-width: 768px) {
        .intro-box {
          width: 90%;
          height: auto;
          min-height: 240px;
        }
        .intro-content {
          flex-direction: column;
          padding: 30px 20px;
          text-align: center;
        }
        .intro-text {
          text-align: center;
        }
        .intro-text .sub {
          border-right: none;
          padding-right: 0;
        }
        .intro-logo img {
          width: 100px;
          height: 100px;
        }
        #ui {
          padding: 12px 16px;
          max-width: 240px;
        }
        #instructions {
          display: none;
        }
      }
    </style>
  </head>
  <body>
    <!-- INTRO OVERLAY با طراحی جدید: متن در راست، عکس در چپ -->
    <div id="introOverlay">
      <div class="intro-box">
        <button class="close-intro" id="closeIntroBtn">&times;</button>
        <div class="intro-content">
          <!-- سمت راست: متن و شعار -->
          <div class="intro-text">
            <h1>نجات زمین</h1>
            <div class="slogan">نجات زمین | نجات زندگی</div>
            <div class="sub">🌍 کاوش سیاره آبی | حفاظت از آینده</div>
          </div>
          <!-- سمت چپ: تصویر لوگو -->
          <div class="intro-logo">
            <img
              src="./New folder/photo_2022-05-24_15-26-24.jpg"
              alt="Earth Logo"
              onerror="
                this.src =
                  'https://cdn-icons-png.flaticon.com/512/2933/2933245.png'
              "
            />
          </div>
        </div>
      </div>
    </div>

    <!-- SIDEBAR MENU WITH ALL 5 PAGES -->
    <div class="sidebar" id="sidebar">
      <button class="toggle-btn" onclick="toggleSidebar()">
        <i class="fa-solid fa-bars"></i>
      </button>
      <ul>
        <li class="active" onclick="location.href = 'Earth.html'">
          <i class="fa-solid fa-globe"></i>
          <span class="menu-text">🌍 صفحه اصلی | زمین سه‌بعدی</span>
        </li>
        <li onclick="location.href = 'earth1.html'">
          <i class="fa-solid fa-layer-group"></i>
          <span class="menu-text">🏔️ ساختار زمین | از هسته تا پوسته</span>
        </li>
        <li onclick="location.href = 'earth2.html'">
          <i class="fa-solid fa-images"></i>
          <span class="menu-text">📸 آلبوم سیاره آبی</span>
        </li>
        <li onclick="location.href = 'earth3.html'">
          <i class="fa-solid fa-temperature-high"></i>
          <span class="menu-text">🌡️ هشدار زمین | تغییرات اقلیمی</span>
        </li>
        <li onclick="location.href = 'earth4.html'">
          <i class="fa-solid fa-leaf"></i>
          <span class="menu-text">🌿 کشورهای سبز | پیشروان محیط زیست</span>
        </li>
        <li onclick="location.href = 'earth5.html'">
          <i class="fa-solid fa-paw"></i>
          <span class="menu-text">🐾 در آستانه انقراض | نجات حیات وحش</span>
        </li>
      </ul>
    </div>

    <div id="container">
      <div id="loading">🌍 بارگذاری زمین سه‌بعدی...</div>
      <canvas id="earthCanvas"></canvas>

      <div id="ui">
        <h1>🌎 کاوشگر زمین</h1>

        <div class="controls">
          <div class="control-group">
            <label for="rotationSpeed">⚡ سرعت چرخش</label>
            <input
              type="range"
              id="rotationSpeed"
              min="0"
              max="2"
              step="0.05"
              value="0.6"
            />
          </div>
          <div class="control-group">
            <label for="cloudOpacity">☁️ شفافیت ابرها</label>
            <input
              type="range"
              id="cloudOpacity"
              min="0"
              max="1"
              step="0.05"
              value="0.7"
            />
          </div>
          <button id="toggleRotation">⏸ توقف چرخش</button>
          <button id="resetView">🔄 تنظیم مجدد</button>
        </div>
      </div>

      <div id="instructions">
        <h3>🎮 راهنمای تعامل</h3>
        <ul>
          <li>🖱️ <strong>کلیک + بکشید:</strong> چرخاندن زمین</li>
          <li>📌 <strong>اسکرول:</strong> زوم نزدیک/دور</li>
          <li>✨ <strong>دوبار کلیک:</strong> بازگشت به نمای اولیه</li>
          <li>📂 <strong>منوی راست:</strong> دسترسی به تمام صفحات</li>
        </ul>
      </div>
    </div>

    <script>
      // ========== بستن پنجره خوش‌آمدگویی با انیمیشن ==========
      const overlay = document.getElementById("introOverlay");
      const closeBtn = document.getElementById("closeIntroBtn");

      function closeIntro() {
        overlay.style.opacity = "0";
        setTimeout(() => {
          if (overlay) overlay.style.display = "none";
        }, 500);
      }

      if (closeBtn) {
        closeBtn.addEventListener("click", closeIntro);
      }
      // همچنین با کلیک روی پس‌زمینه نیز بسته شود (اختیاری)
      overlay.addEventListener("click", function (e) {
        if (e.target === overlay) closeIntro();
      });

      // ========== منوی کناری ==========
      function toggleSidebar() {
        document.getElementById("sidebar").classList.toggle("open");
      }

      // ========== THREE.JS زمین سه‌بعدی ==========
      document.addEventListener("DOMContentLoaded", function () {
        const canvas = document.getElementById("earthCanvas");
        const scene = new THREE.Scene();
        scene.background = null;

        const camera = new THREE.PerspectiveCamera(
          45,
          window.innerWidth / window.innerHeight,
          0.1,
          1000,
        );
        camera.position.z = 5.2;

        const renderer = new THREE.WebGLRenderer({
          canvas,
          antialias: true,
          alpha: true,
        });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(window.devicePixelRatio);
        renderer.setClearColor(0x000000, 0);

        // نورپردازی پیشرفته
        const ambientLight = new THREE.AmbientLight(0x404060, 0.65);
        scene.add(ambientLight);
        const mainLight = new THREE.DirectionalLight(0xffffff, 1.2);
        mainLight.position.set(5, 3, 6);
        scene.add(mainLight);
        const fillLight = new THREE.DirectionalLight(0x88aaff, 0.45);
        fillLight.position.set(-3, 1, -4);
        scene.add(fillLight);
        const backRim = new THREE.PointLight(0x4466cc, 0.35);
        backRim.position.set(0, 1, -5);
        scene.add(backRim);

        const earthGroup = new THREE.Group();
        scene.add(earthGroup);

        // ستاره‌ها
        const starsGeo = new THREE.BufferGeometry();
        const starsCount = 4500;
        const starsPos = new Float32Array(starsCount * 3);
        for (let i = 0; i < starsCount * 3; i++)
          starsPos[i] = (Math.random() - 0.5) * 1300;
        starsGeo.setAttribute(
          "position",
          new THREE.BufferAttribute(starsPos, 3),
        );
        const starsMat = new THREE.PointsMaterial({
          color: 0xffffff,
          size: 0.55,
          transparent: true,
          opacity: 0.8,
        });
        const stars = new THREE.Points(starsGeo, starsMat);
        scene.add(stars);

        const textureLoader = new THREE.TextureLoader();

        // بافت‌های زمین با کیفیت بالا
        const earthMap = textureLoader.load(
          "https://threejs.org/examples/textures/planets/earth_atmos_2048.jpg",
        );
        const earthBump = textureLoader.load(
          "https://threejs.org/examples/textures/planets/earth_normal_2048.jpg",
        );
        const earthSpec = textureLoader.load(
          "https://threejs.org/examples/textures/planets/earth_specular_2048.jpg",
        );
        const cloudMap = textureLoader.load(
          "https://threejs.org/examples/textures/planets/earth_clouds_1024.png",
        );

        const earthGeo = new THREE.SphereGeometry(2.0, 128, 128);
        const earthMat = new THREE.MeshPhongMaterial({
          map: earthMap,
          bumpMap: earthBump,
          bumpScale: 0.04,
          specularMap: earthSpec,
          specular: new THREE.Color(0x333333),
          shininess: 6,
        });
        const earthMesh = new THREE.Mesh(earthGeo, earthMat);
        earthGroup.add(earthMesh);

        const cloudGeo = new THREE.SphereGeometry(2.03, 128, 128);
        const cloudMat = new THREE.MeshPhongMaterial({
          map: cloudMap,
          transparent: true,
          opacity: 0.7,
          blending: THREE.AdditiveBlending,
          depthWrite: false,
        });
        const clouds = new THREE.Mesh(cloudGeo, cloudMat);
        earthGroup.add(clouds);

        // مخفی کردن لودینگ
        const loadingEl = document.getElementById("loading");
        if (loadingEl) loadingEl.style.display = "none";

        // متغیرهای تعامل
        let isDragging = false;
        let lastX = 0,
          lastY = 0;
        let targetRotX = 0,
          targetRotY = 0;
        let currentRotX = 0,
          currentRotY = 0;
        let autoRotate = true;
        let rotSpeed = 0.6;

        // رویدادهای ماوس
        canvas.addEventListener("mousedown", (e) => {
          isDragging = true;
          lastX = e.clientX;
          lastY = e.clientY;
          canvas.style.cursor = "grabbing";
        });
        window.addEventListener("mousemove", (e) => {
          if (!isDragging) return;
          const dx = e.clientX - lastX;
          const dy = e.clientY - lastY;
          targetRotY += dx * 0.007;
          targetRotX += dy * 0.007;
          targetRotX = Math.max(
            -Math.PI / 2.3,
            Math.min(Math.PI / 2.3, targetRotX),
          );
          lastX = e.clientX;
          lastY = e.clientY;
        });
        window.addEventListener("mouseup", () => {
          isDragging = false;
          canvas.style.cursor = "grab";
        });
        canvas.addEventListener("wheel", (e) => {
          e.preventDefault();
          camera.position.z += e.deltaY * 0.008;
          camera.position.z = Math.max(2.8, Math.min(11, camera.position.z));
        });
        canvas.addEventListener("dblclick", () => {
          camera.position.z = 5.2;
          targetRotX = 0;
          targetRotY = 0;
          currentRotX = 0;
          currentRotY = 0;
          earthGroup.rotation.x = 0;
          earthGroup.rotation.y = 0;
        });
        canvas.style.cursor = "grab";

        // لمس برای موبایل
        canvas.addEventListener("touchstart", (e) => {
          e.preventDefault();
          isDragging = true;
          lastX = e.touches[0].clientX;
          lastY = e.touches[0].clientY;
        });
        canvas.addEventListener("touchmove", (e) => {
          e.preventDefault();
          if (!isDragging) return;
          const dx = e.touches[0].clientX - lastX;
          const dy = e.touches[0].clientY - lastY;
          targetRotY += dx * 0.007;
          targetRotX += dy * 0.007;
          targetRotX = Math.max(
            -Math.PI / 2.3,
            Math.min(Math.PI / 2.3, targetRotX),
          );
          lastX = e.touches[0].clientX;
          lastY = e.touches[0].clientY;
        });
        canvas.addEventListener("touchend", () => {
          isDragging = false;
        });

        // کنترل‌های UI
        const speedSlider = document.getElementById("rotationSpeed");
        const cloudSlider = document.getElementById("cloudOpacity");
        const toggleBtn = document.getElementById("toggleRotation");
        const resetBtn = document.getElementById("resetView");

        if (speedSlider) {
          speedSlider.addEventListener("input", (e) => {
            rotSpeed = parseFloat(e.target.value);
          });
        }
        if (cloudSlider) {
          cloudSlider.addEventListener("input", (e) => {
            cloudMat.opacity = parseFloat(e.target.value);
          });
        }
        if (toggleBtn) {
          toggleBtn.addEventListener("click", () => {
            autoRotate = !autoRotate;
            toggleBtn.textContent = autoRotate ? "⏸ توقف چرخش" : "▶ شروع چرخش";
          });
        }
        if (resetBtn) {
          resetBtn.addEventListener("click", () => {
            camera.position.z = 5.2;
            targetRotX = 0;
            targetRotY = 0;
            currentRotX = 0;
            currentRotY = 0;
            earthGroup.rotation.x = 0;
            earthGroup.rotation.y = 0;
          });
        }

        window.addEventListener("resize", () => {
          camera.aspect = window.innerWidth / window.innerHeight;
          camera.updateProjectionMatrix();
          renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // حلقه انیمیشن
        function animate() {
          requestAnimationFrame(animate);

          currentRotX += (targetRotX - currentRotX) * 0.09;
          currentRotY += (targetRotY - currentRotY) * 0.09;

          if (isDragging) {
            earthGroup.rotation.x = currentRotX;
            earthGroup.rotation.y = currentRotY;
          } else if (autoRotate) {
            earthGroup.rotation.y += 0.002 * rotSpeed;
          } else {
            earthGroup.rotation.x = currentRotX;
            earthGroup.rotation.y = currentRotY;
          }

          clouds.rotation.y += 0.0023 * rotSpeed;
          stars.rotation.y += 0.00018;

          renderer.render(scene, camera);
        }
        animate();
      });
    </script>
  </body>
</html>
