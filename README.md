# For-venu
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>For Venu ❤️</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html,body { height: 100%; }
    body{
      background:#000;
      color:#fff;
      font-family: 'Segoe UI', system-ui, -apple-system, "Helvetica Neue", Arial;
      display:flex;
      justify-content:center;
      align-items:center;
      overflow:hidden;
      height:100vh;
    }
    canvas{
      position:fixed;
      inset:0;
      z-index:-1;
      pointer-events:none; /* allow interaction with buttons/text */
      display:block;
    }
    #container{
      width:85%;
      max-width:900px;
      text-align:center;
      padding:2rem;
    }
    h1{ font-size:2.4rem; margin-bottom:1.25rem; }
    p{ font-size:1.125rem; line-height:1.7; color:#f3f3f3; }
    .fade{ animation:fade 600ms ease both; }
    @keyframes fade{
      from{ opacity:0; transform:translateY(18px); }
      to{ opacity:1; transform:translateY(0); }
    }
    #heart{ font-size:48px; display:inline-block; animation:beat 1s infinite; }
    @keyframes beat{
      0%,100%{ transform:scale(1); }
      50%{ transform:scale(1.18); }
    }

    /* Controls */
    .controls{
      margin-top:1.5rem;
      display:inline-flex;
      gap:.5rem;
    }
    button{
      background:rgba(255,255,255,0.06);
      color:#fff;
      border:1px solid rgba(255,255,255,0.08);
      padding:.5rem .75rem;
      border-radius:6px;
      cursor:pointer;
      font-size:0.95rem;
    }
    button:focus{ outline:2px solid rgba(255,255,255,0.12); outline-offset:3px; }
    .visually-hidden{ position:absolute !important; height:1px; width:1px; overflow:hidden; clip:rect(1px,1px,1px,1px); white-space:nowrap; }
    /* Reduced motion: remove non-essential animations */
    @media (prefers-reduced-motion: reduce){
      #heart{ animation: none; transform: none; }
      .fade{ animation: none; }
    }
  </style>
</head>
<body>
  <canvas id="stars" aria-hidden="true"></canvas>

  <main id="container" role="main" aria-live="polite">
    <!-- content injected by script -->
  </main>

  <div class="visually-hidden" id="debug"></div>

  <script>
  // Pages content (static). Note: innerHTML is used intentionally to support <br>, <b>, etc.
  const pages = [
    { title: "✨ This experience is made for exactly ONE person ✨", text: "And if you're reading this... yes, it's you." },
    { title: "Hey, Venu ❤️", text: "Yes, Venu.<br><br>I kept this nickname for you myself.<br>I don't know why exactly, but somehow it just felt right.<br>And now I can't imagine calling you anything else." },
    { title: "Do you remember?", text: "One random day... I typed just one word in your DM.<br><br><b>'Hi.'</b><br><br>I had absolutely no idea that this random message would lead me to meeting someone who would become my best friend." },
    { title: "Life is weird like that.", text: "Out of billions of people on Earth,<br>somehow we crossed paths.<br><br>And honestly?<br>I'm grateful we did." },
    { title: "What I admire the most", text: "Your maturity.<br><br>The way you think.<br>The way you understand people.<br>The way you handle things.<br><br>It's something I genuinely respect." },
    { title: "Something I want you to know", text: "I know sometimes you're afraid of losing people you care about.<br><br>So let me leave this here permanently..." },
    { title: "❤️", text: "I can't promise what life will look like years from now.<br><br>But as long as our friendship exists,<br><b>I will value it, protect it and never take it for granted.</b>" },
    { title: "That's why I made this.", text: "A tiny corner of the internet.<br><br>Made for one person.<br><br>Made for Venu." },
    { title: "Happy Birthday 🎂", text: "May this year bring you happiness,<br>success,<br>and countless reasons to smile.<br><br><div id='heart'>❤️</div>" },
    { title: "And one last thing...", text: "<h2>This website will exist for as long as our friendship does.</h2>" }
  ];

  // --- Page UI & Controls ---
  const container = document.getElementById('container');
  let current = 0;
  let autoAdvance = true;
  const AUTO_MS = 25000; // 25s
  let autoTimer = null;
  let paused = false;

  function renderControls(){
    const controls = document.createElement('div');
    controls.className = 'controls';
    const prevBtn = document.createElement('button');
    prevBtn.textContent = '◀ Prev';
    prevBtn.type = 'button';
    prevBtn.addEventListener('click', ()=>{ showPrevious(); });
    const pauseBtn = document.createElement('button');
    pauseBtn.textContent = paused ? '▶ Resume' : '⏸ Pause';
    pauseBtn.type = 'button';
    pauseBtn.id = 'pauseBtn';
    pauseBtn.addEventListener('click', ()=>{ togglePause(); });
    const nextBtn = document.createElement('button');
    nextBtn.textContent = 'Next ▶';
    nextBtn.type = 'button';
    nextBtn.addEventListener('click', ()=>{ showNext(); });

    controls.appendChild(prevBtn);
    controls.appendChild(pauseBtn);
    controls.appendChild(nextBtn);
    return controls;
  }

  function showPage(index = current){
    const page = pages[index];
    container.innerHTML = ''; // replace content
    const wrapper = document.createElement('div');
    wrapper.className = 'fade';
    const h = document.createElement('h1');
    h.textContent = page.title;
    const p = document.createElement('p');
    // Use innerHTML intentionally because the content contains <br> and <b>
    p.innerHTML = page.text;
    wrapper.appendChild(h);
    wrapper.appendChild(p);
    container.appendChild(wrapper);

    // append controls
    const ctrls = renderControls();
    container.appendChild(ctrls);

    // Update pause button label
    const pauseBtn = document.getElementById('pauseBtn');
    if(pauseBtn) pauseBtn.textContent = paused ? '▶ Resume' : '⏸ Pause';

    // If user has screen readers, ensure they are informed (aria-live set on container)
  }

  function showNext(){
    if(current < pages.length - 1) current++;
    showPage();
    resetAutoAdvance();
  }
  function showPrevious(){
    if(current > 0) current--;
    showPage();
    resetAutoAdvance();
  }
  function togglePause(){
    paused = !paused;
    updatePauseState();
  }
  function updatePauseState(){
    const pauseBtn = document.getElementById('pauseBtn');
    if(pauseBtn) pauseBtn.textContent = paused ? '▶ Resume' : '⏸ Pause';
    if(paused) stopAutoAdvance();
    else resetAutoAdvance();
    // pause canvas animation too (handled by visibility/paused flag)
  }
  function resetAutoAdvance(){
    stopAutoAdvance();
    if(!paused && autoAdvance && !prefersReducedMotion){
      autoTimer = setTimeout(()=>{
        if(current < pages.length - 1) { current++; showPage(); resetAutoAdvance(); }
      }, AUTO_MS);
    }
  }
  function stopAutoAdvance(){
    if(autoTimer){ clearTimeout(autoTimer); autoTimer = null; }
  }

  // keyboard navigation
  window.addEventListener('keydown', (e) => {
    if(e.key === 'ArrowRight'){ showNext(); }
    else if(e.key === 'ArrowLeft'){ showPrevious(); }
    else if(e.key === ' ' || e.key === 'Spacebar'){ e.preventDefault(); togglePause(); }
  });

  // initial render
  const prefersReducedMotion = matchMedia('(prefers-reduced-motion: reduce)').matches;
  showPage();
  if(!prefersReducedMotion) resetAutoAdvance();

  // --- Stars canvas (improved) ---
  const canvas = document.getElementById('stars');
  const ctx = canvas.getContext('2d', { alpha: true });

  let stars = [];
  let lastTime = 0;
  let animating = true;

  // star density: stars per 100k px^2
  function starCountForSize(w,h){
    const area = w * h;
    const density = 0.0009; // ~0.0009 stars per px^2 => ~200 for 500x450
    return Math.min(600, Math.max(60, Math.round(area * density)));
  }

  function createStars(count, w, h){
    const arr = [];
    for(let i=0;i<count;i++){
      arr.push({
        x: Math.random() * w,
        y: Math.random() * h,
        r: Math.random() * 1.6 + 0.2,
        speed: Math.random() * 40 + 10 // pixels per second
      });
    }
    return arr;
  }

  function resizeCanvas(){
    // handle DPR
    const dpr = window.devicePixelRatio || 1;
    const w = Math.max(1, window.innerWidth);
    const h = Math.max(1, window.innerHeight);

    // set CSS size
    canvas.style.width = w + 'px';
    canvas.style.height = h + 'px';

    // set backing store size
    canvas.width = Math.round(w * dpr);
    canvas.height = Math.round(h * dpr);

    // reset transform and scale for drawing in CSS pixels
    ctx.setTransform(1,0,0,1,0,0);
    ctx.scale(dpr, dpr);

    // recompute stars (keep proportion by mapping old positions if present)
    const count = starCountForSize(w, h);
    if(stars.length === 0) {
      stars = createStars(count, w, h);
    } else {
      // If star count changed, recreate for simplicity
      stars = createStars(count, w, h);
    }
  }

  function drawFrame(now){
    if(!lastTime) lastTime = now;
    const dt = Math.min(100, now - lastTime) / 1000; // seconds, cap to avoid large jumps
    lastTime = now;

    if(animating){
      ctx.clearRect(0,0,canvas.width,canvas.height);
      const w = window.innerWidth;
      const h = window.innerHeight;
      ctx.fillStyle = 'white';
      for(const s of stars){
        // draw
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI*2);
        ctx.fill();

        // update using seconds-based motion
        s.y += s.speed * dt;
        if(s.y > h + 2){
          s.y = -2;
          s.x = Math.random() * w;
        }
      }
    }

    if(!document.hidden && (!prefersReducedMotion && !paused)){
      requestAnimationFrame(drawFrame);
    } else {
      // if paused or hidden or prefers-reduced-motion, schedule a minimal tick only when needed
      // but keep lastTime reset so animation doesn't jump when resumed
      lastTime = 0;
    }
  }

  // Visibility handling: pause when tab hidden
  document.addEventListener('visibilitychange', () => {
    if(document.hidden){
      animating = false;
    } else {
      animating = !prefersReducedMotion && !paused;
      if(animating) { lastTime = 0; requestAnimationFrame(drawFrame); }
    }
  });

  // Start/resume animation when not reduced-motion and not paused
  function updateAnimationState(){
    animating = !document.hidden && !prefersReducedMotion && !paused;
    if(animating){ lastTime = 0; requestAnimationFrame(drawFrame); }
  }
  // Watch pause and reduced motion changes
  const mql = matchMedia('(prefers-reduced-motion: reduce)');
  mql.addEventListener?.('change', (e) => {
    // If user toggles in runtime
    if(e.matches) { stopAutoAdvance(); animating = false; }
    else { resetAutoAdvance(); updateAnimationState(); }
  });

  // Initial resize and start
  window.addEventListener('resize', () => { resizeCanvas(); });
  resizeCanvas();
  // Only animate if user does not prefer reduced motion
  if(!prefersReducedMotion) { animating = true; requestAnimationFrame(drawFrame); }

  // update animating when paused changes
  const originalTogglePause = togglePause;
  togglePause = function(){
    paused = !paused;
    updatePauseState();
    updateAnimationState();
  };

  // ensure controls reflect actual state initially
  updatePauseState();

  // Provide a small hint for keyboard users (optional)
  const debug = document.getElementById('debug');
  debug.textContent = 'Keyboard: ← → to navigate, Space to pause/resume';

  </script>
</body>
</html>
