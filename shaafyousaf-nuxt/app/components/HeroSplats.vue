<script setup lang="ts">
// The hero portrait as a detailed 3D sphere/splat scene in plain WebGL1.
//
// Powered by the 24MP camera master and a lossless DepthPro + DAV2 depth map:
//  - Layer 1 (Raymarched 3D Surface): renders the sharp portrait in true
//    perspective parallax pivoted on Shaaf (depth 0.26) with silhouette cliff
//    de-smearing. Smoothly gives way on near foreground bokeh and inside the
//    cursor's glowing hover lens.
//  - Layer 2 (Detailed Retina 3D Spheres + Luminous Hover Glow): depth-sorted
//    3D pearls at full 2x Retina DPR with 3-point sphere shading (key light,
//    glossy catchlight, and warm Fresnel rim). Sphere size and hover physics
//    scale with depth — tiny packed pearls on the distant window, fine detailed
//    beads on Shaaf, medium spheres on the ring light, and large warm orbs on
//    the foreground lamp — glowing warmly under the cursor.

interface Props {
  color: string
  depth: string
  /** object-position of the photo underneath, as fractions, so they line up */
  focus?: [number, number]
  focusPhone?: [number, number]
}

const props = withDefaults(defineProps<Props>(), {
  focus: () => [0.5, 0.5],
  focusPhone: () => [0.62, 0.5],
})

const emit = defineEmits<{ ready: []; settled: [] }>()

const canvas = ref<HTMLCanvasElement>()
const ready = ref(false)

const PHONE = '(max-width: 768px)'
const OVERSCAN = 1.048 // eased from 1.0 on load so Frame 1 matches <img> identically
const PIVOT = 0.26 // Shaaf's depth in the normalized DepthPro map (0 = far, 1 = near)

// Near foreground bokeh threshold: keeps the right wall (<=0.64) completely
// clean at rest while turning the foreground orange lamp (0.74..0.83) into
// warm 3D bokeh spheres
const FOCUS_NEAR = 0.68
const BOKEH_FULL = 0.83

// Camera parallax amplitude (UV units per unit depth from PIVOT)
const SHIFT_IDLE_X = 0.015
const SHIFT_IDLE_Y = 0.007
const SHIFT_MOUSE_X = 0.032
const SHIFT_MOUSE_Y = 0.017
const DOLLY_IDLE = 0.022

// Hover lens & depth-reactive sphere physics
const HOVER_RADIUS_CSS_PX = 126
const HOVER_SWELL = 0.38
const HOVER_REPEL_CSS_PX = 13

// Smooth entrance from flat photo -> 3D spatial scene
const INTRO_DELAY = 0.25
const INTRO_SECONDS = 1.6
const SWEEP_SECONDS = 2.6

const SPLAT_CSS_PX = 3.3 // ~440 cols at full 2x Retina: crisp individual 3D pearls, zero sand noise
const MAX_DPR = 2.0 // full 2x Retina sharpness on every sphere rim & catchlight
const IDLE_FPS = 30

const SHARED_GLSL = `
const float PIVOT = ${PIVOT.toFixed(3)};
const float FOCUS_NEAR = ${FOCUS_NEAR.toFixed(3)};
const float BOKEH_FULL = ${BOKEH_FULL.toFixed(3)};

float bokehAt(float d, float depthAmt) {
  return clamp(smoothstep(FOCUS_NEAR, BOKEH_FULL, d) * depthAmt, 0.0, 1.0);
}
`

// ---------- Layer 1: Raymarched 3D sharp portrait ----------

const SCENE_VERT = `
attribute vec2 aPos;
void main() {
  gl_Position = vec4(aPos, 0.0, 1.0);
}
`

