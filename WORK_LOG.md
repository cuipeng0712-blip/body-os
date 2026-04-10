# BODY·OS — Project Work Log

## Project Overview
A personal diet and exercise management app built as a single-file HTML application, designed for Android mobile use. All data persisted via `localStorage`.

---

## Feature Requirements

### Core Logic
- **Daily nutritional targets** = `weight × coefficient × (1 − deficit%)`
  - Carbs, protein, fat each have adjustable g/kg coefficients
- **Remaining intake** = target − actual intake (based on deficit-adjusted target)
- **BMR** (Mifflin-St Jeor): Male: `10W + 6.25H − 5A + 5`; Female: `10W + 6.25H − 5A − 161`
- **Calorie conversion**: carbs = 4 kcal/g, protein = 4 kcal/g, fat = 9 kcal/g
- **Calorie deficit**: adjustable 10–30% via holographic scratch card (+/− buttons)
- **Exercise burn**: `kcal/kg/h × weight × (duration_min / 60)`, 30+ exercises from Excel reference data

### Data Stored
- Settings: gender, age, height, weight, carb/protein/fat coefficients, deficit %
- Daily log: food entries (name, carbs, protein, fat, kcal) + exercise entries
- Weight history: date + weight entries

---

## App Structure

### 4 Pages (bottom capsule nav, icon-only)
| Page | Background | Content |
|------|-----------|---------|
| 今日 / Today | 111.jpg (vegetable basket) | Targets, intake, remaining, calorie overview, holographic card, macro chart, gauge |
| 记录 / Log | 222.jpg (carrots) | Add food form, food log list, add exercise form, exercise log list |
| 图表 / Charts | 333.jpg (dark greens) | Nutrition completion, deficit trend, weight chart, monthly heatmap |
| 设置 / Settings | 444.jpg (white radish) | Body info, nutrition coefficients, BMR display, save |

---

## Visual Design

### Global Style
- **Background**: Per-page food photography (local reference images), switched on nav tap
- **Cards**: Dark glass morphism — `rgba(5,5,8,0.72)` + `backdrop-filter: blur(18px)`, no drop shadow
- **Font**: JetBrains Mono 300 (local .ttf) for body text; `-apple-system / SF Pro` for numbers
- **Colors (Apple Health palette)**:
  - Blue `#007AFF` — carbohydrates
  - Green `#34C759` — protein / completion chart
  - Orange `#FF9500` — fat
  - Red `#FF3B30` — weight chart / alerts
  - Teal `#00e5a0` — deficit trend chart
- **Nav**: Floating dark capsule pill, centered, bottom 28px, icons only, no labels, active state = subtle white glow circle

### Holographic Scratch Card
- Acid lime-yellow → green → teal gradient (`rgba(218,255,35,1)` → `rgba(0,188,168,0.74)` → transparent)
- Right-side linear darkener preserving dot texture
- Separate offscreen `scrMask` canvas persists scratches while gradient redraws on tilt
- 3D tilt: `perspective(1000px) rotateY/rotateX` on pointer/touch move
- Jagged scratch shape with blob + spike ellipses using `destination-out` compositing
- Revealed content: big % number (88px SF Pro 700), +/− buttons to adjust deficit

### Charts
| Chart | Style |
|-------|-------|
| Macro bar | Grouped bars (target outline + intake gradient fill), glow |
| Gauge | Half-doughnut, color changes green/blue/red by completion |
| Nutrition completion | 3 thin bar series (carbs/protein/fat), Y-max = `(1−deficit%)×100` |
| Deficit trend | Green line (`#00e5a0`) + dot-grid area fill (custom plugin), hollow last point |
| Weight | Red line (`#FF3B30`) + red gradient fill, Y-axis auto-fits data range, hollow last point |
| Monthly heatmap | 5×7 rounded-square grid (ref 000 style), dark→lime green by completion %, glow on high days |

---

## Key Implementation Notes

### Dot-Fill Plugin
Custom Chart.js plugin `afterDatasetsDraw` that clips to the line path and renders a dot grid fading toward zero — creates the "dotted area fill" effect matching reference image 7.

### Scratch Persistence
- Two canvases: `foilCanvas` (visible, redrawn on tilt) + `scrMask` (offscreen, accumulates scratches)
- On each `paintFoil()` call: draw gradient → apply `scrMask` with `destination-out`
- Scratch interpolation: fill gaps between pointer samples every 7px

### Per-Page Background Switching
```javascript
const BG_MAP = {
  today:    "/Users/cuipeng/Desktop/reference/111.jpg",
  log:      "/Users/cuipeng/Desktop/reference/222.jpg",
  charts:   "/Users/cuipeng/Desktop/reference/333.jpg",
  settings: "/Users/cuipeng/Desktop/reference/444.jpg"
};
document.body.style.backgroundImage = `url('${BG_MAP[id]}')`;
```

### Weight Chart Fill
- Card uses `display:flex; flex-direction:column`
- Chart container uses `flex:1; position:relative`
- Canvas `position:absolute; inset:0` fills the container
- `maintainAspectRatio:false` on Chart.js instance

---

## Iteration History

1. Initial build — single HTML, 4 pages, all core logic, basic dark cards
2. Holographic card — foil gradient, scratch mechanic, 3D tilt
3. Chart styling — glow plugin, dot-fill plugin, ref image matching
4. Layout — postcard proportions, whitespace breathing room
5. Foil colors — acid lime-yellow gradient to match reference a–h
6. Chart overhaul — ref 5 (completion waveform), ref 6 (weight red line + stats), ref 7 (dot fill), ref 2 (monthly heatmap)
7. Glass morphism — background images, semi-transparent cards, remove shadows
8. Nav redesign — floating capsule pill, icon-only
9. Logic fix — daily targets now apply deficit % reduction
10. Apple Health colors — #007AFF / #34C759 / #FF9500 / #FF3B30
11. Completion chart Y-max — dynamic to `(1−deficit%)×100`
12. Weight chart — fills card using flex layout, y-axis auto-fit
13. Monthly heatmap — rounded squares (ref 000), #00e5a0 green scale, glow

---

## File Locations
- **App**: `/Users/cuipeng/Desktop/0409/index.html`
- **English version**: `/Users/cuipeng/Desktop/0409/index_en.html`
- **Reference images**: `/Users/cuipeng/Desktop/reference/`
- **Font**: `/Users/cuipeng/Library/Fonts/jetbrains-mono-v6-latin-300.ttf`
- **Exercise data source**: `/Users/cuipeng/Desktop/reference/【可任意分享】健身Excel超级套表...xlsx` (Sheet: 16有氧热量消耗)
