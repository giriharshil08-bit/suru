<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  body { margin: 0; overflow: hidden; background: #0d0414; }
  #glow { position: fixed; top: 0; left: 0; width: 100%; height: 100%;
          filter: blur(14px) brightness(1.3); mix-blend-mode: screen;
          opacity: 0.3; pointer-events: none; }
  html { background: radial-gradient(circle at 50% 40%, #35103f, #0d0414 70%); }
  body { background: transparent !important; min-height: 100vh; }
  #start { position: fixed; bottom: 8%; width: 100%; text-align: center;
           color: #ffd9ea; font: italic 22px Georgia, serif; pointer-events: none; }
  #title { position: fixed; top: 7%; width: 100%; text-align: center;
           color: #ffd9ea; font: 22px Georgia, serif; opacity: 0;
           transition: opacity 1.5s; pointer-events: none; }
  #title b { display: block; font-size: 44px; font-style: italic;
             font-weight: normal; }
</style>
</head>
<body>
<div id="start">Tap to bloom ✿</div>
<div id="title">Suruchi, this rose says<b>“I love you”</b></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const NAME = 'Suruchi';          // change the name here

// 1. Scene, camera, renderer
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 3, 10);
camera.lookAt(0, -0.8, 0);

const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

// 2. Build the petals out of dots
const positions = [];
const colors = [];
const PETALS = 28;
const dotsInfo = [];             // remembers where each dot belongs

for (let i = 0; i < PETALS; i++) {
  for (let j = 0; j < 1200; j++) {
    const u = Math.sqrt(Math.random());   // base -> tip
    const v = Math.random() * 2 - 1;      // left -> right
    dotsInfo.push({ i, u, v });
    positions.push(0, 0, 0);      // real position is set by bloom()

    const edge = u > 0.93 || Math.abs(v) > 0.93;
    const c = new THREE.Color(edge ? '#ffc4e1' : '#c2185b');
    colors.push(c.r, c.g, c.b);
  }
}

const geometry = new THREE.BufferGeometry();
geometry.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
geometry.setAttribute('color', new THREE.Float32BufferAttribute(colors, 3));

const material = new THREE.PointsMaterial({
  size: 0.025,
  vertexColors: true,
  transparent: true,
  opacity: 0.3,                       // fainter, so the words show
  blending: THREE.AdditiveBlending,   // overlapping dots glow
  depthWrite: false
});

const rose = new THREE.Group();
scene.add(rose);

// Where is the point (u, v) of petal p? open: 0 = bud, 1 = bloom
// u: base (0) to tip (1), v: left edge (-1) to right edge (1)
function petalPoint(p, u, v, open) {
  const t = p.t;                                   // 0 = heart, 1 = outside
  const wrap = 1.55 - 0.65 * t;                    // inner petals wrap further
  const a = p.angle - v * wrap * Math.sin(Math.PI / 2 * Math.min(u * 1.4 + 0.15, 1));
  const lean = open * (0.05 + 1.15 * Math.pow(t, 1.4));
  const length = 0.75 + (0.35 + 0.85 * t) * (0.35 + 0.65 * open);
  const round = 1 - 0.3 * Math.pow(Math.abs(v), 3) * Math.pow(u, 3);   // round tip
  const len = length * u * round;
  // cup: swells out low down, then the outer lips curl back
  const cup = 0.42 * Math.sin(Math.PI * u) * (1 - 0.3 * t);
  const lip = open * t * 0.55 * Math.pow(u, 4);
  const spiral = 1 + 0.13 * v;                     // edges overlap like a swirl
  const r = (0.06 + 0.12 * t + len * Math.sin(lean) + cup + lip) * spiral;
  const ruffle = 0.045 * Math.sin(v * 8 + p.angle * 3) * u * u * u * (0.4 + t);
  const y = len * Math.cos(lean) - lip * 0.35 + ruffle + 0.1 * v * v * u * open * t;
  return [r * Math.cos(a), y, r * Math.sin(a)];
}