const SCENE_FRAG = `
#ifdef GL_FRAGMENT_PRECISION_HIGH
precision highp float;
#else
precision mediump float;
#endif

uniform sampler2D uColor;
uniform sampler2D uDepth;
uniform vec2 uCanvas;
uniform vec2 uDispSize;
uniform vec2 uDispOffset;
uniform vec2 uDepthTexel;
uniform vec2 uColorTexel;
uniform vec2 uShift;
uniform float uDolly;
uniform float uDepthAmt;
uniform vec2 uMouse;
uniform float uHover;
uniform float uHoverRadius;

${SHARED_GLSL}

const int STEPS = 26;
const int REFINE = 5;

vec2 unprojectUv(vec2 uvBase, float dRay) {
  float rel = (dRay - PIVOT) * uDepthAmt;
  return 0.5 + (uvBase - 0.5 - rel * uShift) / (1.0 + rel * uDolly);
}

void main() {
  vec2 fc = vec2(gl_FragCoord.x, uCanvas.y - gl_FragCoord.y);
  vec2 uvBase = (fc - uDispOffset) / uDispSize;

  float dFinal = PIVOT;
  vec2 uvHit = clamp(uvBase, vec2(0.001), vec2(0.999));

  if (uDepthAmt >= 0.0005) {
    float dPrev = 1.0;
    float dHit = 0.0;
    bool hit = false;

    for (int i = 1; i <= STEPS; i++) {
      float dRay = 1.0 - float(i) / float(STEPS);
      vec2 uv = unprojectUv(uvBase, dRay);
      float dSurf = texture2D(uDepth, clamp(uv, vec2(0.001), vec2(0.999))).r;
      if (dSurf >= dRay) {
        dHit = dRay;
        hit = true;
        break;
      }
      dPrev = dRay;
    }

    float dLo = dHit;
    float dHi = dPrev;
    if (hit) {
      for (int j = 0; j < REFINE; j++) {
        float dMid = 0.5 * (dLo + dHi);
        vec2 uvMid = unprojectUv(uvBase, dMid);
        float dSurf = texture2D(uDepth, clamp(uvMid, vec2(0.001), vec2(0.999))).r;
        if (dSurf >= dMid) {
          dLo = dMid;
        } else {
          dHi = dMid;
        }
      }
    }

    dFinal = hit ? 0.5 * (dLo + dHi) : 0.0;
    uvHit = clamp(unprojectUv(uvBase, dFinal), vec2(0.001), vec2(0.999));
  } else {
    dFinal = texture2D(uDepth, uvHit).r;
  }

  // Step disoccluded silhouette skirts downhill onto clean background texels
  vec2 dx = vec2(uDepthTexel.x * 2.0, 0.0);
  vec2 dy = vec2(0.0, uDepthTexel.y * 2.0);
  float dL = texture2D(uDepth, uvHit - dx).r;
  float dR = texture2D(uDepth, uvHit + dx).r;
  float dU = texture2D(uDepth, uvHit - dy).r;
  float dD = texture2D(uDepth, uvHit + dy).r;

  vec2 grad = vec2(dR - dL, dD - dU);
  float gradLen = length(grad);
  float dMin = min(min(dL, dR), min(dU, dD));
  float dMax = max(max(dL, dR), max(dU, dD));

  float onSkirt = 1.0 - smoothstep(mix(dMin, dMax, 0.45), mix(dMin, dMax, 0.85), dFinal);
  float cliff = smoothstep(0.035, 0.11, gradLen) * onSkirt * smoothstep(0.0, 0.35, uDepthAmt);
  vec2 downhill = gradLen > 0.0001 ? (-grad / gradLen) : vec2(0.0);
  vec2 uvClean = clamp(uvHit + downhill * cliff * uDepthTexel * 3.5, vec2(0.001), vec2(0.999));

  vec3 col = texture2D(uColor, uvClean).rgb;
  if (cliff > 0.02) {
    vec2 tang = vec2(-downhill.y, downhill.x) * uColorTexel * 1.6;
    vec3 cA = texture2D(uColor, clamp(uvClean + tang, vec2(0.001), vec2(0.999))).rgb;
    vec3 cB = texture2D(uColor, clamp(uvClean - tang, vec2(0.001), vec2(0.999))).rgb;
    col = mix(col, 0.5 * col + 0.25 * (cA + cB), cliff * 0.65);
  }

  float b = bokehAt(dFinal, uDepthAmt);
  float dist = length(fc - uMouse);
  float k = exp(-(dist * dist) / (2.0 * uHoverRadius * uHoverRadius)) * uHover;

  // Keep a subtle warm luminous underglow behind both the foreground lamp spheres
  // and the hovered 3D pearls so tiny gaps radiate soft light instead of harsh black
  vec3 warmLift = mix(col, vec3(1.0, 0.94, 0.82), 0.30);
  float hoverDissolve = smoothstep(0.05, 0.40, k);
  float a = (1.0 - 0.62 * b) * (1.0 - 0.84 * hoverDissolve);
  vec3 ambientGlow = warmLift * (0.14 * k);

  gl_FragColor = vec4(col * a + ambientGlow, a);
}
`

