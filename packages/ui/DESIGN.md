# Trailhead: Architectural Park Wayfinding

One visual system for every park that runs this software, in any country: a community lot, a scenic area, or a national park. Trailhead draws from **Swiss Alpine and Japanese National Park signage, NPS Unigrid typography, and tactile gate permits**. A deployment sets itself up with **four build-time variables and the server's `PARK_TIME_ZONE`**. It never forks CSS or code.

- Tokens: [`src/tokens.css`](src/tokens.css) (`--np-*`). This file is the single source of truth.
- Live preview: [`preview.html`](preview.html). Open it in a browser and switch biome presets.
- Consumers: `apps/mobile/src/styles/index.css` maps the tokens onto Vant, and `apps/web/src/styles/index.css` maps them onto Element Plus and the admin console's `--cp-*` names.

## Principles

1. **Readable outdoors.** Visitors book on a phone at a trailhead in full sun, often one-handed with a weak signal. Body text is 15px with no thin weights. Tap targets are at least 48px. Every text pairing passes WCAG AA, and brand, signboard, and primary/secondary body ink pass AAA (tables below).
2. **Architectural park signage, not generic SaaS.** Visitors already recognize deep cedar, canyon, slate, or coastal enamel signboards with warm cream lettering and brass/mineral accents. The signboard grounds the page header, admin sidebar, and login screen, accented with subtle architectural hairlines and quiet topographic contour lines. Content surfaces sit on mineral stone paper with crisp 1px structural rules rather than heavy drop shadows.
3. **Each park changes one thing.** A park picks a biome preset, which swaps six biome tokens (`brand`, `brand-strong`, `brand-soft`, `sign`, `on-sign-muted`, `sign-accent`). Status colors, mineral stone neutrals, type, spacing, and motion are shared by every deployment, so gate staff and admins read every park the same way.
4. **Use system fonts only.** Google Fonts is blocked in mainland China, and a CJK, Thai or Arabic web font costs megabytes on a trailhead connection. The generic stack names no script-specific face. Both apps keep `<html lang>` in sync with the chosen language, and the browser uses it to pick the right Japanese, Korean, Thai, Cyrillic or Arabic fallback. Only `zh-CN` names its faces (PingFang SC → Hiragino Sans GB → Microsoft YaHei), so Chinese text never borrows Japanese glyph forms.
5. **Never show status by color alone.** Every status has a text label (`预约成功` / `已取消`), capacity bars pair numeric counts with color, and the pass header shows the label alongside the status band.
6. **Make the pass look like a tactile gate permit.** The success page is a crisp paper permit with a status band, the park name, a framed QR scanner zone with corner brackets, a notched tear line, and the license plate set in an outlined plate box. Gate staff verify it from a car window in two seconds.
7. **Deliberate, restrained motion.** Transitions animate explicit properties only (`background-color`, `border-color`, `transform`, `opacity`) using `--np-ease` and `--np-duration-fast`/`--np-duration`. Never write `transition: all`, and always honor `@media (prefers-reduced-motion: reduce)`.

## Tokens

### Brand (varies per park)

| Token | forest (default — Deep Cedar & Moss) | canyon | glacier | coast | Used for |
|---|---|---|---|---|---|
| `--np-brand` | `#23533a` | `#824426` | `#1c5373` | `#175e5a` | Primary buttons, active selection, links |
| `--np-brand-strong` | `#193e2b` | `#63331b` | `#133e57` | `#104744` | Hover and pressed states |
| `--np-brand-soft` | `#e6f0ea` | `#f5ebe4` | `#e4eff5` | `#e2f1ef` | Selected tiles, availability panel, table hover |
| `--np-sign` | `#14261c` | `#2c1b12` | `#112531` | `#0f2928` | Signboard header, admin sidebar, login screen |
| `--np-on-sign` | `#f5f0e2` | same | same | same | Primary cream lettering on the signboard |
| `--np-on-sign-muted` | `#b8c2b6` | `#cbbba8` | `#b3c4ce` | `#afc4c2` | Secondary text on the signboard |
| `--np-sign-accent` | `#d4b886` | `#e0b483` | `#9ecae1` | `#9fd0c7` | Architectural rule accents, active markers on signboards |
| `--np-on-brand` | `#ffffff` | same | same | same | Text on `--np-brand` / `--np-brand-strong` fills |

Which preset fits which park:
- **forest**: woodland and mountain parks such as Wuyishan, Giant Panda, Great Smoky Mountains or the Black Forest, and community green space.
- **canyon**: red-rock, desert, loess and grassland parks such as Grand Canyon or Uluru-Kaṯa Tjuṯa. Its sign brown is the classic park-sign brown.
- **glacier**: plateau, lake, glacier and wetland parks such as Sanjiangyuan, Jasper or Torres del Paine.
- **coast**: tropical, rainforest, island, fjord and coastal parks such as Hainan Tropical Rainforest, Komodo or Fiordland.

