# AGY-Animations

A collection of pure-CSS UI animations and custom themes for **Google Antigravity** powered by the **Agy Powertools** addon. Zero runtime scripts — drop in a CSS file and it hot-reloads within ~4 seconds.

## Required Addon

- **[Agy Powertools](https://github.com/WhiteBr1ck/agy-powertools) (`agy-powertools`)** by [@WhiteBr1ck](https://github.com/WhiteBr1ck) — Antigravity plugin that provides persistent, hot-reloaded Custom CSS themes stored outside the plugin install folder so updates never overwrite your animations.
  - Install **Agy Powertools** inside Antigravity via the **Plugins Manager / Agent Marketplace**, then open **Powertools → Settings → General → Custom CSS**.

## Animations

### 1. Off to the Stars

![Off to the Stars preview](./off-to-the-stars/preview.svg)

A 4-state pixel rocket & alien companion animation that sits above your composer box (and automatically rides on top of queued messages):

- **Idle** — calm grounded rocket and green alien beside the composer rim.
- **Typing** — rocket lifts smoothly, then glides `+5px` right with a slow lateral RCS bank & counter-bank while the alien stays still watching.
- **Flying** — locked nose pivot with tiny organic hover, flickering ion plasma plume, slightly smaller alien hugging the booster, neon blue → violet → magenta glowing orb, fast non-uniform 2-layer shooting stars, and subtle whole-screen drifting particles behind menus (fading out cleanly before the left sidebar).
- **Landing** — asymmetric gravity drop with a brief throttle-cut float, firm planted settle (zero bounce), and compact rim-aligned dust clouds that fade slowly away in place.

*(Adapted from the original **Pixel Mascots** theme by [@FantasticSkyBaby](https://github.com/FantasticSkyBaby) in [Agy Powertools](https://github.com/WhiteBr1ck/agy-powertools) — see [Credits](#credits) below.)*

#### Credits

- **Original concept & pixel mascot sprites:** [@FantasticSkyBaby](https://github.com/FantasticSkyBaby) (built-in **Pixel Mascots** preset in [Agy Powertools](https://github.com/WhiteBr1ck/agy-powertools) by [@WhiteBr1ck](https://github.com/WhiteBr1ck), featuring Claude, Codex, and Gemini pixel mascots with idle bobbing and thinking bounce animations).
- **Modifications in _Off to the Stars_:**
  - Removed the left mascot (Claude) to focus on the Gemini rocket and Codex alien duo.
  - Added a 4-state animation lifecycle: **Idle → Typing (lift + slow RCS rightward adjustment) → Flying → Asymmetric gravity landing**.
  - Added a locked rocket nose pivot, flickering ion plasma plume, smaller booster-hugging alien wander, neon blue → violet → magenta glowing orb, 2-layer coprime shooting stars, subtle whole-screen drifting particles behind menus (fading out before the left sidebar), compact rim-aligned slow-fading landing dust, and automatic queued-message stack positioning.

#### Files
- [`off-to-the-stars/off-to-the-stars.css`](./off-to-the-stars/off-to-the-stars.css) — drop-in Agy Powertools theme CSS

#### How to Install (Agy Powertools)

1. Open **Antigravity → Powertools → Settings → General → Custom CSS**.
2. Create a new theme named **`Off to the Stars`** (or edit your active theme CSS file).
3. Copy the CSS below (or paste the contents of [`off-to-the-stars/off-to-the-stars.css`](./off-to-the-stars/off-to-the-stars.css)) and save — it hot-reloads automatically in ~4 seconds with no restart.

**Direct file paths** (preserved across plugin updates):
- **macOS / Linux:** `~/.gemini/antigravity/plugin_data/agy-powertools/themes/off-to-the-stars.css`
- **Windows:** `%USERPROFILE%\.gemini\antigravity\plugin_data\agy-powertools\themes\off-to-the-stars.css`

*(Respects `prefers-reduced-motion: reduce` automatically.)*

#### Copy CSS

<details>
<summary>Click to expand full CSS (click the copy icon in the top-right of the code block)</summary>

```css
/* ==========================================================================
   Off to the Stars — Antigravity composer pixel mascot animation
   - Idle: calm grounded rocket & alien beside the composer rim
   - Typing: straight lift -> slow expressive RCS slide right (alien stays static)
   - Flying: locked nose pivot, booster-hugging alien, neon blue-violet-magenta orb,
     non-uniform 2-layer shooting stars & subtle screen particles behind menus
   - Landing: asymmetric gravity drop, hydraulic settle & slow-fading compact dust
   Original "Pixel Mascots" theme & sprites by @FantasticSkyBaby (Agy Powertools).
   Modified for "Off to the Stars": removed left mascot, added 4-state lifecycle
   (idle/typing/flying/gravity-landing), orb, shooting stars, particles & dust.
   ========================================================================== */

/* Keep composer card above the sky backdrop and allow mascots/dust above top rim */
.surface-composer-card {
  position: relative !important;
  overflow: visible !important;
  z-index: 2;
}

/* --------------------------------------------------------------------------
   Softly faded starry sky backdrop behind the rocket & alien
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card) {
  position: relative;
}

div:has(> .surface-composer-card)::before {
  content: "";
  position: absolute;
  /* Box width 560px at right: -226px puts exact center (50%) dead-on the spaceship (right: 54px) */
  right: -240px;
  bottom: calc(100% - 116px);
  width: 560px;
  height: 340px;
  z-index: 1;
  pointer-events: none;
  /* Zero-opacity on ALL 4 edges (50% ± 46% = 4%..96% -> impossible to clip!) */
  -webkit-mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  background-repeat: no-repeat;
  background-image:
    /* Glowing orb using outline neon-blue -> violet -> magenta (idle) */
    radial-gradient(circle at 50% 62%, rgba(78, 104, 246, 0.28) 0%, rgba(130, 80, 244, 0.16) 24%, rgba(191, 66, 242, 0.08) 40%, transparent 58%),
    radial-gradient(1.8px 1.8px at 26% 34%, rgba(255, 255, 255, 0.58), transparent),
    radial-gradient(1.5px 1.5px at 38% 28%, rgba(186, 230, 253, 0.52), transparent),
    radial-gradient(1.8px 1.8px at 51% 38%, rgba(221, 214, 254, 0.48), transparent),
    radial-gradient(1.4px 1.4px at 64% 30%, rgba(255, 255, 255, 0.45), transparent),
    radial-gradient(1.6px 1.6px at 44% 52%, rgba(167, 243, 208, 0.36), transparent),
    radial-gradient(1.3px 1.3px at 22% 52%, rgba(251, 207, 232, 0.34), transparent),
    radial-gradient(1.4px 1.4px at 70% 48%, rgba(186, 230, 253, 0.4), transparent);
  opacity: 0.48;
  transition: opacity 0.6s ease, right 0.42s cubic-bezier(0.25, 0.85, 0.35, 1);
}

div:has(> .surface-composer-card > [data-testid="input-cancel-button"])::before,
div:has(> .surface-composer-card [data-testid="input-cancel-button"])::before {
  opacity: 0.98;
  background-image:
    /* Glowing orb using outline neon-blue -> violet -> magenta (flying, -20%) */
    radial-gradient(circle at 50% 52%, rgba(78, 104, 246, 0.29) 0%, rgba(130, 80, 244, 0.18) 26%, rgba(191, 66, 242, 0.1) 44%, transparent 64%),
    /* Layer A: 4 staggered hero streaks with distinct speeds & lengths */
    linear-gradient(to bottom, transparent, rgba(56, 189, 248, 0.22) 38%, rgba(224, 242, 254, 0.72) 82%, rgba(255, 255, 255, 0.96)),
    linear-gradient(to bottom, transparent, rgba(168, 85, 247, 0.2) 42%, rgba(221, 214, 254, 0.65) 84%, rgba(255, 255, 255, 0.92)),
    linear-gradient(to bottom, transparent, rgba(110, 231, 183, 0.18) 44%, rgba(209, 250, 229, 0.56) 84%, rgba(255, 255, 255, 0.85)),
    linear-gradient(to bottom, transparent, rgba(224, 242, 254, 0.34) 68%, rgba(255, 255, 255, 0.88));
  background-size:
    100% 100%,
    2.4px 58px,
    1.8px 34px,
    2px 46px,
    1.3px 22px;
  animation: op-sky-stars-a 0.67s linear infinite;
}

/* Layer B: independent coprime star layer so streaks overtake each other randomly */
div:has(> .surface-composer-card)::after {
  content: "";
  position: absolute;
  right: -240px;
  bottom: calc(100% - 116px);
  width: 560px;
  height: 340px;
  z-index: 1;
  pointer-events: none;
  -webkit-mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  background-repeat: no-repeat;
  opacity: 0;
  transition: opacity 0.55s ease, right 0.42s cubic-bezier(0.25, 0.85, 0.35, 1);
}

div:has(> .surface-composer-card > [data-testid="input-cancel-button"])::after,
div:has(> .surface-composer-card [data-testid="input-cancel-button"])::after {
  opacity: 0.92;
  background-image:
    linear-gradient(to bottom, transparent, rgba(125, 211, 252, 0.24) 36%, rgba(224, 242, 254, 0.68) 80%, rgba(255, 255, 255, 0.95)),
    linear-gradient(to bottom, transparent, rgba(244, 114, 182, 0.18) 40%, rgba(252, 231, 243, 0.58) 84%, rgba(255, 255, 255, 0.88)),
    linear-gradient(to bottom, transparent, rgba(196, 181, 253, 0.32) 68%, rgba(255, 255, 255, 0.82)),
    linear-gradient(to bottom, transparent, rgba(186, 230, 253, 0.28) 68%, rgba(255, 255, 255, 0.78)),
    linear-gradient(to bottom, transparent, rgba(255, 255, 255, 0.45) 75%, rgba(255, 255, 255, 0.9));
  background-size:
    2.2px 52px,
    1.7px 38px,
    1.5px 28px,
    1.2px 18px,
    1.4px 26px;
  animation: op-sky-stars-b 1.07s linear -0.31s infinite;
}

/* Each star travels a slightly different vertical span symmetrically around the ship (50%) */
@keyframes op-sky-stars-a {
  0% {
    background-position:
      0 0,
      44% -42%,
      58% -14%,
      32% -70%,
      72% -24%;
  }
  100% {
    background-position:
      0 0,
      44% 132%,
      58% 118%,
      32% 164%,
      72% 126%;
  }
}

@keyframes op-sky-stars-b {
  0% {
    background-position:
      64% -56%,
      76% -18%,
      26% -38%,
      52% -82%,
      38% -26%;
  }
  100% {
    background-position:
      64% 148%,
      76% 122%,
      26% 154%,
      52% 144%,
      38% 116%;
  }
}

/* --------------------------------------------------------------------------
   Whole-screen subtle drifting particles while the rocket is mid-air
   z-index: 10 keeps them behind menus/popovers; horizontal mask fades them
   cleanly out where the left sidebar/menu starts.
   -------------------------------------------------------------------------- */
body::after {
  content: "";
  position: fixed;
  top: -360px;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 10;
  pointer-events: none;
  opacity: 0;
  transition: opacity 1.1s ease;
  will-change: transform, opacity;
  /* Fade completely out over the left menu/sidebar area */
  -webkit-mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  background-repeat: repeat;
  background-size: 420px 360px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='420' height='360' viewBox='0 0 420 360'%3E%3Ccircle cx='38' cy='44' r='1.1' fill='%23E2E8F0' fill-opacity='0.22'/%3E%3Ccircle cx='124' cy='18' r='0.9' fill='%23BAE6FD' fill-opacity='0.2'/%3E%3Ccircle cx='212' cy='96' r='1.2' fill='%23FFFFFF' fill-opacity='0.18'/%3E%3Ccircle cx='318' cy='52' r='1' fill='%23DDD6FE' fill-opacity='0.2'/%3E%3Ccircle cx='388' cy='128' r='0.9' fill='%23A7F3D0' fill-opacity='0.16'/%3E%3Ccircle cx='72' cy='192' r='1' fill='%23FFFFFF' fill-opacity='0.16'/%3E%3Ccircle cx='168' cy='164' r='1.3' fill='%23BAE6FD' fill-opacity='0.16'/%3E%3Ccircle cx='264' cy='218' r='0.9' fill='%23E2E8F0' fill-opacity='0.2'/%3E%3Ccircle cx='356' cy='248' r='1.1' fill='%23FBCFE8' fill-opacity='0.14'/%3E%3Ccircle cx='96' cy='312' r='1' fill='%23DDD6FE' fill-opacity='0.18'/%3E%3Ccircle cx='242' cy='336' r='1.1' fill='%23FFFFFF' fill-opacity='0.18'/%3E%3Ccircle cx='402' cy='302' r='0.9' fill='%23BAE6FD' fill-opacity='0.16'/%3E%3Crect x='146' y='262' width='1' height='10' rx='0.5' fill='%23E0F2FE' fill-opacity='0.14'/%3E%3Crect x='338' y='138' width='1' height='12' rx='0.5' fill='%23DDD6FE' fill-opacity='0.12'/%3E%3Crect x='54' y='118' width='1' height='8' rx='0.5' fill='%23FFFFFF' fill-opacity='0.12'/%3E%3C/svg%3E");
}

body:has(.surface-composer-card [data-testid="input-cancel-button"])::after {
  opacity: 1;
  animation: op-global-particles 2.8s linear infinite;
}

@keyframes op-global-particles {
  from { transform: translate3d(0, 0, 0); }
  to   { transform: translate3d(0, 360px, 0); }
}

/* Ensure the topmost element (composer card OR top queued message) allows mascots above its rim */
.surface-composer-card,
div:has(> .surface-composer-card) > :first-child {
  position: relative !important;
  overflow: visible !important;
  z-index: 2;
}

/* --------------------------------------------------------------------------
   Shared sprite setup
   Attached to `div:has(> .surface-composer-card) > :first-child` so whenever
   messages are queued above the composer card, the rocket & alien automatically
   ride cleanly on top of the very top queued message!
   ::before = Rocket (Gemini) + Ion plume + Compact flat landing dust clouds
   ::after  = Alien (Codex ghost — shrinks & hugs booster on launch)
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card) > :first-child::before,
div:has(> .surface-composer-card) > :first-child::after {
  content: "";
  position: absolute;
  z-index: 8;
  pointer-events: none;
  image-rendering: pixelated;
  backface-visibility: hidden;
  will-change: translate, rotate, scale, filter;
  background-repeat: no-repeat;
  transition: right 0.42s cubic-bezier(0.25, 0.85, 0.35, 1);
}

div:has(> .surface-composer-card) > :first-child::before {
  right: -63px;
  bottom: calc(100% - 62px);
  width: 176px;
  height: 110px;
  transform-origin: center 52px;
  background-image:
    /* 1. Rocket (Gemini) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
    /* 2. Soft ion plasma plume */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22' shape-rendering='crispEdges'%3E%3Crect x='2' y='0' width='8' height='3' fill='%235CC6FC'/%3E%3Crect x='3' y='0' width='6' height='5' fill='%23FFFFFF'/%3E%3Crect x='1' y='2' width='2' height='4' fill='%23A855F7'/%3E%3Crect x='9' y='2' width='2' height='4' fill='%23A855F7'/%3E%3Crect x='3' y='5' width='6' height='5' fill='%2338BDF8'/%3E%3Crect x='4' y='4' width='4' height='6' fill='%23FDE047'/%3E%3Crect x='4' y='10' width='4' height='4' fill='%23F472B6' opacity='0.88'/%3E%3Crect x='5' y='8' width='2' height='7' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='4' fill='%23A855F7' opacity='0.72'/%3E%3Crect x='5' y='18' width='2' height='3' fill='%2338BDF8' opacity='0.4'/%3E%3C/svg%3E"),
    /* 3. Landing dust LEFT (hidden in idle) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10'%3E%3C/svg%3E"),
    /* 4. Landing dust RIGHT (hidden in idle) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10'%3E%3C/svg%3E");
  background-position:
    center 0px,
    center 52px,
    50px 35px,
    96px 35px;
  background-size:
    52px 56px,
    0px 0px,
    30px 15px,
    30px 15px;
  filter: drop-shadow(0 0 8px rgba(92, 198, 252, 0.28));
  /* On task done: F2 Gravity Drop & Hydraulic Settle from full-flight (-42px) + exact impact dust -> idle */
  animation:
    op-rocket-land-pos 1.15s linear 1 forwards,
    op-rocket-land-scale 1.15s linear 1 forwards,
    op-rocket-land-glow 1.15s ease-out 1 forwards,
    op-rocket-dust-fade 2.1s linear 1 forwards,
    op-rocket-idle-pos 3.4s ease-in-out 1.15s infinite,
    op-rocket-idle-rot 4.8s ease-in-out 1.15s infinite;
}

div:has(> .surface-composer-card) > :first-child::after {
  right: 55px;
  bottom: calc(100% - 4px);
  width: 31px;
  height: 32px;
  transform-origin: center bottom;
  background-position: center bottom;
  background-size: contain;
  background-image:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='5' y='1' width='6' height='1' fill='%23A7F3D0'/%3E%3Crect x='3' y='2' width='10' height='1' fill='%236EE7B7'/%3E%3Crect x='2' y='3' width='12' height='2' fill='%2334D399'/%3E%3Crect x='4' y='2' width='2' height='1' fill='%23ECFDF5'/%3E%3Crect x='3' y='3' width='1' height='1' fill='%23ECFDF5'/%3E%3Crect x='1' y='5' width='14' height='3' fill='%2334D399'/%3E%3Crect x='1' y='8' width='14' height='3' fill='%2310A37F'/%3E%3Crect x='1' y='11' width='14' height='2' fill='%23059669'/%3E%3Crect x='3' y='5' width='3' height='4' fill='%23FFFFFF'/%3E%3Crect x='4' y='6' width='2' height='2' fill='%230F172A'/%3E%3Crect x='9' y='5' width='3' height='4' fill='%23FFFFFF'/%3E%3Crect x='10' y='6' width='2' height='2' fill='%230F172A'/%3E%3Crect x='1' y='13' width='3' height='1' fill='%23047857'/%3E%3Crect x='6' y='13' width='4' height='1' fill='%23047857'/%3E%3Crect x='12' y='13' width='3' height='1' fill='%23047857'/%3E%3Crect x='1' y='14' width='2' height='1' fill='%23047857'/%3E%3Crect x='7' y='14' width='2' height='1' fill='%23047857'/%3E%3Crect x='13' y='14' width='2' height='1' fill='%23047857'/%3E%3C/svg%3E");
  filter: drop-shadow(0 0 6px rgba(52, 211, 153, 0.28));
  /* Smooth float-down from exact live flying spot on task end; 0px delta from typing! */
  translate: 0px 0px;
  scale: 1 1;
  rotate: 0deg;
  transition:
    right 0.42s cubic-bezier(0.25, 0.85, 0.35, 1),
    translate 1.05s cubic-bezier(0.22, 1, 0.36, 1),
    scale 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    rotate 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    filter 0.85s ease;
  /* F2 alien follow: watches a beat, then glides smoothly down on a clean curved arc */
  animation:
    op-alien-land-pos 1.2s linear 1 forwards,
    op-alien-land-scale 1.2s linear 1 forwards,
    op-alien-idle-pos 3.9s ease-in-out 1.2s infinite,
    op-alien-idle-rot 5.1s ease-in-out 1.2s infinite;
}

/* ==========================================================================
   LANDING ANIMATIONS — NO BOUNCE, COMPACT FLAT DUST FADING SLOWLY IN PLACE
   ========================================================================== */
/* F2: Gravity Drop & Hydraulic Settle starting from exact full-flight altitude (-42px)
   Hits rim at 56% of 1.15s = 644ms (exact moment dust pops at 31% of 2.1s = 651ms!) */
@keyframes op-rocket-land-pos {
  0% {
    translate: 0px -42px;
    animation-timing-function: ease-out;
  }
  /* Brief throttle-cut poise at full-flight height */
  18% {
    translate: 0px -43px;
    animation-timing-function: cubic-bezier(0.55, 0.04, 0.9, 0.45);
  }
  /* Gravity-accelerated drop straight onto rim */
  56% {
    translate: 0px 1.2px;
    animation-timing-function: cubic-bezier(0.22, 0.85, 0.36, 1);
  }
  /* Slow damped hydraulic settle (zero bounce) */
  80% {
    translate: 0px -0.4px;
    animation-timing-function: ease-out;
  }
  100% {
    translate: 0px 0px;
  }
}

@keyframes op-rocket-land-scale {
  0%   { scale: 0.945 1.065; rotate: 0deg; animation-timing-function: ease-out; }
  18%  { scale: 1 1; rotate: 1.2deg; animation-timing-function: cubic-bezier(0.55, 0.04, 0.9, 0.45); }
  56%  { scale: 1.1 0.9; rotate: -0.4deg; animation-timing-function: cubic-bezier(0.22, 0.85, 0.36, 1); }
  80%  { scale: 0.99 1.01; rotate: 0.15deg; animation-timing-function: ease-out; }
  100% { scale: 1 1; rotate: 0deg; }
}

@keyframes op-rocket-land-glow {
  0%   { filter: drop-shadow(0 12px 14px rgba(56, 189, 248, 0.58)); }
  20%  { filter: drop-shadow(0 4px 8px rgba(92, 198, 252, 0.38)); }
  56%  { filter: drop-shadow(0 4px 14px rgba(226, 232, 240, 0.5)); }
  100% { filter: drop-shadow(0 0 8px rgba(92, 198, 252, 0.28)); }
}

/* Clouds stay locked on the exact same vertical line (y: 35px), compact (30px wide),
   drift gently OUTWARD only, and fade slowly via SVG opacity — never sucked back in! */
@keyframes op-rocket-dust-fade {
  0% {
    background-position: center 0px, center 52px, 52px 35px, 94px 35px;
    background-size:     52px 56px,  22px 24px,  30px 15px, 30px 15px;
    background-image:
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22' shape-rendering='crispEdges'%3E%3Crect x='2' y='0' width='8' height='3' fill='%23FDE047'/%3E%3Crect x='3' y='0' width='6' height='5' fill='%23FFFFFF'/%3E%3Crect x='1' y='2' width='2' height='4' fill='%23FB923C'/%3E%3Crect x='9' y='2' width='2' height='4' fill='%23FB923C'/%3E%3Crect x='3' y='5' width='6' height='5' fill='%2338BDF8'/%3E%3Crect x='4' y='4' width='4' height='6' fill='%23FDE047'/%3E%3Crect x='4' y='10' width='4' height='4' fill='%23F472B6' opacity='0.88'/%3E%3Crect x='5' y='8' width='2' height='7' fill='%23FFFFFF'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10'%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10'%3E%3C/svg%3E");
  }
  /* Keep dust completely hidden until exact ship impact (56% of 1.15s = 644ms -> 30.6% of 2.1s) */
  30% {
    background-position: center 0px, center 52px, 52px 35px, 94px 35px;
    background-size:     52px 56px,  18px 18px,  30px 15px, 30px 15px;
    background-image:
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22' shape-rendering='crispEdges'%3E%3Crect x='2' y='0' width='8' height='3' fill='%23FDE047'/%3E%3Crect x='3' y='0' width='6' height='5' fill='%23FFFFFF'/%3E%3Crect x='1' y='2' width='2' height='4' fill='%23FB923C'/%3E%3Crect x='9' y='2' width='2' height='4' fill='%23FB923C'/%3E%3Crect x='3' y='5' width='6' height='5' fill='%2338BDF8'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10'%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10'%3E%3C/svg%3E");
  }
  /* Exact impact frame: clouds pop compact & crisp right on rim y: 35px */
  32% {
    background-position: center 0px, center 52px, 50px 35px, 96px 35px;
    background-size:     52px 56px,  14px 12px,  30px 15px, 30px 15px;
    background-image:
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22' shape-rendering='crispEdges'%3E%3Crect x='2' y='0' width='8' height='3' fill='%23FDE047'/%3E%3Crect x='3' y='0' width='6' height='5' fill='%23FFFFFF'/%3E%3Crect x='1' y='2' width='2' height='4' fill='%23FB923C'/%3E%3Crect x='9' y='2' width='2' height='4' fill='%23FB923C'/%3E%3Crect x='3' y='5' width='6' height='5' fill='%2338BDF8'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.9'%3E%3Crect x='8' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='4' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='10' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='1' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='6' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.9'%3E%3Crect x='5' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='8' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='1' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='12' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='3' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E");
  }
  /* Gentle outward drift on same flat line, opacity 0.7 */
  44% {
    background-position: center 0px, center 52px, 40px 35px, 106px 35px;
    background-size:     52px 56px,  0px 0px,    30px 15px, 30px 15px;
    background-image:
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22'%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.7'%3E%3Crect x='8' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='4' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='10' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='1' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='6' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.7'%3E%3Crect x='5' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='8' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='1' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='12' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='3' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E");
  }
  /* Slow fade in place, opacity 0.45 */
  64% {
    background-position: center 0px, center 52px, 34px 35px, 112px 35px;
    background-size:     52px 56px,  0px 0px,    30px 15px, 30px 15px;
    background-image:
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22'%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.45'%3E%3Crect x='8' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='4' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='10' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='1' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='6' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.45'%3E%3Crect x='5' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='8' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='1' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='12' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='3' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E");
  }
  /* Thin wisps dissolving gently, opacity 0.2 */
  84% {
    background-position: center 0px, center 52px, 31px 35px, 115px 35px;
    background-size:     52px 56px,  0px 0px,    30px 15px, 30px 15px;
    background-image:
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22'%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.2'%3E%3Crect x='8' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='4' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='10' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='1' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='6' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.2'%3E%3Crect x='5' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='8' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='1' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='12' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='3' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E");
  }
  /* Completely gone in place (zero sucking back into rocket!) */
  100% {
    background-position: center 0px, center 52px, 30px 35px, 116px 35px;
    background-size:     52px 56px,  0px 0px,    30px 15px, 30px 15px;
    background-image:
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22'%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10'%3E%3C/svg%3E"),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10'%3E%3C/svg%3E");
  }
}

/* F2 alien landing: watches a beat, then follows smoothly on a clean curved arc */
@keyframes op-alien-land-pos {
  0%   { translate: 13px -23px; rotate: -1.5deg; animation-timing-function: ease-out; }
  24%  { translate: 11px -22px; rotate: 2deg; animation-timing-function: cubic-bezier(0.32, 0.04, 0.25, 1); }
  72%  { translate: 1px 0.8px;  rotate: -4deg; animation-timing-function: cubic-bezier(0.22, 1, 0.36, 1); }
  100% { translate: 0px 0px;    rotate: 0deg; }
}

@keyframes op-alien-land-scale {
  0%   { scale: 0.84 0.88; animation-timing-function: ease-out; }
  24%  { scale: 0.86 0.9;  animation-timing-function: cubic-bezier(0.32, 0.04, 0.25, 1); }
  72%  { scale: 1.04 0.96; animation-timing-function: cubic-bezier(0.22, 1, 0.36, 1); }
  100% { scale: 1 1; }
}

/* ==========================================================================
   CALM IDLE (waiting peacefully for the next takeoff)
   ========================================================================== */
@keyframes op-rocket-idle-pos {
  0%, 100% { translate: 0px 0px; }
  50%      { translate: 0px -2.6px; }
}
@keyframes op-rocket-idle-rot {
  0%, 100% { rotate: 0deg; }
  50%      { rotate: 0.35deg; }
}
@keyframes op-alien-idle-pos {
  0%, 100% { translate: 0px 0px; }
  45%      { translate: -0.8px -2.8px; }
  75%      { translate: 0.6px -1.2px; }
}
@keyframes op-alien-idle-rot {
  0%, 100% { rotate: 0deg; }
  30%      { rotate: 1.4deg; }
  70%      { rotate: -1.6deg; }
}

/* ==========================================================================
   ACTIVE / THINKING — 6A Soft Ion Drift
   - Rocket top nose pivot locked rock-solid (transform-origin: center 4px)
   - Tiny L/R movement & whisper-subtle gimbal tilt (±0.5deg max)
   - Alien shrinks to ~68% and hovers tightly near the booster with random wander
   ========================================================================== */
@keyframes op-rocket-launch {
  0%   { translate: 0px 0px; scale: 1 1; animation-timing-function: cubic-bezier(0.45, 0.05, 0.55, 0.95); }
  18%  { translate: 0px 2px; scale: 1.08 0.9; animation-timing-function: cubic-bezier(0.14, 0.95, 0.28, 1); }
  68%  { translate: 0.4px -49px; scale: 0.92 1.1; animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1); }
  100% { translate: 0px -42px; scale: 0.94 1.07; }
}

@keyframes op-rocket-drift-pos {
  0%   { translate: 0px -42px; }
  14%  { translate: -1.2px -43.5px; }
  29%  { translate: 0.9px -41.5px; }
  44%  { translate: 1.4px -44px; }
  61%  { translate: -0.8px -42px; }
  76%  { translate: -1.4px -43.8px; }
  90%  { translate: 0.8px -42.4px; }
  100% { translate: 0px -42px; }
}

@keyframes op-rocket-drift-rot {
  0%   { rotate: 0deg; }
  25%  { rotate: -0.45deg; }
  52%  { rotate: 0.35deg; }
  78%  { rotate: 0.5deg; }
  100% { rotate: 0deg; }
}

@keyframes op-rocket-drift-scale {
  0%, 100% { scale: 0.945 1.065; }
  45%      { scale: 0.935 1.08; }
  78%      { scale: 0.955 1.055; }
}

@keyframes op-rocket-glow {
  0%, 100% { filter: drop-shadow(0 12px 14px rgba(56, 189, 248, 0.58)); }
  35%      { filter: drop-shadow(0 15px 18px rgba(167, 139, 250, 0.62)) brightness(1.05); }
  70%      { filter: drop-shadow(0 14px 16px rgba(244, 114, 182, 0.5)) brightness(1.03); }
}

@keyframes op-rocket-flame {
  0%, 100% {
    background-position: center 0px, center 52px, 50px 35px, 96px 35px;
    background-size:     52px 56px,  23px 31px,  0px 0px,   0px 0px;
  }
  50% {
    background-position: center 0px, center 53px, 50px 35px, 96px 35px;
    background-size:     52px 56px,  19px 25px,  0px 0px,   0px 0px;
  }
}

/* Smooth slipstream suction launch: gently tugged inward toward the rocket's wake,
   swept upward by thrust power, then softly cushioned beside the booster */
@keyframes op-alien-launch {
  0% {
    translate: 0px 0px; scale: 1 1; rotate: 0deg;
    animation-timing-function: cubic-bezier(0.42, 0, 0.85, 0.4);
  }
  22% {
    translate: 6px 1.4px; scale: 0.94 0.92; rotate: 5deg;
    animation-timing-function: cubic-bezier(0.32, 0.04, 0.25, 1);
  }
  65% {
    translate: 15px -26px; scale: 0.81 0.9; rotate: 3.2deg;
    animation-timing-function: cubic-bezier(0.22, 1, 0.36, 1);
  }
  100% {
    translate: 13px -23px; scale: 0.84 0.88; rotate: -1.5deg;
  }
}

@keyframes op-alien-wander-pos {
  0%   { translate: 13px -23px; animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1); }
  14%  { translate: 8px -25.5px; animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1); }
  29%  { translate: 18px -21px;  animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1); }
  45%  { translate: 9px -27px;   animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1); }
  61%  { translate: 19px -22.5px;animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1); }
  77%  { translate: 10px -20px;  animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1); }
  90%  { translate: 16px -25px;  animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1); }
  100% { translate: 13px -23px; }
}

@keyframes op-alien-wander-rot {
  0%   { rotate: -1.5deg; }
  20%  { rotate: -5deg; }
  42%  { rotate: 3.5deg; }
  64%  { rotate: -3deg; }
  82%  { rotate: 4.5deg; }
  100% { rotate: -1.5deg; }
}

@keyframes op-alien-wander-scale {
  0%, 100% { scale: 0.84 0.88; }
  36%      { scale: 0.81 0.86; }
  70%      { scale: 0.87 0.9; }
}

@keyframes op-alien-glow {
  0%, 100% { filter: drop-shadow(0 8px 10px rgba(52, 211, 153, 0.62)); }
  50%      { filter: drop-shadow(0 11px 14px rgba(110, 231, 183, 0.76)) brightness(1.08); }
}

/* ==========================================================================
   TYPING / GETTING READY STATE — silky S-curve glide, zero jump or crouch snap
   ========================================================================== */
@keyframes op-rocket-ready-lift {
  0% {
    translate: 0px 0px; scale: 1 1; rotate: 0deg;
    animation-timing-function: cubic-bezier(0.25, 0.85, 0.35, 1);
  }
  /* Beat 1: lifts cleanly up first */
  22% {
    translate: 0px -19.5px; scale: 0.985 1.015; rotate: 0deg;
    animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1);
  }
  /* Beat 2: starts correcting right slightly earlier with bank & counter-bank */
  42% {
    translate: 0px -21px; scale: 1.01 0.99; rotate: 1.6deg;
    animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1);
  }
  64% {
    translate: 0px -18.6px; scale: 0.99 1.012; rotate: -0.9deg;
    animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1);
  }
  82% {
    translate: 0px -20.2px; scale: 0.995 1.005; rotate: 0.45deg;
    animation-timing-function: ease-out;
  }
  100% {
    translate: 0px -19.5px; scale: 0.985 1.015; rotate: 0deg;
  }
}
@keyframes op-rocket-ready-pos {
  0%, 100% { translate: 0px -19.5px; }
  50%      { translate: 0px -23px; }
}
@keyframes op-rocket-ready-rot {
  0%, 100% { rotate: 0deg; }
  35%      { rotate: -0.35deg; }
  75%      { rotate: 0.35deg; }
}
@keyframes op-rocket-ready-flame-in {
  0% {
    background-position: center 0px, center 52px, 50px 35px, 96px 35px;
    background-size:     52px 56px,  0px 0px,    0px 0px,   0px 0px;
  }
  100% {
    background-position: center 0px, center 52px, 50px 35px, 96px 35px;
    background-size:     52px 56px,  13px 12px,  0px 0px,   0px 0px;
  }
}
@keyframes op-rocket-ready-flame {
  0%, 100% {
    background-position: center 0px, center 52px, 50px 35px, 96px 35px;
    background-size:     52px 56px,  13px 12px,  0px 0px,   0px 0px;
  }
  50% {
    background-position: center 0px, center 53px, 50px 35px, 96px 35px;
    background-size:     52px 56px,  15px 16px,  0px 0px,   0px 0px;
  }
}
@keyframes op-rocket-ready-glow-in {
  0%   { filter: drop-shadow(0 0 8px rgba(92, 198, 252, 0.28)); }
  100% { filter: drop-shadow(0 6px 10px rgba(78, 104, 246, 0.55)); }
}
@keyframes op-rocket-ready-glow {
  0%, 100% { filter: drop-shadow(0 6px 10px rgba(78, 104, 246, 0.55)); }
  50%      { filter: drop-shadow(0 8px 14px rgba(130, 80, 244, 0.65)) brightness(1.04); }
}
@keyframes op-alien-ready-lift {
  0%   { translate: 0px 0px; scale: 1 1; rotate: 0deg; }
  100% { translate: 1px -17.5px; scale: 0.97 1.03; rotate: -1.5deg; }
}
@keyframes op-alien-ready-pos {
  0%, 100% { translate: 1px -17.5px; rotate: -1.5deg; }
  50%      { translate: 2px -20.5px; rotate: 2deg; }
}
@keyframes op-alien-ready-glow-in {
  0%   { filter: drop-shadow(0 0 6px rgba(52, 211, 153, 0.28)); }
  100% { filter: drop-shadow(0 4px 8px rgba(52, 211, 153, 0.45)); }
}
@keyframes op-alien-ready-glow {
  0%, 100% { filter: drop-shadow(0 4px 8px rgba(52, 211, 153, 0.45)); }
  50%      { filter: drop-shadow(0 6px 11px rgba(110, 231, 183, 0.58)) brightness(1.04); }
}

/* Beat 2: shortly after lifting straight up, smoothly correct +5px right mid-air! */
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has(textarea[placeholder]:not(:placeholder-shown))::before,
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has(button[aria-label*="send" i]:not(:disabled))::before,
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has([data-testid*="send" i]:not(:disabled))::before {
  right: -246px;
  opacity: 0.72;
  transition: opacity 0.55s ease, right 0.95s cubic-bezier(0.37, 0, 0.63, 1) 0.18s;
}

div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has(textarea[placeholder]:not(:placeholder-shown))::after,
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has(button[aria-label*="send" i]:not(:disabled))::after,
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has([data-testid*="send" i]:not(:disabled))::after {
  right: -246px;
  transition: opacity 0.5s ease, right 0.95s cubic-bezier(0.37, 0, 0.63, 1) 0.18s;
}

div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has(textarea[placeholder]:not(:placeholder-shown)) > :first-child::before,
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has(button[aria-label*="send" i]:not(:disabled)) > :first-child::before,
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has([data-testid*="send" i]:not(:disabled)) > :first-child::before {
  right: -69px;
  transition: right 0.95s cubic-bezier(0.37, 0, 0.63, 1) 0.18s;
  transform-origin: center 4px;
  animation:
    op-rocket-ready-lift 1.35s linear 1 forwards,
    op-rocket-ready-flame-in 0.32s ease-out 1 forwards,
    op-rocket-ready-glow-in 0.46s ease-out 1 forwards,
    op-rocket-ready-pos 1.9s ease-in-out 1.35s infinite,
    op-rocket-ready-rot 2.8s ease-in-out 1.35s infinite,
    op-rocket-ready-flame 0.34s ease-in-out 0.32s infinite,
    op-rocket-ready-glow 2.2s ease-in-out 0.46s infinite;
}

/* Alien stays completely static on its idle spot while typing */
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has(textarea[placeholder]:not(:placeholder-shown)) > :first-child::after,
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has(button[aria-label*="send" i]:not(:disabled)) > :first-child::after,
div:has(> .surface-composer-card):not(:has([data-testid="input-cancel-button"])):has([data-testid*="send" i]:not(:disabled)) > :first-child::after {
  right: 55px;
  translate: 0px 0px;
  rotate: 0deg;
  animation: none;
}

/* Keep the same right anchor while flying (-1px nudge) so takeoff launches straight up */
div:has(> .surface-composer-card [data-testid="input-cancel-button"])::before,
div:has(> .surface-composer-card [data-testid="input-cancel-button"])::after {
  right: -246px;
}

div:has(> .surface-composer-card [data-testid="input-cancel-button"]) > :first-child::before {
  right: -69px;
  transform-origin: center 4px;
  animation:
    op-rocket-launch 0.48s linear 1 forwards,
    op-rocket-drift-pos 4.7s ease-in-out 0.48s infinite,
    op-rocket-drift-rot 3.13s ease-in-out 0.48s infinite,
    op-rocket-drift-scale 1.27s ease-in-out 0.48s infinite,
    op-rocket-flame 0.22s linear infinite,
    op-rocket-glow 1.9s ease-in-out infinite;
}

div:has(> .surface-composer-card [data-testid="input-cancel-button"]) > :first-child::after {
  right: 50px;
  animation:
    op-alien-launch 0.95s linear 0.12s 1 forwards,
    op-alien-wander-pos 5.3s ease-in-out 1.07s infinite,
    op-alien-wander-rot 3.17s ease-in-out 1.07s infinite,
    op-alien-wander-scale 1.73s ease-in-out 1.07s infinite,
    op-alien-glow 2.1s ease-in-out infinite;
}

@media (prefers-reduced-motion: reduce) {
  body::after,
  div:has(> .surface-composer-card)::before,
  div:has(> .surface-composer-card)::after,
  div:has(> .surface-composer-card) > :first-child::before,
  div:has(> .surface-composer-card) > :first-child::after,
  div:has(> .surface-composer-card [data-testid="input-cancel-button"]) > :first-child::before,
  div:has(> .surface-composer-card [data-testid="input-cancel-button"]) > :first-child::after {
    animation: none;
    will-change: auto;
  }
}
```

</details>