// ---------- Layer 2: Detailed 3D spheres & luminous hover glow ----------

const SPLAT_VERT = `
attribute vec2 aUv;
attribute vec3 aColor;
attribute float aDepth;
attribute float aSeed;

uniform vec2 uCanvas;
uniform vec2 uDispSize;
uniform vec2 uDispOffset;
uniform vec2 uShift;
uniform float uDolly;
uniform float uDepthAmt;
uniform float uTime;
uniform vec2 uMouse;
uniform float uHover;
uniform float uSpacing;
uniform float uDpr;
uniform float uHoverRadius;
uniform float uSwell;
uniform float uRepel;
uniform float uMaxSize;

varying vec3 vColor;
varying float vAlpha;
varying float vShape;
varying float vDepthScale;
varying float vGlow;
varying float vHaloScale;

${SHARED_GLSL}

vec2 projectUv(vec2 uv, float d) {
  float rel = (d - PIVOT) * uDepthAmt;
  return 0.5 + (uv - 0.5) * (1.0 + rel * uDolly) + rel * uShift;
}

void cull() {
  gl_Position = vec4(2.0, 2.0, 0.0, 1.0);
  gl_PointSize = 0.0;
}

void main() {
  float phase = aSeed * 6.2831853;
  float b = bokehAt(aDepth, uDepthAmt);

  // Continuous 0..1 depth factor across the scene (0 = far city, 1 = near lamp)
  float depthNorm = smoothstep(0.08, 0.84, aDepth);

  // Volumetric depth scatter on near bokeh spheres so they shift in 3D layers
  float scatter = (fract(aSeed * 91.7) - 0.5) * 0.14 * b;
  float dRest = clamp(aDepth + scatter, 0.0, 1.0);

  vec2 pRest = uDispOffset + projectUv(aUv, dRest) * uDispSize;
  vec2 away = pRest - uMouse;
  float dist = length(away);
  float k = exp(-(dist * dist) / (2.0 * uHoverRadius * uHoverRadius)) * uHover;
  float hoverShow = smoothstep(0.015, 0.25, k);
  float bokehShow = smoothstep(0.02, 0.22, b);
  float show = max(bokehShow, hoverShow);

  // 100% density on far/mid surfaces so spheres pack like lush 3D pearls with
  // zero sand-like gaps; near huge spheres thin out gracefully
  float keepRest = mix(1.0, 0.36, b);
  float keepHover = mix(1.0, 0.46, smoothstep(0.55, 0.86, aDepth));
  float keep = mix(keepRest, keepHover, hoverShow);

  if (show < 0.01 || aSeed > keep) {
    cull();
    return;
  }

  // On hover, spheres lift forward in 3D depth (stronger lift on nearer objects)
  float dActive = clamp(dRest + k * (0.025 + 0.08 * depthNorm) * uDepthAmt, 0.0, 1.0);
  vec2 p = uDispOffset + projectUv(aUv, dActive) * uDispSize;

  // Ambient float: gentle breathing on bokeh spheres, subtle shimmer when hovered
  float speed = mix(0.60, 0.30, depthNorm);
  float drift = (b * 2.8 + k * (0.25 + 1.0 * depthNorm)) * uDpr;
  p += vec2(sin(uTime * speed + phase), cos(uTime * speed * 0.85 + phase * 1.7)) * drift;

  // Depth-scaled radial cursor push
  if (dist > 0.001) {
    float depthPush = mix(0.25, 1.35, pow(max(depthNorm, 0.0001), 1.2));
    float centerTaper = smoothstep(0.0, uHoverRadius * 0.42, dist);
    p += (away / dist) * uRepel * depthPush * k * centerTaper;
  }

  // Full-bodied 3D pearl diameters (overlap cleanly so every sphere shows round
  // 3D shading without gritty black pinholes, while scaling noticeably by depth):
  //   far window (~0.10): crisp ~1.72x small pearls
  //   Shaaf (~0.26):      detailed ~2.02x 3D beads
  //   ring light (~0.47): bold ~2.55x 3D spheres
  //   near lamp (~0.78):  huge ~3.55x floating 3D orbs
  float depthSizeMult = mix(1.72, 3.55, pow(max(depthNorm, 0.0001), 1.25));
  float persp = 1.0 + (dActive - PIVOT) * (uDolly + 0.22) * uDepthAmt;
  float breathe = 1.0 + mix(0.02, 0.09, b) * sin(uTime * 0.9 + phase * 3.0);
  float depthSwell = 1.0 + uSwell * mix(0.28, 1.10, depthNorm) * k;

  float coreSize = uSpacing * depthSizeMult * persp * breathe * depthSwell;

  // Expand point sprite box on hover to carry a soft additive bloom halo
  float glow = pow(max(k, 0.0001), 0.72) * step(0.002, k);
  float haloScale = 1.0 + 0.42 * glow;

  vec2 clip = (p / uCanvas) * 2.0 - 1.0;
  gl_Position = vec4(clip.x, -clip.y, 0.0, 1.0);
  gl_PointSize = min(coreSize * haloScale, uMaxSize);

  vColor = aColor;
  vShape = max(b, smoothstep(0.03, 0.26, k));
  vDepthScale = depthNorm;
  vGlow = glow;
  vHaloScale = haloScale;
  vAlpha = show * mix(1.0, 0.94, b);
}
`

