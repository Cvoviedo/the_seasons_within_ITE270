Context, Goal, Constraints, Output, Check, What i got, What changed
3D Prompt: 

Context: I am building a scrolling story website called The Seasons Within, about personal identity, self-worth, rediscovering yourself, and social expectations. I have finished my 3D bird Meshy Model for Scene 3 and want to add it to my existing website. Here is my HTML:

 <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Seasons Within</title>
<meta name="color-scheme" content="dark light" />


<style>
  :root{ --bg:#0b1020; --fg:#eaf2ff; --muted:#cbd6ea; --accent:#7cc7ff; }
  html,body{
    margin:0;height:100%;background:var(--bg);color:var(--fg);
    /*change the font */
    font:18px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,serif; overflow-x:hidden 
  }
 

  /* Intro/Outro fades */
  #pageFade, #endFade{
    position:fixed; inset:0; background:#000; z-index:9999; opacity:1; pointer-events:none;
    transition:opacity 900ms ease;
  }
  #pageFade.hide{ opacity:0; }
  #endFade{ opacity:0; }
  #endFade.show{ opacity:1; }

  .hud{position:fixed; inset:1rem 1rem auto auto; z-index:10; display:flex; gap:.5rem}
  .btn{
    border:1px solid rgba(127,199,255,.35);
    background:rgba(11,16,32,.55); color:var(--fg);
    padding:.5rem .75rem; border-radius:.65rem; cursor:pointer;
    font-family:"Spectral", serif; font-size:.95rem
  }
  .btn:focus-visible{outline:2px dashed var(--accent); outline-offset:2px}

  .scene{position:relative; min-height:100vh; display:grid; place-items:center; overflow:hidden}
  .video-wrap{position:absolute; inset:0; z-index:0; overflow:hidden}
  .video-wrap video{
    position:absolute; min-width:100%; min-height:100%; width:auto; height:auto; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(1.04);
    object-fit:cover; filter:brightness(.82) saturate(1.06);
    opacity:0; transition: opacity 900ms ease, transform 2000ms ease;
    will-change:opacity, transform;
  }
  .scene.active .video-wrap video{ opacity:1; transform:translate(-50%,-50%) scale(1); }

  .scrim{position:absolute; inset:0; background:linear-gradient(to bottom,rgba(0,0,0,.28),rgba(0,0,0,.58)); z-index:1}

  .panel{
    position:relative; z-index:2; max-width:72ch; text-align:center;
    background:rgba(11,16,32,.82); border:1px solid rgba(127,199,255,.22);
    border-radius:14px; padding:1.1rem 1.3rem; margin:9vh 1rem;
    transform:translateY(16px); opacity:0; transition:opacity 700ms ease, transform 700ms ease;
    box-shadow: 0 8px 32px rgba(0,0,0,.3);
  }
  .panel.show{opacity:1; transform:none}

  /* Smaller, balanced headings */
  .panel h1, .panel h2{
    margin:.15rem 0 .5rem;
    line-height:1.08;
    font-family:"Cinzel","Spectral",serif;
    font-weight:700; letter-spacing:.015em;
    font-size: clamp(1.6rem, 4.2vw, 3.2rem);
  }

  /* Slightly reduced lead size */
  .lead{
    color:var(--muted);
    font-family:"Spectral",serif; font-weight:500;
    font-size: clamp(1.05rem, 2.1vw, 1.45rem);
    line-height:1.35; margin:0 auto;
  }

  /* One sentence per line (JS wraps in .line) */
  .lead .line{ display:block; margin:.12em 0; white-space:pre-wrap; }

  .hint{color:#cfe6ff; font-size: clamp(.95rem, 1.6vw, 1.1rem); opacity:.9; margin-top:.6rem}

  /* Progress dots */
  .dots{position:fixed; left:1rem; top:50%; transform:translateY(-50%); z-index:10; display:grid; gap:.5rem}
  .dot{width:.7rem; height:.7rem; border-radius:50%; border:1px solid rgba(127,199,255,.6); background:transparent; cursor:pointer}
  .dot.active{background:var(--accent); box-shadow:0 0 0 3px rgba(124,199,255,.25)}
</style>
</head>
<body>

<div id="pageFade" aria-hidden="true"></div>
<div id="endFade" aria-hidden="true"></div>

<div class="hud" role="region" aria-label="Controls">
  <button class="btn" id="muteBtn" aria-pressed="true">🔇 Muted</button>
  <button class="btn" id="pauseAllBtn">⏸ Pause All</button>
</div>

<div class="dots" id="dots" aria-label="Scene navigation"></div>

<!-- Scenes -->
<section class="scene" id="scene-1" aria-label="Spring Innocence">
  <div class="video-wrap" aria-hidden="true">
    <!--Put the first scene.mp4-->
    <video class="story-video" src="scene1.mp4" poster="scene1.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h1>Spring Innocence</h1>
     <!--Put text of the story-->
    <p class="lead">There was once a time when I felt like a bird in the breeze. Where time was abundant, with no place to be.</p>
    <div class="hint">Scroll ↓</div>
  </div>
</section>

<section class="scene" id="scene-2" aria-label="Summer Expectations">
  <div class="video-wrap" aria-hidden="true">
     <!--Put the second scene.mp4-->
    <video class="story-video" src="scene2.mp4" poster="scene2.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Summer Expectations</h2>
      <!--Put text of the story-->
    <p class="lead">As time passed, I learned expectations of who I must be. Days grew longer, but I grew weaker. Burned quickly, I ran to conform, to lock myself away, so the smiles could return.</p>
  </div>
</section>

<section class="scene" id="scene-3" aria-label="Daylight Fading">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 3 here-->
    <video class="story-video" src="scene3.mp4" poster="scene3.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Daylight Fading</h2>
     <!--Put the text here-->
    <p class="lead">Somewhere between fitting in and growing up, I forget who I am. Consumed by the sun, but I'm still cold. To break free is a prison; to stay in is miserable.</p>
  </div>
</section>

<section class="scene" id="scene-4" aria-label="Autumn Calling">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 4 here-->
    <video class="story-video" src="scene4.mp4" poster="scene4.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Autumn Calling</h2>
     <!--Put the text here-->
    <p class="lead">Like leaves falling from a branch, I let myself go. To rediscover who I'm, to become my own.</p>
  </div>
</section>

<section class="scene" id="scene-5" aria-label="Winter Stillness">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 5 here-->
    <video class="story-video" src="scene5.mp4" poster="scene5.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Winter Stillness</h2>
     <!--Put the text here-->
    <p class="lead">Ashes to Ashes. I rebuild myself from the left residue. The flame I once feared became my biggest pursuit. As night once again becomes still, not a minute to waste.</p>
  </div>
</section>

<section class="scene" id="scene-6" aria-label="Choose your path ">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 6 here-->
    <video class="story-video" src="scene6.mp4" poster="scene6.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Choose your path </h2>
     <!--Put the text here-->
    <p class="lead">Must I resist the season change or let the unknown be embraced?</p>
  </div>
</section>

<section class="scene" id="scene-7" aria-label="Endless Winter">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 7 here-->
    <video class="story-video" src="scene7.mp4" poster="scene7.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Endless Winter</h2>
     <!--Put the text here-->
    <p class="lead">The cold has taken over. Winter shows no mercy with its embrace. I held on to false expectations; all that time I have waste.</p>
  </div>
</section>

<section class="scene" id="scene-8" aria-label="New Spring">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 8 here-->
    <video class="story-video" src="scene8.mp4" poster="scene8.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>New Spring</h2>
     <!--Put the text here-->
    <p class="lead">The unknown embraces me with warmth, how the colors shine bright. Like a bird once again, how I missed taking flight.</p>
  </div>
</section>



<script>
/* ======= Video orchestration + transitions (unchanged) ======= */
const scenes = Array.from(document.querySelectorAll('.scene'));
const videos = scenes.map(s => s.querySelector('video'));
const panels = scenes.map(s => s.querySelector('.panel'));
const dotsWrap = document.getElementById('dots');
const muteBtn = document.getElementById('muteBtn');
const pauseAllBtn = document.getElementById('pauseAllBtn');
const pageFade = document.getElementById('pageFade');
const endFade = document.getElementById('endFade');

let muted = true, globallyPaused = false;

/* Dots */
scenes.forEach((sec, i) => {
  const b = document.createElement('button');
  b.className = 'dot';
  b.title = sec.getAttribute('aria-label') || `Scene ${i+1}`;
  b.addEventListener('click', () => sec.scrollIntoView({ behavior:'smooth' }));
  dotsWrap.appendChild(b);
});
function setDot(i, active){
  const dots = dotsWrap.children;
  for (let k=0;k<dots.length;k++) dots[k].classList.toggle('active', k===i && active);
}

/* Intro */
window.addEventListener('load', () => {
  requestAnimationFrame(() => {
    pageFade.classList.add('hide');
    activateScene(0);
    panels[0]?.classList.add('show');
    setDot(0, true);
    splitLeadSentences();
  });
});

/* Helpers */
function isInView(el, minRatio=0.3){
  const r = el.getBoundingClientRect();
  const vpH = window.innerHeight || document.documentElement.clientHeight;
  const top = Math.max(0, r.top);
  const bottom = Math.min(vpH, r.bottom);
  const visible = Math.max(0, bottom - top);
  const ratio = visible / Math.min(vpH, r.height);
  return ratio >= minRatio;
}
function activateScene(i){ scenes.forEach((s, k) => s.classList.toggle('active', k===i)); }
async function playIfPossible(v){ if (!globallyPaused) { try { await v.play(); } catch {} } }

/* Observers */
if ('IntersectionObserver' in window) {
  const sceneIO = new IntersectionObserver(entries => {
    entries.forEach(async e => {
      const i = scenes.indexOf(e.target);
      const v = videos[i];
      if (e.isIntersecting && e.intersectionRatio >= 0.3) {
        activateScene(i); v.muted = muted; await playIfPossible(v); setDot(i, true);
      } else { v.pause(); v.currentTime = Math.max(0, v.currentTime - 0.2); setDot(i, false); }
    });
  }, { threshold: [0, 0.3, 1] });
  scenes.forEach(s => sceneIO.observe(s));

  const panelIO = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting && e.intersectionRatio >= 0.3) e.target.classList.add('show'); });
  }, { threshold: [0, 0.3, 1] });
  panels.forEach(p => panelIO.observe(p));
} else {
  const onScroll = () => {
    scenes.forEach((s, i) => {
      const inView = isInView(s, 0.3);
      const v = videos[i];
      s.classList.toggle('active', inView);
      if (inView) { v.muted = muted; playIfPossible(v); setDot(i,true); panels[i]?.classList.add('show'); }
      else { v.pause(); setDot(i,false); }
    });
  };
  addEventListener('scroll', onScroll, { passive:true }); onScroll();
}

/* Scene 3 end fade */
const scene3 = document.getElementById('scene-3');
const video3 = scene3.querySelector('video');
video3.addEventListener('ended', () => {
  videos.forEach(v => 

Goal: Add my 3D bird (bird.glb) to Scene 3, "Daylight Fading", using Three.js. The bird should fly on the right, react to thunder by flying left under the branches, and then stay perched. Its animation should follow the 10-second background video (scene3.mp4).
Constraints:
A see-through canvas over the video and under the text
It stops when the viewer presses Pause All
It stays still with reduced motion
It only moves while its scene is on screen
Keep my original HTML, CSS, text, and all eight scenes.
Do not break existing features or controls.
Only add the 3D animation to Scene 3.
Synchronize the bird with the video timeline.

Output: Give me the code to add, with comments explaining each of the section and where to paste it.

Check: Make sure the bird loads, all three animation phases work, the video and bird stay synchronized, and all existing website features still work.

What I got: A finished 3D bird animation that was integrated into Scene 3 using Three.js. The bird flies across the rainy scene, reacts to the where i'll place the thunder sound, and moves underneath the tree branches to seek shelter.

What Changed: I had to adjusted the bird's scale and position to make it fit the scene better, since at first it was to small. I also moved it further toward the left side so it would sit more naturally underneath the branches since the text was blocking the bird from the user view.

Audio Prompt:

Context: I am building a scrolling story from a template called The Seasons Within. There are 8 scene, each on containing a corresponding audio Here is my current index.html: <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Seasons Within</title>
<meta name="color-scheme" content="dark light" />


<style>
  :root{ --bg:#0b1020; --fg:#eaf2ff; --muted:#cbd6ea; --accent:#7cc7ff; }
  html,body{
    margin:0;height:100%;background:var(--bg);color:var(--fg);
    /*change the font */
    font:18px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,serif; overflow-x:hidden 
  }
 

  /* Intro/Outro fades */
  #pageFade, #endFade{
    position:fixed; inset:0; background:#000; z-index:9999; opacity:1; pointer-events:none;
    transition:opacity 900ms ease;
  }
  #pageFade.hide{ opacity:0; }
  #endFade{ opacity:0; }
  #endFade.show{ opacity:1; }

  .hud{position:fixed; inset:1rem 1rem auto auto; z-index:10; display:flex; gap:.5rem}
  .btn{
    border:1px solid rgba(127,199,255,.35);
    background:rgba(11,16,32,.55); color:var(--fg);
    padding:.5rem .75rem; border-radius:.65rem; cursor:pointer;
    font-family:"Spectral", serif; font-size:.95rem
  }
  .btn:focus-visible{outline:2px dashed var(--accent); outline-offset:2px}

  .scene{position:relative; min-height:100vh; display:grid; place-items:center; overflow:hidden}
  .video-wrap{position:absolute; inset:0; z-index:0; overflow:hidden}
  .video-wrap video{
    position:absolute; min-width:100%; min-height:100%; width:auto; height:auto; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(1.04);
    object-fit:cover; filter:brightness(.82) saturate(1.06);
    opacity:0; transition: opacity 900ms ease, transform 2000ms ease;
    will-change:opacity, transform;
  }
  .scene.active .video-wrap video{ opacity:1; transform:translate(-50%,-50%) scale(1); }

  .scrim{position:absolute; inset:0; background:linear-gradient(to bottom,rgba(0,0,0,.28),rgba(0,0,0,.58)); z-index:1}

  .panel{
    position:relative; z-index:2; max-width:72ch; text-align:center;
    background:rgba(11,16,32,.82); border:1px solid rgba(127,199,255,.22);
    border-radius:14px; padding:1.1rem 1.3rem; margin:9vh 1rem;
    transform:translateY(16px); opacity:0; transition:opacity 700ms ease, transform 700ms ease;
    box-shadow: 0 8px 32px rgba(0,0,0,.3);
  }
  .panel.show{opacity:1; transform:none}

  /* Smaller, balanced headings */
  .panel h1, .panel h2{
    margin:.15rem 0 .5rem;
    line-height:1.08;
    font-family:"Cinzel","Spectral",serif;
    font-weight:700; letter-spacing:.015em;
    font-size: clamp(1.6rem, 4.2vw, 3.2rem);
  }

  /* Slightly reduced lead size */
  .lead{
    color:var(--muted);
    font-family:"Spectral",serif; font-weight:500;
    font-size: clamp(1.05rem, 2.1vw, 1.45rem);
    line-height:1.35; margin:0 auto;
  }

  /* One sentence per line (JS wraps in .line) */
  .lead .line{ display:block; margin:.12em 0; white-space:pre-wrap; }

  .hint{color:#cfe6ff; font-size: clamp(.95rem, 1.6vw, 1.1rem); opacity:.9; margin-top:.6rem}

  /* Progress dots */
  .dots{position:fixed; left:1rem; top:50%; transform:translateY(-50%); z-index:10; display:grid; gap:.5rem}
  .dot{width:.7rem; height:.7rem; border-radius:50%; border:1px solid rgba(127,199,255,.6); background:transparent; cursor:pointer}
  .dot.active{background:var(--accent); box-shadow:0 0 0 3px rgba(124,199,255,.25)}

  /* Positions the 3D canvas above the video (z-index: 0) and below the scrim/text (z-index: 1 & 2) */
#birdCanvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none; /* Ensures clicks/scrolls pass right through to the page */
}

/* Additional constraint: hide or freeze canvas transitions if user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  #birdCanvas {
    opacity: 0.85;
  }
}
</style>
</head>
<body>

<div id="pageFade" aria-hidden="true"></div>
<div id="endFade" aria-hidden="true"></div>

<div class="hud" role="region" aria-label="Controls">
  <button class="btn" id="muteBtn" aria-pressed="true">🔇 Muted</button>
  <button class="btn" id="pauseAllBtn">⏸ Pause All</button>
</div>

<div class="dots" id="dots" aria-label="Scene navigation"></div>

<!-- Scenes -->
<section class="scene" id="scene-1" aria-label="Spring Innocence">
  <div class="video-wrap" aria-hidden="true">
    <!--Put the first scene.mp4-->
    <video class="story-video" src="scene1.mp4" poster="scene1.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h1>Spring Innocence</h1>
     <!--Put text of the story-->
    <p class="lead">There was once a time when I felt like a bird in the breeze. Where time was abundant, with no place to be.</p>
    <div class="hint">Scroll ↓</div>
  </div>
</section>

<section class="scene" id="scene-2" aria-label="Summer Expectations">
  <div class="video-wrap" aria-hidden="true">
     <!--Put the second scene.mp4-->
    <video class="story-video" src="scene2.mp4" poster="scene2.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Summer Expectations</h2>
      <!--Put text of the story-->
    <p class="lead">As time passed, I learned expectations of who I must be. Days grew longer, but I grew weaker. Burned quickly, I ran to conform, to lock myself away, so the smiles could return.</p>
  </div>
</section>

<section class="scene" id="scene-3" aria-label="Daylight Fading">
  <div class="video-wrap" aria-hidden="true">
    <video class="story-video" src="scene3.mp4" poster="scene3.jpg" autoplay muted playsinline preload="metadata" loop></video>
    <!-- See-through 3D canvas layered directly over the video and under the scrim/panel -->
    <canvas id="birdCanvas"></canvas>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
    <h2>Daylight Fading</h2>
    <p class="lead">Somewhere between fitting in and growing up, I forget who I am. Consumed by the sun, but I'm still cold. To break free is a prison; to stay in is miserable.</p>
  </div>
</section>

<section class="scene" id="scene-4" aria-label="Autumn Calling">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 4 here-->
    <video class="story-video" src="scene4.mp4" poster="scene4.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Autumn Calling</h2>
     <!--Put the text here-->
    <p class="lead">Like leaves falling from a branch, I let myself go. To rediscover who I'm, to become my own.</p>
  </div>
</section>

<section class="scene" id="scene-5" aria-label="Winter Stillness">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 5 here-->
    <video class="story-video" src="scene5.mp4" poster="scene5.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Winter Stillness</h2>
     <!--Put the text here-->
    <p class="lead">Ashes to Ashes. I rebuild myself from the left residue. The flame I once feared became my biggest pursuit. As night once again becomes still, not a minute to waste.</p>
  </div>
</section>

<section class="scene" id="scene-6" aria-label="Choose your path ">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 6 here-->
    <video class="story-video" src="scene6.mp4" poster="scene6.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Choose your path </h2>
     <!--Put the text here-->
    <p class="lead">Must I resist the season change or let the unknown be embraced?</p>
  </div>
</section>

<section class="scene" id="scene-7" aria-label="Endless Winter">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 7 here-->
    <video class="story-video" src="scene7.mp4" poster="scene7.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Endless Winter</h2>
     <!--Put the text here-->
    <p class="lead">The cold has taken over. Winter shows no mercy with its embrace. I held on to false expectations; all that time I have waste.</p>
  </div>
</section>

<section class="scene" id="scene-8" aria-label="New Spring">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 8 here-->
    <video class="story-video" src="scene8.mp4" poster="scene8.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>New Spring</h2>
     <!--Put the text here-->
    <p class="lead">The unknown embraces me with warmth, how the colors shine bright. Like a bird once again, how I missed taking flight.</p>
  </div>
</section>



<script type="module">
/* ======= Video orchestration + transitions (unchanged) ======= */
const scenes = Array.from(document.querySelectorAll('.scene'));
const videos = scenes.map(s => s.querySelector('video'));
const panels = scenes.map(s => s.querySelector('.panel'));
const dotsWrap = document.getElementById('dots');
const muteBtn = document.getElementById('muteBtn');
const pauseAllBtn = document.getElementById('pauseAllBtn');
const pageFade = document.getElementById('pageFade');
const endFade = document.getElementById('endFade');

let muted = true, globallyPaused = false;

/* Dots */
scenes.forEach((sec, i) => {
  const b = document.createElement('button');
  b.className = 'dot';
  b.title = sec.getAttribute('aria-label') || `Scene ${i+1}`;
  b.addEventListener('click', () => sec.scrollIntoView({ behavior:'smooth' }));
  dotsWrap.appendChild(b);
});
function setDot(i, active){
  const dots = dotsWrap.children;
  for (let k=0;k<dots.length;k++) dots[k].classList.toggle('active', k===i && active);
}

/* Intro */
window.addEventListener('load', () => {
  requestAnimationFrame(() => {
    pageFade.classList.add('hide');
    activateScene(0);
    panels[0]?.classList.add('show');
    setDot(0, true);
    splitLeadSentences();
  });
});

/* Helpers */
function isInView(el, minRatio=0.3){
  const r = el.getBoundingClientRect();
  const vpH = window.innerHeight || document.documentElement.clientHeight;
  const top = Math.max(0, r.top);
  const bottom = Math.min(vpH, r.bottom);
  const visible = Math.max(0, bottom - top);
  const ratio = visible / Math.min(vpH, r.height);
  return ratio >= minRatio;
}
function activateScene(i){ scenes.forEach((s, k) => s.classList.toggle('active', k===i)); }
async function playIfPossible(v){ if (!globallyPaused) { try { await v.play(); } catch {} } }

/* Observers */
if ('IntersectionObserver' in window) {
  const sceneIO = new IntersectionObserver(entries => {
    entries.forEach(async e => {
      const i = scenes.indexOf(e.target);
      const v = videos[i];
      if (e.isIntersecting && e.intersectionRatio >= 0.3) {
        activateScene(i); v.muted = muted; await playIfPossible(v); setDot(i, true);
      } else { v.pause(); v.currentTime = Math.max(0, v.currentTime - 0.2); setDot(i, false); }
    });
  }, { threshold: [0, 0.3, 1] });
  scenes.forEach(s => sceneIO.observe(s));

  const panelIO = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting && e.intersectionRatio >= 0.3) e.target.classList.add('show'); });
  }, { threshold: [0, 0.3, 1] });
  panels.forEach(p => panelIO.observe(p));
} else {
  const onScroll = () => {
    scenes.forEach((s, i) => {
      const inView = isInView(s, 0.3);
      const v = videos[i];
      s.classList.toggle('active', inView);
      if (inView) { v.muted = muted; playIfPossible(v); setDot(i,true); panels[i]?.classList.add('show'); }
      else { v.pause(); setDot(i,false); }
    });
  };
  addEventListener('scroll', onScroll, { passive:true }); onScroll();
}

/* Scene 3 end fade */
const scene3 = document.getElementById('scene-3');
const video3 = scene3.querySelector('video');
video3.addEventListener('ended', () => {
  videos.forEach(v => v.pause());
  endFade.classList.add('show');
  setTimeout(() => endFade.classList.remove('show'), 5000);
});

/* Mobile kick */
['click','touchstart','keydown'].forEach(evt => {
  window.addEventListener(evt, async () => {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { v.muted = muted; try { await v.play(); } catch {} }
  }, { once:true, passive:true });
});

/* HUD */
muteBtn.addEventListener('click', async () => {
  muted = !muted;
  muteBtn.textContent = muted ? '🔇 Muted' : '🔊 Sound On';
  muteBtn.setAttribute('aria-pressed', String(!muted));
  videos.forEach(v => v.muted = muted);
  if (!muted) {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { try { await v.play(); } catch {} }
  }
});
pauseAllBtn.addEventListener('click', async () => {
  globallyPaused = !globallyPaused;
  pauseAllBtn.textContent = globallyPaused ? '▶️ Resume' : '⏸ Pause All';
  if (globallyPaused) videos.forEach(v => v.pause());
  else {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v) { try { await v.play(); } catch {} }
  }
});

/* Sentence-per-line */
function splitLeadSentences(){
  const leads = document.querySelectorAll('.panel .lead');
  leads.forEach(p => {
    if (p.dataset.split === '1') return;
    const text = p.textContent.trim();
    const parts = text.replace(/\s+/g,' ').match(/[^.!?]+[.!?…]?/g);
    if (!parts) return;
    p.textContent = '';
    parts.forEach(seg => {
      const t = seg.trim(); if (!t) return;
      const span = document.createElement('span');
      span.className = 'line'; span.textContent = t; p.appendChild(span);
    });
    p.dataset.split = '1';
  });
}

/* ======= Scene 3: 3D Meshy Bird Animation ======= */
import * as THREE from 'https://esm.sh/three@0.160.0';
import { GLTFLoader } from 'https://esm.sh/three@0.160.0/examples/jsm/loaders/GLTFLoader.js';

// Grab Scene 3 elements and check OS reduced-motion preference
const birdCanvas = document.getElementById('birdCanvas');
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