// Draw the words on a hidden 2D canvas
const PHRASES = ['I love you', 'Te amo', "Je t'aime", 'Ich liebe dich', 'Ti amo',
  'मैं तुमसे प्यार करता हूँ', 'আমি তোমাকে ভালোবাসি', 'நான் உன்னை காதலிக்கிறேன்',
  '愛してる', '我爱你', '사랑해', 'Eu te amo', 'Я тебя люблю', 'أحبك', 'Szeretlek',
  'Σ’ αγαπώ', 'Ik hou van jou', 'Jeg elsker dig', 'Nakupenda', 'Seni seviyorum'];

// her name appears after every few phrases
for (let i = PHRASES.length; i > 0; i -= 4) PHRASES.splice(i, 0, NAME + ' ♥');

const canvas = document.createElement('canvas');
canvas.width = canvas.height = 1024;
const ctx = canvas.getContext('2d');
const grad = ctx.createLinearGradient(0, 0, 0, 1024);   // tip -> base
grad.addColorStop(0, '#d81b45');
grad.addColorStop(0.5, '#a50d2f');
grad.addColorStop(1, '#4a0214');
ctx.fillStyle = grad;
ctx.fillRect(0, 0, 1024, 1024);
ctx.strokeStyle = 'rgba(60,0,15,0.25)';          // veins
ctx.lineWidth = 3;
for (let i = 0; i < 40; i++) {
  ctx.beginPath();
  ctx.moveTo(512, 1100);
  ctx.quadraticCurveTo(i * 26, 600, i * 26 + (Math.random() - 0.5) * 120, 0);
  ctx.stroke();
}
ctx.font = 'bold 34px serif';
let n = 0;
for (let y = 36; y < 1040; y += 44) {
  let x = -Math.random() * 100;
  while (x < 1024) {
    const word = PHRASES[n++ % PHRASES.length];
    ctx.fillStyle = n % 5 === 0 ? 'rgba(255,235,238,0.9)' : 'rgba(255,170,185,0.65)';
    ctx.fillText(word, x, y);
    x += ctx.measureText(word).width + 24;
  }
}
ctx.strokeStyle = 'rgba(255,120,150,0.6)';
ctx.lineWidth = 8;
ctx.strokeRect(0, 0, 1024, 1024);
const frontText = new THREE.CanvasTexture(canvas);
frontText.anisotropy = renderer.capabilities.getMaxAnisotropy();
const backText = frontText.clone();     // mirrored, so the inside reads correctly
backText.wrapS = THREE.RepeatWrapping;
backText.wrapT = THREE.RepeatWrapping;
backText.repeat.y = -1;
backText.needsUpdate = true;

scene.add(new THREE.AmbientLight(0xffffff, 0.35));
const sun = new THREE.DirectionalLight(0xfff0e8, 0.85);
sun.position.set(-3, 6, 4);
scene.add(sun);

// One bendable sheet per petal, wrapped in the text
const petals = [];
for (let i = 0; i < PETALS; i++) {
  const t = i / PETALS;
  const p = { t, angle: i * 2.4, length: 0.8 + 1.3 * t, tilt: 0.12 + 0.9 * t,
              geo: new THREE.PlaneGeometry(1, 1, 28, 24) };
  [[frontText, THREE.FrontSide], [backText, THREE.BackSide]].forEach(([map, side]) => {
    const mesh = new THREE.Mesh(p.geo, new THREE.MeshLambertMaterial({ map, side, emissiveMap: map, emissive: 0x444444,
      color: new THREE.Color().setScalar(0.55 + 0.4 * t) }));
    mesh.frustumCulled = false;
    rose.add(mesh);                     // turns together with the rose
  });
  petals.push(p);
}

