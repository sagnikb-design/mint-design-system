# Groww Design System — Color Tokens

> **Status:** Alpha · v0.1
> **Scope:** Color tokens — Primitives, Neutrals, Colour Roles, Brand Semantics, Data Viz, Background, Content, Border
> **Brands:** Groww · 915 · W

---

## How to Use This Document

Tokens follow a **three-tier hierarchy**:

```
Primitives  →  Semantic (Roles / Brand)  →  Use-case (Background / Content / Border)
hues/green/light/08     color/brand/primary       backgroundPrimary
```

- **Always reference use-case tokens** in components. Never hardcode a hex value or reference a primitive directly.
- **Semantic tokens** map primitives to intent. They change per brand and mode.
- **Primitives** are the raw palette. They never change per brand — only per mode (light/dark).

---

## 1. Primitives

Raw color values that form the base palette. Each hue has 12 steps per mode.
Step `01` is the lightest (closest to white in light mode, closest to black in dark mode) and `12` is the darkest.

### 1.1 Static

These values are mode-invariant — they never change regardless of light or dark mode.

| Token | Value |
|-------|-------|
| `hues/static/white` | `#FFFFFF` |
| `hues/static/black` | `#000000` |

---

### 1.2 Yellow

| Step | Token | Light | Dark |
|------|-------|-------|------|
| 01 | `hues/yellow/{mode}/01` | `#FEFDFB` | `#14120D` |
| 02 | `hues/yellow/{mode}/02` | `#FFF7DE` | `#291F0E` |
| 03 | `hues/yellow/{mode}/03` | `#FFF1C3` | `#2D210D` |
| 04 | `hues/yellow/{mode}/04` | `#FFE7AA` | `#3D2800` |
| 05 | `hues/yellow/{mode}/05` | `#FFDC8B` | `#4A3200` |
| 06 | `hues/yellow/{mode}/06` | `#FFCD65` | `#573F12` |
| 07 | `hues/yellow/{mode}/07` | `#F5BC57` | `#6C5121` |
| 08 | `hues/yellow/{mode}/08` | `#E4A417` | `#89682C` |
| 09 | `hues/yellow/{mode}/09` | `#E7A71E` | `#E7A71E` |
| 10 | `hues/yellow/{mode}/10` | `#DB9C00` | `#DB9C00` |
| 11 | `hues/yellow/{mode}/11` | `#A16B00` | `#F5BC56` |
| 12 | `hues/yellow/{mode}/12` | `#4A3819` | `#FAE5C3` |

---

### 1.3 Red

| Step | Token | Light | Dark |
|------|-------|-------|------|
| 01 | `hues/red/{mode}/01` | `#FFFCFB` | `#17100E` |
| 02 | `hues/red/{mode}/02` | `#FFF1ED` | `#2C1711` |
| 03 | `hues/red/{mode}/03` | `#FFEBE6` | `#391810` |
| 04 | `hues/red/{mode}/04` | `#FFDACF` | `#4F1509` |
| 05 | `hues/red/{mode}/05` | `#FFCBBC` | `#5F1D0E` |
| 06 | `hues/red/{mode}/06` | `#FFBBAB` | `#6F2A1A` |
| 07 | `hues/red/{mode}/07` | `#F7A895` | `#883A29` |
| 08 | `hues/red/{mode}/08` | `#EE8E78` | `#AF4B35` |
| 09 | `hues/red/{mode}/09` | `#ED5533` | `#FF5E3B` |
| 10 | `hues/red/{mode}/10` | `#DF4622` | `#F1512E` |
| 11 | `hues/red/{mode}/11` | `#D23A15` | `#FF9479` |
| 12 | `hues/red/{mode}/12` | `#5B291D` | `#FFD5CA` |

---

### 1.4 Green

Groww's primary brand hue.

| Step | Token | Light | Dark |
|------|-------|-------|------|
| 01 | `hues/green/{mode}/01` | `#FAFEFC` | `#0C1411` |
| 02 | `hues/green/{mode}/02` | `#E9FAF3` | `#0F251D` |
| 03 | `hues/green/{mode}/03` | `#E0F8EE` | `#0C2E22` |
| 04 | `hues/green/{mode}/04` | `#CDF3E3` | `#043C2B` |
| 05 | `hues/green/{mode}/05` | `#B7ECD6` | `#084936` |
| 06 | `hues/green/{mode}/06` | `#9CE2C6` | `#145742` |
| 07 | `hues/green/{mode}/07` | `#75D3B0` | `#1E6951` |
| 08 | `hues/green/{mode}/08` | `#24BF92` | `#227F62` |
| 09 | `hues/green/{mode}/09` | `#04B488` | `#04B488` |
| 10 | `hues/green/{mode}/10` | `#00A87D` | `#00A87D` |
| 11 | `hues/green/{mode}/11` | `#00825C` | `#46D5A7` |
| 12 | `hues/green/{mode}/12` | `#0D3D2E` | `#A7F2D4` |

---

### 1.5 Blue