// Initialize transparent WebGL renderer so scene3.mp4 shows underneath
const renderer = new THREE.WebGLRenderer({ canvas: birdCanvas, alpha: true, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap DPR at 2 for smooth performance
renderer.setSize(scene3.clientWidth, scene3.clientHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;

// Set up 3D scene and camera matching standard widescreen framing
const threeScene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, scene3.clientWidth / scene3.clientHeight, 0.1, 100);
camera.position.set(0, 0, 8);

// Cool, overcast rainy lighting to match the dark green/grey foliage in scene3.mp4
const hemiLight = new THREE.HemisphereLight(0xb8d0e8, 0x263322, 1.35);
threeScene.add(hemiLight);
const dirLight = new THREE.DirectionalLight(0xdceeff, 1.1);
dirLight.position.set(3, 5, 4);
threeScene.add(dirLight);

// Load the Meshy .glb model and prepare animation state
let bird = null, mixer = null;
const loader = new GLTFLoader();
loader.load('bird.glb', (gltf) => {
  bird = gltf.scene;
  bird.scale.set(1.35, 1.35, 1.35); // Adjust scale if your Meshy export is larger/smaller
  bird.position.set(3.2, 1.1, 0);    // Start in the open rainy clearing on the right
  threeScene.add(bird);

  // If the Meshy file includes a rigged flap animation, play it automatically
  if (gltf.animations && gltf.animations.length > 0) {
    mixer = new THREE.AnimationMixer(bird);
    mixer.clipAction(gltf.animations[0]).play();
  }
});

// Keep canvas sharp and aligned if the browser window resizes
window.addEventListener('resize', () => {
  if (!scene3) return;
  camera.aspect = scene3.clientWidth / scene3.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(scene3.clientWidth, scene3.clientHeight);
});

// Smooth easing helper for natural acceleration and deceleration
const easeInOutCubic = (t) => t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;

// Main render loop synced directly to video3.currentTime
let lastFrameTime = performance.now();
function animateBird(now) {
  requestAnimationFrame(animateBird);
  const delta = (now - lastFrameTime) / 1000;
  lastFrameTime = now;

  // Constraint check: only animate when Scene 3 is visible and not globally paused
  const scene3Visible = scene3.classList.contains('active') && isInView(scene3, 0.25);
  if (!bird || globallyPaused || !scene3Visible) return;

  // Constraint check: if Reduced Motion is on, park the bird safely under the branch and render once
  if (prefersReducedMotion) {
    bird.position.set(-5.8, -0.35, -0.4); // Changed from 2.35 to -4.8 to move the bird further left and under the branch
    bird.rotation.set(0.05, 0.5, 0);
    renderer.render(threeScene, camera);
    return;
  }

  // Sync timeline to the 10-second video clock (0.0s to 10.0s)
  const t = video3.currentTime || 0;

  if (t < 4.0) {
    // PHASE 1 (0s - 4s): Flying & gliding in the open rain on the right side
    if (mixer) mixer.update(delta);
    const p = t / 4.0;
    bird.position.x = 3.2 - p * 1.6;                       // Drift gradually toward center-right
    bird.position.y = 0.8 + Math.sin(t * 3.2) * 0.28;      // Natural vertical wingbeat bobbing
    bird.position.z = Math.cos(t * 1.5) * 0.3;             // Subtle depth sway
    bird.rotation.y = -Math.PI * 0.45;                     // Facing left toward the tree branches
    bird.rotation.z = Math.sin(t * 3.2) * 0.14;            // Gentle body roll with each flap
    bird.rotation.x = 0.08;
    bird.scale.setScalar(1.35);
  } else if (t < 5.6) {
    // PHASE 2 (4.0s - 5.6s): Thunder strikes at 4s! Bird darts quickly into the left branch cover
    if (mixer) mixer.update(delta * 1.8);                  // Faster, startled wingbeats
    const dart = easeInOutCubic((t - 4.0) / 1.6);
    bird.position.x = THREE.MathUtils.lerp(1.6, -5.8, dart); // Dart into the dense left foliage
    bird.position.y = THREE.MathUtils.lerp(0.8, -0.35, dart) + Math.sin(dart * Math.PI) * 0.35; // Arc slightly upward before dipping under leaves
    bird.position.z = THREE.MathUtils.lerp(0, -0.45, dart);   // Tuck slightly deeper into the canopy
    bird.rotation.z = Math.sin(dart * Math.PI) * -0.35;       // Bank sharply into the turn
    bird.rotation.y = THREE.MathUtils.lerp(-Math.PI * 0.45, 0.55, dart); // Turn outward to watch the storm
    bird.scale.setScalar(THREE.MathUtils.lerp(1.35, 1.15, dart)); // Slightly smaller as it recedes under the branch
  } else {
    // PHASE 3 (5.6s - 10s): Sheltered & perched under the branch, breathing gently while rain falls
    const idle = t - 5.6;
    bird.position.x = -5.8;
    bird.position.y = -0.35 + Math.sin(idle * 2.2) * 0.025; // Subtle chest breathing/branch sway
    bird.position.z = -0.45;
    bird.rotation.x = 0.04;
    bird.rotation.z = Math.sin(idle * 1.4) * 0.03;          // Gentle branch wind sway
    // Nervous head/body glances watching the rain
    bird.rotation.y = 0.55 + Math.sin(idle * 1.1) * 0.18;
    bird.scale.setScalar(1.15);
  }

  renderer.render(threeScene, camera);
}
requestAnimationFrame(animateBird);
</script>
</body>
</html>

Goal: I want to add background music to all 8 scenes. Each scene has its own music file (amb1.mp3 for scene 1, amb2.mp3 for scene 2, and so on). When I scroll to a new scene, its music should fade in while the old scene's music fades out.

Constraints:
The story starts muted
The Muted button controls the new sound too
Pause All stops the new music too
Do not change the template script: add new code at the end
Only the current scene's music should play.
Music should loop while the scene is active.

Output: Provide me with the code to add, with comments explaining each section and where to paste it.

Check: Turn the sound on and scroll through all 8 scenes. Check that each scene plays its own music and fades smoothly into the next one. Then press Mute and Pause All to make sure both buttons work with the music.

What I got: Background music for all 8 scenes, with smooth fade transitions between each of the tracks.
What I changed: Adjusted the sounds so they don't overlap.

Narration Prompt:

Context: I am making a scrolling story called The Seasons Within. It has 8 scenes, and each scene has its own video and background music. I want to add a narration audio file for each scene. 

Goal: I want each scene to play its own narration when it comes on screen. My files are named narr1.mp3, narr2.mp3, and so on up to narr8.mp3. Each narration should only play once.

Constraints:
Narration should only play when only when sound is on
Muted and Pause All stop the voice
The voice of the old scene stops when a new scene starts
Narration should not loop or restart while staying on the same scene
Add the new code 
Keep my background music working

Output: Give me the JavaScript code with comments explaining what each part does. Also tell me exactly where to paste it.

Check: I will turn Sound On and scroll through all 8 scenes to make sure each narration plays once, the old narration stops when I move to another scene, and the Muted and Pause All buttons work correctly.

What I got: All 8 scenes had its own proper narration with the muted and pause all buttons working.
What I changed: The code muted my audio and only played the narrations, so I went back and added that both should be playing. I also changed the volume on the audio to be more of a background sound and my narration to be louder.

Scroll effect prompt 1:

Context:I am building a scrolling story called The Seasons Within using my existing HTML. It has 8 scenes that represent different stages of identity and self-discovery.
My index HTML: <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Seasons Within</title>
<meta name="color-scheme" content="dark light" />


<style>
  :root{ --bg:#0b1020; --fg:#eaf2ff; --muted:#cbd6ea; --accent:#7cc7ff; }
  html,body{
    margin:0;height:100%;background:var(--bg);color:var(--fg);
    /*change the font */
    font:18px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,serif; overflow-x:hidden 
  }
 

  /* Intro/Outro fades */
  #pageFade, #endFade{
    position:fixed; inset:0; background:#000; z-index:9999; opacity:1; pointer-events:none;
    transition:opacity 900ms ease;
  }
  #pageFade.hide{ opacity:0; }
  #endFade{ opacity:0; }
  #endFade.show{ opacity:1; }

  .hud{position:fixed; inset:1rem 1rem auto auto; z-index:10; display:flex; gap:.5rem}
  .btn{
    border:1px solid rgba(127,199,255,.35);
    background:rgba(11,16,32,.55); color:var(--fg);
    padding:.5rem .75rem; border-radius:.65rem; cursor:pointer;
    font-family:"Spectral", serif; font-size:.95rem
  }
  .btn:focus-visible{outline:2px dashed var(--accent); outline-offset:2px}

  .scene{position:relative; min-height:100vh; display:grid; place-items:center; overflow:hidden}
  .video-wrap{position:absolute; inset:0; z-index:0; overflow:hidden}
  .video-wrap video{
    position:absolute; min-width:100%; min-height:100%; width:auto; height:auto; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(1.04);
    object-fit:cover; filter:brightness(.65) saturate(.85);
    opacity:0; transition: opacity 900ms ease, transform 2000ms ease;
    will-change:opacity, transform;
  }
  .scene.active .video-wrap video{ opacity:1; transform:translate(-50%,-50%) scale(1); }

  .scrim{position:absolute; inset:0; background:linear-gradient(to bottom,rgba(0,0,0,.28),rgba(0,0,0,.58)); z-index:1}

  .panel{
    position:relative; z-index:2; max-width:72ch; text-align:center;
    background:rgba(11,16,32,.82); border:1px solid rgba(127,199,255,.22);
    border-radius:14px; padding:1.1rem 1.3rem; margin:9vh 1rem;
    transform:translateY(16px); opacity:0; transition:opacity 700ms ease, transform 700ms ease;
    box-shadow: 0 8px 32px rgba(0,0,0,.3);
  }
  .panel.show{opacity:1; transform:none}

  /* Smaller, balanced headings */
  .panel h1, .panel h2{
    margin:.15rem 0 .5rem;
    line-height:1.08;
    font-family:"Cinzel","Spectral",serif;
    font-weight:700; letter-spacing:.015em;
    font-size: clamp(1.6rem, 4.2vw, 3.2rem);
  }

  /* Slightly reduced lead size */
  .lead{
    color:var(--muted);
    font-family:"Spectral",serif; font-weight:500;
    font-size: clamp(1.05rem, 2.1vw, 1.45rem);
    line-height:1.35; margin:0 auto;
  }

  /* One sentence per line (JS wraps in .line) */
  .lead .line{ display:block; margin:.12em 0; white-space:pre-wrap; }

  .hint{color:#cfe6ff; font-size: clamp(.95rem, 1.6vw, 1.1rem); opacity:.9; margin-top:.6rem}

  /* Progress dots */
  .dots{position:fixed; left:1rem; top:50%; transform:translateY(-50%); z-index:10; display:grid; gap:.5rem}
  .dot{width:.7rem; height:.7rem; border-radius:50%; border:1px solid rgba(127,199,255,.6); background:transparent; cursor:pointer}
  .dot.active{background:var(--accent); box-shadow:0 0 0 3px rgba(124,199,255,.25)}

  /* Positions the 3D canvas above the video (z-index: 0) and below the scrim/text (z-index: 1 & 2) */
#birdCanvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none; /* Ensures clicks/scrolls pass right through to the page */
}

/* Additional constraint: hide or freeze canvas transitions if user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  #birdCanvas {
    opacity: 0.85;
  }
}

</style>
</head>
<body>

<div id="pageFade" aria-hidden="true"></div>
<div id="endFade" aria-hidden="true"></div>

<div class="hud" role="region" aria-label="Controls">
  <button class="btn" id="muteBtn" aria-pressed="true">🔇 Muted</button>
  <button class="btn" id="pauseAllBtn">⏸ Pause All</button>
</div>

<div class="dots" id="dots" aria-label="Scene navigation"></div>

<!-- Scenes -->
<section class="scene" id="scene-1" aria-label="Spring Innocence">
  <div class="video-wrap" aria-hidden="true">
    <!--Put the first scene.mp4-->
    <video class="story-video" src="scene1.mp4" poster="scene1.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h1>Spring Innocence</h1>
     <!--Put text of the story-->
    <p class="lead">There was once a time when I felt like a bird in the breeze. Where time was abundant, with no place to be.</p>
    <div class="hint">This story contains sound and narration. Press Muted (top right) to turn them on. Then scroll.</div>
  </div>
</section>

<section class="scene" id="scene-2" aria-label="Summer Expectations">
  <div class="video-wrap" aria-hidden="true">
     <!--Put the second scene.mp4-->
    <video class="story-video" src="scene2.mp4" poster="scene2.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Summer Expectations</h2>
      <!--Put text of the story-->
    <p class="lead">As time passed, I learned expectations of who I must be. Days grew longer, but I grew weaker. Burned quickly, I ran to conform, to lock myself away, so the smiles could return.</p>
  </div>
</section>

<section class="scene" id="scene-3" aria-label="Daylight Fading">
  <div class="video-wrap" aria-hidden="true">
    <video class="story-video" src="scene3.mp4" poster="scene3.jpg" autoplay muted playsinline preload="metadata" loop></video>
    <!-- See-through 3D canvas layered directly over the video and under the scrim/panel -->
    <canvas id="birdCanvas"></canvas>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
    <h2>Daylight Fading</h2>
    <p class="lead">Somewhere between fitting in and growing up, I forget who I am. Consumed by the sun, but I'm still cold. To break free is a prison; to stay in is miserable.</p>
  </div>
</section>

<section class="scene" id="scene-4" aria-label="Autumn Calling">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 4 here-->
    <video class="story-video" src="scene4.mp4" poster="scene4.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Autumn Calling</h2>
     <!--Put the text here-->
    <p class="lead">Like leaves falling from a branch, I let myself go. To rediscover who I'm, to become my own.</p>
  </div>
</section>

<section class="scene" id="scene-5" aria-label="Winter Stillness">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 5 here-->
    <video class="story-video" src="scene5.mp4" poster="scene5.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Winter Stillness</h2>
     <!--Put the text here-->
    <p class="lead">Ashes to Ashes. I rebuild myself from the left residue. The flame I once feared became my biggest pursuit. As night once again becomes still, not a minute to waste.</p>
  </div>
</section>

<section class="scene" id="scene-6" aria-label="Choose your path ">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 6 here-->
    <video class="story-video" src="scene6.mp4" poster="scene6.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Choose your path </h2>
     <!--Put the text here-->
    <p class="lead">Must I resist the season change or let the unknown be embraced?</p>
  </div>
</section>

<section class="scene" id="scene-7" aria-label="Endless Winter">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 7 here-->
    <video class="story-video" src="scene7.mp4" poster="scene7.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Endless Winter</h2>
     <!--Put the text here-->
    <p class="lead">The cold has taken over. Winter shows no mercy with its embrace. I held on to false expectations; all that time I have waste.</p>
  </div>
</section>

<section class="scene" id="scene-8" aria-label="New Spring">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 8 here-->
    <video class="story-video" src="scene8.mp4" poster="scene8.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>New Spring</h2>
     <!--Put the text here-->
    <p class="lead">The unknown embraces me with warmth, how the colors shine bright. Like a bird once again, how I missed taking flight.</p>
  </div>
</section>



<script type="module">
/* ======= Video orchestration + transitions (unchanged) ======= */
const scenes = Array.from(document.querySelectorAll('.scene'));
const videos = scenes.map(s => s.querySelector('video'));
const panels = scenes.map(s => s.querySelector('.panel'));
const dotsWrap = document.getElementById('dots');
const muteBtn = document.getElementById('muteBtn');
const pauseAllBtn = document.getElementById('pauseAllBtn');
const pageFade = document.getElementById('pageFade');
const endFade = document.getElementById('endFade');

let muted = true, globallyPaused = false;

/* Dots */
scenes.forEach((sec, i) => {
  const b = document.createElement('button');
  b.className = 'dot';
  b.title = sec.getAttribute('aria-label') || `Scene ${i+1}`;
  b.addEventListener('click', () => sec.scrollIntoView({ behavior:'smooth' }));
  dotsWrap.appendChild(b);
});
function setDot(i, active){
  const dots = dotsWrap.children;
  for (let k=0;k<dots.length;k++) dots[k].classList.toggle('active', k===i && active);
}

/* Intro */
window.addEventListener('load', () => {
  requestAnimationFrame(() => {
    pageFade.classList.add('hide');
    activateScene(0);
    panels[0]?.classList.add('show');
    setDot(0, true);
    splitLeadSentences();
  });
});

/* Helpers */
function isInView(el, minRatio=0.3){
  const r = el.getBoundingClientRect();
  const vpH = window.innerHeight || document.documentElement.clientHeight;
  const top = Math.max(0, r.top);
  const bottom = Math.min(vpH, r.bottom);
  const visible = Math.max(0, bottom - top);
  const ratio = visible / Math.min(vpH, r.height);
  return ratio >= minRatio;
}
function activateScene(i){ scenes.forEach((s, k) => s.classList.toggle('active', k===i)); }
async function playIfPossible(v){ if (!globallyPaused) { try { await v.play(); } catch {} } }

/* Observers */
if ('IntersectionObserver' in window) {
  const sceneIO = new IntersectionObserver(entries => {
    entries.forEach(async e => {
      const i = scenes.indexOf(e.target);
      const v = videos[i];
      if (e.isIntersecting && e.intersectionRatio >= 0.3) {
        activateScene(i); v.muted = muted; await playIfPossible(v); setDot(i, true);
      } else { v.pause(); v.currentTime = Math.max(0, v.currentTime - 0.2); setDot(i, false); }
    });
  }, { threshold: [0, 0.3, 1] });
  scenes.forEach(s => sceneIO.observe(s));

  const panelIO = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting && e.intersectionRatio >= 0.3) e.target.classList.add('show'); });
  }, { threshold: [0, 0.3, 1] });
  panels.forEach(p => panelIO.observe(p));
} else {
  const onScroll = () => {
    scenes.forEach((s, i) => {
      const inView = isInView(s, 0.3);
      const v = videos[i];
      s.classList.toggle('active', inView);
      if (inView) { v.muted = muted; playIfPossible(v); setDot(i,true); panels[i]?.classList.add('show'); }
      else { v.pause(); setDot(i,false); }
    });
  };
  addEventListener('scroll', onScroll, { passive:true }); onScroll();
}

/* Scene 3 end fade */
const scene3 = document.getElementById('scene-3');
const video3 = scene3.querySelector('video');
video3.addEventListener('ended', () => {
  videos.forEach(v => v.pause());
  endFade.classList.add('show');
  setTimeout(() => endFade.classList.remove('show'), 5000);
});

/* Mobile kick */
['click','touchstart','keydown'].forEach(evt => {
  window.addEventListener(evt, async () => {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { v.muted = muted; try { await v.play(); } catch {} }
  }, { once:true, passive:true });
});

/* HUD */
muteBtn.addEventListener('click', async () => {
  muted = !muted;
  muteBtn.textContent = muted ? '🔇 Muted' : '🔊 Sound On';
  muteBtn.setAttribute('aria-pressed', String(!muted));
  videos.forEach(v => v.muted = muted);
  if (!muted) {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { try { await v.play(); } catch {} }
  }
});
pauseAllBtn.addEventListener('click', async () => {
  globallyPaused = !globallyPaused;
  pauseAllBtn.textContent = globallyPaused ? '▶️ Resume' : '⏸ Pause All';
  if (globallyPaused) videos.forEach(v => v.pause());
  else {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v) { try { await v.play(); } catch {} }
  }
});

/* Sentence-per-line */
function splitLeadSentences(){
  const leads = document.querySelectorAll('.panel .lead');
  leads.forEach(p => {
    if (p.dataset.split === '1') return;
    const text = p.textContent.trim();
    const parts = text.replace(/\s+/g,' ').match(/[^.!?]+[.!?…]?/g);
    if (!parts) return;
    p.textContent = '';
    parts.forEach(seg => {
      const t = seg.trim(); if (!t) return;
      const span = document.createElement('span');
      span.className = 'line'; span.textContent = t; p.appendChild(span);
    });
    p.dataset.split = '1';
  });
}

/* ======= Scene 3: 3D Meshy Bird Animation ======= */
import * as THREE from 'https://esm.sh/three@0.160.0';
import { GLTFLoader } from 'https://esm.sh/three@0.160.0/examples/jsm/loaders/GLTFLoader.js';

// Grab Scene 3 elements and check OS reduced-motion preference
const birdCanvas = document.getElementById('birdCanvas');
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

// Initialize transparent WebGL renderer so scene3.mp4 shows underneath
const renderer = new THREE.WebGLRenderer({ canvas: birdCanvas, alpha: true, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap DPR at 2 for smooth performance
renderer.setSize(scene3.clientWidth, scene3.clientHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;

// Set up 3D scene and camera matching standard widescreen framing
const threeScene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, scene3.clientWidth / scene3.clientHeight, 0.1, 100);
camera.position.set(0, 0, 8);

// Cool, overcast rainy lighting to match the dark green/grey foliage in scene3.mp4
const hemiLight = new THREE.HemisphereLight(0xb8d0e8, 0x263322, 1.35);
threeScene.add(hemiLight);
const dirLight = new THREE.DirectionalLight(0xdceeff, 1.1);
dirLight.position.set(3, 5, 4);
threeScene.add(dirLight);

// Load the Meshy .glb model and prepare animation state
let bird = null, mixer = null;
const loader = new GLTFLoader();
loader.load('bird.glb', (gltf) => {
  bird = gltf.scene;
  bird.scale.set(1.35, 1.35, 1.35); // Adjust scale if your Meshy export is larger/smaller
  bird.position.set(3.2, 1.1, 0);    // Start in the open rainy clearing on the right
  threeScene.add(bird);

  // If the Meshy file includes a rigged flap animation, play it automatically
  if (gltf.animations && gltf.animations.length > 0) {
    mixer = new THREE.AnimationMixer(bird);
    mixer.clipAction(gltf.animations[0]).play();
  }
});

// Keep canvas sharp and aligned if the browser window resizes
window.addEventListener('resize', () => {
  if (!scene3) return;
  camera.aspect = scene3.clientWidth / scene3.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(scene3.clientWidth, scene3.clientHeight);
});

// Smooth easing helper for natural acceleration and deceleration
const easeInOutCubic = (t) => t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;

// Main render loop synced directly to video3.currentTime
let lastFrameTime = performance.now();
function animateBird(now) {
  requestAnimationFrame(animateBird);
  const delta = (now - lastFrameTime) / 1000;
  lastFrameTime = now;

  // Constraint check: only animate when Scene 3 is visible and not globally paused
  const scene3Visible = scene3.classList.contains('active') && isInView(scene3, 0.25);
  if (!bird || globallyPaused || !scene3Visible) return;

  // Constraint check: if Reduced Motion is on, park the bird safely under the branch and render once
  if (prefersReducedMotion) {
    bird.position.set(-5.8, -0.35, -0.4); // Changed from 2.35 to -4.8 to move the bird further left and under the branch
    bird.rotation.set(0.05, 0.5, 0);
    renderer.render(threeScene, camera);
    return;
  }

  // Sync timeline to the 10-second video clock (0.0s to 10.0s)
  const t = video3.currentTime || 0;

  if (t < 4.0) {
    // PHASE 1 (0s - 4s): Flying & gliding in the open rain on the right side
    if (mixer) mixer.update(delta);
    const p = t / 4.0;
    bird.position.x = 3.2 - p * 1.6;                       // Drift gradually toward center-right
    bird.position.y = 0.8 + Math.sin(t * 3.2) * 0.28;      // Natural vertical wingbeat bobbing
    bird.position.z = Math.cos(t * 1.5) * 0.3;             // Subtle depth sway
    bird.rotation.y = -Math.PI * 0.45;                     // Facing left toward the tree branches
    bird.rotation.z = Math.sin(t * 3.2) * 0.14;            // Gentle body roll with each flap
    bird.rotation.x = 0.08;
    bird.scale.setScalar(1.35);
  } else if (t < 5.6) {
    // PHASE 2 (4.0s - 5.6s): Thunder strikes at 4s! Bird darts quickly into the left branch cover
    if (mixer) mixer.update(delta * 1.8);                  // Faster, startled wingbeats
    const dart = easeInOutCubic((t - 4.0) / 1.6);
    bird.position.x = THREE.MathUtils.lerp(1.6, -5.8, dart); // Dart into the dense left foliage
    bird.position.y = THREE.MathUtils.lerp(0.8, -0.35, dart) + Math.sin(dart * Math.PI) * 0.35; // Arc slightly upward before dipping under leaves
    bird.position.z = THREE.MathUtils.lerp(0, -0.45, dart);   // Tuck slightly deeper into the canopy
    bird.rotation.z = Math.sin(dart * Math.PI) * -0.35;       // Bank sharply into the turn
    bird.rotation.y = THREE.MathUtils.lerp(-Math.PI * 0.45, 0.55, dart); // Turn outward to watch the storm
    bird.scale.setScalar(THREE.MathUtils.lerp(1.35, 1.15, dart)); // Slightly smaller as it recedes under the branch
  } else {
    // PHASE 3 (5.6s - 10s): Sheltered & perched under the branch, breathing gently while rain falls
    const idle = t - 5.6;
    bird.position.x = -5.8;
    bird.position.y = -0.35 + Math.sin(idle * 2.2) * 0.025; // Subtle chest breathing/branch sway
    bird.position.z = -0.45;
    bird.rotation.x = 0.04;
    bird.rotation.z = Math.sin(idle * 1.4) * 0.03;          // Gentle branch wind sway
    // Nervous head/body glances watching the rain
    bird.rotation.y = 0.55 + Math.sin(idle * 1.1) * 0.18;
    bird.scale.setScalar(1.15);
  }

  renderer.render(threeScene, camera);
}
requestAnimationFrame(animateBird);


/* ===== Scene Background Music ===== */

// Create 8 background music tracks, one for each scene.
const musicTracks = Array.from({ length: 8 }, (_, i) => {

  // Load the music file for each scene (amb1.mp3, amb2.mp3, etc.).
  const audio = new Audio(`amb${i + 1}.mp3`);

  // Background music repeats while its scene is active.
  audio.loop = true;

  // Start muted until the user turns sound on.
  audio.volume = 0;
  audio.muted = true;

  return audio;
});

// Remember which scene's music is currently playing.
let currentMusicScene = -1;

// Set the duration of the music fade transition.
const musicFadeDuration = 1200;


/* ===== Scene Narration ===== */

// Create 8 narration files, one for each scene.
const narrations = Array.from({ length: 8 }, (_, i) => {

  // Load the narration file (narr1.mp3, narr2.mp3, etc.).
  const audio = new Audio(`narr${i + 1}.mp3`);

  // Narration should only play once, not loop.
  audio.loop = false;

  return audio;
});

// Remember which scene's narration is currently selected.
let currentNarrationScene = -1;

// Keep track of scenes whose narration has already played.
const playedNarrations = new Set();


/* ===== Music Fade Function ===== */

// Gradually increase or decrease the music volume.
function fadeMusic(audio, targetVolume) {

  // Clear any previous fade to prevent overlapping transitions.
  clearInterval(audio.fadeTimer);

  const startVolume = audio.volume;
  const steps = 24;
  const change = (targetVolume - startVolume) / steps;
  let step = 0;

  // Change the volume gradually.
  audio.fadeTimer = setInterval(() => {

    step++;

    audio.volume = Math.max(0, Math.min(1,
      startVolume + change * step
    ));

    // Stop the fade when the target volume is reached.
    if (step >= steps) {

      clearInterval(audio.fadeTimer);
      audio.volume = targetVolume;

      // Stop and reset music after fading out.
      if (targetVolume === 0) {
        audio.pause();
        audio.currentTime = 0;
      }
    }

  }, musicFadeDuration / steps);
}


/* ===== Stop Previous Scene Audio ===== */

// Stop the previous narration when a new scene becomes active.
function stopPreviousNarration() {

  narrations.forEach(audio => {
    audio.pause();
    audio.currentTime = 0;
  });

}


/* ===== Play Scene Narration ===== */

// Play the narration belonging to the active scene.
function playSceneNarration(index) {

  // Do not play if sound is muted or everything is paused.
  if (muted || globallyPaused) return;

  // Do not repeat narration that has already played.
  if (playedNarrations.has(index)) return;

  const audio = narrations[index];

  // Remember that this scene's narration has started.
  playedNarrations.add(index);

  // Start the narration file.
  audio.play().catch(error => {
    // Allow the narration to be attempted again if playback fails.
    playedNarrations.delete(index);
    console.warn("Narration could not play:", error);
  });

}


/* ===== Switch Music Between Scenes ===== */

// Change the background music when a new scene becomes active.
function changeSceneMusic(index) {

  // Do not restart music if the scene has not changed.
  if (index === currentMusicScene) return;

  const oldIndex = currentMusicScene;
  currentMusicScene = index;

  // Fade out the previous scene's music.
  if (oldIndex !== -1) {
    fadeMusic(musicTracks[oldIndex], 0);
  }

  // Select the new scene's music.
  const newAudio = musicTracks[index];

  // Only play music when sound is on and Pause All is inactive.
  if (!muted && !globallyPaused) {

    newAudio.muted = false;
    newAudio.volume = 0;

    // Start the new music and gradually fade it in.
    newAudio.play().then(() => {
      fadeMusic(newAudio, 0.10);
    }).catch(error => {
      console.warn("Background music could not play:", error);
    });

  }

}


/* ===== Detect the Visible Scene ===== */

// Store the visibility of all eight scenes.
const audioRatios = new Array(8).fill(0);

// Observe which scene is currently most visible.
const audioObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const index = scenes.indexOf(entry.target);

    if (index !== -1) {
      audioRatios[index] = entry.intersectionRatio;
    }

  });

  // Find the scene taking up the largest visible area.
  let bestIndex = -1;
  let bestRatio = 0.3;

  audioRatios.forEach((ratio, index) => {

    if (ratio > bestRatio) {
      bestRatio = ratio;
      bestIndex = index;
    }

  });

  // Only switch audio when a valid scene is visible.
  if (bestIndex !== -1 && bestIndex !== currentMusicScene) {

    // Stop the previous scene's narration.
    stopPreviousNarration();

    // Remember the new narration scene.
    currentNarrationScene = bestIndex;

    // Change the background music.
    changeSceneMusic(bestIndex);

    // Play the new scene's narration if sound is on.
    playSceneNarration(bestIndex);

  }

}, { threshold: [0, 0.3, 0.6, 1] });

