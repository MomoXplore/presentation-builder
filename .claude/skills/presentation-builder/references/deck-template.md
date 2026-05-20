# Deck Template

The HTML skeleton, mandatory CSS, and slide-controller JS for every deck.
Copy this structure, swap the design tokens, fill in slides from the outline.

## File structure

One self-contained `presentation.html`. Order inside:

1. `<head>` — meta, Google Fonts link, the full `<style>` block.
2. `:root` design tokens (from `design-guideline.md`, or the default below).
3. Mandatory viewport CSS (verbatim — see below).
4. Base styles, reveal animations, shared components.
5. Component CSS from `references/components.md` for whatever you use.
6. `<body>` — one `<section class="slide">` per outline item.
7. The slide-controller `<script>` (verbatim — see below).

## Design tokens

Put these in `:root`. If a `design-guideline.md` exists, fill values from it.
Otherwise use this **default style** — a clean dark editorial look:

```css
:root{
  --accent:#6c8cff;        /* primary accent */
  --accent-2:#ff8a5c;      /* secondary accent */
  --bg:#0e1018;            /* page background */
  --surface:#181b27;       /* cards, panels */
  --surface-2:#1f2433;     /* raised cards */
  --ink:#ffffff;           /* primary text */
  --muted:#9aa3b8;         /* secondary text */
  --muted-2:#6b7488;       /* tertiary text */
  --line:rgba(255,255,255,.12);
  --font-display:'Inter',sans-serif;
  --font-body:'Inter',sans-serif;
  --font-mono:'JetBrains Mono',monospace;
  --ease:cubic-bezier(0.16,1,0.3,1);
  --dur:0.65s;
}
```

For a **light** brand (light surface direction in the guideline): background a
near-white, surfaces white, text near-black, hairline a light gray.

Keep the variable NAMES stable — components reference `--accent`, `--bg`,
`--surface`, `--ink`, `--muted`, `--line`. Only change the VALUES.

## Mandatory viewport CSS

Include verbatim. This locks every slide to one viewport and scales type
responsively. Never use fixed px for font sizes — always `clamp()`.

```css
*{margin:0;padding:0;box-sizing:border-box;}
html,body{height:100%;overflow-x:hidden;}
html{scroll-snap-type:y mandatory;scroll-behavior:smooth;}
.slide{
  width:100vw;height:100vh;height:100dvh;
  overflow:hidden;scroll-snap-align:start;
  display:flex;flex-direction:column;position:relative;
}
.slide-content{
  flex:1;display:flex;flex-direction:column;justify-content:center;
  max-height:100%;overflow:hidden;
  padding:clamp(1rem,4vw,4rem);
}
:root{
  --title-size:clamp(1.8rem,5.5vw,4.4rem);
  --h2-size:clamp(1.4rem,3.6vw,2.7rem);
  --body-size:clamp(.8rem,1.5vw,1.15rem);
  --small-size:clamp(.65rem,1vw,.88rem);
}
@media (max-height:700px){:root{--title-size:clamp(1.4rem,4.5vw,2.6rem);--h2-size:clamp(1.1rem,3vw,1.8rem);}}
@media (max-height:560px){.nav-dots,.keyboard-hint{display:none;}}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation-duration:.01ms!important;transition-duration:.2s!important;}
  html{scroll-behavior:auto;}
}
```

## Entry animations

Every slide reveals its content on entry. Two patterns:

```css
/* fade + rise — for direct children marked .reveal */
.reveal{opacity:0;transform:translateY(28px);
  transition:opacity var(--dur) var(--ease),transform var(--dur) var(--ease);}
.slide.visible .reveal{opacity:1;transform:translateY(0);}
.slide.visible .reveal:nth-child(1){transition-delay:.05s;}
.slide.visible .reveal:nth-child(2){transition-delay:.13s;}
.slide.visible .reveal:nth-child(3){transition-delay:.21s;}
.slide.visible .reveal:nth-child(4){transition-delay:.29s;}
.slide.visible .reveal:nth-child(5){transition-delay:.37s;}

/* staggered children — wrap a group in .stagger */
.slide.visible .stagger>*{opacity:0;transform:translateY(22px);
  animation:rise .6s var(--ease) forwards;}
.slide.visible .stagger>*:nth-child(1){animation-delay:.20s;}
.slide.visible .stagger>*:nth-child(2){animation-delay:.32s;}
.slide.visible .stagger>*:nth-child(3){animation-delay:.44s;}
.slide.visible .stagger>*:nth-child(4){animation-delay:.56s;}
.slide.visible .stagger>*:nth-child(5){animation-delay:.68s;}
@keyframes rise{to{opacity:1;transform:translateY(0);}}
```

## Slide HTML pattern

```html
<section class="slide">
  <div class="slide-content" style="align-items:center;text-align:center;
       gap:clamp(1rem,3.5vh,2.4rem);">
    <span class="kicker reveal"><span class="dot"></span>Section label</span>
    <h2 class="head reveal">Short headline, <span class="accent">8 words max.</span></h2>
    <!-- one animated component here, from components.md -->
  </div>
  <div class="wmark"><span>// section</span></div>
  <div class="slide-no"><b>03</b> / 12</div>
</section>
```

Shared bits:

```css
.kicker{display:inline-flex;align-items:center;gap:.55em;
  font-family:var(--font-mono);font-size:var(--small-size);font-weight:500;
  letter-spacing:.12em;text-transform:uppercase;color:var(--accent);
  padding:.4em .85em;border:1px solid var(--line);border-radius:999px;}
.kicker .dot{width:.5em;height:.5em;border-radius:50%;background:var(--accent-2);}
h2.head{font-size:var(--h2-size);font-weight:800;letter-spacing:-.03em;line-height:1.08;}
.accent{color:var(--accent);}
.wmark{position:absolute;top:clamp(.9rem,3vh,1.8rem);left:clamp(1rem,4vw,3rem);
  font-family:var(--font-mono);font-size:var(--small-size);color:var(--muted);}
.slide-no{position:absolute;bottom:clamp(.8rem,2.5vh,1.6rem);
  right:clamp(1rem,4vw,3rem);font-family:var(--font-mono);
  font-size:var(--small-size);color:var(--muted);}
.slide-no b{color:var(--accent);}
```

## Slide controller JS

Include verbatim before `</body>`. Handles keyboard / wheel / touch / dots /
progress bar, reveal-on-view, and count-up numbers.