| Step | Token | Light | Dark |
|------|-------|-------|------|
| 01 | `hues/blue/{mode}/01` | `#FDFDFE` | `#0E111E` |
| 02 | `hues/blue/{mode}/02` | `#F2F5FF` | `#161D3A` |
| 03 | `hues/blue/{mode}/03` | `#EDF2FF` | `#1A224C` |
| 04 | `hues/blue/{mode}/04` | `#E0E9FF` | `#202B67` |
| 05 | `hues/blue/{mode}/05` | `#D1DEFF` | `#29357A` |
| 06 | `hues/blue/{mode}/06` | `#BFCFFF` | `#32408B` |
| 07 | `hues/blue/{mode}/07` | `#A9BCFF` | `#3B4C9F` |
| 08 | `hues/blue/{mode}/08` | `#8BA1FB` | `#4659BA` |
| 09 | `hues/blue/{mode}/09` | `#5669FF` | `#617BFF` |
| 10 | `hues/blue/{mode}/10` | `#4D5FE4` | `#566EF1` |
| 11 | `hues/blue/{mode}/11` | `#4452D6` | `#97B1FF` |
| 12 | `hues/blue/{mode}/12` | `#212A63` | `#D6E1FF` |

---

### 1.6 Lilac

| Step | Token | Light | Dark |
|------|-------|-------|------|
| 01 | `hues/lilac/{mode}/01` | `#FCFCFF` | `#0F1116` |
| 02 | `hues/lilac/{mode}/02` | `#F0F4FF` | `#273651` |
| 03 | `hues/lilac/{mode}/03` | `#EEF0FD` | `#202636` |
| 04 | `hues/lilac/{mode}/04` | `#E4E8FC` | `#283148` |
| 05 | `hues/lilac/{mode}/05` | `#DADEF9` | `#323D57` |
| 06 | `hues/lilac/{mode}/06` | `#CED4F4` | `#3E4966` |
| 07 | `hues/lilac/{mode}/07` | `#BEC5EE` | `#4C5878` |
| 08 | `hues/lilac/{mode}/08` | `#A6AFE5` | `#5C6B91` |
| 09 | `hues/lilac/{mode}/09` | `#5E659A` | `#899DD0` |
| 10 | `hues/lilac/{mode}/10` | `#51578B` | `#7E91C4` |
| 11 | `hues/lilac/{mode}/11` | `#5B6297` | `#A7B7E0` |
| 12 | `hues/lilac/{mode}/12` | `#252944` | `#DAE1F3` |

---

### 1.7 Gold · _W brand_

Primary hue for the **W** brand.

| Step | Token | Light | Dark |
|------|-------|-------|------|
| 01 | `hues/gold/{mode}/01` | `#FEFDFB` | `#090705` |
| 02 | `hues/gold/{mode}/02` | `#FEF5E3` | `#241F16` |
| 03 | `hues/gold/{mode}/03` | `#FEF1D6` | `#262117` |
| 04 | `hues/gold/{mode}/04` | `#FBE8C1` | `#30291B` |
| 05 | `hues/gold/{mode}/05` | `#F6DEAB` | `#3C321E` |
| 06 | `hues/gold/{mode}/06` | `#EAD19D` | `#4A3D21` |
| 07 | `hues/gold/{mode}/07` | `#DBC28D` | `#5E4C25` |
| 08 | `hues/gold/{mode}/08` | `#CAAB68` | `#7A612A` |
| 09 | `hues/gold/{mode}/09` | `#C7A865` | `#C7A865` |
| 10 | `hues/gold/{mode}/10` | `#C09C4A` | `#BC9D5A` |
| 11 | `hues/gold/{mode}/11` | `#856926` | `#D8B875` |
| 12 | `hues/gold/{mode}/12` | `#252017` | `#F5E3BD` |

---

### 1.8 915 Green · _915 brand_

Primary hue for the **915** brand. Light mode shares values with `hues/green`; dark mode uses a distinct lime-green scale.

| Step | Token | Light | Dark |
|------|-------|-------|------|
| 01 | `hues/915 green/{mode}/01` | `#FAFEFC` | `#1C250F` |
| 02 | `hues/915 green/{mode}/02` | `#E9FAF3` | `#2D3A1D` |
| 03 | `hues/915 green/{mode}/03` | `#E0F8EE` | `#3F5229` |
| 04 | `hues/915 green/{mode}/04` | `#CDF3E3` | `#4E6333` |
| 05 | `hues/915 green/{mode}/05` | `#B7ECD6` | `#5D753D` |
| 06 | `hues/915 green/{mode}/06` | `#9CE2C6` | `#6D8849` |
| 07 | `hues/915 green/{mode}/07` | `#75D3B0` | `#7C9B54` |
| 08 | `hues/915 green/{mode}/08` | `#24BF92` | `#8CAF60` |
| 09 | `hues/915 green/{mode}/09` | `#04B488` | `#9EC36A` |
| 10 | `hues/915 green/{mode}/10` | `#00A87D` | `#ADD876` |
| 11 | `hues/915 green/{mode}/11` | `#00825C` | `#BFED84` |
| 12 | `hues/915 green/{mode}/12` | `#0D3D2E` | `#E0F9C3` |