// Observe all eight scenes.
scenes.forEach(scene => {
  audioObserver.observe(scene);
});


/* ===== Connect Audio to the Mute Button ===== */

// Make Sound On and Muted control both music and narration.
muteBtn.addEventListener('click', () => {

  // Apply the current mute setting to all background music.
  musicTracks.forEach(audio => {
    audio.muted = muted;
  });

  // Apply the current mute setting to all narration.
  narrations.forEach(audio => {
    audio.muted = muted;
  });

  // When sound is turned on, start the current scene's audio.
  if (!muted && !globallyPaused) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Play the current scene's narration if it has not played yet.
    if (currentNarrationScene !== -1) {
      playSceneNarration(currentNarrationScene);
    }

  }

});


/* ===== Connect Audio to the Pause All Button ===== */

// Make Pause All control both background music and narration.
pauseAllBtn.addEventListener('click', () => {

  // Pause all audio when Pause All is pressed.
  if (globallyPaused) {

    musicTracks.forEach(audio => audio.pause());
    narrations.forEach(audio => audio.pause());

  } else if (!muted) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Resume the current narration from where it stopped.
    if (currentNarrationScene !== -1) {

      const narration = narrations[currentNarrationScene];

      if (!playedNarrations.has(currentNarrationScene)) {
        playSceneNarration(currentNarrationScene);
      } else {
        narration.play().catch(() => {});
      }

    }

  }

});


/* ===== Seasonal Color Transition Effect ===== */

// Select all 8 story scenes.
const seasonalScenes = document.querySelectorAll('.scene');

// Watch the scenes as the viewer scrolls.
const seasonalObserver = new IntersectionObserver((entries) => {

  entries.forEach(entry => {

    // Check if the scene is visible on screen.
    if (entry.isIntersecting) {

      // Add the active class to the visible scene.
      entry.target.classList.add('season-active');

    } else {

      // Remove the class when the scene is no longer visible.
      entry.target.classList.remove('season-active');

    }

  });

</script>
</body>
</html>

Goal:I want the background colors and atmosphere to change as the viewer scrolls through each scene. Spring should feel light and peaceful, summer warm, the middle scenes darker and more emotional, and the final scene bright and hopeful.

Constraints:
Do not change the template script
Add new code at the end
Make sure the text stays easy to read.
No library I cannot explain
Contrast stays 4.5 : 1 or higher
Keep the transitions smooth.
Make sure the colors match the mood of each scene.

Output:Give me the CSS and JavaScript code with comments explaining what each part does. Tell me exactly where to paste the code.

Check: Scroll through all 8 scenes and check that the colors change with each scene. Make sure the transitions are smooth and the final scene feels brighter and more hopeful.

What I got: All 8 background colors that match each scene and changes as i scroll.
What I changed: The brightness and saturations to fit the theme better depending on the scene.

Scroll effect prompt 2:

Context:I am working on my scrolling story called The Seasons Within. It has 8 scenes, and each scene has its own title and story text. I want to make the text more interactive as the viewer scrolls through my story. Here is my index HTML: <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Seasons Within</title>
<meta name="color-scheme" content="dark light" />


<style>
  :root{ --bg:#0b1020; --fg:#eaf2ff; --muted:#cbd6ea; --accent:#7cc7ff; }
  html,body{
    margin:0;height:100%;background:var(--bg);color:var(--fg);
    /*change the font */
    font:18px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,serif; overflow-x:hidden 
  }
 

  /* Intro/Outro fades */
  #pageFade, #endFade{
    position:fixed; inset:0; background:#000; z-index:9999; opacity:1; pointer-events:none;
    transition:opacity 900ms ease;
  }
  #pageFade.hide{ opacity:0; }
  #endFade{ opacity:0; }
  #endFade.show{ opacity:1; }

  .hud{position:fixed; inset:1rem 1rem auto auto; z-index:10; display:flex; gap:.5rem}
  .btn{
    border:1px solid rgba(127,199,255,.35);
    background:rgba(11,16,32,.55); color:var(--fg);
    padding:.5rem .75rem; border-radius:.65rem; cursor:pointer;
    font-family:"Spectral", serif; font-size:.95rem
  }
  .btn:focus-visible{outline:2px dashed var(--accent); outline-offset:2px}

  .scene{position:relative; min-height:100vh; display:grid; place-items:center; overflow:hidden}
  .video-wrap{position:absolute; inset:0; z-index:0; overflow:hidden}
  .video-wrap video{
    position:absolute; min-width:100%; min-height:100%; width:auto; height:auto; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(1.04);
    object-fit:cover; filter:brightness(.65) saturate(.85);
    opacity:0; transition: opacity 900ms ease, transform 2000ms ease;
    will-change:opacity, transform;
  }
  .scene.active .video-wrap video{ opacity:1; transform:translate(-50%,-50%) scale(1); }

  .scrim{position:absolute; inset:0; background:linear-gradient(to bottom,rgba(0,0,0,.28),rgba(0,0,0,.58)); z-index:1}

  .panel{
    position:relative; z-index:2; max-width:72ch; text-align:center;
    background:rgba(11,16,32,.82); border:1px solid rgba(127,199,255,.22);
    border-radius:14px; padding:1.1rem 1.3rem; margin:9vh 1rem;
    transform:translateY(16px); opacity:0; transition:opacity 700ms ease, transform 700ms ease;
    box-shadow: 0 8px 32px rgba(0,0,0,.3);
  }
  .panel.show{opacity:1; transform:none}

  /* Smaller, balanced headings */
  .panel h1, .panel h2{
    margin:.15rem 0 .5rem;
    line-height:1.08;
    font-family:"Cinzel","Spectral",serif;
    font-weight:700; letter-spacing:.015em;
    font-size: clamp(1.6rem, 4.2vw, 3.2rem);
  }

  /* Slightly reduced lead size */
  .lead{
    color:var(--muted);
    font-family:"Spectral",serif; font-weight:500;
    font-size: clamp(1.05rem, 2.1vw, 1.45rem);
    line-height:1.35; margin:0 auto;
  }

  /* One sentence per line (JS wraps in .line) */
  .lead .line{ display:block; margin:.12em 0; white-space:pre-wrap; }

  .hint{color:#cfe6ff; font-size: clamp(.95rem, 1.6vw, 1.1rem); opacity:.9; margin-top:.6rem}

  /* Progress dots */
  .dots{position:fixed; left:1rem; top:50%; transform:translateY(-50%); z-index:10; display:grid; gap:.5rem}
  .dot{width:.7rem; height:.7rem; border-radius:50%; border:1px solid rgba(127,199,255,.6); background:transparent; cursor:pointer}
  .dot.active{background:var(--accent); box-shadow:0 0 0 3px rgba(124,199,255,.25)}

  /* Positions the 3D canvas above the video (z-index: 0) and below the scrim/text (z-index: 1 & 2) */
#birdCanvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none; /* Ensures clicks/scrolls pass right through to the page */
}

/* Additional constraint: hide or freeze canvas transitions if user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  #birdCanvas {
    opacity: 0.85;
  }
}

/* ===== Seasonal Color Transitions ===== */

/* Smoothly transition the scene's background color */
.scene {
  transition: background-color 1.2s ease;
}

/* Spring - soft green and peaceful */
#scene-1 {
  background-color: #A8B98A;
}

/* Summer - warm golden atmosphere */
#scene-2 {
  background-color: #D6B477;
}

/* Daylight Fading - darker purple atmosphere */
#scene-3 {
  background-color: #40334D;
}

/* Autumn - warm earthy colors */
#scene-4 {
  background-color: #A66F50;
}

/* Winter - cool blue atmosphere */
#scene-5 {
  background-color: #718FA4;
}

/* Choose Your Path - darker purple atmosphere */
#scene-6 {
  background-color: #594B68;
}

/* Resist - cold and dark winter */
#scene-7 {
  background-color: #293C4B;
}

/* Embrace - bright and hopeful spring */
#scene-8 {
  background-color: #A8B98A;
}

</style>
</head>
<body>

<div id="pageFade" aria-hidden="true"></div>
<div id="endFade" aria-hidden="true"></div>

<div class="hud" role="region" aria-label="Controls">
  <button class="btn" id="muteBtn" aria-pressed="true">🔇 Muted</button>
  <button class="btn" id="pauseAllBtn">⏸ Pause All</button>
</div>

<div class="dots" id="dots" aria-label="Scene navigation"></div>

<!-- Scenes -->
<section class="scene" id="scene-1" aria-label="Spring Innocence">
  <div class="video-wrap" aria-hidden="true">
    <!--Put the first scene.mp4-->
    <video class="story-video" src="scene1.mp4" poster="scene1.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h1>Spring Innocence</h1>
     <!--Put text of the story-->
    <p class="lead">There was once a time when I felt like a bird in the breeze. Where time was abundant, with no place to be.</p>
    <div class="hint">This story contains sound and narration. Press Muted (top right) to turn them on. Then scroll.</div>
  </div>
</section>

<section class="scene" id="scene-2" aria-label="Summer Expectations">
  <div class="video-wrap" aria-hidden="true">
     <!--Put the second scene.mp4-->
    <video class="story-video" src="scene2.mp4" poster="scene2.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Summer Expectations</h2>
      <!--Put text of the story-->
    <p class="lead">As time passed, I learned expectations of who I must be. Days grew longer, but I grew weaker. Burned quickly, I ran to conform, to lock myself away, so the smiles could return.</p>
  </div>
</section>

<section class="scene" id="scene-3" aria-label="Daylight Fading">
  <div class="video-wrap" aria-hidden="true">
    <video class="story-video" src="scene3.mp4" poster="scene3.jpg" autoplay muted playsinline preload="metadata" loop></video>
    <!-- See-through 3D canvas layered directly over the video and under the scrim/panel -->
    <canvas id="birdCanvas"></canvas>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
    <h2>Daylight Fading</h2>
    <p class="lead">Somewhere between fitting in and growing up, I forget who I am. Consumed by the sun, but I'm still cold. To break free is a prison; to stay in is miserable.</p>
  </div>
</section>

<section class="scene" id="scene-4" aria-label="Autumn Calling">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 4 here-->
    <video class="story-video" src="scene4.mp4" poster="scene4.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Autumn Calling</h2>
     <!--Put the text here-->
    <p class="lead">Like leaves falling from a branch, I let myself go. To rediscover who I'm, to become my own.</p>
  </div>
</section>

<section class="scene" id="scene-5" aria-label="Winter Stillness">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 5 here-->
    <video class="story-video" src="scene5.mp4" poster="scene5.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Winter Stillness</h2>
     <!--Put the text here-->
    <p class="lead">Ashes to Ashes. I rebuild myself from the left residue. The flame I once feared became my biggest pursuit. As night once again becomes still, not a minute to waste.</p>
  </div>
</section>

<section class="scene" id="scene-6" aria-label="Choose your path ">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 6 here-->
    <video class="story-video" src="scene6.mp4" poster="scene6.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Choose your path </h2>
     <!--Put the text here-->
    <p class="lead">Must I resist the season change or let the unknown be embraced?</p>
  </div>
</section>

<section class="scene" id="scene-7" aria-label="Endless Winter">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 7 here-->
    <video class="story-video" src="scene7.mp4" poster="scene7.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Endless Winter</h2>
     <!--Put the text here-->
    <p class="lead">The cold has taken over. Winter shows no mercy with its embrace. I held on to false expectations; all that time I have waste.</p>
  </div>
</section>

<section class="scene" id="scene-8" aria-label="New Spring">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 8 here-->
    <video class="story-video" src="scene8.mp4" poster="scene8.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>New Spring</h2>
     <!--Put the text here-->
    <p class="lead">The unknown embraces me with warmth, how the colors shine bright. Like a bird once again, how I missed taking flight.</p>
  </div>
</section>



<script type="module">
/* ======= Video orchestration + transitions (unchanged) ======= */
const scenes = Array.from(document.querySelectorAll('.scene'));
const videos = scenes.map(s => s.querySelector('video'));
const panels = scenes.map(s => s.querySelector('.panel'));
const dotsWrap = document.getElementById('dots');
const muteBtn = document.getElementById('muteBtn');
const pauseAllBtn = document.getElementById('pauseAllBtn');
const pageFade = document.getElementById('pageFade');
const endFade = document.getElementById('endFade');

let muted = true, globallyPaused = false;

/* Dots */
scenes.forEach((sec, i) => {
  const b = document.createElement('button');
  b.className = 'dot';
  b.title = sec.getAttribute('aria-label') || `Scene ${i+1}`;
  b.addEventListener('click', () => sec.scrollIntoView({ behavior:'smooth' }));
  dotsWrap.appendChild(b);
});
function setDot(i, active){
  const dots = dotsWrap.children;
  for (let k=0;k<dots.length;k++) dots[k].classList.toggle('active', k===i && active);
}

/* Intro */
window.addEventListener('load', () => {
  requestAnimationFrame(() => {
    pageFade.classList.add('hide');
    activateScene(0);
    panels[0]?.classList.add('show');
    setDot(0, true);
    splitLeadSentences();
  });
});

/* Helpers */
function isInView(el, minRatio=0.3){
  const r = el.getBoundingClientRect();
  const vpH = window.innerHeight || document.documentElement.clientHeight;
  const top = Math.max(0, r.top);
  const bottom = Math.min(vpH, r.bottom);
  const visible = Math.max(0, bottom - top);
  const ratio = visible / Math.min(vpH, r.height);
  return ratio >= minRatio;
}
function activateScene(i){ scenes.forEach((s, k) => s.classList.toggle('active', k===i)); }
async function playIfPossible(v){ if (!globallyPaused) { try { await v.play(); } catch {} } }

/* Observers */
if ('IntersectionObserver' in window) {
  const sceneIO = new IntersectionObserver(entries => {
    entries.forEach(async e => {
      const i = scenes.indexOf(e.target);
      const v = videos[i];
      if (e.isIntersecting && e.intersectionRatio >= 0.3) {
        activateScene(i); v.muted = muted; await playIfPossible(v); setDot(i, true);
      } else { v.pause(); v.currentTime = Math.max(0, v.currentTime - 0.2); setDot(i, false); }
    });
  }, { threshold: [0, 0.3, 1] });
  scenes.forEach(s => sceneIO.observe(s));

  const panelIO = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting && e.intersectionRatio >= 0.3) e.target.classList.add('show'); });
  }, { threshold: [0, 0.3, 1] });
  panels.forEach(p => panelIO.observe(p));
} else {
  const onScroll = () => {
    scenes.forEach((s, i) => {
      const inView = isInView(s, 0.3);
      const v = videos[i];
      s.classList.toggle('active', inView);
      if (inView) { v.muted = muted; playIfPossible(v); setDot(i,true); panels[i]?.classList.add('show'); }
      else { v.pause(); setDot(i,false); }
    });
  };
  addEventListener('scroll', onScroll, { passive:true }); onScroll();
}

/* Scene 3 end fade */
const scene3 = document.getElementById('scene-3');
const video3 = scene3.querySelector('video');
video3.addEventListener('ended', () => {
  videos.forEach(v => v.pause());
  endFade.classList.add('show');
  setTimeout(() => endFade.classList.remove('show'), 5000);
});

/* Mobile kick */
['click','touchstart','keydown'].forEach(evt => {
  window.addEventListener(evt, async () => {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { v.muted = muted; try { await v.play(); } catch {} }
  }, { once:true, passive:true });
});

/* HUD */
muteBtn.addEventListener('click', async () => {
  muted = !muted;
  muteBtn.textContent = muted ? '🔇 Muted' : '🔊 Sound On';
  muteBtn.setAttribute('aria-pressed', String(!muted));
  videos.forEach(v => v.muted = muted);
  if (!muted) {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { try { await v.play(); } catch {} }
  }
});
pauseAllBtn.addEventListener('click', async () => {
  globallyPaused = !globallyPaused;
  pauseAllBtn.textContent = globallyPaused ? '▶️ Resume' : '⏸ Pause All';
  if (globallyPaused) videos.forEach(v => v.pause());
  else {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v) { try { await v.play(); } catch {} }
  }
});

/* Sentence-per-line */
function splitLeadSentences(){
  const leads = document.querySelectorAll('.panel .lead');
  leads.forEach(p => {
    if (p.dataset.split === '1') return;
    const text = p.textContent.trim();
    const parts = text.replace(/\s+/g,' ').match(/[^.!?]+[.!?…]?/g);
    if (!parts) return;
    p.textContent = '';
    parts.forEach(seg => {
      const t = seg.trim(); if (!t) return;
      const span = document.createElement('span');
      span.className = 'line'; span.textContent = t; p.appendChild(span);
    });
    p.dataset.split = '1';
  });
}

/* ======= Scene 3: 3D Meshy Bird Animation ======= */
import * as THREE from 'https://esm.sh/three@0.160.0';
import { GLTFLoader } from 'https://esm.sh/three@0.160.0/examples/jsm/loaders/GLTFLoader.js';

// Grab Scene 3 elements and check OS reduced-motion preference
const birdCanvas = document.getElementById('birdCanvas');
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

// Initialize transparent WebGL renderer so scene3.mp4 shows underneath
const renderer = new THREE.WebGLRenderer({ canvas: birdCanvas, alpha: true, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap DPR at 2 for smooth performance
renderer.setSize(scene3.clientWidth, scene3.clientHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;

// Set up 3D scene and camera matching standard widescreen framing
const threeScene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, scene3.clientWidth / scene3.clientHeight, 0.1, 100);
camera.position.set(0, 0, 8);

// Cool, overcast rainy lighting to match the dark green/grey foliage in scene3.mp4
const hemiLight = new THREE.HemisphereLight(0xb8d0e8, 0x263322, 1.35);
threeScene.add(hemiLight);
const dirLight = new THREE.DirectionalLight(0xdceeff, 1.1);
dirLight.position.set(3, 5, 4);
threeScene.add(dirLight);

// Load the Meshy .glb model and prepare animation state
let bird = null, mixer = null;
const loader = new GLTFLoader();
loader.load('bird.glb', (gltf) => {
  bird = gltf.scene;
  bird.scale.set(1.35, 1.35, 1.35); // Adjust scale if your Meshy export is larger/smaller
  bird.position.set(3.2, 1.1, 0);    // Start in the open rainy clearing on the right
  threeScene.add(bird);

  // If the Meshy file includes a rigged flap animation, play it automatically
  if (gltf.animations && gltf.animations.length > 0) {
    mixer = new THREE.AnimationMixer(bird);
    mixer.clipAction(gltf.animations[0]).play();
  }
});

// Keep canvas sharp and aligned if the browser window resizes
window.addEventListener('resize', () => {
  if (!scene3) return;
  camera.aspect = scene3.clientWidth / scene3.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(scene3.clientWidth, scene3.clientHeight);
});

// Smooth easing helper for natural acceleration and deceleration
const easeInOutCubic = (t) => t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;

// Main render loop synced directly to video3.currentTime
let lastFrameTime = performance.now();
function animateBird(now) {
  requestAnimationFrame(animateBird);
  const delta = (now - lastFrameTime) / 1000;
  lastFrameTime = now;

  // Constraint check: only animate when Scene 3 is visible and not globally paused
  const scene3Visible = scene3.classList.contains('active') && isInView(scene3, 0.25);
  if (!bird || globallyPaused || !scene3Visible) return;

  // Constraint check: if Reduced Motion is on, park the bird safely under the branch and render once
  if (prefersReducedMotion) {
    bird.position.set(-5.8, -0.35, -0.4); // Changed from 2.35 to -4.8 to move the bird further left and under the branch
    bird.rotation.set(0.05, 0.5, 0);
    renderer.render(threeScene, camera);
    return;
  }

  // Sync timeline to the 10-second video clock (0.0s to 10.0s)
  const t = video3.currentTime || 0;

  if (t < 4.0) {
    // PHASE 1 (0s - 4s): Flying & gliding in the open rain on the right side
    if (mixer) mixer.update(delta);
    const p = t / 4.0;
    bird.position.x = 3.2 - p * 1.6;                       // Drift gradually toward center-right
    bird.position.y = 0.8 + Math.sin(t * 3.2) * 0.28;      // Natural vertical wingbeat bobbing
    bird.position.z = Math.cos(t * 1.5) * 0.3;             // Subtle depth sway
    bird.rotation.y = -Math.PI * 0.45;                     // Facing left toward the tree branches
    bird.rotation.z = Math.sin(t * 3.2) * 0.14;            // Gentle body roll with each flap
    bird.rotation.x = 0.08;
    bird.scale.setScalar(1.35);
  } else if (t < 5.6) {
    // PHASE 2 (4.0s - 5.6s): Thunder strikes at 4s! Bird darts quickly into the left branch cover
    if (mixer) mixer.update(delta * 1.8);                  // Faster, startled wingbeats
    const dart = easeInOutCubic((t - 4.0) / 1.6);
    bird.position.x = THREE.MathUtils.lerp(1.6, -5.8, dart); // Dart into the dense left foliage
    bird.position.y = THREE.MathUtils.lerp(0.8, -0.35, dart) + Math.sin(dart * Math.PI) * 0.35; // Arc slightly upward before dipping under leaves
    bird.position.z = THREE.MathUtils.lerp(0, -0.45, dart);   // Tuck slightly deeper into the canopy
    bird.rotation.z = Math.sin(dart * Math.PI) * -0.35;       // Bank sharply into the turn
    bird.rotation.y = THREE.MathUtils.lerp(-Math.PI * 0.45, 0.55, dart); // Turn outward to watch the storm
    bird.scale.setScalar(THREE.MathUtils.lerp(1.35, 1.15, dart)); // Slightly smaller as it recedes under the branch
  } else {
    // PHASE 3 (5.6s - 10s): Sheltered & perched under the branch, breathing gently while rain falls
    const idle = t - 5.6;
    bird.position.x = -5.8;
    bird.position.y = -0.35 + Math.sin(idle * 2.2) * 0.025; // Subtle chest breathing/branch sway
    bird.position.z = -0.45;
    bird.rotation.x = 0.04;
    bird.rotation.z = Math.sin(idle * 1.4) * 0.03;          // Gentle branch wind sway
    // Nervous head/body glances watching the rain
    bird.rotation.y = 0.55 + Math.sin(idle * 1.1) * 0.18;
    bird.scale.setScalar(1.15);
  }

  renderer.render(threeScene, camera);
}
requestAnimationFrame(animateBird);


/* ===== Scene Background Music ===== */

// Create 8 background music tracks, one for each scene.
const musicTracks = Array.from({ length: 8 }, (_, i) => {

  // Load the music file for each scene (amb1.mp3, amb2.mp3, etc.).
  const audio = new Audio(`amb${i + 1}.mp3`);

  // Background music repeats while its scene is active.
  audio.loop = true;

  // Start muted until the user turns sound on.
  audio.volume = 0;
  audio.muted = true;

  return audio;
});

// Remember which scene's music is currently playing.
let currentMusicScene = -1;

// Set the duration of the music fade transition.
const musicFadeDuration = 1200;


/* ===== Scene Narration ===== */

// Create 8 narration files, one for each scene.
const narrations = Array.from({ length: 8 }, (_, i) => {

  // Load the narration file (narr1.mp3, narr2.mp3, etc.).
  const audio = new Audio(`narr${i + 1}.mp3`);

  // Narration should only play once, not loop.
  audio.loop = false;

  return audio;
});

// Remember which scene's narration is currently selected.
let currentNarrationScene = -1;

// Keep track of scenes whose narration has already played.
const playedNarrations = new Set();


/* ===== Music Fade Function ===== */

// Gradually increase or decrease the music volume.
function fadeMusic(audio, targetVolume) {

  // Clear any previous fade to prevent overlapping transitions.
  clearInterval(audio.fadeTimer);

  const startVolume = audio.volume;
  const steps = 24;
  const change = (targetVolume - startVolume) / steps;
  let step = 0;

  // Change the volume gradually.
  audio.fadeTimer = setInterval(() => {

    step++;

    audio.volume = Math.max(0, Math.min(1,
      startVolume + change * step
    ));

    // Stop the fade when the target volume is reached.
    if (step >= steps) {

      clearInterval(audio.fadeTimer);
      audio.volume = targetVolume;

      // Stop and reset music after fading out.
      if (targetVolume === 0) {
        audio.pause();
        audio.currentTime = 0;
      }
    }

  }, musicFadeDuration / steps);
}


/* ===== Stop Previous Scene Audio ===== */

// Stop the previous narration when a new scene becomes active.
function stopPreviousNarration() {

  narrations.forEach(audio => {
    audio.pause();
    audio.currentTime = 0;
  });

}


/* ===== Play Scene Narration ===== */

// Play the narration belonging to the active scene.
function playSceneNarration(index) {

  // Do not play if sound is muted or everything is paused.
  if (muted || globallyPaused) return;

  // Do not repeat narration that has already played.
  if (playedNarrations.has(index)) return;

  const audio = narrations[index];

  // Remember that this scene's narration has started.
  playedNarrations.add(index);

  // Start the narration file.
  audio.play().catch(error => {
    // Allow the narration to be attempted again if playback fails.
    playedNarrations.delete(index);
    console.warn("Narration could not play:", error);
  });

}


/* ===== Switch Music Between Scenes ===== */

// Change the background music when a new scene becomes active.
function changeSceneMusic(index) {

  // Do not restart music if the scene has not changed.
  if (index === currentMusicScene) return;

  const oldIndex = currentMusicScene;
  currentMusicScene = index;

  // Fade out the previous scene's music.
  if (oldIndex !== -1) {
    fadeMusic(musicTracks[oldIndex], 0);
  }

  // Select the new scene's music.
  const newAudio = musicTracks[index];

  // Only play music when sound is on and Pause All is inactive.
  if (!muted && !globallyPaused) {

    newAudio.muted = false;
    newAudio.volume = 0;

    // Start the new music and gradually fade it in.
    newAudio.play().then(() => {
      fadeMusic(newAudio, 0.10);
    }).catch(error => {
      console.warn("Background music could not play:", error);
    });

  }

}


/* ===== Detect the Visible Scene ===== */

// Store the visibility of all eight scenes.
const audioRatios = new Array(8).fill(0);

// Observe which scene is currently most visible.
const audioObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const index = scenes.indexOf(entry.target);

    if (index !== -1) {
      audioRatios[index] = entry.intersectionRatio;
    }

  });

  // Find the scene taking up the largest visible area.
  let bestIndex = -1;
  let bestRatio = 0.3;

  audioRatios.forEach((ratio, index) => {

    if (ratio > bestRatio) {
      bestRatio = ratio;
      bestIndex = index;
    }

  });

  // Only switch audio when a valid scene is visible.
  if (bestIndex !== -1 && bestIndex !== currentMusicScene) {

    // Stop the previous scene's narration.
    stopPreviousNarration();

    // Remember the new narration scene.
    currentNarrationScene = bestIndex;

    // Change the background music.
    changeSceneMusic(bestIndex);

    // Play the new scene's narration if sound is on.
    playSceneNarration(bestIndex);

  }

}, { threshold: [0, 0.3, 0.6, 1] });

