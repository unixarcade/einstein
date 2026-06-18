<!--
RELATIVITY THEN / NOW README
Drop this README.md into the repository root beside index.html.
Keep assets/einstein-relativity-readme-card.svg in assets/ for the header card.
-->

<p align="center">
  <img src="assets/einstein-relativity-readme-card.svg" alt="Relativity Then and Now — animated science film" width="100%">
</p>

<h1 align="center">RELATIVITY // THEN AND NOW</h1>

<p align="center">
  <em>An animated public-science film from Einstein’s <strong>Relativity: The Special and General Theory</strong>, showing the original path and the century of confirmation that followed.</em>
</p>

<p align="center">
  <a href="./index.html"><img alt="Open the movie" src="https://img.shields.io/badge/open-the%20movie-e8c15a?style=for-the-badge&labelColor=040711"></a>
  <a href="https://www.gutenberg.org/ebooks/30155"><img alt="Project Gutenberg source" src="https://img.shields.io/badge/source-Project%20Gutenberg-77c7ff?style=for-the-badge&labelColor=040711"></a>
  <a href="https://luminosity.livejournal.com"><img alt="Archive" src="https://img.shields.io/badge/archive-luminosity.livejournal.com-af8cff?style=for-the-badge&labelColor=040711"></a>
  <a href="https://cash.app/$unixarcade"><img alt="Support" src="https://img.shields.io/badge/support-CashApp%20%24unixarcade-98ffbc?style=for-the-badge&labelColor=040711"></a>
</p>

<p align="center">
  <a href="#enter-the-film">Enter</a> ·
  <a href="#what-this-is">What this is</a> ·
  <a href="#then--now-map">Then / Now</a> ·
  <a href="#math-spoken-and-seen">Math</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#source--reference-trail">Sources</a> ·
  <a href="#support-the-work">Support</a>
</p>

---

> [!IMPORTANT]
> This repository contains a single-page animated science film. It preserves Einstein’s public teaching arc as the **THEN** layer, then overlays the **NOW** layer: later confirmations, modern instruments, and the living technological consequences of relativity.

## Enter the film

Open the movie in a browser:

```text
index.html
```

For GitHub Pages, place `index.html`, `README.md`, and the `assets/` folder in the repository root, then enable Pages from repository settings.

## What this is

**Relativity // Then and Now** is a web-based science film built from the public-domain Project Gutenberg text of Albert Einstein’s *Relativity: The Special and General Theory*.

It is not a replacement for the book. It is a luminous doorway into it.

The film moves through Einstein’s original conceptual sequence:

- reference bodies and coordinate systems
- the train and the embankment
- the light-speed dilemma
- simultaneity breaking open
- Lorentz transformation
- moving rods and moving clocks
- velocity addition and Fizeau
- mass-energy equivalence
- equivalence of inertial and gravitational mass
- gravitational bending of light
- Mercury’s perihelion
- Minkowski spacetime
- Gaussian coordinates
- finite / unbounded cosmic geometry

Then it shows what came after:

- GPS clock corrections
- atomic-clock tests of relativity
- gravitational-wave astronomy
- black-hole shadow imaging
- modern relativistic cosmology

## Then / Now map

```mermaid
flowchart TB
  A[Einstein's public book] --> B[Special Relativity]
  A --> C[General Relativity]
  A --> D[Cosmos as a whole]

  B --> B1[Reference bodies]
  B --> B2[Relativity of simultaneity]
  B --> B3[Lorentz transformation]
  B --> B4[Moving rods and clocks]
  B --> B5[Mass and energy]

  C --> C1[Equivalence principle]
  C --> C2[Gravity bends light]
  C --> C3[Mercury's orbit]
  C --> C4[Gaussian coordinates]

  D --> D1[Finite / unbounded worlds]
  D --> D2[Curved spacetime]
  D --> D3[Modern cosmology]

  B3 --> N1[particle physics]
  B4 --> N2[GPS and atomic clocks]
  C2 --> N3[gravitational lensing]
  C3 --> N4[precision solar-system tests]
  C4 --> N5[numerical relativity]
  D2 --> N6[LIGO / gravitational waves]
  D2 --> N7[black-hole imaging]
```

## Core film structure

| Film scene | THEN: Einstein’s path | NOW: what the world learned |
|---|---|---|
| The Door Opens | Relativity written for the public reader. | The theory became part of ordinary technology and modern astronomy. |
| Reference Bodies | Motion only has meaning relative to a chosen body of reference. | Frames, coordinates, and observables still structure modern physics. |
| The Light Dilemma | Light refuses the simple classical addition of velocities. | The speed of light becomes a spacetime invariant. |
| Simultaneity Splits | Events simultaneous in one frame need not be simultaneous in another. | High-precision timing makes relativity practical. |
| Lorentz Transformation | Space and time mix between moving frames. | Lorentz symmetry underlies modern field theory. |
| Moving Rods, Moving Clocks | Length contraction and time dilation appear. | Atomic clocks directly measure relativistic time shifts. |
| Velocity Addition | `W = v + w` gives way to relativistic velocity composition. | Particle accelerators and high-speed systems obey the relativistic rule. |
| Mass and Energy | Conservation of mass and energy become one structure. | Nuclear physics, stars, and particle reactions make it physical. |
| Equivalence | Inertial and gravitational mass point toward general relativity. | Precision tests continue to probe this principle. |
| Gravity Bends Light | Light curves in a gravitational field. | Lensing and black-hole imaging make the curvature visible. |
| Mercury’s Orbit | General relativity explains Mercury’s extra precession. | Solar-system tests became precision evidence. |
| Spacetime Interval | Minkowski makes the world four-dimensional. | Spacetime geometry becomes the language of modern relativity. |
| Gaussian Coordinates | General covariance replaces rigid reference bodies. | Curved spacetime is modeled by flexible coordinates and metrics. |
| GPS in the Street | Clocks change with motion and gravity. | Navigation systems must correct relativistic clock behavior. |
| Gravitational Waves | Gravity is not instant action at a distance. | LIGO opened gravitational-wave astronomy. |
| Black Hole Shadows | Matter determines the geometry of space. | The Event Horizon Telescope imaged horizon-scale structure. |