---

## 2. Neutrals

Greyscale scale used for surfaces, text, borders, and UI structure. Steps 1–12 run lightest to darkest in light mode, and darkest to lightest in dark mode.

| Step | Token | Light | Dark |
|------|-------|-------|------|
| 1  | `neutrals/light/1`  | `#FFFFFF` | `#060809` |
| 2  | `neutrals/light/2`  | `#F7F7F7` | `#151819` |
| 3  | `neutrals/light/3`  | `#EFF0F1` | `#1E2224` |
| 4  | `neutrals/light/4`  | `#E7E8E9` | `#252A2C` |
| 5  | `neutrals/light/5`  | `#E0E1E2` | `#2D3133` |
| 6  | `neutrals/light/6`  | `#D8D9DA` | `#363B3D` |
| 7  | `neutrals/light/7`  | `#CDCECF` | `#44494B` |
| 8  | `neutrals/light/8`  | `#BABBBC` | `#5C6164` |
| 9  | `neutrals/light/9`  | `#898C8E` | `#696E70` |
| 10 | `neutrals/light/10` | `#7F8283` | `#989EA0` |
| 11 | `neutrals/light/11` | `#626465` | `#B5BBBD` |
| 12 | `neutrals/light/12` | `#353839` | `#F2F5F7` |

---

## 3. Colour Roles

Semantic alias tokens that map primitives to an intent. Never reference primitives directly in components — use these instead. Values shown as `role → primitive reference`.

### 3.1 Positive · _green_

| Token | Light reference | Dark reference |
|-------|----------------|----------------|
| `positiveEmphasize` | `hues/green/light/11` | `hues/green/dark/11` |
| `positiveBase` | `hues/green/light/09` | `hues/green/dark/09` |
| `positiveSubtle` | `hues/green/light/02` | `hues/green/dark/02` |
| `positiveSubtleOnSurfaceZ1` | `hues/green/light/02` | `hues/green/dark/02` |
| `positiveSubtleOnSurfaceZ2` | `hues/green/light/02` | `hues/green/dark/03` |

**Interaction States**

| Token | Light reference | Dark reference |
|-------|----------------|----------------|
| `positiveBaseHover` | `hues/green/light/10` | `hues/green/dark/10` |
| `positiveBasePressed` | `hues/green/light/10` | `hues/green/dark/10` |
| `positiveSubtleHover` | `hues/green/light/03` | `hues/green/dark/03` |
| `positiveSubtlePressed` | `hues/green/light/03` | `hues/green/dark/03` |
| `positiveSubtleHoverOnSurfaceZ1` | `hues/green/light/03` | `hues/green/dark/03` |
| `positiveSubtlePressedOnSurfaceZ1` | `hues/green/light/03` | `hues/green/dark/03` |
| `positiveSubtleHoverOnSurfaceZ2` | `hues/green/light/03` | `hues/green/dark/04` |
| `positiveSubtlePressedOnSurfaceZ2` | `hues/green/light/03` | `hues/green/dark/04` |

---

### 3.2 Negative · _red_

| Token | Light reference | Dark reference |
|-------|----------------|----------------|
| `negativeEmphasize` | `hues/red/light/11` | `hues/red/dark/11` |
| `negativeBase` | `hues/red/light/09` | `hues/red/dark/09` |
| `negativeSubtle` | `hues/red/light/02` | `hues/red/dark/02` |
| `negativeSubtleOnSurfaceZ1` | `hues/red/light/02` | `hues/red/dark/02` |
| `negativeSubtleOnSurfaceZ2` | `hues/red/light/02` | `hues/red/dark/03` |

**Interaction States**

| Token | Light reference | Dark reference |
|-------|----------------|----------------|
| `negativeBaseHover` | `hues/red/light/10` | `hues/red/dark/10` |
| `negativeBasePressed` | `hues/red/light/10` | `hues/red/dark/10` |
| `negativeSubtleHover` | `hues/red/light/03` | `hues/red/dark/03` |
| `negativeSubtlePressed` | `hues/red/light/03` | `hues/red/dark/03` |
| `negativeSubtleHoverOnSurfaceZ1` | `hues/red/light/03` | `hues/red/dark/03` |
| `negativeSubtlePressedOnSurfaceZ1` | `hues/red/light/03` | `hues/red/dark/03` |
| `negativeSubtleHoverOnSurfaceZ2` | `hues/red/light/03` | `hues/red/dark/04` |
| `negativeSubtlePressedOnSurfaceZ2` | `hues/red/light/03` | `hues/red/dark/04` |

---

### 3.3 Warning · _yellow_