// Observe all eight scenes.
scenes.forEach(scene => {
  audioObserver.observe(scene);
});


/* ===== Connect Audio to the Mute Button ===== */

// Make Sound On and Muted control both music and narration.
muteBtn.addEventListener('click', () => {

  // Apply the current mute setting to all background music.
  musicTracks.forEach(audio => {
    audio.muted = muted;
  });

  // Apply the current mute setting to all narration.
  narrations.forEach(audio => {
    audio.muted = muted;
  });

  // When sound is turned on, start the current scene's audio.
  if (!muted && !globallyPaused) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Play the current scene's narration if it has not played yet.
    if (currentNarrationScene !== -1) {
      playSceneNarration(currentNarrationScene);
    }

  }

});


/* ===== Connect Audio to the Pause All Button ===== */

// Make Pause All control both background music and narration.
pauseAllBtn.addEventListener('click', () => {

  // Pause all audio when Pause All is pressed.
  if (globallyPaused) {

    musicTracks.forEach(audio => audio.pause());
    narrations.forEach(audio => audio.pause());

  } else if (!muted) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Resume the current narration from where it stopped.
    if (currentNarrationScene !== -1) {

      const narration = narrations[currentNarrationScene];

      if (!playedNarrations.has(currentNarrationScene)) {
        playSceneNarration(currentNarrationScene);
      } else {
        narration.play().catch(() => {});
      }

    }

  }

});


/* ===== Seasonal Color Transition Effect ===== */

// Select all 8 story scenes.
const seasonalScenes = document.querySelectorAll('.scene');

// Watch the scenes as the viewer scrolls.
const seasonalObserver = new IntersectionObserver((entries) => {

  entries.forEach(entry => {

    // Check if the scene is visible on screen.
    if (entry.isIntersecting) {

      // Add the active class to the visible scene.
      entry.target.classList.add('season-active');

    } else {

      // Remove the class when the scene is no longer visible.
      entry.target.classList.remove('season-active');

    }

  });

}, {
  threshold: 0.5
});

// Apply the observer to every scene.
seasonalScenes.forEach(scene => {
  seasonalObserver.observe(scene);
});


</script>
</body>
</html>

Goal: I want each sentence in the story to appear one at a time when the viewer scrolls to a scene. I want this effect to work across all 8 scenes so the viewer can read each line at their own pace.

Constraints:
Do not change the template script
Add new code at the end
Add new code at the end
Contrast stays 4.5 : 1 or higher
Keep the text easy to read.
Make sure the sentences do not appear all at once.

Output: Give me the CSS and JavaScript code with comments explaining what each part does. Tell me exactly where to paste each piece of code.

Check: I will scroll through all 8 scenes and check that each sentence appears one at a time. I want to make sure the text appears smooth, stays readable, and works every time I enter a new scene.

What I got: All 8 scenes had each line arriving one at a time. 
What I changed: The speed in which the text arrive at, I set it to 2.5 instead of 1.1 seconds, so the viewers can follow along as I narrate.

Scroll effect prompt 3:

Context: My story follows eight scenes representing different seasons and stages of personal growth. I want have a bird on the screen that moves left to right to show how the viewer progress throught the story. Here is my HTML: <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Seasons Within</title>
<meta name="color-scheme" content="dark light" />


<style>
  :root{ --bg:#0b1020; --fg:#eaf2ff; --muted:#cbd6ea; --accent:#7cc7ff; }
  html,body{
  margin:0;
  height:100%;
  background:var(--bg);
  color:var(--fg);
  font:18px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,serif;
  overflow-x:hidden;
}
 

  /* Intro/Outro fades */
  #pageFade, #endFade{
    position:fixed; inset:0; background:#000; z-index:9999; opacity:1; pointer-events:none;
    transition:opacity 900ms ease;
  }
  #pageFade.hide{ opacity:0; }
  #endFade{ opacity:0; }
  #endFade.show{ opacity:1; }

  .hud{position:fixed; inset:1rem 1rem auto auto; z-index:10; display:flex; gap:.5rem}
  .btn{
    border:1px solid rgba(127,199,255,.35);
    background:rgba(11,16,32,.55); color:var(--fg);
    padding:.5rem .75rem; border-radius:.65rem; cursor:pointer;
    font-family:"Spectral", serif; font-size:.95rem
  }
  .btn:focus-visible{outline:2px dashed var(--accent); outline-offset:2px}

  .scene{position:relative; min-height:100vh; display:grid; place-items:center; overflow:hidden}
  .video-wrap{position:absolute; inset:0; z-index:0; overflow:hidden}
  .video-wrap video{
    position:absolute; min-width:100%; min-height:100%; width:auto; height:auto; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(1.04);
    object-fit:cover; filter:brightness(.65) saturate(.85);
    opacity:0; transition: opacity 900ms ease, transform 2000ms ease;
    will-change:opacity, transform;
  }
  .scene.active .video-wrap video{ opacity:1; transform:translate(-50%,-50%) scale(1); }

  .scrim{position:absolute; inset:0; background:linear-gradient(to bottom,rgba(0,0,0,.28),rgba(0,0,0,.58)); z-index:1}

  .panel{
    position:relative; z-index:2; max-width:72ch; text-align:center;
    background:rgba(11,16,32,.82); border:1px solid rgba(127,199,255,.22);
    border-radius:14px; padding:1.1rem 1.3rem; margin:9vh 1rem;
    transform:translateY(16px); opacity:0; transition:opacity 700ms ease, transform 700ms ease;
    box-shadow: 0 8px 32px rgba(0,0,0,.3);
  }
  .panel.show{opacity:1; transform:none}

  /* Smaller, balanced headings */
  .panel h1, .panel h2{
    margin:.15rem 0 .5rem;
    line-height:1.08;
    font-family:"Cinzel","Spectral",serif;
    font-weight:700; letter-spacing:.015em;
    font-size: clamp(1.6rem, 4.2vw, 3.2rem);
  }

  /* Slightly reduced lead size */
  .lead{
    color:var(--muted);
    font-family:"Spectral",serif; font-weight:500;
    font-size: clamp(1.05rem, 2.1vw, 1.45rem);
    line-height:1.35; margin:0 auto;
  }

  /* One sentence per line (JS wraps in .line) */
  .lead .line{ display:block; margin:.12em 0; white-space:pre-wrap; }

  .hint{color:#cfe6ff; font-size: clamp(.95rem, 1.6vw, 1.1rem); opacity:.9; margin-top:.6rem}

  /* Progress dots */
  .dots{position:fixed; left:1rem; top:50%; transform:translateY(-50%); z-index:10; display:grid; gap:.5rem}
  .dot{width:.7rem; height:.7rem; border-radius:50%; border:1px solid rgba(127,199,255,.6); background:transparent; cursor:pointer}
  .dot.active{background:var(--accent); box-shadow:0 0 0 3px rgba(124,199,255,.25)}

  /* Positions the 3D canvas above the video (z-index: 0) and below the scrim/text (z-index: 1 & 2) */
#birdCanvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none; /* Ensures clicks/scrolls pass right through to the page */
}

/* Additional constraint: hide or freeze canvas transitions if user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  #birdCanvas {
    opacity: 0.85;
  }
}

/* ===== Seasonal Color Transitions ===== */

/* Smoothly transition the scene's background color */
.scene {
  transition: background-color 1.2s ease;
}

/* Spring - soft green and peaceful */
#scene-1 {
  background-color: #A8B98A;
}

/* Summer - warm golden atmosphere */
#scene-2 {
  background-color: #D6B477;
}

/* Daylight Fading - darker purple atmosphere */
#scene-3 {
  background-color: #40334D;
}

/* Autumn - warm earthy colors */
#scene-4 {
  background-color: #A66F50;
}

/* Winter - cool blue atmosphere */
#scene-5 {
  background-color: #718FA4;
}

/* Choose Your Path - darker purple atmosphere */
#scene-6 {
  background-color: #594B68;
}

/* Resist - cold and dark winter */
#scene-7 {
  background-color: #293C4B;
}

/* Embrace - bright and hopeful spring */
#scene-8 {
  background-color: #A8B98A;
}


/* ===== Scroll Effect 2: Sentence Reveal ===== */

/* Keep each sentence hidden before it is revealed. */
.panel .lead .line {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 800ms ease, transform 800ms ease;
}

/* Reveal each sentence smoothly. */
.panel .lead .line.line-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Respect visitors who prefer reduced motion. */
@media (prefers-reduced-motion: reduce) {
  .panel .lead .line {
    opacity: 1;
    transform: none;
    transition: none;
  }
}

</style>
</head>
<body>

<div id="pageFade" aria-hidden="true"></div>
<div id="endFade" aria-hidden="true"></div>

<div class="hud" role="region" aria-label="Controls">
  <button class="btn" id="muteBtn" aria-pressed="true">🔇 Muted</button>
  <button class="btn" id="pauseAllBtn">⏸ Pause All</button>
</div>

<div class="dots" id="dots" aria-label="Scene navigation"></div>

<!-- Scenes -->
<section class="scene" id="scene-1" aria-label="Spring Innocence">
  <div class="video-wrap" aria-hidden="true">
    <!--Put the first scene.mp4-->
    <video class="story-video" src="scene1.mp4" poster="scene1.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h1>Spring Innocence</h1>
     <!--Put text of the story-->
    <p class="lead">There was once a time when I felt like a bird in the breeze. Where time was abundant, with no place to be.</p>
    <div class="hint">This story contains sound and narration. Press Muted (top right) to turn them on. Then scroll.</div>
  </div>
</section>

<section class="scene" id="scene-2" aria-label="Summer Expectations">
  <div class="video-wrap" aria-hidden="true">
     <!--Put the second scene.mp4-->
    <video class="story-video" src="scene2.mp4" poster="scene2.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Summer Expectations</h2>
      <!--Put text of the story-->
    <p class="lead">As time passed, I learned expectations of who I must be. Days grew longer, but I grew weaker. Burned quickly, I ran to conform, to lock myself away, so the smiles could return.</p>
  </div>
</section>

<section class="scene" id="scene-3" aria-label="Daylight Fading">
  <div class="video-wrap" aria-hidden="true">
    <video class="story-video" src="scene3.mp4" poster="scene3.jpg" autoplay muted playsinline preload="metadata" loop></video>
    <!-- See-through 3D canvas layered directly over the video and under the scrim/panel -->
    <canvas id="birdCanvas"></canvas>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
    <h2>Daylight Fading</h2>
    <p class="lead">Somewhere between fitting in and growing up, I forget who I am. Consumed by the sun, but I'm still cold. To break free is a prison; to stay in is miserable.</p>
  </div>
</section>

<section class="scene" id="scene-4" aria-label="Autumn Calling">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 4 here-->
    <video class="story-video" src="scene4.mp4" poster="scene4.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Autumn Calling</h2>
     <!--Put the text here-->
    <p class="lead">Like leaves falling from a branch, I let myself go. To rediscover who I'm, to become my own.</p>
  </div>
</section>

<section class="scene" id="scene-5" aria-label="Winter Stillness">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 5 here-->
    <video class="story-video" src="scene5.mp4" poster="scene5.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Winter Stillness</h2>
     <!--Put the text here-->
    <p class="lead">Ashes to Ashes. I rebuild myself from the left residue. The flame I once feared became my biggest pursuit. As night once again becomes still, not a minute to waste.</p>
  </div>
</section>

<section class="scene" id="scene-6" aria-label="Choose your path ">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 6 here-->
    <video class="story-video" src="scene6.mp4" poster="scene6.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Choose your path </h2>
     <!--Put the text here-->
    <p class="lead">Must I resist the season change or let the unknown be embraced?</p>
  </div>
</section>

<section class="scene" id="scene-7" aria-label="Endless Winter">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 7 here-->
    <video class="story-video" src="scene7.mp4" poster="scene7.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Endless Winter</h2>
     <!--Put the text here-->
    <p class="lead">The cold has taken over. Winter shows no mercy with its embrace. I held on to false expectations; all that time I have waste.</p>
  </div>
</section>

<section class="scene" id="scene-8" aria-label="New Spring">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 8 here-->
    <video class="story-video" src="scene8.mp4" poster="scene8.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>New Spring</h2>
     <!--Put the text here-->
    <p class="lead">The unknown embraces me with warmth, how the colors shine bright. Like a bird once again, how I missed taking flight.</p>
  </div>
</section>



<script type="module">
/* ======= Video orchestration + transitions (unchanged) ======= */
const scenes = Array.from(document.querySelectorAll('.scene'));
const videos = scenes.map(s => s.querySelector('video'));
const panels = scenes.map(s => s.querySelector('.panel'));
const dotsWrap = document.getElementById('dots');
const muteBtn = document.getElementById('muteBtn');
const pauseAllBtn = document.getElementById('pauseAllBtn');
const pageFade = document.getElementById('pageFade');
const endFade = document.getElementById('endFade');

let muted = true, globallyPaused = false;

/* Dots */
scenes.forEach((sec, i) => {
  const b = document.createElement('button');
  b.className = 'dot';
  b.title = sec.getAttribute('aria-label') || `Scene ${i+1}`;
  b.addEventListener('click', () => sec.scrollIntoView({ behavior:'smooth' }));
  dotsWrap.appendChild(b);
});
function setDot(i, active){
  const dots = dotsWrap.children;
  for (let k=0;k<dots.length;k++) dots[k].classList.toggle('active', k===i && active);
}

/* Intro */
window.addEventListener('load', () => {
  requestAnimationFrame(() => {
    pageFade.classList.add('hide');
    activateScene(0);
    panels[0]?.classList.add('show');
    setDot(0, true);
    splitLeadSentences();
  });
});

/* Helpers */
function isInView(el, minRatio=0.3){
  const r = el.getBoundingClientRect();
  const vpH = window.innerHeight || document.documentElement.clientHeight;
  const top = Math.max(0, r.top);
  const bottom = Math.min(vpH, r.bottom);
  const visible = Math.max(0, bottom - top);
  const ratio = visible / Math.min(vpH, r.height);
  return ratio >= minRatio;
}
function activateScene(i){ scenes.forEach((s, k) => s.classList.toggle('active', k===i)); }
async function playIfPossible(v){ if (!globallyPaused) { try { await v.play(); } catch {} } }

/* Observers */
if ('IntersectionObserver' in window) {
  const sceneIO = new IntersectionObserver(entries => {
    entries.forEach(async e => {
      const i = scenes.indexOf(e.target);
      const v = videos[i];
      if (e.isIntersecting && e.intersectionRatio >= 0.3) {
        activateScene(i); v.muted = muted; await playIfPossible(v); setDot(i, true);
      } else { v.pause(); v.currentTime = Math.max(0, v.currentTime - 0.2); setDot(i, false); }
    });
  }, { threshold: [0, 0.3, 1] });
  scenes.forEach(s => sceneIO.observe(s));

  const panelIO = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting && e.intersectionRatio >= 0.3) e.target.classList.add('show'); });
  }, { threshold: [0, 0.3, 1] });
  panels.forEach(p => panelIO.observe(p));
} else {
  const onScroll = () => {
    scenes.forEach((s, i) => {
      const inView = isInView(s, 0.3);
      const v = videos[i];
      s.classList.toggle('active', inView);
      if (inView) { v.muted = muted; playIfPossible(v); setDot(i,true); panels[i]?.classList.add('show'); }
      else { v.pause(); setDot(i,false); }
    });
  };
  addEventListener('scroll', onScroll, { passive:true }); onScroll();
}

/* Scene 3 end fade */
const scene3 = document.getElementById('scene-3');
const video3 = scene3.querySelector('video');
video3.addEventListener('ended', () => {
  videos.forEach(v => v.pause());
  endFade.classList.add('show');
  setTimeout(() => endFade.classList.remove('show'), 5000);
});

/* Mobile kick */
['click','touchstart','keydown'].forEach(evt => {
  window.addEventListener(evt, async () => {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { v.muted = muted; try { await v.play(); } catch {} }
  }, { once:true, passive:true });
});

/* HUD */
muteBtn.addEventListener('click', async () => {
  muted = !muted;
  muteBtn.textContent = muted ? '🔇 Muted' : '🔊 Sound On';
  muteBtn.setAttribute('aria-pressed', String(!muted));
  videos.forEach(v => v.muted = muted);
  if (!muted) {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { try { await v.play(); } catch {} }
  }
});
pauseAllBtn.addEventListener('click', async () => {
  globallyPaused = !globallyPaused;
  pauseAllBtn.textContent = globallyPaused ? '▶️ Resume' : '⏸ Pause All';
  if (globallyPaused) videos.forEach(v => v.pause());
  else {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v) { try { await v.play(); } catch {} }
  }
});

/* Sentence-per-line */
function splitLeadSentences(){
  const leads = document.querySelectorAll('.panel .lead');
  leads.forEach(p => {
    if (p.dataset.split === '1') return;
    const text = p.textContent.trim();
    const parts = text.replace(/\s+/g,' ').match(/[^.!?]+[.!?…]?/g);
    if (!parts) return;
    p.textContent = '';
    parts.forEach(seg => {
      const t = seg.trim(); if (!t) return;
      const span = document.createElement('span');
      span.className = 'line'; span.textContent = t; p.appendChild(span);
    });
    p.dataset.split = '1';
  });
}

/* ======= Scene 3: 3D Meshy Bird Animation ======= */
import * as THREE from 'https://esm.sh/three@0.160.0';
import { GLTFLoader } from 'https://esm.sh/three@0.160.0/examples/jsm/loaders/GLTFLoader.js';

// Grab Scene 3 elements and check OS reduced-motion preference
const birdCanvas = document.getElementById('birdCanvas');
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

// Initialize transparent WebGL renderer so scene3.mp4 shows underneath
const renderer = new THREE.WebGLRenderer({ canvas: birdCanvas, alpha: true, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap DPR at 2 for smooth performance
renderer.setSize(scene3.clientWidth, scene3.clientHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;

// Set up 3D scene and camera matching standard widescreen framing
const threeScene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, scene3.clientWidth / scene3.clientHeight, 0.1, 100);
camera.position.set(0, 0, 8);

// Cool, overcast rainy lighting to match the dark green/grey foliage in scene3.mp4
const hemiLight = new THREE.HemisphereLight(0xb8d0e8, 0x263322, 1.35);
threeScene.add(hemiLight);
const dirLight = new THREE.DirectionalLight(0xdceeff, 1.1);
dirLight.position.set(3, 5, 4);
threeScene.add(dirLight);

// Load the Meshy .glb model and prepare animation state
let bird = null, mixer = null;
const loader = new GLTFLoader();
loader.load('bird.glb', (gltf) => {
  bird = gltf.scene;
  bird.scale.set(1.35, 1.35, 1.35); // Adjust scale if your Meshy export is larger/smaller
  bird.position.set(3.2, 1.1, 0);    // Start in the open rainy clearing on the right
  threeScene.add(bird);

  // If the Meshy file includes a rigged flap animation, play it automatically
  if (gltf.animations && gltf.animations.length > 0) {
    mixer = new THREE.AnimationMixer(bird);
    mixer.clipAction(gltf.animations[0]).play();
  }
});

// Keep canvas sharp and aligned if the browser window resizes
window.addEventListener('resize', () => {
  if (!scene3) return;
  camera.aspect = scene3.clientWidth / scene3.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(scene3.clientWidth, scene3.clientHeight);
});

// Smooth easing helper for natural acceleration and deceleration
const easeInOutCubic = (t) => t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;

// Main render loop synced directly to video3.currentTime
let lastFrameTime = performance.now();
function animateBird(now) {
  requestAnimationFrame(animateBird);
  const delta = (now - lastFrameTime) / 1000;
  lastFrameTime = now;

  // Constraint check: only animate when Scene 3 is visible and not globally paused
  const scene3Visible = scene3.classList.contains('active') && isInView(scene3, 0.25);
  if (!bird || globallyPaused || !scene3Visible) return;

  // Constraint check: if Reduced Motion is on, park the bird safely under the branch and render once
  if (prefersReducedMotion) {
    bird.position.set(-5.8, -0.35, -0.4); // Changed from 2.35 to -4.8 to move the bird further left and under the branch
    bird.rotation.set(0.05, 0.5, 0);
    renderer.render(threeScene, camera);
    return;
  }

  // Sync timeline to the 10-second video clock (0.0s to 10.0s)
  const t = video3.currentTime || 0;

  if (t < 4.0) {
    // PHASE 1 (0s - 4s): Flying & gliding in the open rain on the right side
    if (mixer) mixer.update(delta);
    const p = t / 4.0;
    bird.position.x = 3.2 - p * 1.6;                       // Drift gradually toward center-right
    bird.position.y = 0.8 + Math.sin(t * 3.2) * 0.28;      // Natural vertical wingbeat bobbing
    bird.position.z = Math.cos(t * 1.5) * 0.3;             // Subtle depth sway
    bird.rotation.y = -Math.PI * 0.45;                     // Facing left toward the tree branches
    bird.rotation.z = Math.sin(t * 3.2) * 0.14;            // Gentle body roll with each flap
    bird.rotation.x = 0.08;
    bird.scale.setScalar(1.35);
  } else if (t < 5.6) {
    // PHASE 2 (4.0s - 5.6s): Thunder strikes at 4s! Bird darts quickly into the left branch cover
    if (mixer) mixer.update(delta * 1.8);                  // Faster, startled wingbeats
    const dart = easeInOutCubic((t - 4.0) / 1.6);
    bird.position.x = THREE.MathUtils.lerp(1.6, -5.8, dart); // Dart into the dense left foliage
    bird.position.y = THREE.MathUtils.lerp(0.8, -0.35, dart) + Math.sin(dart * Math.PI) * 0.35; // Arc slightly upward before dipping under leaves
    bird.position.z = THREE.MathUtils.lerp(0, -0.45, dart);   // Tuck slightly deeper into the canopy
    bird.rotation.z = Math.sin(dart * Math.PI) * -0.35;       // Bank sharply into the turn
    bird.rotation.y = THREE.MathUtils.lerp(-Math.PI * 0.45, 0.55, dart); // Turn outward to watch the storm
    bird.scale.setScalar(THREE.MathUtils.lerp(1.35, 1.15, dart)); // Slightly smaller as it recedes under the branch
  } else {
    // PHASE 3 (5.6s - 10s): Sheltered & perched under the branch, breathing gently while rain falls
    const idle = t - 5.6;
    bird.position.x = -5.8;
    bird.position.y = -0.35 + Math.sin(idle * 2.2) * 0.025; // Subtle chest breathing/branch sway
    bird.position.z = -0.45;
    bird.rotation.x = 0.04;
    bird.rotation.z = Math.sin(idle * 1.4) * 0.03;          // Gentle branch wind sway
    // Nervous head/body glances watching the rain
    bird.rotation.y = 0.55 + Math.sin(idle * 1.1) * 0.18;
    bird.scale.setScalar(1.15);
  }

  renderer.render(threeScene, camera);
}
requestAnimationFrame(animateBird);


/* ===== Scene Background Music ===== */

// Create 8 background music tracks, one for each scene.
const musicTracks = Array.from({ length: 8 }, (_, i) => {

  // Load the music file for each scene (amb1.mp3, amb2.mp3, etc.).
  const audio = new Audio(`amb${i + 1}.mp3`);

  // Background music repeats while its scene is active.
  audio.loop = true;

  // Start muted until the user turns sound on.
  audio.volume = 0;
  audio.muted = true;

  return audio;
});

// Remember which scene's music is currently playing.
let currentMusicScene = -1;

// Set the duration of the music fade transition.
const musicFadeDuration = 1200;


/* ===== Scene Narration ===== */

// Create 8 narration files, one for each scene.
const narrations = Array.from({ length: 8 }, (_, i) => {

  // Load the narration file (narr1.mp3, narr2.mp3, etc.).
  const audio = new Audio(`narr${i + 1}.mp3`);

  // Narration should only play once, not loop.
  audio.loop = false;

  return audio;
});

// Remember which scene's narration is currently selected.
let currentNarrationScene = -1;

// Keep track of scenes whose narration has already played.
const playedNarrations = new Set();


/* ===== Music Fade Function ===== */

// Gradually increase or decrease the music volume.
function fadeMusic(audio, targetVolume) {

  // Clear any previous fade to prevent overlapping transitions.
  clearInterval(audio.fadeTimer);

  const startVolume = audio.volume;
  const steps = 24;
  const change = (targetVolume - startVolume) / steps;
  let step = 0;

  // Change the volume gradually.
  audio.fadeTimer = setInterval(() => {

    step++;

    audio.volume = Math.max(0, Math.min(1,
      startVolume + change * step
    ));

    // Stop the fade when the target volume is reached.
    if (step >= steps) {

      clearInterval(audio.fadeTimer);
      audio.volume = targetVolume;

      // Stop and reset music after fading out.
      if (targetVolume === 0) {
        audio.pause();
        audio.currentTime = 0;
      }
    }

  }, musicFadeDuration / steps);
}


/* ===== Stop Previous Scene Audio ===== */

// Stop the previous narration when a new scene becomes active.
function stopPreviousNarration() {

  narrations.forEach(audio => {
    audio.pause();
    audio.currentTime = 0;
  });

}


/* ===== Play Scene Narration ===== */

// Play the narration belonging to the active scene.
function playSceneNarration(index) {

  // Do not play if sound is muted or everything is paused.
  if (muted || globallyPaused) return;

  // Do not repeat narration that has already played.
  if (playedNarrations.has(index)) return;

  const audio = narrations[index];

  // Remember that this scene's narration has started.
  playedNarrations.add(index);

  // Start the narration file.
  audio.play().catch(error => {
    // Allow the narration to be attempted again if playback fails.
    playedNarrations.delete(index);
    console.warn("Narration could not play:", error);
  });

}


/* ===== Switch Music Between Scenes ===== */

// Change the background music when a new scene becomes active.
function changeSceneMusic(index) {

  // Do not restart music if the scene has not changed.
  if (index === currentMusicScene) return;

  const oldIndex = currentMusicScene;
  currentMusicScene = index;

  // Fade out the previous scene's music.
  if (oldIndex !== -1) {
    fadeMusic(musicTracks[oldIndex], 0);
  }

  // Select the new scene's music.
  const newAudio = musicTracks[index];

  // Only play music when sound is on and Pause All is inactive.
  if (!muted && !globallyPaused) {

    newAudio.muted = false;
    newAudio.volume = 0;

    // Start the new music and gradually fade it in.
    newAudio.play().then(() => {
      fadeMusic(newAudio, 0.10);
    }).catch(error => {
      console.warn("Background music could not play:", error);
    });

  }

}


/* ===== Detect the Visible Scene ===== */

// Store the visibility of all eight scenes.
const audioRatios = new Array(8).fill(0);

// Observe which scene is currently most visible.
const audioObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const index = scenes.indexOf(entry.target);

    if (index !== -1) {
      audioRatios[index] = entry.intersectionRatio;
    }

  });

  // Find the scene taking up the largest visible area.
  let bestIndex = -1;
  let bestRatio = 0.3;

  audioRatios.forEach((ratio, index) => {

    if (ratio > bestRatio) {
      bestRatio = ratio;
      bestIndex = index;
    }

  });

  // Only switch audio when a valid scene is visible.
  if (bestIndex !== -1 && bestIndex !== currentMusicScene) {

    // Stop the previous scene's narration.
    stopPreviousNarration();

    // Remember the new narration scene.
    currentNarrationScene = bestIndex;

    // Change the background music.
    changeSceneMusic(bestIndex);

    // Play the new scene's narration if sound is on.
    playSceneNarration(bestIndex);

  }

}, { threshold: [0, 0.3, 0.6, 1] });

