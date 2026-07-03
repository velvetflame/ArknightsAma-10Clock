<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue';
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

const host = ref(null);

let renderer;
let dialRenderer;
let scene;
let camera;
let overlayGroup;
let animationFrame = 0;
let resizeObserver;
let crystalGroup;
let instrumentGroup;
let handsGroup;
let secondHand;
let minuteHand;
let hourHand;
let sweepGlow;
let groundMaterial;
let pmremGenerator;
let crystalMesh;
let crystalMaterial;
let innerCrystal;
let edgeLines;
let mineralVeins = [];
let lensStreak;
let mineralCloud;
let tangentWaveRings = [];
const clock = new THREE.Clock();

const TAU = Math.PI * 2;
const CLOCK_OFFSET = new THREE.Vector3(0.42, 0, 0.02);
const HANDS_OFFSET = new THREE.Vector3(-0.1, -0.8, 0.14);
const SECOND_HAND_COLOR = 0xb6ff00;
const PRIMARY_HAND_COLOR = 0xffffff;
const DIAL_LAYER = 1;
const CRYSTAL_LAYER = 2;
const TANGENT_WAVE_SPEED = 0.04;
const TANGENT_WAVE_START_RADIUS = 0.14;
const TANGENT_WAVE_SPAN = 3.8;
const TANGENT_WAVE_END_RADIUS = TANGENT_WAVE_START_RADIUS + TANGENT_WAVE_SPAN;
const TANGENT_WAVE_ROTATION = 0.2;
const TANGENT_RING_THICKNESS = 0.03;

onMounted(() => {
  initScene();
  resize();
  animate();

  resizeObserver = new ResizeObserver(resize);
  resizeObserver.observe(host.value);
});

onBeforeUnmount(() => {
  cancelAnimationFrame(animationFrame);
  resizeObserver?.disconnect();
  renderer?.dispose();
  dialRenderer?.dispose();
  groundMaterial?.dispose();
  pmremGenerator?.dispose();
  host.value?.replaceChildren();
});

function initScene() {
  scene = new THREE.Scene();
  scene.fog = new THREE.FogExp2(0x07100c, 0.045);

  camera = new THREE.PerspectiveCamera(42, 1, 0.1, 80);
  camera.position.set(0, 8.2, 7.1);
  camera.lookAt(0.8, 0.35, 0);

  dialRenderer = makeRenderer('dial-layer');
  renderer = makeRenderer('crystal-layer');
  host.value.append(dialRenderer.domElement, renderer.domElement);

  pmremGenerator = new THREE.PMREMGenerator(renderer);
  scene.environment = pmremGenerator.fromScene(createCrystalEnvironment(), 0.04).texture;

  addLights();
  addGround();
  overlayGroup = new THREE.Group();
  overlayGroup.position.copy(CLOCK_OFFSET);
  overlayGroup.layers.enable(DIAL_LAYER);
  overlayGroup.layers.enable(CRYSTAL_LAYER);
  scene.add(overlayGroup);
  addInstrumentDial();
  addGreenMarkers();
  addCrystal();
  addAtmospherics();
}

function makeRenderer(className) {
  const layerRenderer = new THREE.WebGLRenderer({
    antialias: true,
    alpha: true,
    powerPreference: 'high-performance',
  });
  layerRenderer.domElement.className = className;
  layerRenderer.setClearColor(0x07100c, 0);
  layerRenderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.75));
  layerRenderer.outputColorSpace = THREE.SRGBColorSpace;
  layerRenderer.toneMapping = THREE.ACESFilmicToneMapping;
  layerRenderer.toneMappingExposure = 1.18;
  return layerRenderer;
}

function addLights() {
  const ambient = new THREE.HemisphereLight(0x8ca984, 0x030706, 0.82);
  enableRenderLayers(ambient);
  scene.add(ambient);

  const key = new THREE.DirectionalLight(0xf6fff2, 2.8);
  key.position.set(-3.8, 7.2, 4.6);
  enableRenderLayers(key);
  scene.add(key);

  const rim = new THREE.DirectionalLight(0xcaff35, 4.8);
  rim.position.set(4.5, 5.4, -2.6);
  enableRenderLayers(rim);
  scene.add(rim);

  const core = new THREE.PointLight(0xb7ff26, 18, 9.5, 1.6);
  core.position.set(CLOCK_OFFSET.x + 0.06, 1.2, CLOCK_OFFSET.z + 0.04);
  enableRenderLayers(core);
  scene.add(core);

  const floorKick = new THREE.PointLight(0xd8ff5a, 7.5, 5.2, 2.2);
  floorKick.position.set(CLOCK_OFFSET.x - 0.55, 0.18, CLOCK_OFFSET.z + 0.92);
  enableRenderLayers(floorKick);
  scene.add(floorKick);

  const whiteGlint = new THREE.DirectionalLight(0xffffff, 3.8);
  whiteGlint.position.set(-0.8, 2.1, 5.8);
  enableRenderLayers(whiteGlint);
  scene.add(whiteGlint);
}

function enableRenderLayers(object) {
  object.layers.enable(DIAL_LAYER);
  object.layers.enable(CRYSTAL_LAYER);
}

function setLayerRecursive(object, layer) {
  object.layers.set(layer);
  object.children.forEach((child) => setLayerRecursive(child, layer));
}

function createCrystalEnvironment() {
  const envScene = new THREE.Scene();
  envScene.background = new THREE.Color(0x07100c);

  const room = new THREE.Mesh(
    new THREE.BoxGeometry(14, 14, 14),
    [
      makeEnvMaterial(0x162116),
      makeEnvMaterial(0x233619),
      makeEnvMaterial(0xf4fff1, 3.2),
      makeEnvMaterial(0x06100c),
      makeEnvMaterial(0xa7ff1f, 2.4),
      makeEnvMaterial(0x070b0a),
    ]
  );
  room.geometry.scale(-1, 1, 1);
  envScene.add(room);

  [
    [-4.2, 0.4, -3.4, 0xffffff, 4.2, 0.18, 5.8, -0.45],
    [4.0, 2.2, 2.8, 0xbaff26, 3.6, 0.12, 5.2, 0.4],
    [0.2, 5.2, -2.4, 0xeaffbc, 3.9, 0.16, 4.6, 0.05],
    [-2.2, -1.2, 4.6, 0x0a0f0b, 5.0, 0.28, 4.8, -0.2],
  ].forEach(([x, y, z, color, width, height, intensity, rot]) => {
    const panel = new THREE.Mesh(
      new THREE.PlaneGeometry(width, height),
      new THREE.MeshBasicMaterial({
        color: new THREE.Color(color).multiplyScalar(intensity),
        transparent: true,
        opacity: 1,
        side: THREE.DoubleSide,
      })
    );
    panel.position.set(x, y, z);
    panel.rotation.set(0.25, rot, 0.08);
    envScene.add(panel);
  });

  return envScene;
}