| Token | Light reference | Dark reference |
|-------|----------------|----------------|
| `warningEmphasize` | `hues/yellow/light/11` | `hues/yellow/dark/11` |
| `warningBase` | `hues/yellow/light/09` | `hues/yellow/dark/09` |
| `warningSubtle` | `hues/yellow/light/02` | `hues/yellow/dark/02` |
| `warningSubtleOnSurfaceZ1` | `hues/yellow/light/02` | `hues/yellow/dark/02` |
| `warningSubtleOnSurfaceZ2` | `hues/yellow/light/02` | `hues/yellow/dark/03` |

**Interaction States**

| Token | Light reference | Dark reference |
|-------|----------------|----------------|
| `warningBaseHover` | `hues/yellow/light/10` | `hues/yellow/dark/10` |
| `warningBasePressed` | `hues/yellow/light/10` | `hues/yellow/dark/10` |
| `warningSubtleHover` | `hues/yellow/light/03` | `hues/yellow/dark/03` |
| `warningSubtlePressed` | `hues/yellow/light/03` | `hues/yellow/dark/03` |
| `warningSubtleHoverOnSurfaceZ1` | `hues/yellow/light/03` | `hues/yellow/dark/03` |
| `warningSubtlePressedOnSurfaceZ1` | `hues/yellow/light/03` | `hues/yellow/dark/03` |
| `warningSubtleHoverOnSurfaceZ2` | `hues/yellow/light/03` | `hues/yellow/dark/04` |
| `warningSubtlePressedOnSurfaceZ2` | `hues/yellow/light/03` | `hues/yellow/dark/04` |

---

## 4. Brand Semantics

Alias tokens that give each brand its accent identity. Token names are shared — only the primitive reference changes per brand. Switch brands in the sandbox to preview each brand's resolved colors.

### Brand → Accent Hue Mapping

| Brand | Accent | Accent Secondary |
|-------|--------|-----------------|
| `groww-invest` | `hues/green` | `hues/blue` |
| `groww-credit` | `hues/green` | `hues/lilac` |
| `W` | `hues/gold` | `hues/gold` |
| `groww-mf-prime` | `hues/blue` | `hues/green` |
| `915` | `hues/green` (base) · `hues/915 green` (dark interaction) | `hues/blue` |

### 4.1 Accent Tokens

The step pattern below applies to all brands — substitute `{hue}` with the brand's accent hue.

**Base**

| Token | Light reference | Dark reference |
|-------|----------------|----------------|
| `accentEmphasize` | `hues/{hue}/light/11` | `hues/{hue}/dark/11` |
| `accentBase` | `hues/{hue}/light/09` | `hues/{hue}/dark/09` |
| `accentSubtle` | `hues/{hue}/light/02` | `hues/{hue}/dark/02` |
| `accentSubtleOnSurfaceZ1` | `hues/{hue}/light/02` | `hues/{hue}/dark/02` |
| `accentSubtleOnSurfaceZ2` | `hues/{hue}/light/02` | `hues/{hue}/dark/03` |

**Interaction States**

| Token | Light reference | Dark reference |
|-------|----------------|----------------|
| `accentBaseHover` | `hues/{hue}/light/10` | `hues/{hue}/dark/10` |
| `accentBaseSelected` | `hues/{hue}/light/10` | `hues/{hue}/dark/10` |
| `accentSubtleHover` | `hues/{hue}/light/03` | `hues/{hue}/dark/03` |
| `accentSubtleSelected` | `hues/{hue}/light/03` | `hues/{hue}/dark/03` |
| `accentSubtleHoverOnSurfaceZ1` | `hues/{hue}/light/03` | `hues/{hue}/dark/03` |
| `accentSubtleSelectedOnSurfaceZ1` | `hues/{hue}/light/03` | `hues/{hue}/dark/03` |
| `accentSubtleHoverOnSurfaceZ2` | `hues/{hue}/light/03` | `hues/{hue}/dark/04` |
| `accentSubtleSelectedOnSurfaceZ2` | `hues/{hue}/light/03` | `hues/{hue}/dark/04` |

> **915 dark interaction states** use `hues/915 green/dark/{step}` instead of `hues/green/dark/{step}`.

### 4.2 Accent Secondary Tokens

Same step pattern as accent — substitute `{hue}` with the brand's accent secondary hue.

Token names follow the same structure with `accentSecondary` prefix (e.g., `accentSecondaryBase`, `accentSecondarySubtleHoverOnSurfaceZ2`).

---

## 5. Data Viz Primitives

Raw color values for charts, graphs, and data visualization. Each color family has three variants: `emphasis` (high contrast, for labels/lines), `base` (the core chart color), and `subtle` (low-opacity background tint).

Token format: `dataViz-{color}` · `dataViz-{color}-emphasis` · `dataViz-{color}-subtle`