const SPLAT_FRAG = `
#ifdef GL_FRAGMENT_PRECISION_HIGH
precision highp float;
#else
precision mediump float;
#endif

varying vec3 vColor;
varying float vAlpha;
varying float vShape;
varying float vDepthScale;
varying float vGlow;
varying float vHaloScale;

void main() {
  vec2 raw = gl_PointCoord * 2.0 - 1.0;
  float rawR2 = dot(raw, raw);
  if (rawR2 > 1.0) discard;

  vec2 c = raw * vHaloScale;
  float r2 = dot(c, c);
  float r = sqrt(r2);

  // --- 1. Crisp Retina 3D pearl core (|c| <= 1.0) ---
  float coreAlpha = 0.0;
  vec3 coreCol = vColor;

  if (r2 <= 1.0) {
    float gauss = exp(-r2 * 2.6);
    float disc = smoothstep(1.0, 0.80, r);
    coreAlpha = mix(gauss, disc, vShape) * vAlpha;

    // 3-point sculptural sphere lighting:
    //  - Key light from top-left window/lamp
    //  - Glossy pinpoint catchlight
    //  - Rim AO for bead separation + warm pearlescent Fresnel rim glow on hover
    float nz = sqrt(max(0.0, 1.0 - r2));
    vec3 n = vec3(c.x, c.y, nz);
    float key = max(0.0001, dot(n, normalize(vec3(-0.44, -0.54, 0.72))));
    float spec = pow(key, 30.0) * (0.34 + 0.36 * vGlow);
    float rimAo = mix(0.68, 1.0, nz);

    float fresnel = pow(1.0 - nz, 2.0) * vGlow;
    vec3 glowTint = mix(max(vColor, vec3(0.28, 0.24, 0.18)), vec3(1.0, 0.95, 0.84), 0.38);

    vec3 lit = vColor * rimAo * (0.62 + 0.56 * key + 0.32 * vGlow) + spec + glowTint * (0.36 * fresnel);
    coreCol = mix(vColor, lit, vShape);
  }

  // --- 2. Soft additive hover bloom corona ---
  float bloom = exp(-r2 * 1.55) * smoothstep(vHaloScale, 0.30, r) * vGlow * vAlpha;
  vec3 bloomTint = mix(max(vColor, vec3(0.30, 0.25, 0.18)), vec3(1.0, 0.94, 0.80), 0.35);
  vec3 bloomCol = bloomTint * (bloom * 0.14);

  gl_FragColor = vec4(coreCol * coreAlpha + bloomCol, coreAlpha);
}
`