function makeEnvMaterial(color, intensity = 1) {
  return new THREE.MeshBasicMaterial({ color: new THREE.Color(color).multiplyScalar(intensity), side: THREE.BackSide });
}

function addGround() {
  groundMaterial = new THREE.ShaderMaterial({
    transparent: true,
    depthWrite: false,
    uniforms: {
      uTime: { value: 0 },
      uColorA: { value: new THREE.Color(0x07110d) },
      uColorB: { value: new THREE.Color(0x182313) },
      uColorC: { value: new THREE.Color(0x314126) },
    },
    vertexShader: `
      varying vec2 vUv;

      void main() {
        vUv = uv;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `,
    fragmentShader: `
      precision highp float;

      uniform float uTime;
      uniform vec3 uColorA;
      uniform vec3 uColorB;
      uniform vec3 uColorC;
      varying vec2 vUv;

      float hash(vec2 p) {
        p = fract(p * vec2(123.34, 456.21));
        p += dot(p, p + 45.32);
        return fract(p.x * p.y);
      }

      float noise(vec2 p) {
        vec2 i = floor(p);
        vec2 f = fract(p);
        vec2 u = f * f * (3.0 - 2.0 * f);
        return mix(
          mix(hash(i + vec2(0.0, 0.0)), hash(i + vec2(1.0, 0.0)), u.x),
          mix(hash(i + vec2(0.0, 1.0)), hash(i + vec2(1.0, 1.0)), u.x),
          u.y
        );
      }

      float fbm(vec2 p) {
        float value = 0.0;
        float amp = 0.52;
        for (int i = 0; i < 5; i++) {
          value += noise(p) * amp;
          p *= 2.04;
          amp *= 0.48;
        }
        return value;
      }

      void main() {
        vec2 p = vUv - 0.5;
        float r = length(p);
        float base = fbm(vUv * 7.0 + vec2(uTime * 0.012, -uTime * 0.006));
        float fine = fbm(vUv * 42.0);
        float blades = smoothstep(0.78, 0.98, abs(sin((p.x * 58.0 + p.y * 29.0) + fine * 7.0)));
        float scan = smoothstep(0.9, 0.97, abs(sin((p.x - p.y) * 120.0)));
        float centerLight = smoothstep(0.68, 0.04, r);
        float vignette = smoothstep(0.78, 0.2, r);
        vec3 color = mix(uColorA, uColorB, base);
        color = mix(color, uColorC, blades * 0.1);
        color += vec3(0.18, 0.28, 0.08) * centerLight * 0.34;
        color -= scan * 0.012;
        color *= vignette;
        gl_FragColor = vec4(color, 0.34);
      }
    `,
  });

  const ground = new THREE.Mesh(new THREE.PlaneGeometry(34, 34, 1, 1), groundMaterial);
  ground.rotation.x = -Math.PI / 2;
  ground.position.y = -0.06;
  ground.layers.set(DIAL_LAYER);
  scene.add(ground);
}

function addInstrumentDial() {
  instrumentGroup = new THREE.Group();
  instrumentGroup.rotation.y = -0.15;
  overlayGroup.add(instrumentGroup);

  addTangentWaveRings();

  for (let i = 0; i < 60; i += 1) {
    const angle = (i / 60) * TAU;
    const major = i % 5 === 0;
    const inner = major ? 3.25 : 3.37;
    const outer = major ? 3.55 : 3.48;
    addRadialLine(inner, outer, angle, major ? 0xffffff : 0xe8f5ee, major ? 0.62 : 0.42);
  }

  handsGroup = new THREE.Group();
  handsGroup.position.copy(HANDS_OFFSET);
  secondHand = makeHand(4.32, 0.035, SECOND_HAND_COLOR, 1, -0.68, 0.13, 34);
  minuteHand = makeHand(3.12, 0.035, PRIMARY_HAND_COLOR, 1, -0.42, 0.12, 32);
  hourHand = makeHand(2.12, 0.06, PRIMARY_HAND_COLOR, 1, -0.3, 0.11, 31);
  handsGroup.add(hourHand, minuteHand, secondHand);
  handsGroup.add(makeHandCenterCap());
  instrumentGroup.add(handsGroup);

  const centerPin = new THREE.Mesh(
    new THREE.CylinderGeometry(0.12, 0.12, 0.03, 40),
    new THREE.MeshBasicMaterial({ color: 0xeaffdd, transparent: true, opacity: 1 })
  );
  centerPin.position.y = 0.04;
  instrumentGroup.add(centerPin);

  addGaugeBlocks(-2.95, -1.95, -0.7);
  addGaugeBlocks(2.78, -2.45, 0.88);
  addChecker(-2.05, 0.64, 0.46);
  addChecker(-2.92, -2.75, -0.2);
  addChecker(3.25, -0.78, 0.1);

  addGroundLabel('QUADRANT III', -0.95, -0.78, -0.53, 0.34, 0.78);
  addGroundLabel('QUADRANT IV', -1.14, -1.14, -0.55, 0.3, 0.74);
  addGroundLabel('QUADRANT II', 0.85, -1.7, -0.23, 0.26, 0.6);
  addGroundLabel('local', -2.32, -3.35, 0.46, 0.22, 0.52);
  addGroundLabel('phase vector offset', -3.08, 1.28, -0.7, 0.18, 0.55);
  setLayerRecursive(instrumentGroup, DIAL_LAYER);
}

function addCircleLine(radius, color, opacity, segments, y, start = 0, end = TAU) {
  const points = [];
  const sweep = end - start;
  for (let i = 0; i <= segments; i += 1) {
    const angle = start + (i / segments) * sweep;
    points.push(new THREE.Vector3(Math.cos(angle) * radius, y + 0.02, Math.sin(angle) * radius));
  }
  const geometry = new THREE.BufferGeometry().setFromPoints(points);
  const material = new THREE.LineBasicMaterial({
    color,
    transparent: true,
    opacity,
    depthWrite: false,
  });
  instrumentGroup.add(new THREE.Line(geometry, material));
}

