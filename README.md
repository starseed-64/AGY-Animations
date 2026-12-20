# AGY-Animations

A collection of pure-CSS UI animations and custom themes for **Google Antigravity** powered by the **AGY Powertools** addon. Zero runtime scripts — drop in a CSS file and it hot-reloads within ~4 seconds.

## Required Addon

- **[AGY Powertools](https://github.com/WhiteBr1ck/agy-powertools) (`agy-powertools`)** by [@WhiteBr1ck](https://github.com/WhiteBr1ck) — Antigravity plugin that provides persistent, hot-reloaded Custom CSS themes stored outside the plugin install folder so updates never overwrite your animations.
  - Install **AGY Powertools** inside Antigravity via the **Plugins Manager / Agent Marketplace**, then open **Powertools → Settings → General → Custom CSS**.

## Animations

- [1. Off to the Stars](#1-off-to-the-stars)
- [2. Abyssal Dive](#2-abyssal-dive)
- [3. Lantern Spirits](#3-lantern-spirits)
- [4. Spellcaster](#4-spellcaster)
- [5. Cyber Drone](#5-cyber-drone)

<br>

### 1. Off to the Stars

![Off to the Stars preview](./off-to-the-stars/preview.gif)

A 4-state pixel rocket & alien companion animation that sits above your composer box (and automatically rides on top of queued messages):

- **Idle** — calm grounded rocket and green alien beside the composer rim.
- **Typing** — rocket lifts smoothly, then glides `+5px` right with a slow lateral RCS bank & counter-bank while the alien stays still watching.
- **Flying** — locked nose pivot with tiny organic hover, flickering ion plasma plume, slightly smaller alien hugging the booster, neon blue → violet → magenta glowing orb, fast non-uniform 2-layer shooting stars, and subtle whole-screen drifting particles behind menus (fading out cleanly before the left sidebar).
- **Landing** — asymmetric gravity drop with a brief throttle-cut float, firm planted settle (zero bounce), and compact rim-aligned dust clouds that fade slowly away in place.

*(Adapted from the original **Pixel Mascots** theme by [@FantasticSkyBaby](https://github.com/FantasticSkyBaby) in [AGY Powertools](https://github.com/WhiteBr1ck/agy-powertools) — see [Credits](#credits) below.)*

#### Credits

- **Original concept & pixel mascot sprites:** [@FantasticSkyBaby](https://github.com/FantasticSkyBaby) (built-in **Pixel Mascots** preset in [AGY Powertools](https://github.com/WhiteBr1ck/agy-powertools) by [@WhiteBr1ck](https://github.com/WhiteBr1ck)).
- **Modifications in _Off to the Stars_:**
  - Removed the left mascot (Claude) to focus on the Gemini rocket and Codex alien duo.
  - Added a 4-state animation lifecycle: **Idle → Typing (lift + slow RCS rightward adjustment) → Flying → Asymmetric gravity landing**.
  - Added a locked rocket nose pivot, flickering ion plasma plume, smaller booster-hugging alien wander, neon blue → violet → magenta glowing orb, 2-layer coprime shooting stars, subtle whole-screen drifting particles behind menus (fading out before the left sidebar), compact rim-aligned slow-fading landing dust, and automatic queued-message stack positioning.

#### Files
- [`off-to-the-stars/off-to-the-stars.css`](./off-to-the-stars/off-to-the-stars.css) — drop-in AGY Powertools theme CSS

#### How to Install (AGY Powertools)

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

   States:
   - Idle:    grounded rocket & alien beside the composer rim
   - Typing:  rocket lifts and drifts right; alien stays put (glides back down on clear)
   - Flying:  rocket hovers with shooting stars, glow & particles
   - Landing: smooth gravity drop with fading dust (only after flying)

   Credits:
   - Original "Pixel Mascots" theme & sprites: @FantasticSkyBaby
   - Requires AGY Powertools: @WhiteBr1ck (https://github.com/WhiteBr1ck/agy-powertools)
   - "Off to the Stars" modifications: @starseed-64
     (https://github.com/starseed-64/AGY-Animations)
   ========================================================================== */

/* Registered flag so Idle knows whether it came from Flying (1 -> 0) or Typing (0 -> 0) */
@property --op-flight {
  syntax: "<number>";
  inherits: true;
  initial-value: 0;
}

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
  --op-flight: 0;
  transition: --op-flight 2.1s linear;
}

div:has(> .surface-composer-card)::before {
  content: "";
  position: absolute;
  /* Box width 560px at right: -226px puts exact center (50%) dead-on the spaceship (right: 54px) */
  right: -240px;
  bottom: calc(100% - 111px);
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
  transition: opacity 0.7s ease 0.2s;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::before {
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
  bottom: calc(100% - 111px);
  width: 560px;
  height: 340px;
  z-index: 1;
  pointer-events: none;
  -webkit-mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  background-repeat: no-repeat;
  opacity: 0;
  transition: opacity 0.7s ease 0.2s;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::after {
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

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::after {
  opacity: 1;
  animation: op-global-particles 2.8s linear infinite;
}

/* Subtle Deep-Space Drift (Saturn + flashing moving star + sparse dust) in lower-right next to composer, Flying only */
body::before {
  content: "";
  position: fixed;
  right: 10px;
  bottom: 0;
  width: 340px;
  height: 260px;
  z-index: 9;
  pointer-events: none;
  image-rendering: pixelated;
  opacity: 0;
  transition: opacity 0.7s ease-out;
  animation: op-planet-drift 22s linear infinite paused;
  -webkit-mask-image:
    linear-gradient(to left, #000 0%, #000 54%, rgba(0, 0, 0, 0.35) 80%, transparent 100%),
    linear-gradient(to top, #000 0%, #000 68%, transparent 100%);
  -webkit-mask-composite: source-in;
  mask-image:
    linear-gradient(to left, #000 0%, #000 54%, rgba(0, 0, 0, 0.35) 80%, transparent 100%),
    linear-gradient(to top, #000 0%, #000 68%, transparent 100%);
  mask-composite: intersect;
  background-image:
    /* 1. Distant violet/cyan ringed Saturn */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 12' shape-rendering='crispEdges'%3E%3Crect x='1' y='7' width='4' height='1' fill='%237DD3FC' opacity='0.78'/%3E%3Crect x='13' y='4' width='4' height='1' fill='%237DD3FC' opacity='0.78'/%3E%3Crect x='6' y='2' width='6' height='8' fill='%239B72CB'/%3E%3Crect x='5' y='3' width='8' height='6' fill='%237C5CBF'/%3E%3Crect x='6' y='3' width='5' height='2' fill='%23C084FC'/%3E%3Crect x='5' y='6' width='8' height='1' fill='%23F472B6' opacity='0.6'/%3E%3Crect x='2' y='6' width='14' height='1' fill='%23BAE6FD' opacity='0.82'/%3E%3Crect x='4' y='5' width='4' height='1' fill='%23E0F2FE' opacity='0.65'/%3E%3C/svg%3E"),
    /* 2. Moving pixel star burst (glides, flashes bright, disappears) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 11 11' shape-rendering='crispEdges'%3E%3Crect x='5' y='1' width='1' height='9' fill='%23E0F2FE' opacity='0.85'/%3E%3Crect x='1' y='5' width='9' height='1' fill='%23E0F2FE' opacity='0.85'/%3E%3Crect x='4' y='4' width='3' height='3' fill='%23BAE6FD' opacity='0.9'/%3E%3Crect x='5' y='5' width='1' height='1' fill='%23FFFFFF'/%3E%3Crect x='3' y='3' width='1' height='1' fill='%23DDD6FE' opacity='0.65'/%3E%3Crect x='7' y='3' width='1' height='1' fill='%23DDD6FE' opacity='0.65'/%3E%3Crect x='3' y='7' width='1' height='1' fill='%23DDD6FE' opacity='0.65'/%3E%3Crect x='7' y='7' width='1' height='1' fill='%23DDD6FE' opacity='0.65'/%3E%3C/svg%3E"),
    /* 3. Seamless repeating star-dot tile falling continuously downward */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='340' height='260' viewBox='0 0 340 260'%3E%3Ccircle cx='160' cy='42' r='0.8' fill='%23E0F2FE' fill-opacity='0.52'/%3E%3Ccircle cx='212' cy='96' r='0.95' fill='%23DDD6FE' fill-opacity='0.54'/%3E%3Ccircle cx='262' cy='32' r='0.75' fill='%23BAE6FD' fill-opacity='0.5'/%3E%3Ccircle cx='316' cy='78' r='0.9' fill='%23FFFFFF' fill-opacity='0.48'/%3E%3Ccircle cx='186' cy='158' r='0.8' fill='%23FBCFE8' fill-opacity='0.44'/%3E%3Ccircle cx='244' cy='188' r='0.95' fill='%23A7F3D0' fill-opacity='0.48'/%3E%3Ccircle cx='294' cy='144' r='0.75' fill='%23FDE68A' fill-opacity='0.42'/%3E%3Ccircle cx='324' cy='218' r='0.9' fill='%23FFFFFF' fill-opacity='0.48'/%3E%3Ccircle cx='216' cy='238' r='0.75' fill='%23E0F2FE' fill-opacity='0.45'/%3E%3Ccircle cx='278' cy='232' r='0.85' fill='%23DDD6FE' fill-opacity='0.44'/%3E%3C/svg%3E");
  background-repeat: no-repeat, no-repeat, repeat-y;
  background-size:
    0px 0px,
    0px 0px,
    340px 260px;
  background-position:
    115% 62%,
    110% 80%,
    0px 0px;
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::before {
  opacity: 0.51;
  animation-play-state: running;
}

/* Irregular sporadic cycle: Saturn drifts, 3 vertical downward flashing star bursts,
   and continuous seamless downward-falling corner stars (never diagonal or upward) */
@keyframes op-planet-drift {
  0% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: 118% 58%, 80% 40%, 0px 0px;
  }
  5% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: 118% 58%, 80% 40%, 0px 52px;
  }
  /* Star #1 appears & moves straight down, flashes bright & disappears */
  7% {
    background-size: 0px 0px, 9px 9px, 340px 260px;
    background-position: 118% 58%, 80% 40%, 0px 73px;
  }
  12% {
    background-size: 0px 0px, 10px 10px, 340px 260px;
    background-position: 118% 58%, 80% 56%, 0px 125px;
  }
  13.5% {
    background-size: 0px 0px, 26px 26px, 340px 260px;
    background-position: 118% 58%, 80% 60%, 0px 140px;
  }
  15% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: 118% 58%, 80% 63%, 0px 156px;
  }
  26% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: 118% 58%, 80% 63%, 0px 270px;
  }
  /* Saturn #1 occasionally drifts across upper-right */
  28% {
    background-size: 30px 20px, 0px 0px, 340px 260px;
    background-position: 118% 54%, 80% 63%, 0px 291px;
  }
  42% {
    background-size: 30px 20px, 0px 0px, 340px 260px;
    background-position: -32% 72%, 80% 63%, 0px 437px;
  }
  43% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: -32% 72%, 68% 36%, 0px 447px;
  }
  47% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: -32% 72%, 68% 36%, 0px 489px;
  }
  /* Star #2 quick high twinkle flash moving straight down */
  49% {
    background-size: 0px 0px, 8px 8px, 340px 260px;
    background-position: -32% 72%, 68% 36%, 0px 510px;
  }
  53% {
    background-size: 0px 0px, 22px 22px, 340px 260px;
    background-position: -32% 72%, 68% 48%, 0px 551px;
  }
  54.5% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: -32% 72%, 62% 58%, 0px 567px;
  }
  61% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: -32% 72%, 62% 58%, 0px 634px;
  }
  /* Star #3 moves straight down, flashes & vanishes */
  63% {
    background-size: 0px 0px, 8px 8px, 340px 260px;
    background-position: 116% 84%, 62% 58%, 0px 655px;
  }
  67.5% {
    background-size: 0px 0px, 10px 10px, 340px 260px;
    background-position: 116% 84%, 62% 72%, 0px 702px;
  }
  69% {
    background-size: 0px 0px, 28px 28px, 340px 260px;
    background-position: 116% 84%, 62% 76%, 0px 718px;
  }
  70.5% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: 116% 84%, 62% 79%, 0px 733px;
  }
  80% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: 116% 84%, 62% 79%, 0px 832px;
  }
  /* Saturn #2 drifts across lower & smaller */
  82% {
    background-size: 24px 16px, 0px 0px, 340px 260px;
    background-position: 116% 86%, 62% 79%, 0px 853px;
  }
  91% {
    background-size: 24px 16px, 0px 0px, 340px 260px;
    background-position: -30% 68%, 62% 79%, 0px 946px;
  }
  92% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: -30% 68%, 62% 79%, 0px 957px;
  }
  100% {
    background-size: 0px 0px, 0px 0px, 340px 260px;
    background-position: -30% 68%, 62% 79%, 0px 1040px;
  }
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
  background-repeat: no-repeat;
  transition: right 0.42s cubic-bezier(0.25, 0.85, 0.35, 1);
}

div:has(> .surface-composer-card) > :first-child::before {
  --op-dust-on: clamp(0, (0.70 - var(--op-flight)) * 100, 1);
  --op-dust-fade: clamp(0, var(--op-flight) / 0.69, 1);
  --op-dust: calc(var(--op-dust-on) * var(--op-dust-fade));
  right: -63px;
  bottom: calc(100% - 57px);
  width: 176px;
  height: 110px;
  transform-origin: center 52px;
  translate: 0px 0px;
  scale: 1 1;
  rotate: 0deg;
  background-image:
    /* 1. Rocket (Gemini) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23FFFFFF'/%3E%3Crect x='6' y='2' width='4' height='2' fill='%235CC6FC'/%3E%3Crect x='5' y='4' width='6' height='1' fill='%234285F4'/%3E%3Crect x='3' y='5' width='10' height='1' fill='%234285F4'/%3E%3Crect x='1' y='6' width='14' height='2' fill='%235CC6FC'/%3E%3Crect x='0' y='7' width='16' height='1' fill='%239B72CB'/%3E%3Crect x='3' y='8' width='10' height='2' fill='%234285F4'/%3E%3Crect x='5' y='10' width='6' height='2' fill='%239B72CB'/%3E%3Crect x='6' y='12' width='4' height='1' fill='%23C084FC'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='9' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='7' y='5' width='2' height='1' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3Crect x='9' y='14' width='2' height='2' fill='%237C5CBF'/%3E%3C/svg%3E"),
    /* 2. Soft ion plasma plume */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 22' shape-rendering='crispEdges'%3E%3Crect x='2' y='0' width='8' height='3' fill='%235CC6FC'/%3E%3Crect x='3' y='0' width='6' height='5' fill='%23FFFFFF'/%3E%3Crect x='1' y='2' width='2' height='4' fill='%23A855F7'/%3E%3Crect x='9' y='2' width='2' height='4' fill='%23A855F7'/%3E%3Crect x='3' y='5' width='6' height='5' fill='%2338BDF8'/%3E%3Crect x='4' y='4' width='4' height='6' fill='%23FDE047'/%3E%3Crect x='4' y='10' width='4' height='4' fill='%23F472B6' opacity='0.88'/%3E%3Crect x='5' y='8' width='2' height='7' fill='%23FFFFFF'/%3E%3Crect x='5' y='14' width='2' height='4' fill='%23A855F7' opacity='0.72'/%3E%3Crect x='5' y='18' width='2' height='3' fill='%2338BDF8' opacity='0.4'/%3E%3C/svg%3E"),
    /* 3. Landing dust LEFT (only visible while --op-flight transitions 1 -> 0) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.78'%3E%3Crect x='8' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='4' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='10' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='1' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='6' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E"),
    /* 4. Landing dust RIGHT (only visible while --op-flight transitions 1 -> 0) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 10' shape-rendering='crispEdges' opacity='0.78'%3E%3Crect x='5' y='2' width='5' height='4' fill='%23E2E8F0'/%3E%3Crect x='8' y='4' width='6' height='4' fill='%23CBD5E1'/%3E%3Crect x='1' y='4' width='7' height='4' fill='%23F8FAFC'/%3E%3Crect x='12' y='6' width='5' height='3' fill='%2394A3B8'/%3E%3Crect x='3' y='7' width='9' height='2' fill='%23E2E8F0'/%3E%3C/svg%3E");
  background-position:
    center 0px,
    center 52px,
    calc(30px + var(--op-dust-fade) * 20px) 35px,
    calc(116px - var(--op-dust-fade) * 20px) 35px;
  background-size:
    52px 56px,
    0px 0px,
    calc(30px * var(--op-dust)) calc(15px * var(--op-dust)),
    calc(30px * var(--op-dust)) calc(15px * var(--op-dust));
  filter: drop-shadow(0 0 8px rgba(92, 198, 252, 0.28));
  transition:
    right 0.48s cubic-bezier(0.37, 0, 0.63, 1) 0s,
    translate 0.68s cubic-bezier(0.32, 0, 0.25, 1) 0.26s,
    scale 0.62s ease-out 0.26s,
    rotate 0.55s ease-out 0.26s,
    filter 0.68s ease-out 0.26s,
    background-size 0.62s ease-in 0.2s;
  /* Two-beat reverse return on Typing -> Idle (slide left, then settle down, no dust);
     Flying -> Idle descends from -42px with impact dust; stays vertically fixed in idle */
  animation: none;
}

div:has(> .surface-composer-card) > :first-child::after {
  right: 55px;
  bottom: calc(100% - 4px);
  width: 31px;
  height: 32px;
  transform-origin: center bottom;
  will-change: transform;
  background-position:
    -1px 1px,
    center bottom;
  background-size:
    31px 31px,
    31px 31px;
  background-image:
    /* 1. Alien pupils (shift independently inside white eyes) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='4' y='6' width='2' height='2' fill='%230F172A'/%3E%3Crect x='10' y='6' width='2' height='2' fill='%230F172A'/%3E%3C/svg%3E"),
    /* 2. Alien body with blank white eyes */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='5' y='1' width='6' height='1' fill='%23A7F3D0'/%3E%3Crect x='3' y='2' width='10' height='1' fill='%236EE7B7'/%3E%3Crect x='2' y='3' width='12' height='2' fill='%2334D399'/%3E%3Crect x='4' y='2' width='2' height='1' fill='%23ECFDF5'/%3E%3Crect x='3' y='3' width='1' height='1' fill='%23ECFDF5'/%3E%3Crect x='1' y='5' width='14' height='3' fill='%2334D399'/%3E%3Crect x='1' y='8' width='14' height='3' fill='%2310A37F'/%3E%3Crect x='1' y='11' width='14' height='2' fill='%23059669'/%3E%3Crect x='3' y='5' width='3' height='4' fill='%23FFFFFF'/%3E%3Crect x='9' y='5' width='3' height='4' fill='%23FFFFFF'/%3E%3Crect x='1' y='13' width='3' height='1' fill='%23047857'/%3E%3Crect x='6' y='13' width='4' height='1' fill='%23047857'/%3E%3Crect x='12' y='13' width='3' height='1' fill='%23047857'/%3E%3Crect x='1' y='14' width='2' height='1' fill='%23047857'/%3E%3Crect x='7' y='14' width='2' height='1' fill='%23047857'/%3E%3Crect x='13' y='14' width='2' height='1' fill='%23047857'/%3E%3C/svg%3E");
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
  /* Transitions smoothly from Flying (13px -23px) -> Idle; stays completely still from Typing (0px 0px) */
  animation:
    op-alien-idle-pos 3.9s ease-in-out 1.05s infinite,
    op-alien-eyes 16.5s steps(1, end) infinite;
}

/* ==========================================================================
   CALM IDLE (waiting peacefully for the next takeoff)
   Uses `transform` so `translate`/`scale`/`rotate` remain owned by transitions.
   ========================================================================== */
@keyframes op-alien-idle-pos {
  0%, 100% { transform: translate(0px, 0px); }
  45%      { transform: translate(-0.8px, -2.8px); }
  75%      { transform: translate(0.6px, -1.2px); }
}

/* Alien pupils rest mostly still in idle, with occasional irregular glances */
@keyframes op-alien-eyes {
  0%, 100% { background-position: -1px 1px, center bottom; }
  21%      { background-position: -2px 1px, center bottom; }
  25%      { background-position: -1px 1px, center bottom; }
  53%      { background-position: 0px -1px, center bottom; }
  58%      { background-position: -1px 1px, center bottom; }
  74%      { background-position: -2px 3px, center bottom; }
  77%      { background-position: -1px 3px, center bottom; }
  80%      { background-position: -1px 1px, center bottom; }
  91%      { background-position: 0px 1px, center bottom; }
  94%      { background-position: -1px 1px, center bottom; }
}

/* While typing: alien eyes shift gently between 1 o'clock and 2 o'clock watching the ship */
@keyframes op-alien-eyes-typing {
  0%, 100% { background-position: 0px -1px, center bottom; }
  46%      { background-position: 0px 0px, center bottom; }
  78%      { background-position: 0px -1px, center bottom; }
}

/* While blasting off: alien eyes always look down, glancing randomly left/center/right */
@keyframes op-alien-eyes-fly {
  0%, 100% { background-position: -1px 3px, center bottom; }
  19%      { background-position: -2px 3px, center bottom; }
  34%      { background-position: 0px 3px, center bottom; }
  51%      { background-position: -1px 3px, center bottom; }
  63%      { background-position: -2px 3px, center bottom; }
  78%      { background-position: 0px 3px, center bottom; }
  89%      { background-position: -1px 3px, center bottom; }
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
    transform: translateY(0px) rotate(0deg) scale(1, 1);
    animation-timing-function: cubic-bezier(0.25, 0.85, 0.35, 1);
  }
  /* Beat 1: lifts cleanly up first (pairs with base translate transition) */
  22% {
    transform: translateY(0px) rotate(0deg) scale(1, 1);
    animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1);
  }
  /* Beat 2: starts correcting right slightly earlier with bank & counter-bank */
  42% {
    transform: translateY(-1.5px) rotate(1.6deg) scale(1.025, 0.975);
    animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1);
  }
  64% {
    transform: translateY(0.9px) rotate(-0.9deg) scale(1.005, 0.997);
    animation-timing-function: cubic-bezier(0.37, 0, 0.63, 1);
  }
  82% {
    transform: translateY(-0.7px) rotate(0.45deg) scale(1.01, 0.99);
    animation-timing-function: ease-out;
  }
  100% {
    transform: translateY(0px) rotate(0deg) scale(1, 1);
  }
}
@keyframes op-rocket-ready-pos {
  0%, 100% { transform: translateY(0px); }
  50%      { transform: translateY(-3.5px); }
}
@keyframes op-rocket-ready-flame {
  0%, 100% {
    background-position: center 0px, center 52px, 50px 35px, 96px 35px;
  }
  50% {
    background-position: center 0px, center 54px, 50px 35px, 96px 35px;
  }
}

/* Typing state ONLY runs when nothing is running and no message is queued above the composer */
body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) {
  --op-flight: 0;
  transition: --op-flight 0.3s ease-out;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled))::before {
  opacity: 0.72;
  transition: opacity 0.55s ease;
}

/* Beat 2: shortly after lifting straight up, smoothly correct +5px right mid-air! */
body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::before {
  right: -69px;
  translate: 0px -19.5px;
  scale: 0.985 1.015;
  rotate: 0deg;
  filter: drop-shadow(0 6px 10px rgba(78, 104, 246, 0.55));
  background-size: 52px 56px, 13px 12px, 0px 0px, 0px 0px;
  will-change: translate, rotate, scale, filter;
  transition:
    right 0.95s cubic-bezier(0.37, 0, 0.63, 1) 0.18s,
    translate 0.45s cubic-bezier(0.25, 0.85, 0.35, 1),
    scale 0.45s ease-out,
    rotate 0.45s ease-out,
    filter 0.46s ease-out,
    background-size 0.32s ease-out;
  transform-origin: center 4px;
  animation:
    op-rocket-ready-lift 1.35s linear 1 forwards,
    op-rocket-ready-pos 1.9s ease-in-out 1.35s infinite,
    op-rocket-ready-flame 0.34s ease-in-out 0.32s infinite;
}

/* Alien stays static on its idle spot while typing; eyes shift gently between 1 and 2 o'clock */
body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::after {
  right: 55px;
  translate: 0px 0px;
  rotate: 0deg;
  background-position: 0px -1px, center bottom;
  animation: op-alien-eyes-typing 3.2s steps(1, end) infinite;
}

/* Keep the same right anchor while flying (-1px nudge) so takeoff launches straight up */
div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]),
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) {
  --op-flight: 1;
  transition: --op-flight 0s;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::before,
div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::after {
  right: -246px;
  transition: opacity 0.7s ease 0.2s, right 0s;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::before {
  right: -69px;
  translate: 0px -42px;
  scale: 0.945 1.065;
  rotate: 0deg;
  filter: drop-shadow(0 12px 14px rgba(56, 189, 248, 0.58));
  transform-origin: center 4px;
  will-change: translate, rotate, scale, filter;
  animation:
    op-rocket-launch 0.48s linear 1 forwards,
    op-rocket-drift-pos 4.7s ease-in-out 0.48s infinite,
    op-rocket-drift-rot 3.13s ease-in-out 0.48s infinite,
    op-rocket-drift-scale 1.27s ease-in-out 0.48s infinite,
    op-rocket-flame 0.22s linear infinite,
    op-rocket-glow 1.9s ease-in-out infinite;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::after {
  right: 50px;
  translate: 13px -23px;
  scale: 0.84 0.88;
  rotate: -1.5deg;
  will-change: translate, rotate, scale, filter;
  animation:
    op-alien-launch 0.95s linear 0.12s 1 forwards,
    op-alien-wander-pos 5.3s ease-in-out 1.07s infinite,
    op-alien-wander-rot 3.17s ease-in-out 1.07s infinite,
    op-alien-wander-scale 1.73s ease-in-out 1.07s infinite,
    op-alien-glow 2.1s ease-in-out infinite,
    op-alien-eyes-fly 7.4s steps(1, end) infinite;
}

/* Recolor the composer stop square to match the rocket's darker purple/pink palette and remove its outer circle */
.surface-composer-card [data-testid="input-cancel-button"] {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
  color: #B54BC2 !important;
  filter: drop-shadow(0 0 6px rgba(181, 75, 194, 0.4));
}

.surface-composer-card [data-testid="input-cancel-button"] svg,
.surface-composer-card [data-testid="input-cancel-button"] svg rect,
.surface-composer-card [data-testid="input-cancel-button"] svg path {
  fill: #B54BC2 !important;
  color: #B54BC2 !important;
}

.surface-composer-card [data-testid="input-cancel-button"] > div,
.surface-composer-card [data-testid="input-cancel-button"] > span {
  background-color: #B54BC2 !important;
  border: none !important;
  box-shadow: none !important;
}

@media (prefers-reduced-motion: reduce) {
  body::before,
  body::after,
  div:has(> .surface-composer-card)::before,
  div:has(> .surface-composer-card)::after,
  div:has(> .surface-composer-card) > :first-child::before,
  div:has(> .surface-composer-card) > :first-child::after {
    animation: none !important;
    transition-duration: 0.01ms !important;
    will-change: auto !important;
  }
}
```

</details>

---

<br>

### 2. Abyssal Dive

![Abyssal Dive preview](./abyssal-dive/preview.gif)

A calm bioluminescent deep-sea animation starring a strictly upright crystal jellyfish and coral pufferfish:

- **Idle** — upright (`0°`) crystal jellyfish and pufferfish bobbing softly beside the composer rim.
- **Typing** — jellyfish levitates gently upright (`0°`) exhaling tiny slow air bubbles while the pufferfish watches.
- **Active** — calm upright bell pulse with two very slow-rising layers of pixel air bubbles and a peaceful manta ray glide.
- **Landing** — cushioned upright float-down with gentle rising air bubbles on both sides (no cloud dust).

#### Files
- [`abyssal-dive/abyssal-dive.css`](./abyssal-dive/abyssal-dive.css) — drop-in AGY Powertools theme CSS

#### How to Install (AGY Powertools)

1. Open **Antigravity → Powertools → Settings → General → Custom CSS**.
2. Create a new theme named **`Abyssal Dive`**.
3. Copy the CSS below (or paste the contents of [`abyssal-dive/abyssal-dive.css`](./abyssal-dive/abyssal-dive.css)) and save — it hot-reloads automatically in ~4 seconds with no restart.

**Direct file paths** (preserved across plugin updates):
- **macOS / Linux:** `~/.gemini/antigravity/plugin_data/agy-powertools/themes/abyssal-dive.css`
- **Windows:** `%USERPROFILE%\.gemini\antigravity\plugin_data\agy-powertools\themes\abyssal-dive.css`

*(Respects `prefers-reduced-motion: reduce` automatically.)*

#### Copy CSS

<details>
<summary>Click to expand full CSS (click the copy icon in the top-right of the code block)</summary>

```css
/* ==========================================================================
   Abyssal Dive — Antigravity composer pixel mascot animation

   States:
   - Idle:    strictly upright (0deg) jellyfish & coral pufferfish bobbing gently on rim
   - Typing:  jellyfish levitates slightly upright (0deg) exhaling tiny slow air bubbles
   - Active:  calm upright bell pulse, slow rising air bubbles & peaceful manta ray glide
   - Landing: cushioned upright float-down with gentle air bubbles (no cloud dust)

   Requires AGY Powertools: https://github.com/WhiteBr1ck/agy-powertools
   Repository: https://github.com/starseed-64/AGY-Animations
   ========================================================================== */

@property --ad-idle   { syntax: "<number>"; inherits: true; initial-value: 1; }
@property --ad-typing { syntax: "<number>"; inherits: true; initial-value: 0; }
@property --ad-active { syntax: "<number>"; inherits: true; initial-value: 0; }
@property --ad-flight { syntax: "<number>"; inherits: true; initial-value: 0; }

@property --ad-y  { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --ad-sx { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --ad-sy { syntax: "<number>"; inherits: false; initial-value: 0; }

/* Keep composer card & top queued message above backdrops with visible overflow */
.surface-composer-card,
div:has(> .surface-composer-card) > :first-child {
  position: relative !important;
  overflow: visible !important;
  z-index: 2;
}

/* State envelope host */
div:has(> .surface-composer-card) {
  position: relative;
  --ad-idle: 1;
  --ad-typing: 0;
  --ad-active: 0;
  --ad-flight: 0;
  transition:
    --ad-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-flight 1.75s linear;
}

/* --------------------------------------------------------------------------
   Soft underwater bioluminescent orb + very slow rising pixel air bubbles
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card)::before {
  content: "";
  position: absolute;
  right: -135px;
  bottom: calc(100% - 22px);
  width: 440px;
  height: 274px;
  z-index: 1;
  pointer-events: none;
  -webkit-mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  background-repeat: no-repeat;
  background-image: radial-gradient(circle at 50% 64%, rgba(34, 211, 238, 0.24) 0%, rgba(192, 132, 252, 0.14) 28%, rgba(29, 78, 216, 0.08) 46%, transparent 64%);
  opacity: 0.45;
  transition: opacity 0.9s cubic-bezier(0.22, 1, 0.36, 1);
}

/* Slow-rising pixel air bubble layer behind sprites */
div:has(> .surface-composer-card)::after {
  content: "";
  position: absolute;
  right: -10px;
  bottom: calc(100% - 6px);
  width: 300px;
  height: 244px;
  z-index: 1;
  pointer-events: none;
  image-rendering: pixelated;
  -webkit-mask-image: radial-gradient(ellipse 52% 52% at 68% 55%, #000 0%, rgba(0, 0, 0, 0.5) 55%, transparent 100%);
  mask-image: radial-gradient(ellipse 52% 52% at 68% 55%, #000 0%, rgba(0, 0, 0, 0.5) 55%, transparent 100%);
  background-repeat: repeat-y;
  background-size: 260px 244px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='260' height='244' viewBox='0 0 260 244'%3E%3Crect x='146' y='44' width='6' height='6' fill='none' stroke='%23A5F3FC' stroke-opacity='0.65' stroke-width='1.2'/%3E%3Crect x='147' y='45' width='1.6' height='1.6' fill='%23ECFEFF' fill-opacity='0.8'/%3E%3Crect x='204' y='118' width='8' height='8' fill='none' stroke='%2367E8F9' stroke-opacity='0.6' stroke-width='1.2'/%3E%3Crect x='206' y='120' width='2' height='2' fill='%23ECFEFF' fill-opacity='0.8'/%3E%3Crect x='122' y='176' width='5' height='5' fill='none' stroke='%23A5F3FC' stroke-opacity='0.55' stroke-width='1'/%3E%3Crect x='234' y='204' width='6' height='6' fill='none' stroke='%23C084FC' stroke-opacity='0.5' stroke-width='1.1'/%3E%3Crect x='176' y='162' width='4' height='4' fill='none' stroke='%2367E8F9' stroke-opacity='0.55' stroke-width='1'/%3E%3Crect x='186' y='28' width='5' height='5' fill='none' stroke='%23ECFEFF' stroke-opacity='0.48' stroke-width='1'/%3E%3C/svg%3E");
  opacity: 0.16;
  transition: opacity 0.95s ease;
  animation: ad-bubbles-rise 10.5s linear infinite;
}

@keyframes ad-bubbles-rise {
  from { background-position: 0px 244px; }
  to   { background-position: 0px 0px; }
}

/* --------------------------------------------------------------------------
   Whole-screen subtle slow-rising bubbles (Active only, faded off left sidebar)
   -------------------------------------------------------------------------- */
body::after {
  content: "";
  position: fixed;
  top: 0;
  right: 0;
  bottom: -244px;
  left: 0;
  z-index: 10;
  pointer-events: none;
  opacity: 0;
  transition: opacity 1.1s ease;
  will-change: transform, opacity;
  image-rendering: pixelated;
  -webkit-mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  background-repeat: repeat;
  background-size: 360px 244px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='360' height='244' viewBox='0 0 360 244'%3E%3Crect x='46' y='52' width='5' height='5' fill='none' stroke='%23A5F3FC' stroke-opacity='0.24' stroke-width='1'/%3E%3Crect x='142' y='138' width='6' height='6' fill='none' stroke='%2367E8F9' stroke-opacity='0.22' stroke-width='1'/%3E%3Crect x='236' y='74' width='4' height='4' fill='none' stroke='%23ECFEFF' stroke-opacity='0.2' stroke-width='1'/%3E%3Crect x='308' y='184' width='5' height='5' fill='none' stroke='%23C084FC' stroke-opacity='0.18' stroke-width='1'/%3E%3Crect x='88' y='204' width='4' height='4' fill='none' stroke='%2367E8F9' stroke-opacity='0.2' stroke-width='1'/%3E%3Crect x='272' y='28' width='5' height='5' fill='none' stroke='%23A5F3FC' stroke-opacity='0.22' stroke-width='1'/%3E%3C/svg%3E");
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::after {
  opacity: 0.72;
  animation: ad-global-bubbles 14.5s linear infinite;
}

@keyframes ad-global-bubbles {
  from { transform: translate3d(0, 0, 0); }
  to   { transform: translate3d(0, -244px, 0); }
}

/* Peaceful slow-gliding pixel manta ray cameo in lower-right (Active only) */
body::before {
  content: "";
  position: fixed;
  right: 16px;
  bottom: 84px;
  width: 34px;
  height: 24px;
  z-index: 9;
  pointer-events: none;
  image-rendering: pixelated;
  opacity: 0;
  transition: opacity 0.9s ease;
  background-repeat: no-repeat;
  background-size: contain;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 12' shape-rendering='crispEdges'%3E%3Crect x='6' y='4' width='6' height='4' fill='%230284C7'/%3E%3Crect x='3' y='3' width='4' height='2' fill='%2338BDF8'/%3E%3Crect x='1' y='2' width='3' height='1' fill='%23A5F3FC'/%3E%3Crect x='11' y='3' width='4' height='2' fill='%2338BDF8'/%3E%3Crect x='14' y='2' width='3' height='1' fill='%23A5F3FC'/%3E%3Crect x='7' y='5' width='4' height='2' fill='%2338BDF8'/%3E%3Crect x='8' y='8' width='2' height='2' fill='%230284C7'/%3E%3Crect x='9' y='10' width='1' height='2' fill='%23A5F3FC'/%3E%3C/svg%3E");
  animation: ad-manta-glide 13s ease-in-out infinite paused;
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::before {
  opacity: 0.44;
  animation-play-state: running;
}

@keyframes ad-manta-glide {
  0%   { transform: translate(34px, 14px); }
  50%  { transform: translate(-28px, -16px); }
  100% { transform: translate(-74px, -32px); }
}

/* --------------------------------------------------------------------------
   Shared sprite setup (rides cleanly on top of queued messages too)
   ::before = Crystal Jellyfish (52x56 center) + near bubbles + landing air bubbles
   ::after  = Coral Pufferfish (31x32) + independent shifting pupil layer
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card) > :first-child::before,
div:has(> .surface-composer-card) > :first-child::after {
  content: "";
  position: absolute;
  z-index: 8;
  pointer-events: none;
  image-rendering: pixelated;
  backface-visibility: hidden;
  background-repeat: no-repeat;
}

div:has(> .surface-composer-card) > :first-child::before {
  /* Landing bubbles ONLY show on Active -> Idle (--ad-flight: 1 -> 0) */
  --ad-land-in: clamp(0, (0.99 - var(--ad-flight)) / 0.18, 1);
  --ad-land-out: clamp(0, var(--ad-flight) / 0.72, 1);
  --ad-land: calc(var(--ad-land-in) * var(--ad-land-out));
  --ad-prog: calc(1 - var(--ad-flight));

  right: 6px; /* 120px canvas centered at right: 66px => 52px sprite sits at right: 40px */
  bottom: calc(100% - 2px);
  width: 120px;
  height: 112px;
  transform-origin: center bottom;
  translate: 0px 0px;
  rotate: 0deg;
  transform:
    translate3d(0px, calc(var(--ad-y) * 1px), 0)
    scale(calc(1 + var(--ad-sx)), calc(1 + var(--ad-sy)));
  background-image:
    /* 1. Crystal Jellyfish (16x16 crisp pixel art, strictly upright 0deg) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='5' y='1' width='6' height='1' fill='%23A5F3FC'/%3E%3Crect x='3' y='2' width='10' height='1' fill='%2367E8F9'/%3E%3Crect x='5' y='2' width='2' height='1' fill='%23ECFEFF'/%3E%3Crect x='2' y='3' width='12' height='2' fill='%2322D3EE'/%3E%3Crect x='4' y='3' width='2' height='1' fill='%23ECFEFF'/%3E%3Crect x='1' y='5' width='14' height='3' fill='%2306B6D4'/%3E%3Crect x='2' y='5' width='12' height='2' fill='%2322D3EE'/%3E%3Crect x='10' y='4' width='2' height='1' fill='%23C084FC' opacity='0.75'/%3E%3Crect x='5' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='10' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='4' y='8' width='1' height='1' fill='%23F472B6'/%3E%3Crect x='11' y='8' width='1' height='1' fill='%23F472B6'/%3E%3Crect x='1' y='8' width='14' height='2' fill='%23C084FC'/%3E%3Crect x='2' y='9' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='6' y='9' width='4' height='1' fill='%23F472B6'/%3E%3Crect x='12' y='9' width='2' height='1' fill='%23F472B6'/%3E%3Crect x='2' y='10' width='2' height='3' fill='%2367E8F9'/%3E%3Crect x='5' y='10' width='1' height='4' fill='%23C084FC'/%3E%3Crect x='7' y='10' width='2' height='3' fill='%23A5F3FC'/%3E%3Crect x='10' y='10' width='1' height='4' fill='%23F472B6'/%3E%3Crect x='12' y='10' width='2' height='3' fill='%2367E8F9'/%3E%3C/svg%3E"),
    /* 2. Small rising bubbles right above jellyfish (Typing / Active) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 16' shape-rendering='crispEdges'%3E%3Crect x='2' y='10' width='3' height='3' fill='none' stroke='%23A5F3FC' stroke-width='0.9'/%3E%3Crect x='3' y='11' width='1' height='1' fill='%23FFFFFF'/%3E%3Crect x='7' y='5' width='3' height='3' fill='none' stroke='%2367E8F9' stroke-width='0.9'/%3E%3Crect x='8' y='6' width='1' height='1' fill='%23ECFEFF'/%3E%3Crect x='4' y='1' width='2' height='2' fill='none' stroke='%23A5F3FC' stroke-width='0.8'/%3E%3C/svg%3E"),
    /* 3. Landing air bubbles LEFT (only on Active -> Idle) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 18' shape-rendering='crispEdges'%3E%3Crect x='3' y='11' width='4' height='4' fill='none' stroke='%23A5F3FC' stroke-width='0.9'/%3E%3Crect x='4' y='12' width='1' height='1' fill='%23FFFFFF'/%3E%3Crect x='7' y='6' width='3' height='3' fill='none' stroke='%2367E8F9' stroke-width='0.8'/%3E%3Crect x='8' y='7' width='1' height='1' fill='%23ECFEFF'/%3E%3Crect x='2' y='2' width='2' height='2' fill='none' stroke='%23A5F3FC' stroke-width='0.8'/%3E%3C/svg%3E"),
    /* 4. Landing air bubbles RIGHT (only on Active -> Idle) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 18' shape-rendering='crispEdges'%3E%3Crect x='5' y='12' width='4' height='4' fill='none' stroke='%23A5F3FC' stroke-width='0.9'/%3E%3Crect x='6' y='13' width='1' height='1' fill='%23FFFFFF'/%3E%3Crect x='2' y='7' width='3' height='3' fill='none' stroke='%2367E8F9' stroke-width='0.8'/%3E%3Crect x='3' y='8' width='1' height='1' fill='%23ECFEFF'/%3E%3Crect x='7' y='2' width='2' height='2' fill='none' stroke='%23C084FC' stroke-width='0.8'/%3E%3C/svg%3E");
  background-position:
    center bottom,
    center 24px,
    calc(18px - var(--ad-prog) * 10px) calc(82px - var(--ad-prog) * 34px),
    calc(78px + var(--ad-prog) * 10px) calc(84px - var(--ad-prog) * 36px);
  background-size:
    52px 56px,
    0px 0px,
    calc(24px * var(--ad-land)) calc(36px * var(--ad-land)),
    calc(24px * var(--ad-land)) calc(36px * var(--ad-land));
  filter: drop-shadow(0 0 8px rgba(34, 211, 238, 0.34));
  transition:
    translate 1.35s cubic-bezier(0.22, 1, 0.36, 1),
    filter 0.85s ease,
    background-size 0.5s ease-out;
  animation: ad-jelly-loop 3.6s ease-in-out infinite;
}

@keyframes ad-jelly-loop {
  0%, 100% {
    --ad-y: 0;
    --ad-sx: calc(0.04 * var(--ad-active));
    --ad-sy: calc(-0.04 * var(--ad-active));
  }
  50% {
    --ad-y: calc(-2 * var(--ad-idle) - 2.2 * var(--ad-typing) - 4.5 * var(--ad-active));
    --ad-sx: calc(-0.04 * var(--ad-active));
    --ad-sy: calc(0.05 * var(--ad-active));
  }
}

@keyframes ad-near-bubbles {
  0% {
    background-position:
      center bottom,
      center 30px,
      calc(18px - var(--ad-prog) * 10px) calc(82px - var(--ad-prog) * 34px),
      calc(78px + var(--ad-prog) * 10px) calc(84px - var(--ad-prog) * 36px);
  }
  100% {
    background-position:
      center bottom,
      center 6px,
      calc(18px - var(--ad-prog) * 10px) calc(82px - var(--ad-prog) * 34px),
      calc(78px + var(--ad-prog) * 10px) calc(84px - var(--ad-prog) * 36px);
  }
}

/* Companion: Coral Pufferfish + independent shifting pupils */
div:has(> .surface-composer-card) > :first-child::after {
  right: 112px;
  bottom: calc(100% - 2px);
  width: 31px;
  height: 32px;
  transform-origin: center bottom;
  translate: 0px 0px;
  transform: translate3d(0px, calc(var(--ad-y) * 1px), 0);
  background-position: 0px 0px, center bottom;
  background-size: 31px 32px, 31px 32px;
  background-image:
    /* 1. Pupils */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='4' y='6' width='2' height='2' fill='%230F172A'/%3E%3Crect x='10' y='6' width='2' height='2' fill='%230F172A'/%3E%3C/svg%3E"),
    /* 2. Pufferfish body */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='1' width='2' height='1' fill='%23FDA4AF'/%3E%3Crect x='4' y='2' width='1' height='1' fill='%23FB7185'/%3E%3Crect x='11' y='2' width='1' height='1' fill='%23FB7185'/%3E%3Crect x='4' y='3' width='8' height='2' fill='%23FB7185'/%3E%3Crect x='2' y='5' width='12' height='5' fill='%23F43F5E'/%3E%3Crect x='3' y='4' width='10' height='4' fill='%23FB7185'/%3E%3Crect x='5' y='3' width='3' height='1' fill='%23FDA4AF'/%3E%3Crect x='1' y='7' width='1' height='2' fill='%23FDA4AF'/%3E%3Crect x='14' y='7' width='1' height='2' fill='%23FDA4AF'/%3E%3Crect x='3' y='10' width='10' height='3' fill='%23FEF3C7'/%3E%3Crect x='5' y='13' width='6' height='1' fill='%23FDE68A'/%3E%3Crect x='2' y='10' width='1' height='1' fill='%23FB7185'/%3E%3Crect x='13' y='10' width='1' height='1' fill='%23FB7185'/%3E%3Crect x='4' y='13' width='1' height='1' fill='%23F43F5E'/%3E%3Crect x='11' y='13' width='1' height='1' fill='%23F43F5E'/%3E%3Crect x='3' y='5' width='3' height='4' fill='%23FFFFFF'/%3E%3Crect x='9' y='5' width='3' height='4' fill='%23FFFFFF'/%3E%3C/svg%3E");
  filter: drop-shadow(0 4px 10px rgba(244, 114, 182, 0.5));
  transition: translate 1.15s cubic-bezier(0.22, 1, 0.36, 1), filter 0.85s ease;
  animation:
    ad-puffer-loop 4.2s ease-in-out infinite,
    ad-eyes-idle 14s steps(1, end) infinite;
}

@keyframes ad-puffer-loop {
  0%, 100% { --ad-y: 0; }
  50%      { --ad-y: calc(-1.8 * var(--ad-idle) - 3 * var(--ad-active)); }
}

@keyframes ad-eyes-idle {
  0%, 100% { background-position: 0px 0px, center bottom; }
  22%      { background-position: -1.4px 0px, center bottom; }
  27%      { background-position: 0px 0px, center bottom; }
  52%      { background-position: 1.2px -1.2px, center bottom; }
  58%      { background-position: 0px 0px, center bottom; }
  74%      { background-position: -1.2px 1.2px, center bottom; }
  79%      { background-position: 0px 0px, center bottom; }
  90%      { background-position: 1.3px 0px, center bottom; }
  94%      { background-position: 0px 0px, center bottom; }
}

@keyframes ad-eyes-typing {
  0%, 100% { background-position: 1.5px -1.3px, center bottom; }
  50%      { background-position: 1.7px -0.4px, center bottom; }
}

@keyframes ad-eyes-active {
  0%, 100% { background-position: 0.8px -0.8px, center bottom; }
  28%      { background-position: -1px -0.5px, center bottom; }
  56%      { background-position: 1.2px 0.6px, center bottom; }
  82%      { background-position: -0.4px -0.8px, center bottom; }
}

/* --------------------------------------------------------------------------
   TYPING STATE — gentle upright levitation (0deg) + tiny rising bubbles
   -------------------------------------------------------------------------- */
body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) {
  --ad-idle: 0;
  --ad-typing: 1;
  --ad-active: 0;
  --ad-flight: 0;
  transition:
    --ad-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-flight 0.3s ease-out;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled))::before {
  opacity: 0.68;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled))::after {
  opacity: 0.36;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::before {
  translate: 0px -11px;
  rotate: 0deg;
  background-size: 52px 56px, 22px 28px, 0px 0px, 0px 0px;
  filter: drop-shadow(0 4px 12px rgba(14, 165, 233, 0.52));
  animation:
    ad-jelly-loop 3.2s ease-in-out infinite,
    ad-near-bubbles 3.2s linear infinite;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::after {
  animation:
    ad-puffer-loop 4.2s ease-in-out infinite,
    ad-eyes-typing 3.2s steps(1, end) infinite;
}

/* --------------------------------------------------------------------------
   ACTIVE STATE — calm upright bell pulse & slow rising air bubbles
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]),
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) {
  --ad-idle: 0;
  --ad-typing: 0;
  --ad-active: 1;
  --ad-flight: 1;
  transition:
    --ad-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --ad-flight 0s;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::before {
  opacity: 0.96;
  background-image: radial-gradient(circle at 50% 54%, rgba(34, 211, 238, 0.3) 0%, rgba(14, 165, 233, 0.16) 30%, rgba(192, 132, 252, 0.1) 50%, transparent 70%);
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::after {
  opacity: 0.78;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::before {
  translate: 0px -28px;
  rotate: 0deg;
  background-size: 52px 56px, 24px 30px, 0px 0px, 0px 0px;
  filter: drop-shadow(0 8px 18px rgba(34, 211, 238, 0.68));
  animation:
    ad-jelly-loop 3.4s ease-in-out infinite,
    ad-near-bubbles 2.6s linear infinite;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::after {
  translate: 0px -14px;
  animation:
    ad-puffer-loop 3.9s ease-in-out infinite,
    ad-eyes-active 6.4s steps(1, end) infinite;
}

/* Recolor composer stop square to Abyssal Dive cyan */
.surface-composer-card [data-testid="input-cancel-button"] {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
  color: #22D3EE !important;
  filter: drop-shadow(0 0 6px rgba(34, 211, 238, 0.5));
}

.surface-composer-card [data-testid="input-cancel-button"] svg,
.surface-composer-card [data-testid="input-cancel-button"] svg rect,
.surface-composer-card [data-testid="input-cancel-button"] svg path {
  fill: #22D3EE !important;
  color: #22D3EE !important;
}

.surface-composer-card [data-testid="input-cancel-button"] > div,
.surface-composer-card [data-testid="input-cancel-button"] > span {
  background-color: #22D3EE !important;
  border: none !important;
  box-shadow: none !important;
}

@media (prefers-reduced-motion: reduce) {
  body::before,
  body::after,
  div:has(> .surface-composer-card)::before,
  div:has(> .surface-composer-card)::after,
  div:has(> .surface-composer-card) > :first-child::before,
  div:has(> .surface-composer-card) > :first-child::after {
    animation: none !important;
    transition-duration: 0.01ms !important;
  }
}
```

</details>

---

<br>

### 3. Lantern Spirits

![Lantern Spirits preview](./lantern-spirits/preview.gif)

A cozy shrine-night animation featuring a glowing paper sky lantern and a fuzzy soot sprite:

- **Idle** — warm breathing candle glow beside the soot sprite on the composer rim.
- **Typing** — lantern lifts slightly into a calm float with a swaying crimson-gold tassel.
- **Active** — peacefully levitates amid distant floating pixel lanterns, golden fireflies, delicate sakura petals, and a misty shrine Torii gate rising smoothly out of the ground.
- **Landing** — straight vertical descent with subtle feather-light horizontal sway (no impact cloud) as the Torii gate sinks softly back into the ground.

#### Files
- [`lantern-spirits/lantern-spirits.css`](./lantern-spirits/lantern-spirits.css) — drop-in AGY Powertools theme CSS

#### How to Install (AGY Powertools)

1. Open **Antigravity → Powertools → Settings → General → Custom CSS**.
2. Create a new theme named **`Lantern Spirits`**.
3. Copy the CSS below (or paste the contents of [`lantern-spirits/lantern-spirits.css`](./lantern-spirits/lantern-spirits.css)) and save — it hot-reloads automatically in ~4 seconds with no restart.

**Direct file paths** (preserved across plugin updates):
- **macOS / Linux:** `~/.gemini/antigravity/plugin_data/agy-powertools/themes/lantern-spirits.css`
- **Windows:** `%USERPROFILE%\.gemini\antigravity\plugin_data\agy-powertools\themes\lantern-spirits.css`

*(Respects `prefers-reduced-motion: reduce` automatically.)*

#### Copy CSS

<details>
<summary>Click to expand full CSS (click the copy icon in the top-right of the code block)</summary>

```css
/* ==========================================================================
   Lantern Spirits — Antigravity composer pixel mascot animation

   States:
   - Idle:    cozy paper sky lantern & soot sprite resting calmly beside the rim
   - Typing:  lantern softly levitates slightly above rim with calm float
   - Active:  levitates mid-air amid distant floating lanterns, fireflies,
              sakura petals & a misty shrine Torii gate rising from the ground
   - Landing: straight vertical descent with subtle horizontal sway (no cloud);
              Torii gate sinks & fades smoothly back into the ground

   Requires AGY Powertools: https://github.com/WhiteBr1ck/agy-powertools
   Repository: https://github.com/starseed-64/AGY-Animations
   ========================================================================== */

@property --ls-idle   { syntax: "<number>"; inherits: true; initial-value: 1; }
@property --ls-typing { syntax: "<number>"; inherits: true; initial-value: 0; }
@property --ls-active { syntax: "<number>"; inherits: true; initial-value: 0; }
@property --ls-flight { syntax: "<number>"; inherits: true; initial-value: 0; }

@property --ls-x { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --ls-y { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --ls-r { syntax: "<number>"; inherits: false; initial-value: 0; }

/* Keep composer card & top queued message above backdrops with visible overflow */
.surface-composer-card,
div:has(> .surface-composer-card) > :first-child {
  position: relative !important;
  overflow: visible !important;
  z-index: 2;
}

div:has(> .surface-composer-card) {
  position: relative;
  --ls-idle: 1;
  --ls-typing: 0;
  --ls-active: 0;
  --ls-flight: 0;
  transition:
    --ls-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-flight 1.5s cubic-bezier(0.25, 0.85, 0.35, 1);
}

/* --------------------------------------------------------------------------
   ::before = Warm amber glow orb + distant floating pixel lanterns & fireflies
   ::after  = Misty Japanese Shrine Torii gate rising out of the ground (Active)
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card)::before {
  content: "";
  position: absolute;
  right: -135px;
  bottom: calc(100% - 22px);
  width: 440px;
  height: 274px;
  z-index: 1;
  pointer-events: none;
  image-rendering: pixelated;
  -webkit-mask-image: radial-gradient(ellipse 48% 48% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 48%, rgba(0, 0, 0, 0.12) 76%, transparent 100%);
  mask-image: radial-gradient(ellipse 48% 48% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 48%, rgba(0, 0, 0, 0.12) 76%, transparent 100%);
  background-repeat: no-repeat;
  background-image: radial-gradient(circle at 50% 62%, rgba(251, 191, 36, 0.22) 0%, rgba(249, 115, 22, 0.12) 28%, rgba(99, 102, 241, 0.06) 46%, transparent 64%);
  opacity: 0.42;
  transition: opacity 0.9s ease;
}

div:has(> .surface-composer-card)::after {
  content: "";
  position: absolute;
  right: 148px;
  bottom: calc(100% - 2px);
  width: 152px;
  height: 68px;
  z-index: 1;
  pointer-events: none;
  image-rendering: pixelated;
  background-repeat: no-repeat;
  background-size: contain;
  background-position: center bottom;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 48 22' shape-rendering='crispEdges'%3E%3Crect x='0' y='20' width='48' height='2' fill='%231E1B4B'/%3E%3Crect x='2' y='18' width='12' height='2' fill='%231E1B4B'/%3E%3Crect x='34' y='18' width='13' height='2' fill='%231E1B4B'/%3E%3Crect x='4' y='12' width='2' height='6' fill='%23312E81'/%3E%3Crect x='3' y='13' width='4' height='2' fill='%231E1B4B'/%3E%3Crect x='2' y='15' width='6' height='2' fill='%231E1B4B'/%3E%3Crect x='38' y='10' width='2' height='8' fill='%23312E81'/%3E%3Crect x='36' y='11' width='6' height='2' fill='%231E1B4B'/%3E%3Crect x='35' y='14' width='8' height='2' fill='%231E1B4B'/%3E%3Crect x='43' y='14' width='2' height='4' fill='%23312E81'/%3E%3Crect x='42' y='15' width='4' height='2' fill='%231E1B4B'/%3E%3Crect x='13' y='6' width='22' height='2' fill='%237F1D1D'/%3E%3Crect x='11' y='5' width='26' height='1' fill='%23991B1B'/%3E%3Crect x='15' y='9' width='18' height='1' fill='%23991B1B'/%3E%3Crect x='23' y='8' width='2' height='2' fill='%23451A03'/%3E%3Crect x='17' y='8' width='2' height='12' fill='%237F1D1D'/%3E%3Crect x='29' y='8' width='2' height='12' fill='%237F1D1D'/%3E%3Crect x='16' y='18' width='4' height='2' fill='%23312E81'/%3E%3Crect x='28' y='18' width='4' height='2' fill='%23312E81'/%3E%3Crect x='10' y='15' width='3' height='1' fill='%23312E81'/%3E%3Crect x='11' y='14' width='1' height='1' fill='%234338CA'/%3E%3Crect x='10' y='16' width='3' height='2' fill='%234338CA'/%3E%3Crect x='11' y='16' width='1' height='2' fill='%23F59E0B'/%3E%3Crect x='11' y='16' width='1' height='1' fill='%23FEF08A'/%3E%3Crect x='11' y='18' width='1' height='2' fill='%23312E81'/%3E%3C/svg%3E");
  opacity: 0;
  transform: translateY(42px);
  transition:
    opacity 1.35s cubic-bezier(0.22, 1, 0.36, 1),
    transform 1.45s cubic-bezier(0.22, 1, 0.36, 1);
}

/* --------------------------------------------------------------------------
   Whole-screen distant floating lanterns, fireflies & sakura petals (Active only)
   -------------------------------------------------------------------------- */
body::before {
  content: "";
  position: fixed;
  top: 0;
  right: 0;
  bottom: -244px;
  left: 0;
  z-index: 9;
  pointer-events: none;
  opacity: 0;
  transition: opacity 1.1s ease;
  image-rendering: pixelated;
  -webkit-mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  background-repeat: repeat;
  background-size: 320px 244px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='320' height='244' viewBox='0 0 320 244'%3E%3Crect x='76' y='52' width='6' height='7' fill='%23F97316' fill-opacity='0.44'/%3E%3Crect x='77' y='53' width='4' height='5' fill='%23FBBF24' fill-opacity='0.52'/%3E%3Crect x='78' y='54' width='2' height='3' fill='%23FEF08A' fill-opacity='0.68'/%3E%3Crect x='77' y='51' width='4' height='1' fill='%2378350F' fill-opacity='0.44'/%3E%3Crect x='172' y='138' width='5' height='6' fill='%23EA580C' fill-opacity='0.4'/%3E%3Crect x='173' y='139' width='3' height='4' fill='%23FBBF24' fill-opacity='0.5'/%3E%3Crect x='174' y='140' width='1' height='2' fill='%23FEF08A' fill-opacity='0.64'/%3E%3Crect x='254' y='34' width='5' height='6' fill='%23F97316' fill-opacity='0.4'/%3E%3Crect x='255' y='35' width='3' height='4' fill='%23FDE047' fill-opacity='0.48'/%3E%3Crect x='256' y='36' width='1' height='2' fill='%23FFFFFF' fill-opacity='0.58'/%3E%3Crect x='294' y='168' width='6' height='7' fill='%23DC2626' fill-opacity='0.4'/%3E%3Crect x='295' y='169' width='4' height='5' fill='%23F97316' fill-opacity='0.5'/%3E%3Crect x='296' y='170' width='2' height='3' fill='%23FEF08A' fill-opacity='0.62'/%3E%3Crect x='122' y='92' width='2' height='2' fill='%23FEF08A' fill-opacity='0.58'/%3E%3Crect x='218' y='88' width='2' height='2' fill='%23FDE047' fill-opacity='0.54'/%3E%3Crect x='148' y='188' width='1' height='3' fill='%23FEF08A' fill-opacity='0.52'/%3E%3Crect x='147' y='189' width='3' height='1' fill='%23FEF08A' fill-opacity='0.52'/%3E%3C/svg%3E");
}

body::after {
  content: "";
  position: fixed;
  top: 0;
  right: 0;
  bottom: -244px;
  left: 0;
  z-index: 10;
  pointer-events: none;
  opacity: 0;
  transition: opacity 1.1s ease;
  image-rendering: pixelated;
  -webkit-mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  background-repeat: repeat;
  background-size: 290px 244px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='290' height='244' viewBox='0 0 290 244'%3E%3Crect x='88' y='38' width='3' height='2' fill='%23F9A8D4' fill-opacity='0.48'/%3E%3Crect x='90' y='37' width='2' height='1' fill='%23FBCFE8' fill-opacity='0.54'/%3E%3Crect x='158' y='110' width='3' height='2' fill='%23F9A8D4' fill-opacity='0.45'/%3E%3Crect x='157' y='109' width='2' height='1' fill='%23FBCFE8' fill-opacity='0.5'/%3E%3Crect x='226' y='62' width='3' height='2' fill='%23FBCFE8' fill-opacity='0.48'/%3E%3Crect x='194' y='168' width='3' height='2' fill='%23F9A8D4' fill-opacity='0.42'/%3E%3Crect x='118' y='204' width='3' height='2' fill='%23FBCFE8' fill-opacity='0.4'/%3E%3Crect x='260' y='142' width='3' height='2' fill='%23F9A8D4' fill-opacity='0.42'/%3E%3Crect x='138' y='26' width='1.8' height='1.8' fill='%23FFFFFF' fill-opacity='0.48'/%3E%3Crect x='212' y='128' width='1.8' height='1.8' fill='%23FDE047' fill-opacity='0.48'/%3E%3Crect x='244' y='24' width='1.6' height='1.6' fill='%23FEF08A' fill-opacity='0.45'/%3E%3C/svg%3E");
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::before {
  opacity: 0.78;
  animation: ls-lanterns-rise 11.5s linear infinite;
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::after {
  opacity: 0.58;
  animation: ls-petals-drift 15s linear infinite;
}

@keyframes ls-lanterns-rise {
  from { transform: translate3d(0, 0, 0); }
  to   { transform: translate3d(0, -244px, 0); }
}

@keyframes ls-petals-drift {
  from { transform: translate3d(24px, 0, 0); }
  to   { transform: translate3d(-12px, -244px, 0); }
}

/* --------------------------------------------------------------------------
   Shared sprite setup (rides cleanly on top of queued messages too)
   ::before = Paper Sky Lantern (52x56) + swaying crimson-gold tassel
   ::after  = Fuzzy Soot Sprite (31x32) + independent shifting pupil layer
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card) > :first-child::before,
div:has(> .surface-composer-card) > :first-child::after {
  content: "";
  position: absolute;
  z-index: 8;
  pointer-events: none;
  image-rendering: pixelated;
  backface-visibility: hidden;
  background-repeat: no-repeat;
}

div:has(> .surface-composer-card) > :first-child::before {
  /* Subtle feather-light horizontal sway ONLY while landing (Active -> Idle, flight: 1 -> 0) */
  --ls-sway-env: calc(clamp(0, (1 - var(--ls-flight)) * 6, 1) * clamp(0, var(--ls-flight) * 3, 1));
  --ls-sway-x: calc((var(--ls-flight) - 0.5) * 6 * var(--ls-sway-env));

  right: 40px;
  bottom: calc(100% - 30px);
  width: 52px;
  height: 84px;
  transform-origin: center 4px;
  translate: 0px 0px;
  transform:
    translate3d(calc((var(--ls-x) + var(--ls-sway-x)) * 1px), calc(var(--ls-y) * 1px), 0)
    rotate(calc(var(--ls-r) * 1deg));
  background-image:
    /* 1. Paper Sky Lantern (16x16 crisp pixel art) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='1' fill='%23FBBF24'/%3E%3Crect x='6' y='1' width='1' height='1' fill='%23F59E0B'/%3E%3Crect x='9' y='1' width='1' height='1' fill='%23F59E0B'/%3E%3Crect x='4' y='2' width='8' height='1' fill='%23451A03'/%3E%3Crect x='5' y='2' width='6' height='1' fill='%2378350F'/%3E%3Crect x='3' y='3' width='10' height='2' fill='%23DC2626'/%3E%3Crect x='2' y='5' width='12' height='2' fill='%23EA580C'/%3E%3Crect x='1' y='7' width='14' height='3' fill='%23F59E0B'/%3E%3Crect x='2' y='10' width='12' height='2' fill='%23EA580C'/%3E%3Crect x='3' y='12' width='10' height='1' fill='%23DC2626'/%3E%3Crect x='4' y='4' width='8' height='7' fill='%23F97316'/%3E%3Crect x='5' y='5' width='6' height='5' fill='%23FBBF24'/%3E%3Crect x='6' y='6' width='4' height='3' fill='%23FEF08A'/%3E%3Crect x='5' y='7' width='1' height='2' fill='%231C1917'/%3E%3Crect x='10' y='7' width='1' height='2' fill='%231C1917'/%3E%3Crect x='4' y='9' width='1' height='1' fill='%23F9A8D4'/%3E%3Crect x='11' y='9' width='1' height='1' fill='%23F9A8D4'/%3E%3Crect x='4' y='13' width='8' height='1' fill='%23451A03'/%3E%3Crect x='5' y='13' width='6' height='1' fill='%2378350F'/%3E%3Crect x='7' y='14' width='2' height='2' fill='%23DC2626'/%3E%3Crect x='7' y='14' width='2' height='1' fill='%23FBBF24'/%3E%3C/svg%3E"),
    /* 2. Swaying crimson-gold tassel underneath lantern */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 18' preserveAspectRatio='xMidYMin meet' shape-rendering='crispEdges'%3E%3Cg%3E%3CanimateTransform attributeName='transform' type='rotate' values='-5 6 0;5 6 0;-5 6 0' calcMode='spline' keySplines='0.45 0 0.55 1;0.45 0 0.55 1' dur='2.2s' repeatCount='indefinite'/%3E%3Crect x='5' y='0' width='2' height='5' fill='%23DC2626'/%3E%3Crect x='4' y='2' width='4' height='2' fill='%23FBBF24'/%3E%3Crect x='5' y='5' width='2' height='6' fill='%23EF4444'/%3E%3Crect x='4' y='9' width='1' height='2' fill='%23F97316'/%3E%3Crect x='7' y='8' width='1' height='2' fill='%23FDE047'/%3E%3Crect x='5' y='12' width='2' height='2' fill='%23F9A8D4' opacity='0.78'/%3E%3C/g%3E%3C/svg%3E");
  background-position:
    center 0px,
    center 50px;
  background-size:
    52px 56px,
    0px 0px;
  filter: drop-shadow(0 0 8px rgba(249, 115, 22, 0.34));
  transition:
    translate 1.5s cubic-bezier(0.25, 0.85, 0.35, 1),
    filter 0.9s ease,
    background-size 0.5s ease-out;
  animation: ls-lantern-loop 4.4s ease-in-out infinite;
}

@keyframes ls-lantern-loop {
  0%, 100% {
    --ls-x: calc(-3 * var(--ls-active));
    --ls-y: 0;
    --ls-r: calc(-0.6 * var(--ls-idle) - 1.8 * var(--ls-active));
  }
  50% {
    --ls-x: calc(3 * var(--ls-active));
    --ls-y: calc(-1.6 * var(--ls-idle) - 2 * var(--ls-typing) - 3.5 * var(--ls-active));
    --ls-r: calc(0.6 * var(--ls-idle) + 0.8 * var(--ls-typing) + 1.8 * var(--ls-active));
  }
}

/* Companion: Fuzzy Soot Sprite + independent shifting pupils */
div:has(> .surface-composer-card) > :first-child::after {
  right: 112px;
  bottom: calc(100% - 2px);
  width: 31px;
  height: 32px;
  transform-origin: center bottom;
  transform: translate3d(calc(var(--ls-x) * 1px), calc(var(--ls-y) * 1px), 0);
  background-position: 0px 0px, center bottom;
  background-size: 31px 32px, 31px 32px;
  background-image:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='5' y='7' width='1' height='2' fill='%230F172A'/%3E%3Crect x='10' y='7' width='1' height='2' fill='%230F172A'/%3E%3C/svg%3E"),
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='6' y='1' width='1' height='1' fill='%231E1B4B'/%3E%3Crect x='9' y='1' width='1' height='1' fill='%231E1B4B'/%3E%3Crect x='3' y='2' width='1' height='1' fill='%23312E81'/%3E%3Crect x='12' y='2' width='1' height='1' fill='%23312E81'/%3E%3Crect x='5' y='2' width='6' height='1' fill='%231E1B4B'/%3E%3Crect x='3' y='3' width='10' height='2' fill='%231E1B4B'/%3E%3Crect x='2' y='5' width='12' height='6' fill='%230F172A'/%3E%3Crect x='1' y='6' width='1' height='1' fill='%23312E81'/%3E%3Crect x='14' y='6' width='1' height='1' fill='%23312E81'/%3E%3Crect x='3' y='11' width='10' height='2' fill='%231E1B4B'/%3E%3Crect x='4' y='13' width='2' height='1' fill='%230F172A'/%3E%3Crect x='7' y='13' width='2' height='1' fill='%230F172A'/%3E%3Crect x='10' y='13' width='2' height='1' fill='%230F172A'/%3E%3Crect x='4' y='6' width='3' height='4' fill='%23FFFFFF'/%3E%3Crect x='9' y='6' width='3' height='4' fill='%23FFFFFF'/%3E%3Crect x='11' y='2' width='1' height='1' fill='%23F9A8D4'/%3E%3Crect x='12' y='1' width='1' height='1' fill='%23FDE047'/%3E%3C/svg%3E");
  filter: drop-shadow(0 4px 10px rgba(99, 102, 241, 0.48));
  animation:
    ls-soot-loop 4s ease-in-out infinite,
    ls-eyes-idle 14s steps(1, end) infinite;
}

@keyframes ls-soot-loop {
  0%, 100% { --ls-x: 0; --ls-y: 0; }
  50%      { --ls-x: calc(-3 * var(--ls-active)); --ls-y: calc(-1.5 * var(--ls-idle) - 3 * var(--ls-active)); }
}

@keyframes ls-eyes-idle {
  0%, 100% { background-position: 0px 0px, center bottom; }
  22%      { background-position: -1.4px 0px, center bottom; }
  27%      { background-position: 0px 0px, center bottom; }
  52%      { background-position: 1.2px -1.2px, center bottom; }
  58%      { background-position: 0px 0px, center bottom; }
  74%      { background-position: -1.2px 1.2px, center bottom; }
  79%      { background-position: 0px 0px, center bottom; }
  90%      { background-position: 1.3px 0px, center bottom; }
  94%      { background-position: 0px 0px, center bottom; }
}

@keyframes ls-eyes-typing {
  0%, 100% { background-position: 1.5px -1.3px, center bottom; }
  50%      { background-position: 1.7px -0.4px, center bottom; }
}

@keyframes ls-eyes-active {
  0%, 100% { background-position: 0.8px -0.8px, center bottom; }
  28%      { background-position: -1px -0.5px, center bottom; }
  56%      { background-position: 1.2px 0.6px, center bottom; }
  82%      { background-position: -0.4px -0.8px, center bottom; }
}

/* --------------------------------------------------------------------------
   TYPING STATE — gentle lift slightly above rim
   -------------------------------------------------------------------------- */
body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) {
  --ls-idle: 0;
  --ls-typing: 1;
  --ls-active: 0;
  --ls-flight: 0;
  transition:
    --ls-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-flight 0.3s ease-out;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled))::before {
  opacity: 0.68;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::before {
  translate: 0px -12px;
  background-size: 52px 56px, 22px 28px;
  filter: drop-shadow(0 5px 12px rgba(251, 191, 36, 0.52));
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::after {
  animation:
    ls-soot-loop 4s ease-in-out infinite,
    ls-eyes-typing 3.2s steps(1, end) infinite;
}

/* --------------------------------------------------------------------------
   ACTIVE STATE — calm levitation, distant lanterns, sakura petals & Torii rise
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]),
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) {
  --ls-idle: 0;
  --ls-typing: 0;
  --ls-active: 1;
  --ls-flight: 1;
  transition:
    --ls-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --ls-flight 0s;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::before {
  opacity: 0.96;
  background-image: radial-gradient(circle at 50% 50%, rgba(251, 191, 36, 0.28) 0%, rgba(249, 115, 22, 0.16) 28%, rgba(239, 68, 68, 0.08) 46%, transparent 66%);
}

/* Shrine Torii gate, pine trees & stone lantern rise smoothly out of the ground */
div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::after {
  opacity: 0.62;
  transform: translateY(0px);
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::before {
  translate: 0px -34px;
  background-size: 52px 56px, 24px 30px;
  filter: drop-shadow(0 10px 20px rgba(249, 115, 22, 0.65));
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::after {
  animation:
    ls-soot-loop 3.8s ease-in-out infinite,
    ls-eyes-active 6.4s steps(1, end) infinite;
}

/* Recolor composer stop square to Lantern Spirits amber */
.surface-composer-card [data-testid="input-cancel-button"] {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
  color: #F59E0B !important;
  filter: drop-shadow(0 0 6px rgba(245, 158, 11, 0.5));
}

.surface-composer-card [data-testid="input-cancel-button"] svg,
.surface-composer-card [data-testid="input-cancel-button"] svg rect,
.surface-composer-card [data-testid="input-cancel-button"] svg path {
  fill: #F59E0B !important;
  color: #F59E0B !important;
}

.surface-composer-card [data-testid="input-cancel-button"] > div,
.surface-composer-card [data-testid="input-cancel-button"] > span {
  background-color: #F59E0B !important;
  border: none !important;
  box-shadow: none !important;
}

@media (prefers-reduced-motion: reduce) {
  body::before,
  body::after,
  div:has(> .surface-composer-card)::before,
  div:has(> .surface-composer-card)::after,
  div:has(> .surface-composer-card) > :first-child::before,
  div:has(> .surface-composer-card) > :first-child::after {
    animation: none !important;
    transition-duration: 0.01ms !important;
  }
}
```

</details>

---

<br>

### 4. Spellcaster

![Spellcaster preview](./spellcaster/preview.gif)

A cozy pixel-witchcraft animation pairing a sentient wizard hat with a tiny black witch cat:

- **Idle** — wizard hat and blinking witch cat resting calmly beside the composer rim.
- **Typing** — hat lifts softly over a faintly illuminated arcane rune circle on the rim.
- **Active** — casts over pulsing golden-violet runes firing upward magic sparks while the witch cat floats in a calm figure-8 beside a bobbing potion flask.
- **Landing** — shimmering violet, gold, and emerald spell sparkles with a soft magical phase pulse teleport the hat back to the rim (no impact clouds).

#### Files
- [`spellcaster/spellcaster.css`](./spellcaster/spellcaster.css) — drop-in AGY Powertools theme CSS

#### How to Install (AGY Powertools)

1. Open **Antigravity → Powertools → Settings → General → Custom CSS**.
2. Create a new theme named **`Spellcaster`**.
3. Copy the CSS below (or paste the contents of [`spellcaster/spellcaster.css`](./spellcaster/spellcaster.css)) and save — it hot-reloads automatically in ~4 seconds with no restart.

**Direct file paths** (preserved across plugin updates):
- **macOS / Linux:** `~/.gemini/antigravity/plugin_data/agy-powertools/themes/spellcaster.css`
- **Windows:** `%USERPROFILE%\.gemini\antigravity\plugin_data\agy-powertools\themes\spellcaster.css`

*(Respects `prefers-reduced-motion: reduce` automatically.)*

#### Copy CSS

<details>
<summary>Click to expand full CSS (click the copy icon in the top-right of the code block)</summary>

```css
/* ==========================================================================
   Spellcaster — Antigravity composer pixel mascot animation

   States:
   - Idle:    sentient wizard hat & black witch cat resting calmly on rim
   - Typing:  hat lifts softly over a faintly illuminated rim rune circle
   - Active:  casts over pulsing runes firing magic sparks; witch cat floats
              in a calm figure-8 beside a bobbing emerald-violet potion flask
   - Landing: shimmering violet/gold/emerald spell sparkles & soft phase glow
              teleport the hat back to the rim (no impact clouds)

   Requires AGY Powertools: https://github.com/WhiteBr1ck/agy-powertools
   Repository: https://github.com/starseed-64/AGY-Animations
   ========================================================================== */

@property --sc-idle   { syntax: "<number>"; inherits: true; initial-value: 1; }
@property --sc-typing { syntax: "<number>"; inherits: true; initial-value: 0; }
@property --sc-active { syntax: "<number>"; inherits: true; initial-value: 0; }
@property --sc-flight { syntax: "<number>"; inherits: true; initial-value: 0; }

@property --sc-x  { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --sc-y  { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --sc-r  { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --sc-sx { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --sc-sy { syntax: "<number>"; inherits: false; initial-value: 0; }

/* Keep composer card & top queued message above backdrops with visible overflow */
.surface-composer-card,
div:has(> .surface-composer-card) > :first-child {
  position: relative !important;
  overflow: visible !important;
  z-index: 2;
}

div:has(> .surface-composer-card) {
  position: relative;
  --sc-idle: 1;
  --sc-typing: 0;
  --sc-active: 0;
  --sc-flight: 0;
  transition:
    --sc-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-flight 1.5s ease-out;
}

/* --------------------------------------------------------------------------
   ::before = Amethyst-gold glow orb + soft twinkling aura sparkles
   ::after  = Glowing pixel Arcane Rune Circle flat on composer rim under hat
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card)::before {
  content: "";
  position: absolute;
  right: -135px;
  bottom: calc(100% - 22px);
  width: 440px;
  height: 274px;
  z-index: 1;
  pointer-events: none;
  -webkit-mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  background-repeat: no-repeat;
  background-image: radial-gradient(circle at 50% 62%, rgba(168, 85, 247, 0.24) 0%, rgba(124, 58, 237, 0.14) 28%, rgba(52, 211, 153, 0.06) 46%, transparent 64%);
  opacity: 0.44;
  transition: opacity 0.9s ease;
}

div:has(> .surface-composer-card)::after {
  content: "";
  position: absolute;
  right: 26px;
  bottom: calc(100% - 5px);
  width: 80px;
  height: 22px;
  z-index: 7;
  pointer-events: none;
  image-rendering: pixelated;
  background-repeat: no-repeat;
  background-size: contain;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 28 8' shape-rendering='crispEdges'%3E%3Crect x='4' y='2' width='20' height='4' fill='%237C3AED' opacity='0.48'/%3E%3Crect x='2' y='3' width='24' height='2' fill='%23A855F7' opacity='0.78'/%3E%3Crect x='5' y='1' width='18' height='1' fill='%23FDE047'/%3E%3Crect x='5' y='6' width='18' height='1' fill='%23FDE047'/%3E%3Crect x='8' y='3' width='2' height='2' fill='%2334D399'/%3E%3Crect x='13' y='2' width='2' height='4' fill='%23FEF08A'/%3E%3Crect x='18' y='3' width='2' height='2' fill='%2334D399'/%3E%3C/svg%3E");
  opacity: 0;
  transform: scale(0.75);
  filter: drop-shadow(0 0 6px rgba(168, 85, 247, 0.55));
  transition:
    opacity 0.85s ease,
    transform 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    filter 0.8s ease;
}

/* --------------------------------------------------------------------------
   Whole-screen subtle arcane star motes & bobbing potion flask (Active only)
   -------------------------------------------------------------------------- */
body::before {
  content: "";
  position: fixed;
  right: 214px;
  bottom: 118px;
  width: 28px;
  height: 28px;
  z-index: 9;
  pointer-events: none;
  image-rendering: pixelated;
  opacity: 0;
  transition: opacity 0.9s ease;
  background-repeat: no-repeat;
  background-size: contain;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='6' y='1' width='4' height='2' fill='%2392400E'/%3E%3Crect x='5' y='3' width='6' height='1' fill='%23E9D5FF'/%3E%3Crect x='6' y='4' width='4' height='2' fill='%23E9D5FF'/%3E%3Crect x='4' y='6' width='8' height='2' fill='%23E9D5FF'/%3E%3Crect x='3' y='8' width='10' height='5' fill='%23A855F7'/%3E%3Crect x='4' y='9' width='8' height='4' fill='%2334D399'/%3E%3Crect x='5' y='8' width='2' height='2' fill='%23ECFEFF' opacity='0.7'/%3E%3C/svg%3E");
  animation: sc-potion-bob 3.8s ease-in-out infinite paused;
}

body::after {
  content: "";
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 10;
  pointer-events: none;
  opacity: 0;
  transition: opacity 1.05s ease;
  image-rendering: pixelated;
  -webkit-mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  background-repeat: repeat;
  background-size: 280px 244px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='280' height='244' viewBox='0 0 280 244'%3E%3Crect x='56' y='52' width='2' height='2' fill='%23FDE047' fill-opacity='0.42'/%3E%3Crect x='144' y='96' width='2' height='2' fill='%23E9D5FF' fill-opacity='0.38'/%3E%3Crect x='222' y='144' width='2' height='2' fill='%2334D399' fill-opacity='0.36'/%3E%3Crect x='98' y='192' width='2' height='2' fill='%23C084FC' fill-opacity='0.36'/%3E%3Crect x='248' y='44' width='1.8' height='1.8' fill='%23FACC15' fill-opacity='0.36'/%3E%3Crect x='176' y='212' width='1.8' height='1.8' fill='%23E9D5FF' fill-opacity='0.34'/%3E%3C/svg%3E");
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::before {
  opacity: 0.65;
  animation-play-state: running;
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::after {
  opacity: 0.62;
  animation: sc-aura-float 8.8s ease-in-out infinite;
}

@keyframes sc-potion-bob {
  0%, 100% { transform: translateY(0px) rotate(-3deg); }
  50%      { transform: translateY(-6px) rotate(3deg); }
}

@keyframes sc-aura-float {
  0%, 100% { transform: translate3d(0, 8px, 0); filter: brightness(0.88); }
  50%      { transform: translate3d(0, -8px, 0); filter: brightness(1.22); }
}

/* --------------------------------------------------------------------------
   Shared sprite setup (rides cleanly on top of queued messages too)
   ::before = Sentient Wizard Hat (52x56 center) + sparks + teleport sparkles
   ::after  = Black Witch Cat (31x32) + independent shifting pupil layer
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card) > :first-child::before,
div:has(> .surface-composer-card) > :first-child::after {
  content: "";
  position: absolute;
  z-index: 8;
  pointer-events: none;
  image-rendering: pixelated;
  backface-visibility: hidden;
  background-repeat: no-repeat;
}

div:has(> .surface-composer-card) > :first-child::before {
  /* Shimmering teleport sparkles ONLY show on Active -> Idle (--sc-flight: 1 -> 0) */
  --sc-land-in: clamp(0, (0.99 - var(--sc-flight)) / 0.2, 1);
  --sc-land-out: clamp(0, var(--sc-flight) / 0.72, 1);
  --sc-land: calc(var(--sc-land-in) * var(--sc-land-out));
  --sc-prog: calc(1 - var(--sc-flight));

  right: 32px; /* 68px canvas centered at right: 66px => 52px hat sits at right: 40px */
  bottom: calc(100% - 2px);
  width: 68px;
  height: 92px;
  transform-origin: center bottom;
  translate: 0px 0px;
  transform:
    translate3d(0px, calc(var(--sc-y) * 1px), 0)
    rotate(calc(var(--sc-r) * 1deg))
    scale(calc(1 + var(--sc-sx)), calc(1 + var(--sc-sy)));
  background-image:
    /* 1. Sentient Wizard Hat (16x16 crisp pixel art) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='9' y='1' width='3' height='1' fill='%23A78BFA'/%3E%3Crect x='7' y='2' width='4' height='2' fill='%237C3AED'/%3E%3Crect x='6' y='4' width='4' height='2' fill='%236D28D9'/%3E%3Crect x='5' y='6' width='6' height='2' fill='%235B21B6'/%3E%3Crect x='6' y='4' width='2' height='3' fill='%23A78BFA' opacity='0.5'/%3E%3Crect x='4' y='8' width='8' height='2' fill='%236D28D9'/%3E%3Crect x='4' y='9' width='8' height='2' fill='%23F59E0B'/%3E%3Crect x='7' y='9' width='2' height='2' fill='%23FDE047'/%3E%3Crect x='1' y='11' width='14' height='1' fill='%237C3AED'/%3E%3Crect x='0' y='12' width='16' height='2' fill='%235B21B6'/%3E%3Crect x='2' y='12' width='12' height='1' fill='%23A78BFA'/%3E%3Crect x='4' y='13' width='8' height='2' fill='%231E1B4B'/%3E%3Crect x='5' y='14' width='2' height='1' fill='%23FDE047'/%3E%3Crect x='9' y='14' width='2' height='1' fill='%23FDE047'/%3E%3C/svg%3E"),
    /* 2. Upward magic sparks above hat (Active) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 20 14' shape-rendering='crispEdges'%3E%3Crect x='3' y='8' width='2' height='2' fill='%23FDE047'/%3E%3Crect x='9' y='3' width='2' height='2' fill='%23E9D5FF'/%3E%3Crect x='15' y='6' width='2' height='2' fill='%2334D399'/%3E%3Crect x='6' y='1' width='1' height='3' fill='%23FACC15'/%3E%3Crect x='5' y='2' width='3' height='1' fill='%23FACC15'/%3E%3C/svg%3E"),
    /* 3. Teleport spell sparkles (ONLY visible during Active -> Idle) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 28 24' shape-rendering='crispEdges'%3E%3Crect x='4' y='11' width='1' height='5' fill='%23FDE047'/%3E%3Crect x='2' y='13' width='5' height='1' fill='%23FDE047'/%3E%3Crect x='22' y='8' width='1' height='5' fill='%23E9D5FF'/%3E%3Crect x='20' y='10' width='5' height='1' fill='%23E9D5FF'/%3E%3Crect x='13' y='2' width='1' height='5' fill='%2334D399'/%3E%3Crect x='11' y='4' width='5' height='1' fill='%2334D399'/%3E%3Crect x='8' y='17' width='2' height='2' fill='%23C084FC'/%3E%3Crect x='18' y='16' width='2' height='2' fill='%23FACC15'/%3E%3Crect x='10' y='7' width='1.5' height='1.5' fill='%23FFFFFF'/%3E%3Crect x='17' y='12' width='1.5' height='1.5' fill='%2334D399'/%3E%3Crect x='14' y='19' width='2' height='2' fill='%23E9D5FF'/%3E%3C/svg%3E");
  background-position:
    center bottom,
    center 14px,
    center calc(30px + var(--sc-prog) * 6px);
  background-size:
    52px 56px,
    0px 0px,
    calc(68px * var(--sc-land)) calc(62px * var(--sc-land));
  opacity: calc(1 - 0.36 * var(--sc-land));
  filter: drop-shadow(0 0 calc(8px + 10px * var(--sc-land)) rgba(168, 85, 247, calc(0.34 + 0.56 * var(--sc-land))));
  transition:
    translate 1.2s cubic-bezier(0.22, 1, 0.36, 1),
    filter 0.8s ease,
    background-size 0.5s ease-out;
  animation: sc-hat-loop 3.6s ease-in-out infinite;
}

@keyframes sc-hat-loop {
  0%, 100% {
    --sc-y: 0;
    --sc-r: calc(-2 * var(--sc-idle) - 3.5 * var(--sc-active));
    --sc-sx: calc(0.02 * var(--sc-active));
    --sc-sy: calc(-0.02 * var(--sc-active));
  }
  50% {
    --sc-y: calc(-5 * var(--sc-active));
    --sc-r: calc(1 * var(--sc-idle) + 3.5 * var(--sc-active));
    --sc-sx: calc(-0.02 * var(--sc-active));
    --sc-sy: calc(0.03 * var(--sc-active));
  }
}

@keyframes sc-sparks-up {
  0% {
    background-position:
      center bottom,
      center 26px,
      center calc(30px + var(--sc-prog) * 6px);
  }
  100% {
    background-position:
      center bottom,
      center 0px,
      center calc(30px + var(--sc-prog) * 6px);
  }
}

/* Companion: Black Witch Cat + independent shifting pupils */
div:has(> .surface-composer-card) > :first-child::after {
  right: 112px;
  bottom: calc(100% - 2px);
  width: 31px;
  height: 32px;
  transform-origin: center bottom;
  translate: 0px 0px;
  transform:
    translate3d(calc(var(--sc-x) * 1px), calc(var(--sc-y) * 1px), 0)
    rotate(calc(var(--sc-r) * 1deg));
  background-position: 0px 0px, center bottom;
  background-size: 31px 32px, 31px 32px;
  background-image:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='4' y='6' width='1' height='2' fill='%230F172A'/%3E%3Crect x='10' y='6' width='1' height='2' fill='%230F172A'/%3E%3C/svg%3E"),
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='3' y='2' width='2' height='2' fill='%230F172A'/%3E%3Crect x='10' y='2' width='2' height='2' fill='%230F172A'/%3E%3Crect x='4' y='3' width='1' height='1' fill='%23F472B6'/%3E%3Crect x='10' y='3' width='1' height='1' fill='%23F472B6'/%3E%3Crect x='3' y='4' width='9' height='4' fill='%231E1B4B'/%3E%3Crect x='4' y='8' width='7' height='1' fill='%23FACC15'/%3E%3Crect x='7' y='8' width='1' height='1' fill='%2334D399'/%3E%3Crect x='3' y='9' width='9' height='5' fill='%230F172A'/%3E%3Crect x='12' y='11' width='2' height='2' fill='%231E1B4B'/%3E%3Crect x='13' y='9' width='2' height='2' fill='%23312E81'/%3E%3Crect x='4' y='5' width='2' height='3' fill='%23FEF9C3'/%3E%3Crect x='9' y='5' width='2' height='3' fill='%23FEF9C3'/%3E%3C/svg%3E");
  filter: drop-shadow(0 5px 12px rgba(250, 204, 21, 0.5));
  transition: translate 1.15s cubic-bezier(0.22, 1, 0.36, 1), filter 0.85s ease;
  animation:
    sc-cat-loop 4.6s ease-in-out infinite,
    sc-eyes-idle 14s steps(1, end) infinite;
}

@keyframes sc-cat-loop {
  0%, 100% { --sc-x: 0;                     --sc-y: 0;                     --sc-r: calc(-4 * var(--sc-active)); }
  25%      { --sc-x: calc(8 * var(--sc-active));  --sc-y: calc(-5 * var(--sc-active)); --sc-r: calc(4 * var(--sc-active)); }
  50%      { --sc-x: 0;                     --sc-y: calc(-2 * var(--sc-active)); --sc-r: calc(-3 * var(--sc-active)); }
  75%      { --sc-x: calc(-8 * var(--sc-active)); --sc-y: calc(-6 * var(--sc-active)); --sc-r: calc(4 * var(--sc-active)); }
}

@keyframes sc-eyes-idle {
  0%, 100% { background-position: 0px 0px, center bottom; }
  22%      { background-position: -1.4px 0px, center bottom; }
  27%      { background-position: 0px 0px, center bottom; }
  52%      { background-position: 1.2px -1.2px, center bottom; }
  58%      { background-position: 0px 0px, center bottom; }
  74%      { background-position: -1.2px 1.2px, center bottom; }
  79%      { background-position: 0px 0px, center bottom; }
  90%      { background-position: 1.3px 0px, center bottom; }
  94%      { background-position: 0px 0px, center bottom; }
}

@keyframes sc-eyes-typing {
  0%, 100% { background-position: 1.5px -1.3px, center bottom; }
  50%      { background-position: 1.7px -0.4px, center bottom; }
}

@keyframes sc-eyes-active {
  0%, 100% { background-position: 0.8px -0.8px, center bottom; }
  28%      { background-position: -1px -0.5px, center bottom; }
  56%      { background-position: 1.2px 0.6px, center bottom; }
  82%      { background-position: -0.4px -0.8px, center bottom; }
}

/* --------------------------------------------------------------------------
   TYPING STATE — faint rune circle & subtle hat lift
   -------------------------------------------------------------------------- */
body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) {
  --sc-idle: 0;
  --sc-typing: 1;
  --sc-active: 0;
  --sc-flight: 0;
  transition:
    --sc-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-flight 0.3s ease-out;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled))::before {
  opacity: 0.68;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled))::after {
  opacity: 0.54;
  transform: scale(0.92);
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::before {
  translate: 0px -6px;
  filter: drop-shadow(0 5px 12px rgba(168, 85, 247, 0.56));
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::after {
  translate: 0px -2px;
  animation:
    sc-cat-loop 4.6s ease-in-out infinite,
    sc-eyes-typing 3.2s steps(1, end) infinite;
}

/* --------------------------------------------------------------------------
   ACTIVE STATE — rune casting & floating witch cat figure-8
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]),
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) {
  --sc-idle: 0;
  --sc-typing: 0;
  --sc-active: 1;
  --sc-flight: 1;
  transition:
    --sc-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-active 0.95s cubic-bezier(0.22, 1, 0.36, 1),
    --sc-flight 0s;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::before {
  opacity: 0.96;
  background-image: radial-gradient(circle at 50% 66%, rgba(168, 85, 247, 0.36) 0%, rgba(250, 204, 21, 0.14) 28%, rgba(52, 211, 153, 0.08) 48%, transparent 68%);
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::after {
  opacity: 0.96;
  transform: scale(1.06);
  filter: drop-shadow(0 0 12px rgba(250, 204, 21, 0.85));
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::before {
  translate: 0px -14px;
  background-size: 52px 56px, 44px 30px, 0px 0px;
  filter: drop-shadow(0 0 18px rgba(168, 85, 247, 0.78));
  animation:
    sc-hat-loop 3.2s ease-in-out infinite,
    sc-sparks-up 1.6s ease-out infinite;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::after {
  translate: 0px -18px;
  animation:
    sc-cat-loop 4.6s ease-in-out infinite,
    sc-eyes-active 6.4s steps(1, end) infinite;
}

/* Recolor composer stop square to Spellcaster violet */
.surface-composer-card [data-testid="input-cancel-button"] {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
  color: #A855F7 !important;
  filter: drop-shadow(0 0 6px rgba(168, 85, 247, 0.5));
}

.surface-composer-card [data-testid="input-cancel-button"] svg,
.surface-composer-card [data-testid="input-cancel-button"] svg rect,
.surface-composer-card [data-testid="input-cancel-button"] svg path {
  fill: #A855F7 !important;
  color: #A855F7 !important;
}

.surface-composer-card [data-testid="input-cancel-button"] > div,
.surface-composer-card [data-testid="input-cancel-button"] > span {
  background-color: #A855F7 !important;
  border: none !important;
  box-shadow: none !important;
}

@media (prefers-reduced-motion: reduce) {
  body::before,
  body::after,
  div:has(> .surface-composer-card)::before,
  div:has(> .surface-composer-card)::after,
  div:has(> .surface-composer-card) > :first-child::before,
  div:has(> .surface-composer-card) > :first-child::after {
    animation: none !important;
    transition-duration: 0.01ms !important;
  }
}
```

</details>

---

<br>

### 5. Cyber Drone

![Cyber Drone preview](./cyber-drone/preview.gif)

A retro synthwave hover-drone and mini holo-cube animation built around a pinned searchlight scanner:

- **Idle** — hover-drone and holo cube parked softly on the right composer dock.
- **Typing** — lifts smoothly and projects a narrow cyan searchlight beam rigidly pinned to the drone, pivoting subtly left and right.
- **Active** — smooth horizontal patrol with a sleeker pivoting searchlight cone, distant horizontal parallax stars reacting subtly to the drone (no vertical rain), and a fading striped synthwave sunset.
- **Landing** — beam and synthwave sun fade smoothly away as the drone touches down feather-soft with zero impact or shockwaves.

#### Files
- [`cyber-drone/cyber-drone.css`](./cyber-drone/cyber-drone.css) — drop-in AGY Powertools theme CSS

#### How to Install (AGY Powertools)

1. Open **Antigravity → Powertools → Settings → General → Custom CSS**.
2. Create a new theme named **`Cyber Drone`**.
3. Copy the CSS below (or paste the contents of [`cyber-drone/cyber-drone.css`](./cyber-drone/cyber-drone.css)) and save — it hot-reloads automatically in ~4 seconds with no restart.

**Direct file paths** (preserved across plugin updates):
- **macOS / Linux:** `~/.gemini/antigravity/plugin_data/agy-powertools/themes/cyber-drone.css`
- **Windows:** `%USERPROFILE%\.gemini\antigravity\plugin_data\agy-powertools\themes\cyber-drone.css`

*(Respects `prefers-reduced-motion: reduce` automatically.)*

#### Copy CSS

<details>
<summary>Click to expand full CSS (click the copy icon in the top-right of the code block)</summary>

```css
/* ==========================================================================
   Cyber Drone — Antigravity composer pixel mascot animation

   States:
   - Idle:    hover-drone & holo cube parked softly on the right composer dock
   - Typing:  lifts smoothly; narrow cyan searchlight beam pivots subtly left/right
              from a rigidly pinned emitter under the drone
   - Active:  smooth horizontal patrol with distant horizontal parallax stars
              (no vertical rain), sleek searchlight cone & fading synthwave sun
   - Landing: beam fades out; synthwave sun fades softly away; feather-soft
              touchdown with zero impact or shockwaves

   Requires AGY Powertools: https://github.com/WhiteBr1ck/agy-powertools
   Repository: https://github.com/starseed-64/AGY-Animations
   ========================================================================== */

@property --cd-idle   { syntax: "<number>"; inherits: true; initial-value: 1; }
@property --cd-typing { syntax: "<number>"; inherits: true; initial-value: 0; }
@property --cd-active { syntax: "<number>"; inherits: true; initial-value: 0; }
@property --cd-flight { syntax: "<number>"; inherits: true; initial-value: 0; }

@property --cd-x  { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --cd-y  { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --cd-r  { syntax: "<number>"; inherits: false; initial-value: 0; }
@property --cd-px { syntax: "<number>"; inherits: false; initial-value: 0; }

/* Keep composer card & top queued message above backdrops with visible overflow */
.surface-composer-card,
div:has(> .surface-composer-card) > :first-child {
  position: relative !important;
  overflow: visible !important;
  z-index: 2;
}

div:has(> .surface-composer-card) {
  position: relative;
  --cd-idle: 1;
  --cd-typing: 0;
  --cd-active: 0;
  --cd-flight: 0;
  transition:
    --cd-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-active 1.35s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-flight 1.25s ease-out;
}

/* --------------------------------------------------------------------------
   ::before = Synthwave magenta-cyan glow orb
   ::after  = Retro striped synthwave sunset sun (Active only, smooth fade!)
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card)::before {
  content: "";
  position: absolute;
  right: -135px;
  bottom: calc(100% - 22px);
  width: 440px;
  height: 274px;
  z-index: 1;
  pointer-events: none;
  -webkit-mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  mask-image: radial-gradient(ellipse 46% 46% at 50% 50%, rgba(0, 0, 0, 0.96) 0%, rgba(0, 0, 0, 0.5) 45%, rgba(0, 0, 0, 0.12) 74%, transparent 100%);
  background-repeat: no-repeat;
  background-image: radial-gradient(circle at 50% 64%, rgba(236, 72, 153, 0.2) 0%, rgba(139, 92, 246, 0.14) 28%, rgba(6, 182, 212, 0.08) 48%, transparent 66%);
  opacity: 0.42;
  transition: opacity 1.1s ease;
}

div:has(> .surface-composer-card)::after {
  content: "";
  position: absolute;
  right: 24px;
  bottom: calc(100% + 10px);
  width: 72px;
  height: 56px;
  z-index: 1;
  pointer-events: none;
  image-rendering: pixelated;
  background-repeat: no-repeat;
  background-size: contain;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 18 14' shape-rendering='crispEdges'%3E%3Crect x='5' y='1' width='8' height='2' fill='%23FDE047'/%3E%3Crect x='3' y='3' width='12' height='2' fill='%23FDE047'/%3E%3Crect x='2' y='5' width='14' height='2' fill='%23FB7185'/%3E%3Crect x='2' y='8' width='14' height='1' fill='%23EC4899'/%3E%3Crect x='3' y='10' width='12' height='1' fill='%23EC4899'/%3E%3Crect x='5' y='12' width='8' height='1' fill='%238B5CF6'/%3E%3C/svg%3E");
  opacity: 0;
  transform: translateY(8px) scale(0.95);
  transition:
    opacity 1.5s cubic-bezier(0.22, 1, 0.36, 1),
    transform 1.5s cubic-bezier(0.22, 1, 0.36, 1);
  animation: cd-sun-breathe 4.4s ease-in-out infinite;
}

/* Brightness-only breathe so ::after opacity/transform transitions are never interrupted */
@keyframes cd-sun-breathe {
  0%, 100% { filter: brightness(0.96); }
  50%      { filter: brightness(1.12); }
}

/* --------------------------------------------------------------------------
   Distant horizontal parallax stars reacting subtly to drone patrol
   (NO vertical falling rain!)
   -------------------------------------------------------------------------- */
body::before,
body::after {
  content: "";
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  pointer-events: none;
  opacity: 0;
  transition: opacity 1.15s ease;
  image-rendering: pixelated;
  -webkit-mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  mask-image: linear-gradient(to right, transparent 0px, transparent 220px, rgba(0, 0, 0, 0.45) 290px, #000 380px, #000 100%);
  background-repeat: repeat;
}

body::before {
  z-index: 9;
  background-size: 300px 244px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='244' viewBox='0 0 300 244'%3E%3Crect x='46' y='52' width='1.8' height='1.8' fill='%2322D3EE' fill-opacity='0.65'/%3E%3Crect x='114' y='92' width='1.6' height='1.6' fill='%23FFFFFF' fill-opacity='0.6'/%3E%3Crect x='168' y='44' width='2' height='2' fill='%23EC4899' fill-opacity='0.6'/%3E%3Crect x='224' y='118' width='1.8' height='1.8' fill='%23A5F3FC' fill-opacity='0.64'/%3E%3Crect x='276' y='68' width='1.6' height='1.6' fill='%23DDD6FE' fill-opacity='0.58'/%3E%3Crect x='82' y='158' width='1.5' height='1.5' fill='%23F472B6' fill-opacity='0.54'/%3E%3C/svg%3E");
  transform: translate3d(calc(var(--cd-px) * 1px), 0, 0);
  animation: cd-far-parallax-a 6.4s cubic-bezier(0.37, 0, 0.63, 1) infinite;
}

body::after {
  z-index: 10;
  background-size: 340px 244px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='340' height='244' viewBox='0 0 340 244'%3E%3Crect x='34' y='74' width='1.4' height='1.4' fill='%23E0F2FE' fill-opacity='0.5'/%3E%3Crect x='138' y='34' width='1.4' height='1.4' fill='%2322D3EE' fill-opacity='0.5'/%3E%3Crect x='198' y='132' width='1.5' height='1.5' fill='%23EC4899' fill-opacity='0.46'/%3E%3Crect x='262' y='88' width='1.4' height='1.4' fill='%23FFFFFF' fill-opacity='0.5'/%3E%3Crect x='314' y='46' width='1.5' height='1.5' fill='%23A5F3FC' fill-opacity='0.46'/%3E%3C/svg%3E");
  transform: translate3d(calc(var(--cd-px) * 1px), 0, 0);
  animation: cd-far-parallax-b 6.4s cubic-bezier(0.37, 0, 0.63, 1) infinite;
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::before {
  opacity: 0.56;
}

body:has(.surface-composer-card [data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])::after {
  opacity: 0.38;
}

@keyframes cd-far-parallax-a {
  0%   { --cd-px: 0; }
  25%  { --cd-px: 9; }
  50%  { --cd-px: 2; }
  75%  { --cd-px: -7; }
  100% { --cd-px: 0; }
}

@keyframes cd-far-parallax-b {
  0%   { --cd-px: 0; }
  25%  { --cd-px: 4.5; }
  50%  { --cd-px: 1; }
  75%  { --cd-px: -3.5; }
  100% { --cd-px: 0; }
}

/* --------------------------------------------------------------------------
   Shared sprite setup (rides cleanly on top of queued messages too)
   ::before = Hover-Drone Bot (52x56) + rigidly pinned pivoting scanner beam
   ::after  = Mini Holo Cube Buddy (31x32) + independent shifting pupil layer
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card) > :first-child::before,
div:has(> .surface-composer-card) > :first-child::after {
  content: "";
  position: absolute;
  z-index: 8;
  pointer-events: none;
  image-rendering: pixelated;
  backface-visibility: hidden;
  background-repeat: no-repeat;
}

div:has(> .surface-composer-card) > :first-child::before {
  right: 32px; /* 68px canvas centered at right: 66px => 52px drone sits at right: 40px */
  bottom: calc(100% - 46px);
  width: 68px;
  height: 100px;
  transform-origin: center 28px;
  translate: 0px 0px;
  transform:
    translate3d(calc(var(--cd-x) * 1px), calc(var(--cd-y) * 1px), 0)
    rotate(calc(var(--cd-r) * 1deg));
  background-image:
    /* 1. Retro Synth Hover-Drone Bot (16x16 crisp pixel art) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='7' y='0' width='2' height='2' fill='%23EC4899'/%3E%3Crect x='7' y='2' width='2' height='2' fill='%2364748B'/%3E%3Crect x='4' y='4' width='8' height='1' fill='%2322D3EE'/%3E%3Crect x='3' y='5' width='10' height='6' fill='%231E293B'/%3E%3Crect x='4' y='5' width='8' height='1' fill='%23334155'/%3E%3Crect x='1' y='6' width='2' height='4' fill='%23EC4899'/%3E%3Crect x='13' y='6' width='2' height='4' fill='%23EC4899'/%3E%3Crect x='0' y='7' width='1' height='2' fill='%23FB7185'/%3E%3Crect x='15' y='7' width='1' height='2' fill='%23FB7185'/%3E%3Crect x='4' y='6' width='8' height='3' fill='%230F172A'/%3E%3Crect x='5' y='7' width='2' height='1' fill='%2322D3EE'/%3E%3Crect x='9' y='7' width='2' height='1' fill='%2322D3EE'/%3E%3Crect x='3' y='10' width='10' height='1' fill='%23334155'/%3E%3Crect x='4' y='11' width='8' height='2' fill='%231E293B'/%3E%3Crect x='5' y='13' width='2' height='2' fill='%2306B6D4'/%3E%3Crect x='9' y='13' width='2' height='2' fill='%2306B6D4'/%3E%3C/svg%3E"),
    /* 2. Rigidly pinned searchlight scanner beam (rotates around exact emitter center (18, 0)) */
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 36 26' preserveAspectRatio='xMidYMin meet' shape-rendering='crispEdges'%3E%3Cg%3E%3CanimateTransform attributeName='transform' type='rotate' values='-6.5 18 0;6.5 18 0;-6.5 18 0' calcMode='spline' keySplines='0.45 0 0.55 1;0.45 0 0.55 1' dur='2.8s' repeatCount='indefinite'/%3E%3Crect x='15' y='0' width='6' height='3' fill='%23ECFEFF' opacity='0.9'/%3E%3Crect x='13' y='3' width='10' height='4' fill='%2322D3EE' opacity='0.58'/%3E%3Crect x='11' y='7' width='14' height='4' fill='%2306B6D4' opacity='0.4'/%3E%3Crect x='9' y='11' width='18' height='5' fill='%23EC4899' opacity='0.28'/%3E%3Crect x='7' y='16' width='22' height='4' fill='%2322D3EE' opacity='0.18'/%3E%3Crect x='6' y='20' width='24' height='2' fill='%2322D3EE' opacity='0.66'/%3E%3C/g%3E%3C/svg%3E");
  background-position:
    center 0px,
    center 48px;
  background-size:
    52px 56px,
    24px 0px;
  filter: drop-shadow(0 0 8px rgba(6, 182, 212, 0.34));
  transition:
    translate 1.25s cubic-bezier(0.22, 1, 0.36, 1),
    filter 0.85s ease,
    background-size 1.05s cubic-bezier(0.22, 1, 0.36, 1);
  animation: cd-drone-loop 6.4s cubic-bezier(0.37, 0, 0.63, 1) infinite;
}

@keyframes cd-drone-loop {
  0%   { --cd-x: 0;                                --cd-y: 0;                                                                   --cd-r: 0; }
  25%  { --cd-x: calc(-62 * var(--cd-active));     --cd-y: calc(-1.4 * var(--cd-idle) - 1.8 * var(--cd-typing) - 3 * var(--cd-active)); --cd-r: calc(-4 * var(--cd-active)); }
  50%  { --cd-x: calc(-14 * var(--cd-active));     --cd-y: calc(-1 * var(--cd-active));                                         --cd-r: calc(3.5 * var(--cd-active)); }
  75%  { --cd-x: calc(4 * var(--cd-active));       --cd-y: calc(-1.4 * var(--cd-idle) - 1.8 * var(--cd-typing) - 2 * var(--cd-active)); --cd-r: calc(2 * var(--cd-active)); }
  100% { --cd-x: 0;                                --cd-y: 0;                                                                   --cd-r: 0; }
}

/* Companion: Mini Holo Cube Buddy + independent shifting pupils */
div:has(> .surface-composer-card) > :first-child::after {
  right: 112px;
  bottom: calc(100% - 2px);
  width: 31px;
  height: 32px;
  transform-origin: center bottom;
  translate: 0px 0px;
  transform: translate3d(calc(var(--cd-x) * 1px), calc(var(--cd-y) * 1px), 0);
  background-position: 0px 0px, center bottom;
  background-size: 31px 32px, 31px 32px;
  background-image:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='5' y='6' width='2' height='2' fill='%230F172A'/%3E%3Crect x='10' y='6' width='2' height='2' fill='%230F172A'/%3E%3C/svg%3E"),
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect x='3' y='2' width='10' height='1' fill='%23EC4899'/%3E%3Crect x='2' y='3' width='12' height='10' fill='%230891B2'/%3E%3Crect x='3' y='3' width='10' height='9' fill='%2306B6D4'/%3E%3Crect x='3' y='3' width='3' height='2' fill='%23A5F3FC'/%3E%3Crect x='2' y='12' width='12' height='1' fill='%23EC4899'/%3E%3Crect x='2' y='3' width='1' height='9' fill='%2322D3EE'/%3E%3Crect x='13' y='3' width='1' height='9' fill='%238B5CF6'/%3E%3Crect x='4' y='5' width='3' height='4' fill='%23FFFFFF'/%3E%3Crect x='9' y='5' width='3' height='4' fill='%23FFFFFF'/%3E%3C/svg%3E");
  filter: drop-shadow(0 4px 10px rgba(34, 211, 238, 0.58));
  transition: translate 1.15s cubic-bezier(0.22, 1, 0.36, 1), filter 0.85s ease;
  animation:
    cd-cube-loop 6.4s cubic-bezier(0.37, 0, 0.63, 1) -0.4s infinite,
    cd-eyes-idle 14s steps(1, end) infinite;
}

@keyframes cd-cube-loop {
  0%   { --cd-x: 0;                                --cd-y: 0; }
  25%  { --cd-x: calc(-50 * var(--cd-active));     --cd-y: calc(-4 * var(--cd-active)); }
  50%  { --cd-x: calc(-8 * var(--cd-active));      --cd-y: calc(-1 * var(--cd-active)); }
  75%  { --cd-x: calc(6 * var(--cd-active));       --cd-y: calc(-3 * var(--cd-active)); }
  100% { --cd-x: 0;                                --cd-y: 0; }
}

@keyframes cd-eyes-idle {
  0%, 100% { background-position: 0px 0px, center bottom; }
  22%      { background-position: -1.4px 0px, center bottom; }
  27%      { background-position: 0px 0px, center bottom; }
  52%      { background-position: 1.2px -1.2px, center bottom; }
  58%      { background-position: 0px 0px, center bottom; }
  74%      { background-position: -1.2px 1.2px, center bottom; }
  79%      { background-position: 0px 0px, center bottom; }
  90%      { background-position: 1.3px 0px, center bottom; }
  94%      { background-position: 0px 0px, center bottom; }
}

@keyframes cd-eyes-typing {
  0%, 100% { background-position: 1.5px -1.3px, center bottom; }
  50%      { background-position: 1.7px -0.4px, center bottom; }
}

@keyframes cd-eyes-active {
  0%, 100% { background-position: 0.8px -0.8px, center bottom; }
  28%      { background-position: -1px -0.5px, center bottom; }
  56%      { background-position: 1.2px 0.6px, center bottom; }
  82%      { background-position: -0.4px -0.8px, center bottom; }
}

/* --------------------------------------------------------------------------
   TYPING STATE — lifts smoothly & projects narrow pivoting scanner beam
   -------------------------------------------------------------------------- */
body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) {
  --cd-idle: 0;
  --cd-typing: 1;
  --cd-active: 0;
  --cd-flight: 0;
  transition:
    --cd-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-active 1.35s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-flight 0.3s ease-out;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled))::before {
  opacity: 0.68;
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::before {
  translate: 0px -11px;
  background-size: 52px 56px, 34px 25px;
  filter: drop-shadow(0 5px 12px rgba(34, 211, 238, 0.58));
}

body:not(:has([data-testid="input-cancel-button"], [data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"])) div:has(> .surface-composer-card:first-child):has(textarea[placeholder]:not(:placeholder-shown), button[aria-label*="send" i]:not(:disabled), [data-testid*="send" i]:not(:disabled)) > :first-child::after {
  animation:
    cd-cube-loop 6.4s cubic-bezier(0.37, 0, 0.63, 1) -0.4s infinite,
    cd-eyes-typing 3.2s steps(1, end) infinite;
}

/* --------------------------------------------------------------------------
   ACTIVE STATE — smooth horizontal patrol, narrow search cone & fading sun
   -------------------------------------------------------------------------- */
div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]),
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) {
  --cd-idle: 0;
  --cd-typing: 0;
  --cd-active: 1;
  --cd-flight: 1;
  transition:
    --cd-idle 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-typing 0.9s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-active 1.35s cubic-bezier(0.22, 1, 0.36, 1),
    --cd-flight 0s;
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::before {
  opacity: 0.95;
  background-image: radial-gradient(circle at 50% 54%, rgba(236, 72, 153, 0.26) 0%, rgba(6, 182, 212, 0.18) 30%, rgba(139, 92, 246, 0.1) 50%, transparent 70%);
}

/* Synthwave sunset sun fades in smoothly ONLY during Active */
div:has(> .surface-composer-card):has([data-testid="input-cancel-button"])::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card)::after {
  opacity: 0.48;
  transform: translateY(0px) scale(1);
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::before,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::before {
  translate: 0px -18px;
  background-size: 52px 56px, 50px 36px;
  filter: drop-shadow(0 8px 18px rgba(236, 72, 153, 0.62));
}

div:has(> .surface-composer-card):has([data-testid="input-cancel-button"]) > :first-child::after,
body:has([data-agy-sb-running="true"][aria-current="page"], [data-agy-sb-running="true"] [aria-current="page"]) div:has(> .surface-composer-card) > :first-child::after {
  translate: 0px -12px;
  animation:
    cd-cube-loop 6.4s cubic-bezier(0.37, 0, 0.63, 1) -0.4s infinite,
    cd-eyes-active 6.4s steps(1, end) infinite;
}

/* Recolor composer stop square to Cyber Drone magenta */
.surface-composer-card [data-testid="input-cancel-button"] {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
  color: #EC4899 !important;
  filter: drop-shadow(0 0 6px rgba(236, 72, 153, 0.5));
}

.surface-composer-card [data-testid="input-cancel-button"] svg,
.surface-composer-card [data-testid="input-cancel-button"] svg rect,
.surface-composer-card [data-testid="input-cancel-button"] svg path {
  fill: #EC4899 !important;
  color: #EC4899 !important;
}

.surface-composer-card [data-testid="input-cancel-button"] > div,
.surface-composer-card [data-testid="input-cancel-button"] > span {
  background-color: #EC4899 !important;
  border: none !important;
  box-shadow: none !important;
}

@media (prefers-reduced-motion: reduce) {
  body::before,
  body::after,
  div:has(> .surface-composer-card)::before,
  div:has(> .surface-composer-card)::after,
  div:has(> .surface-composer-card) > :first-child::before,
  div:has(> .surface-composer-card) > :first-child::after {
    animation: none !important;
    transition-duration: 0.01ms !important;
  }
}
```

</details>
