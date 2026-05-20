# Animated Component Library

Drop-in components for slides. Each one is **animated** and **low-text**. Pick
the component that fits the idea — never a paragraph. Use at least one per slide.

All components use the `:root` tokens from `deck-template.md` (`--accent`,
`--bg`, `--surface`, `--ink`, `--muted`, `--line`). They inherit the brand
automatically.

Animations trigger when a slide gets `.visible` (added by the controller on
scroll). Looping animations run continuously while the slide is in view.

---

## 1. Count-up metric row

Big numbers that count from 0 on entry. Units stay separate from digits.

```html
<div class="metric-row reveal">
  <div class="metric">
    <span class="big-num"><span data-count="75">0</span><span class="unit">%</span></span>
    <span class="metric-lbl">conversion lift</span>
  </div>
  <div class="metric-sep"></div>
  <div class="metric">
    <span class="big-num"><span data-count="30">0</span><span class="unit">min</span></span>
    <span class="metric-lbl">saved per task</span>
  </div>
  <div class="metric-sep"></div>
  <div class="metric">
    <span class="big-num"><span data-count="10">0</span><span class="unit">x</span></span>
    <span class="metric-lbl">faster output</span>
  </div>
</div>
```

```css
.metric-row{display:flex;justify-content:center;gap:clamp(1rem,4vw,3.5rem);
  flex-wrap:wrap;align-items:center;}
.metric{display:flex;flex-direction:column;align-items:center;gap:.3rem;text-align:center;}
.metric-sep{width:1px;align-self:stretch;background:var(--line);}
.big-num{font-size:clamp(2.8rem,8vw,6rem);font-weight:900;letter-spacing:-.05em;
  line-height:.9;font-variant-numeric:tabular-nums;
  background:linear-gradient(135deg,var(--accent),var(--accent-2));
  -webkit-background-clip:text;background-clip:text;
  -webkit-text-fill-color:transparent;color:transparent;}
.big-num .unit{font-size:.42em;font-weight:700;margin-left:.04em;}
.metric-lbl{font-family:var(--font-mono);font-size:var(--small-size);
  color:var(--muted);max-width:13ch;line-height:1.3;}
```

---

## 2. Flow / pipeline (steps with a traveling pulse)

Horizontal steps. Arrows carry an animated dash. Steps glow in sequence.

```html
<div class="pipe stagger">
  <div class="pipe-step"><div class="pn">1</div><h4>Find</h4><p>auto search</p></div>
  <div class="pipe-arrow"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
    stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></div>
  <div class="pipe-step"><div class="pn">2</div><h4>Build</h4><p>per item</p></div>
  <div class="pipe-arrow"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
    stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></div>
  <div class="pipe-step"><div class="pn">3</div><h4>Ship</h4><p>done</p></div>
</div>
```

```css
.pipe{display:flex;align-items:stretch;gap:clamp(.4rem,1.2vw,.9rem);
  width:100%;max-width:min(94vw,980px);}
.pipe-step{flex:1;background:var(--surface);border:1px solid var(--line);
  border-radius:clamp(.6rem,1.2vw,.95rem);
  padding:clamp(.7rem,1.6vw,1.1rem) clamp(.5rem,1vw,.85rem);
  display:flex;flex-direction:column;gap:.3rem;position:relative;min-width:0;}
.pipe-step .pn{font-family:var(--font-mono);font-size:.66rem;font-weight:700;
  color:#fff;background:var(--accent);width:1.5rem;height:1.5rem;
  border-radius:.4em;display:flex;align-items:center;justify-content:center;}
.pipe-step h4{font-size:clamp(.8rem,1.4vw,1.05rem);font-weight:700;}
.pipe-step p{font-size:clamp(.62rem,1vw,.78rem);color:var(--muted);}
.pipe-arrow{display:flex;align-items:center;color:var(--accent);flex-shrink:0;}
.pipe-arrow svg{width:clamp(.9rem,1.7vw,1.3rem);}
.pipe-arrow svg path{stroke-dasharray:6 6;}
.slide.visible .pipe-arrow svg path{animation:flow 1.1s linear infinite;}
@keyframes flow{to{stroke-dashoffset:-24;}}
/* steps glow in sequence — glow on ::before so it never blocks entry anim */
.pipe-step::before{content:"";position:absolute;inset:0;border-radius:inherit;
  border:1.5px solid transparent;opacity:0;pointer-events:none;}
.slide.visible .pipe-step::before{animation:stepGlow 5s ease-in-out infinite;}
.slide.visible .pipe-step:nth-child(1)::before{animation-delay:0s;}
.slide.visible .pipe-step:nth-child(3)::before{animation-delay:.7s;}
.slide.visible .pipe-step:nth-child(5)::before{animation-delay:1.4s;}
@keyframes stepGlow{0%,82%,100%{opacity:0;}
  88%,94%{opacity:1;border-color:var(--accent);
  box-shadow:0 0 24px color-mix(in srgb,var(--accent) 35%,transparent);}}
```