### Status (shared by every park)

| State | Foreground | Soft background | Contrast | Meaning |
|---|---|---|---|---|
| success | `#1f663e` | `#e4f2e9` | 6.0:1 | 预约成功, lots available |
| warning | `#8c5500` | `#fcf1db` | 5.5:1 | Caution, low capacity, form hints |
| danger | `#b42318` | `#fdebe9` | 5.7:1 | Lot full, errors, cancel action |
| neutral | `#545b55` | `#ecefe9` | 6.0:1 | 已取消, inactive |

### Ground, surface, lines and ink (mineral stone)

The neutrals are cool mineral stone rather than sterile mid-grey or heavy beige.

| Token | Value | On white | On paper | Role |
|---|---|---|---|---|
| `--np-paper` | `#f4f5f2` | n/a | n/a | Page ground |
| `--np-surface` | `#ffffff` | n/a | n/a | Cards, form panels, permit body |
| `--np-surface-subtle` | `#f8f9f6` | n/a | n/a | Table headers, utility keys, recessed insets |
| `--np-sunken` | `#e6e9e3` | n/a | n/a | Progress tracks, plate keyboard tray |
| `--np-line` | `#dde1d9` | n/a | n/a | 1px structural hairlines |
| `--np-line-strong` | `#c8cec3` | n/a | n/a | Emphasized borders, tactile key bevels |
| `--np-ink` | `#141915` | 17.8:1 (AAA) | 16.3:1 (AAA) | Primary text and plates |
| `--np-ink-2` | `#424943` | 9.3:1 (AAA) | 8.5:1 (AAA) | Secondary labels and metadata |
| `--np-ink-3` | `#5e665f` | 5.9:1 (AA) | 5.4:1 (AA) | Captions, muted helpers |

White on `--np-brand` measures forest **8.9:1**, canyon **7.5:1**, glacier **8.3:1**, and coast **7.5:1** (all AAA). Cream (`--np-on-sign`) on `--np-sign` is at least **13.5:1** in every preset, `--np-on-sign-muted` on `--np-sign` is at least **8.4:1**, and `--np-sign-accent` on `--np-sign` is at least **8.3:1**.

### Type, space, shape and motion

| Group | Tokens |
|---|---|
| Size | `--np-text-xs` 12, `-sm` 13, `-md` 15 (body), `-lg` 18, `-xl` 24 (titles), `-2xl` 36 (availability display count) |
| Space (4px grid) | `--np-space-1…6` = 4, 8, 12, 16, 24, 32 |
| Radius | `-sm` 4 (plate box), `-md` 8 (buttons, tiles, keys), `-lg` 14 (cards, permits) |
| Elevation & overlays | `--np-shadow`, `--np-shadow-raised`, `--np-on-sign-line`, `--np-on-sign-wash`, `--np-on-sign-active`, `--np-tap` 48px |
| Motion | `--np-ease: cubic-bezier(0.22, 1, 0.36, 1)`, `--np-duration-fast: 150ms`, `--np-duration: 210ms` |

Numbers that line up (counts, dates, phone numbers, plates) use `font-variant-numeric: tabular-nums`. Plates get `letter-spacing: 0.08em`.

## Set up a park

Set the variables at build time. They are all optional, and with none set the build is the mainland-China H5 that is already deployed.

```bash
# A park in New Zealand
VITE_REGION=intl \
VITE_SITE_NAME='Fiordland National Park' \
VITE_PARK_THEME=coast \
./scripts/build.sh

# A park in mainland China
VITE_SITE_NAME=武夷山国家公园 VITE_SITE_NAME_EN='Wuyishan National Park' VITE_PARK_THEME=forest ./scripts/build.sh
```

| Variable | Effect |
|---|---|
| `VITE_REGION` | Phone format only. `cn` (default): 11-digit mainland mobile. `intl`: a phone number with country code (E.164). Plate entry is not build-time: it follows each lot's **Country/Region**, set in the admin console (see below) |
| `VITE_SITE_NAME` | Site label on the H5 signboard, the admin login heading, and the browser tab titles |
| `VITE_SITE_NAME_EN` | Site name shown when the visitor picks English. Falls back to `VITE_SITE_NAME` |
| `VITE_PARK_THEME` | `forest` \| `canyon` \| `glacier` \| `coast`. Sets `<html data-park>` |
| `PARK_TIME_ZONE` (backend process) | The park's clock, an IANA zone id, for example `PARK_TIME_ZONE=Pacific/Auckland`. "Today" for booking checks and availability, audit timestamps and JSON dates all follow it. Unset, it defaults to `Asia/Shanghai` — neither the host zone nor the POSIX `TZ` is used. The H5 asks the server for the park's date, so the phone's clock never decides "today" |