function loadImage(src: string) {
  return new Promise<HTMLImageElement>((resolve, reject) => {
    const img = new Image()
    img.decoding = 'async'
    img.onload = () => resolve(img)
    img.onerror = reject
    img.src = src
  })
}

function sampleImage(img: HTMLImageElement, w: number, h: number) {
  const c = document.createElement('canvas')
  c.width = w
  c.height = h
  const ctx = c.getContext('2d', { willReadFrequently: true })!
  ctx.imageSmoothingEnabled = true
  ctx.imageSmoothingQuality = 'high'
  ctx.drawImage(img, 0, 0, w, h)
  return ctx.getImageData(0, 0, w, h).data
}

function createProgram(gl: WebGLRenderingContext, vert: string, frag: string) {
  const compile = (type: number, src: string) => {
    const sh = gl.createShader(type)!
    gl.shaderSource(sh, src)
    gl.compileShader(sh)
    if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) {
      throw new Error(gl.getShaderInfoLog(sh) || 'shader')
    }
    return sh
  }
  const prog = gl.createProgram()!
  gl.attachShader(prog, compile(gl.VERTEX_SHADER, vert))
  gl.attachShader(prog, compile(gl.FRAGMENT_SHADER, frag))
  gl.linkProgram(prog)
  if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) {
    throw new Error(gl.getProgramInfoLog(prog) || 'link')
  }
  return prog
}

function makeAttrs(gl: WebGLRenderingContext, prog: WebGLProgram, list: [string, Float32Array, number][]) {
  const bound = list.map(([name, data, size]) => {
    const buf = gl.createBuffer()!
    gl.bindBuffer(gl.ARRAY_BUFFER, buf)
    gl.bufferData(gl.ARRAY_BUFFER, data, gl.STATIC_DRAW)
    return { loc: gl.getAttribLocation(prog, name), buf, size }
  })
  return () => {
    for (let i = 0; i < 6; i++) gl.disableVertexAttribArray(i)
    for (const { loc, buf, size } of bound) {
      if (loc < 0) continue
      gl.bindBuffer(gl.ARRAY_BUFFER, buf)
      gl.enableVertexAttribArray(loc)
      gl.vertexAttribPointer(loc, size, gl.FLOAT, false, 0, 0)
    }
  }
}

function createTexture(gl: WebGLRenderingContext, unit: number, img: HTMLImageElement) {
  const tex = gl.createTexture()!
  gl.activeTexture(gl.TEXTURE0 + unit)
  gl.bindTexture(gl.TEXTURE_2D, tex)
  gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, 0)
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE)
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE)
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR)
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR)
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, img)
  return tex
}

let cleanup = () => {}