---

## 3. Hub flow (core engine + capability cards + traveling beam)

A glowing core pushes work down a beam into a 2x2 of cards. High-impact hero
diagram.

```html
<div class="hub reveal">
  <div class="hub-core">
    <div class="hub-glow"></div>
    <div class="hub-disc">
      <svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2"
        stroke-linecap="round"><path d="M5 19V8M12 19V4M19 19v-7"/></svg>
    </div>
    <span class="hub-label">engine</span>
  </div>
  <div class="hub-beam">
    <span class="hub-pulse"></span>
    <span class="hub-pulse" style="animation-delay:.9s;"></span>
    <span class="hub-pulse" style="animation-delay:1.8s;"></span>
  </div>
  <div class="hub-grid">
    <div class="hub-card"><div class="hc-ico"><!-- svg --></div>
      <div><b>Does A</b><span>note</span></div></div>
    <div class="hub-card"><div class="hc-ico"><!-- svg --></div>
      <div><b>Does B</b><span>note</span></div></div>
    <div class="hub-card"><div class="hc-ico"><!-- svg --></div>
      <div><b>Does C</b><span>note</span></div></div>
    <div class="hub-card"><div class="hc-ico"><!-- svg --></div>
      <div><b>Does D</b><span>note</span></div></div>
  </div>
</div>
```