```html
<div class="progress-bar" id="progressBar"></div>
<nav class="nav-dots" id="navDots"></nav>
<div class="keyboard-hint">Arrow keys or Space to navigate</div>
<script>
class Deck{
  constructor(){
    this.slides=[...document.querySelectorAll('.slide')];
    this.current=0;
    this.bar=document.getElementById('progressBar');
    this.dots=document.getElementById('navDots');
    this.observe();this.buildDots();this.keys();this.wheel();this.touch();
    this.slides[0].classList.add('visible');this.runCounters(this.slides[0]);
  }
  observe(){
    const io=new IntersectionObserver(es=>es.forEach(e=>{
      if(e.isIntersecting){
        e.target.classList.add('visible');
        this.current=this.slides.indexOf(e.target);
        this.sync();this.runCounters(e.target);
      }
    }),{threshold:.55});
    this.slides.forEach(s=>io.observe(s));
  }
  /* count-up: animates ONLY the digit node, never the unit sibling */
  runCounters(slide){
    slide.querySelectorAll('[data-count]').forEach(el=>{
      if(el.dataset.done)return; el.dataset.done='1';
      const target=parseFloat(el.dataset.count);
      const dec=(el.dataset.count.split('.')[1]||'').length;
      const comma=el.dataset.comma==='1';
      const t0=performance.now(),dur=1100;
      const fmt=n=>{
        let v=dec?n.toFixed(dec):Math.round(n);
        if(comma)v=Number(v).toLocaleString('en-US');
        return v;
      };
      const tick=now=>{
        const p=Math.min((now-t0)/dur,1);
        el.textContent=fmt(target*(1-Math.pow(1-p,3)));
        if(p<1)requestAnimationFrame(tick);else el.textContent=fmt(target);
      };
      requestAnimationFrame(tick);
    });
  }
  buildDots(){
    this.dots.innerHTML='';
    this.slides.forEach((_,i)=>{
      const b=document.createElement('button');
      b.setAttribute('aria-label','Slide '+(i+1));
      b.onclick=()=>this.go(i);
      this.dots.appendChild(b);
    });
  }
  sync(){
    this.bar.style.width=(this.current/(this.slides.length-1)*100)+'%';
    [...this.dots.children].forEach((d,i)=>d.classList.toggle('active',i===this.current));
  }
  go(i){
    if(i<0||i>=this.slides.length)return;
    this.current=i;this.slides[i].scrollIntoView({behavior:'smooth'});
  }
  next(){this.go(this.current+1);} prev(){this.go(this.current-1);}
  keys(){
    addEventListener('keydown',e=>{
      if([' ','ArrowDown','ArrowRight','PageDown'].includes(e.key)){e.preventDefault();this.next();}
      else if(['ArrowUp','ArrowLeft','PageUp'].includes(e.key)){e.preventDefault();this.prev();}
      else if(e.key==='Home'){e.preventDefault();this.go(0);}
      else if(e.key==='End'){e.preventDefault();this.go(this.slides.length-1);}
    });
  }
  wheel(){
    let lock=false;
    addEventListener('wheel',e=>{
      if(lock||Math.abs(e.deltaY)<24)return;
      lock=true;e.deltaY>0?this.next():this.prev();
      setTimeout(()=>lock=false,750);
    },{passive:true});
  }
  touch(){
    let y=null;
    addEventListener('touchstart',e=>y=e.touches[0].clientY,{passive:true});
    addEventListener('touchend',e=>{
      if(y===null)return;
      const d=y-e.changedTouches[0].clientY;
      if(Math.abs(d)>50)d>0?this.next():this.prev();
      y=null;
    },{passive:true});
  }
}
addEventListener('DOMContentLoaded',()=>new Deck());
</script>
```

Chrome bits:

```css
.progress-bar{position:fixed;top:0;left:0;height:3px;width:0;z-index:100;
  background:linear-gradient(90deg,var(--accent),var(--accent-2));
  transition:width .25s var(--ease);}
.nav-dots{position:fixed;right:clamp(.6rem,1.6vw,1.3rem);top:50%;
  transform:translateY(-50%);z-index:100;display:flex;flex-direction:column;gap:.7rem;}
.nav-dots button{width:9px;height:9px;border-radius:50%;border:0;cursor:pointer;
  padding:0;background:rgba(150,150,170,.3);transition:all .3s var(--ease);}
.nav-dots button.active{background:var(--accent);transform:scale(1.35);}
.keyboard-hint{position:fixed;bottom:clamp(.7rem,2vh,1.4rem);left:50%;
  transform:translateX(-50%);z-index:100;font-family:var(--font-mono);
  font-size:.7rem;color:var(--muted);opacity:.6;}
```

## Count-up unit rule (important)

Numbers that have a unit must keep the digit and the unit in **separate
elements** so the count-up never overwrites the unit:

```html
<span class="big-num"><span data-count="30">0</span><span class="unit">min</span></span>
```

```css
.big-num{font-size:clamp(2.6rem,8vw,6rem);font-weight:900;letter-spacing:-.05em;}
.big-num .unit{font-size:.4em;font-weight:700;margin-left:.05em;}
```

The JS animates only the `[data-count]` span. The `.unit` span is never
touched. Never put the unit inside the `[data-count]` element.
