# Regalo-Yenderi-
<!-- Guarda este archivo como index.html -->
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Feliz Cumple, Yenderi 💖</title>
<style>
  :root{
    --bg:#0f1221;
    --card:#0f1724;
    --accent:#ff6b9a;
    --text:#fff;
  }
  html,body{height:100%;margin:0;background:linear-gradient(180deg,#0b0f1a 0%, #081224 100%);font-family:Inter, system-ui, Arial, sans-serif;color:var(--text);}
  .wrap{min-height:100%;display:flex;align-items:center;justify-content:center;padding:30px;}
  .card{width:100%;max-width:760px;background:linear-gradient(135deg, rgba(255,255,255,0.03), rgba(0,0,0,0.08));border-radius:16px;padding:28px;box-shadow:0 10px 30px rgba(0,0,0,0.5);position:relative;overflow:hidden}
  h1{margin:0 0 6px;font-size:28px;letter-spacing:0.3px}
  p.lead{margin:0 0 18px;opacity:0.9}
  .center{display:flex;gap:12px;align-items:center;justify-content:center;margin-top:12px}
  button{background:var(--accent);color:#fff;border:none;padding:10px 16px;border-radius:10px;font-weight:600;cursor:pointer;box-shadow:0 6px 14px rgba(255,107,154,0.14)}
  .hide{display:none}
  .question{margin-top:18px}
  .options{display:flex;flex-direction:column;gap:8px;margin-top:10px}
  .opt{background:rgba(255,255,255,0.03);padding:10px;border-radius:10px;cursor:pointer;border:1px solid rgba(255,255,255,0.03)}
  .opt:hover{transform:translateY(-3px);transition:transform .15s}
  .score{font-size:18px;margin-top:12px}
  .final{text-align:center;padding:8px}
  .hearts{pointer-events:none;position:absolute;inset:0;overflow:hidden}
  .heart{
    position:absolute;
    width:28px;height:28px;
    transform:translate(-50%,-50%) scale(0.9);
    animation:floatUp linear forwards;
    opacity:0.95;
    filter:drop-shadow(0 6px 10px rgba(0,0,0,0.5));
  }
  @keyframes floatUp{
    0%{transform:translateY(110%) scale(0.7);opacity:0}
    10%{opacity:1}
    100%{transform:translateY(-30%) scale(1.2);opacity:0}
  }
  .big-heart{font-size:72px;margin:12px 0;display:inline-block;transform:scale(0.9);opacity:0;animation:pop .8s ease-out forwards}
  @keyframes pop{0%{transform:scale(.2);opacity:0}70%{transform:scale(1.08);opacity:1}100%{transform:scale(1);opacity:1}}
  .verse{font-size:14px;margin-top:8px;opacity:0.9}
  footer{margin-top:10px;font-size:13px;opacity:0.8;text-align:center}
  /* friendly mobile */
  @media (max-width:480px){.card{padding:18px} h1{font-size:22px}}
</style>
</head>
<body>
<div class="wrap">
  <div class="card" role="application" aria-labelledby="title">
    <div class="hearts" id="hearts"></div>

    <div id="startView">
      <h1 id="title">🎉 Sorpresa para <span style="color:var(--accent)">Yenderi</span> 🎉</h1>
      <p class="lead">Anderson preparó un pequeño juego para celebrarte. Abre, responde con el corazón y disfruta la sorpresa final ✨</p>
      <div class="center">
        <button id="startBtn">Empezar juego</button>
        <button id="playTuneBtn">Reproducir melodía ♪</button>
      </div>
      <p style="margin-top:12px;opacity:0.9;font-size:14px">Duración aproximada: 1 - 2 minutos. No necesitas instalar nada.</p>
    </div>

    <div id="quizView" class="hide">
      <h1 id="qTitle">Pregunta</h1>
      <div class="question" id="qText"></div>
      <div class="options" id="opts"></div>
      <div class="center">
        <button id="nextBtn" class="hide">Siguiente</button>
      </div>
      <div class="score" id="scoreText"></div>
    </div>

    <div id="finalView" class="hide">
      <div style="text-align:center">
        <div class="big-heart">💗</div>
        <h1>¡Feliz cumpleaños, mi amor 💖</h1>
        <p class="lead" id="finalMsg">Eres la niña de mi corazón, mi luz, mi alegría y mi razón de ser. Que Dios te bendiga siempre.</p>
        <p class="verse">📖 Salmos 37:4 — "Deléitate asimismo en Jehová, y él te concederá las peticiones de tu corazón."</p>
        <div style="margin-top:18px">
          <button id="replayBtn">Volver a jugar</button>
          <button id="shareHintBtn">Cómo enviar por WhatsApp</button>
        </div>
      </div>
    </div>

    <footer>Con todo mi amor — Anderson 💌</footer>
  </div>
</div>

<script>
/* ---------- Contenido del quiz (personalizable) ---------- */
const QUESTIONS = [
  {
    q: "¿Quién te cuida y te ama todos los días?",
    opts: ["Anderson", "Un amigo", "Un desconocido"],
    correct: 0
  },
  {
    q: "¿Qué desea Anderson para ti en este cumpleaños?",
    opts: ["Que comas pastel", "Que tengas un día lleno de amor y felicidad", "Que ganes la lotería"],
    correct: 1
  },
  {
    q: "¿Cuál es la razón por la que Anderson quiere pasar la vida contigo?",
    opts: ["Porque eres su compañera y paz", "Por la apariencia", "Porque es divertido"],
    correct: 0
  }
];
/* -------------------------------------------------------- */

const startBtn = document.getElementById('startBtn');
const playTuneBtn = document.getElementById('playTuneBtn');
const startView = document.getElementById('startView');
const quizView = document.getElementById('quizView');
const finalView = document.getElementById('finalView');
const qTitle = document.getElementById('qTitle');
const qText = document.getElementById('qText');
const opts = document.getElementById('opts');
const nextBtn = document.getElementById('nextBtn');
const scoreText = document.getElementById('scoreText');
const hearts = document.getElementById('hearts');
const replayBtn = document.getElementById('replayBtn');
const shareHintBtn = document.getElementById('shareHintBtn');

let idx=0,score=0,selected=null;

/* Start */
startBtn.addEventListener('click', ()=>{
  startView.classList.add('hide');
  quizView.classList.remove('hide');
  idx=0;score=0;
  renderQuestion();
  startTuneIfAllowed(); // autoplay if user started
});

playTuneBtn.addEventListener('click', ()=>startTune(true));

function renderQuestion(){
  qTitle.textContent = `Pregunta ${idx+1} / ${QUESTIONS.length}`;
  qText.textContent = QUESTIONS[idx].q;
  opts.innerHTML = '';
  QUESTIONS[idx].opts.forEach((o,i)=>{
    const d=document.createElement('div');
    d.className='opt';
    d.tabIndex=0;
    d.setAttribute('role','button');
    d.textContent = o;
    d.onclick = ()=>select(i,d);
    d.onkeydown = (e)=>{ if(e.key==='Enter') select(i,d); };
    opts.appendChild(d);
  });
  scoreText.textContent = `Puntos: ${score}`;
  nextBtn.classList.add('hide');
}

function select(i,el){
  // marcar visualmente
  Array.from(opts.children).forEach(c=>c.style.outline='none');
  el.style.outline = '2px solid rgba(255,107,154,0.25)';
  selected = i;
  nextBtn.classList.remove('hide');
}

/* Next */
nextBtn.addEventListener('click', ()=>{
  if(selected===null) return;
  // evaluar
  if(selected === QUESTIONS[idx].correct){
    score++;
    spawnHearts(6);
    playNoteSequenceGood();
  } else {
    playNoteSequenceBad();
  }
  idx++;
  selected=null;
  nextBtn.classList.add('hide');
  if(idx < QUESTIONS.length){
    setTimeout(renderQuestion, 700);
  } else {
    setTimeout(showFinal, 900);
  }
});

function showFinal(){
  quizView.classList.add('hide');
  finalView.classList.remove('hide');
  // animar corazón grande
  document.querySelector('.big-heart').style.animation = 'pop .9s ease-out forwards';
  spawnHearts(20);
  startTune(true); // asegurar melodía suene al final
}

/* replay */
replayBtn.addEventListener('click', ()=>{
  finalView.classList.add('hide');
  startView.classList.remove('hide');
});

/* share hint */
shareHintBtn.addEventListener('click', ()=>{
  alert("Sube este archivo a Netlify o GitHub Pages y copia el link. Luego envíalo por WhatsApp con un mensaje tipo: \"Abre este regalo, amor 💌\".");
});

/* Hearts */
function spawnHearts(count=8){
  for(let i=0;i<count;i++){
    const el = document.createElement('div');
    el.className='heart';
    el.style.left = Math.random()*100 + '%';
    el.style.top = (80 + Math.random()*20) + '%';
    el.style.fontSize = (12 + Math.random()*28) + 'px';
    el.style.opacity = 0;
    el.style.animationDuration = (3 + Math.random()*3) + 's';
    el.innerHTML = randomHeart();
    hearts.appendChild(el);
    // remove after animation
    setTimeout(()=>el.remove(), 7000);
  }
}
function randomHeart(){
  const set=['💗','💖','💕','💘','💞','💝'];
  return set[Math.floor(Math.random()*set.length)];
}

/* --- Melodía con WebAudio --- */
let audioCtx=null;
function ensureAudio(){
  if(!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
}
function startTune(userInitiated=false){
  ensureAudio();
  // small check on autoplay policies: resume if suspended
  if(audioCtx.state === 'suspended' && userInitiated) audioCtx.resume();
  playMelody();
}
/* called when user pressed start so tone allowed */
function startTuneIfAllowed(){ startTune(true); }

function playMelody(){
  ensureAudio();
  const now = audioCtx.currentTime;
  // simple pleasant arpeggio (C - G - A - F) in higher octave
  const notes = [261.63, 392.00, 440.00, 349.23, 523.25, 440.00, 392.00]; // freq
  let t = 0;
  notes.forEach((f,i)=>{
    playTone(f, 0.28, now + t);
    t += 0.28;
  });
  // gentle final chord
  setTimeout(()=>playChord([261.63, 329.63, 392.00], 0.9), (t+0.05)*1000);
}

function playTone(freq, duration=0.3, when=0){
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type='sine';
  o.frequency.value = freq;
  g.gain.value = 0;
  o.connect(g); g.connect(audioCtx.destination);
  o.start(when);
  // envelope
  g.gain.setValueAtTime(0, when);
  g.gain.linearRampToValueAtTime(0.12, when + 0.02);
  g.gain.linearRampToValueAtTime(0.04, when + duration - 0.05);
  g.gain.linearRampToValueAtTime(0, when + duration);
  o.stop(when + duration + 0.02);
}

function playChord(freqs, dur=0.8){
  const now = audioCtx.currentTime;
  freqs.forEach(f => playTone(f, dur, now));
}

/* feedback tones */
function playNoteSequenceGood(){
  ensureAudio();
  playTone(659.25, 0.12); // E5
  setTimeout(()=>playTone(783.99,0.15),120); // G5
  setTimeout(()=>playTone(987.77,0.22),260); // B5
}
function playNoteSequenceBad(){
  ensureAudio();
  playTone(220,0.28); // A3 low
}

/* Accessibility: allow keyboard start */
document.addEventListener('keydown',(e)=>{
  if(e.key===' ' && !quizView.classList.contains('hide')) {
    // space to go next if possible
    if(!nextBtn.classList.contains('hide')) nextBtn.click();
  }
});

/* Prevent accidental text selection during clicks */
document.addEventListener('mousedown', ()=>document.activeElement && document.activeElement.blur());

</script>
</body>
</html>