// Observe all eight scenes.
scenes.forEach(scene => {
  audioObserver.observe(scene);
});


/* ===== Connect Audio to the Mute Button ===== */

// Make Sound On and Muted control both music and narration.
muteBtn.addEventListener('click', () => {

  // Apply the current mute setting to all background music.
  musicTracks.forEach(audio => {
    audio.muted = muted;
  });

  // Apply the current mute setting to all narration.
  narrations.forEach(audio => {
    audio.muted = muted;
  });

  // When sound is turned on, start the current scene's audio.
  if (!muted && !globallyPaused) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Play the current scene's narration if it has not played yet.
    if (currentNarrationScene !== -1) {
      playSceneNarration(currentNarrationScene);
    }

  }

});


/* ===== Connect Audio to the Pause All Button ===== */

// Make Pause All control both background music and narration.
pauseAllBtn.addEventListener('click', () => {

  // Pause all audio when Pause All is pressed.
  if (globallyPaused) {

    musicTracks.forEach(audio => audio.pause());
    narrations.forEach(audio => audio.pause());

  } else if (!muted) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Resume the current narration from where it stopped.
    if (currentNarrationScene !== -1) {

      const narration = narrations[currentNarrationScene];

      if (!playedNarrations.has(currentNarrationScene)) {
        playSceneNarration(currentNarrationScene);
      } else {
        narration.play().catch(() => {});
      }

    }

  }

});


/* ===== Seasonal Color Transition Effect ===== */

// Select all 8 story scenes.
const seasonalScenes = document.querySelectorAll('.scene');

// Watch the scenes as the viewer scrolls.
const seasonalObserver = new IntersectionObserver((entries) => {

  entries.forEach(entry => {

    // Check if the scene is visible on screen.
    if (entry.isIntersecting) {

      // Add the active class to the visible scene.
      entry.target.classList.add('season-active');

    } else {

      // Remove the class when the scene is no longer visible.
      entry.target.classList.remove('season-active');

    }

  });

}, {
  threshold: 0.5
});

// Apply the observer to every scene.
seasonalScenes.forEach(scene => {
  seasonalObserver.observe(scene);
});


/* ===== Scroll Effect 2: Sentence Reveal ===== */

// Make sure the story text is separated into individual sentences.
splitLeadSentences();

// Select all 8 story scenes.
const revealScenes = document.querySelectorAll('.scene');

// Store the timers so they can be stopped when leaving a scene.
const revealTimers = new Map();

// Check whether the visitor prefers reduced motion.
const reduceSentenceMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches;


// ===== Reveal Sentences One at a Time =====

function revealSceneSentences(scene) {

  // Find all the sentences inside the current scene.
  const sentences = scene.querySelectorAll('.lead .line');

  // Stop if there are no sentences.
  if (!sentences.length) return;

  // If reduced motion is enabled, show everything immediately.
  if (reduceSentenceMotion) {
    sentences.forEach(line => {
      line.classList.add('line-visible');
    });
    return;
  }

  // Make sure all sentences start hidden.
  sentences.forEach(line => {
    line.classList.remove('line-visible');
  });

  // Reveal each sentence after the previous one.
  const timers = sentences.forEach((line, index) => {

    const timer = setTimeout(() => {

      // Make this sentence visible.
      line.classList.add('line-visible');

    }, index * 2500); // Wait 2.5 seconds between sentences.

    // Save the timer so it can be cancelled later.
    if (!revealTimers.has(scene)) {
      revealTimers.set(scene, []);
    }

    revealTimers.get(scene).push(timer);

  });
}



// ===== Reset Sentences When Leaving a Scene =====

function resetSceneSentences(scene) {

  // Stop any sentences that have not appeared yet.
  const timers = revealTimers.get(scene) || [];

  timers.forEach(timer => clearTimeout(timer));

  // Remove the saved timers.
  revealTimers.delete(scene);

  // Hide all sentences so the effect can play again.
  const sentences = scene.querySelectorAll('.lead .line');

  sentences.forEach(line => {
    line.classList.remove('line-visible');
  });
}


// ===== Detect When a Scene Enters the Screen =====

// Watch how much of each scene is visible.
const sentenceObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const scene = entry.target;

    // Start the sentence reveal when the scene is mostly visible.
    if (entry.isIntersecting && entry.intersectionRatio >= 0.55) {

      // Reveal the sentences in order.
      revealSceneSentences(scene);

    } else {

      // Reset the effect when leaving the scene.
      resetSceneSentences(scene);

    }

  });

}, {
  threshold: [0, 0.55, 1]
});


// ===== Apply the Effect to All 8 Scenes =====

// Make every scene use the sentence reveal effect.
revealScenes.forEach(scene => {
  sentenceObserver.observe(scene);
});

</script>
</body>
</html>
Goal

Goal: I want a small white bird (🕊️) to fly from the left side of the screen to the right as the viewer scrolls from the first scene to the last. The bird symbolizes my personal journey and freedom.

Constraints: 
Do not change the template script
Add new code at the end
No library I cannot explain
Contrast stays 4.5 : 1 or higher
Keep the bird visible while scrolling through all eight scenes.
Make the effect work on desktop and mobile.

Output: I asked for the CSS and JavaScript needed to create a bird that moves horizontally across the screen according to show scroll progress. I wanted comments explaining each group of code and instructions about where to paste it.

Check: I tested the effect using Live Server. At the first scene, the bird starts on the left. As I scroll through the story, it moves across the screen. At the final scene, it reaches the right side.

What I Got: At first, the bird stayed fixed on the left side and did not move when I scrolled. I used the browser console to solve the problem. I discovered that the page height was only 612 pixels and the browser was not registering any scrolling.

What I Changed:The CSS for the HTML and body elements from height: 100% to min-height: 100%. This allowed the webpage to grow vertically and made all the secenes visibile. After saving and refreshing the page, the bird started moving from left to right as expected.

Scroll effect prompt 4:

Context: I am creating a scrolling story website called "The Seasons Within." It has eight scenes representing different seasons and stages, with chapter titles. I want to create a underline for each chapter title in all 8 scenes. Here is my HTML: <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Seasons Within</title>
<meta name="color-scheme" content="dark light" />


<style>
  :root{ --bg:#0b1020; --fg:#eaf2ff; --muted:#cbd6ea; --accent:#7cc7ff; }
  html,body{
  margin:0;
  min-height:100%;
  background:var(--bg);
  color:var(--fg);
  font:18px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,serif;
  overflow-x:hidden;
}
 

  /* Intro/Outro fades */
  #pageFade, #endFade{
    position:fixed; inset:0; background:#000; z-index:9999; opacity:1; pointer-events:none;
    transition:opacity 900ms ease;
  }
  #pageFade.hide{ opacity:0; }
  #endFade{ opacity:0; }
  #endFade.show{ opacity:1; }

  .hud{position:fixed; inset:1rem 1rem auto auto; z-index:10; display:flex; gap:.5rem}
  .btn{
    border:1px solid rgba(127,199,255,.35);
    background:rgba(11,16,32,.55); color:var(--fg);
    padding:.5rem .75rem; border-radius:.65rem; cursor:pointer;
    font-family:"Spectral", serif; font-size:.95rem
  }
  .btn:focus-visible{outline:2px dashed var(--accent); outline-offset:2px}

  .scene{position:relative; min-height:100vh; display:grid; place-items:center; overflow:hidden}
  .video-wrap{position:absolute; inset:0; z-index:0; overflow:hidden}
  .video-wrap video{
    position:absolute; min-width:100%; min-height:100%; width:auto; height:auto; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(1.04);
    object-fit:cover; filter:brightness(.65) saturate(.85);
    opacity:0; transition: opacity 900ms ease, transform 2000ms ease;
    will-change:opacity, transform;
  }
  .scene.active .video-wrap video{ opacity:1; transform:translate(-50%,-50%) scale(1); }

  .scrim{position:absolute; inset:0; background:linear-gradient(to bottom,rgba(0,0,0,.28),rgba(0,0,0,.58)); z-index:1}

  .panel{
    position:relative; z-index:2; max-width:72ch; text-align:center;
    background:rgba(11,16,32,.82); border:1px solid rgba(127,199,255,.22);
    border-radius:14px; padding:1.1rem 1.3rem; margin:9vh 1rem;
    transform:translateY(16px); opacity:0; transition:opacity 700ms ease, transform 700ms ease;
    box-shadow: 0 8px 32px rgba(0,0,0,.3);
  }
  .panel.show{opacity:1; transform:none}

  /* Smaller, balanced headings */
  .panel h1, .panel h2{
    margin:.15rem 0 .5rem;
    line-height:1.08;
    font-family:"Cinzel","Spectral",serif;
    font-weight:700; letter-spacing:.015em;
    font-size: clamp(1.6rem, 4.2vw, 3.2rem);
  }

  /* Slightly reduced lead size */
  .lead{
    color:var(--muted);
    font-family:"Spectral",serif; font-weight:500;
    font-size: clamp(1.05rem, 2.1vw, 1.45rem);
    line-height:1.35; margin:0 auto;
  }

  /* One sentence per line (JS wraps in .line) */
  .lead .line{ display:block; margin:.12em 0; white-space:pre-wrap; }

  .hint{color:#cfe6ff; font-size: clamp(.95rem, 1.6vw, 1.1rem); opacity:.9; margin-top:.6rem}

  /* Progress dots */
  .dots{position:fixed; left:1rem; top:50%; transform:translateY(-50%); z-index:10; display:grid; gap:.5rem}
  .dot{width:.7rem; height:.7rem; border-radius:50%; border:1px solid rgba(127,199,255,.6); background:transparent; cursor:pointer}
  .dot.active{background:var(--accent); box-shadow:0 0 0 3px rgba(124,199,255,.25)}

  /* Positions the 3D canvas above the video (z-index: 0) and below the scrim/text (z-index: 1 & 2) */
#birdCanvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none; /* Ensures clicks/scrolls pass right through to the page */
}

/* Additional constraint: hide or freeze canvas transitions if user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  #birdCanvas {
    opacity: 0.85;
  }
}

/* ===== Seasonal Color Transitions ===== */

/* Smoothly transition the scene's background color */
.scene {
  transition: background-color 1.2s ease;
}

/* Spring - soft green and peaceful */
#scene-1 {
  background-color: #A8B98A;
}

/* Summer - warm golden atmosphere */
#scene-2 {
  background-color: #D6B477;
}

/* Daylight Fading - darker purple atmosphere */
#scene-3 {
  background-color: #40334D;
}

/* Autumn - warm earthy colors */
#scene-4 {
  background-color: #A66F50;
}

/* Winter - cool blue atmosphere */
#scene-5 {
  background-color: #718FA4;
}

/* Choose Your Path - darker purple atmosphere */
#scene-6 {
  background-color: #594B68;
}

/* Resist - cold and dark winter */
#scene-7 {
  background-color: #293C4B;
}

/* Embrace - bright and hopeful spring */
#scene-8 {
  background-color: #A8B98A;
}


/* ===== Scroll Effect 2: Sentence Reveal ===== */

/* Keep each sentence hidden before it is revealed. */
.panel .lead .line {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 800ms ease, transform 800ms ease;
}

/* Reveal each sentence smoothly. */
.panel .lead .line.line-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Respect visitors who prefer reduced motion. */
@media (prefers-reduced-motion: reduce) {
  .panel .lead .line {
    opacity: 1;
    transform: none;
    transition: none;
  }
}

/* ===== Scroll Effect 3: Bird's Journey ===== */

#scrollBird {
  position: fixed;
  left: 0;
  top: 18%;
  z-index: 999;
  font-size: 35px;
  pointer-events: none;
  will-change: left, top;
}

/* Mobile bird size */
@media (max-width: 600px) {
  #scrollBird {
    font-size: 1.5rem;
    top: 12%;
  }
}


</style>
</head>
<body>

<div id="pageFade" aria-hidden="true"></div>
<div id="endFade" aria-hidden="true"></div>

<div class="hud" role="region" aria-label="Controls">
  <button class="btn" id="muteBtn" aria-pressed="true">🔇 Muted</button>
  <button class="btn" id="pauseAllBtn">⏸ Pause All</button>
</div>

<div class="dots" id="dots" aria-label="Scene navigation"></div>

<!-- Scenes -->
<section class="scene" id="scene-1" aria-label="Spring Innocence">
  <div class="video-wrap" aria-hidden="true">
    <!--Put the first scene.mp4-->
    <video class="story-video" src="scene1.mp4" poster="scene1.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h1>Spring Innocence</h1>
     <!--Put text of the story-->
    <p class="lead">There was once a time when I felt like a bird in the breeze. Where time was abundant, with no place to be.</p>
    <div class="hint">This story contains sound and narration. Press Muted (top right) to turn them on. Then scroll.</div>
  </div>
</section>

<section class="scene" id="scene-2" aria-label="Summer Expectations">
  <div class="video-wrap" aria-hidden="true">
     <!--Put the second scene.mp4-->
    <video class="story-video" src="scene2.mp4" poster="scene2.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Summer Expectations</h2>
      <!--Put text of the story-->
    <p class="lead">As time passed, I learned expectations of who I must be. Days grew longer, but I grew weaker. Burned quickly, I ran to conform, to lock myself away, so the smiles could return.</p>
  </div>
</section>

<section class="scene" id="scene-3" aria-label="Daylight Fading">
  <div class="video-wrap" aria-hidden="true">
    <video class="story-video" src="scene3.mp4" poster="scene3.jpg" autoplay muted playsinline preload="metadata" loop></video>
    <!-- See-through 3D canvas layered directly over the video and under the scrim/panel -->
    <canvas id="birdCanvas"></canvas>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
    <h2>Daylight Fading</h2>
    <p class="lead">Somewhere between fitting in and growing up, I forget who I am. Consumed by the sun, but I'm still cold. To break free is a prison; to stay in is miserable.</p>
  </div>
</section>

<section class="scene" id="scene-4" aria-label="Autumn Calling">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 4 here-->
    <video class="story-video" src="scene4.mp4" poster="scene4.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Autumn Calling</h2>
     <!--Put the text here-->
    <p class="lead">Like leaves falling from a branch, I let myself go. To rediscover who I'm, to become my own.</p>
  </div>
</section>

<section class="scene" id="scene-5" aria-label="Winter Stillness">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 5 here-->
    <video class="story-video" src="scene5.mp4" poster="scene5.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Winter Stillness</h2>
     <!--Put the text here-->
    <p class="lead">Ashes to Ashes. I rebuild myself from the left residue. The flame I once feared became my biggest pursuit. As night once again becomes still, not a minute to waste.</p>
  </div>
</section>

<section class="scene" id="scene-6" aria-label="Choose your path ">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 6 here-->
    <video class="story-video" src="scene6.mp4" poster="scene6.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Choose your path </h2>
     <!--Put the text here-->
    <p class="lead">Must I resist the season change or let the unknown be embraced?</p>
  </div>
</section>

<section class="scene" id="scene-7" aria-label="Endless Winter">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 7 here-->
    <video class="story-video" src="scene7.mp4" poster="scene7.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Endless Winter</h2>
     <!--Put the text here-->
    <p class="lead">The cold has taken over. Winter shows no mercy with its embrace. I held on to false expectations; all that time I have waste.</p>
  </div>
</section>

<section class="scene" id="scene-8" aria-label="New Spring">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 8 here-->
    <video class="story-video" src="scene8.mp4" poster="scene8.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>New Spring</h2>
     <!--Put the text here-->
    <p class="lead">The unknown embraces me with warmth, how the colors shine bright. Like a bird once again, how I missed taking flight.</p>
  </div>
</section>



<script type="module">
/* ======= Video orchestration + transitions (unchanged) ======= */
const scenes = Array.from(document.querySelectorAll('.scene'));
const videos = scenes.map(s => s.querySelector('video'));
const panels = scenes.map(s => s.querySelector('.panel'));
const dotsWrap = document.getElementById('dots');
const muteBtn = document.getElementById('muteBtn');
const pauseAllBtn = document.getElementById('pauseAllBtn');
const pageFade = document.getElementById('pageFade');
const endFade = document.getElementById('endFade');

let muted = true, globallyPaused = false;

/* Dots */
scenes.forEach((sec, i) => {
  const b = document.createElement('button');
  b.className = 'dot';
  b.title = sec.getAttribute('aria-label') || `Scene ${i+1}`;
  b.addEventListener('click', () => sec.scrollIntoView({ behavior:'smooth' }));
  dotsWrap.appendChild(b);
});
function setDot(i, active){
  const dots = dotsWrap.children;
  for (let k=0;k<dots.length;k++) dots[k].classList.toggle('active', k===i && active);
}

/* Intro */
window.addEventListener('load', () => {
  requestAnimationFrame(() => {
    pageFade.classList.add('hide');
    activateScene(0);
    panels[0]?.classList.add('show');
    setDot(0, true);
    splitLeadSentences();
  });
});

/* Helpers */
function isInView(el, minRatio=0.3){
  const r = el.getBoundingClientRect();
  const vpH = window.innerHeight || document.documentElement.clientHeight;
  const top = Math.max(0, r.top);
  const bottom = Math.min(vpH, r.bottom);
  const visible = Math.max(0, bottom - top);
  const ratio = visible / Math.min(vpH, r.height);
  return ratio >= minRatio;
}
function activateScene(i){ scenes.forEach((s, k) => s.classList.toggle('active', k===i)); }
async function playIfPossible(v){ if (!globallyPaused) { try { await v.play(); } catch {} } }

/* Observers */
if ('IntersectionObserver' in window) {
  const sceneIO = new IntersectionObserver(entries => {
    entries.forEach(async e => {
      const i = scenes.indexOf(e.target);
      const v = videos[i];
      if (e.isIntersecting && e.intersectionRatio >= 0.3) {
        activateScene(i); v.muted = muted; await playIfPossible(v); setDot(i, true);
      } else { v.pause(); v.currentTime = Math.max(0, v.currentTime - 0.2); setDot(i, false); }
    });
  }, { threshold: [0, 0.3, 1] });
  scenes.forEach(s => sceneIO.observe(s));

  const panelIO = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting && e.intersectionRatio >= 0.3) e.target.classList.add('show'); });
  }, { threshold: [0, 0.3, 1] });
  panels.forEach(p => panelIO.observe(p));
} else {
  const onScroll = () => {
    scenes.forEach((s, i) => {
      const inView = isInView(s, 0.3);
      const v = videos[i];
      s.classList.toggle('active', inView);
      if (inView) { v.muted = muted; playIfPossible(v); setDot(i,true); panels[i]?.classList.add('show'); }
      else { v.pause(); setDot(i,false); }
    });
  };
  addEventListener('scroll', onScroll, { passive:true }); onScroll();
}

/* Scene 3 end fade */
const scene3 = document.getElementById('scene-3');
const video3 = scene3.querySelector('video');
video3.addEventListener('ended', () => {
  videos.forEach(v => v.pause());
  endFade.classList.add('show');
  setTimeout(() => endFade.classList.remove('show'), 5000);
});

/* Mobile kick */
['click','touchstart','keydown'].forEach(evt => {
  window.addEventListener(evt, async () => {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { v.muted = muted; try { await v.play(); } catch {} }
  }, { once:true, passive:true });
});

/* HUD */
muteBtn.addEventListener('click', async () => {
  muted = !muted;
  muteBtn.textContent = muted ? '🔇 Muted' : '🔊 Sound On';
  muteBtn.setAttribute('aria-pressed', String(!muted));
  videos.forEach(v => v.muted = muted);
  if (!muted) {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { try { await v.play(); } catch {} }
  }
});
pauseAllBtn.addEventListener('click', async () => {
  globallyPaused = !globallyPaused;
  pauseAllBtn.textContent = globallyPaused ? '▶️ Resume' : '⏸ Pause All';
  if (globallyPaused) videos.forEach(v => v.pause());
  else {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v) { try { await v.play(); } catch {} }
  }
});

/* Sentence-per-line */
function splitLeadSentences(){
  const leads = document.querySelectorAll('.panel .lead');
  leads.forEach(p => {
    if (p.dataset.split === '1') return;
    const text = p.textContent.trim();
    const parts = text.replace(/\s+/g,' ').match(/[^.!?]+[.!?…]?/g);
    if (!parts) return;
    p.textContent = '';
    parts.forEach(seg => {
      const t = seg.trim(); if (!t) return;
      const span = document.createElement('span');
      span.className = 'line'; span.textContent = t; p.appendChild(span);
    });
    p.dataset.split = '1';
  });
}

/* ======= Scene 3: 3D Meshy Bird Animation ======= */
import * as THREE from 'https://esm.sh/three@0.160.0';
import { GLTFLoader } from 'https://esm.sh/three@0.160.0/examples/jsm/loaders/GLTFLoader.js';

// Grab Scene 3 elements and check OS reduced-motion preference
const birdCanvas = document.getElementById('birdCanvas');
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

// Initialize transparent WebGL renderer so scene3.mp4 shows underneath
const renderer = new THREE.WebGLRenderer({ canvas: birdCanvas, alpha: true, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap DPR at 2 for smooth performance
renderer.setSize(scene3.clientWidth, scene3.clientHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;

// Set up 3D scene and camera matching standard widescreen framing
const threeScene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, scene3.clientWidth / scene3.clientHeight, 0.1, 100);
camera.position.set(0, 0, 8);

// Cool, overcast rainy lighting to match the dark green/grey foliage in scene3.mp4
const hemiLight = new THREE.HemisphereLight(0xb8d0e8, 0x263322, 1.35);
threeScene.add(hemiLight);
const dirLight = new THREE.DirectionalLight(0xdceeff, 1.1);
dirLight.position.set(3, 5, 4);
threeScene.add(dirLight);

// Load the Meshy .glb model and prepare animation state
let bird = null, mixer = null;
const loader = new GLTFLoader();
loader.load('bird.glb', (gltf) => {
  bird = gltf.scene;
  bird.scale.set(1.35, 1.35, 1.35); // Adjust scale if your Meshy export is larger/smaller
  bird.position.set(3.2, 1.1, 0);    // Start in the open rainy clearing on the right
  threeScene.add(bird);

  // If the Meshy file includes a rigged flap animation, play it automatically
  if (gltf.animations && gltf.animations.length > 0) {
    mixer = new THREE.AnimationMixer(bird);
    mixer.clipAction(gltf.animations[0]).play();
  }
});

// Keep canvas sharp and aligned if the browser window resizes
window.addEventListener('resize', () => {
  if (!scene3) return;
  camera.aspect = scene3.clientWidth / scene3.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(scene3.clientWidth, scene3.clientHeight);
});

// Smooth easing helper for natural acceleration and deceleration
const easeInOutCubic = (t) => t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;

// Main render loop synced directly to video3.currentTime
let lastFrameTime = performance.now();
function animateBird(now) {
  requestAnimationFrame(animateBird);
  const delta = (now - lastFrameTime) / 1000;
  lastFrameTime = now;

  // Constraint check: only animate when Scene 3 is visible and not globally paused
  const scene3Visible = scene3.classList.contains('active') && isInView(scene3, 0.25);
  if (!bird || globallyPaused || !scene3Visible) return;

  // Constraint check: if Reduced Motion is on, park the bird safely under the branch and render once
  if (prefersReducedMotion) {
    bird.position.set(-5.8, -0.35, -0.4); // Changed from 2.35 to -4.8 to move the bird further left and under the branch
    bird.rotation.set(0.05, 0.5, 0);
    renderer.render(threeScene, camera);
    return;
  }

  // Sync timeline to the 10-second video clock (0.0s to 10.0s)
  const t = video3.currentTime || 0;

  if (t < 4.0) {
    // PHASE 1 (0s - 4s): Flying & gliding in the open rain on the right side
    if (mixer) mixer.update(delta);
    const p = t / 4.0;
    bird.position.x = 3.2 - p * 1.6;                       // Drift gradually toward center-right
    bird.position.y = 0.8 + Math.sin(t * 3.2) * 0.28;      // Natural vertical wingbeat bobbing
    bird.position.z = Math.cos(t * 1.5) * 0.3;             // Subtle depth sway
    bird.rotation.y = -Math.PI * 0.45;                     // Facing left toward the tree branches
    bird.rotation.z = Math.sin(t * 3.2) * 0.14;            // Gentle body roll with each flap
    bird.rotation.x = 0.08;
    bird.scale.setScalar(1.35);
  } else if (t < 5.6) {
    // PHASE 2 (4.0s - 5.6s): Thunder strikes at 4s! Bird darts quickly into the left branch cover
    if (mixer) mixer.update(delta * 1.8);                  // Faster, startled wingbeats
    const dart = easeInOutCubic((t - 4.0) / 1.6);
    bird.position.x = THREE.MathUtils.lerp(1.6, -5.8, dart); // Dart into the dense left foliage
    bird.position.y = THREE.MathUtils.lerp(0.8, -0.35, dart) + Math.sin(dart * Math.PI) * 0.35; // Arc slightly upward before dipping under leaves
    bird.position.z = THREE.MathUtils.lerp(0, -0.45, dart);   // Tuck slightly deeper into the canopy
    bird.rotation.z = Math.sin(dart * Math.PI) * -0.35;       // Bank sharply into the turn
    bird.rotation.y = THREE.MathUtils.lerp(-Math.PI * 0.45, 0.55, dart); // Turn outward to watch the storm
    bird.scale.setScalar(THREE.MathUtils.lerp(1.35, 1.15, dart)); // Slightly smaller as it recedes under the branch
  } else {
    // PHASE 3 (5.6s - 10s): Sheltered & perched under the branch, breathing gently while rain falls
    const idle = t - 5.6;
    bird.position.x = -5.8;
    bird.position.y = -0.35 + Math.sin(idle * 2.2) * 0.025; // Subtle chest breathing/branch sway
    bird.position.z = -0.45;
    bird.rotation.x = 0.04;
    bird.rotation.z = Math.sin(idle * 1.4) * 0.03;          // Gentle branch wind sway
    // Nervous head/body glances watching the rain
    bird.rotation.y = 0.55 + Math.sin(idle * 1.1) * 0.18;
    bird.scale.setScalar(1.15);
  }

  renderer.render(threeScene, camera);
}
requestAnimationFrame(animateBird);


/* ===== Scene Background Music ===== */

// Create 8 background music tracks, one for each scene.
const musicTracks = Array.from({ length: 8 }, (_, i) => {

  // Load the music file for each scene (amb1.mp3, amb2.mp3, etc.).
  const audio = new Audio(`amb${i + 1}.mp3`);

  // Background music repeats while its scene is active.
  audio.loop = true;

  // Start muted until the user turns sound on.
  audio.volume = 0;
  audio.muted = true;

  return audio;
});

// Remember which scene's music is currently playing.
let currentMusicScene = -1;

// Set the duration of the music fade transition.
const musicFadeDuration = 1200;


/* ===== Scene Narration ===== */

// Create 8 narration files, one for each scene.
const narrations = Array.from({ length: 8 }, (_, i) => {

  // Load the narration file (narr1.mp3, narr2.mp3, etc.).
  const audio = new Audio(`narr${i + 1}.mp3`);

  // Narration should only play once, not loop.
  audio.loop = false;

  return audio;
});

// Remember which scene's narration is currently selected.
let currentNarrationScene = -1;

// Keep track of scenes whose narration has already played.
const playedNarrations = new Set();


/* ===== Music Fade Function ===== */

// Gradually increase or decrease the music volume.
function fadeMusic(audio, targetVolume) {

  // Clear any previous fade to prevent overlapping transitions.
  clearInterval(audio.fadeTimer);

  const startVolume = audio.volume;
  const steps = 24;
  const change = (targetVolume - startVolume) / steps;
  let step = 0;

  // Change the volume gradually.
  audio.fadeTimer = setInterval(() => {

    step++;

    audio.volume = Math.max(0, Math.min(1,
      startVolume + change * step
    ));

    // Stop the fade when the target volume is reached.
    if (step >= steps) {

      clearInterval(audio.fadeTimer);
      audio.volume = targetVolume;

      // Stop and reset music after fading out.
      if (targetVolume === 0) {
        audio.pause();
        audio.currentTime = 0;
      }
    }

  }, musicFadeDuration / steps);
}


/* ===== Stop Previous Scene Audio ===== */

// Stop the previous narration when a new scene becomes active.
function stopPreviousNarration() {

  narrations.forEach(audio => {
    audio.pause();
    audio.currentTime = 0;
  });

}


/* ===== Play Scene Narration ===== */

// Play the narration belonging to the active scene.
function playSceneNarration(index) {

  // Do not play if sound is muted or everything is paused.
  if (muted || globallyPaused) return;

  // Do not repeat narration that has already played.
  if (playedNarrations.has(index)) return;

  const audio = narrations[index];

  // Remember that this scene's narration has started.
  playedNarrations.add(index);

  // Start the narration file.
  audio.play().catch(error => {
    // Allow the narration to be attempted again if playback fails.
    playedNarrations.delete(index);
    console.warn("Narration could not play:", error);
  });

}


/* ===== Switch Music Between Scenes ===== */

// Change the background music when a new scene becomes active.
function changeSceneMusic(index) {

  // Do not restart music if the scene has not changed.
  if (index === currentMusicScene) return;

  const oldIndex = currentMusicScene;
  currentMusicScene = index;

  // Fade out the previous scene's music.
  if (oldIndex !== -1) {
    fadeMusic(musicTracks[oldIndex], 0);
  }

  // Select the new scene's music.
  const newAudio = musicTracks[index];

  // Only play music when sound is on and Pause All is inactive.
  if (!muted && !globallyPaused) {

    newAudio.muted = false;
    newAudio.volume = 0;

    // Start the new music and gradually fade it in.
    newAudio.play().then(() => {
      fadeMusic(newAudio, 0.10);
    }).catch(error => {
      console.warn("Background music could not play:", error);
    });

  }

}


/* ===== Detect the Visible Scene ===== */

// Store the visibility of all eight scenes.
const audioRatios = new Array(8).fill(0);

// Observe which scene is currently most visible.
const audioObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const index = scenes.indexOf(entry.target);

    if (index !== -1) {
      audioRatios[index] = entry.intersectionRatio;
    }

  });

  // Find the scene taking up the largest visible area.
  let bestIndex = -1;
  let bestRatio = 0.3;

  audioRatios.forEach((ratio, index) => {

    if (ratio > bestRatio) {
      bestRatio = ratio;
      bestIndex = index;
    }

  });

  // Only switch audio when a valid scene is visible.
  if (bestIndex !== -1 && bestIndex !== currentMusicScene) {

    // Stop the previous scene's narration.
    stopPreviousNarration();

    // Remember the new narration scene.
    currentNarrationScene = bestIndex;

    // Change the background music.
    changeSceneMusic(bestIndex);

    // Play the new scene's narration if sound is on.
    playSceneNarration(bestIndex);

  }

}, { threshold: [0, 0.3, 0.6, 1] });

