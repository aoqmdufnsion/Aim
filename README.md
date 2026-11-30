<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CS 蓝球练枪工具 - 精致步枪复刻</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #14181f;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "PingFang SC", "Microsoft YaHei", sans-serif;
      color: #eef2f7;
    }
    #canvas-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
    }
    /* 准星 */
    #crosshair {
      position: fixed;
      left: 50%;
      top: 50%;
      width: 0;
      height: 0;
      pointer-events: none;
      z-index: 20;
      transform: translate(-50%, -50%);
    }
    .ch-line {
      position: absolute;
      background: rgba(80, 255, 140, 0.95);
      box-shadow: 0 0 2px rgba(0, 0, 0, 0.9);
      transition: transform 0.03s linear;
    }
    .ch-dot {
      position: absolute;
      width: 3px;
      height: 3px;
      border-radius: 50%;
      background: rgba(80, 255, 140, 0.95);
      transform: translate(-50%, -50%);
    }
    /* 顶部 HUD */
    #hud-top {
      position: fixed;
      top: 16px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 24px;
      background: rgba(16, 20, 28, 0.72);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 255, 255, 0.1);
      padding: 10px 24px;
      border-radius: 10px;
      z-index: 15;
      pointer-events: none;
    }
    .stat-box {
      display: flex;
      flex-direction: column;
      align-items: center;
      min-width: 72px;
    }
    .stat-label {
      font-size: 11px;
      color: #9aa6b8;
      letter-spacing: 0.5px;
    }
    .stat-value {
      font-size: 20px;
      font-weight: 700;
      color: #63b3ed;
      margin-top: 2px;
      font-variant-numeric: tabular-nums;
    }
    .stat-value.accent {
      color: #68d391;
    }
    /* 右下角弹药 HUD */
    #hud-ammo {
      position: fixed;
      right: 28px;
      bottom: 24px;
      background: rgba(16, 20, 28, 0.72);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 255, 255, 0.1);
      padding: 12px 20px;
      border-radius: 10px;
      text-align: right;
      z-index: 15;
      pointer-events: none;
    }
    #ammo-current {
      font-size: 32px;
      font-weight: 800;
      color: #f7fafc;
      font-variant-numeric: tabular-nums;
    }
    #ammo-reserve {
      font-size: 16px;
      color: #a0aec0;
      margin-left: 6px;
    }
    #reload-hint {
      font-size: 12px;
      color: #f6ad55;
      margin-top: 4px;
      height: 16px;
    }
    /* 左下角提示 */
    #hud-tips {
      position: fixed;
      left: 24px;
      bottom: 24px;
      background: rgba(16, 20, 28, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.08);
      padding: 10px 14px;
      border-radius: 8px;
      font-size: 12px;
      color: #cbd5e0;
      line-height: 1.6;
      z-index: 15;
      pointer-events: none;
    }
    /* 暂停/设置遮罩 */
    #overlay {
      position: fixed;
      inset: 0;
      background: rgba(10, 13, 19, 0.82);
      backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 30;
    }
    .panel {
      width: 420px;
      max-width: 92vw;
      background: #1a202c;
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 14px;
      padding: 28px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
    }
    .panel h1 {
      font-size: 22px;
      margin-bottom: 6px;
      color: #ffffff;
    }
    .panel p.sub {
      font-size: 13px;
      color: #a0aec0;
      margin-bottom: 20px;
    }
    .control-row {
      margin-bottom: 16px;
    }
    .control-row label {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      color: #e2e8f0;
      margin-bottom: 6px;
    }
    .control-row input[type="range"],
    .control-row select {
      width: 100%;
    }
    select {
      background: #2d3748;
      color: #fff;
      border: 1px solid #4a5568;
      padding: 8px 10px;
      border-radius: 6px;
      font-size: 13px;
    }
    #start-btn {
      width: 100%;
      margin-top: 8px;
      padding: 12px;
      font-size: 15px;
      font-weight: 700;
      color: #0f172a;
      background: linear-gradient(135deg, #63b3ed, #4fd1c5);
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: transform 0.1s ease, filter 0.15s ease;
    }
    #start-btn:hover {
      filter: brightness(1.08);
    }
    #start-btn:active {
      transform: scale(0.99);
    }
    /* 击中反馈闪光 */
    #hitmarker {
      position: fixed;
      left: 50%;
      top: 50%;
      width: 18px;
      height: 18px;
      transform: translate(-50%, -50%) rotate(45deg);
      pointer-events: none;
      z-index: 21;
      opacity: 0;
      transition: opacity 0.12s ease-out;
    }
    #hitmarker::before,
    #hitmarker::after {
      content: "";
      position: absolute;
      background: #ff4d4f;
    }
    #hitmarker::before {
      width: 18px;
      height: 2px;
      top: 8px;
      left: 0;
    }
    #hitmarker::after {
      width: 2px;
      height: 18px;
      left: 8px;
      top: 0;
    }
  </style>