The variables never change the API contract, the gate QR payload (`{车牌号,手机号,停车场,日期}`, whose keys stay Chinese because gate scanners parse them), or the mobile `/mobile/` + `/prod-api` layout.

**Adding a preset** means adding one `:root[data-park="…"]` block to `tokens.css` with six hex values (`brand`, `brand-strong`, `brand-soft`, `sign`, `on-sign-muted`, `sign-accent`). Keep white on `brand` at 4.5:1 or higher (7:1+ preferred) and cream, muted text, and accent on `sign` at 7:1 or higher. The preview page shows all ratios live.

## Worldwide

**Plates and phones.** The server accepts any country's plate: letters of any script plus digits, with single inner spaces, hyphens or middle dots, 2 to 16 characters. It accepts a mainland mobile or an E.164 number. That character class is also the field's XSS guard (ADR-005). How the H5 takes the plate depends on the lot the visitor picks. Every lot has a **Country/Region** (`Park.country`, an ISO 3166-1 alpha-2 code chosen in the admin console). Only a mainland-China lot (`CN`; Hong Kong, Macao and Taiwan are `HK`, `MO` and `TW`) shows the province plate keyboard and checks the strict mainland format. Every other lot, and the form before a lot is picked, takes the plate as free text in any script, upper-cases it and drops separators. That is why the lot picker sits above the plate field. Phone strictness is still the build-time `VITE_REGION`: in `intl` mode the H5 strips spaces and punctuation from the phone number before it validates and submits. The normalized phone is also the key that finds the visitor's latest booking, so this step matters. The same sample plates (UK, DE, US, BR, JP, KR, TH, RU, CN) are pinned in `ParkingDtosTest` and `packages/utils/src/validation.test.ts`.

**Languages.** The first visit follows the phone's language (`navigator.languages`) and falls back to English. A visitor's own choice is remembered. Both apps currently ship English and Simplified Chinese. To add a language:
1. Copy `locales/en.js` to `locales/<tag>.js` in each app and translate it, including `common.langShort` (H5 switcher) or `common.languageName` (admin dropdown).
2. Register it in that app's `locales/index.js`: `messages`, plus `vantLocales` (H5) or `elLocales` (admin).
3. For the H5, add the Vant file (for example `vant/es/locale/lang/ja-JP`) to `apps/mobile/deno.json` and `apps/mobile/vite.config.js`, next to the existing `en-US` entries.

**Server messages.** The backend answers in Chinese, and those strings are frozen with the API contract. Both apps translate them through `localizeServerMessage` in `packages/utils`, so a visitor using English never sees a Chinese error toast. Any locale other than `zh-CN` gets English. `server-messages.test.ts` scans the Java sources and fails when a new message has no translation.

**Text length.** English and most other languages run longer than Chinese. The H5 widens Vant's label column (`--van-field-label-width: 7.5em`) and toast, and stops Vant from breaking toasts in the middle of Latin words.

## Rules for components

- Style through `--np-*` tokens, or through the `--van-*` / `--el-*` / `--cp-*` aliases mapped from them. Never write a literal hex value in a view. The one exception is the fallback inside `var(--np-x, #…)` in `packages/ui` components, which keeps them usable without the token file.
- Don't use `color-mix()` in `tokens.css`, `PlateKeyboard.vue`, or the public H5, because older Android WebViews inside WeChat lack it. The admin console uses it to build Element Plus's tint ramp.
- Never use `transition: all`. Animate explicit properties with `--np-ease` and `--np-duration-fast` / `--np-duration`, and include `@media (prefers-reduced-motion: reduce)`.
- Destructive actions use plain danger buttons, never brand-primary ones.
- Keep one accent per screen. The four admin dashboard counters share the brand color because they are the same kind of number.

## Deliberately not done

- **Dark mode.** Neither UI library is wired for it yet, and the outdoor booking flow gains little from it. When you add it, redefine only the ground, ink and soft tokens under a `[data-theme="dark"]` block.
- **Right-to-left languages.** Arabic or Hebrew needs `dir="rtl"`, logical CSS properties in place of the remaining `left`/`right` rules, and an RTL-aware Vant setup. Do it together with the first RTL locale.
- **More translations.** Only English and Simplified Chinese ship. Machine-translating languages that no park has reviewed would put wrong rules in front of visitors.
- **Per-country plate rules.** Outside mainland China the H5 checks characters and length, not each country's exact format. Gate staff compare the plate with the car anyway.
- **Per-park notice text and paid bookings.** The booking rules are generic and say booking is free, which is true because this system takes no payment. A park with its own rules needs them moved into a park field.