// Dew drops: tiny glints sitting on the outer petals
const dewSpots = Array.from({ length: 60 }, (_, k) => ({
  p: 12 + (k * 7) % 16, u: 0.45 + Math.random() * 0.5, v: Math.random() * 1.6 - 0.8 }));
const dewGeo = new THREE.BufferGeometry();
dewGeo.setAttribute('position', new THREE.Float32BufferAttribute(new Float32Array(180), 3));
const dew = new THREE.Points(dewGeo, new THREE.PointsMaterial({
  color: '#fff4f8', size: 0.05, transparent: true, opacity: 0.85 }));
dew.frustumCulled = false;
rose.add(dew);

// Moves the sheets and the dots
function bloom(open) {
  petals.forEach(p => {
    const pos = p.geo.attributes.position, uv = p.geo.attributes.uv;
    for (let i = 0; i < pos.count; i++) {
      pos.setXYZ(i, ...petalPoint(p, uv.getY(i), uv.getX(i) * 2 - 1, open));
    }
    pos.needsUpdate = true;
    p.geo.computeVertexNormals();      // needed for shading
  });
  dewSpots.forEach((d, i) => {
    const [x, y, z] = petalPoint(petals[d.p], d.u, d.v, open);
    dewGeo.attributes.position.setXYZ(i, x, y + 0.02, z);
  });
  dewGeo.attributes.position.needsUpdate = true;
  const pos = geometry.attributes.position;
  dotsInfo.forEach((d, i) => {
    pos.setXYZ(i, ...petalPoint(petals[d.i], d.u, d.v, open));
  });
  pos.needsUpdate = true;
}
rose.frustumCulled = false;

// 3. Stem, leaves and stars
// Turns a list of x,y,z numbers into glowing dots
function makeDots(list, color, size) {
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(list, 3));
  return new THREE.Points(g, new THREE.PointsMaterial({
    color, size, transparent: true, opacity: 0.8,
    blending: THREE.AdditiveBlending, depthWrite: false
  }));
}

// Stem: a smooth tube along a curve
const curve = new THREE.CatmullRomCurve3([0, 0.25, 0.5, 0.75, 1].map(
  h => new THREE.Vector3(0.25 * Math.sin(h * 3), -3.8 * h, 0)));
const green = new THREE.MeshLambertMaterial({ color: '#2f6b35', emissive: '#0c210f' });
scene.add(new THREE.Mesh(new THREE.TubeGeometry(curve, 40, 0.065, 10), green));

// Leaf picture: green with a middle vein and side veins
const lc = document.createElement('canvas');
lc.width = lc.height = 256;
const lx = lc.getContext('2d');
lx.fillStyle = '#2e7038';
lx.fillRect(0, 0, 256, 256);
lx.strokeStyle = '#8fc07a';
for (let x = 10; x < 240; x += 30) {
  for (const y of [0, 256]) {
    lx.beginPath(); lx.moveTo(x, 128); lx.lineTo(x + 70, y); lx.stroke();
  }
}
lx.lineWidth = 5;
lx.beginPath(); lx.moveTo(0, 128); lx.lineTo(256, 128); lx.stroke();
const leafMap = new THREE.CanvasTexture(lc);

// Leaf: pointed, with a saw-tooth edge and a gentle fold
function addLeaf(h, side, length) {
  const g = new THREE.PlaneGeometry(1, 1, 40, 8);
  const pos = g.attributes.position, uv = g.attributes.uv;
  for (let i = 0; i < pos.count; i++) {
    const u = uv.getX(i), v = uv.getY(i) * 2 - 1;
    const teeth = 1 - 0.1 * ((u * 14) % 1) * Math.abs(v);
    const w = 0.36 * length * Math.pow(Math.sin(Math.PI * Math.pow(u, 0.75)), 0.8) * teeth;
    pos.setXYZ(i, side * u * length, 0.55 * u * length - 0.2 * u * u * length + v * w,
               v * w * 0.4 + 0.12 * Math.abs(v) * Math.sin(Math.PI * u));
  }
  g.computeVertexNormals();
  const leaf = new THREE.Mesh(g, new THREE.MeshLambertMaterial(
    { map: leafMap, emissiveMap: leafMap, emissive: 0x333333, side: THREE.DoubleSide }));
  leaf.position.set(0.25 * Math.sin(h * 3), -3.8 * h, 0);
  scene.add(leaf);
}
addLeaf(0.45, 1, 1.5);
addLeaf(0.65, -1, 1.4);
addLeaf(0.82, 1, 0.9);

