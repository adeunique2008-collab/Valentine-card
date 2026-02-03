// Simple interactions + confetti
const yesBtn = document.getElementById('yesBtn');
const noBtn = document.getElementById('noBtn');
const overlay = document.getElementById('overlay');
const overlayTitle = document.getElementById('overlayTitle');
const overlayMsg = document.getElementById('overlayMsg');
const tryAgain = document.getElementById('tryAgain');
const closeBtn = document.getElementById('close');
const confettiRoot = document.getElementById('confetti');
const heart = document.querySelector('.heart');

function showOverlay(title, msg){
  overlayTitle.textContent = title;
  overlayMsg.textContent = msg;
  overlay.classList.remove('hidden');
  // focus the first button inside overlay for accessibility
  tryAgain.focus();
}

function hideOverlay(){ overlay.classList.add('hidden'); clearConfetti(); resetHeart(); }

function rand(min, max){ return Math.random()*(max-min)+min; }

// Confetti generator
let confettiPieces = [];
function makeConfetti(amount = 50){
  clearConfetti();
  const colors = ['#ff3b6b','#ffd166','#7ee7c6','#6ec5ff','#b695ff'];
  const w = window.innerWidth;
  const h = window.innerHeight;

  for(let i=0;i<amount;i++){
    const el = document.createElement('div');
    el.className = 'piece';
    el.style.background = colors[Math.floor(Math.random()*colors.length)];
    el.style.left = `${rand(0,w)}px`;
    el.style.top = `${-rand(0,200)}px`;
    el.style.width = `${Math.floor(rand(6,14))}px`;
    el.style.height = `${Math.floor(rand(8,18))}px`;
    el.style.transform = `rotate(${rand(0,360)}deg)`;
    el.style.opacity = `${rand(0.8,1)}`;
    confettiRoot.appendChild(el);
    confettiPieces.push(el);

    // animate using requestAnimationFrame
    const duration =
