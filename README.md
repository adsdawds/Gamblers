<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MN Casino</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --gold:#C9A84C;--gold-light:#E8C96A;--dark:#0D0D0D;--dark2:#161616;
  --dark3:#1E1E1E;--dark4:#2A2A2A;--text:#F0EAD6;--text2:#A09880;
  --red:#C0392B;--red-light:#E74C3C;--green:#1D6A45;--green-light:#27AE60;
  --blue-light:#2980B9;--radius:10px;
}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--dark);color:var(--text);font-family:'IBM Plex Mono',monospace;min-height:100vh}
.app{max-width:680px;margin:0 auto;padding-bottom:40px}
.header{display:flex;align-items:center;justify-content:space-between;padding:14px 20px;border-bottom:1px solid #2A2A2A;background:var(--dark2);position:sticky;top:0;z-index:10}
.logo{font-family:'Bebas Neue',cursive;font-size:26px;letter-spacing:3px;color:var(--gold)}
.balance-box{background:var(--dark3);border:1px solid var(--gold);border-radius:var(--radius);padding:5px 14px;display:flex;align-items:center;gap:6px}
.bal-label{font-size:11px;color:var(--text2)}
.bal-val{font-size:15px;font-weight:500;color:var(--gold)}
.nav{display:flex;gap:4px;padding:10px 14px;background:var(--dark2);border-bottom:1px solid #2A2A2A;overflow-x:auto}
.nav-btn{padding:7px 15px;border-radius:6px;border:1px solid #2A2A2A;background:transparent;color:var(--text2);cursor:pointer;font-size:12px;font-family:'IBM Plex Mono',monospace;white-space:nowrap;transition:all 0.15s}
.nav-btn:hover{border-color:var(--gold);color:var(--gold)}
.nav-btn.active{background:var(--gold);color:var(--dark);border-color:var(--gold);font-weight:500}
.screen{display:none;padding:20px 16px}
.screen.active{display:block}
.section-title{font-family:'Bebas Neue',cursive;font-size:22px;color:var(--gold);letter-spacing:2px;margin-bottom:16px}
.home-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-bottom:20px}
.game-card{background:var(--dark2);border:1px solid #2A2A2A;border-radius:var(--radius);padding:20px 16px;cursor:pointer;text-align:center;transition:all 0.15s}
.game-card:hover{border-color:var(--gold);transform:translateY(-2px)}
.game-icon{font-size:34px;margin-bottom:8px}
.game-name{font-family:'Bebas Neue',cursive;font-size:20px;color:var(--gold);letter-spacing:1px;margin-bottom:4px}
.game-desc{font-size:11px;color:var(--text2)}
.btn{padding:10px 22px;border-radius:var(--radius);border:1px solid var(--gold);background:transparent;color:var(--gold);cursor:pointer;font-size:13px;font-family:'IBM Plex Mono',monospace;font-weight:500;transition:all 0.15s}
.btn:hover{background:var(--gold);color:var(--dark)}
.btn:active{transform:scale(0.97)}
.btn:disabled{opacity:0.3;cursor:not-allowed;transform:none}
.btn.solid{background:var(--gold);color:var(--dark)}
.btn.solid:hover{background:var(--gold-light)}
.btn.danger{border-color:var(--red-light);color:var(--red-light)}
.btn.danger:hover{background:var(--red-light);color:#fff}
.btn.success{border-color:var(--green-light);color:var(--green-light)}
.btn.success:hover{background:var(--green-light);color:#fff}
.chips-row{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px;align-items:center}
.chip{padding:6px 14px;border-radius:20px;border:1px solid #3A3A3A;background:var(--dark3);color:var(--text2);cursor:pointer;font-size:12px;font-family:'IBM Plex Mono',monospace;transition:all 0.15s}
.chip:hover{border-color:var(--gold);color:var(--gold)}
.chip.sel{background:var(--gold);color:var(--dark);border-color:var(--gold);font-weight:500}
.info-row{font-size:12px;color:var(--text2);margin-bottom:6px}
.divider{border:none;border-top:1px solid #2A2A2A;margin:16px 0}
.cards-row{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0;min-height:88px;align-items:center}
.playing-card{width:56px;height:80px;border-radius:8px;border:1px solid #3A3A3A;background:var(--dark3);display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:14px;font-weight:500;gap:2px}
.playing-card.red{color:#E74C3C}
.playing-card.black{color:#F0EAD6}
.playing-card.back{background:var(--dark4);color:var(--text2);font-size:24px}
.msg-box{padding:10px 16px;border-radius:var(--radius);font-size:13px;font-weight:500;margin-top:12px;display:inline-block}
.msg-box.win{background:#0D2E1A;border:1px solid var(--green-light);color:var(--green-light)}
.msg-box.lose{background:#2E0D0D;border:1px solid var(--red-light);color:var(--red-light)}
.msg-box.info{background:#0D1E2E;border:1px solid var(--blue-light);color:var(--blue-light)}
/* ROULETTE */
.r-options{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:14px}
.r-opt{padding:10px 8px;border-radius:var(--radius);border:1px solid #3A3A3A;cursor:pointer;font-size:12px;text-align:center;font-family:'IBM Plex Mono',monospace;transition:all 0.15s}
.r-opt:hover{opacity:0.85}
.r-opt.sel{outline:2px solid var(--gold)}
.r-red-opt{background:#2E0D0D;color:#E74C3C;border-color:#E74C3C}
.r-black-opt{background:#1A1A1A;color:var(--text);border-color:#555}
.r-green-opt{background:#0D2E1A;color:var(--green-light);border-color:var(--green-light)}
.r-blue-opt{background:#0D1E2E;color:var(--blue-light);border-color:var(--blue-light)}
.r-num-display{font-family:'Bebas Neue',cursive;font-size:80px;text-align:center;color:var(--gold);letter-spacing:4px;min-height:100px;display:flex;align-items:center;justify-content:center}
.r-num-display.red-num{color:#E74C3C}
.r-num-display.green-num{color:var(--green-light)}
/* SLOT */
.slot-machine{background:var(--dark2);border:1px solid var(--gold);border-radius:16px;padding:20px;text-align:center;margin-bottom:16px}
.reels{display:flex;gap:12px;justify-content:center;margin:14px 0}
.reel{width:76px;height:86px;background:var(--dark);border:1px solid #3A3A3A;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:40px;transition:all 0.1s}
.reel.spinning{animation:reelAnim 0.12s steps(1) infinite}
@keyframes reelAnim{0%{transform:translateY(-3px);opacity:0.6}50%{transform:translateY(3px);opacity:1}100%{transform:translateY(-3px);opacity:0.6}}
.payline{font-size:11px;color:var(--text2);margin-bottom:6px}
/* POKER */
.poker-hand{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
.hold-btn{padding:4px 10px;border-radius:6px;border:1px solid #3A3A3A;background:transparent;color:var(--text2);cursor:pointer;font-size:11px;font-family:'IBM Plex Mono',monospace;transition:all 0.15s;display:block;margin-top:6px;width:56px}
.hold-btn.held{background:var(--gold);color:var(--dark);border-color:var(--gold);font-weight:500}
.card-wrap{display:flex;flex-direction:column;align-items:center;gap:4px}
.hand-rank{font-family:'Bebas Neue',cursive;font-size:20px;color:var(--gold);letter-spacing:1px;margin:8px 0 4px}
.note{font-size:11px;color:var(--text2);margin-top:4px;line-height:1.6}
</style>
</head>
<body>
<div class="app">
  <div class="header">
    <div class="logo">♠ MN Casino</div>
    <div class="balance-box">
      <span class="bal-label">Үлдэгдэл:</span>
      <span class="bal-val" id="gbal">5000</span>
      <span class="bal-label">₮</span>
    </div>
  </div>
  <div class="nav">
    <button class="nav-btn active" onclick="showScreen('home')">🏠 Нүүр</button>
    <button class="nav-btn" onclick="showScreen('roulette')">🎡 Рулетка</button>
    <button class="nav-btn" onclick="showScreen('blackjack')">🃏 Blackjack</button>
    <button class="nav-btn" onclick="showScreen('slot')">🎰 Slot</button>
    <button class="nav-btn" onclick="showScreen('poker')">♠ Poker</button>
  </div>

  <!-- HOME -->
  <div id="screen-home" class="screen active">
    <div class="section-title">Тоглоом сонгох</div>
    <div class="home-grid">
      <div class="game-card" onclick="showScreen('roulette')">
        <div class="game-icon">🎡</div>
        <div class="game-name">Рулетка</div>
        <div class="game-desc">Улаан, хар эсвэл тоо таа</div>
      </div>
      <div class="game-card" onclick="showScreen('blackjack')">
        <div class="game-icon">🃏</div>
        <div class="game-name">Blackjack</div>
        <div class="game-desc">21-д хүрсэн хэн хожно</div>
      </div>
      <div class="game-card" onclick="showScreen('slot')">
        <div class="game-icon">🎰</div>
        <div class="game-name">Slot</div>
        <div class="game-desc">3 тэмдэг тааруул</div>
      </div>
      <div class="game-card" onclick="showScreen('poker')">
        <div class="game-icon">♠️</div>
        <div class="game-name">Video Poker</div>
        <div class="game-desc">5 картын poker</div>
      </div>
    </div>
    <div class="divider"></div>
    <div class="info-row">Нийт үлдэгдэл: <span id="home-bal" style="color:var(--gold)">5000</span> ₮</div>
    <div class="info-row" style="margin-top:8px">Энэ бол зугаа цэнгэлийн зорилготой тоглоом. Бодит мөнгө ашиглахгүй.</div>
    <div style="margin-top:16px">
      <button class="btn" onclick="resetBalance()">Дахин эхлэх (5000₮)</button>
    </div>
  </div>

  <!-- ROULETTE -->
  <div id="screen-roulette" class="screen">
    <div class="section-title">🎡 Рулетка</div>
    <div class="info-row">Бетийн хэмжээ:</div>
    <div class="chips-row">
      <button class="chip" onclick="setRBet(50,this)">50₮</button>
      <button class="chip" onclick="setRBet(100,this)">100₮</button>
      <button class="chip" onclick="setRBet(200,this)">200₮</button>
      <button class="chip" onclick="setRBet(500,this)">500₮</button>
      <span class="info-row" style="margin:0">Бет: <span id="r-bet-show" style="color:var(--gold)">100</span>₮</span>
    </div>
    <div class="info-row">Таах хэлбэр:</div>
    <div class="r-options">
      <button class="r-opt r-red-opt" id="rb-red" onclick="selectROpt('red',this)">Улаан<br><small>2x</small></button>
      <button class="r-opt r-black-opt" id="rb-black" onclick="selectROpt('black',this)">Хар<br><small>2x</small></button>
      <button class="r-opt r-green-opt" id="rb-green" onclick="selectROpt('green',this)">Ногоон 0<br><small>14x</small></button>
      <button class="r-opt r-blue-opt" id="rb-odd" onclick="selectROpt('odd',this)">Сондгой<br><small>2x</small></button>
      <button class="r-opt r-blue-opt" id="rb-even" onclick="selectROpt('even',this)">Тэгш<br><small>2x</small></button>
      <button class="r-opt r-blue-opt" id="rb-low" onclick="selectROpt('low',this)">1–18<br><small>2x</small></button>
    </div>
    <div style="display:flex;gap:12px;align-items:center;flex-wrap:wrap;margin-bottom:12px">
      <button class="btn solid" id="r-spin-btn" onclick="spinRoulette()">Эргүүл</button>
    </div>
    <div class="r-num-display" id="r-num-display">—</div>
    <div id="r-msg"></div>
  </div>

  <!-- BLACKJACK -->
  <div id="screen-blackjack" class="screen">
    <div class="section-title">🃏 Blackjack</div>
    <div class="chips-row">
      <button class="chip" onclick="setBJBet(50,this)">50₮</button>
      <button class="chip" onclick="setBJBet(100,this)">100₮</button>
      <button class="chip" onclick="setBJBet(200,this)">200₮</button>
      <button class="chip" onclick="setBJBet(500,this)">500₮</button>
      <span class="info-row" style="margin:0">Бет: <span id="bj-bet-show" style="color:var(--gold)">100</span>₮</span>
    </div>
    <div class="info-row">Дилер (<span id="dealer-score">0</span> оноо):</div>
    <div class="cards-row" id="dealer-cards"></div>
    <div class="info-row">Та (<span id="player-score">0</span> оноо):</div>
    <div class="cards-row" id="player-cards"></div>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:8px">
      <button class="btn solid" id="bj-deal-btn" onclick="bjDeal()">Тарах</button>
      <button class="btn success" id="bj-hit-btn" onclick="bjHit()" disabled>Нэмэх</button>
      <button class="btn danger" id="bj-stand-btn" onclick="bjStand()" disabled>Зогсох</button>
    </div>
    <div id="bj-msg"></div>
  </div>

  <!-- SLOT -->
  <div id="screen-slot" class="screen">
    <div class="section-title">🎰 Slot Machine</div>
    <div class="chips-row">
      <button class="chip" onclick="setSlotBet(50,this)">50₮</button>
      <button class="chip" onclick="setSlotBet(100,this)">100₮</button>
      <button class="chip" onclick="setSlotBet(200,this)">200₮</button>
      <button class="chip" onclick="setSlotBet(500,this)">500₮</button>
      <span class="info-row" style="margin:0">Бет: <span id="slot-bet-show" style="color:var(--gold)">100</span>₮</span>
    </div>
    <div class="slot-machine">
      <div class="payline">— Ялах шугам —</div>
      <div class="reels">
        <div class="reel" id="reel0">🍒</div>
        <div class="reel" id="reel1">🍋</div>
        <div class="reel" id="reel2">🍊</div>
      </div>
      <button class="btn solid" id="slot-btn" onclick="spinSlot()">Эргүүл</button>
    </div>
    <div id="slot-msg"></div>
    <div class="divider"></div>
    <div class="info-row">Ялалтын хүснэгт:</div>
    <div class="note">
      💎💎💎 = 20x бет<br>
      7️⃣7️⃣7️⃣ = 10x бет<br>
      🍒🍒🍒 = 5x бет<br>
      ⭐⭐⭐ = 4x бет<br>
      🍋🍋🍋 / 🍊🍊🍊 = 3x бет<br>
      Аль нэг 2 тааралдсан = 1.5x бет
    </div>
  </div>

  <!-- POKER -->
  <div id="screen-poker" class="screen">
    <div class="section-title">♠ Video Poker</div>
    <div class="chips-row">
      <button class="chip" onclick="setPokerBet(50,this)">50₮</button>
      <button class="chip" onclick="setPokerBet(100,this)">100₮</button>
      <button class="chip" onclick="setPokerBet(200,this)">200₮</button>
      <button class="chip" onclick="setPokerBet(500,this)">500₮</button>
      <span class="info-row" style="margin:0">Бет: <span id="poker-bet-show" style="color:var(--gold)">100</span>₮</span>
    </div>
    <div class="info-row">Картаа сонго (HOLD = хадгалах):</div>
    <div class="poker-hand" id="poker-hand"></div>
    <div class="hand-rank" id="poker-rank"></div>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:8px">
      <button class="btn solid" id="poker-deal-btn" onclick="pokerDeal()">Тарах</button>
      <button class="btn success" id="poker-draw-btn" onclick="pokerDraw()" disabled>Солих</button>
    </div>
    <div id="poker-msg"></div>
    <div class="divider"></div>
    <div class="info-row">Ялалтын хүснэгт:</div>
    <div class="note">
      Royal Flush = 800x | Straight Flush = 50x<br>
      4 of a Kind = 25x | Full House = 9x<br>
      Flush = 6x | Straight = 4x<br>
      3 of a Kind = 3x | Two Pair = 2x<br>
      Jacks or Better = 1x
    </div>
  </div>
</div>

<script>
// ========== GLOBAL ==========
let balance = 5000;
const SUITS = ['♠','♥','♦','♣'];
const RANKS = ['A','2','3','4','5','6','7','8','9','10','J','Q','K'];

function updateBalance(v){
  balance = v;
  document.getElementById('gbal').textContent = balance;
  document.getElementById('home-bal').textContent = balance;
}
function resetBalance(){ updateBalance(5000); }

function showScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('screen-'+id).classList.add('active');
  const btns = document.querySelectorAll('.nav-btn');
  const map = {home:0,roulette:1,blackjack:2,slot:3,poker:4};
  btns[map[id]].classList.add('active');
}

function makeCard(rank, suit){
  const isRed = suit==='♥'||suit==='♦';
  const d = document.createElement('div');
  d.className = 'playing-card '+(isRed?'red':'black');
  d.innerHTML = `<span class="rank">${rank}</span><span class="suit">${suit}</span>`;
  return d;
}
function makeBack(){
  const d = document.createElement('div');
  d.className='playing-card back';
  d.textContent='🂠';
  return d;
}
function newDeck(){
  let deck=[];
  SUITS.forEach(s=>RANKS.forEach(r=>deck.push({rank:r,suit:s})));
  for(let i=deck.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[deck[i],deck[j]]=[deck[j],deck[i]];}
  return deck;
}
function cardValue(rank){
  if(['J','Q','K'].includes(rank)) return 10;
  if(rank==='A') return 11;
  return parseInt(rank);
}

// ========== ROULETTE ==========
let rBet=100, rOpt=null, rOptEl=null;
const RED_NUMS=[1,3,5,7,9,12,14,16,18,19,21,23,25,27,30,32,34,36];

function setRBet(v,el){
  rBet=v;
  document.getElementById('r-bet-show').textContent=v;
  document.querySelectorAll('#screen-roulette .chip').forEach(c=>c.classList.remove('sel'));
  el.classList.add('sel');
}
function selectROpt(type,el){
  rOpt=type;
  if(rOptEl) rOptEl.classList.remove('sel');
  rOptEl=el; el.classList.add('sel');
}
function rouletteMult(num,type){
  if(type==='red') return RED_NUMS.includes(num)?2:0;
  if(type==='black') return (num!==0&&!RED_NUMS.includes(num))?2:0;
  if(type==='green') return num===0?14:0;
  if(type==='odd') return (num!==0&&num%2===1)?2:0;
  if(type==='even') return (num!==0&&num%2===0)?2:0;
  if(type==='low') return (num>=1&&num<=18)?2:0;
  return 0;
}
function spinRoulette(){
  if(!rOpt){setMsg('r-msg','Эхлээд таах хэлбэр сонго!','info');return;}
  if(rBet>balance){setMsg('r-msg','Мөнгө хүрэлцэхгүй байна!','lose');return;}
  updateBalance(balance-rBet);
  const btn=document.getElementById('r-spin-btn');
  btn.disabled=true;
  const disp=document.getElementById('r-num-display');
  disp.className='r-num-display'; disp.textContent='';
  document.getElementById('r-msg').innerHTML='';
  let ticks=0; const total=20+Math.floor(Math.random()*15);
  const iv=setInterval(()=>{
    const n=Math.floor(Math.random()*37);
    disp.textContent=n; ticks++;
    if(ticks>=total){
      clearInterval(iv);
      const landed=Math.floor(Math.random()*37);
      disp.textContent=landed;
      if(landed===0) disp.className='r-num-display green-num';
      else if(RED_NUMS.includes(landed)) disp.className='r-num-display red-num';
      else disp.className='r-num-display';
      const mult=rouletteMult(landed,rOpt);
      if(mult>0){const w=rBet*mult;updateBalance(balance+w);setMsg('r-msg','Та хожлоо! +'+w+'₮','win');}
      else setMsg('r-msg','Та хагдлаа. -'+rBet+'₮','lose');
      btn.disabled=false;
    }
  },80);
}

// ========== BLACKJACK ==========
let bjBet=100, bjDeck=[], bjPlayer=[], bjDealer=[], bjPlaying=false;

function setBJBet(v,el){
  bjBet=v;
  document.getElementById('bj-bet-show').textContent=v;
  document.querySelectorAll('#screen-blackjack .chip').forEach(c=>c.classList.remove('sel'));
  el.classList.add('sel');
}
function handTotal(hand){
  let total=0,aces=0;
  hand.forEach(c=>{let v=cardValue(c.rank);if(c.rank==='A')aces++;total+=v;});
  while(total>21&&aces>0){total-=10;aces--;}
  return total;
}
function renderCards(id, hand, hideFirst=false){
  const el=document.getElementById(id); el.innerHTML='';
  hand.forEach((c,i)=>{
    if(i===0&&hideFirst) el.appendChild(makeBack());
    else el.appendChild(makeCard(c.rank,c.suit));
  });
}
function bjDeal(){
  if(bjBet>balance){setMsg('bj-msg','Мөнгө хүрэлцэхгүй!','lose');return;}
  updateBalance(balance-bjBet);
  bjDeck=newDeck(); bjPlayer=[]; bjDealer=[];
  bjPlayer.push(bjDeck.pop(),bjDeck.pop());
  bjDealer.push(bjDeck.pop(),bjDeck.pop());
  bjPlaying=true;
  renderCards('player-cards',bjPlayer);
  renderCards('dealer-cards',bjDealer,true);
  document.getElementById('player-score').textContent=handTotal(bjPlayer);
  document.getElementById('dealer-score').textContent='?';
  document.getElementById('bj-deal-btn').disabled=true;
  document.getElementById('bj-hit-btn').disabled=false;
  document.getElementById('bj-stand-btn').disabled=false;
  document.getElementById('bj-msg').innerHTML='';
  if(handTotal(bjPlayer)===21){bjStand();}
}
function bjHit(){
  bjPlayer.push(bjDeck.pop());
  renderCards('player-cards',bjPlayer);
  const t=handTotal(bjPlayer);
  document.getElementById('player-score').textContent=t;
  if(t>21){bjEnd('bust');}
}
function bjStand(){
  document.getElementById('bj-hit-btn').disabled=true;
  document.getElementById('bj-stand-btn').disabled=true;
  while(handTotal(bjDealer)<17) bjDealer.push(bjDeck.pop());
  renderCards('dealer-cards',bjDealer);
  const ds=handTotal(bjDealer), ps=handTotal(bjPlayer);
  document.getElementById('dealer-score').textContent=ds;
  if(ds>21||ps>ds) bjEnd('win');
  else if(ps===ds) bjEnd('push');
  else bjEnd('lose');
}
function bjEnd(result){
  bjPlaying=false;
  document.getElementById('bj-hit-btn').disabled=true;
  document.getElementById('bj-stand-btn').disabled=true;
  document.getElementById('bj-deal-btn').disabled=false;
  if(result==='win'){updateBalance(balance+bjBet*2);setMsg('bj-msg','Та хожлоо! +'+bjBet+'₮','win');}
  else if(result==='push'){updateBalance(balance+bjBet);setMsg('bj-msg','Тэнцлээ. Бет буцлаа.','info');}
  else if(result==='bust'){setMsg('bj-msg','Таслагдлаа! 21-ээс хэтрэв. -'+bjBet+'₮','lose');}
  else{setMsg('bj-msg','Дилер хожлоо. -'+bjBet+'₮','lose');}
}

// ========== SLOT ==========
let slotBet=100, slotSpinning=false;
const SYMBOLS=['🍒','🍋','🍊','⭐','7️⃣','💎'];
const WEIGHTS=[30,25,20,15,7,3];

function setSlotBet(v,el){
  slotBet=v;
  document.getElementById('slot-bet-show').textContent=v;
  document.querySelectorAll('#screen-slot .chip').forEach(c=>c.classList.remove('sel'));
  el.classList.add('sel');
}
function randSymbol(){
  const total=WEIGHTS.reduce((a,b)=>a+b,0);
  let r=Math.random()*total;
  for(let i=0;i<SYMBOLS.length;i++){r-=WEIGHTS[i];if(r<=0)return SYMBOLS[i];}
  return SYMBOLS[0];
}
function slotMult(s){
  const mp={'💎':20,'7️⃣':10,'🍒':5,'⭐':4,'🍋':3,'🍊':3};
  return mp[s]||1;
}
function spinSlot(){
  if(slotSpinning) return;
  if(slotBet>balance){setMsg('slot-msg','Мөнгө хүрэлцэхгүй!','lose');return;}
  updateBalance(balance-slotBet);
  slotSpinning=true;
  document.getElementById('slot-btn').disabled=true;
  document.getElementById('slot-msg').innerHTML='';
  [0,1,2].forEach(i=>document.getElementById('reel'+i).classList.add('spinning'));
  const results=[];
  const stops=[600,800,1000];
  stops.forEach((delay,i)=>{
    setTimeout(()=>{
      const sym=randSymbol();
      results.push(sym);
      document.getElementById('reel'+i).textContent=sym;
      document.getElementById('reel'+i).classList.remove('spinning');
      if(results.length===3){
        slotSpinning=false;
        document.getElementById('slot-btn').disabled=false;
        const [a,b,c]=results;
        let mult=0;
        if(a===b&&b===c){ mult=slotMult(a); }
        else if(a===b||b===c||a===c){ mult=1.5; }
        if(mult>0){
          const w=Math.round(slotBet*mult);
          updateBalance(balance+w);
          setMsg('slot-msg','Та хожлоо! +'+w+'₮ ('+mult+'x)','win');
        } else {
          setMsg('slot-msg','Азгүй! -'+slotBet+'₮','lose');
        }
      }
    },delay);
  });
}

// ========== POKER ==========
let pokerBet=100, pokerDeck=[], pokerHand=[], pokerHeld=[], pokerPhase='deal';

function setPokerBet(v,el){
  pokerBet=v;
  document.getElementById('poker-bet-show').textContent=v;
  document.querySelectorAll('#screen-poker .chip').forEach(c=>c.classList.remove('sel'));
  el.classList.add('sel');
}
function renderPokerHand(){
  const el=document.getElementById('poker-hand'); el.innerHTML='';
  pokerHand.forEach((c,i)=>{
    const wrap=document.createElement('div');
    wrap.className='card-wrap';
    const isRed=c.suit==='♥'||c.suit==='♦';
    const card=document.createElement('div');
    card.className='playing-card '+(isRed?'red':'black');
    card.innerHTML=`<span class="rank">${c.rank}</span><span class="suit">${c.suit}</span>`;
    const hbtn=document.createElement('button');
    hbtn.className='hold-btn'+(pokerHeld[i]?' held':'');
    hbtn.textContent=pokerHeld[i]?'HOLD':'hold';
    hbtn.onclick=(()=>{const idx=i;return()=>toggleHold(idx);})();
    hbtn.disabled=(pokerPhase==='deal');
    wrap.appendChild(card); wrap.appendChild(hbtn);
    el.appendChild(wrap);
  });
}
function toggleHold(i){
  if(pokerPhase!=='draw') return;
  pokerHeld[i]=!pokerHeld[i];
  renderPokerHand();
}
function pokerDeal(){
  if(pokerBet>balance){setMsg('poker-msg','Мөнгө хүрэлцэхгүй!','lose');return;}
  updateBalance(balance-pokerBet);
  pokerDeck=newDeck(); pokerHand=[]; pokerHeld=[false,false,false,false,false];
  for(let i=0;i<5;i++) pokerHand.push(pokerDeck.pop());
  pokerPhase='draw';
  renderPokerHand();
  document.getElementById('poker-rank').textContent='';
  document.getElementById('poker-msg').innerHTML='';
  document.getElementById('poker-deal-btn').disabled=true;
  document.getElementById('poker-draw-btn').disabled=false;
}
function pokerDraw(){
  for(let i=0;i<5;i++){ if(!pokerHeld[i]) pokerHand[i]=pokerDeck.pop(); }
  pokerPhase='deal';
  renderPokerHand();
  document.getElementById('poker-deal-btn').disabled=false;
  document.getElementById('poker-draw-btn').disabled=true;
  const {name,mult}=evaluateHand(pokerHand);
  document.getElementById('poker-rank').textContent=name;
  if(mult>0){
    const w=pokerBet*mult;
    updateBalance(balance+w);
    setMsg('poker-msg','Та хожлоо! +'+w+'₮ — '+name,'win');
  } else {
    setMsg('poker-msg','Хожил байхгүй. -'+pokerBet+'₮','lose');
  }
}
function evaluateHand(hand){
  const vals=hand.map(c=>RANKS.indexOf(c.rank));
  const suits=hand.map(c=>c.suit);
  const counts={};
  vals.forEach(v=>counts[v]=(counts[v]||0)+1);
  const freq=Object.values(counts).sort((a,b)=>b-a);
  const isFlush=suits.every(s=>s===suits[0]);
  const sortedVals=[...vals].sort((a,b)=>a-b);
  const isStr=sortedVals[4]-sortedVals[0]===4&&new Set(sortedVals).size===5;
  const isRoyal=isFlush&&isStr&&sortedVals[0]===8;
  if(isRoyal) return{name:'Royal Flush',mult:800};
  if(isFlush&&isStr) return{name:'Straight Flush',mult:50};
  if(freq[0]===4) return{name:'4 of a Kind',mult:25};
  if(freq[0]===3&&freq[1]===2) return{name:'Full House',mult:9};
  if(isFlush) return{name:'Flush',mult:6};
  if(isStr) return{name:'Straight',mult:4};
  if(freq[0]===3) return{name:'3 of a Kind',mult:3};
  if(freq[0]===2&&freq[1]===2) return{name:'Two Pair',mult:2};
  if(freq[0]===2){
    const pair=parseInt(Object.keys(counts).find(k=>counts[k]===2));
    if(pair>=9) return{name:'Jacks or Better',mult:1};
  }
  return{name:'Хожил байхгүй',mult:0};
}

// ========== UTILS ==========
function setMsg(id,text,type){
  const el=document.getElementById(id);
  el.innerHTML=`<div class="msg-box ${type}">${text}</div>`;
}
</script>
</body>
</html
