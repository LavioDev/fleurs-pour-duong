# AGENT.md: growing a new bouquet from this project

Instructions for any AI model or coding agent. Goal: given a flower species, produce **one new HTML file** that draws an animated bouquet of it out of letters, at the same quality as the original.

## 1. What is here

| File | Role |
|---|---|
| `index.html` | **The template to copy.** Pompon mums and bellflowers, bloom intro, music, tuned for phones |
| `music.mp3` | Background music, must sit next to the HTML file |

Each page is self-contained: no libraries, no build step, open it in a browser.

## 2. Rules

1. Copy `index.html` to `<flower>.html` and edit the copy. Do not overwrite existing bouquets unless asked.
2. Only change the flower parts (sections 4 to 6). Leave the engine alone: `layout`, `put`, `box`, `expose`, `cells`, `draw`, `frame`.
3. Add no libraries, CDNs or build tools.
4. Use `mulberry32(seed)` for randomness while building the scene. `Math.random()` inside `scene()` makes the flowers flicker.
5. Keep accessibility: `aria-label`, `prefers-reduced-motion`, music only after a tap.
6. The recipient's name belongs to the user. Ask for it; never make one up.
7. Write everything (text, comments, file names) in English.

## 3. How the engine works

```
scene(t, age)  splats 3D surfaces into a sample buffer through put()  (color, depth, kind)
   -> cells()  merges 2x3 samples into one cell: picks the letter, its color and background
   -> draw()   prints the letters, tints them, adds bloom
```

- **Coordinates:** the frame is 600 units wide. `x` goes right, **`y` goes down**, `z` toward the viewer. Larger `z` covers smaller.
- **Units:** `px(x)`, `py(y)` convert to pixels; multiply lengths by `K`. `petal()` and `sphere()` take **pixel** centers and radii; `flower()`, `bell()`, `stem()`, `leaf()`, `ribbon()` take **world units**.
- **`put(ix, iy, z, nx, ny, nz, r, g, b, kind, gloss, nook)`** is the only way to draw a surface; lighting happens inside. The normal must face the viewer (`nz >= 0`, otherwise flip all three). `nook` is 0 to 1: deeper crevices are darker.
- **Color:** `tone([r, g, b])`, values 0-255.
- **Kind (`*_K`)** decides which letters are printed, via the `WORDS` array (index = kind). To add a kind, insert it before `MOTE_K` and renumber: `MOTE_K` and `SPARK_K` must stay the largest, and `WORDS` must keep the same order.
- **`t`** is time for swaying; **`age`** is seconds since the bloom started (`Infinity` = fully open).

## 4. Pick a drawing method by flower shape

| Shape | Examples | Use |
|---|---|---|
| Dense ball of small petals | pompon mum, chrysanthemum, carnation | existing `petal()` and `petals`: change color and size |
| Ball of tiny blossoms | hydrangea | `floret()` and `florets` from the appendix |
| Hanging bells on arching stems | bellflower | existing `bell()` and `SPRAYS` |
| Petals around a center | sunflower, daisy, gerbera, cosmos | `flower()` from section 5 plus `sphere()` as the center |
| Cup | tulip, lotus, crocus | `flower()` with the axis pointing up |
| Many curled layers | rose, ranunculus, camellia | `flower()` with 4-5 layers |

For shapes not listed (iris, gladiolus, lily), write a new function that calls `put()`, modeled on `flower()`. First list the 3 features people recognize the species by (outline, center, petal arrangement) and show those. A head is only about 25-35 cells wide, so details under 2 cells disappear.

## 5. `flower()` for petalled flowers

This function is **not** in `index.html` yet. Paste it right before the line `// A bellflower:`.