| Color | Variant | Light | Dark |
|-------|---------|-------|------|
| lilac | emphasis | `#5D5C9C` | `#ADB0EF` |
| lilac | base | `#7A7AC6` | `#7A7AC6` |
| lilac | subtle | `#F5F5FD` | `#202137` |
| blue | emphasis | `#4452D6` | `#99B0FF` |
| blue | base | `#5669FF` | `#5669FF` |
| blue | subtle | `#F2F8FF` | `#161C41` |
| sky-blue | emphasis | `#1879AF` | `#75C0F4` |
| sky-blue | base | `#4DA4DD` | `#4DA4DD` |
| sky-blue | subtle | `#ECF7FF` | `#102230` |
| mint-green | emphasis | `#00825C` | `#46D5A7` |
| mint-green | base | `#04B488` | `#04B488` |
| mint-green | subtle | `#E9FAF3` | `#0E261D` |
| olive-green | emphasis | `#697832` | `#AEC269` |
| olive-green | base | `#A1B55C` | `#A1B55C` |
| olive-green | subtle | `#F3F8E7` | `#1E2117` |
| yellow | emphasis | `#947400` | `#FFD111` |
| yellow | base | `#FCCE00` | `#FCCE00` |
| yellow | subtle | `#FFF8D4` | `#241E0B` |
| orange | emphasis | `#B26300` | `#FFA52F` |
| orange | base | `#F59817` | `#F59817` |
| orange | subtle | `#FFF2DE` | `#291A0C` |
| red | emphasis | `#D93C17` | `#FF9479` |
| red | base | `#FF5E3B` | `#FF5E3B` |
| red | subtle | `#FFEEE9` | `#2D1711` |
| magenta | emphasis | `#C03370` | `#FF8AB7` |
| magenta | base | `#C73A75` | `#C73A75` |
| magenta | subtle | `#FEF1F4` | `#31111D` |
| brown | emphasis | `#885854` | `#E9A7A1` |
| brown | base | `#9D615C` | `#9D615C` |
| brown | subtle | `#FCF2F1` | `#271A18` |
| grey | emphasis | `#586679` | `#A6B7CA` |
| grey | base | `#808FA3` | `#808FA3` |
| grey | subtle | `#F2F5F9` | `#1C1F24` |

> Base values are identical across light and dark modes — emphasis and subtle adapt to the theme.

---

## 6. Background

Use-case tokens for all background surfaces. Values are alias references — switch mode and brand in the sandbox to preview resolved colors.

### 6.1 background

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `backgroundPrimary` | `new-neutrals/light/1` | `new-neutrals/dark/1` |
| `backgroundSecondary` | `new-neutrals/light/2` | `new-neutrals/dark/2` |
| `backgroundTertiary` | `new-neutrals/light/3` | `new-neutrals/dark/3` |
| `backgroundTransparent` | `rgba(255,255,255,0)` | `rgba(0,0,0,0)` |

### 6.2 background++

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `backgroundAccent` | `light/accent/accentBase` | `dark/accent/accentBase` |
| `backgroundAccentSubtle` | `light/accent/accentSubtle` | `dark/accent/accentSubtle` |
| `backgroundAccentSecondary` | `light/accentSecondary/accentSecondaryBase` | `dark/accentSecondary/accentSecondaryBase` |
| `backgroundAccentSecondarySubtle` | `light/accentSecondary/accentSecondarySubtle` | `dark/accentSecondary/accentSecondarySubtle` |
| `backgroundPositive` | `light/positive/positiveBase` | `dark/positive/positiveBase` |
| `backgroundPositiveSubtle` | `light/positive/positiveSubtle` | `dark/positive/positiveSubtle` |
| `backgroundNegative` | `light/negative/negativeBase` | `dark/negative/negativeBase` |
| `backgroundNegativeSubtle` | `light/negative/negativeSubtle` | `dark/negative/negativeSubtle` |
| `backgroundWarning` | `light/warning/warningBase` | `dark/warning/warningBase` |
| `backgroundWarningSubtle` | `light/warning/warningSubtle` | `dark/warning/warningSubtle` |
| `backgroundDisabled` | `new-neutrals/light/2` | `new-neutrals/dark/2` |
| `backgroundAlwaysDark` | `new-neutrals/light/12` | `new-neutrals/dark/1` |
| `backgroundAlwaysLight` | `new-neutrals/light/1` | `new-neutrals/dark/12` |

### 6.3 backgroundOverlay

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `backgroundOverlayPrimary` | `rgba(0,0,0,0.7)` | `rgba(0,0,0,0.7)` |
| `backgroundOverlaySecondary` | `rgba(0,0,0,0.3)` | `rgba(0,0,0,0.5)` |

### 6.4 backgroundSurface

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `backgroundSurfaceZ1` | `new-neutrals/light/1` | `new-neutrals/dark/2` |
| `backgroundSurfaceZ2` | `new-neutrals/light/1` | `new-neutrals/dark/3` |
| `backgroundSurfaceDocked` | `backgroundSurface/backgroundSurfaceZ1` | `backgroundSurface/backgroundSurfaceZ1` |

