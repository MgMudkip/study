# study
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>공부시간 기록장</title>
<style>
:root{--bg:#f3f6fb;--card:#fff;--ink:#1b2332;--sub:#66738a;--line:#e1e7f0;--accent:#2f7fd1;--on:#fff;color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1520;--card:#18202e;--ink:#edf1f8;--sub:#95a1b6;--line:#28324a;--accent:#5aa6f0;--on:#0b1220;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1520;--card:#18202e;--ink:#edf1f8;--sub:#95a1b6;--line:#28324a;--accent:#5aa6f0;--on:#0b1220;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Apple SD Gothic Neo","Noto Sans KR",system-ui,sans-serif;line-height:1.5;padding:env(safe-area-inset-top) 0 env(safe-area-inset-bottom)}
main{max-width:520px;margin:0 auto;padding:16px}
h1{font-size:20px;margin:4px 0 12px}
h2{font-size:15px;margin:0 0 10px}
section{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;margin-bottom:12px}
input,button{font:inherit;color:var(--ink)}
input{background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px;width:100%}
input[type=number]{text-align:center;font-size:20px;font-weight:700}
button:focus-visible,input:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.row{display:flex;gap:10px;align-items:center}
.row>*{flex:1}
.row span{flex:0 0 auto;color:var(--sub)}
#chips{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
.chip{font-size:15px;padding:8px 14px;border-radius:999px;border:2px solid var(--line);background:var(--card);cursor:pointer}
.chip.on{color:#fff}
#add{width:100%;font-size:17px;font-weight:700;padding:13px;border:0;border-radius:12px;background:var(--accent);color:var(--on);cursor:pointer}
#msg{min-height:20px;font-size:13px;color:var(--sub);margin-top:6px}
.big{font-size:26px;font-weight:700}
.top{display:flex;justify-content:space-between;align-items:baseline}
#goal{background:none;border:0;color:var(--accent);text-decoration:underline;cursor:pointer;padding:0;font-size:14px}
.bar{height:10px;border-radius:6px;background:var(--line);margin:10px 0;overflow:hidden}
#fill{display:block;height:100%;width:0;background:var(--accent);transition:width .3s}
.sub{display:flex;justify-content:space-between;font-size:14px;padding:3px 0}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:8px}
#week{display:flex;gap:6px}
.col{flex:1;text-align:center;font-size:12px;color:var(--sub);background:none;border:0;cursor:pointer;padding:0}
.col .h{height:84px;display:flex;align-items:flex-end;margin-bottom:4px}
.col .b{width:100%;background:var(--accent);opacity:.45;border-radius:5px 5px 0 0;min-height:2px}
.col.sel .b{opacity:1}
.col.sel{color:var(--ink);font-weight:700}
.col .t{height:16px}
.stat{display:flex;justify-content:space-between;font-size:14px;padding:3px 0}
ul{list-style:none;margin:0;padding:0}
li{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-top:1px solid var(--line);font-size:14px}
li:first-child{border-top:0}
li button{font-size:13px;color:var(--sub);background:none;border:0;cursor:pointer}
.empty{color:var(--sub);font-size:14px}
[hidden]{display:none!important}
.link{background:none;border:0;color:var(--sub);font-size:13px;text-decoration:underline;cursor:pointer;padding:10px 0 0}
.danger{color:#d9534f!important;font-weight:700}
#goalbox{margin:8px 0}
#goalbox button{flex:0 0 auto;padding:10px 14px;border:0;border-radius:10px;background:var(--accent);color:var(--on);cursor:pointer}
li span button{margin-left:10px}
</style>
</head>
<body>
<main>
<h1>공부시간 기록장</h1>

<section>
  <h2>시간 기록하기</h2>
  <input type="date" id="date" aria-label="날짜">
  <div id="chips"></div>
  <div class="row">
    <input type="number" id="h" inputmode="numeric" min="0" max="18" placeholder="0" aria-label="시간">
    <span>시간</span>
    <input type="number" id="m" inputmode="numeric" min="0" max="59" placeholder="0" aria-label="분">
    <span>분</span>
  </div>
  <div id="msg"></div>
  <button id="add">기록 추가</button>
</section>

<section>
  <div class="top"><span class="big" id="total">0시간 0분</span><span>목표 <button id="goal"></button></span></div>
  <div id="goalbox" class="row" hidden><input type="number" id="gh" step="0.5" min="0.5" max="18" aria-label="목표 시간"><span>시간</span><button id="gs">저장</button></div>
  <div class="bar"><i id="fill"></i></div>
  <div id="bysub"></div>
  <h2 style="margin-top:14px">기록</h2>
  <ul id="log"></ul>
  <button id="clearDay" class="link" hidden></button>
</section>

<section>
  <h2>최근 7일 (막대를 누르면 그날로 이동)</h2>
  <div id="week"></div>
</section>

<section>
  <h2>이번 주·이번 달</h2>
  <div id="stats"></div>
</section>
</main>

<script>
const SUBJ=[["수학","#2f7fd1"],["국어","#e0674f"],["영어","#2f9e74"],["통합과학","#8a63d2"],["통합사회","#c98a1b"],["기타","#6b7788"]];
const COLOR=Object.fromEntries(SUBJ);
const KEY="study-log-v1";
let S={entries:[],goal:480,cur:"수학"};
try{const r=localStorage.getItem(KEY);if(r)S=Object.assign(S,JSON.parse(r))}catch(e){}
function save(){try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}}
const $=id=>document.getElementById(id);
const pad=n=>String(n).padStart(2,"0");
const dk=d=>d.getFullYear()+"-"+pad(d.getMonth()+1)+"-"+pad(d.getDate());
const hm=m=>Math.floor(m/60)+"시간 "+(m%60)+"분";
const WD=["일","월","화","수","목","금","토"];
let pend=null,editId=null,clr=false;
const sumOn=k=>S.entries.filter(e=>e.date===k).reduce((a,e)=>a+e.min,0);
$("date").value=dk(new Date());

$("goal").onclick=()=>{const b=$("goalbox");b.hidden=!b.hidden;$("gh").value=S.goal/60};
$("gs").onclick=()=>{const n=parseFloat($("gh").value);if(n>0&&n<=18){S.goal=Math.round(n*60);save();$("goalbox").hidden=true;render(true)}};
$("add").onclick=()=>{
  const h=parseInt($("h").value||"0",10),m=parseInt($("m").value||"0",10),date=$("date").value;
  const min=h*60+m;
  if(!date){$("msg").textContent="날짜를 선택해 주세요.";return}
  if(!(min>0)||h<0||m<0||m>59||min>18*60){$("msg").textContent="시간 0~18, 분 0~59 범위로 입력해 주세요. 0분은 기록할 수 없어요.";return}
  if(editId){const x=S.entries.find(e=>e.id===editId);if(x){x.date=date;x.subject=S.cur;x.min=min}editId=null;$("add").textContent="기록 추가"}
  else S.entries.push({id:Date.now(),date,subject:S.cur,min});
  pend=null;clr=false;
  save();
  $("h").value="";$("m").value="";
  $("msg").textContent=S.cur+" "+hm(min)+"을 기록했어요.";
  render(true);
};
$("date").onchange=()=>{$("msg").textContent="";pend=null;clr=false;render(true)};

function render(keepMsg){
  if(!keepMsg)$("msg").textContent="";
  const date=$("date").value||dk(new Date());
  $("chips").innerHTML=SUBJ.map(([n,c])=>`<button class="chip${n===S.cur?" on":""}" style="${n===S.cur?`background:${c};border-color:${c}`:`border-color:${c}66`}" data-s="${n}">${n}</button>`).join("");
  document.querySelectorAll(".chip").forEach(b=>b.onclick=()=>{S.cur=b.dataset.s;save();render(true)});
  $("goal").textContent=(S.goal/60)+"시간";

  const D=S.entries.filter(e=>e.date===date);
  const total=D.reduce((a,e)=>a+e.min,0);
  $("total").textContent=hm(total);
  $("fill").style.width=Math.min(100,total/S.goal*100)+"%";
  const by={};D.forEach(e=>by[e.subject]=(by[e.subject]||0)+e.min);
  $("bysub").innerHTML=SUBJ.filter(([n])=>by[n]).map(([n,c])=>`<div class="sub"><span><i class="dot" style="background:${c}"></i>${n}</span><span>${hm(by[n])}</span></div>`).join("");
  $("log").innerHTML=D.length?D.slice().reverse().map(e=>pend===e.id
    ?`<li><span class="danger">정말 삭제할까요?</span><span><button class="danger" data-a="yes" data-id="${e.id}">삭제</button><button data-a="no">취소</button></span></li>`
    :`<li><span><i class="dot" style="background:${COLOR[e.subject]}"></i>${e.subject} ${hm(e.min)}</span><span><button data-a="edit" data-id="${e.id}">수정</button><button data-a="del" data-id="${e.id}">삭제</button></span></li>`).join(""):'<li class="empty">이 날 기록이 없어요.</li>';
  const c=$("clearDay");c.hidden=!D.length;
  c.textContent=clr?"정말 지울까요? 한 번 더 누르면 지워져요":"이 날 기록 모두 지우기";
  c.classList.toggle("danger",clr);

  const base=new Date(date+"T00:00:00"),days=[];
  for(let i=6;i>=0;i--){const d=new Date(base);d.setDate(d.getDate()-i);days.push(d)}
  const sums=days.map(d=>sumOn(dk(d)));
  const max=Math.max(S.goal,...sums);
  $("week").innerHTML=days.map((d,i)=>`<button class="col${dk(d)===date?" sel":""}" data-d="${dk(d)}"><div class="t">${sums[i]?Math.round(sums[i]/6)/10+"h":""}</div><div class="h"><div class="b" style="height:${sums[i]/max*100}%"></div></div>${d.getMonth()+1}/${d.getDate()} ${WD[d.getDay()]}</button>`).join("");
  document.querySelectorAll(".col").forEach(b=>b.onclick=()=>{$("date").value=b.dataset.d;pend=null;clr=false;render()});

  const dow=(base.getDay()+6)%7,mon=new Date(base);mon.setDate(mon.getDate()-dow);
  let wk=0,wd=0;
  for(let i=0;i<7;i++){const d=new Date(mon);d.setDate(d.getDate()+i);const s=sumOn(dk(d));wk+=s;if(s)wd++}
  const ym=date.slice(0,7),mo=S.entries.filter(e=>e.date.startsWith(ym)),mt=mo.reduce((a,e)=>a+e.min,0),md=new Set(mo.map(e=>e.date)).size;
  $("stats").innerHTML=`<div class="stat"><span>이번 주 합계</span><span>${hm(wk)}</span></div><div class="stat"><span>이번 주 공부한 날 평균</span><span>${wd?hm(Math.round(wk/wd)):"-"}</span></div><div class="stat"><span>이번 달 합계</span><span>${hm(mt)}</span></div><div class="stat"><span>이번 달 공부한 날 평균</span><span>${md?hm(Math.round(mt/md)):"-"}</span></div>`;
}
$("log").onclick=ev=>{
  const b=ev.target.closest("button");if(!b)return;
  const id=Number(b.dataset.id),a=b.dataset.a;
  if(a==="del"){pend=id}
  else if(a==="no"){pend=null}
  else if(a==="yes"){S.entries=S.entries.filter(e=>e.id!==id);pend=null;save()}
  else if(a==="edit"){
    const e=S.entries.find(x=>x.id===id);if(!e)return;
    S.cur=e.subject;$("date").value=e.date;$("h").value=Math.floor(e.min/60);$("m").value=e.min%60;
    editId=id;pend=null;$("add").textContent="수정 저장";
    $("msg").textContent="시간이나 과목을 바꾸고 수정 저장을 누르세요.";
    render(true);window.scrollTo(0,0);return;
  }
  render(true);
};
$("clearDay").onclick=()=>{
  if(!clr){clr=true;render(true);return}
  const d=$("date").value;S.entries=S.entries.filter(e=>e.date!==d);
  clr=false;pend=null;editId=null;$("add").textContent="기록 추가";save();render(true);
};
render();
</script>
</body>
</html>