```js
// Any flower made of petals around an axis. rows: [count, length, half width, rise°, curl°, base radius], sizes as shares of R.
// rise 0 = petal lies flat, 90 = stands along the axis; curl is added from base to tip; open 0..1 goes from bud to bloom.
function flower(c, axis, R, rows, color, heart, kind, open, tip = 0.5, cup = 0.35) {
  const a = unit(axis), up = Math.abs(a[2]) > 0.9 ? [1, 0, 0] : [0, 0, 1];
  const b1 = unit([a[1] * up[2] - a[2] * up[1], a[2] * up[0] - a[0] * up[2], a[0] * up[1] - a[1] * up[0]]);
  const b2 = [a[1] * b1[2] - a[2] * b1[1], a[2] * b1[0] - a[0] * b1[2], a[0] * b1[1] - a[1] * b1[0]];
  const st = 1.5 * step() / K;
  rows.forEach(([count, length, wide, rise, curl, base], k) => {
    const L = length * R, nu = Math.ceil(L / st) + 1, nv = Math.ceil(2 * wide * R / st) + 1;
    for (let i = 0; i < count; i++) {
      const vary = Math.sin(12.9 * i + 7.7 * k), phi = (i + 0.5 * (k % 2) + 0.08 * vary) / count * TAU;
      const cp = Math.cos(phi), sp = Math.sin(phi), tint = 0.94 + 0.06 * vary;
      let out = base * R, h = 0;
      for (let p = 0; p <= nu; p++) {
        const u = p / nu, bend = (88 + (rise + 5 * vary + curl * u - 88) * open) * Math.PI / 180, cb = Math.cos(bend), sb = Math.sin(bend);
        out += cb * L / nu; h += sb * L / nu;
        const half = wide * R * smoothstep(-0.35, 0.55, u) * Math.max(0, 1 - Math.max(0, (u - 0.5) / 0.5) ** 2.4) ** tip;
        const base3 = mix(heart, color, smoothstep(0, 0.45, u)), nook = 0.6 + 0.4 * smoothstep(0, 0.5, u);
        for (let q = 0; q <= nv; q++) {
          const v = -1 + 2 * q / nv, relief = cup * half * v * v, x = out - sb * relief, y = half * v, z = h + cb * relief;
          const e = x * cp - y * sp, f = x * sp + y * cp, n = -2 * cup * v, ne = -sb * cp - n * sp, nf = -sb * sp + n * cp;
          const nx = b1[0] * ne + b2[0] * nf + a[0] * cb, ny = b1[1] * ne + b2[1] * nf + a[1] * cb, nz = b1[2] * ne + b2[2] * nf + a[2] * cb;
          const s = nz < 0 ? -1 : 1, g = tint * (1 - 0.35 * Math.abs(v) ** 6) * (1 - 0.08 * Math.cos(9 * v) ** 2);  // dark rims separate petals
          const ix = Math.floor(px(c[0] + b1[0] * e + b2[0] * f + a[0] * z) / sw), iy = Math.floor(py(c[1] + b1[1] * e + b2[1] * f + a[1] * z) / sh);
          put(ix, iy, c[2] + b1[2] * e + b2[2] * f + a[2] * z, s * nx, s * ny, s * nz, base3[0] * g, base3[1] * g, base3[2] * g, kind, 0.14, nook);
        }
      }
    }
  });
}
```

### Tested settings

| Flower | `rows` | `axis` | `tip` | `cup` |
|---|---|---|---|---|
| Tulip | `[[3, 1.75, 0.5, 30, 62, 0.08], [3, 1.7, 0.46, 40, 48, 0.04]]` | `[0.004 * (hx - 300), -1, 0.3]` | 1.1 | 0.35 |
| Sunflower, daisy | `[[21, 0.72, 0.13, 12, -22, 0.34], [18, 0.66, 0.13, 26, -20, 0.32]]` | `[0.003 * (hx - 300), -0.35, 0.9]` | 0.8 | 0.25 |
| Rose | `[[5, 0.95, 0.52, 18, -8, 0.1], [5, 0.85, 0.48, 38, 6, 0.1], [5, 0.7, 0.42, 55, 18, 0.1], [5, 0.6, 0.32, 66, 30, 0.08], [4, 0.52, 0.24, 72, 40, 0.03]]` | `[0.003 * (hx - 300), -0.45, 0.85]` | 0.35 | 0.45 |

The rose settings are only a starting point: they still read a bit like ranunculus.