function addTangentWaveRings() {
  tangentWaveRings = [];
  const tangent = new THREE.Vector3(-4, 0.038, -0.38);
  const expandDir = new THREE.Vector2(
    Math.cos(TANGENT_WAVE_ROTATION),
    Math.sin(TANGENT_WAVE_ROTATION)
  );

  for (let i = 0; i < 4; i += 1) {
    const ring = new THREE.Mesh(
      makeRingGeometry(TANGENT_WAVE_START_RADIUS, TANGENT_RING_THICKNESS, 280),
      new THREE.MeshBasicMaterial({
        color: 0xeaf8f2,
        transparent: true,
        opacity: 1,
        depthWrite: false,
        blending: THREE.AdditiveBlending,
        side: THREE.DoubleSide,
      })
    );
    ring.rotation.x = -Math.PI / 2;
    ring.renderOrder = 10;
    ring.userData.phase = i / 4;
    ring.userData.tangent = tangent;
    ring.userData.expandDir = expandDir;
    instrumentGroup.add(ring);
    tangentWaveRings.push(ring);
  }

  const terminalRing = new THREE.Mesh(
    makeRingGeometry(TANGENT_WAVE_END_RADIUS, TANGENT_RING_THICKNESS, 280),
    new THREE.MeshBasicMaterial({
      color: 0xeaf8f2,
      transparent: true,
      opacity: 0.24,
      depthWrite: false,
      blending: THREE.AdditiveBlending,
      side: THREE.DoubleSide,
    })
  );
  terminalRing.rotation.x = -Math.PI / 2;
  terminalRing.renderOrder = 10;
  terminalRing.position.set(
    tangent.x + expandDir.x * TANGENT_WAVE_END_RADIUS,
    tangent.y - 0.001,
    tangent.z + expandDir.y * TANGENT_WAVE_END_RADIUS
  );
  instrumentGroup.add(terminalRing);
}

function makeRingGeometry(radius, thickness, segments) {
  const geometry = new THREE.BufferGeometry();
  const positions = new Float32Array((segments + 1) * 2 * 3);
  const indices = [];

  for (let i = 0; i < segments; i += 1) {
    const a = i * 2;
    indices.push(a, a + 1, a + 2, a + 1, a + 3, a + 2);
  }

  geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
  geometry.setIndex(indices);
  geometry.userData.segments = segments;
  updateRingGeometry(geometry, radius, thickness);
  geometry.boundingSphere = new THREE.Sphere(new THREE.Vector3(), TANGENT_WAVE_END_RADIUS + thickness);
  return geometry;
}

function updateRingGeometry(geometry, radius, thickness) {
  const positions = geometry.attributes.position;
  const segments = geometry.userData.segments;
  const inner = Math.max(0.001, radius - thickness * 0.5);
  const outer = radius + thickness * 0.5;

  for (let i = 0; i <= segments; i += 1) {
    const angle = (i / segments) * TAU;
    const cos = Math.cos(angle);
    const sin = Math.sin(angle);
    const index = i * 2;

    positions.setXYZ(index, cos * inner, sin * inner, 0);
    positions.setXYZ(index + 1, cos * outer, sin * outer, 0);
  }

  positions.needsUpdate = true;
}

function addRadialLine(inner, outer, angle, color, opacity) {
  const points = [
    new THREE.Vector3(Math.cos(angle) * inner, 0.04, Math.sin(angle) * inner),
    new THREE.Vector3(Math.cos(angle) * outer, 0.04, Math.sin(angle) * outer),
  ];
  const line = new THREE.Line(
    new THREE.BufferGeometry().setFromPoints(points),
    new THREE.LineBasicMaterial({ color, transparent: true, opacity, depthWrite: false })
  );
  instrumentGroup.add(line);
}

function makeHand(length, width, color, opacity, tail, y = 0.11, renderOrder = 30) {
  const shape = new THREE.Shape();
  shape.moveTo(-width, tail);
  shape.lineTo(width, tail);
  shape.lineTo(width * 0.72, length + 0.08);
  shape.lineTo(-width * 0.72, length + 0.08);
  shape.lineTo(-width, tail);

  const geometry = new THREE.ShapeGeometry(shape);
  const material = new THREE.MeshBasicMaterial({
    color,
    transparent: false,
    opacity: 1,
    depthWrite: true,
    depthTest: false,
    fog: false,
    toneMapped: false,
    side: THREE.DoubleSide,
  });
  const mesh = new THREE.Mesh(geometry, material);
  mesh.rotation.x = -Math.PI / 2;
  mesh.position.y = y;
  mesh.renderOrder = renderOrder;
  return mesh;
}

function makeHandCenterCap() {
  const cap = new THREE.Mesh(
    new THREE.CylinderGeometry(0.16, 0.16, 0.035, 48),
    new THREE.MeshBasicMaterial({
      color: SECOND_HAND_COLOR,
      transparent: false,
      opacity: 1,
      depthWrite: true,
      depthTest: false,
      fog: false,
      toneMapped: false,
    })
  );
  cap.position.y = 0.155;
  cap.renderOrder = 40;
  return cap;
}

function addGaugeBlocks(x, z, angle) {
  const group = new THREE.Group();
  group.position.set(x, 0.055, z);
  group.rotation.y = -angle;

  const material = new THREE.MeshBasicMaterial({
    color: 0xf2fff9,
    transparent: true,
    opacity: 0.58,
    depthWrite: false,
  });

  for (let i = 0; i < 16; i += 1) {
    const block = new THREE.Mesh(new THREE.PlaneGeometry(0.045, 0.34 + i * 0.012), material);
    block.rotation.x = -Math.PI / 2;
    block.position.x = i * 0.07;
    group.add(block);
  }

  instrumentGroup.add(group);
}

function addChecker(x, z, angle) {
  const group = new THREE.Group();
  group.position.set(x, 0.06, z);
  group.rotation.y = -angle;

  const material = new THREE.MeshBasicMaterial({
    color: 0xffffff,
    transparent: true,
    opacity: 0.82,
    depthWrite: false,
    side: THREE.DoubleSide,
  });

  const coords = [
    [0, 0],
    [1, 0],
    [2, 0],
    [1, 1],
    [2, 1],
    [3, 1],
    [0, 2],
    [1, 2],
    [2, 2],
  ];

  coords.forEach(([cx, cz]) => {
    const tile = new THREE.Mesh(new THREE.PlaneGeometry(0.12, 0.12), material);
    tile.rotation.x = -Math.PI / 2;
    tile.position.set((cx - 1.5) * 0.15, 0, (cz - 1) * 0.15);
    group.add(tile);
  });

  instrumentGroup.add(group);
}

function addGroundLabel(text, x, z, angle, scale, opacity) {
  const canvas = document.createElement('canvas');
  canvas.width = 512;
  canvas.height = 128;
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = `rgba(245,255,248,${opacity})`;
  ctx.font = '700 44px Arial, sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText(text, canvas.width / 2, canvas.height / 2);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  const material = new THREE.MeshBasicMaterial({
    map: texture,
    transparent: true,
    opacity,
    depthWrite: false,
    side: THREE.DoubleSide,
  });
  const label = new THREE.Mesh(new THREE.PlaneGeometry(1.9 * scale, 0.48 * scale), material);
  label.rotation.set(-Math.PI / 2, 0, angle);
  label.position.set(x, 0.065, z);
  instrumentGroup.add(label);
}