// Sepals: small green points under the flower
const sepals = [];
for (let i = 0; i < 1500; i++) {
  const u = Math.random(), k = Math.floor(Math.random() * 5);
  const a = k * Math.PI * 0.4 + (Math.random() - 0.5) * (1 - u) * 0.8;
  sepals.push(Math.cos(a) * u * 0.9, -0.05 - 0.35 * u * u, Math.sin(a) * u * 0.9);
}
scene.add(makeDots(sepals, '#5fe0a8', 0.035));

// Sparkle ribbon spiralling around the rose
const ribbon = [];
for (let i = 0; i < 900; i++) {
  const h = i / 900, a = h * Math.PI * 5;
  const r = 2.4 - h + (Math.random() - 0.5) * 0.25;
  ribbon.push(Math.cos(a) * r, -2.8 + 3.8 * h + (Math.random() - 0.5) * 0.15, Math.sin(a) * r);
}
const swirl = makeDots(ribbon, '#ffb3d9', 0.035);
scene.add(swirl);

// Stars: random dots far around the flower, in 3 groups
const stars = [];
for (let k = 0; k < 3; k++) {
  const list = [];
  for (let i = 0; i < 150; i++) {
    list.push((Math.random() - 0.5) * 20, (Math.random() - 0.5) * 20,
              -Math.random() * 8 - 1);
  }
  stars.push(makeDots(list, '#ffffff', 0.05));
  scene.add(stars[k]);
}

// 4. Glow: a small, blurred copy of the picture laid on top
const glow = document.createElement('canvas');
glow.id = 'glow';
document.body.appendChild(glow);
const glowCtx = glow.getContext('2d');

// Camera journey: [time in seconds, camera position, point it looks at]
const FAR = [[0, 5.6, 8.8], [0, -0.8, 0]];
const NEAR = [[0, 5.2, 2.6], [0, 0.4, 0.1]];
const SHOTS = [[0, ...FAR], [6, ...FAR], [10, ...NEAR], [14, ...NEAR], [18, ...FAR]];

const ease = p => p * p * (3 - 2 * p);
const mix = (a, b, p) => a.map((x, i) => x + (b[i] - x) * p);

function moveCamera(seconds) {
  let k = 0;
  while (k < SHOTS.length - 2 && seconds > SHOTS[k + 1][0]) k++;
  const [t1, pos1, look1] = SHOTS[k];
  const [t2, pos2, look2] = SHOTS[k + 1];
  const p = ease(Math.min((seconds - t1) / (t2 - t1), 1));
  camera.position.set(...mix(pos1, pos2, p));
  camera.lookAt(...mix(look1, look2, p));
}

// 5. Magic layer: falling petals, and her name written in sparkles
const fx = document.createElement('canvas');
fx.style.cssText = 'position:fixed;top:0;left:0;pointer-events:none';
document.body.appendChild(fx);
const f = fx.getContext('2d');
let sparks = [];

function setupFx() {
  fx.width = innerWidth;
  fx.height = innerHeight;
  // write the name invisibly, then note where its pixels are
  f.font = 'italic bold ' + Math.min(innerWidth / 4.5, 110) + 'px Georgia, serif';
  f.textAlign = 'center';
  f.fillStyle = '#fff';
  f.fillText(NAME + ' ♥', fx.width / 2, fx.height * 0.86);
  const data = f.getImageData(0, 0, fx.width, fx.height).data;
  sparks = [];
  for (let y = 0; y < fx.height; y += 3) {
    for (let x = 0; x < fx.width; x += 3) {
      if (data[(y * fx.width + x) * 4 + 3] > 128) {
        sparks.push({ x, y, sx: Math.random() * fx.width, sy: Math.random() * fx.height,
                      d: x / fx.width * 1.5 });   // left letters arrive first
      }
    }
  }
}
setupFx();
addEventListener('resize', setupFx);

