<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, maximum-scale=2.0, minimum-scale=0.5">
  <title>🎀 Barbie Make Up Game | Offline</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: linear-gradient(145deg, #f9c5d1 0%, #f4a3b8 100%);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Segoe UI', 'Poppins', 'Comic Neue', cursive, sans-serif;
      padding: 20px;
      margin: 0;
      background-attachment: fixed;
    }

    .game-container {
      max-width: 700px;
      width: 100%;
      background: #ffe6f0;
      border-radius: 60px 60px 50px 50px;
      box-shadow: 0 30px 45px rgba(170, 70, 100, 0.5), inset 0 2px 10px rgba(255, 255, 255, 0.7);
      padding: 25px 25px 35px;
      display: flex;
      flex-direction: column;
      align-items: center;
      border: 3px solid #ffb6c1;
      backdrop-filter: blur(2px);
      transition: all 0.2s;
    }

    h1 {
      font-size: 2.7rem;
      font-weight: 800;
      color: #d43f6b;
      text-shadow: 3px 3px 0 #ffe5ec, 5px 5px 0 rgba(255, 105, 135, 0.4);
      letter-spacing: 2px;
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    h1 span {
      font-size: 2.8rem;
    }

    .canvas-wrapper {
      background: #ffd9e6;
      border-radius: 50%;
      padding: 12px;
      box-shadow: 0 15px 25px rgba(180, 70, 100, 0.45), inset 0 0 15px #ffffff;
      margin: 10px 0 15px;
      border: 4px solid #ffffff;
    }

    canvas {
      display: block;
      width: 100%;
      max-width: 380px;
      height: auto;
      aspect-ratio: 1 / 1;
      border-radius: 50%;
      background: #fce4ec;
      box-shadow: inset 0 0 25px #f8bbd0, 0 10px 18px rgba(160, 50, 80, 0.5);
      cursor: crosshair;
      touch-action: none;  /* untuk mobile */
    }

    .makeup-palette {
      background: #ffe0ea;
      border-radius: 100px;
      padding: 18px 22px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 18px;
      margin: 18px 0 12px;
      box-shadow: 0 8px 18px rgba(200, 70, 110, 0.4), inset 0 2px 10px white;
      border: 2px solid #ffb7c5;
      width: 100%;
    }

    .tool-section {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
    }

    .tool-label {
      font-weight: bold;
      font-size: 0.9rem;
      color: #b34465;
      text-transform: uppercase;
      letter-spacing: 1px;
      background: #fff0f5;
      padding: 3px 12px;
      border-radius: 20px;
    }

    .colors-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .color-btn {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      border: 3px solid white;
      box-shadow: 0 5px 10px rgba(0,0,0,0.15);
      cursor: pointer;
      transition: 0.2s;
      outline: 2px solid transparent;
      outline-offset: 3px;
    }
    .color-btn.active {
      outline: 3px solid #ff4081;
      outline-offset: 3px;
      transform: scale(1.15);
      border-color: #ffffff;
      box-shadow: 0 0 15px #ff80a5;
    }
    .color-btn:hover {
      transform: scale(1.1);
      filter: brightness(1.15);
    }

    .action-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin: 10px 0 5px;
      justify-content: center;
    }

    .btn {
      background: #ffffff;
      border: none;
      padding: 12px 24px;
      border-radius: 40px;
      font-weight: bold;
      font-size: 1rem;
      letter-spacing: 0.5px;
      color: #c42e5a;
      background: #fff5f8;
      box-shadow: 0 6px 0 #f598b2, 0 8px 18px rgba(200, 80, 110, 0.35);
      cursor: pointer;
      transition: all 0.12s ease;
      display: flex;
      align-items: center;
      gap: 6px;
      border: 2px solid #ffcad5;
      text-transform: uppercase;
    }
    .btn:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #e6738f, 0 5px 12px #d45d7a;
    }
    .btn.reset-btn {
      background: #ffd1dc;
      color: #b03052;
    }

    .tool-indicator {
      font-size: 0.9rem;
      background: white;
      border-radius: 20px;
      padding: 5px 18px;
      font-weight: 600;
      color: #b3375c;
      margin: 5px 0 0;
    }

    @media (max-width: 450px) {
      .game-container {
        padding: 15px 15px 25px;
      }
      .color-btn {
        width: 32px;
        height: 32px;
      }
    }
  </style>