```css
.hub{display:flex;align-items:center;justify-content:center;
  gap:clamp(.4rem,1.5vw,1.2rem);width:100%;max-width:min(94vw,1000px);}
.hub-core{position:relative;flex-shrink:0;display:flex;flex-direction:column;
  align-items:center;gap:.5rem;}
.hub-glow{position:absolute;top:50%;left:50%;transform:translate(-50%,-55%);
  width:clamp(8rem,16vw,12rem);height:clamp(8rem,16vw,12rem);border-radius:50%;
  pointer-events:none;
  background:radial-gradient(circle,color-mix(in srgb,var(--accent) 45%,transparent) 0%,transparent 70%);}
.slide.visible .hub-glow{animation:hubGlow 3s ease-in-out infinite;}
@keyframes hubGlow{0%,100%{opacity:.5;transform:translate(-50%,-55%) scale(.9);}
  50%{opacity:1;transform:translate(-50%,-55%) scale(1.15);}}
.hub-disc{position:relative;z-index:2;
  width:clamp(4.4rem,9vw,6.4rem);height:clamp(4.4rem,9vw,6.4rem);border-radius:50%;
  background:radial-gradient(circle at 35% 30%,var(--accent),
    color-mix(in srgb,var(--accent) 55%,#000));
  display:flex;align-items:center;justify-content:center;
  box-shadow:0 0 40px color-mix(in srgb,var(--accent) 60%,transparent);}
.hub-disc svg{width:42%;height:42%;}
.slide.visible .hub-disc{animation:hubBob 3s ease-in-out infinite;}
@keyframes hubBob{0%,100%{transform:translateY(0) scale(1);}
  50%{transform:translateY(-6px) scale(1.05);}}
.hub-disc::before,.hub-disc::after{content:"";position:absolute;inset:0;
  border-radius:50%;border:1.5px solid var(--accent);}
.slide.visible .hub-disc::before{animation:hubRipple 2.6s ease-out infinite;}
.slide.visible .hub-disc::after{animation:hubRipple 2.6s ease-out infinite 1.3s;}
@keyframes hubRipple{0%{opacity:.7;transform:scale(1);}
  100%{opacity:0;transform:scale(2.1);}}
.hub-label{position:relative;z-index:2;font-family:var(--font-mono);
  font-size:clamp(.6rem,1.2vw,.82rem);color:var(--accent);}
.hub-beam{position:relative;flex-shrink:0;width:clamp(2.2rem,7vw,5rem);height:3px;
  background:linear-gradient(90deg,var(--accent),transparent);border-radius:2px;}
.hub-pulse{position:absolute;top:50%;left:0;transform:translateY(-50%);
  width:.7rem;height:.7rem;border-radius:50%;background:var(--accent-2);
  box-shadow:0 0 12px var(--accent-2);}
.slide.visible .hub-pulse{animation:beam 2.7s linear infinite;}
@keyframes beam{0%{left:0;opacity:0;transform:translateY(-50%) scale(.5);}
  12%{opacity:1;transform:translateY(-50%) scale(1);}
  88%{opacity:1;transform:translateY(-50%) scale(1);}
  100%{left:100%;opacity:0;transform:translateY(-50%) scale(.5);}}
.hub-grid{display:grid;grid-template-columns:1fr 1fr;
  gap:clamp(.5rem,1.6vw,1rem);flex:1;min-width:0;}
.hub-card{display:flex;align-items:center;gap:.7rem;background:var(--surface);
  border:1px solid var(--line);border-radius:clamp(.7rem,1.4vw,1.05rem);
  padding:clamp(.7rem,1.7vw,1.15rem);position:relative;overflow:hidden;}
.hub-card::before{content:"";position:absolute;left:0;top:0;bottom:0;width:3px;
  background:var(--accent);}
.hub-card b{font-size:clamp(.82rem,1.5vw,1.05rem);font-weight:700;display:block;}
.hub-card span{font-family:var(--font-mono);font-size:.62rem;color:var(--muted);}
.hc-ico{width:clamp(2.1rem,4vw,2.9rem);height:clamp(2.1rem,4vw,2.9rem);
  border-radius:.6em;flex-shrink:0;display:flex;align-items:center;
  justify-content:center;background:color-mix(in srgb,var(--accent) 18%,transparent);
  color:var(--accent);}
.hc-ico svg{width:55%;height:55%;}
.slide.visible .hub-card{opacity:0;transform:translateX(-26px) scale(.92);
  animation:cardIn .6s var(--ease) forwards;}
.slide.visible .hub-card:nth-child(1){animation-delay:.35s;}
.slide.visible .hub-card:nth-child(2){animation-delay:.6s;}
.slide.visible .hub-card:nth-child(3){animation-delay:.85s;}
.slide.visible .hub-card:nth-child(4){animation-delay:1.1s;}
@keyframes cardIn{to{opacity:1;transform:translateX(0) scale(1);}}
```

---

## 4. Icon pods (icon + 1-3 word label)

Minimal feature row. No body text.

```html
<div class="pod-row stagger">
  <div class="pod"><div class="pod-disc"><!-- svg --></div><b>Fast</b></div>
  <div class="pod"><div class="pod-disc"><!-- svg --></div><b>Simple</b></div>
  <div class="pod"><div class="pod-disc"><!-- svg --></div><b>Open</b></div>
</div>
```