onMounted(async () => {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  if ((navigator as Navigator & { connection?: { saveData?: boolean } }).connection?.saveData) return
  const el = canvas.value
  if (!el) return

  await new Promise<void>((resolve) => {
    const idle = () =>
      'requestIdleCallback' in window
        ? window.requestIdleCallback(() => resolve(), { timeout: 1400 })
        : setTimeout(resolve, 180)
    if (document.readyState === 'complete') idle()
    else window.addEventListener('load', idle, { once: true })
  })

  const gl = el.getContext('webgl', { premultipliedAlpha: true, antialias: false, alpha: true, depth: false })
  if (!gl) return

  let colorImg: HTMLImageElement
  let depthImg: HTMLImageElement
  try {
    ;[colorImg, depthImg] = await Promise.all([loadImage(props.color), loadImage(props.depth)])
  } catch {
    return
  }

  let sceneProg: WebGLProgram
  let splatProg: WebGLProgram
  try {
    sceneProg = createProgram(gl, SCENE_VERT, SCENE_FRAG)
    splatProg = createProgram(gl, SPLAT_VERT, SPLAT_FRAG)
  } catch {
    return
  }

  const phone = window.matchMedia(PHONE).matches
  const imgAspect = colorImg.naturalWidth / colorImg.naturalHeight
  const colorTex = createTexture(gl, 0, colorImg)
  const depthTex = createTexture(gl, 1, depthImg)

  const quadAttrs = makeAttrs(gl, sceneProg, [
    ['aPos', new Float32Array([-1, -1, 1, -1, -1, 1, 1, 1]), 2],
  ])

  const heroRect = el.getBoundingClientRect()
  const drawnWidth = Math.max(heroRect.width, heroRect.height * imgAspect)
  const gridW = Math.round(Math.min(450, Math.max(180, drawnWidth / SPLAT_CSS_PX)))
  const gridH = Math.round(gridW / imgAspect)
  const colors = sampleImage(colorImg, gridW, gridH)
  const depths = sampleImage(depthImg, gridW, gridH)

  const [fx] = phone ? props.focusPhone : props.focus
  const visibleShare = Math.min(1, heroRect.width / drawnWidth)
  const margin = 0.06
  const u0 = Math.max(0, (1 - visibleShare) * fx - margin)
  const u1 = Math.min(1, u0 + visibleShare + margin * 2)
  const x0 = Math.floor(u0 * gridW)
  const x1 = Math.ceil(u1 * gridW)

  const cells: number[] = []
  for (let y = 0; y < gridH; y++) {
    for (let x = x0; x < x1; x++) cells.push(y * gridW + x)
  }

  // O(N) counting sort from far (0) to near (255)
  const count = cells.length
  const starts = new Uint32Array(257)
  for (const i of cells) {
    const v = depths[i * 4]! + 1
    starts[v] = starts[v]! + 1
  }
  for (let v = 1; v < 257; v++) starts[v] = starts[v]! + starts[v - 1]!
  const order = new Uint32Array(count)
  for (const i of cells) {
    const v = depths[i * 4]!
    order[starts[v]!] = i
    starts[v] = starts[v]! + 1
  }

  const sUv = new Float32Array(count * 2)
  const sRgb = new Float32Array(count * 3)
  const sDep = new Float32Array(count)
  const sSeed = new Float32Array(count)

  let rng = 0x9e3779b9
  const rand = () => {
    rng ^= rng << 13
    rng ^= rng >>> 17
    rng ^= rng << 5
    return (rng >>> 0) / 4294967296
  }

  for (let k = 0; k < count; k++) {
    const i = order[k]!
    const x = i % gridW
    const y = (i / gridW) | 0
    sUv[k * 2] = (x + 0.5 + (rand() - 0.5) * 0.52) / gridW
    sUv[k * 2 + 1] = (y + 0.5 + (rand() - 0.5) * 0.52) / gridH
    sRgb[k * 3] = colors[i * 4]! / 255
    sRgb[k * 3 + 1] = colors[i * 4 + 1]! / 255
    sRgb[k * 3 + 2] = colors[i * 4 + 2]! / 255
    sDep[k] = depths[i * 4]! / 255
    sSeed[k] = rand()
  }

  let firstNear = 0
  while (firstNear < count && sDep[firstNear]! < FOCUS_NEAR) firstNear++

  const splatAttrs = makeAttrs(gl, splatProg, [
    ['aUv', sUv, 2],
    ['aColor', sRgb, 3],
    ['aDepth', sDep, 1],
    ['aSeed', sSeed, 1],
  ])

  const loc = (prog: WebGLProgram) => (name: string) => gl.getUniformLocation(prog, name)
  const su = loc(sceneProg)
  const pu = loc(splatProg)
  const maxPoint = (gl.getParameter(gl.ALIASED_POINT_SIZE_RANGE) as Float32Array)[1] || 64

  gl.useProgram(sceneProg)
  gl.uniform1i(su('uColor'), 0)
  gl.uniform1i(su('uDepth'), 1)
  gl.uniform2f(su('uDepthTexel'), 1 / depthImg.naturalWidth, 1 / depthImg.naturalHeight)
  gl.uniform2f(su('uColorTexel'), 1 / colorImg.naturalWidth, 1 / colorImg.naturalHeight)

  gl.useProgram(splatProg)
  gl.uniform1f(pu('uSwell'), HOVER_SWELL)
  gl.uniform1f(pu('uMaxSize'), maxPoint)

  gl.enable(gl.BLEND)
  gl.blendFunc(gl.ONE, gl.ONE_MINUS_SRC_ALPHA)
  gl.clearColor(0, 0, 0, 0)

  let dpr = 1
  let baseW = 1
  let baseH = 1
  let focusX = 0.5
  let focusY = 0.5

  const resize = () => {
    dpr = Math.min(window.devicePixelRatio || 1, MAX_DPR)
    const r = el.getBoundingClientRect()
    el.width = Math.max(1, Math.round(r.width * dpr))
    el.height = Math.max(1, Math.round(r.height * dpr))
    gl.viewport(0, 0, el.width, el.height)

    ;[focusX, focusY] = window.matchMedia(PHONE).matches ? props.focusPhone : props.focus
    if (el.width / el.height > imgAspect) {
      baseW = el.width
      baseH = el.width / imgAspect
    } else {
      baseH = el.height
      baseW = el.height * imgAspect
    }

    for (const [prog, u] of [
      [sceneProg, su],
      [splatProg, pu],
    ] as const) {
      gl.useProgram(prog)
      gl.uniform2f(u('uCanvas'), el.width, el.height)
      gl.uniform1f(u('uHoverRadius'), HOVER_RADIUS_CSS_PX * dpr)
    }
    gl.useProgram(splatProg)
    gl.uniform1f(pu('uDpr'), dpr)
    gl.uniform1f(pu('uRepel'), HOVER_REPEL_CSS_PX * dpr)
  }
  resize()

  const mouse = { x: -9999, y: -9999, inside: false, nx: 0, ny: 0 }
  const onMove = (e: PointerEvent) => {
    const r = el.getBoundingClientRect()
    const x = e.clientX - r.left
    const y = e.clientY - r.top
    mouse.inside = x >= 0 && y >= 0 && x <= r.width && y <= r.height
    mouse.x = x * dpr
    mouse.y = y * dpr
    mouse.nx = (x / Math.max(1, r.width)) * 2 - 1
    mouse.ny = (y / Math.max(1, r.height)) * 2 - 1
  }
  const onLeave = () => {
    mouse.inside = false
  }

  let shiftX = 0
  let shiftY = 0
  let hover = 0
  let frame = 0
  let visible = true
  const start = performance.now()
  let introStart = -1
  let settled = false
  let settledSweep = false
  let lastDraw = 0

  const draw = (now: number) => {
    frame = 0
    const busy = !settledSweep || mouse.inside || hover > 0.008
    if (!busy && now - lastDraw < 1000 / IDLE_FPS - 2) {
      if (visible && !document.hidden) frame = requestAnimationFrame(draw)
      return
    }
    const dt = lastDraw > 0 ? Math.min(0.1, (now - lastDraw) / 1000) : 1 / 60
    lastDraw = now

    const t = (now - start) / 1000
    if (introStart < 0) introStart = t + INTRO_DELAY

    const xi = Math.min(1, Math.max(0, (t - introStart) / INTRO_SECONDS))
    const depthAmt = 1 - Math.pow(1 - xi, 3)

    const xs = Math.min(1, Math.max(0, (t - introStart) / SWEEP_SECONDS))
    const sweep = 6.75 * xs * (1 - xs) * (1 - xs)
    if (xs >= 1) settledSweep = true
    if (xi >= 1 && !settled) {
      settled = true
      emit('settled')
    }

    const zoom = 1 + (OVERSCAN - 1) * depthAmt
    const dw = baseW * zoom
    const dh = baseH * zoom
    const ox = (el.width - baseW) * focusX - (dw - baseW) * focusX
    const oy = (el.height - baseH) * focusY - (dh - baseH) * focusY

    const idleScale = (mouse.inside ? 0.4 : 1) * depthAmt
    const targetX =
      Math.sin(t * 0.24) * SHIFT_IDLE_X * idleScale +
      (mouse.inside ? -mouse.nx * SHIFT_MOUSE_X * depthAmt : 0)
    const targetY =
      Math.sin(t * 0.31 + 1.1) * SHIFT_IDLE_Y * idleScale +
      (mouse.inside ? -mouse.ny * SHIFT_MOUSE_Y * depthAmt : 0)

    const kCam = 1 - Math.exp(-dt * 5.2)
    const kHover = 1 - Math.exp(-dt * 7.0)
    shiftX += (targetX - shiftX) * kCam
    shiftY += (targetY - shiftY) * kCam
    hover += ((mouse.inside ? 1 : 0) - hover) * kHover

    const camShiftX = shiftX + sweep * 0.015
    const camShiftY = shiftY - sweep * 0.005
    const dolly = Math.sin(t * 0.23) * DOLLY_IDLE * depthAmt + sweep * 0.032

    gl.clear(gl.COLOR_BUFFER_BIT)

    // Layer 1: Raymarched 3D sharp portrait
    gl.useProgram(sceneProg)
    quadAttrs()
    gl.activeTexture(gl.TEXTURE0)
    gl.bindTexture(gl.TEXTURE_2D, colorTex)
    gl.activeTexture(gl.TEXTURE1)
    gl.bindTexture(gl.TEXTURE_2D, depthTex)
    gl.uniform2f(su('uDispSize'), dw, dh)
    gl.uniform2f(su('uDispOffset'), ox, oy)
    gl.uniform2f(su('uShift'), camShiftX, camShiftY)
    gl.uniform1f(su('uDolly'), dolly)
    gl.uniform1f(su('uDepthAmt'), depthAmt)
    gl.uniform2f(su('uMouse'), mouse.x, mouse.y)
    gl.uniform1f(su('uHover'), hover)
    gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4)

    // Layer 2: Detailed Retina 3D pearls & hover glow
    gl.useProgram(splatProg)
    splatAttrs()
    gl.uniform2f(pu('uDispSize'), dw, dh)
    gl.uniform2f(pu('uDispOffset'), ox, oy)
    gl.uniform2f(pu('uShift'), camShiftX, camShiftY)
    gl.uniform1f(pu('uDolly'), dolly)
    gl.uniform1f(pu('uDepthAmt'), depthAmt)
    gl.uniform1f(pu('uTime'), t)
    gl.uniform2f(pu('uMouse'), mouse.x, mouse.y)
    gl.uniform1f(pu('uHover'), hover)
    gl.uniform1f(pu('uSpacing'), dw / gridW)
    if (hover > 0.003) gl.drawArrays(gl.POINTS, 0, count)
    else if (firstNear < count) gl.drawArrays(gl.POINTS, firstNear, count - firstNear)

    if (!ready.value) {
      ready.value = true
      emit('ready')
    }
    if (visible && !document.hidden) frame = requestAnimationFrame(draw)
  }

  const kick = () => {
    if (!frame && visible && !document.hidden) frame = requestAnimationFrame(draw)
  }

  const io = new IntersectionObserver(
    ([entry]) => {
      visible = (entry?.intersectionRatio ?? 0) > 0.25
      kick()
    },
    { threshold: [0, 0.25, 0.5] },
  )
  io.observe(el)

  const ro = new ResizeObserver(resize)
  ro.observe(el)

  window.addEventListener('pointermove', onMove, { passive: true })
  window.addEventListener('pointerup', onLeave)
  document.documentElement.addEventListener('pointerleave', onLeave)
  document.addEventListener('visibilitychange', kick)
  kick()

  cleanup = () => {
    if (frame) cancelAnimationFrame(frame)
    io.disconnect()
    ro.disconnect()
    gl.deleteTexture(colorTex)
    gl.deleteTexture(depthTex)
    gl.deleteProgram(sceneProg)
    gl.deleteProgram(splatProg)
    window.removeEventListener('pointermove', onMove)
    window.removeEventListener('pointerup', onLeave)
    document.documentElement.removeEventListener('pointerleave', onLeave)
    document.removeEventListener('visibilitychange', kick)
  }
})

onUnmounted(() => cleanup())
</script>

<template>
  <canvas ref="canvas" class="splats" :class="{ 'splats--ready': ready }" aria-hidden="true" />
</template>

<style scoped>
.splats {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  /* Frame 1 aligns 1:1 with the static <img> before springing into 3D */
  opacity: 0;
  pointer-events: none;
}

.splats--ready {
  opacity: 1;
}
</style>