function addStoneFragments() {
  const stoneMaterial = new THREE.MeshStandardMaterial({
    color: 0x6f827e,
    roughness: 0.86,
    metalness: 0.04,
    transparent: true,
    opacity: 0.66,
  });

  const arcs = [
    { start: 2.28, end: 3.92, count: 24, radius: 3.52, width: 0.18 },
    { start: 4.02, end: 5.18, count: 18, radius: 3.42, width: 0.14 },
  ];

  arcs.forEach((arc) => {
    for (let i = 0; i < arc.count; i += 1) {
      const t = i / Math.max(1, arc.count - 1);
      const angle = arc.start + (arc.end - arc.start) * t;
      const length = 0.72 + Math.sin(i * 1.7) * 0.18;
      const block = new THREE.Mesh(new THREE.BoxGeometry(arc.width, 0.14, length), stoneMaterial);
      block.position.set(Math.cos(angle) * arc.radius, 0.045, Math.sin(angle) * arc.radius);
      block.rotation.y = -angle + Math.PI * 0.5 + Math.sin(i * 2.3) * 0.09;
      block.rotation.z = Math.sin(i * 1.1) * 0.05;
      block.scale.x = 0.75 + Math.random() * 0.45;
      scene.add(block);
    }
  });

  const shardMaterial = stoneMaterial.clone();
  shardMaterial.color = new THREE.Color(0x7f918d);
  for (let i = 0; i < 4; i += 1) {
    const shard = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.2, 2.25), shardMaterial);
    shard.position.set(3.1 + i * 0.1, 0.08 + i * 0.012, 0.66 - i * 0.24);
    shard.rotation.y = -0.58 + i * 0.06;
    shard.rotation.z = 0.12;
    scene.add(shard);
  }
}

function addGreenMarkers() {
  const material = new THREE.MeshBasicMaterial({
    color: 0x9fc71c,
    transparent: true,
    opacity: 0.58,
    side: THREE.DoubleSide,
    depthWrite: false,
  });

  const clusters = [
    [2.35, 1.55, 8],
    [2.18, -2.25, 14],
    [-3.22, -1.18, 5],
    [3.55, -1.95, 4],
  ];

  clusters.forEach(([x, z, count], clusterIndex) => {
    for (let i = 0; i < count; i += 1) {
      const shape = new THREE.Shape();
      shape.moveTo(0, 0.16);
      shape.lineTo(-0.15, -0.12);
      shape.lineTo(0.17, -0.12);
      shape.lineTo(0, 0.16);
      const marker = new THREE.Mesh(new THREE.ShapeGeometry(shape), material);
      marker.rotation.set(-Math.PI / 2, 0, Math.sin((i + clusterIndex) * 1.9) * Math.PI);
      marker.position.set(
        x + Math.sin(i * 1.71) * 0.44,
        0.08,
        z + Math.cos(i * 1.27) * 0.42
      );
      marker.scale.setScalar(0.64 + ((i + clusterIndex) % 3) * 0.18);
      marker.layers.set(DIAL_LAYER);
      overlayGroup.add(marker);
    }
  });
}

function addCentralBed() {
  const cushionMaterial = new THREE.MeshStandardMaterial({
    color: 0x111414,
    roughness: 0.68,
    metalness: 0.12,
  });
  const rimMaterial = new THREE.MeshStandardMaterial({
    color: 0xb0715c,
    roughness: 0.72,
    metalness: 0.08,
  });
  const clothMaterial = new THREE.MeshStandardMaterial({
    color: 0xd7ded9,
    roughness: 0.92,
    metalness: 0,
  });

  const cushionA = new THREE.Mesh(new THREE.CylinderGeometry(0.82, 0.96, 0.12, 56), cushionMaterial);
  cushionA.position.set(-0.1, 0.11, -0.08);
  cushionA.scale.set(1.42, 1, 0.58);
  cushionA.rotation.y = 0.42;
  scene.add(cushionA);

  const cushionB = cushionA.clone();
  cushionB.position.set(0.3, 0.12, -0.2);
  cushionB.rotation.y = -0.78;
  cushionB.scale.set(1.0, 1, 0.45);
  scene.add(cushionB);

  const rim = new THREE.Mesh(new THREE.BoxGeometry(1.85, 0.08, 0.12), rimMaterial);
  rim.position.set(-0.18, 0.09, 0.54);
  rim.rotation.y = -0.42;
  scene.add(rim);

  const clothShape = new THREE.Shape();
  clothShape.moveTo(-0.55, -0.42);
  clothShape.lineTo(-0.12, -0.58);
  clothShape.lineTo(0.62, -0.38);
  clothShape.lineTo(0.72, 0.28);
  clothShape.lineTo(0.08, 0.55);
  clothShape.lineTo(-0.62, 0.32);
  clothShape.lineTo(-0.55, -0.42);
  const cloth = new THREE.Mesh(new THREE.ShapeGeometry(clothShape), clothMaterial);
  cloth.rotation.x = -Math.PI / 2;
  cloth.rotation.z = -0.24;
  cloth.position.set(0.04, 0.2, -0.05);
  scene.add(cloth);
}

function addCrystal() {
  crystalGroup = new THREE.Group();
  crystalGroup.position.set(0.4, 1.3, 0);
  crystalGroup.scale.set(0.53, 0.65, 0.53);
  overlayGroup.add(crystalGroup);

  const jadeTexture = loadJadeTexture();
  loadCrystalModel(jadeTexture);

  setLayerRecursive(crystalGroup, CRYSTAL_LAYER);
}

function loadJadeTexture() {
  const texture = new THREE.TextureLoader().load(new URL('../../texture.png', import.meta.url).href);
  texture.colorSpace = THREE.SRGBColorSpace;
  texture.wrapS = THREE.RepeatWrapping;
  texture.wrapT = THREE.RepeatWrapping;
  texture.repeat.set(0.72, 0.82);
  texture.offset.set(0.03, 0.02);
  texture.rotation = -0.08;
  texture.center.set(0.5, 0.5);
  texture.anisotropy = renderer.capabilities.getMaxAnisotropy?.() ?? 1;
  return texture;
}

