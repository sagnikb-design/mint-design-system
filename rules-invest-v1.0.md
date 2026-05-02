# Mint Design System — Usage Rules · Groww Invest

> **Theme:** Groww Invest
> **Version:** v1.0
> **Type:** Usage Guidelines
> **Note:** This file changes independently of token definitions (design-system.md). Token values live there; how and when to use them lives here.

---

## Colour Token Usage

### Three steps to applying the correct colour token

**Step 1 — Identify the type of element being styled**

Every element falls into one of three categories:
- **Background** — surfaces, fills, containers
- **Border** — outlines, dividers, strokes
- **Content** — text, icons, any foreground element

**Step 2 — Identify the correct token family**

Token names are prefixed by their element type, making the right family easy to find:

| Element type | Token prefix | Examples |
|-------------|-------------|---------|
| Background | `background...` | `backgroundPrimary`, `backgroundAccent` |
| Content | `content...` | `contentPrimary`, `contentAccent` |
| Border | `border...` | `borderNegative`, `borderAccent` |

**Step 3 — Pick the correct token based on the element's semantic role**

Identify the role the element plays, then pick the matching token:

| Role | Background tokens | Content tokens | Border tokens |
|------|------------------|---------------|---------------|
| **Accent** (brand) | `backgroundAccent`, `backgroundAccentSubtle` | `contentAccent` | `borderAccent` |
| **Positive** (success/gain) | `backgroundPositive`, `backgroundPositiveSubtle` | `contentPositive` | `borderPositive` |
| **Negative** (error/loss) | `backgroundNegative`, `backgroundNegativeSubtle` | `contentNegative` | `borderNegative` |
| **Warning** (caution) | `backgroundWarning`, `backgroundWarningSubtle` | `contentWarning` | `borderWarning` |
| **Disabled** | `backgroundDisabled` | `contentDisabled` | `borderDisabled` |
| **Neutral** (default) | `backgroundPrimary`, `backgroundSecondary`, `backgroundTertiary` | `contentPrimary`, `contentSecondary`, `contentTertiary` | `borderPrimary` |

### Key principle

Use discretion — the token name tells you both the element type AND the semantic intent. Never use a content token on a background, or a background token on a border. The prefix is the contract.

---

## Popular Colour Tokens — Groww Invest

### Background tokens

| Token | Use for |
|-------|---------|
| `backgroundPrimary` | Main app background — the base canvas |
| `backgroundSurfaceZ1` | Cards, sheets, bottom drawers — one elevation above primary |
| `backgroundSurfaceZ2` | Nested cards, modals, popovers — two elevations above primary |

### Content tokens

| Token | Use for |
|-------|---------|
| `contentPrimary` | Primary text — stock names, key values, headings |
| `contentSecondary` | Supporting text — labels, subtitles, captions |
| `contentTertiary` | De-emphasised text — eyebrow headers, metadata, timestamps |
| `contentAccent` | Brand-colored text — CTAs inline, links, highlighted values |
| `contentPositive` | Gains, returns in profit, success states — green |
| `contentNegative` | Losses, errors, destructive actions — red/orange |

### In-context examples (Groww Invest)

**Position row** (e.g. BUY card)
- Stock name → `contentPrimary`
- "Avg price", "Mkt price" labels → `contentSecondary`
- Positive return value → `contentPositive`
- Card background → `backgroundSurfaceZ1`

**Holdings row** (e.g. Zerodha Debt ETF)
- Fund name + chevron → `contentPrimary`
- Units / NAV values → `contentPrimary`
- Sell button background → `backgroundNegative`
- Buy button background → `backgroundAccent`

**Data row** (e.g. Stoploss form)
- "Stoploss (TSL)" label → `contentSecondary`
- Input value (150) → `contentPrimary`
- "Trail every +₹1.05" → `contentSecondary`
- "Est. loss -₹13,000" → `contentNegative`
- Loss icon → `contentNegative`

---

*More guidelines will be added here as the system evolves.*