</head>
<body>
<div class="game-container">
  <h1>
    <span>💖</span> Barbie Make Up <span>💄</span>
  </h1>

  <div class="canvas-wrapper">
    <canvas id="makeupCanvas" width="400" height="400" aria-label="Wajah Barbie untuk dirias"></canvas>
  </div>

  <!-- Palet alat rias -->
  <div class="makeup-palette">
    <!-- Eyeshadow -->
    <div class="tool-section">
      <span class="tool-label">👁️ Eyeshadow</span>
      <div class="colors-row" id="eyeshadowColors">
        <button class="color-btn active" style="background: #f79eb1;" data-color="#f79eb1" data-tool="eyeshadow"></button>
        <button class="color-btn" style="background: #c8a2c8;" data-color="#c8a2c8" data-tool="eyeshadow"></button>
        <button class="color-btn" style="background: #b0e0e6;" data-color="#b0e0e6" data-tool="eyeshadow"></button>
        <button class="color-btn" style="background: #dab88b;" data-color="#dab88b" data-tool="eyeshadow"></button>
      </div>
    </div>

    <!-- Blush -->
    <div class="tool-section">
      <span class="tool-label">🌸 Blush</span>
      <div class="colors-row" id="blushColors">
        <button class="color-btn active" style="background: #ffb7c5;" data-color="#ffb7c5" data-tool="blush"></button>
        <button class="color-btn" style="background: #f4a460;" data-color="#f4a460" data-tool="blush"></button>
        <button class="color-btn" style="background: #e5989b;" data-color="#e5989b" data-tool="blush"></button>
        <button class="color-btn" style="background: #d47a8c;" data-color="#d47a8c" data-tool="blush"></button>
      </div>
    </div>

    <!-- Lipstik -->
    <div class="tool-section">
      <span class="tool-label">💋 Lipstick</span>
      <div class="colors-row" id="lipstickColors">
        <button class="color-btn active" style="background: #e63946;" data-color="#e63946" data-tool="lipstick"></button>
        <button class="color-btn" style="background: #c44569;" data-color="#c44569" data-tool="lipstick"></button>
        <button class="color-btn" style="background: #b23b4b;" data-color="#b23b4b" data-tool="lipstick"></button>
        <button class="color-btn" style="background: #cf5c78;" data-color="#cf5c78" data-tool="lipstick"></button>
      </div>
    </div>
  </div>

  <div class="tool-indicator" id="currentToolDisplay">
    🖌️ Alat aktif: <strong>Eyeshadow</strong>
  </div>

  <div class="action-buttons">
    <button class="btn" id="toolEyeshadowBtn">👁️ Eyeshadow</button>
    <button class="btn" id="toolBlushBtn">🌸 Blush</button>
    <button class="btn" id="toolLipstickBtn">💄 Lipstick</button>
    <button class="btn reset-btn" id="resetBtn">🔄 Reset Makeup</button>
  </div>
  <div style="font-size:0.8rem; color:#b8506e; margin-top:8px;">
    ✨ Klik / sentuh area wajah untuk merias ✨
  </div>
</div>