function makeJadeMaterial(jadeTexture) {
  const material = new THREE.MeshPhysicalMaterial({
    map: jadeTexture,
    bumpMap: jadeTexture,
    roughnessMap: jadeTexture,
    color: 0x3c8a72,
    emissive: 0x010605,
    emissiveIntensity: 0.008,
    roughness: 0.52,
    metalness: 0,
    transmission: 0,
    thickness: 0,
    ior: 1.49,
    envMapIntensity: 1.28,
    specularIntensity: 0.58,
    specularColor: new THREE.Color(0xbfffe8),
    clearcoat: 0.4,
    clearcoatRoughness: 0.3,
    bumpScale: 0.03,
    flatShading: true,
    transparent: false,
    opacity: 1,
    side: THREE.DoubleSide,
  });

  material.onBeforeCompile = (shader) => {
    shader.uniforms.uTime = { value: 0 };
    material.userData.shader = shader;

    shader.vertexShader = shader.vertexShader
      .replace(
        '#include <common>',
        `#include <common>
        attribute float crystalY;
        varying float vCrystalY;
        varying vec3 vWorldPosition;
        varying vec3 vWorldNormal;`
      )
      .replace(
        '#include <begin_vertex>',
        `#include <begin_vertex>
        vCrystalY = crystalY;
        vWorldPosition = (modelMatrix * vec4(position, 1.0)).xyz;
        vWorldNormal = normalize(mat3(modelMatrix) * normal);`
      );

    shader.fragmentShader = shader.fragmentShader
      .replace(
        '#include <common>',
        `#include <common>
        uniform float uTime;
        varying float vCrystalY;
        varying vec3 vWorldPosition;
        varying vec3 vWorldNormal;`
      )
      .replace(
        '#include <map_fragment>',
        `#include <map_fragment>
        float jadeLuma = dot(diffuseColor.rgb, vec3(0.299, 0.587, 0.114));
        vec3 lowSatJade = mix(vec3(jadeLuma), diffuseColor.rgb, 0.52);
        vec3 cyanJade = vec3(0.025, 0.19, 0.15);
        vec3 viewDir = normalize(cameraPosition - vWorldPosition);
        vec3 facetNormal = normalize(vWorldNormal);
        float facing = abs(dot(facetNormal, viewDir));
        float viewGate = smoothstep(0.24, 0.46, facing) * (1.0 - smoothstep(0.72, 0.94, facing));
        float lightGate = pow(max(dot(facetNormal, normalize(vec3(-0.42, 0.58, 0.7))), 0.0), 2.2);
        float shimmer = 0.9 + 0.1 * sin(uTime * 0.65 + vCrystalY * 8.0);
        float texturePresence = clamp(0.08 + (viewGate * 0.78 + lightGate * 0.34) * shimmer, 0.08, 0.86);
        diffuseColor.rgb = mix(cyanJade, lowSatJade, texturePresence);
        float middleShadow = 1.0 - smoothstep(0.04, 0.4, abs(vCrystalY - 0.5));
        diffuseColor.rgb *= mix(1.0, 0.12, middleShadow);`
      );
  };

  crystalMaterial = material;
  return material;
}

function loadCrystalModel(jadeTexture) {
  const loader = new GLTFLoader();
  loader.load(
    new URL('../../green crystal 3d model.glb', import.meta.url).href,
    (gltf) => {
      const model = gltf.scene;
      const material = makeJadeMaterial(jadeTexture);
      const edgeGroup = new THREE.Group();

      model.traverse((object) => {
        if (!object.isMesh) return;

        object.material = material;
        object.castShadow = false;
        object.receiveShadow = false;
        object.renderOrder = 4;
        object.geometry.computeVertexNormals();
        applyCrystalUv(object.geometry);

        const edges = new THREE.LineSegments(
          new THREE.EdgesGeometry(object.geometry, 10),
          new THREE.LineBasicMaterial({
            color: 0xf1ffc1,
            transparent: true,
            opacity: 0.14,
            depthWrite: false,
            blending: THREE.AdditiveBlending,
          })
        );
        edges.position.copy(object.position);
        edges.rotation.copy(object.rotation);
        edges.scale.copy(object.scale);
        edgeGroup.add(edges);
      });

      const box = new THREE.Box3().setFromObject(model);
      const size = new THREE.Vector3();
      const center = new THREE.Vector3();
      box.getSize(size);
      box.getCenter(center);
      model.position.sub(center);
      edgeGroup.position.sub(center);

      const targetHeight = 3.05;
      const modelScale = targetHeight / Math.max(size.y, 0.001);
      model.scale.multiplyScalar(modelScale);
      edgeGroup.scale.multiplyScalar(modelScale);

      crystalMesh = model;
      edgeLines = edgeGroup;
      crystalGroup.add(model, edgeGroup);
      setLayerRecursive(model, CRYSTAL_LAYER);
      setLayerRecursive(edgeGroup, CRYSTAL_LAYER);
    },
    undefined,
    (error) => {
      console.error('Failed to load crystal model', error);
    }
  );
}

function applyCrystalUv(geometry) {
  const position = geometry.attributes.position;
  if (!position) return;

  geometry.computeBoundingBox();
  const box = geometry.boundingBox;
  const size = new THREE.Vector3();
  box.getSize(size);
  const minY = box.min.y;
  const height = Math.max(size.y, 0.001);
  const uvs = [];
  const crystalY = [];

  for (let i = 0; i < position.count; i += 1) {
    const x = position.getX(i);
    const y = position.getY(i);
    const z = position.getZ(i);
    const angle = Math.atan2(z, x);
    const u = ((angle + Math.PI) / TAU) * 1.85;
    const normalizedY = (y - minY) / height;
    const v = normalizedY * 2.25;
    uvs.push(u, v);
    crystalY.push(normalizedY);
  }

  geometry.setAttribute('uv', new THREE.Float32BufferAttribute(uvs, 2));
  geometry.setAttribute('crystalY', new THREE.Float32BufferAttribute(crystalY, 1));
}

function createCalciteGeometry() {
  const sides = 6;
  const normals = [];
  const positions = [];
  const uvs = [];
  const sections = [
    { topY: 1.58, midY: 0.78, bottomY: -0.03, topR: 0.17, midR: 0.58, bottomR: 0.22, twist: 0.0 },
    { topY: -0.03, midY: -0.64, bottomY: -1.32, topR: 0.22, midR: 0.52, bottomR: 0.18, twist: 0.12 },
  ];

  sections.forEach((section, sectionIndex) => {
    for (let i = 0; i < sides; i += 1) {
      const next = (i + 1) % sides;
      const angle = (i / sides) * TAU + Math.PI / 6 + section.twist;
      const nextAngle = (next / sides) * TAU + Math.PI / 6 + section.twist;
      const centerAngle = angle + Math.PI / sides;
      const facetWidth = sectionIndex === 0 ? 0.22 : 0.2;

      const top = polarVertex(centerAngle, section.topY, section.topR * 0.72, 0.76);
      const bottom = polarVertex(centerAngle + 0.03, section.bottomY, section.bottomR * 0.78, 0.76);
      const left = polarVertex(angle + facetWidth, section.midY, section.midR * facetAsym(i), 0.96);
      const right = polarVertex(nextAngle - facetWidth, section.midY + Math.sin(i * 1.7) * 0.025, section.midR * facetAsym(next), 0.96);

      pushFace(top, left, right);
      pushFace(bottom, right, left);

      const bridgeTop = polarVertex(nextAngle - 0.03, section.topY, section.topR * 0.66, 0.76);
      const bridgeBottom = polarVertex(nextAngle + 0.02, section.bottomY, section.bottomR * 0.7, 0.76);
      pushFace(top, right, bridgeTop);
      pushFace(bottom, bridgeBottom, right);
    }
  });

  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
  geometry.setAttribute('normal', new THREE.Float32BufferAttribute(normals, 3));
  geometry.setAttribute('uv', new THREE.Float32BufferAttribute(uvs, 2));
  geometry.computeBoundingSphere();
  return geometry;

  function pushFace(a, b, c) {
    const normal = new THREE.Vector3().subVectors(b, a).cross(new THREE.Vector3().subVectors(c, a)).normalize();
    [a, b, c].forEach((vertex) => {
      positions.push(vertex.x, vertex.y, vertex.z);
      normals.push(normal.x, normal.y, normal.z);
      uvs.push(makeCrystalU(vertex), THREE.MathUtils.clamp((vertex.y + 1.32) / 3.42, 0, 1));
    });
  }

  function makeCrystalU(vertex) {
    return (Math.atan2(vertex.z, vertex.x) + Math.PI) / TAU;
  }

  function polarVertex(angle, y, radius, zScale) {
    return new THREE.Vector3(Math.cos(angle) * radius, y, Math.sin(angle) * radius * zScale);
  }

  function facetAsym(index) {
    return 1 + Math.sin(index * 1.91) * 0.06;
  }
}

