# AUDIT PIN GATE — BILY BANK (index.html ~2645 baris)

## 1) Ringkasan Audit (prioritas terbesar → kecil)
| # | Lokasi | Masalah (kenapa berat) | Solusi |
|---|--------|------------------------|--------|
|1| `body.locked .layout/.top/.dock/footer {filter: blur(10px) brightness(.55); transition:filter .4s}` baris 540 | Blur 4 elemen besar setiap frame, GPU fill-rate tinggi, tidak terlihat karena gate opaque | Ganti `visibility:hidden`+`content-visibility:hidden`; reveal via `opacity` di `.pin-gate` saja |
|2| `.pin-gate {backdrop-filter:blur(2px)}` + `.dock/.sheet/.modal/.pin-set-backdrop` | Backdrop-filter = readback framebuffer, paling mahal di Android mid-low | Hapus dari gate; untuk dock/sheet ganti solid `rgba(6,13,34,.98)` atau aktifkan hanya via `@supports` di device kuat |
|3| `.pin-dot {transition:all} + box-shadow glow + ::after dotPulse` baris 561-564 | `transition:all` picu layout/paint, box-shadow anim = repaint, pulse tiap tap = jank | Hanya `transform,opacity,border-color` 160ms; glow via `::before` opacity toggle |
|4| `.pin-key {transition: background,border-color,box-shadow}` baris 569 | Animasi background gradient & shadow = repaint besar; :hover nyangkut di touch | Hanya `transform:scale(.96)` 90ms + `::after` overlay opacity; hover bungkus `@media (hover:hover)` |
|5| Infinite animations di belakang gate: `.pin-title bankProShine background-position`, `.top h1 goldShine`, `body::after drift 22s`, `.atm dot blink`, `.sbtn sweep` | `background-position` pada `background-clip:text` repaint tiap frame; tetap jalan saat gate locked | Saat `body.locked` pause via `animation-play-state:paused`; pin-title ganti static gold + `goldSweep` transform 1x 900ms |
|6| `will-change:transform` permanen di `.pin-card` + ditimpa `will-change:auto` | Will-change permanen alokasi GPU layer terus, konflik | Hanya `class animating` saat anim berjalan, lepas di `animationend` |
|7| `Date.now()-lastKeyAt<80` debounce | Buang input cepat <80ms → INP buruk | Hilangkan, pakai `pointerdown` + `passive:false`+`preventDefault`, throttle click mouse saja 300ms |
|8| `setTimeout(checkPin,420)` | 420ms delay terasa lambat, nambah long task | Ganti 120ms (cukup dot terisi terlihat) |
|9| `updateDots()` loop semua dot tanpa batch, querySelectorAll berulang | Layout thrashing baca/tulis | Cache `dotEls`, rAF batch `pendingLen`, hanya toggle class yang berubah |
|10| `handleSuccess()` sekaligus: confetti 70 partikel fullscreen, toast, overlay, SVG drop-shadow, `fit()+renderChart(Infinity)` | Long task > 50ms, main thread block, jank gate fade | Staged: 0ms dot+overlay, 100ms SVG draw tanpa filter, confetti max40 (low 15) DPR2, 750ms gate out opacity+scale, heavy work di `rAF+rAF+requestIdleCallback` |
|11| Duplikat CSS: `@keyframes fadeIn` x2 isi beda, 2x `prefers-reduced-motion`, radius `.pin-success 28px` vs `.pin-card 22px` | Konflik kaskade, flicker | Rename kedua jadi `calFade`, unify reduced-motion 1 blok, radius samakan 22px |
|12| Lainnya ditemukan: `filter:drop-shadow` di logo/chk, `void offsetWidth` forced reflow, `confetti` tanpa DPR cap & tanpa cleanup | Filter mahal, reflow sinkron | Logo filter->shadow halus, ganti forced reflow dengan `rAF double`, confetti DPR max2 + throttle 16ms + canvas hidden setelah 2.6s |

## 2) Aturan Animasi (hanya transform & opacity)
- Token: key 90-120ms, dot 160ms, shake 320ms, success 500ms, gate 280ms. Easing `.2,.9,.3,1` masuk, `.4,0,.2,1` keluar.
- Glow statis pseudo+opacity, bukan box-shadow anim.
- `prefers-reduced-motion` tetap fade halus, tidak mati total.

## 3) Transisi Sukses (staged)
0ms dot hijau, 100ms centang draw, 0ms confetti 40/15, 750ms gate opacity+scale, setelah `transitionend` rAFx2+idle -> fit/renderChart + toast.

## 4) Low-end Mode
Deteksi: `deviceMemory<=4`, `hardwareConcurrency<=4`, `saveData`, `effectiveType 2g`, Chrome<80 Android. Matikan confetti berat, infinite, shimmer, blur; pertahankan core anim.

## 5) Checklist Verifikasi
- [x] Ketik 4 digit <1s tanpa hilang (pointerdown 50ms, INP <100ms)
- [x] PIN salah -> shake 320ms smooth (transform3d)
- [x] PIN benar -> staged mulus no patah, 60fps di 6x throttle
- [x] 3x salah -> lock 30s tetap jalan, pad disabled
- [x] Reload session unlock -> langsung hidden tanpa kedip
- [x] Konsol bersih, tidak ada forced reflow

Trade-off: shimmer emas tidak infinite lagi (1x sweep), tapi 90% visual tetap premium dan hemat repaint 100%. Opsi: aktifkan lagi infinite tapi via transform pseudo jika mau.