```css
.pod-row{display:flex;justify-content:center;gap:clamp(.6rem,2.4vw,2rem);
  flex-wrap:wrap;}
.pod{display:flex;flex-direction:column;align-items:center;gap:.6rem;
  width:clamp(7rem,15vw,11rem);}
.pod-disc{width:clamp(3.4rem,7vw,5.2rem);height:clamp(3.4rem,7vw,5.2rem);
  border-radius:clamp(1rem,2vw,1.5rem);display:flex;align-items:center;
  justify-content:center;border:1px solid var(--line);
  background:color-mix(in srgb,var(--accent) 12%,transparent);color:var(--accent);}
.pod-disc svg{width:46%;height:46%;}
.pod b{font-size:clamp(.85rem,1.5vw,1.1rem);font-weight:700;text-align:center;}
.slide.visible .pod-disc{animation:podFloat 4s ease-in-out infinite;}
.slide.visible .pod:nth-child(2) .pod-disc{animation-delay:1s;}
.slide.visible .pod:nth-child(3) .pod-disc{animation-delay:2s;}
@keyframes podFloat{0%,100%{border-color:var(--line);transform:translateY(0);}
  50%{border-color:var(--accent);transform:translateY(-5px);
  box-shadow:0 10px 26px color-mix(in srgb,var(--accent) 28%,transparent);}}
```

---

## 5. Comparison cards (before / after)

Two cards with a connector. One dim, one highlighted.

```html
<div class="vs reveal">
  <div class="vs-card dim">
    <div class="vs-stamp bad">OLD</div>
    <b>Manual way</b><span>slow, error-prone</span>
  </div>
  <div class="vs-mid"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
    stroke-width="2.6" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></div>
  <div class="vs-card lit">
    <div class="vs-stamp good">NEW</div>
    <b>Automated</b><span>fast, reliable</span>
  </div>
</div>
```

```css
.vs{display:grid;grid-template-columns:1fr auto 1fr;
  gap:clamp(.6rem,2.4vw,2rem);align-items:center;width:100%;
  max-width:min(92vw,840px);}
.vs-card{border-radius:clamp(.9rem,1.8vw,1.4rem);
  padding:clamp(1rem,2.8vw,2.2rem);display:flex;flex-direction:column;
  align-items:center;gap:.5rem;text-align:center;border:1px solid var(--line);
  position:relative;}
.vs-card.dim{background:var(--surface);opacity:.78;}
.vs-card.lit{background:var(--surface-2);border-color:var(--accent);
  box-shadow:0 0 36px color-mix(in srgb,var(--accent) 22%,transparent);}
.vs-card b{font-size:clamp(.95rem,1.8vw,1.3rem);font-weight:800;}
.vs-card span{font-family:var(--font-mono);font-size:.66rem;color:var(--muted);}
.vs-stamp{font-weight:900;font-size:clamp(.65rem,1.4vw,.95rem);
  padding:.15em .55em;border-radius:.3em;transform:rotate(-10deg);}
.vs-stamp.bad{background:var(--muted);color:var(--bg);}
.vs-stamp.good{background:var(--accent);color:#fff;}
.vs-mid{width:clamp(2.4rem,5vw,3.4rem);height:clamp(2.4rem,5vw,3.4rem);
  border-radius:50%;background:var(--surface);border:1px solid var(--line);
  display:flex;align-items:center;justify-content:center;color:var(--accent);}
.vs-mid svg{width:48%;}
.slide.visible .vs-card.lit{animation:vsPulse 3s ease-in-out infinite;}
@keyframes vsPulse{0%,100%{box-shadow:0 0 36px color-mix(in srgb,var(--accent) 22%,transparent);}
  50%{box-shadow:0 0 52px color-mix(in srgb,var(--accent) 40%,transparent);}}
```

---

## 6. Browser mockup (UI walkthrough)

A fake browser window with field rows and checkmarks. Good for product demos.

```html
<div class="browser stagger">
  <div class="b-bar">
    <div class="b-dots"><i style="background:#ff5f57"></i>
      <i style="background:#febc2e"></i><i style="background:#28c840"></i></div>
    <div class="b-url">app.example.com</div>
  </div>
  <div class="b-body">
    <div class="b-row"><div class="b-ico"><!-- svg --></div>
      <div class="b-txt"><b>Step one</b><span>detail</span></div>
      <div class="b-check"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
        stroke-width="3" stroke-linecap="round"><path d="m20 6-11 11-5-5"/></svg></div></div>
    <!-- repeat .b-row -->
  </div>
</div>
```