function addCrystalVeins() {
  mineralVeins = [];
  const veinTexture = makeCrystalVeinTexture();
  const configs = [
    { x: -0.18, y: 0.22, z: 0.47, rx: -0.1, ry: -0.28, rz: 0.08, sx: 0.42, sy: 1.28, opacity: 0.34 },
    { x: 0.18, y: 0.05, z: 0.42, rx: -0.02, ry: 0.3, rz: -0.12, sx: 0.34, sy: 1.0, opacity: 0.28 },
    { x: 0.0, y: 0.58, z: -0.4, rx: 0.04, ry: Math.PI, rz: 0.18, sx: 0.32, sy: 0.9, opacity: 0.22 },
  ];

  configs.forEach((config) => {
    const plane = new THREE.Mesh(
      new THREE.PlaneGeometry(config.sx, config.sy),
      new THREE.MeshBasicMaterial({
        map: veinTexture,
        transparent: true,
        opacity: config.opacity,
        depthWrite: false,
        side: THREE.DoubleSide,
        blending: THREE.NormalBlending,
      })
    );
    plane.position.set(config.x, config.y, config.z);
    plane.userData.baseY = config.y;
    plane.rotation.set(config.rx, config.ry, config.rz);
    mineralVeins.push(plane);
    crystalGroup.add(plane);
  });
}

function addMineralCloud() {
  const geometry = new THREE.BufferGeometry();
  const positions = [];
  const colors = [];

  for (let i = 0; i < 140; i += 1) {
    const y = -0.72 + Math.random() * 1.7;
    const radius = 0.08 + Math.random() * 0.3 * (1 - Math.abs(y) * 0.28);
    const angle = Math.random() * TAU;
    positions.push(Math.cos(angle) * radius, y, 0.08 + Math.sin(angle) * radius * 0.62);

    const bright = Math.random();
    const color = bright > 0.78 ? new THREE.Color(0xcfff52) : new THREE.Color(0x20340b);
    colors.push(color.r, color.g, color.b);
  }

  geometry.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
  geometry.setAttribute('color', new THREE.Float32BufferAttribute(colors, 3));
  mineralCloud = new THREE.Points(
    geometry,
    new THREE.PointsMaterial({
      size: 0.038,
      vertexColors: true,
      transparent: true,
      opacity: 0.42,
      depthWrite: false,
      blending: THREE.AdditiveBlending,
    })
  );
  crystalGroup.add(mineralCloud);
}

function addInteriorFacets() {
  const darkShape = new THREE.Shape();
  darkShape.moveTo(0.0, 0.68);
  darkShape.lineTo(-0.18, 0.34);
  darkShape.lineTo(-0.14, -0.42);
  darkShape.lineTo(0.02, -0.8);
  darkShape.lineTo(0.22, -0.32);
  darkShape.lineTo(0.2, 0.38);
  darkShape.lineTo(0.0, 0.68);

  const darkFacet = new THREE.Mesh(
    new THREE.ShapeGeometry(darkShape),
    new THREE.MeshBasicMaterial({
      color: 0x0a1407,
      transparent: true,
      opacity: 0.68,
      depthWrite: false,
      side: THREE.DoubleSide,
    })
  );
  darkFacet.position.set(-0.06, 0.18, 0.5);
  darkFacet.rotation.set(0.04, -0.18, 0.03);
  crystalGroup.add(darkFacet);

  const limeShape = new THREE.Shape();
  limeShape.moveTo(0, 0.72);
  limeShape.lineTo(-0.08, -0.52);
  limeShape.lineTo(0.18, -0.38);
  limeShape.lineTo(0.12, 0.44);
  limeShape.lineTo(0, 0.72);

  const limeFacet = new THREE.Mesh(
    new THREE.ShapeGeometry(limeShape),
    new THREE.MeshBasicMaterial({
      color: 0xd8ff69,
      transparent: true,
      opacity: 0.12,
      depthWrite: false,
      side: THREE.DoubleSide,
      blending: THREE.AdditiveBlending,
    })
  );
  limeFacet.position.set(0.22, 0.24, 0.48);
  limeFacet.rotation.set(0.03, 0.24, -0.06);
  crystalGroup.add(limeFacet);
}

function addMiddleShadowFacets() {
  const shape = new THREE.Shape();
  shape.moveTo(0, 0.62);
  shape.lineTo(-0.28, 0.08);
  shape.lineTo(0, -0.62);
  shape.lineTo(0.28, 0.08);
  shape.lineTo(0, 0.62);

  const material = new THREE.MeshBasicMaterial({
    color: 0x020503,
    transparent: true,
    opacity: 0.76,
    depthWrite: false,
    side: THREE.DoubleSide,
  });

  [
    { x: 0, z: 0.5, ry: 0, sx: 1 },
    { x: 0, z: -0.5, ry: Math.PI, sx: 0.92 },
    { x: 0.5, z: 0, ry: Math.PI / 2, sx: 0.82 },
    { x: -0.5, z: 0, ry: -Math.PI / 2, sx: 0.82 },
  ].forEach((config) => {
    const facet = new THREE.Mesh(new THREE.ShapeGeometry(shape), material.clone());
    facet.position.set(config.x, -0.08, config.z);
    facet.rotation.set(0.02, config.ry, 0.02);
    facet.scale.set(config.sx, 1.08, 1);
    facet.renderOrder = 6;
    crystalGroup.add(facet);
  });
}