// Observe all eight scenes.
scenes.forEach(scene => {
  audioObserver.observe(scene);
});


/* ===== Connect Audio to the Mute Button ===== */

// Make Sound On and Muted control both music and narration.
muteBtn.addEventListener('click', () => {

  // Apply the current mute setting to all background music.
  musicTracks.forEach(audio => {
    audio.muted = muted;
  });

  // Apply the current mute setting to all narration.
  narrations.forEach(audio => {
    audio.muted = muted;
  });

  // When sound is turned on, start the current scene's audio.
  if (!muted && !globallyPaused) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Play the current scene's narration if it has not played yet.
    if (currentNarrationScene !== -1) {
      playSceneNarration(currentNarrationScene);
    }

  }

});


/* ===== Connect Audio to the Pause All Button ===== */

// Make Pause All control both background music and narration.
pauseAllBtn.addEventListener('click', () => {

  // Pause all audio when Pause All is pressed.
  if (globallyPaused) {

    musicTracks.forEach(audio => audio.pause());
    narrations.forEach(audio => audio.pause());

  } else if (!muted) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Resume the current narration from where it stopped.
    if (currentNarrationScene !== -1) {

      const narration = narrations[currentNarrationScene];

      if (!playedNarrations.has(currentNarrationScene)) {
        playSceneNarration(currentNarrationScene);
      } else {
        narration.play().catch(() => {});
      }

    }

  }

});


/* ===== Seasonal Color Transition Effect ===== */

// Select all 8 story scenes.
const seasonalScenes = document.querySelectorAll('.scene');

// Watch the scenes as the viewer scrolls.
const seasonalObserver = new IntersectionObserver((entries) => {

  entries.forEach(entry => {

    // Check if the scene is visible on screen.
    if (entry.isIntersecting) {

      // Add the active class to the visible scene.
      entry.target.classList.add('season-active');

    } else {

      // Remove the class when the scene is no longer visible.
      entry.target.classList.remove('season-active');

    }

  });

}, {
  threshold: 0.5
});

// Apply the observer to every scene.
seasonalScenes.forEach(scene => {
  seasonalObserver.observe(scene);
});


/* ===== Scroll Effect 2: Sentence Reveal ===== */

// Make sure the story text is separated into individual sentences.
splitLeadSentences();

// Select all 8 story scenes.
const revealScenes = document.querySelectorAll('.scene');

// Store the timers so they can be stopped when leaving a scene.
const revealTimers = new Map();

// Check whether the visitor prefers reduced motion.
const reduceSentenceMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches;


// ===== Reveal Sentences One at a Time =====

function revealSceneSentences(scene) {

  // Find all the sentences inside the current scene.
  const sentences = scene.querySelectorAll('.lead .line');

  // Stop if there are no sentences.
  if (!sentences.length) return;

  // If reduced motion is enabled, show everything immediately.
  if (reduceSentenceMotion) {
    sentences.forEach(line => {
      line.classList.add('line-visible');
    });
    return;
  }

  // Make sure all sentences start hidden.
  sentences.forEach(line => {
    line.classList.remove('line-visible');
  });

  // Reveal each sentence after the previous one.
  const timers = sentences.forEach((line, index) => {

    const timer = setTimeout(() => {

      // Make this sentence visible.
      line.classList.add('line-visible');

    }, index * 2500); // Wait 2.5 seconds between sentences.

    // Save the timer so it can be cancelled later.
    if (!revealTimers.has(scene)) {
      revealTimers.set(scene, []);
    }

    revealTimers.get(scene).push(timer);

  });
}



// ===== Reset Sentences When Leaving a Scene =====

function resetSceneSentences(scene) {

  // Stop any sentences that have not appeared yet.
  const timers = revealTimers.get(scene) || [];

  timers.forEach(timer => clearTimeout(timer));

  // Remove the saved timers.
  revealTimers.delete(scene);

  // Hide all sentences so the effect can play again.
  const sentences = scene.querySelectorAll('.lead .line');

  sentences.forEach(line => {
    line.classList.remove('line-visible');
  });
}


// ===== Detect When a Scene Enters the Screen =====

// Watch how much of each scene is visible.
const sentenceObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const scene = entry.target;

    // Start the sentence reveal when the scene is mostly visible.
    if (entry.isIntersecting && entry.intersectionRatio >= 0.55) {

      // Reveal the sentences in order.
      revealSceneSentences(scene);

    } else {

      // Reset the effect when leaving the scene.
      resetSceneSentences(scene);

    }

  });

}, {
  threshold: [0, 0.55, 1]
});


// ===== Apply the Effect to All 8 Scenes =====

// Make every scene use the sentence reveal effect.
revealScenes.forEach(scene => {
  sentenceObserver.observe(scene);
});


/* ===== Scroll Effect 3: Bird Journey ===== */

// Create the bird.
const journeyBird = document.createElement('div');
journeyBird.id = 'scrollBird';
journeyBird.textContent = '🕊️';

document.body.appendChild(journeyBird);

// Update the bird's position while scrolling.
function updateJourneyBird() {

  // Get total scrollable page height.
  const totalHeight =
    document.documentElement.scrollHeight - window.innerHeight;

  // Get scroll progress from 0 to 1.
  const progress = totalHeight > 0
    ? window.scrollY / totalHeight
    : 0;

  // Calculate the bird's horizontal position.
  const maxDistance =
    window.innerWidth - journeyBird.offsetWidth - 40;

  const x = 20 + Math.max(0, Math.min(1, progress)) * maxDistance;

  // Apply horizontal movement using translateX.
  journeyBird.style.left = '0px';
  journeyBird.style.transform = `translateX(${x}px)`;

  // Gentle vertical flying movement.
  const y = Math.sin(progress * Math.PI * 16) * 10;
  journeyBird.style.top = `calc(18% + ${y}px)`;

}

// Update during scrolling.
window.addEventListener('scroll', updateJourneyBird, {
  passive: true
});

// Update when resizing.
window.addEventListener('resize', updateJourneyBird);

// Initial position.
updateJourneyBird();

</script>
</body>
</html>

Goal: Create a glowing underline that draws itself underneath each chapter title when the viewer scrolls into a scene. It should work on all eight scenes.

Constraints:
Do not change the template script
Add new code at the end
No library I cannot explain
Contrast stays 4.5 : 1 or higher
Underline amination should show up for each story title in all scenes

Output: Give me the CSS and JavaScript with comments explaining each section and tell me exactly where to paste them.

Check: When I scroll into each scene, a glowing line should smoothly grow underneath the chapter title. When I scroll to another scene, its title should have its own underline.

What I got: All scenes had glowing underline amination that appeared for each chapter  title.
What I chnaged: I changed the color to the underline to fit my theme better.


Aminated Story title prompt: 

Context:I am building a scrolling story website using an existing HTML template. I want to create a animated story title for "The Seasons Within"  Here is my index.html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Seasons Within</title>
<meta name="color-scheme" content="dark light" />


<style>
  :root{ --bg:#0b1020; --fg:#eaf2ff; --muted:#cbd6ea; --accent:#7cc7ff; }
  html,body{
  margin:0;
  min-height:100%;
  background:var(--bg);
  color:var(--fg);
  font:18px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,serif;
  overflow-x:hidden;
}
 

  /* Intro/Outro fades */
  #pageFade, #endFade{
    position:fixed; inset:0; background:#000; z-index:9999; opacity:1; pointer-events:none;
    transition:opacity 900ms ease;
  }
  #pageFade.hide{ opacity:0; }
  #endFade{ opacity:0; }
  #endFade.show{ opacity:1; }

  .hud{position:fixed; inset:1rem 1rem auto auto; z-index:10; display:flex; gap:.5rem}
  .btn{
    border:1px solid rgba(127,199,255,.35);
    background:rgba(11,16,32,.55); color:var(--fg);
    padding:.5rem .75rem; border-radius:.65rem; cursor:pointer;
    font-family:"Spectral", serif; font-size:.95rem
  }
  .btn:focus-visible{outline:2px dashed var(--accent); outline-offset:2px}

  .scene{position:relative; min-height:100vh; display:grid; place-items:center; overflow:hidden}
  .video-wrap{position:absolute; inset:0; z-index:0; overflow:hidden}
  .video-wrap video{
    position:absolute; min-width:100%; min-height:100%; width:auto; height:auto; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(1.04);
    object-fit:cover; filter:brightness(.65) saturate(.85);
    opacity:0; transition: opacity 900ms ease, transform 2000ms ease;
    will-change:opacity, transform;
  }
  .scene.active .video-wrap video{ opacity:1; transform:translate(-50%,-50%) scale(1); }

  .scrim{position:absolute; inset:0; background:linear-gradient(to bottom,rgba(0,0,0,.28),rgba(0,0,0,.58)); z-index:1}

  .panel{
    position:relative; z-index:2; max-width:72ch; text-align:center;
    background:rgba(11,16,32,.82); border:1px solid rgba(127,199,255,.22);
    border-radius:14px; padding:1.1rem 1.3rem; margin:9vh 1rem;
    transform:translateY(16px); opacity:0; transition:opacity 700ms ease, transform 700ms ease;
    box-shadow: 0 8px 32px rgba(0,0,0,.3);
  }
  .panel.show{opacity:1; transform:none}

  
/* Main story and chapter headings */

/* Smaller, balanced headings */
  .panel h1, .panel h2{
    margin:.15rem 0 .5rem;
    line-height:1.08;
    font-family:"Cinzel","Spectral",serif;
    font-weight:700; letter-spacing:.015em;
    font-size: clamp(1.6rem, 4.2vw, 3.2rem);

  /* Slightly reduced lead size */
  .lead{
    color:var(--muted);
    font-family:"Spectral",serif; font-weight:500;
    font-size: clamp(1.05rem, 2.1vw, 1.45rem);
    line-height:1.35; margin:0 auto;
  }

  /* One sentence per line (JS wraps in .line) */
  .lead .line{ display:block; margin:.12em 0; white-space:pre-wrap; }

  .hint{color:#cfe6ff; font-size: clamp(.95rem, 1.6vw, 1.1rem); opacity:.9; margin-top:.6rem}

  /* Progress dots */
  .dots{position:fixed; left:1rem; top:50%; transform:translateY(-50%); z-index:10; display:grid; gap:.5rem}
  .dot{width:.7rem; height:.7rem; border-radius:50%; border:1px solid rgba(127,199,255,.6); background:transparent; cursor:pointer}
  .dot.active{background:var(--accent); box-shadow:0 0 0 3px rgba(124,199,255,.25)}

  /* Positions the 3D canvas above the video (z-index: 0) and below the scrim/text (z-index: 1 & 2) */
#birdCanvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none; /* Ensures clicks/scrolls pass right through to the page */
}

/* Additional constraint: hide or freeze canvas transitions if user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  #birdCanvas {
    opacity: 0.85;
  }
}

/* ===== Seasonal Color Transitions ===== */

/* Smoothly transition the scene's background color */
.scene {
  transition: background-color 1.2s ease;
}

/* Spring - soft green and peaceful */
#scene-1 {
  background-color: #A8B98A;
}

/* Summer - warm golden atmosphere */
#scene-2 {
  background-color: #D6B477;
}

/* Daylight Fading - darker purple atmosphere */
#scene-3 {
  background-color: #40334D;
}

/* Autumn - warm earthy colors */
#scene-4 {
  background-color: #A66F50;
}

/* Winter - cool blue atmosphere */
#scene-5 {
  background-color: #718FA4;
}

/* Choose Your Path - darker purple atmosphere */
#scene-6 {
  background-color: #594B68;
}

/* Resist - cold and dark winter */
#scene-7 {
  background-color: #293C4B;
}

/* Embrace - bright and hopeful spring */
#scene-8 {
  background-color: #A8B98A;
}


/* ===== Scroll Effect 2: Sentence Reveal ===== */

/* Keep each sentence hidden before it is revealed. */
.panel .lead .line {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 800ms ease, transform 800ms ease;
}

/* Reveal each sentence smoothly. */
.panel .lead .line.line-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Respect visitors who prefer reduced motion. */
@media (prefers-reduced-motion: reduce) {
  .panel .lead .line {
    opacity: 1;
    transform: none;
    transition: none;
  }
}

/* ===== Scroll Effect 3: Bird's Journey ===== */

#scrollBird {
  position: fixed;
  left: 0;
  top: 18%;
  z-index: 999;
  font-size: 35px;
  pointer-events: none;
  will-change: left, top;
}

/* Mobile bird size */
@media (max-width: 600px) {
  #scrollBird {
    font-size: 1.5rem;
    top: 12%;
  }
}


/* ===== Scroll Effect 4: Chapter Title Underline ===== */

/* Prepare chapter titles for the underline. */
.panel h2 {
  position: relative;
  display: table;
  margin-left: auto;
  margin-right: auto;
  padding-bottom: 12px;
}

/* Create the underline, initially hidden. */
.panel h2::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 0;
  height: 3px;
  background: #d4e2ee;
  box-shadow: 0 0 8px #c8dbeb;
  transform: translateX(-50%);
  transition: width 1.2s ease;
}

/* Draw the underline when the scene becomes active. */
.panel.title-underline h2::after {
  width: 100%;
}

/* Respect reduced motion preferences. */
@media (prefers-reduced-motion: reduce) {
  .panel h2::after {
    transition: none;
    width: 100%;
  }
}

</style>
</head>
<body>

<div id="pageFade" aria-hidden="true"></div>
<div id="endFade" aria-hidden="true"></div>

<div class="hud" role="region" aria-label="Controls">
  <button class="btn" id="muteBtn" aria-pressed="true">🔇 Muted</button>
  <button class="btn" id="pauseAllBtn">⏸ Pause All</button>
</div>

<div class="dots" id="dots" aria-label="Scene navigation"></div>

<!-- Scenes -->
<section class="scene" id="scene-1" aria-label="Spring Innocence">
  <div class="video-wrap" aria-hidden="true">
    <!--Put the first scene.mp4-->
    <video class="story-video" src="scene1.mp4" poster="scene1.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
 <div class="panel">

  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h1>Spring Innocence</h1>
     <!--Put text of the story-->
    <p class="lead">There was once a time when I felt like a bird in the breeze. Where time was abundant, with no place to be.</p>
    <div class="hint">This story contains sound and narration. Press Muted (top right) to turn them on. Then scroll.</div>
  </div>
</section>

<section class="scene" id="scene-2" aria-label="Summer Expectations">
  <div class="video-wrap" aria-hidden="true">
     <!--Put the second scene.mp4-->
    <video class="story-video" src="scene2.mp4" poster="scene2.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Summer Expectations</h2>
      <!--Put text of the story-->
    <p class="lead">As time passed, I learned expectations of who I must be. Days grew longer, but I grew weaker. Burned quickly, I ran to conform, to lock myself away, so the smiles could return.</p>
  </div>
</section>

<section class="scene" id="scene-3" aria-label="Daylight Fading">
  <div class="video-wrap" aria-hidden="true">
    <video class="story-video" src="scene3.mp4" poster="scene3.jpg" autoplay muted playsinline preload="metadata" loop></video>
    <!-- See-through 3D canvas layered directly over the video and under the scrim/panel -->
    <canvas id="birdCanvas"></canvas>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
    <h2>Daylight Fading</h2>
    <p class="lead">Somewhere between fitting in and growing up, I forget who I am. Consumed by the sun, but I'm still cold. To break free is a prison; to stay in is miserable.</p>
  </div>
</section>

<section class="scene" id="scene-4" aria-label="Autumn Calling">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 4 here-->
    <video class="story-video" src="scene4.mp4" poster="scene4.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Autumn Calling</h2>
     <!--Put the text here-->
    <p class="lead">Like leaves falling from a branch, I let myself go. To rediscover who I'm, to become my own.</p>
  </div>
</section>

<section class="scene" id="scene-5" aria-label="Winter Stillness">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 5 here-->
    <video class="story-video" src="scene5.mp4" poster="scene5.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Winter Stillness</h2>
     <!--Put the text here-->
    <p class="lead">Ashes to Ashes. I rebuild myself from the left residue. The flame I once feared became my biggest pursuit. As night once again becomes still, not a minute to waste.</p>
  </div>
</section>

<section class="scene" id="scene-6" aria-label="Choose your path ">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 6 here-->
    <video class="story-video" src="scene6.mp4" poster="scene6.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Choose your path </h2>
     <!--Put the text here-->
    <p class="lead">Must I resist the season change or let the unknown be embraced?</p>
  </div>
</section>

<section class="scene" id="scene-7" aria-label="Endless Winter">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 7 here-->
    <video class="story-video" src="scene7.mp4" poster="scene7.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Endless Winter</h2>
     <!--Put the text here-->
    <p class="lead">The cold has taken over. Winter shows no mercy with its embrace. I held on to false expectations; all that time I have waste.</p>
  </div>
</section>

<section class="scene" id="scene-8" aria-label="New Spring">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 8 here-->
    <video class="story-video" src="scene8.mp4" poster="scene8.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>New Spring</h2>
     <!--Put the text here-->
    <p class="lead">The unknown embraces me with warmth, how the colors shine bright. Like a bird once again, how I missed taking flight.</p>
  </div>
</section>



<script type="module">
/* ======= Video orchestration + transitions (unchanged) ======= */
const scenes = Array.from(document.querySelectorAll('.scene'));
const videos = scenes.map(s => s.querySelector('video'));
const panels = scenes.map(s => s.querySelector('.panel'));
const dotsWrap = document.getElementById('dots');
const muteBtn = document.getElementById('muteBtn');
const pauseAllBtn = document.getElementById('pauseAllBtn');
const pageFade = document.getElementById('pageFade');
const endFade = document.getElementById('endFade');

let muted = true, globallyPaused = false;

/* Dots */
scenes.forEach((sec, i) => {
  const b = document.createElement('button');
  b.className = 'dot';
  b.title = sec.getAttribute('aria-label') || `Scene ${i+1}`;
  b.addEventListener('click', () => sec.scrollIntoView({ behavior:'smooth' }));
  dotsWrap.appendChild(b);
});
function setDot(i, active){
  const dots = dotsWrap.children;
  for (let k=0;k<dots.length;k++) dots[k].classList.toggle('active', k===i && active);
}

/* Intro */
window.addEventListener('load', () => {
  requestAnimationFrame(() => {
    pageFade.classList.add('hide');
    activateScene(0);
    panels[0]?.classList.add('show');
    setDot(0, true);
    splitLeadSentences();
  });
});

/* Helpers */
function isInView(el, minRatio=0.3){
  const r = el.getBoundingClientRect();
  const vpH = window.innerHeight || document.documentElement.clientHeight;
  const top = Math.max(0, r.top);
  const bottom = Math.min(vpH, r.bottom);
  const visible = Math.max(0, bottom - top);
  const ratio = visible / Math.min(vpH, r.height);
  return ratio >= minRatio;
}
function activateScene(i){ scenes.forEach((s, k) => s.classList.toggle('active', k===i)); }
async function playIfPossible(v){ if (!globallyPaused) { try { await v.play(); } catch {} } }

/* Observers */
if ('IntersectionObserver' in window) {
  const sceneIO = new IntersectionObserver(entries => {
    entries.forEach(async e => {
      const i = scenes.indexOf(e.target);
      const v = videos[i];
      if (e.isIntersecting && e.intersectionRatio >= 0.3) {
        activateScene(i); v.muted = muted; await playIfPossible(v); setDot(i, true);
      } else { v.pause(); v.currentTime = Math.max(0, v.currentTime - 0.2); setDot(i, false); }
    });
  }, { threshold: [0, 0.3, 1] });
  scenes.forEach(s => sceneIO.observe(s));

  const panelIO = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting && e.intersectionRatio >= 0.3) e.target.classList.add('show'); });
  }, { threshold: [0, 0.3, 1] });
  panels.forEach(p => panelIO.observe(p));
} else {
  const onScroll = () => {
    scenes.forEach((s, i) => {
      const inView = isInView(s, 0.3);
      const v = videos[i];
      s.classList.toggle('active', inView);
      if (inView) { v.muted = muted; playIfPossible(v); setDot(i,true); panels[i]?.classList.add('show'); }
      else { v.pause(); setDot(i,false); }
    });
  };
  addEventListener('scroll', onScroll, { passive:true }); onScroll();
}

/* Scene 3 end fade */
const scene3 = document.getElementById('scene-3');
const video3 = scene3.querySelector('video');
video3.addEventListener('ended', () => {
  videos.forEach(v => v.pause());
  endFade.classList.add('show');
  setTimeout(() => endFade.classList.remove('show'), 5000);
});

/* Mobile kick */
['click','touchstart','keydown'].forEach(evt => {
  window.addEventListener(evt, async () => {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { v.muted = muted; try { await v.play(); } catch {} }
  }, { once:true, passive:true });
});

/* HUD */
muteBtn.addEventListener('click', async () => {
  muted = !muted;
  muteBtn.textContent = muted ? '🔇 Muted' : '🔊 Sound On';
  muteBtn.setAttribute('aria-pressed', String(!muted));
  videos.forEach(v => v.muted = muted);
  if (!muted) {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { try { await v.play(); } catch {} }
  }
});
pauseAllBtn.addEventListener('click', async () => {
  globallyPaused = !globallyPaused;
  pauseAllBtn.textContent = globallyPaused ? '▶️ Resume' : '⏸ Pause All';
  if (globallyPaused) videos.forEach(v => v.pause());
  else {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v) { try { await v.play(); } catch {} }
  }
});

/* Sentence-per-line */
function splitLeadSentences(){
  const leads = document.querySelectorAll('.panel .lead');
  leads.forEach(p => {
    if (p.dataset.split === '1') return;
    const text = p.textContent.trim();
    const parts = text.replace(/\s+/g,' ').match(/[^.!?]+[.!?…]?/g);
    if (!parts) return;
    p.textContent = '';
    parts.forEach(seg => {
      const t = seg.trim(); if (!t) return;
      const span = document.createElement('span');
      span.className = 'line'; span.textContent = t; p.appendChild(span);
    });
    p.dataset.split = '1';
  });
}

/* ======= Scene 3: 3D Meshy Bird Animation ======= */
import * as THREE from 'https://esm.sh/three@0.160.0';
import { GLTFLoader } from 'https://esm.sh/three@0.160.0/examples/jsm/loaders/GLTFLoader.js';

// Grab Scene 3 elements and check OS reduced-motion preference
const birdCanvas = document.getElementById('birdCanvas');
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