Tuning: higher `tip` = pointed petals, lower = round. Higher `cup` = more hollow petals. `rise` + `curl` near 90 = an upright cup; above 90 the mouth closes; negative `curl` droops outward.

### Hooking into `scene()`

In `MUMS.forEach(...)`, change `([x, y, z, R, , heart], h)` to `([x, y, z, R, color, heart], h)`, then replace the **whole** `if (opened[h] > 0) { ... }` block with:

```js
    if (opened[h] > 0) {
      flower([hx, hy + 0.7 * R, z], [0.004 * (hx - 300), -1, 0.3], R * smoothstep(0, 0.3, opened[h]),
        [[3, 1.75, 0.5, 30, 62, 0.08], [3, 1.7, 0.46, 40, 48, 0.04]], color, heart, MUM_K, smoothstep(0.2, 1, opened[h]), 1.1, 0.35);
    }
```

- That is the tulip. `hy + 0.7 * R` lowers the base so the whole bloom sits at its position; face-on flowers (sunflower, rose) use `hy`.
- A sunflower needs a center, added after `flower(...)`:
  `sphere(cx, cy, z + 0.06 * R, 0.38 * rp * opened[h], 0.14 * R, tone([110, 62, 24]), MUM_K, 0.1, 0.8);`
- A rose needs a core so it is not hollow:
  `sphere(cx, cy, z + 0.2 * R, 0.24 * rp * opened[h], 0.2 * R, heart, MUM_K, 0.1, 0.7);`
- Delete the `petals` constant once unused. **Keep `petal()`**: the falling petals use it.

## 6. What to change

- [ ] **Colors:** `PINK`, `ROSE`, `WHITE`, `CREAM` (petals and cores), `BELL_*`, `LEAF`, `STEM`, `SATIN` (ribbon). Rename constants whose names no longer match.
- [ ] **Matching light:** `AMBIENT`, `FILL`, `BLOOM_TINT`, `MOTE`, `SPARK`. In CSS: color and `text-shadow` of `#dedication`, color and `drop-shadow` of `#music`.
- [ ] **`MUMS` layout:** each row is `[x, y, z, radius, petal color, core color]`. Aim for 6-9 heads, radius 50-90, front heads with larger `z`.
- [ ] **`FEET`:** same length as `MUMS`, or stems go missing.
- [ ] **`LEAVES`:** the last number is the index of the head the leaf sways with; it must exist in `MUMS`. Shape leaves to the species.
- [ ] **`SPRAYS`:** filler flowers. Use `[]` to remove the bellflowers.
- [ ] **`WORDS`:** replace `pomponmum`, `bellflower` with the new species, no spaces.
- [ ] **Falling petals:** `color` in `drift` uses the new petal colors.
- [ ] **Text:** `<title>`, the emoji in `rel="icon"`, the canvas `aria-label`, `#dedication`.
- [ ] **Music:** `new Audio("music.mp3")`, if the user wants another track.