function addFacetGlints() {
  const whiteStreak = makeFacetStreakTexture('rgba(255,255,238,0.95)', 'rgba(198,255,54,0.22)');
  const darkStreak = makeFacetStreakTexture('rgba(7,12,6,0.78)', 'rgba(118,168,24,0.16)');
  const glints = [
    { texture: whiteStreak, x: -0.28, y: 0.88, z: 0.48, sx: 0.06, sy: 1.45, ry: -0.34, rz: -0.08, opacity: 0.5 },
    { texture: whiteStreak, x: 0.44, y: 0.52, z: 0.26, sx: 0.08, sy: 1.04, ry: 0.42, rz: 0.05, opacity: 0.42 },
    { texture: darkStreak, x: -0.24, y: 0.02, z: 0.52, sx: 0.2, sy: 1.16, ry: -0.18, rz: 0.03, opacity: 0.34 },
    { texture: darkStreak, x: 0.14, y: -0.08, z: -0.47, sx: 0.18, sy: 1.0, ry: Math.PI + 0.2, rz: -0.08, opacity: 0.28 },
  ];

  glints.forEach((config) => {
    const mesh = new THREE.Mesh(
      new THREE.PlaneGeometry(config.sx, config.sy),
      new THREE.MeshBasicMaterial({
        map: config.texture,
        transparent: true,
        opacity: config.opacity,
        depthWrite: false,
        side: THREE.DoubleSide,
        blending: config.texture === whiteStreak ? THREE.AdditiveBlending : THREE.NormalBlending,
      })
    );
    mesh.position.set(config.x, config.y, config.z);
    mesh.rotation.set(0, config.ry, config.rz);
    crystalGroup.add(mesh);
  });
}

function addAtmospherics() {
  sweepGlow = new THREE.Group();
  overlayGroup.add(sweepGlow);

  lensStreak = new THREE.Sprite(
    new THREE.SpriteMaterial({
      map: makeGlowTexture(1600, 128, 'horizontal'),
      color: 0xe6ff96,
      transparent: true,
      opacity: 0.92,
      depthWrite: false,
      blending: THREE.AdditiveBlending,
    })
  );
  lensStreak.position.set(-0.3, 0.06, 0.04);
  lensStreak.scale.set(8.4, 0.56, 1);
  sweepGlow.add(lensStreak);

  const aura = new THREE.Sprite(
    new THREE.SpriteMaterial({
      map: makeGlowTexture(512, 512, 'radial'),
      color: 0xaaff23,
      transparent: true,
      opacity: 0.38,
      depthWrite: false,
      blending: THREE.AdditiveBlending,
    })
  );
  aura.position.set(-0.35, -0.2, 0);
  aura.scale.set(2.4, 2.4, 1);
  sweepGlow.add(aura);
  setLayerRecursive(sweepGlow, CRYSTAL_LAYER);

  const baseFlare = new THREE.Mesh(
    new THREE.PlaneGeometry(3.8, 3.8),
    new THREE.MeshBasicMaterial({
      map: makeCausticTexture(),
      color: 0xbfff2d,
      transparent: true,
      opacity: 0.35,
      depthWrite: false,
      blending: THREE.AdditiveBlending,
    })
  );
  baseFlare.rotation.x = -Math.PI / 2;
  baseFlare.position.set(0.02, 0.085, 0.03);
  baseFlare.layers.set(DIAL_LAYER);
  overlayGroup.add(baseFlare);

  const particles = new THREE.BufferGeometry();
  const positions = [];
  for (let i = 0; i < 180; i += 1) {
    const radius = 2.0 + Math.random() * 4.8;
    const angle = Math.random() * TAU;
    positions.push(Math.cos(angle) * radius, Math.random() * 2.4 + 0.05, Math.sin(angle) * radius);
  }
  particles.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
  const points = new THREE.Points(
    particles,
    new THREE.PointsMaterial({
      color: 0xb2ff39,
      size: 0.022,
      transparent: true,
      opacity: 0.28,
      depthWrite: false,
      blending: THREE.AdditiveBlending,
    })
  );
  points.layers.set(DIAL_LAYER);
  overlayGroup.add(points);
}

function makeCrystalVeinTexture() {
  const canvas = document.createElement('canvas');
  canvas.width = 256;
  canvas.height = 768;
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  const gradient = ctx.createLinearGradient(0, 0, canvas.width, 0);
  gradient.addColorStop(0, 'rgba(0,0,0,0)');
  gradient.addColorStop(0.28, 'rgba(13,24,9,0.85)');
  gradient.addColorStop(0.56, 'rgba(32,65,11,0.55)');
  gradient.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = gradient;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  ctx.globalCompositeOperation = 'source-over';
  for (let i = 0; i < 42; i += 1) {
    const y = i * 19 + Math.sin(i * 2.1) * 14;
    const alpha = 0.04 + (i % 5) * 0.018;
    ctx.strokeStyle = `rgba(190,255,59,${alpha})`;
    ctx.lineWidth = 1 + (i % 3) * 0.8;
    ctx.beginPath();
    ctx.moveTo(24 + Math.sin(i) * 18, y);
    ctx.bezierCurveTo(88, y - 18, 132, y + 28, 230, y - 10);
    ctx.stroke();
  }

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  texture.wrapS = THREE.ClampToEdgeWrapping;
  texture.wrapT = THREE.ClampToEdgeWrapping;
  return texture;
}

function makeFacetStreakTexture(primary, secondary) {
  const canvas = document.createElement('canvas');
  canvas.width = 96;
  canvas.height = 512;
  const ctx = canvas.getContext('2d');
  const gradient = ctx.createLinearGradient(0, 0, canvas.width, 0);
  gradient.addColorStop(0, 'rgba(0,0,0,0)');
  gradient.addColorStop(0.42, secondary);
  gradient.addColorStop(0.52, primary);
  gradient.addColorStop(0.62, secondary);
  gradient.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = gradient;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  const vertical = ctx.createLinearGradient(0, 0, 0, canvas.height);
  vertical.addColorStop(0, 'rgba(0,0,0,0)');
  vertical.addColorStop(0.18, 'rgba(0,0,0,0.9)');
  vertical.addColorStop(0.78, 'rgba(0,0,0,0.9)');
  vertical.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.globalCompositeOperation = 'destination-in';
  ctx.fillStyle = vertical;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  return texture;
}

function makeCausticTexture() {
  const canvas = document.createElement('canvas');
  canvas.width = 512;
  canvas.height = 512;
  const ctx = canvas.getContext('2d');
  ctx.translate(256, 256);
  const radial = ctx.createRadialGradient(0, 0, 12, 0, 0, 250);
  radial.addColorStop(0, 'rgba(214,255,93,0.45)');
  radial.addColorStop(0.18, 'rgba(148,255,24,0.18)');
  radial.addColorStop(1, 'rgba(148,255,24,0)');
  ctx.fillStyle = radial;
  ctx.fillRect(-256, -256, 512, 512);

  ctx.globalCompositeOperation = 'lighter';
  for (let i = 0; i < 13; i += 1) {
    ctx.rotate(TAU / 13);
    const beam = ctx.createLinearGradient(0, -8, 240, 8);
    beam.addColorStop(0, 'rgba(238,255,176,0.24)');
    beam.addColorStop(0.32, 'rgba(166,255,22,0.1)');
    beam.addColorStop(1, 'rgba(166,255,22,0)');
    ctx.fillStyle = beam;
    ctx.beginPath();
    ctx.moveTo(0, -8);
    ctx.lineTo(238, -24);
    ctx.lineTo(238, 24);
    ctx.lineTo(0, 8);
    ctx.closePath();
    ctx.fill();
  }

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  return texture;
}