## Math, spoken and seen

The film treats equations as cinematic objects and as audible language.

```mermaid
sequenceDiagram
  participant S as Scene
  participant M as Math Card
  participant T as TTS Voice
  participant A as Animation
  S->>M: display equation
  M->>A: glow / shimmer / transform
  S->>T: speak visible title + caption
  M->>T: speak equation in human words
  T->>S: advance when narration ends
```

Key equations shown and spoken:

| Concept | Equation |
|---|---|
| Lorentz factor | `γ = 1 / sqrt(1 - v²/c²)` |
| Lorentz position transform | `x′ = γ(x - vt)` |
| Lorentz time transform | `t′ = γ(t - vx/c²)` |
| Relativistic interval | `ds² = dx² + dy² + dz² - c²dt²` |
| Mass-energy equivalence | `E = mc²` |
| Relativistic velocity addition | `W = (v + w) / (1 + vw/c²)` |
| Gravitational light deflection | `α ≈ 4GM/(c²b)` |
| Schwarzschild radius | `rₛ = 2GM/c²` |

> [!TIP]
> The math is intentionally readable: screen formula first, spoken formula second, animation third. The viewer should be able to see it, hear it, and feel why it matters.

## Sound design

The score is inspired by Einstein’s violin.

It uses WebAudio to generate:

- bowed-string harmonic layers
- soft vibrato
- tremolo shimmer
- chamber-drone foundations
- pizzicato-style scene tones
- larger swells for gravitational waves, black holes, and cosmic expansion

> [!NOTE]
> Browsers often block audio until the first click/tap. Press **BEGIN** or **SOUND** once to unlock the instrument.

## Controls

| Action | Control |
|---|---|
| Begin / unlock sound and voice | click **BEGIN** |
| Play / pause | <kbd>Space</kbd> or **PLAY** |
| Previous / next scene | <kbd>←</kbd> / <kbd>→</kbd> |
| Open index | <kbd>I</kbd> or **INDEX** |
| Voice narration | **VOICE** |
| Sound / violin-inspired score | <kbd>M</kbd> or **SOUND** |
| Project Gutenberg source | **GUTENBERG** |
| LiveJournal archive | **ARCHIVE** |
| Support | **CASHAPP** |

## Source / reference trail

### Primary text

- **Albert Einstein** — *Relativity: The Special and General Theory*  
  Project Gutenberg eBook #30155: <https://www.gutenberg.org/ebooks/30155>

### Modern confirmation trail

- **GPS and relativity** — NASA: <https://www.nasa.gov/image-article/einsteins-theory-of-relativity-critical-gps-seen-distant-stars/>
- **Optical clocks and relativity** — NIST: <https://www.nist.gov/publications/relativity-and-optical-clocks>
- **Gravitational waves** — LIGO: <https://www.ligo.caltech.edu/news/ligo20160211>
- **First black-hole image** — NASA / EHT: <https://science.nasa.gov/resource/first-image-of-a-black-hole/>

<details>
<summary><strong>Scene spine</strong></summary>

1. The Door Opens  
2. Reference Bodies  
3. The Light Dilemma  
4. Simultaneity Splits  
5. Lorentz Transformation  
6. Moving Rods, Moving Clocks  
7. Velocity Addition  
8. Mass and Energy  
9. Equivalence  
10. Gravity Bends Light  
11. Mercury’s Orbit  
12. Spacetime Interval  
13. Gaussian Coordinates  
14. Clocks Become Instruments  
15. GPS: Relativity in the Street  
16. Gravitational Waves  
17. Black Hole Shadows  
18. The Universe as a Whole  
19. Then / Now Instrument

</details>

## Repository structure

```text
.
├── index.html                              # the animated science movie
├── README.md                               # this file
└── assets/
    └── einstein-relativity-readme-card.svg # README header card
```

## Use it

- Watch it as a science film.
- Use it as a lecture opener.
- Send it to someone afraid of the math.
- Fork it into a teaching artifact.
- Compare the source text to the modern confirmation layer.
- Let the public see the theory move.

## Support the work

Created by **Luminosity / Matthew Kowalski**.

- Archive: <https://luminosity.livejournal.com>
- Support: <https://cash.app/$unixarcade>

---

<p align="center">
  <strong>THEN:</strong> the train, the clock, the ray of light.<br>
  <strong>NOW:</strong> satellites, interferometers, black-hole shadows, spacetime ringing.<br><br>
  <em>Public science should be beautiful enough to enter and exact enough to survive.</em>
</p>