<script>
  (function() {
    const canvas = document.getElementById('makeupCanvas');
    const ctx = canvas.getContext('2d');

    // State tools & colors
    let currentTool = 'eyeshadow';   // 'eyeshadow', 'blush', 'lipstick'
    let currentEyeshadowColor = '#f79eb1';
    let currentBlushColor = '#ffb7c5';
    let currentLipstickColor = '#e63946';

    // Simpan riasan terbaru (koordinat relatif & warna) agar bisa di-reset/di-apply ulang
    let makeupStrokes = [];  // setiap elemen: { tool, color, x, y }

    // UI elements
    const toolDisplay = document.getElementById('currentToolDisplay');

    // Base drawing Barbie (wajah bersih tanpa riasan tambahan)
    function drawBaseFace() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      const w = canvas.width;
      const h = canvas.height;

      // Kulit wajah (sudah termasuk blush natural tipis? tidak, kita gambar blush sebagai riasan nanti)
      // Wajah oval
      ctx.save();
      ctx.beginPath();
      ctx.ellipse(w/2, h/2.2, w*0.28, h*0.32, 0, 0, Math.PI * 2);
      ctx.fillStyle = '#fde2e4';
      ctx.fill();
      ctx.strokeStyle = '#e0aeb7';
      ctx.lineWidth = 2.5;
      ctx.stroke();
      ctx.restore();

      // Mata kiri
      drawEye(w/2 - 48, h/2.5);
      // Mata kanan
      drawEye(w/2 + 48, h/2.5);

      // Alis
      ctx.save();
      ctx.strokeStyle = '#6b4f4f';
      ctx.lineWidth = 3.2;
      ctx.beginPath();
      ctx.moveTo(w/2 - 70, h/2.9);
      ctx.quadraticCurveTo(w/2 - 48, h/3.5, w/2 - 30, h/2.9);
      ctx.stroke();
      ctx.beginPath();
      ctx.moveTo(w/2 + 30, h/2.9);
      ctx.quadraticCurveTo(w/2 + 48, h/3.5, w/2 + 70, h/2.9);
      ctx.stroke();
      ctx.restore();

      // Hidung kecil
      ctx.save();
      ctx.beginPath();
      ctx.moveTo(w/2, h/2.15);
      ctx.quadraticCurveTo(w/2+8, h/1.95, w/2+12, h/1.9);
      ctx.strokeStyle = '#d4a0a7';
      ctx.lineWidth = 2;
      ctx.stroke();
      ctx.beginPath();
      ctx.arc(w/2-3, h/1.88, 2.5, 0, Math.PI);
      ctx.fillStyle = '#e6b8bc';
      ctx.fill();
      ctx.strokeStyle = '#c48b93';
      ctx.stroke();
      ctx.restore();

      // Bibir dasar (netral) sebelum lipstik
      ctx.save();
      ctx.beginPath();
      ctx.moveTo(w/2 - 28, h/1.72);
      ctx.quadraticCurveTo(w/2 - 10, h/1.6, w/2, h/1.62);
      ctx.quadraticCurveTo(w/2 + 10, h/1.6, w/2 + 28, h/1.72);
      ctx.quadraticCurveTo(w/2 + 12, h/1.56, w/2, h/1.55);
      ctx.quadraticCurveTo(w/2 - 12, h/1.56, w/2 - 28, h/1.72);
      ctx.fillStyle = '#e5b0b0';
      ctx.fill();
      ctx.strokeStyle = '#c4727a';
      ctx.lineWidth = 1.8;
      ctx.stroke();
      ctx.restore();
    }

    function drawEye(eyeX, eyeY) {
      ctx.save();
      // putih mata
      ctx.beginPath();
      ctx.ellipse(eyeX, eyeY, 14, 11, 0, 0, Math.PI*2);
      ctx.fillStyle = 'white';
      ctx.fill();
      ctx.strokeStyle = '#8d6e6e';
      ctx.lineWidth = 1.8;
      ctx.stroke();
      // iris
      ctx.beginPath();
      ctx.arc(eyeX+2, eyeY-1, 7, 0, Math.PI*2);
      ctx.fillStyle = '#4b7b8c';
      ctx.fill();
      ctx.beginPath();
      ctx.arc(eyeX+1, eyeY-2, 3.5, 0, Math.PI*2);
      ctx.fillStyle = '#1e2f3a';
      ctx.fill();
      // highlight
      ctx.beginPath();
      ctx.arc(eyeX-1, eyeY-4, 2.2, 0, Math.PI*2);
      ctx.fillStyle = 'white';
      ctx.fill();
      // bulu mata
      ctx.beginPath();
      ctx.strokeStyle = '#3a2e2e';
      ctx.lineWidth = 1.8;
      ctx.moveTo(eyeX-10, eyeY-6);
      ctx.lineTo(eyeX-13, eyeY-10);
      ctx.moveTo(eyeX-3, eyeY-9);
      ctx.lineTo(eyeX-4, eyeY-13);
      ctx.moveTo(eyeX+6, eyeY-8);
      ctx.lineTo(eyeX+7, eyeY-12);
      ctx.stroke();
      ctx.restore();
    }

    // Menggambar semua riasan dari array strokes
    function applyAllMakeup() {
      for (let stroke of makeupStrokes) {
        drawMakeupStroke(stroke.tool, stroke.color, stroke.x, stroke.y);
      }
    }

    // Gambar satu titik riasan sesuai tool
    function drawMakeupStroke(tool, color, x, y) {
      ctx.save();
      if (tool === 'eyeshadow') {
        // Eyeshadow: area lembut di sekitar mata
        ctx.globalAlpha = 0.45;
        ctx.beginPath();
        ctx.arc(x, y, 14, 0, Math.PI*2);
        ctx.fillStyle = color;
        ctx.fill();
        // sedikit gradasi tambahan
        ctx.globalAlpha = 0.3;
        ctx.beginPath();
        ctx.arc(x-2, y-1, 10, 0, Math.PI*2);
        ctx.fill();
      } else if (tool === 'blush') {
        // Blush on pipi
        ctx.globalAlpha = 0.5;
        ctx.beginPath();
        ctx.arc(x, y, 16, 0, Math.PI*2);
        ctx.fillStyle = color;
        ctx.fill();
        ctx.globalAlpha = 0.25;
        ctx.beginPath();
        ctx.arc(x+1, y-2, 12, 0, Math.PI*2);
        ctx.fill();
      } else if (tool === 'lipstick') {
        // Lipstik lebih presisi di area bibir
        ctx.globalAlpha = 0.7;
        ctx.beginPath();
        ctx.arc(x, y, 10, 0, Math.PI*2);
        ctx.fillStyle = color;
        ctx.fill();
        ctx.globalAlpha = 0.55;
        ctx.beginPath();
        ctx.arc(x-1, y-1, 7, 0, Math.PI*2);
        ctx.fill();
      }
      ctx.restore();
    }

    // Render ulang seluruh kanvas: base + semua riasan
    function redrawCanvas() {
      drawBaseFace();
      applyAllMakeup();
    }

    // Tambahkan stroke baru dan render
    function addStroke(tool, color, x, y) {
      makeupStrokes.push({
        tool: tool,
        color: color,
        x: x,
        y: y
      });
      redrawCanvas();
    }

    // Reset semua riasan
    function resetMakeup() {
      makeupStrokes = [];
      redrawCanvas();
    }

    // Mendapatkan koordinat relatif terhadap canvas
    function getCanvasCoords(e) {
      const rect = canvas.getBoundingClientRect();
      const scaleX = canvas.width / rect.width;   // skala canvas sebenarnya
      const scaleY = canvas.height / rect.height;

      let clientX, clientY;

      if (e.touches) {
        // event sentuh
        if (e.touches.length === 0) return null;
        clientX = e.touches[0].clientX;
        clientY = e.touches[0].clientY;
        e.preventDefault();
      } else {
        clientX = e.clientX;
        clientY = e.clientY;
      }

      // Koordinat relatif dalam pixel canvas
      const canvasX = (clientX - rect.left) * scaleX;
      const canvasY = (clientY - rect.top) * scaleY;
      return { x: canvasX, y: canvasY };
    }

    // Handler saat mouse/touch bergerak di atas canvas (untuk menggambar kontinu)
    function onCanvasDraw(e) {
      e.preventDefault();
      const coords = getCanvasCoords(e);
      if (!coords) return;

      // Batasi agar tetap dalam area wajah (opsional, agar tidak keluar)
      if (coords.x < 0 || coords.x > canvas.width || coords.y < 0 || coords.y > canvas.height) return;

      let activeColor;
      if (currentTool === 'eyeshadow') activeColor = currentEyeshadowColor;
      else if (currentTool === 'blush') activeColor = currentBlushColor;
      else if (currentTool === 'lipstick') activeColor = currentLipstickColor;

      addStroke(currentTool, activeColor, coords.x, coords.y);
    }

    // Untuk klik tunggal juga tambah riasan
    function onCanvasClick(e) {
      e.preventDefault();
      const coords = getCanvasCoords(e);
      if (!coords) return;
      if (coords.x < 0 || coords.x > canvas.width || coords.y < 0 || coords.y > canvas.height) return;

      let activeColor;
      if (currentTool === 'eyeshadow') activeColor = currentEyeshadowColor;
      else if (currentTool === 'blush') activeColor = currentBlushColor;
      else if (currentTool === 'lipstick') activeColor = currentLipstickColor;

      addStroke(currentTool, activeColor, coords.x, coords.y);
    }

    // Update UI tombol warna aktif
    function updateActiveColorButtons() {
      // Hapus class active dari semua color-btn
      document.querySelectorAll('.color-btn').forEach(btn => btn.classList.remove('active'));

      // Tandai yang sesuai dengan tool & warna aktif
      const allColorBtns = document.querySelectorAll('.color-btn');
      allColorBtns.forEach(btn => {
        const toolAttr = btn.getAttribute('data-tool');
        const colorAttr = btn.getAttribute('data-color');
        if (toolAttr === currentTool) {
          if ((currentTool === 'eyeshadow' && colorAttr === currentEyeshadowColor) ||
              (currentTool === 'blush' && colorAttr === currentBlushColor) ||
              (currentTool === 'lipstick' && colorAttr === currentLipstickColor)) {
            btn.classList.add('active');
          }
        }
      });

      // Update teks indikator
      let toolName = '';
      if (currentTool === 'eyeshadow') toolName = 'Eyeshadow';
      else if (currentTool === 'blush') toolName = 'Blush';
      else if (currentTool === 'lipstick') toolName = 'Lipstick';
      toolDisplay.innerHTML = `🖌️ Alat aktif: <strong>${toolName}</strong>`;
    }

    // Ganti tool
    function setTool(tool) {
      currentTool = tool;
      updateActiveColorButtons();
    }

    // Event listener untuk tombol tool
    document.getElementById('toolEyeshadowBtn').addEventListener('click', () => setTool('eyeshadow'));
    document.getElementById('toolBlushBtn').addEventListener('click', () => setTool('blush'));
    document.getElementById('toolLipstickBtn').addEventListener('click', () => setTool('lipstick'));

    // Reset button
    document.getElementById('resetBtn').addEventListener('click', resetMakeup);

    // Color buttons: delegate event
    document.querySelectorAll('.color-btn').forEach(btn => {
      btn.addEventListener('click', function(e) {
        const tool = this.getAttribute('data-tool');
        const color = this.getAttribute('data-color');

        // Ubah tool ke tool yang sesuai dengan warna yang diklik (otomatis pilih tool)
        setTool(tool);

        // Update warna sesuai tool
        if (tool === 'eyeshadow') {
          currentEyeshadowColor = color;
        } else if (tool === 'blush') {
          currentBlushColor = color;
        } else if (tool === 'lipstick') {
          currentLipstickColor = color;
        }

        updateActiveColorButtons();
      });
    });

    // Canvas event listeners (mouse & touch)
    canvas.addEventListener('mousedown', (e) => {
      e.preventDefault();
      onCanvasClick(e);
      // Mulai menggambar kontinu saat mouse ditekan dan digerakkan
      canvas.addEventListener('mousemove', onCanvasDraw);
    });

    window.addEventListener('mouseup', () => {
      canvas.removeEventListener('mousemove', onCanvasDraw);
    });

    // Touch events
    canvas.addEventListener('touchstart', (e) => {
      e.preventDefault();
      onCanvasClick(e);
      canvas.addEventListener('touchmove', onCanvasDraw, { passive: false });
    });

    canvas.addEventListener('touchend', (e) => {
      e.preventDefault();
      canvas.removeEventListener('touchmove', onCanvasDraw);
    });
    canvas.addEventListener('touchcancel', (e) => {
      e.preventDefault();
      canvas.removeEventListener('touchmove', onCanvasDraw);
    });

    // Pastikan tidak ada drag gambar default
    canvas.addEventListener('dragstart', e => e.preventDefault());

    // Inisialisasi canvas dan UI
    function initialRender() {
      redrawCanvas();
      updateActiveColorButtons();
    }

    initialRender();

    // Jika ingin set tool awal eyeshadow sudah aktif
    setTool('eyeshadow');
    // Pastikan warna eyeshadow default aktif
    currentEyeshadowColor = '#f79eb1';
    updateActiveColorButtons();

  })();
</script>
</body>
</html>