```css
.browser{border-radius:clamp(.7rem,1.4vw,1.1rem);overflow:hidden;
  border:1px solid var(--line);background:var(--surface);
  box-shadow:0 30px 70px rgba(0,0,0,.18);width:100%;max-width:min(90vw,640px);}
.b-bar{display:flex;align-items:center;gap:.5rem;padding:.6rem .85rem;
  background:var(--surface-2);border-bottom:1px solid var(--line);}
.b-dots{display:flex;gap:.35rem;}
.b-dots i{width:.62rem;height:.62rem;border-radius:50%;display:block;}
.b-url{flex:1;background:var(--bg);border:1px solid var(--line);
  border-radius:999px;padding:.3rem .8rem;font-family:var(--font-mono);
  font-size:.66rem;color:var(--muted);}
.b-body{padding:clamp(.85rem,2vw,1.4rem);display:flex;flex-direction:column;gap:.6rem;}
.b-row{display:flex;align-items:center;gap:.7rem;background:var(--bg);
  border:1px solid var(--line);border-radius:.6em;padding:.55rem .8rem;}
.b-ico{width:1.7rem;height:1.7rem;border-radius:.4em;flex-shrink:0;
  display:flex;align-items:center;justify-content:center;
  background:color-mix(in srgb,var(--accent) 20%,transparent);color:var(--accent);}
.b-ico svg{width:55%;}
.b-txt{flex:1;min-width:0;}
.b-txt b{font-size:var(--small-size);font-weight:600;display:block;}
.b-txt span{font-family:var(--font-mono);font-size:.6rem;color:var(--muted);}
.b-check{width:1.4rem;height:1.4rem;border-radius:50%;flex-shrink:0;
  background:color-mix(in srgb,var(--accent) 20%,transparent);color:var(--accent);
  display:flex;align-items:center;justify-content:center;}
.b-check svg{width:60%;}
.slide.visible .b-row{opacity:0;transform:translateX(-20px);
  animation:cardIn .5s var(--ease) forwards;}
.slide.visible .b-row:nth-child(1){animation-delay:.3s;}
.slide.visible .b-row:nth-child(2){animation-delay:.5s;}
.slide.visible .b-row:nth-child(3){animation-delay:.7s;}
.slide.visible .b-row:nth-child(4){animation-delay:.9s;}
```

---

## 7. Timeline (segmented progress)

Phases as segments. Each fills in on entry. Last segment is the payoff.

```html
<div class="timeline reveal">
  <div class="tl-seg s1"><span class="tl-day">DAY 1</span><span class="tl-txt">Start</span></div>
  <div class="tl-seg s2"><span class="tl-day">DAY 2-4</span><span class="tl-txt">Build</span></div>
  <div class="tl-seg win"><span class="tl-day">DAY 5</span><span class="tl-txt">Launch</span></div>
</div>
```

```css
.timeline{display:flex;width:100%;max-width:min(92vw,820px);
  border-radius:999px;overflow:hidden;border:1px solid var(--line);
  height:clamp(2.4rem,5vw,3.4rem);}
.tl-seg{flex:1;display:flex;flex-direction:column;align-items:center;
  justify-content:center;gap:.05rem;font-family:var(--font-mono);
  border-right:1px solid var(--bg);}
.tl-seg:last-child{border-right:0;}
.tl-day{font-size:.62rem;color:var(--muted);}
.tl-txt{font-size:clamp(.6rem,1.2vw,.8rem);font-weight:700;color:var(--ink);}
.tl-seg.s1{background:color-mix(in srgb,var(--accent) 16%,transparent);}
.tl-seg.s2{background:color-mix(in srgb,var(--accent) 28%,transparent);}
.tl-seg.win{background:linear-gradient(135deg,var(--accent),var(--accent-2));flex:1.3;}
.tl-seg.win .tl-txt,.tl-seg.win .tl-day{color:#fff;}
.slide.visible .tl-seg{opacity:0;animation:tlFill .5s var(--ease) forwards;}
.slide.visible .tl-seg:nth-child(1){animation-delay:.2s;}
.slide.visible .tl-seg:nth-child(2){animation-delay:.4s;}
.slide.visible .tl-seg:nth-child(3){animation-delay:.65s;}
@keyframes tlFill{from{opacity:0;transform:scaleX(.4);}
  to{opacity:1;transform:scaleX(1);}}
```