</head>
<body>
  <div id="canvas-container"></div>

  <div id="crosshair">
    <div class="ch-dot"></div>
    <div class="ch-line" id="ch-top"></div>
    <div class="ch-line" id="ch-bottom"></div>
    <div class="ch-line" id="ch-left"></div>
    <div class="ch-line" id="ch-right"></div>
  </div>
  <div id="hitmarker"></div>

  <div id="hud-top">
    <div class="stat-box">
      <span class="stat-label">击中数</span>
      <span class="stat-value accent" id="stat-hits">0</span>
    </div>
    <div class="stat-box">
      <span class="stat-label">命中率</span>
      <span class="stat-value" id="stat-acc">0.0%</span>
    </div>
    <div class="stat-box">
      <span class="stat-label">平均反应</span>
      <span class="stat-value" id="stat-rt">- ms</span>
    </div>
    <div class="stat-box">
      <span class="stat-label">连击</span>
      <span class="stat-value accent" id="stat-streak">0</span>
    </div>
  </div>

  <div id="hud-ammo">
    <div>
      <span id="ammo-current">30</span>
      <span id="ammo-reserve">/ 90</span>
    </div>
    <div id="reload-hint"></div>
  </div>

  <div id="hud-tips">
    鼠标左键：开火 ｜ R：换弹 ｜ ESC：设置与暂停<br />
    模拟靶场蓝球目标 + 步枪后坐力与抛壳效果
  </div>

  <div id="overlay">
    <div class="panel">
      <h1>CS 蓝球练枪场</h1>
      <p class="sub">第一人称步枪模型复刻 · 指针锁定瞄准训练</p>

      <div class="control-row">
        <label>
          <span>鼠标灵敏度</span>
          <span id="sens-val">1.00</span>
        </label>
        <input type="range" id="sens-input" min="0.2" max="3.0" step="0.05" value="1.0" />
      </div>

      <div class="control-row">
        <label>
          <span>同时靶球数量</span>
          <span id="count-val">3</span>
        </label>
        <input type="range" id="count-input" min="1" max="6" step="1" value="3" />
      </div>

      <div class="control-row">
        <label>
          <span>靶球尺寸</span>
          <span id="size-val">标准 (0.42m)</span>
        </label>
        <input type="range" id="size-input" min="0.22" max="0.65" step="0.02" value="0.42" />
      </div>

      <div class="control-row">
        <label>
          <span>目标模式</span>
        </label>
        <select id="mode-select">
          <option value="static">经典固定蓝球</option>
          <option value="strafe">横向移动蓝球</option>
        </select>
      </div>

      <button id="start-btn">进入练枪场 (锁定鼠标)</button>
    </div>
  </div>

  <!-- 使用 ES Module 引入 Three.js -->
  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.169.0/build/three.module.js"
      }
    }
  </script>

  <script type="module">
    import * as THREE from "three";

    // ---------------- 音频合成器 (Web Audio API) ----------------
    class SoundFX {
      constructor() {
        this.ctx = null;
      }
      ensure() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === "suspended") {
          this.ctx.resume();
        }
      }
      playShot() {
        this.ensure();
        if (!this.ctx) return;
        const now = this.ctx.currentTime;

        // 低频枪身撞击声
        const osc = this.ctx.createOscillator();
        const oscGain = this.ctx.createGain();
        osc.type = "triangle";
        osc.frequency.setValueAtTime(165, now);
        osc.frequency.exponentialRampToValueAtTime(38, now + 0.09);
        oscGain.gain.setValueAtTime(0.35, now);
        oscGain.gain.exponentialRampToValueAtTime(0.001, now + 0.095);
        osc.connect(oscGain).connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.1);

        // 枪口爆裂噪声
        const bufferSize = Math.floor(this.ctx.sampleRate * 0.08);
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
          data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / bufferSize, 1.8);
        }
        const noise = this.ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = "bandpass";
        filter.frequency.setValueAtTime(1400, now);
        filter.Q.setValueAtTime(0.8, now);

        const nGain = this.ctx.createGain();
        nGain.gain.setValueAtTime(0.4, now);
        nGain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);

        noise.connect(filter).connect(nGain).connect(this.ctx.destination);
        noise.start(now);
      }
      playHit() {
        this.ensure();
        if (!this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(980, now);
        osc.frequency.exponentialRampToValueAtTime(1480, now + 0.055);
        gain.gain.setValueAtTime(0.18, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
        osc.connect(gain).connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.065);
      }
      playDry() {
        this.ensure();
        if (!this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "square";
        osc.frequency.setValueAtTime(600, now);
        gain.gain.setValueAtTime(0.06, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.025);
        osc.connect(gain).connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.03);
      }
    }

    const sfx = new SoundFX();

    // ---------------- 场景与相机初始化 ----------------
    const container = document.getElementById("canvas-container");
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x1b222c);
    scene.fog = new THREE.FogExp2(0x1b222c, 0.014);

    const camera = new THREE.PerspectiveCamera(
      75,
      window.innerWidth / window.innerHeight,
      0.05,
      120
    );
    camera.position.set(0, 1.7, 0);
    camera.rotation.order = "YXZ";
    scene.add(camera);

    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.08;
    container.appendChild(renderer.domElement);

    // ---------------- 灯光与靶场环境 ----------------
    const hemiLight = new THREE.HemisphereLight(0xdbeafe, 0x2d3748, 0.95);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 1.6);
    dirLight.position.set(8, 16, 10);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.set(1024, 1024);
    scene.add(dirLight);

    const rimLight = new THREE.DirectionalLight(0x63b3ed, 0.55);
    rimLight.position.set(-10, 8, -14);
    scene.add(rimLight);

    // 生成程序化地板网格纹理
    function createGridTexture() {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 512;
      const ctx = canvas.getContext("2d");
      ctx.fillStyle = "#252e3a";
      ctx.fillRect(0, 0, 512, 512);
      ctx.strokeStyle = "#334155";
      ctx.lineWidth = 2;
      const step = 64;
      for (let i = 0; i <= 512; i += step) {
        ctx.beginPath();
        ctx.moveTo(i, 0);
        ctx.lineTo(i, 512);
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(0, i);
        ctx.lineTo(512, i);
        ctx.stroke();
      }
      ctx.strokeStyle = "rgba(99, 179, 237, 0.16)";
      ctx.lineWidth = 4;
      ctx.strokeRect(2, 2, 508, 508);

      const tex = new THREE.CanvasTexture(canvas);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(16, 16);
      return tex;
    }

    const floorGeo = new THREE.PlaneGeometry(80, 80);
    const floorMat = new THREE.MeshStandardMaterial({
      map: createGridTexture(),
      roughness: 0.72,
      metalness: 0.15
    });
    const floor = new THREE.Mesh(floorGeo, floorMat);
    floor.rotation.x = -Math.PI / 2;
    floor.receiveShadow = true;
    scene.add(floor);

    // 后方练枪靶墙与参考线
    const wallGroup = new THREE.Group();
    const backWall = new THREE.Mesh(
      new THREE.BoxGeometry(36, 12, 0.6),
      new THREE.MeshStandardMaterial({ color: 0x1e2631, roughness: 0.85, metalness: 0.1 })
    );
    backWall.position.set(0, 6, -18);
    backWall.receiveShadow = true;
    wallGroup.add(backWall);

    // 靶墙装饰水平标尺条
    const stripMat = new THREE.MeshStandardMaterial({
      color: 0x38bdf8,
      emissive: 0x0284c7,
      emissiveIntensity: 0.35,
      roughness: 0.4
    });
    const strip = new THREE.Mesh(new THREE.BoxGeometry(28, 0.08, 0.1), stripMat);
    strip.position.set(0, 2.2, -17.65);
    wallGroup.add(strip);

    scene.add(wallGroup);

    // ---------------- 精致步枪模型复刻 (第一人称视角) ----------------
    const weaponRoot = new THREE.Group();
    // 默认右手持枪位置
    const basePos = new THREE.Vector3(0.24, -0.22, -0.46);
    weaponRoot.position.copy(basePos);
    camera.add(weaponRoot);

    // 枪械材质库
    const matGunMetal = new THREE.MeshStandardMaterial({
      color: 0x22272e,
      metalness: 0.84,
      roughness: 0.28
    });
    const matDarkSteel = new THREE.MeshStandardMaterial({
      color: 0x14171c,
      metalness: 0.9,
      roughness: 0.22
    });
    const matPolymer = new THREE.MeshStandardMaterial({
      color: 0x2b303a,
      metalness: 0.12,
      roughness: 0.68
    });
    const matCopper = new THREE.MeshStandardMaterial({
      color: 0xb87333,
      metalness: 0.85,
      roughness: 0.32
    });

    const gunMeshGroup = new THREE.Group();
    weaponRoot.add(gunMeshGroup);

    // 1. 上下机匣 (Receiver)
    const upperReceiver = new THREE.Mesh(new THREE.BoxGeometry(0.056, 0.068, 0.24), matGunMetal);
    upperReceiver.position.set(0, 0.02, -0.02);
    gunMeshGroup.add(upperReceiver);

    const lowerReceiver = new THREE.Mesh(new THREE.BoxGeometry(0.052, 0.045, 0.19), matDarkSteel);
    lowerReceiver.position.set(0, -0.028, -0.01);
    gunMeshGroup.add(lowerReceiver);

    // 2. 顶部皮卡汀尼导轨齿
    for (let i = -4; i <= 5; i++) {
      const railTooth = new THREE.Mesh(new THREE.BoxGeometry(0.024, 0.008, 0.012), matDarkSteel);
      railTooth.position.set(0, 0.058, -0.11 + i * 0.024);
      gunMeshGroup.add(railTooth);
    }

    // 3. 护木 (Handguard) + 散热槽
    const handguard = new THREE.Mesh(new THREE.BoxGeometry(0.058, 0.064, 0.26), matPolymer);
    handguard.position.set(0, 0.022, -0.26);
    gunMeshGroup.add(handguard);

    for (let i = 0; i < 4; i++) {
      const vent = new THREE.Mesh(new THREE.BoxGeometry(0.061, 0.012, 0.036), matDarkSteel);
      vent.position.set(0, 0.024, -0.18 - i * 0.052);
      gunMeshGroup.add(vent);
    }

    // 4. 枪管 & 枪口制退器
    const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.011, 0.012, 0.22, 16), matDarkSteel);
    barrel.rotation.x = Math.PI / 2;
    barrel.position.set(0, 0.026, -0.46);
    gunMeshGroup.add(barrel);

    const muzzle = new THREE.Mesh(new THREE.CylinderGeometry(0.016, 0.015, 0.065, 16), matGunMetal);
    muzzle.rotation.x = Math.PI / 2;
    muzzle.position.set(0, 0.026, -0.58);
    gunMeshGroup.add(muzzle);

    // 5. 弯弹匣 (Magazine)
    const magGroup = new THREE.Group();
    magGroup.position.set(0, -0.045, -0.065);
    magGroup.rotation.x = 0.22;
    const magBody = new THREE.Mesh(new THREE.BoxGeometry(0.036, 0.16, 0.068), matDarkSteel);
    magBody.position.set(0, -0.075, 0);
    const magFloor = new THREE.Mesh(new THREE.BoxGeometry(0.04, 0.016, 0.074), matPolymer);
    magFloor.position.set(0, -0.155, 0);
    magGroup.add(magBody, magFloor);
    gunMeshGroup.add(magGroup);

    // 6. 握把 (Pistol Grip)
    const grip = new THREE.Mesh(new THREE.BoxGeometry(0.04, 0.115, 0.052), matPolymer);
    grip.position.set(0, -0.082, 0.068);
    grip.rotation.x = -0.34;
    gunMeshGroup.add(grip);

    // 7. 伸缩枪托 (Stock)
    const stockTube = new THREE.Mesh(new THREE.CylinderGeometry(0.016, 0.016, 0.18, 14), matGunMetal);
    stockTube.rotation.x = Math.PI / 2;
    stockTube.position.set(0, 0.032, 0.17);
    const stockPad = new THREE.Mesh(new THREE.BoxGeometry(0.048, 0.125, 0.13), matPolymer);
    stockPad.position.set(0, -0.015, 0.22);
    stockPad.rotation.x = -0.08;
    gunMeshGroup.add(stockTube, stockPad);

    // 8. 全息/红点瞄具框
    const sightBase = new THREE.Mesh(new THREE.BoxGeometry(0.044, 0.014, 0.065), matDarkSteel);
    sightBase.position.set(0, 0.068, -0.03);
    const sightLeft = new THREE.Mesh(new THREE.BoxGeometry(0.005, 0.038, 0.058), matGunMetal);
    sightLeft.position.set(-0.02, 0.092, -0.03);
    const sightRight = new THREE.Mesh(new THREE.BoxGeometry(0.005, 0.038, 0.058), matGunMetal);
    sightRight.position.set(0.02, 0.092, -0.03);
    const sightTop = new THREE.Mesh(new THREE.BoxGeometry(0.045, 0.005, 0.058), matGunMetal);
    sightTop.position.set(0, 0.111, -0.03);
    gunMeshGroup.add(sightBase, sightLeft, sightRight, sightTop);

    // 9. 枪口火焰 (Muzzle Flash)
    const flashGroup = new THREE.Group();
    flashGroup.position.set(0, 0.026, -0.63);
    flashGroup.visible = false;
    const flashMat = new THREE.MeshBasicMaterial({
      color: 0xffb703,
      transparent: true,
      opacity: 0.9,
      blending: THREE.AdditiveBlending,
      depthWrite: false
    });
    const flashSpike1 = new THREE.Mesh(new THREE.ConeGeometry(0.055, 0.16, 8), flashMat);
    flashSpike1.rotation.x = -Math.PI / 2;
    const flashSpike2 = new THREE.Mesh(new THREE.ConeGeometry(0.038, 0.12, 8), flashMat);
    flashSpike2.rotation.x = -Math.PI / 2;
    flashSpike2.rotation.z = 0.7;
    flashGroup.add(flashSpike1, flashSpike2);
    gunMeshGroup.add(flashGroup);

    // 抛壳粒子池
    const casings = [];
    const casingGeo = new THREE.CylinderGeometry(0.0055, 0.0055, 0.024, 8);
    casingGeo.rotateZ(Math.PI / 2);

    function spawnCasing() {
      const mesh = new THREE.Mesh(casingGeo, matCopper);
      const worldPos = new THREE.Vector3(0.04, 0.035, -0.04);
      gunMeshGroup.localToWorld(worldPos);
      mesh.position.copy(worldPos);

      const rightDir = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion);
      const upDir = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion);
      const backDir = new THREE.Vector3(0, 0, 1).applyQuaternion(camera.quaternion);

      const vel = rightDir
        .multiplyScalar(2.4 + Math.random() * 1.1)
        .add(upDir.multiplyScalar(1.8 + Math.random() * 0.9))
        .add(backDir.multiplyScalar(0.5 + Math.random() * 0.5));

      scene.add(mesh);
      casings.push({
        mesh,
        vel,
        rotVel: new THREE.Vector3(
          (Math.random() - 0.5) * 28,
          (Math.random() - 0.5) * 28,
          (Math.random() - 0.5) * 28
        ),
        life: 1.4
      });
    }

    // ---------------- 蓝色练枪球 (Blue Targets) ----------------
    const targets = [];
    const blueBallMat = new THREE.MeshStandardMaterial({
      color: 0x2563eb,
      emissive: 0x1d4ed8,
      emissiveIntensity: 0.42,
      roughness: 0.22,
      metalness: 0.35
    });
    const ringMat = new THREE.MeshBasicMaterial({
      color: 0x93c5fd,
      transparent: true,
      opacity: 0.55,
      side: THREE.DoubleSide
    });

    let targetCount = 3;
    let targetRadius = 0.42;
    let targetMode = "static";

    function createTarget() {
      const group = new THREE.Group();
      const sphere = new THREE.Mesh(new THREE.SphereGeometry(1, 28, 28), blueBallMat);
      sphere.castShadow = true;
      sphere.receiveShadow = true;
      group.add(sphere);

      // 靶球外圈提示环，增强空间辨识度
      const ring = new THREE.Mesh(new THREE.RingGeometry(1.14, 1.22, 32), ringMat);
      group.add(ring);

      group.scale.setScalar(targetRadius);
      scene.add(group);

      const t = {
        group,
        sphere,
        ring,
        spawnTime: performance.now(),
        baseX: 0,
        baseY: 1.7,
        baseZ: -12,
        phase: Math.random() * Math.PI * 2,
        speed: 1.4 + Math.random() * 1.1,
        rangeX: 1.6 + Math.random() * 1.4
      };
      respawnTarget(t);
      return t;
    }

    function respawnTarget(t) {
      // 避免与现有靶球重叠
      for (let attempt = 0; attempt < 15; attempt++) {
        const x = (Math.random() - 0.5) * 9.5;
        const y = 1.05 + Math.random() * 2.55;
        const z = -9.5 - Math.random() * 6.0;
        let overlaps = false;
        for (const other of targets) {
          if (other === t) continue;
          const dx = other.group.position.x - x;
          const dy = other.group.position.y - y;
          const dz = other.group.position.z - z;
          if (Math.hypot(dx, dy, dz) < targetRadius * 3.4) {
            overlaps = true;
            break;
          }
        }
        if (!overlaps) {
          t.baseX = x;
          t.baseY = y;
          t.baseZ = z;
          break;
        }
      }
      t.group.position.set(t.baseX, t.baseY, t.baseZ);
      t.group.scale.setScalar(0.01);
      t.spawnTime = performance.now();
    }

    function syncTargets() {
      while (targets.length < targetCount) {
        targets.push(createTarget());
      }
      while (targets.length > targetCount) {
        const removed = targets.pop();
        scene.remove(removed.group);
      }
      for (const t of targets) {
        t.group.scale.setScalar(targetRadius);
      }
    }

    syncTargets();

    // ---------------- 状态、后坐力与准星 ----------------
    let isLocked = false;
    let sensitivity = 1.0;

    let yaw = 0;
    let pitch = 0;

    // 后坐力偏移量（视角 + 枪械）
    let recoilPitch = 0;
    let recoilYaw = 0;
    let gunKickZ = 0;
    let gunKickRotX = 0;
    let spreadAmount = 0;

    // 换弹状态
    const MAG_SIZE = 30;
    let ammo = MAG_SIZE;
    let reserveAmmo = 90;
    let isReloading = false;
    let reloadTimer = 0;
    const RELOAD_DURATION = 1.35;

    // 射速限制 (步枪约 600 RPM -> 0.1s 间隔)
    let lastShotTime = 0;
    const FIRE_INTERVAL = 0.1;
    let isMouseDown = false;

    // 统计数据
    let hits = 0;
    let shots = 0;
    let streak = 0;
    const reactionTimes = [];

    // DOM 元素引用
    const elHits = document.getElementById("stat-hits");
    const elAcc = document.getElementById("stat-acc");
    const elRt = document.getElementById("stat-rt");
    const elStreak = document.getElementById("stat-streak");
    const elAmmoCur = document.getElementById("ammo-current");
    const elAmmoRes = document.getElementById("ammo-reserve");
    const elReloadHint = document.getElementById("reload-hint");
    const elOverlay = document.getElementById("overlay");
    const elHitmarker = document.getElementById("hitmarker");

    const chTop = document.getElementById("ch-top");
    const chBottom = document.getElementById("ch-bottom");
    const chLeft = document.getElementById("ch-left");
    const chRight = document.getElementById("ch-right");

    function updateHUD() {
      elHits.textContent = hits;
      const acc = shots > 0 ? ((hits / shots) * 100).toFixed(1) : "0.0";
      elAcc.textContent = `${acc}%`;
      if (reactionTimes.length > 0) {
        const avg = Math.round(reactionTimes.reduce((a, b) => a + b, 0) / reactionTimes.length);
        elRt.textContent = `${avg} ms`;
      } else {
        elRt.textContent = "- ms";
      }
      elStreak.textContent = streak;
      elAmmoCur.textContent = ammo;
      elAmmoRes.textContent = `/ ${reserveAmmo}`;
      if (isReloading) {
        elReloadHint.textContent = "换弹中...";
      } else if (ammo === 0) {
        elReloadHint.textContent = "弹匣已空 - 按 R 换弹";
      } else {
        elReloadHint.textContent = "";
      }
    }

    function updateCrosshair(dt) {
      spreadAmount = Math.max(0, spreadAmount - dt * 28);
      const gap = 6 + spreadAmount;
      const len = 8;
      const thick = 2;

      chTop.style.width = `${thick}px`;
      chTop.style.height = `${len}px`;
      chTop.style.left = `${-thick / 2}px`;
      chTop.style.top = `${-(gap + len)}px`;

      chBottom.style.width = `${thick}px`;
      chBottom.style.height = `${len}px`;
      chBottom.style.left = `${-thick / 2}px`;
      chBottom.style.top = `${gap}px`;

      chLeft.style.width = `${len}px`;
      chLeft.style.height = `${thick}px`;
      chLeft.style.top = `${-thick / 2}px`;
      chLeft.style.left = `${-(gap + len)}px`;

      chRight.style.width = `${len}px`;
      chRight.style.height = `${thick}px`;
      chRight.style.top = `${-thick / 2}px`;
      chRight.style.left = `${gap}px`;
    }

    function triggerHitmarker() {
      elHitmarker.style.opacity = "1";
      clearTimeout(triggerHitmarker._timer);
      triggerHitmarker._timer = setTimeout(() => {
        elHitmarker.style.opacity = "0";
      }, 110);
    }

    function startReload() {
      if (isReloading || ammo === MAG_SIZE || reserveAmmo <= 0) return;
      isReloading = true;
      reloadTimer = RELOAD_DURATION;
      updateHUD();
    }

    // ---------------- 开火与射线判定 ----------------
    const raycaster = new THREE.Raycaster();

    function fireWeapon() {
      const now = performance.now();
      if (now - lastShotTime < FIRE_INTERVAL * 1000) return;
      if (isReloading) return;
      if (ammo <= 0) {
        sfx.playDry();
        return;
      }

      lastShotTime = now;
      ammo--;
      shots++;
      sfx.playShot();
      spawnCasing();

      // 枪口火焰短暂显示
      flashGroup.visible = true;
      flashGroup.rotation.z = Math.random() * Math.PI * 2;
      clearTimeout(fireWeapon._flashTimer);
      fireWeapon._flashTimer = setTimeout(() => {
        flashGroup.visible = false;
      }, 36);

      // 施加后坐力与散布
      recoilPitch += 0.011 + Math.random() * 0.004;
      recoilYaw += (Math.random() - 0.5) * 0.009;
      gunKickZ = 0.055;
      gunKickRotX = 0.14;
      spreadAmount = Math.min(18, spreadAmount + 5.5);

      // 屏幕中心射线检测
      raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
      const sphereMeshes = targets.map((t) => t.sphere);
      const intersects = raycaster.intersectObjects(sphereMeshes, false);

      if (intersects.length > 0) {
        const hitMesh = intersects[0].object;
        const targetObj = targets.find((t) => t.sphere === hitMesh);
        if (targetObj) {
          hits++;
          streak++;
          const rt = Math.round(now - targetObj.spawnTime);
          reactionTimes.push(rt);
          if (reactionTimes.length > 50) reactionTimes.shift();

          sfx.playHit();
          triggerHitmarker();
          respawnTarget(targetObj);
        }
      } else {
        streak = 0;
      }

      if (ammo === 0 && reserveAmmo > 0) {
        startReload();
      }
      updateHUD();
    }

    // ---------------- 输入事件监听 ----------------
    const startBtn = document.getElementById("start-btn");
    const sensInput = document.getElementById("sens-input");
    const sensVal = document.getElementById("sens-val");
    const countInput = document.getElementById("count-input");
    const countVal = document.getElementById("count-val");
    const sizeInput = document.getElementById("size-input");
    const sizeVal = document.getElementById("size-val");
    const modeSelect = document.getElementById("mode-select");

    sensInput.addEventListener("input", () => {
      sensitivity = parseFloat(sensInput.value);
      sensVal.textContent = sensitivity.toFixed(2);
    });

    countInput.addEventListener("input", () => {
      targetCount = parseInt(countInput.value, 10);
      countVal.textContent = String(targetCount);
      syncTargets();
    });

    sizeInput.addEventListener("input", () => {
      targetRadius = parseFloat(sizeInput.value);
      sizeVal.textContent = `${targetRadius.toFixed(2)}m`;
      syncTargets();
    });

    modeSelect.addEventListener("change", () => {
      targetMode = modeSelect.value;
    });

    startBtn.addEventListener("click", () => {
      sfx.ensure();
      if (renderer.domElement.requestPointerLock) {
        renderer.domElement.requestPointerLock();
      }
    });

    document.addEventListener("pointerlockchange", () => {
      isLocked = document.pointerLockElement === renderer.domElement;
      elOverlay.style.display = isLocked ? "none" : "flex";
      if (!isLocked) {
        isMouseDown = false;
      }
    });

    document.addEventListener("mousemove", (e) => {
      if (!isLocked) return;
      const baseRadPerPx = 0.0021 * sensitivity;
      yaw -= e.movementX * baseRadPerPx;
      pitch -= e.movementY * baseRadPerPx;
      const maxPitch = Math.PI * 0.45;
      pitch = Math.max(-maxPitch, Math.min(maxPitch, pitch));
    });

    document.addEventListener("mousedown", (e) => {
      if (!isLocked || e.button !== 0) return;
      isMouseDown = true;
      fireWeapon();
    });

    document.addEventListener("mouseup", (e) => {
      if (e.button === 0) {
        isMouseDown = false;
      }
    });

    document.addEventListener("keydown", (e) => {
      if (!isLocked) return;
      if (e.code === "KeyR") {
        startReload();
      }
    });

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // ---------------- 主循环 ----------------
    let prevTime = performance.now();

    function animate(now) {
      requestAnimationFrame(animate);
      const dt = Math.min(0.05, (now - prevTime) / 1000);
      prevTime = now;

      if (isLocked && isMouseDown) {
        fireWeapon();
      }

      // 视角与后坐力恢复
      camera.rotation.y = yaw + recoilYaw;
      camera.rotation.x = pitch + recoilPitch;

      recoilPitch = THREE.MathUtils.lerp(recoilPitch, 0, 1 - Math.exp(-14 * dt));
      recoilYaw = THREE.MathUtils.lerp(recoilYaw, 0, 1 - Math.exp(-14 * dt));

      // 枪械后坐、换弹动画与轻微呼吸晃动
      gunKickZ = THREE.MathUtils.lerp(gunKickZ, 0, 1 - Math.exp(-18 * dt));
      gunKickRotX = THREE.MathUtils.lerp(gunKickRotX, 0, 1 - Math.exp(-18 * dt));

      let reloadDropY = 0;
      let reloadTiltZ = 0;
      if (isReloading) {
        reloadTimer -= dt;
        const progress = 1 - Math.max(0, reloadTimer) / RELOAD_DURATION;
        const arc = Math.sin(progress * Math.PI);
        reloadDropY = -0.14 * arc;
        reloadTiltZ = 0.35 * arc;

        if (reloadTimer <= 0) {
          const needed = MAG_SIZE - ammo;
          const loadCount = Math.min(needed, reserveAmmo);
          ammo += loadCount;
          reserveAmmo -= loadCount;
          isReloading = false;
          updateHUD();
        }
      }

      const idleSwayY = Math.sin(now * 0.003) * 0.003;
      const idleSwayX = Math.cos(now * 0.0018) * 0.002;

      weaponRoot.position.set(
        basePos.x + idleSwayX,
        basePos.y + idleSwayY + reloadDropY,
        basePos.z + gunKickZ
      );
      weaponRoot.rotation.set(gunKickRotX, 0, reloadTiltZ);

      // 更新蓝色靶球状态
      for (const t of targets) {
        const age = (now - t.spawnTime) / 1000;
        const popScale = targetRadius * Math.min(1, age / 0.12);
        let posX = t.baseX;
        if (targetMode === "strafe") {
          posX = t.baseX + Math.sin(now * 0.001 * t.speed + t.phase) * t.rangeX;
        }
        t.group.position.set(posX, t.baseY, t.baseZ);
        t.group.scale.setScalar(popScale);
        t.ring.lookAt(camera.position);
      }

      // 更新抛壳物理
      for (let i = casings.length - 1; i >= 0; i--) {
        const c = casings[i];
        c.life -= dt;
        c.vel.y -= 9.8 * dt;
        c.mesh.position.addScaledVector(c.vel, dt);
        c.mesh.rotation.x += c.rotVel.x * dt;
        c.mesh.rotation.y += c.rotVel.y * dt;
        c.mesh.rotation.z += c.rotVel.z * dt;

        if (c.mesh.position.y < 0.01) {
          c.mesh.position.y = 0.01;
          c.vel.y = Math.abs(c.vel.y) * 0.35;
          c.vel.x *= 0.6;
          c.vel.z *= 0.6;
        }
        if (c.life <= 0) {
          scene.remove(c.mesh);
          casings.splice(i, 1);
        }
      }

      updateCrosshair(dt);
      renderer.render(scene, camera);
    }

    updateHUD();
    updateCrosshair(0);
    requestAnimationFrame(animate);
  </script>
</body>
</html>