If a bloom breaks into nothing but `/ | - \`, raise `MUM_EDGE_SHARE` (0.5 -> 0.6) to keep letters; if petals merge into one blob, lower it.

## 7. Check before reporting done

Look at a real image; reading the code is not enough. Screenshot with Chrome or Edge (PowerShell, from the project folder; replace `tulip.html` with your file):

```powershell
$page = "tulip.html"
$chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
$url = ([Uri](Resolve-Path $page).Path).AbsoluteUri
& $chrome --headless=new --force-prefers-reduced-motion --hide-scrollbars --window-size=720,1280 --user-data-dir="$env:TEMP\hoa-chrome" --enable-logging=stderr --screenshot="$env:TEMP\hoa.png" $url | Out-Null
```

`--force-prefers-reduced-motion` skips the intro and captures the fully open bouquet. Open `%TEMP%\hoa.png` and check:

- [ ] The species is recognizable without a caption.
- [ ] No head floats off its stem, is cut by the frame, or covers the ribbon or dedication.
- [ ] White petals are not blown out; dark petals still show letters.
- [ ] No `CONSOLE` errors or `Assertion failed` in the log.
- [ ] In a normal browser: blooms open smoothly, sway, and the button plays and pauses music.
- [ ] Speed: no choppier than `index.html` on the same machine. If it is, raise the `1.5` in the `const st` line of `flower()` (too high leaves holes), then reduce petal counts.

Report the new file name, what changed, and what you could not check.

## Appendix: four-petal florets (hydrangea)

Data, replacing the `petals` constant. Rename `HEADS` to `MUMS`; `PALE` is a light accent such as `tone([226, 232, 255])`:

```js
const florets = HEADS.map(([, , , , c0, c1], h) => {
  const rng = mulberry32(7 + 31 * h), list = [], N = 340, off = rng() * TAU;
  for (let i = 0; i < N; i++) {
    const ny = 1 - 2 * (i + 0.5) / N, ring = Math.sqrt(1 - ny * ny), th = i * 2.39996 + off;
    const nx = ring * Math.cos(th), nz = ring * Math.sin(th);
    if (nz < -0.12) continue;
    const shade = mix(mix(c0, c1, clamp01(0.5 + 0.4 * (nx * 0.8 - ny * 0.6) + 0.5 * (rng() - 0.5))), PALE, 0.25 * rng() ** 2);
    const bright = 0.86 + 0.22 * rng(), j = 0.93 + 0.09 * rng();
    list.push({ nx, ny, nz, j, s: 0.14 + 0.06 * rng(), rot: rng() * Math.PI, nook: 0.45 + 0.55 * smoothstep(0.93, 1.02, j),
      r: shade[0] * bright, g: shade[1] * bright, b: shade[2] * bright });
  }
  return list;
});
```

Draws one floret. Add `FLOWER_K` and `EYE_K` kinds (or use `MUM_K` for both); `eye` is the center color:

```js
// A hydrangea floret: four rounded petals, foreshortened along its own normal.
function floret(cx, cy, cz, rs, nx, ny, nz, rot, r, g, b, eye, nook, bump) {
  const len = Math.hypot(nx, ny), ax = len > 1e-3 ? nx / len : 1, ay = len > 1e-3 ? ny / len : 0;
  const squash = 1 / Math.max(nz, 0.3);
  const [x0, x1, y0, y1] = box(cx, cy, rs, rs);
  for (let iy = y0; iy <= y1; iy++) {
    const dy = (iy + 0.5) * sh - cy;
    for (let ix = x0; ix <= x1; ix++) {
      const dx = (ix + 0.5) * sw - cx;
      const along = (dx * ax + dy * ay) * squash, across = dy * ax - dx * ay;
      const rho = Math.hypot(along, across) / rs;
      if (rho > 1) continue;
      const c2 = Math.abs(Math.cos(2 * (Math.atan2(across, along) - rot)));
      const edge = 0.45 + 0.55 * Math.sqrt(c2);
      if (rho > edge) continue;
      const z = cz + bump * (1 - rho * rho), tx = nx + 0.5 * dx / rs, ty = ny + 0.5 * dy / rs;
      if (rho < 0.15 && eye) put(ix, iy, z, tx, ty, nz + 0.3, eye[0], eye[1], eye[2], EYE_K, 0.1, nook);
      else {
        const f = (0.62 + 0.48 * rho / edge) * (0.72 + 0.28 * c2);
        put(ix, iy, z, tx, ty, nz, r * f, g * f, b * f, FLOWER_K, 0.12, nook);
      }
    }
  }
}
```

In `scene()`, replace the head block. `opened[h]` inflates the cluster from a bud:

```js
    if (opened[h] > 0) {
      const size = rp * opened[h];
      sphere(cx, cy, z, 0.9 * size, 0.9 * R, tone([34, 36, 70]), MUM_K, 0, 0.3);
      for (const f of florets[h]) {
        floret(cx + f.nx * size * f.j, cy + f.ny * 0.9 * size * f.j, z + f.nz * R * f.j, f.s * size, f.nx, f.ny, f.nz,
          f.rot, f.r, f.g, f.b, heart, f.nook, 0.06 * R);
      }
    }
```