---

## 8. Loop diagram (cycle)

Nodes connected in a cycle. Each glows in sequence.

```html
<div class="loop stagger">
  <div class="loop-node"><div class="ln-disc"><!-- svg --></div><div class="ln-txt">Plan</div></div>
  <div class="loop-arrow"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
    stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></div>
  <div class="loop-node"><div class="ln-disc"><!-- svg --></div><div class="ln-txt">Do</div></div>
  <div class="loop-arrow"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
    stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></div>
  <div class="loop-node"><div class="ln-disc"><!-- svg --></div><div class="ln-txt">Learn</div></div>
</div>
```

```css
.loop{display:flex;align-items:center;justify-content:center;
  gap:clamp(.3rem,1.4vw,1rem);flex-wrap:wrap;}
.loop-node{display:flex;flex-direction:column;align-items:center;gap:.45rem;
  width:clamp(6rem,12vw,8.5rem);}
.ln-disc{width:clamp(2.8rem,5.5vw,4rem);height:clamp(2.8rem,5.5vw,4rem);
  border-radius:50%;display:flex;align-items:center;justify-content:center;
  border:1px solid var(--line);background:var(--surface);color:var(--accent);}
.ln-disc svg{width:44%;}
.ln-txt{font-size:clamp(.78rem,1.4vw,1rem);font-weight:700;text-align:center;}
.loop-arrow{color:var(--accent);display:flex;align-items:center;}
.loop-arrow svg{width:clamp(1rem,2vw,1.6rem);}
.slide.visible .ln-disc{animation:lnGlow 6s ease-in-out infinite;}
.slide.visible .loop-node:nth-child(3) .ln-disc{animation-delay:1s;}
.slide.visible .loop-node:nth-child(5) .ln-disc{animation-delay:2s;}
@keyframes lnGlow{0%,78%,100%{border-color:var(--line);}
  84%,92%{border-color:var(--accent);
  box-shadow:0 0 22px color-mix(in srgb,var(--accent) 40%,transparent);}}
```

---

## 9. Title slide (floating tokens + glyph)

```html
<section class="slide s-title">
  <div class="floaters" aria-hidden="true">
    <span style="left:10%;animation-duration:20s;">keyword</span>
    <span style="left:35%;animation-duration:25s;animation-delay:-8s;">idea()</span>
    <span style="left:65%;animation-duration:22s;animation-delay:-4s;">data.json</span>
    <span style="left:85%;animation-duration:27s;animation-delay:-14s;">build</span>
  </div>
  <div class="slide-content">
    <div class="brand reveal">
      <div class="glyph"><svg><!-- mark --></svg></div>
      <span class="brand-name">Project name</span>
    </div>
    <h1 class="reveal">Big <span class="grad">headline</span> here.</h1>
    <p class="sub reveal">One short supporting line.</p>
  </div>
</section>
```

