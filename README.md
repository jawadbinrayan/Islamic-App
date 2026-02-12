<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Islamic Super Utility App</title>
<style>
body { font-family:'Segoe UI',sans-serif; background:linear-gradient(to bottom,#f0f8ff,#d0e8ff); margin:0; padding:0;}
header {background:#1e90ff; color:white; text-align:center; padding:20px 0; font-size:26px; font-weight:bold;}
h2,h3{ text-align:center; color:#333; margin-bottom:15px;}
.container { max-width:480px; margin:20px auto; text-align:center;}
button.main-btn { display:block; width:100%; padding:15px; margin:10px 0; font-size:16px; font-weight:bold; border:none; border-radius:10px; cursor:pointer; color:white;}
#prayerBtn { background:#1e90ff; }
#ramadanBtn { background:#20b2aa; }
#zakatBtn { background:#32cd32; }
#gamesBtn { background:#ff8c00; }

input, textarea { padding:10px; margin:5px 0; width:90%; border-radius:5px; border:1px solid #ccc;}
textarea { height:150px; resize:none;}
.section { background:#ffffff; padding:20px; margin-top:20px; border-radius:12px; box-shadow:0px 6px 15px rgba(0,0,0,0.1);}
button.show-btn { background:#28a745; color:white; padding:10px 15px; border-radius:8px; border:none; font-weight:bold; cursor:pointer; margin-top:10px;}
.quiz-btn {display:block;width:80%;margin:5px auto;padding:10px;border-radius:8px;border:none;font-weight:bold;background:#28a745;color:white;}
.memory-board{ display:grid; grid-template-columns:repeat(4,60px); gap:10px; justify-content:center; margin-top:15px;}
.memory-card{width:60px; height:60px; background:#20b2aa; border-radius:8px; display:flex; align-items:center; justify-content:center; font-size:24px; color:white; cursor:pointer;}
.puzzle-board{display:grid; grid-template-columns:repeat(3,80px); gap:5px; justify-content:center; margin-top:15px;}
.puzzle-tile{width:80px;height:80px;background:#ff8c00;border-radius:5px;display:flex;align-items:center;justify-content:center;font-size:22px;color:white;cursor:pointer;font-weight:bold;}
</style>
</head>
<body>

<header>🕌 Islamic Super Utility App</header>

<div class="container">
<button id="prayerBtn" class="main-btn">🕋 5 Waqt Prayer Time</button>
<button id="ramadanBtn" class="main-btn">🌙 Iftar & Sehri Time</button>
<button id="zakatBtn" class="main-btn">💰 Zakat Calculator</button>
<button id="gamesBtn" class="main-btn">🎮 Islamic Games</button>

<!-- Prayer Section -->
<div id="prayerSection" class="section" style="display:none;">
<h3>5 Waqt Prayer Time</h3>
<input type="text" id="prayerCountry" placeholder="Enter Country">
<input type="text" id="prayerCity" placeholder="Enter District/City">
<button class="show-btn" onclick="getPrayerTimes()">Show Time</button>
<textarea id="prayerOutput" readonly></textarea>
</div>

<!-- Ramadan Section -->
<div id="ramadanSection" class="section" style="display:none;">
<h3>Iftar & Sehri Time</h3>
<input type="text" id="ramadanCountry" placeholder="Enter Country">
<input type="text" id="ramadanCity" placeholder="Enter District/City">
<button class="show-btn" onclick="getRamadanTimes()">Show Time</button>
<textarea id="ramadanOutput" readonly></textarea>
</div>

<!-- Zakat Section -->
<div id="zakatSection" class="section" style="display:none;">
<h3>Zakat Calculator</h3>
<input type="number" id="goldWeight" placeholder="Gold Weight (Vori)">
<input type="number" id="silverWeight" placeholder="Silver Weight (Vori)">
<input type="number" id="cashAmount" placeholder="Cash Amount (Tk)">
<button class="show-btn" onclick="calculateZakat()">Calculate Zakat</button>
<textarea id="zakatOutput" readonly></textarea>
</div>

<!-- Games Section -->
<div id="gamesSection" class="section" style="display:none;">
<h3>Islamic Games</h3>
<button class="show-btn" onclick="showQuiz()">📝 Islamic Quiz</button>
<button class="show-btn" onclick="showMemoryGame()">🧩 Memory Game</button>
<button class="show-btn" onclick="showPuzzleGame()">🕹️ Puzzle Game</button>

<div id="quizSection" style="display:none;">
<textarea id="quizOutput" readonly></textarea>
<div id="quizButtons"></div>
<button class="show-btn" onclick="startQuiz()">Start Quiz</button>
</div>

<div id="memorySection" style="display:none;">
<div class="memory-board" id="memoryBoard"></div>
</div>

<div id="puzzleSection" style="display:none;">
<div class="puzzle-board" id="puzzleBoard"></div>
</div>
</div>

</div>

<script>
// ================= Navigation =================
const sections = ["prayerSection","ramadanSection","zakatSection","gamesSection"];
function hideAll(){ sections.forEach(s=>document.getElementById(s).style.display="none"); }

document.getElementById("prayerBtn").onclick=()=>{hideAll();document.getElementById("prayerSection").style.display="block";}
document.getElementById("ramadanBtn").onclick=()=>{hideAll();document.getElementById("ramadanSection").style.display="block";}
document.getElementById("zakatBtn").onclick=()=>{hideAll();document.getElementById("zakatSection").style.display="block";}
document.getElementById("gamesBtn").onclick=()=>{hideAll();document.getElementById("gamesSection").style.display="block";}

// ================= Prayer =================
let prayerTimesObj={}, triggered=new Set();
const beepSound = new Audio("https://www.soundjay.com/buttons/beep-07.mp3");
function convertTo12Hour(time24){ let[h,m]=time24.split(":").map(Number); let ampm=h>=12?'PM':'AM'; h=h%12;if(h===0)h=12; return `${h}:${m.toString().padStart(2,'0')} ${ampm}`; }

function getPrayerTimes(){
    const country=document.getElementById("prayerCountry").value;
    const city=document.getElementById("prayerCity").value;
    fetch(`https://api.aladhan.com/v1/timingsByCity?city=${city}&country=${country}&method=1`)
    .then(r=>r.json()).then(data=>{
        const t=data.data.timings;
        prayerTimesObj={"Fajr":[t.Fajr,t.Dhuhr],"Dhuhr":[t.Dhuhr,t.Asr],"Asr":[t.Asr,t.Maghrib],"Maghrib":[t.Maghrib,t.Isha],"Isha":[t.Isha,"23:59"]};
        let out=""; for(let p in prayerTimesObj) out+=`${p}: ${convertTo12Hour(prayerTimesObj[p][0])} - ${convertTo12Hour(prayerTimesObj[p][1])}\n`;
        document.getElementById("prayerOutput").value=out;
    }).catch(()=>alert("Invalid Country/District"));
}

function checkAlarms(){
    const now=new Date();
    const hhmm=now.getHours().toString().padStart(2,'0')+":"+now.getMinutes().toString().padStart(2,'0');
    for(let p in prayerTimesObj){
        const [start,end]=prayerTimesObj[p];
        if(hhmm>=start && hhmm<=end && !triggered.has(p)){
            alert(`Allahu Akbar! Time for ${p}`);
            beepSound.play();
            triggered.add(p);
        }
    }
}
setInterval(checkAlarms,60000);

// ================= Ramadan =================
function getRamadanTimes(){
    const country=document.getElementById("ramadanCountry").value;
    const city=document.getElementById("ramadanCity").value;
    fetch(`https://api.aladhan.com/v1/timingsByCity?city=${city}&country=${country}&method=2`)
    .then(r=>r.json()).then(data=>{
        const t=data.data.timings;
        let out=`Sehri: ${convertTo12Hour(t.Imsak)}\nIftar: ${convertTo12Hour(t.Maghrib)}`;
        document.getElementById("ramadanOutput").value=out;
    }).catch(()=>alert("Invalid Country/District"));
}

// ================= Zakat =================
function calculateZakat(){
    const gold=parseFloat(document.getElementById("goldWeight").value)||0;
    const silver=parseFloat(document.getElementById("silverWeight").value)||0;
    const cash=parseFloat(document.getElementById("cashAmount").value)||0;
    const total=gold*7000 + silver*100 + cash;
    const zakat=total*0.025;
    document.getElementById("zakatOutput").value=`Total Wealth: ${total.toFixed(2)} Tk\nZakat (2.5%): ${zakat.toFixed(2)} Tk`;
}

// ================= Games =================
function hideGameParts(){
    document.getElementById("quizSection").style.display="none";
    document.getElementById("memorySection").style.display="none";
    document.getElementById("puzzleSection").style.display="none";
}

// ================ Islamic Quiz =================
function showQuiz(){ hideGameParts(); document.getElementById("quizSection").style.display="block"; }

async function startQuiz(){
    const output=document.getElementById("quizOutput");
    const buttons=document.getElementById("quizButtons");
    buttons.innerHTML="";
    output.value="Loading Islamic Quiz...";
    const res=await fetch("https://opentdb.com/api.php?amount=5&category=17&type=multiple");
    const data=await res.json();
    let questions=data.results;
    let score=0,index=0;
    function loadQ(){
        if(index>=questions.length){
            output.value=`Finished!\nScore: ${score}/${questions.length}`;
            return;
        }
        output.value=questions[index].question;
        buttons.innerHTML="";
        [questions[index].correct_answer,...questions[index].incorrect_answers].sort(()=>0.5-Math.random()).forEach(ans=>{
            let b=document.createElement("button");
            b.className="quiz-btn";
            b.innerText=ans;
            b.onclick=()=>{ if(ans===questions[index].correct_answer) score++; index++; loadQ(); }
            buttons.appendChild(b);
        });
    }
    loadQ();
}

// ================ Memory Game =================
let memoryLevel=1;
const memorySets=[['🕌','📖','🌙','🤲'],['🕋','📿','☪️','🕌'],['📖','🕋','🌙','🕌'],['☪️','📿','🤲','🕋'],['🕌','🌙','📿','📖'],['🕋','📖','☪️','🤲'],['🌙','🕌','📿','🕋'],['📖','☪️','🕌','🤲'],['🕋','🌙','📖','📿'],['🤲','☪️','🕌','🌙']];
function showMemoryGame(){ hideGameParts(); memoryLevel=1; document.getElementById("memorySection").style.display="block"; startMemory(); }
function startMemory(){
    const board=document.getElementById("memoryBoard");
    board.innerHTML="";
    let icons=memorySets[memoryLevel-1];
    let cards=[...icons,...icons].sort(()=>0.5-Math.random());
    let flipped=[],matched=[];
    cards.forEach((c,i)=>{
        const div=document.createElement("div");
        div.className="memory-card";
        div.onclick=()=>{
            if(flipped.length<2 && !matched.includes(i)){
                div.innerText=c; flipped.push(i);
                if(flipped.length===2){
                    const [a,b]=flipped;
                    if(cards[a]===cards[b]){ matched.push(a,b); flipped=[]; if(matched.length===cards.length){ nextMemoryLevel(); } }
                    else setTimeout(()=>{ board.children[a].innerText=""; board.children[b].innerText=""; flipped=[]; },600);
                }
            }
        };
        board.appendChild(div);
    });
}
function nextMemoryLevel(){
    if(memoryLevel>=10){ alert("🎉 All Memory Levels Complete!"); return; }
    let btn=document.createElement("button");
    btn.className="show-btn"; btn.innerText="Next Level";
    btn.onclick=()=>{ memoryLevel++; btn.remove(); startMemory(); }
    document.getElementById("memorySection").appendChild(btn);
}

// ================= Puzzle Game =================
let puzzleLevel=1;
const arabicSets=[["ا","ب","ت","ث","ج","ح","خ","د",""],["ر","ز","س","ش","ص","ض","ط","ظ",""],["ع","غ","ف","ق","ك","ل","م","ن",""],["ه","و","ي","ا","ب","ت","ث","ج",""],["ح","خ","د","ر","ز","س","ش","ص",""],["ض","ط","ظ","ع","غ","ف","ق","ك",""],["ل","م","ن","ه","و","ي","ا","ب",""],["ت","ث","ج","ح","خ","د","ر","ز",""],["س","ش","ص","ض","ط","ظ","ع","غ",""],["ف","ق","ك","ل","م","ن","ه","و",""]];
function showPuzzleGame(){ hideGameParts(); puzzleLevel=1; document.getElementById("puzzleSection").style.display="block"; startPuzzle(); }
function startPuzzle(){
    const board=document.getElementById("puzzleBoard");
    board.innerHTML="";
    let tiles=[...arabicSets[puzzleLevel-1]].sort(()=>0.5-Math.random());
    tiles.forEach((t,i)=>{
        const div=document.createElement("div");
        div.className="puzzle-tile"; div.innerText=t;
        div.onclick=()=>{
            let empty=tiles.indexOf("");
            if([i-1,i+1,i-3,i+3].includes(empty)){ tiles[empty]=tiles[i]; tiles[i]=""; update(); }
        };
        board.appendChild(div);
    });
    function update(){
        tiles.forEach((v,i)=>board.children[i].innerText=v);
        if(tiles.join("")===arabicSets[puzzleLevel-1].join("")) nextPuzzleLevel();
    }
}
function nextPuzzleLevel(){
    if(puzzleLevel>=10){ alert("🎉 All Puzzle Levels Complete!"); return; }
    let btn=document.createElement("button");
    btn.className="show-btn"; btn.innerText="Next Level";
    btn.onclick=()=>{ puzzleLevel++; btn.remove(); startPuzzle(); }
    document.getElementById("puzzleSection").appendChild(btn);
}
</script>

</body>
</html>