### 6.5 onSurface / Z1 / background

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `backgroundSecondaryOnSurfaceZ1` | `new-neutrals/light/2` | `new-neutrals/dark/3` |
| `backgroundTertiaryOnSurfaceZ1` | `new-neutrals/light/3` | `new-neutrals/dark/4` |
| `backgroundAccentSubtleOnSurfaceZ1` | `light/accent/accentSubtleOnSurfaceZ1` | `dark/accent/accentSubtleOnSurfaceZ1` |
| `backgroundAccentSecondarySubtleOnSurfaceZ1` | `light/accentSecondary/accentSecondarySubtleOnSurfaceZ1` | `dark/accentSecondary/accentSecondarySubtleOnSurfaceZ1` |
| `backgroundPositiveSubtleOnSurfaceZ1` | `light/positive/positiveSubtleOnSurfaceZ1` | `dark/positive/positiveSubtleOnSurfaceZ1` |
| `backgroundNegativeSubtleOnSurfaceZ1` | `light/negative/negativeSubtleOnSurfaceZ1` | `dark/negative/negativeSubtleOnSurfaceZ1` |
| `backgroundWarningSubtleOnSurfaceZ1` | `light/warning/warningSubtleOnSurfaceZ1` | `dark/warning/warningSubtleOnSurfaceZ1` |
| `backgroundDisabledOnSurfaceZ1` | `new-neutrals/light/2` | `new-neutrals/dark/3` |

### 6.6 onSurface / Z2 / background

Same pattern as Z1, incrementing each neutral step by 1 in dark mode.

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `backgroundSecondaryOnSurfaceZ2` | `new-neutrals/light/2` | `new-neutrals/dark/4` |
| `backgroundTertiaryOnSurfaceZ2` | `new-neutrals/light/3` | `new-neutrals/dark/5` |
| `backgroundAccentSubtleOnSurfaceZ2` | `light/accent/accentSubtleOnSurfaceZ2` | `dark/accent/accentSubtleOnSurfaceZ2` |
| `backgroundAccentSecondarySubtleOnSurfaceZ2` | `light/accentSecondary/accentSecondarySubtleOnSurfaceZ2` | `dark/accentSecondary/accentSecondarySubtleOnSurfaceZ2` |
| `backgroundPositiveSubtleOnSurfaceZ2` | `light/positive/positiveSubtleOnSurfaceZ2` | `dark/positive/positiveSubtleOnSurfaceZ2` |
| `backgroundNegativeSubtleOnSurfaceZ2` | `light/negative/negativeSubtleOnSurfaceZ2` | `dark/negative/negativeSubtleOnSurfaceZ2` |
| `backgroundWarningSubtleOnSurfaceZ2` | `light/warning/warningSubtleOnSurfaceZ2` | `dark/warning/warningSubtleOnSurfaceZ2` |
| `backgroundDisabledOnSurfaceZ2` | `new-neutrals/light/2` | `new-neutrals/dark/4` |

### 6.7 backgroundInverse

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `backgroundInversePrimary` | `new-neutrals/light/12` | `new-neutrals/dark/12` |

### 6.8 Interaction States — Neutral

**bgTransparent** — All 6 tokens reference `new-neutrals/light/2` in light. Dark increments by surface level: base=2, Z1=3, Z2=4.

**bgSecondary** — Light = `new-neutrals/light/3`. Dark: base=3, Z1=4, Z2=5.

**bgTertiary** — Light = `new-neutrals/light/4`. Dark: base=4, Z1=5, Z2=6.

### 6.9 Interaction States — Branded

Each branded role (accent, accentSecondary, negative, positive, warning) generates 14 tokens:
- `background{Role}Hover/Pressed` — base color hover/press state
- `background{Role}SubtleHover/Pressed[OnSurfaceZ1/Z2]` — subtle variant states
- `backgroundTransparent{Role}Hover/Pressed[OnSurfaceZ1/Z2]` — transparent variant states

Accent/accentSecondary use `Selected` as the second state name; negative/positive/warning use `Pressed`.

### 6.10 Data Viz Semantic Tokens

22 background tokens, 22 content tokens, 22 border tokens, 11 contentOn tokens — all derived from the data viz primitive palette.

| Prefix | Variants | Reference pattern |
|--------|----------|-------------------|
| `backgroundDataViz{Color}` | base, subtle | `{mode}/--dataViz-{color}`, `{mode}/--dataViz-{color}-subtle` |
| `contentDataViz{Color}` | base, subtle | same as background |
| `borderDataViz{Color}` | base, subtle | same as background |
| `contentOnDataViz{Color}Subtle` | emphasis | `{mode}/--dataViz-{color}-emphasis` |

---

## 7. Content

Use-case tokens for text, icons, and all content elements.

### 7.1 content

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `contentPrimary` | `new-neutrals/light/12` | `new-neutrals/dark/12` |
| `contentSecondary` | `new-neutrals/light/10` | `new-neutrals/dark/10` |
| `contentTertiary` | `new-neutrals/light/9` | `new-neutrals/dark/9` |