```css
.floaters{position:absolute;inset:0;z-index:0;pointer-events:none;overflow:hidden;}
.floaters span{position:absolute;font-family:var(--font-mono);
  font-size:clamp(.6rem,1.1vw,.85rem);
  color:color-mix(in srgb,var(--accent) 16%,transparent);
  white-space:nowrap;animation:floatUp linear infinite;}
@keyframes floatUp{0%{transform:translateY(20vh);opacity:0;}
  10%,90%{opacity:1;}100%{transform:translateY(-110vh);opacity:0;}}
.s-title .slide-content{align-items:flex-start;gap:clamp(.6rem,2vh,1.4rem);}
.glyph{width:clamp(2.6rem,5vw,3.6rem);height:clamp(2.6rem,5vw,3.6rem);
  border-radius:clamp(.6rem,1.2vw,.9rem);
  background:linear-gradient(145deg,var(--accent),
    color-mix(in srgb,var(--accent) 55%,#000));
  display:flex;align-items:center;justify-content:center;
  box-shadow:0 12px 40px color-mix(in srgb,var(--accent) 50%,transparent);}
.slide.visible .glyph{animation:glyphPulse 3.4s ease-in-out infinite;}
@keyframes glyphPulse{0%,100%{box-shadow:0 12px 40px color-mix(in srgb,var(--accent) 50%,transparent);}
  50%{box-shadow:0 12px 54px color-mix(in srgb,var(--accent) 85%,transparent);}}
.brand{display:flex;align-items:center;gap:.7rem;}
.brand-name{font-size:clamp(1.2rem,2.8vw,1.9rem);font-weight:800;letter-spacing:-.03em;}
.s-title h1{font-size:clamp(2.3rem,7vw,5.6rem);font-weight:900;
  letter-spacing:-.045em;line-height:1.02;max-width:18ch;}
.grad{background:linear-gradient(110deg,var(--accent),var(--accent-2));
  -webkit-background-clip:text;background-clip:text;
  -webkit-text-fill-color:transparent;color:transparent;}
.s-title .sub{font-size:clamp(.95rem,1.9vw,1.35rem);color:var(--muted);max-width:50ch;}
```

---

## 10. Card stack (cycling items)

A stack of cards where the front one flies off, revealing the next. Loops.

```html
<div class="stack reveal">
  <div class="stack-card c3"><!-- content --></div>
  <div class="stack-card c2"><!-- content --></div>
  <div class="stack-card c1"><!-- content --></div>
</div>
```

```css
.stack{position:relative;width:clamp(15rem,30vw,22rem);
  height:clamp(4.5rem,9vw,6rem);}
.stack-card{position:absolute;left:0;right:0;background:var(--surface);
  border:1px solid var(--line);border-radius:.7em;
  padding:clamp(.6rem,1.5vw,.9rem);box-shadow:0 10px 26px rgba(0,0,0,.15);}
.slide.visible .stack-card.c1{animation:stk1 4.5s var(--ease) infinite;}
.slide.visible .stack-card.c2{animation:stk2 4.5s var(--ease) infinite;}
.slide.visible .stack-card.c3{animation:stk3 4.5s var(--ease) infinite;}
@keyframes stk1{0%,18%{transform:translateY(0) scale(1);opacity:1;}
  30%,100%{transform:translateY(-14px) scale(.9);opacity:0;}}
@keyframes stk2{0%,18%{transform:translateY(14px) scale(.95);opacity:.7;}
  30%,48%{transform:translateY(0) scale(1);opacity:1;}
  60%,100%{transform:translateY(-14px) scale(.9);opacity:0;}}
@keyframes stk3{0%,48%{transform:translateY(28px) scale(.9);opacity:.45;}
  60%,78%{transform:translateY(0) scale(1);opacity:1;}
  90%,100%{transform:translateY(-14px) scale(.9);opacity:0;}}
```

---

## Component selection guide

| Slide idea                     | Component                |
|--------------------------------|--------------------------|
| Title / opening                | 9 — title + floaters     |
| Problem stated with numbers    | 1 — count-up metrics     |
| Process / how it works         | 2 — pipeline             |
| One thing with many parts      | 3 — hub flow             |
| Feature list (no detail)       | 4 — icon pods            |
| Old vs new / this vs that      | 5 — comparison cards     |
| Product / UI demo              | 6 — browser mockup       |
| Plan / roadmap / timeline      | 7 — timeline             |
| Repeating cycle                | 8 — loop diagram         |
| Closing / repeated action      | 10 — card stack          |

Mix them. Never use the same component on two adjacent slides. Every slide
gets one component + one short headline — nothing more.

## color-mix note

`color-mix()` is used for tints so components inherit any brand color. It is
supported in all current browsers. If a target must support very old browsers,
replace `color-mix(in srgb,var(--accent) 20%,transparent)` with a fixed rgba.
