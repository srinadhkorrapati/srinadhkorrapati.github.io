<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Srinadh Korrapati — Software Engineer</title>
<meta name="claude:search" content="Dark single-page developer portfolio for Srinadh Korrapati, a software engineer. Features an animated particle network background, gradient hero name, orbiting profile card, skill bars, project and internship cards, education and contact sections. Styled after a neon indigo, pink and cyan student portfolio template.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Syne:wght@700;800&display=swap">
<style>
:root{color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
--bg:#060616;--card:rgba(24,26,62,.55);--line:rgba(120,125,255,.18);--text:#e9eaff;--muted:#9a9fc9;--cyan:#06b6d4;--ind:#6366f1;--pink:#ec4899;--amber:#f59e0b;
--disp:"Syne","Arial Black",system-ui,sans-serif}
html{scroll-behavior:smooth;scroll-padding-top:calc(80px + env(safe-area-inset-top,0px))}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--text);font:17px/1.6 "DM Sans",system-ui,-apple-system,"Segoe UI",sans-serif;overflow-x:hidden}
a{color:inherit;text-decoration:none}
a:focus-visible,button:focus-visible{outline:2px solid var(--cyan);outline-offset:3px}
#net{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none}
main,nav,footer,.marquee{position:relative;z-index:2}
/* loader */
#loader{position:fixed;inset:0;background:var(--bg);z-index:100;display:flex;flex-direction:column;gap:16px;align-items:center;justify-content:center;transition:opacity .6s,visibility .6s}
#loader.done{opacity:0;visibility:hidden}
.av{display:grid;place-items:center;border-radius:50%;background:linear-gradient(135deg,#6d4cf0,#e0479e);font-family:var(--disp);font-weight:800;color:#fff;box-shadow:0 0 50px rgba(160,80,240,.45)}
#loader .av{width:96px;height:96px;font-size:1.9rem;animation:pulse 1.2s ease-in-out infinite alternate}
#loader p{margin:0;color:var(--muted);letter-spacing:4px;font-size:.8rem}
.lbar{width:170px;height:3px;border-radius:9px;background:var(--line);overflow:hidden}
.lbar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--ind),var(--pink));animation:load 1.6s ease forwards}
@keyframes load{to{width:100%}}@keyframes pulse{to{transform:scale(1.07)}}
/* nav */
nav{position:sticky;top:0;display:flex;justify-content:space-between;align-items:center;padding:20px 5vw;padding-top:calc(20px + env(safe-area-inset-top,0px));background:rgba(6,6,22,.82);backdrop-filter:blur(12px);border-bottom:1px solid var(--line);z-index:30}
.logo{font-family:var(--disp);font-weight:800;font-size:1.5rem;background:linear-gradient(90deg,#6366f1,#60a5fa 60%,#a78bfa);-webkit-background-clip:text;background-clip:text;color:transparent}
nav ul{display:flex;gap:42px;list-style:none;margin:0;padding:0;font-weight:500}
nav ul a{color:#cfd2f5}nav ul a:hover{color:#fff}
.wrap{max-width:1420px;margin:0 auto;padding:0 24px}
section{padding:110px 0}
.lab{display:flex;align-items:center;gap:12px;color:var(--cyan);font-size:.9rem;letter-spacing:3px;text-transform:uppercase;font-weight:500}
.lab::before{content:"";width:26px;height:2px;background:var(--cyan)}
h2{font-family:var(--disp);font-weight:800;font-size:clamp(2.2rem,5.4vw,4.2rem);line-height:1.1;margin:.4rem 0 2.2rem;color:#fff}
h2 em{font-style:normal;background:linear-gradient(90deg,#c7c9ff,#8b8cf6);-webkit-background-clip:text;background-clip:text;color:transparent}
/* hero */
#hero{min-height:calc(100vh - 80px);display:grid;grid-template-columns:1.15fr .85fr;gap:30px;align-items:center;padding:60px 0}
.pill{display:inline-flex;align-items:center;gap:10px;border:1px solid rgba(6,182,212,.35);background:rgba(6,182,212,.07);color:#22d3ee;padding:8px 20px;border-radius:99px;font-size:.95rem;margin-bottom:22px}
.pill i{width:11px;height:11px;border-radius:50%;background:var(--cyan);box-shadow:0 0 10px var(--cyan)}
h1{font-family:var(--disp);font-weight:800;font-size:clamp(3rem,8.4vw,7rem);line-height:1.02;margin:0 0 20px;background:linear-gradient(170deg,#e4e6ff 0%,#8e90f5 55%,#c056d6 100%);-webkit-background-clip:text;background-clip:text;color:transparent}
.role{font-size:1.7rem;color:#b9bde0;margin:0 0 34px}
.role b{font-weight:500;background:linear-gradient(90deg,#ec4899,#f472b6);-webkit-background-clip:text;background-clip:text;color:transparent}
.btns{display:flex;gap:16px;flex-wrap:wrap}
.btn{padding:18px 42px;border-radius:12px;font:inherit;font-weight:700;cursor:pointer;border:1px solid var(--line);background:rgba(255,255,255,.02);color:#fff;transition:transform .2s}
.btn.p{border:0;background:linear-gradient(120deg,#6247ea,#e0479e);box-shadow:0 10px 34px rgba(150,70,230,.35)}
.btn:hover{transform:translateY(-2px)}
.stage{position:relative;height:540px;display:grid;place-items:center}
.ring{position:absolute;border-radius:50%;border:1px dashed rgba(6,182,212,.35);animation:spin 40s linear infinite}
.r1{width:520px;height:520px}.r2{width:450px;height:450px;border-color:rgba(130,130,255,.25);animation-direction:reverse;animation-duration:55s}
.orb{position:absolute;width:520px;height:520px;animation:spin 18s linear infinite}
.orb i{position:absolute;top:50%;right:-18px;width:44px;height:44px;margin-top:-22px;border-radius:50%;border:2px solid rgba(130,130,255,.6);background:rgba(20,22,60,.7);display:grid;place-items:center}
.orb i::after{content:"";width:11px;height:11px;border-radius:50%;background:var(--cyan);box-shadow:0 0 12px var(--cyan)}
@keyframes spin{to{transform:rotate(360deg)}}
.pcard{position:relative;width:375px;max-width:100%;padding:42px 30px 34px;border-radius:30px;background:rgba(24,26,62,.7);border:1px solid var(--line);backdrop-filter:blur(8px);text-align:center;box-shadow:0 30px 70px rgba(0,0,0,.4)}
.pcard .av{width:108px;height:108px;font-size:1.9rem;margin:0 auto 24px}
.pcard h3{font-family:var(--disp);margin:0;font-size:1.35rem}
.pcard p{margin:6px 0 26px;color:#b9bde0;font-size:.98rem}
.st{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.st div{border:1px solid var(--line);background:rgba(40,44,100,.35);border-radius:12px;padding:12px 4px}
.st b{display:block;font-family:var(--disp);font-size:1.4rem;color:#22d3ee;line-height:1.3}
.st span{font-size:.85rem;color:#b9bde0}
/* marquee */
.marquee{overflow:hidden;border-block:1px solid var(--line);background:rgba(10,11,34,.6);padding:28px 0}
.marquee div{display:flex;gap:34px;align-items:center;width:max-content;animation:slide 32s linear infinite;font-size:1.35rem;color:#b9bde0;white-space:nowrap}
.marquee i{color:#818cf8;font-size:.7rem;font-style:normal}
@keyframes slide{to{transform:translateX(-50%)}}
/* skills */
.bars{display:grid;grid-template-columns:1fr 1fr;gap:26px 22px}
.row{display:flex;justify-content:space-between;color:#e1e3ff;margin-bottom:10px}.row span:last-child{color:var(--muted);font-size:.9rem}
.track{height:10px;border-radius:9px;background:rgba(255,255,255,.06);overflow:hidden}
.fill{height:100%;width:0;border-radius:9px;transition:width 1.3s cubic-bezier(.2,.8,.2,1)}
.g0{background:linear-gradient(90deg,#6366f1,#06b6d4)}.g1{background:linear-gradient(90deg,#06b6d4,#818cf8)}.g2{background:linear-gradient(90deg,#ec4899,#f59e0b)}.g3{background:linear-gradient(90deg,#f59e0b,#ec4899)}
.sub{color:var(--cyan);font-size:.85rem;letter-spacing:3px;text-transform:uppercase;margin:60px 0 16px;display:flex;align-items:center;gap:12px}.sub::before{content:"";width:26px;height:2px;background:var(--cyan)}
.cloud{display:flex;flex-wrap:wrap;gap:10px}
.chip{border:1px solid var(--line);background:rgba(40,44,100,.3);border-radius:99px;padding:7px 16px;font-size:.9rem;color:#c7caf0}
/* cards */
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:24px}
.card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:30px;display:flex;flex-direction:column;gap:12px;backdrop-filter:blur(6px)}
.card:hover{border-color:rgba(130,130,255,.5)}
.ico{width:58px;height:58px;border-radius:14px;display:grid;place-items:center;font-size:1.6rem;background:rgba(99,102,241,.15)}
.card h3{margin:0;font-family:var(--disp);font-size:1.25rem}
.card p{margin:0;color:var(--muted);font-size:.97rem}
.card ul{margin:0;padding-left:18px;color:var(--muted);font-size:.97rem;display:grid;gap:6px}
.date{color:#22d3ee;font-size:.88rem}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:auto;padding-top:8px}
.chips span{font-size:.8rem;padding:4px 12px;border-radius:99px;background:rgba(99,102,241,.14);color:#aeb2ff}
.tl{border-left:2px solid var(--line);padding-left:30px;width:100%}
.tl article{position:relative;padding-bottom:10px}
.tl article::before{content:"";position:absolute;left:-39px;top:8px;width:16px;height:16px;border-radius:50%;background:linear-gradient(135deg,#6247ea,#e0479e);box-shadow:0 0 14px rgba(224,71,158,.5)}
.tl h3{margin:2px 0;font-family:var(--disp);font-size:1.3rem}.tl p{margin:3px 0;color:var(--muted)}
.tl .gpa{display:inline-block;margin-top:8px;padding:4px 14px;border-radius:99px;background:rgba(245,158,11,.12);color:#fbbf24;font-size:.9rem}
/* contact */
#contact .wrap{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.cl{display:grid;gap:22px}
.crd{display:flex;gap:22px;align-items:center;padding:28px 32px;border-radius:20px;background:var(--card);border:1px solid var(--line)}
a.crd:hover{border-color:rgba(130,130,255,.5)}
.crd .ico{width:58px;height:58px;flex:none}
.crd small{display:block;color:var(--muted);letter-spacing:1.5px;text-transform:uppercase;font-size:.82rem}
.crd b{font-weight:500;font-size:1.15rem;word-break:break-word}
.stage2{position:relative;height:440px;display:grid;place-items:center}
.stage2 .av{width:124px;height:124px;font-size:2.1rem}
.stage2 .r1{width:420px;height:420px;border-style:solid;border-color:rgba(130,130,255,.14)}
.stage2 .orb{width:420px;height:420px}
footer{text-align:center;padding:40px 5vw;color:var(--muted);border-top:1px solid var(--line);background:rgba(6,6,22,.7)}
footer b{color:var(--pink)}
/* cursor */
#cur{position:fixed;left:0;top:0;width:46px;height:46px;margin:-23px 0 0 -23px;border-radius:50%;border:2px solid rgba(130,130,255,.6);background:rgba(20,22,60,.5);display:none;place-items:center;z-index:200;pointer-events:none}
#cur::after{content:"";width:11px;height:11px;border-radius:50%;background:var(--cyan);box-shadow:0 0 12px var(--cyan)}
@media (pointer:fine){#cur{display:grid}body,a,button{cursor:none}}
@media (max-width:900px){#hero,#contact .wrap{grid-template-columns:1fr}.stage{height:480px}.stage2{height:380px}.bars{grid-template-columns:1fr}nav ul{gap:16px;font-size:.88rem}.logo{display:none}.r1,.orb{width:400px;height:400px}.r2{width:350px;height:350px}.stage2 .r1,.stage2 .orb{width:340px;height:340px}}
@media (prefers-reduced-motion:reduce){*{animation-duration:.01s!important;animation-iteration-count:1!important}html{scroll-behavior:auto}}
</style>
</head>
<body>
<div id="loader"><div class="av">SK</div><p>LOADING PORTFOLIO</p><div class="lbar"><i></i></div></div>
<canvas id="net"></canvas><div id="cur"></div>

<nav>
  <a class="logo" href="#hero">Srinadh Korrapati</a>
  <ul>
    <li><a href="#skills">Skills</a></li><li><a href="#projects">Projects</a></li><li><a href="#internships">Experience</a></li><li><a href="#education">Education</a></li><li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<main>
<div class="wrap">
<section id="hero">
  <div>
    <span class="pill"><i></i>Available for Opportunities</span>
    <h1>Srinadh<br>Korrapati</h1>
    <p class="role">Software Engineer &amp; <b>Full-Stack Developer</b></p>
    <div class="btns"><a class="btn p" href="#projects">View Projects</a><a class="btn" href="#contact">Get In Touch</a></div>
  </div>
  <div class="stage">
    <div class="ring r1"></div><div class="ring r2"></div><div class="orb"><i></i></div>
    <div class="pcard">
      <div class="av">SK</div>
      <h3>Srinadh Korrapati</h3>
      <p>Software Engineer · B.Tech CSE</p>
      <div class="st"><div><b>3</b><span>Projects</span></div><div><b>8.0</b><span>CGPA</span></div><div><b>3</b><span>Certs</span></div></div>
    </div>
  </div>
</section>
</div>

<div class="marquee" aria-hidden="true"><div id="mq"></div></div>

<div class="wrap">
<section id="skills">
  <div class="lab">Technical Arsenal</div>
  <h2>Skills &amp; <em>Technologies</em></h2>
  <div class="bars" id="bars"></div>
  <div class="sub">Tech Stack Cloud</div>
  <div class="cloud" id="cloud"></div>
</section>

<section id="projects">
  <div class="lab">Portfolio</div>
  <h2>Featured <em>Projects</em></h2>
  <div class="grid">
    <div class="card"><div class="ico">🎟️</div><h3>Event Management System</h3><ul><li>Multi-role web app: organizers create events, customers search and book tickets, and admins approve events and monitor payments.</li><li>Role-based access, secure authentication, transaction-safe ticket booking, email confirmations and PDF ticket generation.</li><li>Designed the MySQL schema and wrote 16 automated tests.</li></ul><div class="chips"><span>Python</span><span>Django</span><span>MySQL</span><span>Bootstrap</span></div></div>
    <div class="card"><div class="ico">🅿️</div><h3>Vehicle Parking System</h3><ul><li>Web app to manage parking slots, vehicle entry and exit, and automatic fee calculation with receipts.</li><li>Admin and user dashboards with real-time slot availability, parking history and revenue statistics.</li><li>Secure authentication, input validation and a MySQL database using Django ORM.</li></ul><div class="chips"><span>Python</span><span>Django</span><span>MySQL</span><span>Bootstrap</span></div></div>
    <div class="card"><div class="ico">🛟</div><h3>Pilgrim Safety Platform</h3><ul><li>Web platform where pilgrims send SOS alerts with live location, and authorities monitor crowds and respond to incidents.</li><li>Crowd-density alerts, emergency contact notifications, lost-and-found reporting and an admin dashboard with incident tracking.</li><li>Secure role-based access and a MySQL database using Django ORM.</li></ul><div class="chips"><span>Python</span><span>Django</span><span>MySQL</span><span>JavaScript</span></div></div>
  </div>
</section>

<section id="internships">
  <div class="lab">Track Record</div>
  <h2>Virtual <em>Internships</em></h2>
  <div class="grid">
    <div class="card"><span class="date">Apr 2025 – Jun 2025</span><h3>Python Full Stack</h3><p>Virtual internship with AICTE EduSkills covering Python-based full-stack web development.</p><div class="chips"><span>Python</span><span>AICTE EduSkills</span></div></div>
    <div class="card"><span class="date">Jul 2024 – Sep 2024</span><h3>Android Developer</h3><p>Virtual internship with Google and AICTE EduSkills on Android app development and mobile UI.</p><div class="chips"><span>Android</span><span>Google</span></div></div>
    <div class="card"><span class="date">Apr 2024 – Jun 2024</span><h3>Cyber Security</h3><p>Virtual internship with Palo Alto Networks and AICTE EduSkills on network security fundamentals.</p><div class="chips"><span>Security</span><span>Palo Alto</span></div></div>
  </div>
</section>

<section id="education">
  <div class="lab">Academic Background</div>
  <h2><em>Education</em></h2>
  <div class="tl"><article><span class="date">2022 – 2026</span><h3>Bachelor of Technology — Computer Science &amp; Engineering</h3><p>QIS College of Engineering and Technology, Ongole</p><span class="gpa">⭐ CGPA: 8.00 / 10</span></article><article><span class="date">2020 – 2022</span><h3>MPC Intermediate</h3><p>Sri Saraswathi Jr College</p><span class="gpa">⭐ 828 / 1000 (82.8%)</span></article><article><span class="date">2019 – 2020</span><h3>SSC</h3><p>Sri Saraswathi High School</p><span class="gpa">⭐ 592 / 600 (98.7%)</span></article></div>
</section>
</div>

<section id="contact">
  <div class="wrap">
    <div>
      <div class="lab">Reach Out</div>
      <h2>Contact Me</h2>
      <div class="cl">
        <a class="crd" href="https://mail.google.com/mail/?view=cm&fs=1&to=srinadhkorrapati9@gmail.com&su=Hello%20Srinadh" target="_blank" rel="noopener"><div class="ico">📧</div><div><small>Email</small><b>srinadhkorrapati9@gmail.com</b></div></a>
        <a class="crd" href="tel:+918978267254"><div class="ico">📱</div><div><small>Phone</small><b>+91 8978267254</b></div></a>
        <a class="crd" href="https://linkedin.com/in/srinadh-korrapati-b72184291" target="_blank" rel="noopener"><div class="ico">💼</div><div><small>LinkedIn</small><b>srinadh-korrapati</b></div></a>
        <a class="crd" href="https://www.google.com/maps/search/?api=1&query=Hyderabad%2C%20Telangana%2C%20India" target="_blank" rel="noopener"><div class="ico">📍</div><div><small>Location</small><b>Hyderabad</b></div></a>
        <div class="crd"><div class="ico">🧑‍💻</div><div><small>Availability</small><b>Open to Python &amp; Web Development Roles</b></div></div>
      </div>
    </div>
    <div class="stage2"><div class="ring r1"></div><div class="orb"><i></i></div><div class="av">SK</div></div>
  </div>
</section>
</main>
<footer>Crafted with <b>♥</b> by Srinadh Korrapati · 2026</footer>

<script>
const skills=[["Python",90],["SQL",85],["Flask / Django",80],["HTML5 / CSS3",80],["JavaScript",72],["Data Automation",82],["REST APIs",78],["Git / GitHub",78]];
const tech=["Python","SQL","Flask","Django","HTML5","CSS3","JavaScript","REST APIs","Git","GitHub","Web Automation","Full-Stack Dev","Database Design","Android Basics","Cyber Security Basics"];
document.getElementById("bars").innerHTML=skills.map(([n,v],i)=>`<div><div class="row"><span>${n}</span><span>${v}%</span></div><div class="track"><div class="fill g${(i%2)+(Math.floor(i/2)%2)*2}" data-w="${v}"></div></div></div>`).join("");
document.getElementById("cloud").innerHTML=tech.map(t=>`<span class="chip">${t}</span>`).join("");
const m=["AICTE EduSkills","Python","Google Android","SQL","Palo Alto Networks","Flask & Django","Web Automation","QIS College of Engineering"];
document.getElementById("mq").innerHTML=[...m,...m].map(t=>`<span>${t}</span><i>✦</i>`).join("");
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.style.width=e.target.dataset.w+"%";io.unobserve(e.target)}}),{threshold:.4});
document.querySelectorAll(".fill").forEach(f=>io.observe(f));
window.addEventListener("load",()=>setTimeout(()=>document.getElementById("loader").classList.add("done"),1800));
/* cursor */
const cur=document.getElementById("cur");let tx=0,ty=0,cx=0,cy=0;
addEventListener("mousemove",e=>{tx=e.clientX;ty=e.clientY});
(function f(){cx+=(tx-cx)*.2;cy+=(ty-cy)*.2;cur.style.transform=`translate(${cx}px,${cy}px)`;requestAnimationFrame(f)})();
/* particle network */
const cv=document.getElementById("net"),ctx=cv.getContext("2d"),cols=["#6366f1","#06b6d4","#ec4899","#f59e0b"];let W,H,P=[];
function size(){W=cv.width=innerWidth;H=cv.height=innerHeight;P=Array.from({length:Math.round(W*H/16000)},()=>({x:Math.random()*W,y:Math.random()*H,vx:(Math.random()-.5)*.25,vy:(Math.random()-.5)*.25,c:cols[Math.floor(Math.random()*4)],r:1.5+Math.random()*2}))}
function draw(){ctx.clearRect(0,0,W,H);
for(let i=0;i<P.length;i++){const a=P[i];a.x+=a.vx;a.y+=a.vy;if(a.x<0||a.x>W)a.vx*=-1;if(a.y<0||a.y>H)a.vy*=-1;
for(let j=i+1;j<P.length;j++){const b=P[j],d=Math.hypot(a.x-b.x,a.y-b.y);if(d<170){ctx.globalAlpha=(1-d/170)*.22;ctx.strokeStyle=a.c;ctx.beginPath();ctx.moveTo(a.x,a.y);ctx.lineTo(b.x,b.y);ctx.stroke()}}
ctx.globalAlpha=.8;ctx.fillStyle=a.c;ctx.beginPath();ctx.arc(a.x,a.y,a.r,0,7);ctx.fill()}
if(!matchMedia("(prefers-reduced-motion:reduce)").matches)requestAnimationFrame(draw)}
addEventListener("resize",size);size();draw();
</script>
</body>
</html>