const falling = Array.from({ length: 35 }, () => ({
  x: Math.random(), y: Math.random(), size: 4 + Math.random() * 7,
  speed: 0.03 + Math.random() * 0.05, phase: Math.random() * 6
}));

function drawFx(t) {
  f.clearRect(0, 0, fx.width, fx.height);
  if (t > 5) {                                   // petals drift down
    f.globalAlpha = Math.min((t - 5) / 3, 0.85);
    f.fillStyle = '#d81b45';
    falling.forEach(p => {
      const y = ((p.y + t * p.speed) % 1.1) * fx.height - 20;
      const x = p.x * fx.width + Math.sin(t + p.phase) * 30;
      f.beginPath();
      f.ellipse(x, y, p.size, p.size * 0.6, t + p.phase, 0, Math.PI * 2);
      f.fill();
    });
    f.globalAlpha = 1;
  }
  if (t > 17) {                                  // sparkles gather into the name
    sparks.forEach((s, i) => {
      const p = ease(Math.min(Math.max((t - 17 - s.d) / 2, 0), 1));
      const twinkle = Math.sin(t * 4 + i) > 0.9;
      f.fillStyle = twinkle ? '#ffffff' : '#ff9ec4';
      const size = twinkle ? 3.5 : 2.4;
      f.fillRect(s.sx + (s.x - s.sx) * p, s.sy + (s.y - s.sy) * p, size, size);
    });
  }
}

// 6. Animate
const BLOOM_SECONDS = 6;
let startTime = null;
let started = false;
let audio = null;

// A soft music-box tune, made in code (no music file needed)
function playTune() {
  if (audio) audio.close();
  audio = new (window.AudioContext || window.webkitAudioContext)();
  const notes = [523, 659, 784, 988, 880, 784, 659, 587];
  for (let i = 0; i < 40; i++) {
    const osc = audio.createOscillator(), vol = audio.createGain();
    const when = audio.currentTime + i * 0.5;
    osc.frequency.value = notes[i % notes.length];
    vol.gain.setValueAtTime(0.12, when);
    vol.gain.exponentialRampToValueAtTime(0.001, when + 1.4);
    osc.connect(vol).connect(audio.destination);
    osc.start(when);
    osc.stop(when + 1.5);
  }
}

addEventListener('click', () => {   // tap to start or replay
  started = true;
  startTime = null;
  document.getElementById('start').style.display = 'none';
  playTune();
});

function animate(time) {
  requestAnimationFrame(animate);
  if (startTime === null || !started) startTime = time;   // wait for the tap
  const p = Math.min((time - startTime) / (BLOOM_SECONDS * 1000), 1);
  bloom(ease(p));                       // easing: slow start, slow end
  const seconds = (time - startTime) / 1000;
  moveCamera(seconds);
  drawFx(seconds);
  document.getElementById('title').style.opacity = seconds > 17 ? 1 : 0;
  rose.rotation.y += 0.004;
  swirl.rotation.y -= 0.008;
  stars.forEach((s, k) => {             // twinkle
    s.material.opacity = 0.5 + 0.4 * Math.sin(time * 0.002 + k * 2);
  });
  renderer.render(scene, camera);
  glow.width = innerWidth / 3;          // small copy = cheap, soft blur
  glow.height = innerHeight / 3;
  glowCtx.drawImage(renderer.domElement, 0, 0, glow.width, glow.height);
}
requestAnimationFrame(animate);

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});
</script>
</body>
</html>