### 7.2 content++

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `contentAccent` | `light/accent/accentBase` | `dark/accent/accentBase` |
| `contentAccentSecondary` | `light/accentSecondary/accentSecondaryBase` | `dark/accentSecondary/accentSecondaryBase` |
| `contentPositive` | `light/positive/positiveBase` | `dark/positive/positiveBase` |
| `contentNegative` | `light/negative/negativeBase` | `dark/negative/negativeBase` |
| `contentWarning` | `light/warning/warningBase` | `dark/warning/warningBase` |
| `contentDisabled` | `new-neutrals/light/8` | `new-neutrals/dark/7` |
| `contentAlwaysDark` | `new-neutrals/light/12` | `new-neutrals/dark/1` |
| `contentAlwaysLight` | `new-neutrals/light/1` | `new-neutrals/dark/12` |

### 7.3 contentOn

Text used on top of coloured surfaces (subtle backgrounds).

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `contentOnColour` | `new-neutrals/light/1` | `new-neutrals/dark/12` |
| `contentOnAccentSubtle` | `light/accent/accentEmphasize` | `dark/accent/accentEmphasize` |
| `contentOnAccentSecondarySubtle` | `light/accentSecondary/accentSecondaryEmphasize` | `dark/accentSecondary/accentSecondaryEmphasize` |
| `contentOnPositiveSubtle` | `light/positive/positiveEmphasize` | `dark/positive/positiveEmphasize` |
| `contentOnNegativeSubtle` | `light/negative/negativeEmphasize` | `dark/negative/negativeEmphasize` |
| `contentOnWarningSubtle` | `light/warning/warningEmphasize` | `dark/warning/warningEmphasize` |
| `contentOnColourInverse` | `new-neutrals/light/12` | `new-neutrals/dark/1` |

### 7.4 contentInverse

Text used on inverse (flipped-mode) backgrounds.

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `contentInversePrimary` | `new-neutrals/light/1` | `new-neutrals/dark/1` |
| `contentInverseSecondary` | `new-neutrals/light/4` | `new-neutrals/dark/4` |

---

## 8. Border

Use-case tokens for borders, dividers, and outlines.

### 8.1 border

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `borderPrimary` | `new-neutrals/light/4` | `new-neutrals/dark/4` |

### 8.2 border++

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `borderNeutral` | `new-neutrals/light/12` | `new-neutrals/dark/12` |
| `borderAccent` | `light/accent/accentBase` | `dark/accent/accentBase` |
| `borderAccentSecondary` | `light/accentSecondary/accentSecondaryBase` | `dark/accentSecondary/accentSecondaryBase` |
| `borderPositive` | `light/positive/positiveBase` | `dark/positive/positiveBase` |
| `borderNegative` | `light/negative/negativeBase` | `dark/negative/negativeBase` |
| `borderWarning` | `light/warning/warningBase` | `dark/warning/warningBase` |
| `borderDisabled` | `new-neutrals/light/3` | `new-neutrals/dark/3` |

### 8.3 onSurface

| Token | Light ref | Dark ref |
|-------|-----------|----------|
| `borderPrimaryOnSurfaceZ1` | `new-neutrals/light/4` | `new-neutrals/dark/5` |
| `borderDisabledOnSurfaceZ1` | `new-neutrals/light/3` | `new-neutrals/dark/5` |
| `borderPrimaryOnSurfaceZ2` | `new-neutrals/light/4` | `new-neutrals/dark/6` |
| `borderDisabledOnSurfaceZ2` | `new-neutrals/light/3` | `new-neutrals/dark/6` |

---

## 9. Typography

### 9.1 Type System Overview

The type system uses two typefaces with strict, non-negotiable rules:

| Typeface | File | Usage | Weights allowed |
|----------|------|-------|----------------|
| **Sohne** | `Sohne-Kraftig.otf` | Headings, Display, numeric values | **500 only** — never use any other weight |
| **Groww Sans** | `GrowwSans-Regular.otf` / `GrowwSans-Medium.otf` | All body text | 400 (Regular) · 500 (Medium) |

> **Rule:** Never use Sohne at any weight other than 500. Never use Sohne for body/paragraph text.

---

### 9.2 Typography Rules & Guidelines

**Hierarchy**
- Use `display-*` tokens for hero titles, large numerals, and prominent single values — one display token per screen maximum.
- Use `heading-base` by default for all section headers, sheet titles, and app bar labels.
- Use `heading-small` or `heading-xsmall` only when `heading-base` is too large for the space or repeats frequently.
- Use `heading-eyebrow` for secondary labels in cards where the main content (value or heading) is more important than the label. Always pair with a `heading-large` or larger nearby.
- Use `body-base` (400) as the default for all reading text. Switch to `body-base-heavy` (500) to emphasise key values inline.
- Use `body-small` for fine print, metadata, helper text. Use `body-xsmall` very sparingly — only where space is critically constrained.

**Letter spacing**
- **0** for all tokens except `heading-eyebrow`, which uses **0.2em** (2sp on Android).
- Never add custom letter-spacing on top of any other token.