function makeGlowTexture(width, height, mode) {
  const canvas = document.createElement('canvas');
  canvas.width = width;
  canvas.height = height;
  const ctx = canvas.getContext('2d');

  if (mode === 'horizontal') {
    const gradient = ctx.createLinearGradient(0, height / 2, width, height / 2);
    gradient.addColorStop(0, 'rgba(163,255,31,0)');
    gradient.addColorStop(0.38, 'rgba(163,255,31,0.2)');
    gradient.addColorStop(0.5, 'rgba(255,255,245,1)');
    gradient.addColorStop(0.62, 'rgba(163,255,31,0.2)');
    gradient.addColorStop(1, 'rgba(163,255,31,0)');
    ctx.fillStyle = gradient;
    ctx.fillRect(0, 0, width, height);

    const vertical = ctx.createLinearGradient(0, 0, 0, height);
    vertical.addColorStop(0, 'rgba(0,0,0,1)');
    vertical.addColorStop(0.5, 'rgba(0,0,0,0)');
    vertical.addColorStop(1, 'rgba(0,0,0,1)');
    ctx.globalCompositeOperation = 'destination-out';
    ctx.fillStyle = vertical;
    ctx.fillRect(0, 0, width, height);
  } else {
    const gradient = ctx.createRadialGradient(width / 2, height / 2, 0, width / 2, height / 2, width / 2);
    gradient.addColorStop(0, 'rgba(188,255,48,0.72)');
    gradient.addColorStop(0.28, 'rgba(126,221,27,0.18)');
    gradient.addColorStop(1, 'rgba(126,221,27,0)');
    ctx.fillStyle = gradient;
    ctx.fillRect(0, 0, width, height);
  }

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  return texture;
}

function updateHands() {
  const now = new Date();
  const milliseconds = now.getMilliseconds();
  const seconds = now.getSeconds() + milliseconds / 1000;
  const minutes = now.getMinutes() + seconds / 60;
  const hours = (now.getHours() % 12) + minutes / 60;

  secondHand.rotation.z = -(seconds / 60) * TAU;
  minuteHand.rotation.z = -(minutes / 60) * TAU;
  hourHand.rotation.z = -(hours / 12) * TAU;
}

function animate() {
  const elapsed = clock.getElapsedTime();
  groundMaterial.uniforms.uTime.value = elapsed;
  updateHands();

  crystalGroup.rotation.y = elapsed * 0.18;
  crystalGroup.rotation.z = Math.sin(elapsed * 0.37) * 0.035;
  sweepGlow.position.copy(crystalGroup.position);
  sweepGlow.rotation.y = crystalGroup.rotation.y;
  if (crystalMaterial?.userData?.shader?.uniforms?.uTime) {
    crystalMaterial.userData.shader.uniforms.uTime.value = elapsed;
  }
  if (innerCrystal?.material?.uniforms?.uTime) {
    innerCrystal.material.uniforms.uTime.value = elapsed;
  }
  if (edgeLines) {
    const edgeOpacity = 0.14 + Math.sin(elapsed * 0.9) * 0.04;
    edgeLines.traverse((object) => {
      if (object.material) {
        object.material.opacity = edgeOpacity;
      }
    });
  }
  if (lensStreak?.material) {
    lensStreak.material.opacity = 0.78 + Math.sin(elapsed * 1.35) * 0.14;
  }
  if (mineralCloud) {
    mineralCloud.rotation.y = Math.sin(elapsed * 0.26) * 0.08;
    mineralCloud.rotation.z = Math.sin(elapsed * 0.18) * 0.025;
  }
  mineralVeins.forEach((vein, index) => {
    vein.position.y = vein.userData.baseY + Math.sin(elapsed * 0.45 + index) * 0.012;
  });
  tangentWaveRings.forEach((ring) => {
    const progress = (elapsed * TANGENT_WAVE_SPEED + ring.userData.phase) % 1;
    const eased = progress * progress * (3 - 2 * progress);
    const radius = TANGENT_WAVE_START_RADIUS + eased * TANGENT_WAVE_SPAN;
    const tangent = ring.userData.tangent;

    const dir = ring.userData.expandDir;
    ring.position.set(tangent.x + dir.x * radius, tangent.y, tangent.z + dir.y * radius);
    updateRingGeometry(ring.geometry, radius, TANGENT_RING_THICKNESS);
    ring.material.opacity = Math.sin(progress * Math.PI) * 0.48 * (1 - smoothstep(0.76, 1, progress));
  });
  instrumentGroup.rotation.y = -0.15 + Math.sin(elapsed * 0.08) * 0.018;
  sweepGlow.rotation.z = Math.sin(elapsed * 0.31) * 0.05;
  sweepGlow.scale.setScalar(1 + Math.sin(elapsed * 1.15) * 0.04);

  camera.layers.set(DIAL_LAYER);
  dialRenderer.render(scene, camera);
  camera.layers.set(CRYSTAL_LAYER);
  renderer.render(scene, camera);
  animationFrame = requestAnimationFrame(animate);
}

function smoothstep(edge0, edge1, value) {
  const x = Math.min(Math.max((value - edge0) / (edge1 - edge0), 0), 1);
  return x * x * (3 - 2 * x);
}

function resize() {
  if (!host.value || !renderer || !dialRenderer || !camera) return;

  const { width, height } = host.value.getBoundingClientRect();
  dialRenderer.setSize(width, height, false);
  renderer.setSize(width, height, false);
  camera.aspect = width / Math.max(1, height);

  const compact = width < 760;
  camera.fov = compact ? 49 : 42;
  camera.position.set(0, compact ? 10.3 : 8.2, compact ? 8.4 : 7.1);
  camera.lookAt(compact ? 0.35 : 0.8, 0.35, 0);
  camera.updateProjectionMatrix();
}
</script>

<template>
  <div ref="host" class="scene-host" aria-hidden="true">
    <div
      class="texture-layer texture-layer-below"
      style="
        --texture-x: -7.5%;
        --texture-y: 0%;
        --texture-scale: 1.9;
        --texture-rotate: 0deg;
        --texture-base-size: min(100vw, 100vh);
        --texture-size: contain;
        --texture-opacity: 0.96;
        --texture-brightness: 1.55;
        --texture-contrast: 1.12;
      "
    >
      <div class="texture-asset texture-asset-below"></div>
    </div>
  </div>
</template>