// Initialize transparent WebGL renderer so scene3.mp4 shows underneath
const renderer = new THREE.WebGLRenderer({ canvas: birdCanvas, alpha: true, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap DPR at 2 for smooth performance
renderer.setSize(scene3.clientWidth, scene3.clientHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;

// Set up 3D scene and camera matching standard widescreen framing
const threeScene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, scene3.clientWidth / scene3.clientHeight, 0.1, 100);
camera.position.set(0, 0, 8);

// Cool, overcast rainy lighting to match the dark green/grey foliage in scene3.mp4
const hemiLight = new THREE.HemisphereLight(0xb8d0e8, 0x263322, 1.35);
threeScene.add(hemiLight);
const dirLight = new THREE.DirectionalLight(0xdceeff, 1.1);
dirLight.position.set(3, 5, 4);
threeScene.add(dirLight);

// Load the Meshy .glb model and prepare animation state
let bird = null, mixer = null;
const loader = new GLTFLoader();
loader.load('bird.glb', (gltf) => {
  bird = gltf.scene;
  bird.scale.set(1.35, 1.35, 1.35); // Adjust scale if your Meshy export is larger/smaller
  bird.position.set(3.2, 1.1, 0);    // Start in the open rainy clearing on the right
  threeScene.add(bird);

  // If the Meshy file includes a rigged flap animation, play it automatically
  if (gltf.animations && gltf.animations.length > 0) {
    mixer = new THREE.AnimationMixer(bird);
    mixer.clipAction(gltf.animations[0]).play();
  }
});

// Keep canvas sharp and aligned if the browser window resizes
window.addEventListener('resize', () => {
  if (!scene3) return;
  camera.aspect = scene3.clientWidth / scene3.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(scene3.clientWidth, scene3.clientHeight);
});

// Smooth easing helper for natural acceleration and deceleration
const easeInOutCubic = (t) => t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;

// Main render loop synced directly to video3.currentTime
let lastFrameTime = performance.now();
function animateBird(now) {
  requestAnimationFrame(animateBird);
  const delta = (now - lastFrameTime) / 1000;
  lastFrameTime = now;

  // Constraint check: only animate when Scene 3 is visible and not globally paused
  const scene3Visible = scene3.classList.contains('active') && isInView(scene3, 0.25);
  if (!bird || globallyPaused || !scene3Visible) return;

  // Constraint check: if Reduced Motion is on, park the bird safely under the branch and render once
  if (prefersReducedMotion) {
    bird.position.set(-5.8, -0.35, -0.4); // Changed from 2.35 to -4.8 to move the bird further left and under the branch
    bird.rotation.set(0.05, 0.5, 0);
    renderer.render(threeScene, camera);
    return;
  }

  // Sync timeline to the 10-second video clock (0.0s to 10.0s)
  const t = video3.currentTime || 0;

  if (t < 4.0) {
    // PHASE 1 (0s - 4s): Flying & gliding in the open rain on the right side
    if (mixer) mixer.update(delta);
    const p = t / 4.0;
    bird.position.x = 3.2 - p * 1.6;                       // Drift gradually toward center-right
    bird.position.y = 0.8 + Math.sin(t * 3.2) * 0.28;      // Natural vertical wingbeat bobbing
    bird.position.z = Math.cos(t * 1.5) * 0.3;             // Subtle depth sway
    bird.rotation.y = -Math.PI * 0.45;                     // Facing left toward the tree branches
    bird.rotation.z = Math.sin(t * 3.2) * 0.14;            // Gentle body roll with each flap
    bird.rotation.x = 0.08;
    bird.scale.setScalar(1.35);
  } else if (t < 5.6) {
    // PHASE 2 (4.0s - 5.6s): Thunder strikes at 4s! Bird darts quickly into the left branch cover
    if (mixer) mixer.update(delta * 1.8);                  // Faster, startled wingbeats
    const dart = easeInOutCubic((t - 4.0) / 1.6);
    bird.position.x = THREE.MathUtils.lerp(1.6, -5.8, dart); // Dart into the dense left foliage
    bird.position.y = THREE.MathUtils.lerp(0.8, -0.35, dart) + Math.sin(dart * Math.PI) * 0.35; // Arc slightly upward before dipping under leaves
    bird.position.z = THREE.MathUtils.lerp(0, -0.45, dart);   // Tuck slightly deeper into the canopy
    bird.rotation.z = Math.sin(dart * Math.PI) * -0.35;       // Bank sharply into the turn
    bird.rotation.y = THREE.MathUtils.lerp(-Math.PI * 0.45, 0.55, dart); // Turn outward to watch the storm
    bird.scale.setScalar(THREE.MathUtils.lerp(1.35, 1.15, dart)); // Slightly smaller as it recedes under the branch
  } else {
    // PHASE 3 (5.6s - 10s): Sheltered & perched under the branch, breathing gently while rain falls
    const idle = t - 5.6;
    bird.position.x = -5.8;
    bird.position.y = -0.35 + Math.sin(idle * 2.2) * 0.025; // Subtle chest breathing/branch sway
    bird.position.z = -0.45;
    bird.rotation.x = 0.04;
    bird.rotation.z = Math.sin(idle * 1.4) * 0.03;          // Gentle branch wind sway
    // Nervous head/body glances watching the rain
    bird.rotation.y = 0.55 + Math.sin(idle * 1.1) * 0.18;
    bird.scale.setScalar(1.15);
  }

  renderer.render(threeScene, camera);
}
requestAnimationFrame(animateBird);


/* ===== Scene Background Music ===== */

// Create 8 background music tracks, one for each scene.
const musicTracks = Array.from({ length: 8 }, (_, i) => {

  // Load the music file for each scene (amb1.mp3, amb2.mp3, etc.).
  const audio = new Audio(`amb${i + 1}.mp3`);

  // Background music repeats while its scene is active.
  audio.loop = true;

  // Start muted until the user turns sound on.
  audio.volume = 0;
  audio.muted = true;

  return audio;
});

// Remember which scene's music is currently playing.
let currentMusicScene = -1;

// Set the duration of the music fade transition.
const musicFadeDuration = 1200;


/* ===== Scene Narration ===== */

// Create 8 narration files, one for each scene.
const narrations = Array.from({ length: 8 }, (_, i) => {

  // Load the narration file (narr1.mp3, narr2.mp3, etc.).
  const audio = new Audio(`narr${i + 1}.mp3`);

  // Narration should only play once, not loop.
  audio.loop = false;

  return audio;
});

// Remember which scene's narration is currently selected.
let currentNarrationScene = -1;

// Keep track of scenes whose narration has already played.
const playedNarrations = new Set();


/* ===== Music Fade Function ===== */

// Gradually increase or decrease the music volume.
function fadeMusic(audio, targetVolume) {

  // Clear any previous fade to prevent overlapping transitions.
  clearInterval(audio.fadeTimer);

  const startVolume = audio.volume;
  const steps = 24;
  const change = (targetVolume - startVolume) / steps;
  let step = 0;

  // Change the volume gradually.
  audio.fadeTimer = setInterval(() => {

    step++;

    audio.volume = Math.max(0, Math.min(1,
      startVolume + change * step
    ));

    // Stop the fade when the target volume is reached.
    if (step >= steps) {

      clearInterval(audio.fadeTimer);
      audio.volume = targetVolume;

      // Stop and reset music after fading out.
      if (targetVolume === 0) {
        audio.pause();
        audio.currentTime = 0;
      }
    }

  }, musicFadeDuration / steps);
}


/* ===== Stop Previous Scene Audio ===== */

// Stop the previous narration when a new scene becomes active.
function stopPreviousNarration() {

  narrations.forEach(audio => {
    audio.pause();
    audio.currentTime = 0;
  });

}


/* ===== Play Scene Narration ===== */

// Play the narration belonging to the active scene.
function playSceneNarration(index) {

  // Do not play if sound is muted or everything is paused.
  if (muted || globallyPaused) return;

  // Do not repeat narration that has already played.
  if (playedNarrations.has(index)) return;

  const audio = narrations[index];

  // Remember that this scene's narration has started.
  playedNarrations.add(index);

  // Start the narration file.
  audio.play().catch(error => {
    // Allow the narration to be attempted again if playback fails.
    playedNarrations.delete(index);
    console.warn("Narration could not play:", error);
  });

}


/* ===== Switch Music Between Scenes ===== */

// Change the background music when a new scene becomes active.
function changeSceneMusic(index) {

  // Do not restart music if the scene has not changed.
  if (index === currentMusicScene) return;

  const oldIndex = currentMusicScene;
  currentMusicScene = index;

  // Fade out the previous scene's music.
  if (oldIndex !== -1) {
    fadeMusic(musicTracks[oldIndex], 0);
  }

  // Select the new scene's music.
  const newAudio = musicTracks[index];

  // Only play music when sound is on and Pause All is inactive.
  if (!muted && !globallyPaused) {

    newAudio.muted = false;
    newAudio.volume = 0;

    // Start the new music and gradually fade it in.
    newAudio.play().then(() => {
      fadeMusic(newAudio, 0.10);
    }).catch(error => {
      console.warn("Background music could not play:", error);
    });

  }

}


/* ===== Detect the Visible Scene ===== */

// Store the visibility of all eight scenes.
const audioRatios = new Array(8).fill(0);

// Observe which scene is currently most visible.
const audioObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const index = scenes.indexOf(entry.target);

    if (index !== -1) {
      audioRatios[index] = entry.intersectionRatio;
    }

  });

  // Find the scene taking up the largest visible area.
  let bestIndex = -1;
  let bestRatio = 0.3;

  audioRatios.forEach((ratio, index) => {

    if (ratio > bestRatio) {
      bestRatio = ratio;
      bestIndex = index;
    }

  });

  // Only switch audio when a valid scene is visible.
  if (bestIndex !== -1 && bestIndex !== currentMusicScene) {

    // Stop the previous scene's narration.
    stopPreviousNarration();

    // Remember the new narration scene.
    currentNarrationScene = bestIndex;

    // Change the background music.
    changeSceneMusic(bestIndex);

    // Play the new scene's narration if sound is on.
    playSceneNarration(bestIndex);

  }

}, { threshold: [0, 0.3, 0.6, 1] });

// Observe all eight scenes.
scenes.forEach(scene => {
  audioObserver.observe(scene);
});


/* ===== Connect Audio to the Mute Button ===== */

// Make Sound On and Muted control both music and narration.
muteBtn.addEventListener('click', () => {

  // Apply the current mute setting to all background music.
  musicTracks.forEach(audio => {
    audio.muted = muted;
  });

  // Apply the current mute setting to all narration.
  narrations.forEach(audio => {
    audio.muted = muted;
  });

  // When sound is turned on, start the current scene's audio.
  if (!muted && !globallyPaused) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Play the current scene's narration if it has not played yet.
    if (currentNarrationScene !== -1) {
      playSceneNarration(currentNarrationScene);
    }

  }

});


/* ===== Connect Audio to the Pause All Button ===== */

// Make Pause All control both background music and narration.
pauseAllBtn.addEventListener('click', () => {

  // Pause all audio when Pause All is pressed.
  if (globallyPaused) {

    musicTracks.forEach(audio => audio.pause());
    narrations.forEach(audio => audio.pause());

  } else if (!muted) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Resume the current narration from where it stopped.
    if (currentNarrationScene !== -1) {

      const narration = narrations[currentNarrationScene];

      if (!playedNarrations.has(currentNarrationScene)) {
        playSceneNarration(currentNarrationScene);
      } else {
        narration.play().catch(() => {});
      }

    }

  }

});


/* ===== Seasonal Color Transition Effect ===== */

// Select all 8 story scenes.
const seasonalScenes = document.querySelectorAll('.scene');

// Watch the scenes as the viewer scrolls.
const seasonalObserver = new IntersectionObserver((entries) => {

  entries.forEach(entry => {

    // Check if the scene is visible on screen.
    if (entry.isIntersecting) {

      // Add the active class to the visible scene.
      entry.target.classList.add('season-active');

    } else {

      // Remove the class when the scene is no longer visible.
      entry.target.classList.remove('season-active');

    }

  });

}, {
  threshold: 0.5
});

// Apply the observer to every scene.
seasonalScenes.forEach(scene => {
  seasonalObserver.observe(scene);
});


/* ===== Scroll Effect 2: Sentence Reveal ===== */

// Make sure the story text is separated into individual sentences.
splitLeadSentences();

// Select all 8 story scenes.
const revealScenes = document.querySelectorAll('.scene');

// Store the timers so they can be stopped when leaving a scene.
const revealTimers = new Map();

// Check whether the visitor prefers reduced motion.
const reduceSentenceMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches;


// ===== Reveal Sentences One at a Time =====

function revealSceneSentences(scene) {

  // Find all the sentences inside the current scene.
  const sentences = scene.querySelectorAll('.lead .line');

  // Stop if there are no sentences.
  if (!sentences.length) return;

  // If reduced motion is enabled, show everything immediately.
  if (reduceSentenceMotion) {
    sentences.forEach(line => {
      line.classList.add('line-visible');
    });
    return;
  }

  // Make sure all sentences start hidden.
  sentences.forEach(line => {
    line.classList.remove('line-visible');
  });

  // Reveal each sentence after the previous one.
  const timers = sentences.forEach((line, index) => {

    const timer = setTimeout(() => {

      // Make this sentence visible.
      line.classList.add('line-visible');

    }, index * 2500); // Wait 2.5 seconds between sentences.

    // Save the timer so it can be cancelled later.
    if (!revealTimers.has(scene)) {
      revealTimers.set(scene, []);
    }

    revealTimers.get(scene).push(timer);

  });
}



// ===== Reset Sentences When Leaving a Scene =====

function resetSceneSentences(scene) {

  // Stop any sentences that have not appeared yet.
  const timers = revealTimers.get(scene) || [];

  timers.forEach(timer => clearTimeout(timer));

  // Remove the saved timers.
  revealTimers.delete(scene);

  // Hide all sentences so the effect can play again.
  const sentences = scene.querySelectorAll('.lead .line');

  sentences.forEach(line => {
    line.classList.remove('line-visible');
  });
}


// ===== Detect When a Scene Enters the Screen =====

// Watch how much of each scene is visible.
const sentenceObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const scene = entry.target;

    // Start the sentence reveal when the scene is mostly visible.
    if (entry.isIntersecting && entry.intersectionRatio >= 0.55) {

      // Reveal the sentences in order.
      revealSceneSentences(scene);

    } else {

      // Reset the effect when leaving the scene.
      resetSceneSentences(scene);

    }

  });

}, {
  threshold: [0, 0.55, 1]
});


// ===== Apply the Effect to All 8 Scenes =====

// Make every scene use the sentence reveal effect.
revealScenes.forEach(scene => {
  sentenceObserver.observe(scene);
});


/* ===== Scroll Effect 3: Bird Journey ===== */

// Create the bird.
const journeyBird = document.createElement('div');
journeyBird.id = 'scrollBird';
journeyBird.textContent = '🕊️';

document.body.appendChild(journeyBird);

// Update the bird's position while scrolling.
function updateJourneyBird() {

  // Get total scrollable page height.
  const totalHeight =
    document.documentElement.scrollHeight - window.innerHeight;

  // Get scroll progress from 0 to 1.
  const progress = totalHeight > 0
    ? window.scrollY / totalHeight
    : 0;

  // Calculate the bird's horizontal position.
  const maxDistance =
    window.innerWidth - journeyBird.offsetWidth - 40;

  const x = 20 + Math.max(0, Math.min(1, progress)) * maxDistance;

  // Apply horizontal movement using translateX.
  journeyBird.style.left = '0px';
  journeyBird.style.transform = `translateX(${x}px)`;

  // Gentle vertical flying movement.
  const y = Math.sin(progress * Math.PI * 16) * 10;
  journeyBird.style.top = `calc(18% + ${y}px)`;

}

// Update during scrolling.
window.addEventListener('scroll', updateJourneyBird, {
  passive: true
});

// Update when resizing.
window.addEventListener('resize', updateJourneyBird);

// Initial position.
updateJourneyBird();

/* ===== Scroll Effect 4: Chapter Title Underline ===== */

// Select all story panels.
const underlinePanels = document.querySelectorAll('.scene .panel');

// Watch when each chapter enters the screen.
const underlineObserver = new IntersectionObserver((entries) => {

  entries.forEach(entry => {

    // Check if the chapter is visible.
    if (entry.isIntersecting) {

      // Draw the underline.
      entry.target.classList.add('title-underline');

    } else {

      // Reset the underline when leaving the scene.
      entry.target.classList.remove('title-underline');

    }

  });

}, {
  threshold: 0.5
});

// Apply the effect to all eight chapters.
underlinePanels.forEach(panel => {
  underlineObserver.observe(panel);
});


</script>
</body>
</html>

Goal: Add the main title "The Seasons Within" above the chapter title in Scene 1. Make each letter rise from below, one after another, when the page loads.

Constraints:
Use CSS keyframes
A screen reader still reads the title as one phrase
With reduced motion on, the title just appears
Add new code at the end
Make the main title slightly bigger than the H2 chapter titles.

Output: Give me the CSS and JavaScript code, with comments explaining each section and clear instructions on where to paste it.

Check: Make sure each letter rises one after another.The title stays visible afterwards. The main title is bigger than the chapter title. Everything else still works.

What I got: Code that matched my scroll 4 chapter titles. The story title was animated but not exactly how i asked for.
What changed: The code for the title to rise using CSS and JavaScript, I changed my H1 and H2 since before they were the same font size. 


Honor less motion prompt: 

Context: I want to build a more accesable option using reduced motion for viewers who need or what to use. I will paste my complete index.html : <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The Seasons Within</title>
<meta name="color-scheme" content="dark light" />


<style>
  :root{ --bg:#0b1020; --fg:#eaf2ff; --muted:#cbd6ea; --accent:#7cc7ff; }
  html,body{
  margin:0;
  min-height:100%;
  background:var(--bg);
  color:var(--fg);
  font:18px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,serif;
  overflow-x:hidden;
}
 

  /* Intro/Outro fades */
  #pageFade, #endFade{
    position:fixed; inset:0; background:#000; z-index:9999; opacity:1; pointer-events:none;
    transition:opacity 900ms ease;
  }
  #pageFade.hide{ opacity:0; }
  #endFade{ opacity:0; }
  #endFade.show{ opacity:1; }

  .hud{position:fixed; inset:1rem 1rem auto auto; z-index:10; display:flex; gap:.5rem}
  .btn{
    border:1px solid rgba(127,199,255,.35);
    background:rgba(11,16,32,.55); color:var(--fg);
    padding:.5rem .75rem; border-radius:.65rem; cursor:pointer;
    font-family:"Spectral", serif; font-size:.95rem
  }
  .btn:focus-visible{outline:2px dashed var(--accent); outline-offset:2px}

  .scene{position:relative; min-height:100vh; display:grid; place-items:center; overflow:hidden}
  .video-wrap{position:absolute; inset:0; z-index:0; overflow:hidden}
  .video-wrap video{
    position:absolute; min-width:100%; min-height:100%; width:auto; height:auto; top:50%; left:50%;
    transform:translate(-50%,-50%) scale(1.04);
    object-fit:cover; filter:brightness(.65) saturate(.85);
    opacity:0; transition: opacity 900ms ease, transform 2000ms ease;
    will-change:opacity, transform;
  }
  .scene.active .video-wrap video{ opacity:1; transform:translate(-50%,-50%) scale(1); }

  .scrim{position:absolute; inset:0; background:linear-gradient(to bottom,rgba(0,0,0,.28),rgba(0,0,0,.58)); z-index:1}

  .panel{
    position:relative; z-index:2; max-width:72ch; text-align:center;
    background:rgba(11,16,32,.82); border:1px solid rgba(127,199,255,.22);
    border-radius:14px; padding:1.1rem 1.3rem; margin:9vh 1rem;
    transform:translateY(16px); opacity:0; transition:opacity 700ms ease, transform 700ms ease;
    box-shadow: 0 8px 32px rgba(0,0,0,.3);
  }
  .panel.show{opacity:1; transform:none}

  
/* Main story and chapter headings */

.panel h1 {
  font-family: "Cinzel", "Spectral", serif;
  font-weight: 700;
  font-size: clamp(1.9rem, 4.8vw, 3.4rem);
  line-height: 1.2;
  letter-spacing: .08em;
  margin: .15rem 0 1.2rem;
}

.panel h2 {
  font-family: "Cinzel", "Spectral", serif;
  font-weight: 600;
  font-size: clamp(1.3rem, 3vw, 2rem);
  line-height: 1.15;
  letter-spacing: .04em;
  margin: .15rem 0 .8rem;
}

  /* Slightly reduced lead size */
  .lead{
    color:var(--muted);
    font-family:"Spectral",serif; font-weight:500;
    font-size: clamp(1.05rem, 2.1vw, 1.45rem);
    line-height:1.35; margin:0 auto;
  }

  /* One sentence per line (JS wraps in .line) */
  .lead .line{ display:block; margin:.12em 0; white-space:pre-wrap; }

  .hint{color:#cfe6ff; font-size: clamp(.95rem, 1.6vw, 1.1rem); opacity:.9; margin-top:.6rem}

  /* Progress dots */
  .dots{position:fixed; left:1rem; top:50%; transform:translateY(-50%); z-index:10; display:grid; gap:.5rem}
  .dot{width:.7rem; height:.7rem; border-radius:50%; border:1px solid rgba(127,199,255,.6); background:transparent; cursor:pointer}
  .dot.active{background:var(--accent); box-shadow:0 0 0 3px rgba(124,199,255,.25)}

  /* Positions the 3D canvas above the video (z-index: 0) and below the scrim/text (z-index: 1 & 2) */
#birdCanvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none; /* Ensures clicks/scrolls pass right through to the page */
}

/* Additional constraint: hide or freeze canvas transitions if user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  #birdCanvas {
    opacity: 0.85;
  }
}

/* ===== Seasonal Color Transitions ===== */

/* Smoothly transition the scene's background color */
.scene {
  transition: background-color 1.2s ease;
}

/* Spring - soft green and peaceful */
#scene-1 {
  background-color: #A8B98A;
}

/* Summer - warm golden atmosphere */
#scene-2 {
  background-color: #D6B477;
}

/* Daylight Fading - darker purple atmosphere */
#scene-3 {
  background-color: #40334D;
}

/* Autumn - warm earthy colors */
#scene-4 {
  background-color: #A66F50;
}

/* Winter - cool blue atmosphere */
#scene-5 {
  background-color: #718FA4;
}

/* Choose Your Path - darker purple atmosphere */
#scene-6 {
  background-color: #594B68;
}

/* Resist - cold and dark winter */
#scene-7 {
  background-color: #293C4B;
}

/* Embrace - bright and hopeful spring */
#scene-8 {
  background-color: #A8B98A;
}


/* ===== Scroll Effect 2: Sentence Reveal ===== */

/* Keep each sentence hidden before it is revealed. */
.panel .lead .line {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 800ms ease, transform 800ms ease;
}

/* Reveal each sentence smoothly. */
.panel .lead .line.line-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Respect visitors who prefer reduced motion. */
@media (prefers-reduced-motion: reduce) {
  .panel .lead .line {
    opacity: 1;
    transform: none;
    transition: none;
  }
}

/* ===== Scroll Effect 3: Bird's Journey ===== */

#scrollBird {
  position: fixed;
  left: 0;
  top: 18%;
  z-index: 999;
  font-size: 35px;
  pointer-events: none;
  will-change: left, top;
}

/* Mobile bird size */
@media (max-width: 600px) {
  #scrollBird {
    font-size: 1.5rem;
    top: 12%;
  }
}


/* ===== Scroll Effect 4: Chapter Title Underline ===== */

/* Prepare chapter titles for the underline. */
.panel h2 {
  position: relative;
  display: table;
  margin-left: auto;
  margin-right: auto;
  padding-bottom: 12px;
}

/* Create the underline, initially hidden. */
.panel h2::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 0;
  height: 3px;
  background: #d4e2ee;
  box-shadow: 0 0 8px #c8dbeb;
  transform: translateX(-50%);
  transition: width 1.2s ease;
}

/* Draw the underline when the scene becomes active. */
.panel.title-underline h2::after {
  width: 100%;
}

/* Respect reduced motion preferences. */
@media (prefers-reduced-motion: reduce) {
  .panel h2::after {
    transition: none;
    width: 100%;
  }
}


/* ===== Animated Story Title ===== */


/* ===== STORY TITLE ANIMATION ===== */

.story-title {
  font-family: "Cinzel", serif;
  font-size: clamp(2.2rem, 6vw, 4.5rem);
  font-weight: 700;
  letter-spacing: .12em;
  text-align: center;
  line-height: 1.2;
  margin: 0 auto 1.5rem;
  display: block;
  overflow: visible;
}

.story-title .title-letter {
  display: inline-block;
  opacity: 0;
  transform: translateY(80px);
  animation: titleLetterRise 1s ease-out forwards;
  animation-delay: calc(var(--letter-index) * 0.12s);
}

.story-title .title-space {
  display: inline-block;
  width: .3em;
}

@keyframes titleLetterRise {
  0% {
    opacity: 0;
    transform: translateY(80px);
  }

  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .story-title .title-letter {
    animation: none;
    opacity: 1;
    transform: none;
  }
}

</style>
</head>
<body>

<div id="pageFade" aria-hidden="true"></div>
<div id="endFade" aria-hidden="true"></div>

<div class="hud" role="region" aria-label="Controls">
  <button class="btn" id="muteBtn" aria-pressed="true">🔇 Muted</button>
  <button class="btn" id="pauseAllBtn">⏸ Pause All</button>
</div>

<div class="dots" id="dots" aria-label="Scene navigation"></div>

<!-- Scenes -->
<section class="scene" id="scene-1" aria-label="Spring Innocence">
  <div class="video-wrap" aria-hidden="true">
    <!--Put the first scene.mp4-->
    <video class="story-video" src="scene1.mp4" poster="scene1.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
 <div class="panel">

  <!-- Main animated story title -->
  <h1 class="story-title" aria-label="The Seasons Within">
    <span aria-hidden="true">The Seasons Within</span>
  </h1>
  <!-- Chapter title -->
  <h2>Spring Innocence</h2>
     <!--Put text of the story-->
    <p class="lead">There was once a time when I felt like a bird in the breeze. Where time was abundant, with no place to be.</p>
    <div class="hint">This story contains sound and narration. Press Muted (top right) to turn them on. Then scroll.</div>
  </div>
</section>

<section class="scene" id="scene-2" aria-label="Summer Expectations">
  <div class="video-wrap" aria-hidden="true">
     <!--Put the second scene.mp4-->
    <video class="story-video" src="scene2.mp4" poster="scene2.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Summer Expectations</h2>
      <!--Put text of the story-->
    <p class="lead">As time passed, I learned expectations of who I must be. Days grew longer, but I grew weaker. Burned quickly, I ran to conform, to lock myself away, so the smiles could return.</p>
  </div>
</section>

<section class="scene" id="scene-3" aria-label="Daylight Fading">
  <div class="video-wrap" aria-hidden="true">
    <video class="story-video" src="scene3.mp4" poster="scene3.jpg" autoplay muted playsinline preload="metadata" loop></video>
    <!-- See-through 3D canvas layered directly over the video and under the scrim/panel -->
    <canvas id="birdCanvas"></canvas>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
    <h2>Daylight Fading</h2>
    <p class="lead">Somewhere between fitting in and growing up, I forget who I am. Consumed by the sun, but I'm still cold. To break free is a prison; to stay in is miserable.</p>
  </div>
</section>

<section class="scene" id="scene-4" aria-label="Autumn Calling">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 4 here-->
    <video class="story-video" src="scene4.mp4" poster="scene4.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Autumn Calling</h2>
     <!--Put the text here-->
    <p class="lead">Like leaves falling from a branch, I let myself go. To rediscover who I'm, to become my own.</p>
  </div>