**All-caps**
- `heading-eyebrow` is **always rendered in all-caps** (`text-transform: uppercase`). This is part of the token definition, not an optional style.
- No other token is ever all-caps.

**Line height**
- Never override the line height defined in a token. The size/line-height pairs are designed to maintain consistent vertical rhythm.

**Color**
- Default text color for all type tokens is `contentPrimary`.
- Use `contentSecondary` for supporting text (subtitles, captions).
- Use `contentTertiary` for eyebrow headers and de-emphasised labels — sparingly.
- Use `contentAccent` for brand-colored text only (never for body copy).

---

### 9.3 Body Tokens

Font: **Groww Sans** · Color: `contentPrimary`

| Token | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|-------|
| `body-xsmall` | 10px | 12px | 500 (Medium) | Smallest body text — use sparingly, space-constrained only |
| `body-small` | 12px | 18px | 400 (Regular) | Fine print, metadata, dense supporting info |
| `body-small-heavy` | 12px | 18px | 500 (Medium) | Captions, helper text, secondary emphasis at small size |
| `body-base` | 14px | 20px | 400 (Regular) | **Default** — use for all standard reading text |
| `body-base-heavy` | 14px | 20px | 500 (Medium) | Key values, important lines, inline emphasis |
| `body-large` | 16px | 24px | 400 (Regular) | Intro lines, key descriptions, slightly prominent body |
| `body-large-heavy` | 16px | 24px | 500 (Medium) | Emphasized large body text |
| `body-xlarge` | 18px | 28px | 400 (Regular) | Standout body text — use sparingly |
| `body-xlarge-heavy` | 18px | 28px | 500 (Medium) | Hero statements, key figures, strong emphasis |

---

### 9.4 Heading Tokens

Font: **Sohne 500 only** · Color: `contentPrimary` · Letter spacing: 0 (except eyebrow)

| Token | Size | Line Height | Letter Spacing | Usage |
|-------|------|-------------|----------------|-------|
| `heading-eyebrow` | 10px | 12px | **0.2em · always all-caps** | Small headers in tight spaces, cards. Use when content is more important than the label. |
| `heading-xxsmall` | 12px | 18px | 0 | — |
| `heading-xsmall` | 14px | 20px | 0 | Rarely used — when `heading-base` is too large or repeats often |
| `heading-small` | 16px | 24px | 0 | Rarely used — when `heading-base` is too large or repeats often |
| `heading-base` | 18px | 28px | 0 | **Default** — all section headers, sheet titles, app bar labels |
| `heading-large` | 20px | 32px | 0 | Large section headers, prominent titles within a screen |

---

### 9.5 Display Tokens

Font: **Sohne 500 only** · Color: `contentPrimary` · Letter spacing: 0

| Token | Size | Line Height | Usage |
|-------|------|-------------|-------|
| `display-small` | 24px | 32px | Prominent titles that need strong attention |
| `display-base` | 28px | 36px | **Default display** — use when a display token is needed |
| `display-large` | 32px | 40px | Large display value |
| `display-xlarge` | 40px | 48px | Hero statements, key financial figures — one per screen max |

---

### 9.6 Token → Code Reference

**Android (Compose / XML)**
```kotlin
// Example: heading-base
style = TextStyle(
    fontSize = 18.sp,
    lineHeight = 28.sp,
    fontFamily = FontFamily(Font(R.font.sohne)),
    fontWeight = FontWeight(500),
    color = Variables.contentContentPrimary,
)

// Example: body-base
style = TextStyle(
    fontSize = 14.sp,
    lineHeight = 20.sp,
    fontFamily = FontFamily(Font(R.font.groww_sans_variable)),
    fontWeight = FontWeight(400),
    color = Variables.contentContentPrimary,
)

// Example: heading-eyebrow (note: letterSpacing + all-caps)
style = TextStyle(
    fontSize = 10.sp,
    lineHeight = 12.sp,
    fontFamily = FontFamily(Font(R.font.sohne)),
    fontWeight = FontWeight(500),
    letterSpacing = 2.sp,
    color = Variables.contentContentPrimary,
)
// + apply TextDecoration / toUpperCase() in the composable
```

**Web (CSS)**
```css
/* heading-base */
font-family: 'Sohne', sans-serif;
font-size: 18px;
line-height: 28px;
font-weight: 500;
letter-spacing: 0;

/* body-base */
font-family: 'GrowwSans', sans-serif;
font-size: 14px;
line-height: 20px;
font-weight: 400;
letter-spacing: 0;

/* heading-eyebrow */
font-family: 'Sohne', sans-serif;
font-size: 10px;
line-height: 12px;
font-weight: 500;
letter-spacing: 0.2em;
text-transform: uppercase;
```

**iOS (Swift / UIKit)**
```swift
// heading-base
let headingBase = UIFont(name: "Sohne-Kraftig", size: 18)
// line height: 28px → via NSParagraphStyle.minimumLineHeight = 28

// body-base
let bodyBase = UIFont(name: "GrowwSans-Regular", size: 14)
```