</section>

<section class="scene" id="scene-5" aria-label="Winter Stillness">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 5 here-->
    <video class="story-video" src="scene5.mp4" poster="scene5.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Winter Stillness</h2>
     <!--Put the text here-->
    <p class="lead">Ashes to Ashes. I rebuild myself from the left residue. The flame I once feared became my biggest pursuit. As night once again becomes still, not a minute to waste.</p>
  </div>
</section>

<section class="scene" id="scene-6" aria-label="Choose your path ">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 6 here-->
    <video class="story-video" src="scene6.mp4" poster="scene6.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Choose your path </h2>
     <!--Put the text here-->
    <p class="lead">Must I resist the season change or let the unknown be embraced?</p>
  </div>
</section>

<section class="scene" id="scene-7" aria-label="Endless Winter">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 7 here-->
    <video class="story-video" src="scene7.mp4" poster="scene7.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>Endless Winter</h2>
     <!--Put the text here-->
    <p class="lead">The cold has taken over. Winter shows no mercy with its embrace. I held on to false expectations; all that time I have waste.</p>
  </div>
</section>

<section class="scene" id="scene-8" aria-label="New Spring">
  <div class="video-wrap" aria-hidden="true">
     <!--Put scene 8 here-->
    <video class="story-video" src="scene8.mp4" poster="scene8.jpg" autoplay muted playsinline preload="metadata" loop></video>
  </div>
  <div class="scrim" aria-hidden="true"></div>
  <div class="panel">
     <!--Put name of the chapter-->
    <h2>New Spring</h2>
     <!--Put the text here-->
    <p class="lead">The unknown embraces me with warmth, how the colors shine bright. Like a bird once again, how I missed taking flight.</p>
  </div>
</section>



<script type="module">
/* ======= Video orchestration + transitions (unchanged) ======= */
const scenes = Array.from(document.querySelectorAll('.scene'));
const videos = scenes.map(s => s.querySelector('video'));
const panels = scenes.map(s => s.querySelector('.panel'));
const dotsWrap = document.getElementById('dots');
const muteBtn = document.getElementById('muteBtn');
const pauseAllBtn = document.getElementById('pauseAllBtn');
const pageFade = document.getElementById('pageFade');
const endFade = document.getElementById('endFade');

let muted = true, globallyPaused = false;

/* Dots */
scenes.forEach((sec, i) => {
  const b = document.createElement('button');
  b.className = 'dot';
  b.title = sec.getAttribute('aria-label') || `Scene ${i+1}`;
  b.addEventListener('click', () => sec.scrollIntoView({ behavior:'smooth' }));
  dotsWrap.appendChild(b);
});
function setDot(i, active){
  const dots = dotsWrap.children;
  for (let k=0;k<dots.length;k++) dots[k].classList.toggle('active', k===i && active);
}

/* Intro */
window.addEventListener('load', () => {
  requestAnimationFrame(() => {
    pageFade.classList.add('hide');
    activateScene(0);
    panels[0]?.classList.add('show');
    setDot(0, true);
    splitLeadSentences();
  });
});

/* Helpers */
function isInView(el, minRatio=0.3){
  const r = el.getBoundingClientRect();
  const vpH = window.innerHeight || document.documentElement.clientHeight;
  const top = Math.max(0, r.top);
  const bottom = Math.min(vpH, r.bottom);
  const visible = Math.max(0, bottom - top);
  const ratio = visible / Math.min(vpH, r.height);
  return ratio >= minRatio;
}
function activateScene(i){ scenes.forEach((s, k) => s.classList.toggle('active', k===i)); }
async function playIfPossible(v){ if (!globallyPaused) { try { await v.play(); } catch {} } }

/* Observers */
if ('IntersectionObserver' in window) {
  const sceneIO = new IntersectionObserver(entries => {
    entries.forEach(async e => {
      const i = scenes.indexOf(e.target);
      const v = videos[i];
      if (e.isIntersecting && e.intersectionRatio >= 0.3) {
        activateScene(i); v.muted = muted; await playIfPossible(v); setDot(i, true);
      } else { v.pause(); v.currentTime = Math.max(0, v.currentTime - 0.2); setDot(i, false); }
    });
  }, { threshold: [0, 0.3, 1] });
  scenes.forEach(s => sceneIO.observe(s));

  const panelIO = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting && e.intersectionRatio >= 0.3) e.target.classList.add('show'); });
  }, { threshold: [0, 0.3, 1] });
  panels.forEach(p => panelIO.observe(p));
} else {
  const onScroll = () => {
    scenes.forEach((s, i) => {
      const inView = isInView(s, 0.3);
      const v = videos[i];
      s.classList.toggle('active', inView);
      if (inView) { v.muted = muted; playIfPossible(v); setDot(i,true); panels[i]?.classList.add('show'); }
      else { v.pause(); setDot(i,false); }
    });
  };
  addEventListener('scroll', onScroll, { passive:true }); onScroll();
}

/* Scene 3 end fade */
const scene3 = document.getElementById('scene-3');
const video3 = scene3.querySelector('video');
video3.addEventListener('ended', () => {
  videos.forEach(v => v.pause());
  endFade.classList.add('show');
  setTimeout(() => endFade.classList.remove('show'), 5000);
});

/* Mobile kick */
['click','touchstart','keydown'].forEach(evt => {
  window.addEventListener(evt, async () => {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { v.muted = muted; try { await v.play(); } catch {} }
  }, { once:true, passive:true });
});

/* HUD */
muteBtn.addEventListener('click', async () => {
  muted = !muted;
  muteBtn.textContent = muted ? '🔇 Muted' : '🔊 Sound On';
  muteBtn.setAttribute('aria-pressed', String(!muted));
  videos.forEach(v => v.muted = muted);
  if (!muted) {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v && v.paused && !globallyPaused) { try { await v.play(); } catch {} }
  }
});
pauseAllBtn.addEventListener('click', async () => {
  globallyPaused = !globallyPaused;
  pauseAllBtn.textContent = globallyPaused ? '▶️ Resume' : '⏸ Pause All';
  if (globallyPaused) videos.forEach(v => v.pause());
  else {
    const i = scenes.findIndex(s => isInView(s, 0.3));
    const v = videos[Math.max(0,i)];
    if (v) { try { await v.play(); } catch {} }
  }
});

/* Sentence-per-line */
function splitLeadSentences(){
  const leads = document.querySelectorAll('.panel .lead');
  leads.forEach(p => {
    if (p.dataset.split === '1') return;
    const text = p.textContent.trim();
    const parts = text.replace(/\s+/g,' ').match(/[^.!?]+[.!?…]?/g);
    if (!parts) return;
    p.textContent = '';
    parts.forEach(seg => {
      const t = seg.trim(); if (!t) return;
      const span = document.createElement('span');
      span.className = 'line'; span.textContent = t; p.appendChild(span);
    });
    p.dataset.split = '1';
  });
}

/* ======= Scene 3: 3D Meshy Bird Animation ======= */
import * as THREE from 'https://esm.sh/three@0.160.0';
import { GLTFLoader } from 'https://esm.sh/three@0.160.0/examples/jsm/loaders/GLTFLoader.js';

// Grab Scene 3 elements and check OS reduced-motion preference
const birdCanvas = document.getElementById('birdCanvas');
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

// Initialize transparent WebGL renderer so scene3.mp4 shows underneath
const renderer = new THREE.WebGLRenderer({ canvas: birdCanvas, alpha: true, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap DPR at 2 for smooth performance
renderer.setSize(scene3.clientWidth, scene3.clientHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;

// Set up 3D scene and camera matching standard widescreen framing
const threeScene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, scene3.clientWidth / scene3.clientHeight, 0.1, 100);
camera.position.set(0, 0, 8);

// Cool, overcast rainy lighting to match the dark green/grey foliage in scene3.mp4
const hemiLight = new THREE.HemisphereLight(0xb8d0e8, 0x263322, 1.35);
threeScene.add(hemiLight);
const dirLight = new THREE.DirectionalLight(0xdceeff, 1.1);
dirLight.position.set(3, 5, 4);
threeScene.add(dirLight);

// Load the Meshy .glb model and prepare animation state
let bird = null, mixer = null;
const loader = new GLTFLoader();
loader.load('bird.glb', (gltf) => {
  bird = gltf.scene;
  bird.scale.set(1.35, 1.35, 1.35); // Adjust scale if your Meshy export is larger/smaller
  bird.position.set(3.2, 1.1, 0);    // Start in the open rainy clearing on the right
  threeScene.add(bird);

  // If the Meshy file includes a rigged flap animation, play it automatically
  if (gltf.animations && gltf.animations.length > 0) {
    mixer = new THREE.AnimationMixer(bird);
    mixer.clipAction(gltf.animations[0]).play();
  }
});

// Keep canvas sharp and aligned if the browser window resizes
window.addEventListener('resize', () => {
  if (!scene3) return;
  camera.aspect = scene3.clientWidth / scene3.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(scene3.clientWidth, scene3.clientHeight);
});

// Smooth easing helper for natural acceleration and deceleration
const easeInOutCubic = (t) => t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;

// Main render loop synced directly to video3.currentTime
let lastFrameTime = performance.now();
function animateBird(now) {
  requestAnimationFrame(animateBird);
  const delta = (now - lastFrameTime) / 1000;
  lastFrameTime = now;

  // Constraint check: only animate when Scene 3 is visible and not globally paused
  const scene3Visible = scene3.classList.contains('active') && isInView(scene3, 0.25);
  if (!bird || globallyPaused || !scene3Visible) return;

  // Constraint check: if Reduced Motion is on, park the bird safely under the branch and render once
  if (prefersReducedMotion) {
    bird.position.set(-5.8, -0.35, -0.4); // Changed from 2.35 to -4.8 to move the bird further left and under the branch
    bird.rotation.set(0.05, 0.5, 0);
    renderer.render(threeScene, camera);
    return;
  }

  // Sync timeline to the 10-second video clock (0.0s to 10.0s)
  const t = video3.currentTime || 0;

  if (t < 4.0) {
    // PHASE 1 (0s - 4s): Flying & gliding in the open rain on the right side
    if (mixer) mixer.update(delta);
    const p = t / 4.0;
    bird.position.x = 3.2 - p * 1.6;                       // Drift gradually toward center-right
    bird.position.y = 0.8 + Math.sin(t * 3.2) * 0.28;      // Natural vertical wingbeat bobbing
    bird.position.z = Math.cos(t * 1.5) * 0.3;             // Subtle depth sway
    bird.rotation.y = -Math.PI * 0.45;                     // Facing left toward the tree branches
    bird.rotation.z = Math.sin(t * 3.2) * 0.14;            // Gentle body roll with each flap
    bird.rotation.x = 0.08;
    bird.scale.setScalar(1.35);
  } else if (t < 5.6) {
    // PHASE 2 (4.0s - 5.6s): Thunder strikes at 4s! Bird darts quickly into the left branch cover
    if (mixer) mixer.update(delta * 1.8);                  // Faster, startled wingbeats
    const dart = easeInOutCubic((t - 4.0) / 1.6);
    bird.position.x = THREE.MathUtils.lerp(1.6, -5.8, dart); // Dart into the dense left foliage
    bird.position.y = THREE.MathUtils.lerp(0.8, -0.35, dart) + Math.sin(dart * Math.PI) * 0.35; // Arc slightly upward before dipping under leaves
    bird.position.z = THREE.MathUtils.lerp(0, -0.45, dart);   // Tuck slightly deeper into the canopy
    bird.rotation.z = Math.sin(dart * Math.PI) * -0.35;       // Bank sharply into the turn
    bird.rotation.y = THREE.MathUtils.lerp(-Math.PI * 0.45, 0.55, dart); // Turn outward to watch the storm
    bird.scale.setScalar(THREE.MathUtils.lerp(1.35, 1.15, dart)); // Slightly smaller as it recedes under the branch
  } else {
    // PHASE 3 (5.6s - 10s): Sheltered & perched under the branch, breathing gently while rain falls
    const idle = t - 5.6;
    bird.position.x = -5.8;
    bird.position.y = -0.35 + Math.sin(idle * 2.2) * 0.025; // Subtle chest breathing/branch sway
    bird.position.z = -0.45;
    bird.rotation.x = 0.04;
    bird.rotation.z = Math.sin(idle * 1.4) * 0.03;          // Gentle branch wind sway
    // Nervous head/body glances watching the rain
    bird.rotation.y = 0.55 + Math.sin(idle * 1.1) * 0.18;
    bird.scale.setScalar(1.15);
  }

  renderer.render(threeScene, camera);
}
requestAnimationFrame(animateBird);


/* ===== Scene Background Music ===== */

// Create 8 background music tracks, one for each scene.
const musicTracks = Array.from({ length: 8 }, (_, i) => {

  // Load the music file for each scene (amb1.mp3, amb2.mp3, etc.).
  const audio = new Audio(`amb${i + 1}.mp3`);

  // Background music repeats while its scene is active.
  audio.loop = true;

  // Start muted until the user turns sound on.
  audio.volume = 0;
  audio.muted = true;

  return audio;
});

// Remember which scene's music is currently playing.
let currentMusicScene = -1;

// Set the duration of the music fade transition.
const musicFadeDuration = 1200;


/* ===== Scene Narration ===== */

// Create 8 narration files, one for each scene.
const narrations = Array.from({ length: 8 }, (_, i) => {

  // Load the narration file (narr1.mp3, narr2.mp3, etc.).
  const audio = new Audio(`narr${i + 1}.mp3`);

  // Narration should only play once, not loop.
  audio.loop = false;

  return audio;
});

// Remember which scene's narration is currently selected.
let currentNarrationScene = -1;

// Keep track of scenes whose narration has already played.
const playedNarrations = new Set();


/* ===== Music Fade Function ===== */

// Gradually increase or decrease the music volume.
function fadeMusic(audio, targetVolume) {

  // Clear any previous fade to prevent overlapping transitions.
  clearInterval(audio.fadeTimer);

  const startVolume = audio.volume;
  const steps = 24;
  const change = (targetVolume - startVolume) / steps;
  let step = 0;

  // Change the volume gradually.
  audio.fadeTimer = setInterval(() => {

    step++;

    audio.volume = Math.max(0, Math.min(1,
      startVolume + change * step
    ));

    // Stop the fade when the target volume is reached.
    if (step >= steps) {

      clearInterval(audio.fadeTimer);
      audio.volume = targetVolume;

      // Stop and reset music after fading out.
      if (targetVolume === 0) {
        audio.pause();
        audio.currentTime = 0;
      }
    }

  }, musicFadeDuration / steps);
}


/* ===== Stop Previous Scene Audio ===== */

// Stop the previous narration when a new scene becomes active.
function stopPreviousNarration() {

  narrations.forEach(audio => {
    audio.pause();
    audio.currentTime = 0;
  });

}


/* ===== Play Scene Narration ===== */

// Play the narration belonging to the active scene.
function playSceneNarration(index) {

  // Do not play if sound is muted or everything is paused.
  if (muted || globallyPaused) return;

  // Do not repeat narration that has already played.
  if (playedNarrations.has(index)) return;

  const audio = narrations[index];

  // Remember that this scene's narration has started.
  playedNarrations.add(index);

  // Start the narration file.
  audio.play().catch(error => {
    // Allow the narration to be attempted again if playback fails.
    playedNarrations.delete(index);
    console.warn("Narration could not play:", error);
  });

}


/* ===== Switch Music Between Scenes ===== */

// Change the background music when a new scene becomes active.
function changeSceneMusic(index) {

  // Do not restart music if the scene has not changed.
  if (index === currentMusicScene) return;

  const oldIndex = currentMusicScene;
  currentMusicScene = index;

  // Fade out the previous scene's music.
  if (oldIndex !== -1) {
    fadeMusic(musicTracks[oldIndex], 0);
  }

  // Select the new scene's music.
  const newAudio = musicTracks[index];

  // Only play music when sound is on and Pause All is inactive.
  if (!muted && !globallyPaused) {

    newAudio.muted = false;
    newAudio.volume = 0;

    // Start the new music and gradually fade it in.
    newAudio.play().then(() => {
      fadeMusic(newAudio, 0.10);
    }).catch(error => {
      console.warn("Background music could not play:", error);
    });

  }

}


/* ===== Detect the Visible Scene ===== */

// Store the visibility of all eight scenes.
const audioRatios = new Array(8).fill(0);

// Observe which scene is currently most visible.
const audioObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const index = scenes.indexOf(entry.target);

    if (index !== -1) {
      audioRatios[index] = entry.intersectionRatio;
    }

  });

  // Find the scene taking up the largest visible area.
  let bestIndex = -1;
  let bestRatio = 0.3;

  audioRatios.forEach((ratio, index) => {

    if (ratio > bestRatio) {
      bestRatio = ratio;
      bestIndex = index;
    }

  });

  // Only switch audio when a valid scene is visible.
  if (bestIndex !== -1 && bestIndex !== currentMusicScene) {

    // Stop the previous scene's narration.
    stopPreviousNarration();

    // Remember the new narration scene.
    currentNarrationScene = bestIndex;

    // Change the background music.
    changeSceneMusic(bestIndex);

    // Play the new scene's narration if sound is on.
    playSceneNarration(bestIndex);

  }

}, { threshold: [0, 0.3, 0.6, 1] });

// Observe all eight scenes.
scenes.forEach(scene => {
  audioObserver.observe(scene);
});


/* ===== Connect Audio to the Mute Button ===== */

// Make Sound On and Muted control both music and narration.
muteBtn.addEventListener('click', () => {

  // Apply the current mute setting to all background music.
  musicTracks.forEach(audio => {
    audio.muted = muted;
  });

  // Apply the current mute setting to all narration.
  narrations.forEach(audio => {
    audio.muted = muted;
  });

  // When sound is turned on, start the current scene's audio.
  if (!muted && !globallyPaused) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Play the current scene's narration if it has not played yet.
    if (currentNarrationScene !== -1) {
      playSceneNarration(currentNarrationScene);
    }

  }

});


/* ===== Connect Audio to the Pause All Button ===== */

// Make Pause All control both background music and narration.
pauseAllBtn.addEventListener('click', () => {

  // Pause all audio when Pause All is pressed.
  if (globallyPaused) {

    musicTracks.forEach(audio => audio.pause());
    narrations.forEach(audio => audio.pause());

  } else if (!muted) {

    // Resume the current scene's background music.
    if (currentMusicScene !== -1) {

      const music = musicTracks[currentMusicScene];

      music.play().then(() => {
        fadeMusic(music, 0.35);
      }).catch(() => {});

    }

    // Resume the current narration from where it stopped.
    if (currentNarrationScene !== -1) {

      const narration = narrations[currentNarrationScene];

      if (!playedNarrations.has(currentNarrationScene)) {
        playSceneNarration(currentNarrationScene);
      } else {
        narration.play().catch(() => {});
      }

    }

  }

});


/* ===== Seasonal Color Transition Effect ===== */

// Select all 8 story scenes.
const seasonalScenes = document.querySelectorAll('.scene');

// Watch the scenes as the viewer scrolls.
const seasonalObserver = new IntersectionObserver((entries) => {

  entries.forEach(entry => {

    // Check if the scene is visible on screen.
    if (entry.isIntersecting) {

      // Add the active class to the visible scene.
      entry.target.classList.add('season-active');

    } else {

      // Remove the class when the scene is no longer visible.
      entry.target.classList.remove('season-active');

    }

  });

}, {
  threshold: 0.5
});

// Apply the observer to every scene.
seasonalScenes.forEach(scene => {
  seasonalObserver.observe(scene);
});


/* ===== Scroll Effect 2: Sentence Reveal ===== */

// Make sure the story text is separated into individual sentences.
splitLeadSentences();

// Select all 8 story scenes.
const revealScenes = document.querySelectorAll('.scene');

// Store the timers so they can be stopped when leaving a scene.
const revealTimers = new Map();

// Check whether the visitor prefers reduced motion.
const reduceSentenceMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches;


// ===== Reveal Sentences One at a Time =====

function revealSceneSentences(scene) {

  // Find all the sentences inside the current scene.
  const sentences = scene.querySelectorAll('.lead .line');

  // Stop if there are no sentences.
  if (!sentences.length) return;

  // If reduced motion is enabled, show everything immediately.
  if (reduceSentenceMotion) {
    sentences.forEach(line => {
      line.classList.add('line-visible');
    });
    return;
  }

  // Make sure all sentences start hidden.
  sentences.forEach(line => {
    line.classList.remove('line-visible');
  });

  // Reveal each sentence after the previous one.
  const timers = sentences.forEach((line, index) => {

    const timer = setTimeout(() => {

      // Make this sentence visible.
      line.classList.add('line-visible');

    }, index * 2500); // Wait 2.5 seconds between sentences.

    // Save the timer so it can be cancelled later.
    if (!revealTimers.has(scene)) {
      revealTimers.set(scene, []);
    }

    revealTimers.get(scene).push(timer);

  });
}



// ===== Reset Sentences When Leaving a Scene =====

function resetSceneSentences(scene) {

  // Stop any sentences that have not appeared yet.
  const timers = revealTimers.get(scene) || [];

  timers.forEach(timer => clearTimeout(timer));

  // Remove the saved timers.
  revealTimers.delete(scene);

  // Hide all sentences so the effect can play again.
  const sentences = scene.querySelectorAll('.lead .line');

  sentences.forEach(line => {
    line.classList.remove('line-visible');
  });
}


// ===== Detect When a Scene Enters the Screen =====

// Watch how much of each scene is visible.
const sentenceObserver = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    const scene = entry.target;

    // Start the sentence reveal when the scene is mostly visible.
    if (entry.isIntersecting && entry.intersectionRatio >= 0.55) {

      // Reveal the sentences in order.
      revealSceneSentences(scene);

    } else {

      // Reset the effect when leaving the scene.
      resetSceneSentences(scene);

    }

  });

}, {
  threshold: [0, 0.55, 1]
});


// ===== Apply the Effect to All 8 Scenes =====

// Make every scene use the sentence reveal effect.
revealScenes.forEach(scene => {
  sentenceObserver.observe(scene);
});


/* ===== Scroll Effect 3: Bird Journey ===== */

// Create the bird.
const journeyBird = document.createElement('div');
journeyBird.id = 'scrollBird';
journeyBird.textContent = '🕊️';

document.body.appendChild(journeyBird);

// Update the bird's position while scrolling.
function updateJourneyBird() {

  // Get total scrollable page height.
  const totalHeight =
    document.documentElement.scrollHeight - window.innerHeight;

  // Get scroll progress from 0 to 1.
  const progress = totalHeight > 0
    ? window.scrollY / totalHeight
    : 0;

  // Calculate the bird's horizontal position.
  const maxDistance =
    window.innerWidth - journeyBird.offsetWidth - 40;

  const x = 20 + Math.max(0, Math.min(1, progress)) * maxDistance;

  // Apply horizontal movement using translateX.
  journeyBird.style.left = '0px';
  journeyBird.style.transform = `translateX(${x}px)`;

  // Gentle vertical flying movement.
  const y = Math.sin(progress * Math.PI * 16) * 10;
  journeyBird.style.top = `calc(18% + ${y}px)`;

}

// Update during scrolling.
window.addEventListener('scroll', updateJourneyBird, {
  passive: true
});

// Update when resizing.
window.addEventListener('resize', updateJourneyBird);

// Initial position.
updateJourneyBird();

/* ===== Scroll Effect 4: Chapter Title Underline ===== */

// Select all story panels.
const underlinePanels = document.querySelectorAll('.scene .panel');

// Watch when each chapter enters the screen.
const underlineObserver = new IntersectionObserver((entries) => {

  entries.forEach(entry => {

    // Check if the chapter is visible.
    if (entry.isIntersecting) {

      // Draw the underline.
      entry.target.classList.add('title-underline');

    } else {

      // Reset the underline when leaving the scene.
      entry.target.classList.remove('title-underline');

    }

  });

}, {
  threshold: 0.5
});

// Apply the effect to all eight chapters.
underlinePanels.forEach(panel => {
  underlineObserver.observe(panel);
});


/* ===== Story Title: Letter-by-Letter Animation ===== */

window.addEventListener('load', () => {

  const storyTitle = document.querySelector(
    '#scene-1 .story-title'
  );

  if (!storyTitle) return;

  const titleText = 'The Seasons Within';

  storyTitle.innerHTML = '';

  [...titleText].forEach((letter, index) => {

    const span = document.createElement('span');

    if (letter === ' ') {
      span.className = 'title-space';
      span.innerHTML = '&nbsp;';
    } else {
      span.className = 'title-letter';
      span.textContent = letter;
      span.style.setProperty('--letter-index', index);
    }

    storyTitle.appendChild(span);

  });

});

</script>
</body>
</html>

Goal:I want the website comfortable for viewers who prefer reduced motion. When reduced motion is enabled, videos should not autoplay, posters should show, and large movements such as sliding and zooming should stop.

Constraints:
Use prefers-reduced-motion
Posters show
The viewer can start the videos
Let viewers start videos using the Pause All / Resume button
Stop large sliding, zooming and rising animations

Output: Give me the CSS and JavaScript code, with comments explaining each section and clear instructions on where to paste it.

Check: Videos do not start automatically. Poster images are visible.Nothing large slides, rises or zooms. Viewers can start videos using the controls.

What I got: A new set of code that help reduced the motion, let the viewer choose to start video, and showed scene1,2,3 and so on posters.

What I changed: I had to go back and add scene3.jpg since it was missing in my folder. I found this error when using dev tools to see if my website is accessible.

AI Videos prompt from free images:

scene1: Animate this image cherry blossom branches to move gently like its catching a light breeze. Remove the bird in the image. The video should be 8-seconds long and the frame should be still.

scene2: Animate the images flames to move gently naturally. Make the video 8-seconds long and keep the frame in place.

scene3: Animate this image to be 10-seconds long, make the branches shake lightly and the environment rainy.

scene4: Animate the image to make the leaves fall from the trees gently. Make sure the video is 8 seconds long and the frame stays in place.

scene5: Animate this image so that the flame to moves with the reflection softly. make sure the video is 8 seconds long and the frame is still.

scene6: Animate this image scenery with a light snow drizzle, and make the frame move side to side, pointing to each side, like you're choosing which path to take. Make it 10 seconds long without audio.

scene7: Animate this image to be snowy and a bit windy, the branches are moving from the wind, make it 8 seconds long and keep the video in the frame still.

scene8: Animate this image to add a gentle wind to the flowers and trees, very gentle. Make sure it's 8 seconds long, and keep the frame still.

Meshy Model Prompt:
A highly realistic European robin (Erithacus rubecula) captured in a natural landing pose, with both wings fully extended and slightly raised, its small legs stretched forward and feet open as if preparing to land. The bird has a distinctive warm orange-red breast and face, soft brown wings and back, a pale grey-white belly, a small pointed black beak, and glossy dark eyes. Its wings feature individually detailed, layered feathers with realistic texture and structure. Anatomically accurate bird proportions, natural feather arrangement, detailed feet and claws, realistic tail feathers. Photorealistic 3D model, lifelike anatomy, highly detailed textures, full body visible, isolated subject, neutral presentation, no environment, no scenery, no branch, no background, no additional objects

Used sources were Chatgpt, Google gemini and Meta AI to help create my structred HTML, CSS, JavaScript, Videos, and meshy prompt.