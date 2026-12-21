<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>WebAR PCB LDR Pendeteksi Barang</title>
<meta name="claude:search" content="Penampil 3D dan AR interaktif untuk PCB rangkaian pendeteksi barang berbasis LDR dan komparator. Ketuk label komponen (LDR, IC, resistor, LED, terminal) untuk melihat fungsinya, putar model 360 derajat, lalu balik PCB untuk melihat jalur layout bawah dengan penanda positif dan negatif. Bisa mode kamera AR di laptop atau HP. Mirip viewer PCB 3D atau tutorial elektronika interaktif.">
<style>
:root{--bg:#0b1118;--panel:#121b26;--line:#243244;--tx:#e6edf5;--mut:#8fa3b8;--acc:#37d0c0;--pos:#ff5252;--neg:#4aa8ff;--sig:#ffc83d}
*{box-sizing:border-box}
html,body{margin:0;height:100%;background:var(--bg);color:var(--tx);font:14px/1.45 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;overflow:hidden}
body{display:flex;flex-direction:column;height:100vh;height:100dvh}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<style>
#top{flex:none;display:flex;gap:8px 12px;align-items:center;flex-wrap:wrap;padding:8px 12px;background:#0f1822;border-bottom:1px solid var(--line)}
#top h1{font-size:15px;margin:0 6px 0 0;font-weight:650}
#top h1 small{display:block;color:var(--mut);font-weight:400;font-size:11px}
.grp{display:flex;gap:6px;flex-wrap:wrap;align-items:center}
.btn{appearance:none;border:1px solid var(--line);background:#16212d;color:var(--tx);border-radius:10px;padding:7px 11px;font:inherit;font-size:13px;cursor:pointer;min-height:36px}
.btn:hover{border-color:#3a5169}
.btn.on{background:var(--acc);color:#04201d;border-color:var(--acc);font-weight:600}
.sl{display:flex;align-items:center;gap:6px;font-size:12px;color:var(--mut)}
.sl input{width:110px;accent-color:var(--acc)}
.sl output{min-width:34px;text-align:right;color:var(--tx);font-variant-numeric:tabular-nums}
</style>
<div id="top">
 <h1 class="hm">PCB LDR Pendeteksi Barang<small>Ketuk label komponen atau jalur untuk penjelasan</small></h1>
 <div class="grp">
  <button class="btn" id="bTop">Atas</button>
  <button class="btn" id="bBot">Bawah (jalur)</button>
  <button class="btn" id="bX">Tembus PCB</button>
  <button class="btn on" id="bLab">Label</button>
  <button class="btn" id="bExp">Uraikan</button>
 </div>
 <div class="grp">
  <button class="btn" id="bSpin">Putar 360°</button>
  <label class="sl">Putar <input type="range" id="sRot" min="0" max="360" value="26" step="1"><output id="oRot">26°</output></label>
  <label class="sl hm">Miring <input type="range" id="sTilt" min="0" max="180" value="54" step="1"><output id="oTilt">54°</output></label>
 </div>
 <div class="grp">
  <button class="btn" id="bAbout">Tentang rangkaian</button>
  <button class="btn" id="bAR">Kamera AR</button>
  <button class="btn" id="bReset">Reset</button>
 </div>
</div>

<style>
#main{flex:1;min-height:0;display:flex}
#stage{position:relative;flex:1;min-width:0;overflow:hidden;background:radial-gradient(900px 600px at 50% 40%,#1b2a3b,#0b1118)}
#stage.ar{background:#000}
#cam{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;display:none;background:#000}
#c{position:absolute;inset:0;width:100%;height:100%;display:block;touch-action:none;outline:none}
#lines{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
#lines line{stroke:#37d0c0;stroke-width:1.5;opacity:.9}
#lines circle{fill:#37d0c0;stroke:#04201d;stroke-width:1.5}
#lines line.sel{stroke:#fff;stroke-width:2.2}
.chip{position:absolute;left:0;top:0;background:#0b1118e6;border:1px solid var(--acc);color:#c9fff9;border-radius:16px;padding:3px 10px;font-size:12px;font-weight:600;cursor:pointer;white-space:nowrap;will-change:transform;user-select:none}
.chip small{font-weight:500;color:#9fd9d3;margin-left:4px}
.chip.sel{background:var(--acc);color:#04201d}.chip.sel small{color:#064}
#legend{flex:none;display:flex;gap:4px 14px;flex-wrap:wrap;align-items:center;padding:5px 12px;background:#0f1822;border-bottom:1px solid var(--line);font-size:12px;color:var(--mut)}
#legend span{display:flex;align-items:center;gap:6px;color:var(--tx)}
#legend i{width:20px;height:6px;border-radius:3px;display:inline-block;flex:none}
#legend em{font-style:normal;color:var(--mut)}
#msg{display:none;position:absolute;left:10px;right:10px;top:10px;z-index:6;background:#2b1b1b;border:1px solid #7a3b3b;color:#ffd6d6;padding:9px 12px;border-radius:12px;font-size:13px;max-width:520px;margin:auto}
#msg.ok{background:#12302c;border-color:#1f6f66;color:#c9fff9}
#pop{display:none;position:absolute;z-index:5;left:0;top:0;width:min(300px,calc(100% - 16px));background:#f6f8f4;color:#1b2430;border-radius:16px;padding:12px 38px 14px 16px;box-shadow:0 10px 30px #000a;font-size:14px;line-height:1.45}
#pop b{display:block;font-size:15px;margin-bottom:3px}
#pop button{position:absolute;right:8px;top:6px;border:0;background:transparent;font-size:22px;line-height:1;color:#445;cursor:pointer;padding:4px 8px}

#about{display:none;position:fixed;inset:0;z-index:50;background:#050a10cc;align-items:center;justify-content:center;padding:12px}
#about.show{display:flex}
#abCard{position:relative;width:min(620px,100%);max-height:calc(100dvh - 24px);display:flex;flex-direction:column;background:#f6f8f4;color:#1b2430;border-radius:18px;box-shadow:0 20px 60px #000a;overflow:hidden}
#abHead{padding:14px 52px 8px 18px}
#abHead b{display:block;font-size:17px}#abHead span{font-size:12px;color:#5a6676}
#abX{position:absolute;right:8px;top:6px;border:0;background:transparent;font-size:26px;line-height:1;color:#445;cursor:pointer;padding:4px 10px}
#abTabs{display:flex;gap:6px;padding:4px 14px 10px;flex-wrap:wrap}
#abTabs button{border:1px solid #c9d3cc;background:#fff;color:#1b2430;border-radius:20px;padding:5px 13px;font:inherit;font-size:13px;cursor:pointer}
#abTabs button.on{background:#0f766e;border-color:#0f766e;color:#fff;font-weight:600}
#abBody{overflow-y:auto;padding:2px 18px 18px;font-size:14px;line-height:1.55}
#abBody h4{margin:12px 0 4px;font-size:14px;color:#0f766e}
#abBody p{margin:0 0 8px}#abBody ul,#abBody ol{margin:0 0 8px;padding-left:20px}#abBody li{margin:2px 0}
#abBody .box{background:#e6f2ef;border-left:3px solid #0f766e;padding:8px 11px;border-radius:6px;margin:8px 0}
#abBody .warn{font-size:12px;color:#5a6676;border-top:1px solid #d6ddd8;padding-top:8px;margin-top:12px}
@media (max-width:760px){
 #legend{padding:4px 8px;gap:2px 10px;font-size:11px}#legend em{display:none}
 #top h1 small,.hm{display:none}
 #top{padding:6px 8px;gap:6px 8px}.btn{padding:5px 9px;font-size:12px;min-height:32px}
 .sl input{width:80px}
}
</style>
<div id="legend">
 <em>Jalur bawah:</em>
 <span><i style="background:var(--pos)"></i>Positif (+)</span>
 <span><i style="background:var(--neg)"></i>Negatif (−)</span>
 <span><i style="background:var(--sig)"></i>Sinyal</span>
 <span><i style="background:#ff9a3d"></i>Output LED</span>
</div>
<div id="main">
 <div id="stage">
  <video id="cam" playsinline muted autoplay></video>
  <canvas id="c" tabindex="0" aria-label="Model 3D PCB"></canvas>
  <svg id="lines"></svg>
  <div id="chips"></div>
  <div id="pop" role="dialog"><button id="popX" aria-label="Tutup">×</button><b id="popT"></b><span id="popB"></span></div>
  <div id="msg"></div>
 </div>
</div>

<div id="about" role="dialog" aria-modal="true" aria-labelledby="abTitle">
 <div id="abCard">
  <div id="abHead"><b id="abTitle">LDR Pendeteksi Barang</b><span>Rangkaian sensor cahaya dengan indikator LED</span></div>
  <button id="abX" aria-label="Tutup">×</button>
  <div id="abTabs"></div>
  <div id="abBody"></div>
 </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
/* ===== Layout jalur & pad (hasil pembacaan video, tampak bawah; s=kiri→kanan, t=atas→bawah) ===== */
const LAY = {"pads": {"T1": [0.1141, 0.358], "T2": [0.2094, 0.358], "R1a": [0.3594, 0.26], "R1b": [0.5625, 0.26], "R3a": [0.3594, 0.486], "R3b": [0.5625, 0.486], "R4a": [0.3594, 0.68], "R4b": [0.5625, 0.68], "R2a": [0.3594, 0.832], "R2b": [0.5625, 0.832], "A1": [0.7141, 0.294], "A2": [0.7141, 0.36], "A3": [0.7141, 0.426], "A4": [0.7141, 0.492], "B1": [0.8703, 0.294], "B2": [0.8703, 0.36], "B3": [0.8703, 0.426], "B4": [0.8703, 0.492], "LDRL": [0.0703, 0.646], "LDRR": [0.1406, 0.646], "LEDL": [0.7906, 0.742], "LEDR": [0.85, 0.742]}, "nets": {"VCC": [[[0.2094, 0.358], [0.2859, 0.26], [0.3594, 0.26]], [[0.3594, 0.26], [0.4219, 0.34], [0.5781, 0.34], [0.6141, 0.294], [0.7141, 0.294]], [[0.4531, 0.34], [0.4844, 0.38], [0.4844, 0.446], [0.5156, 0.486], [0.5625, 0.486]]], "GND": [[[0.1141, 0.358], [0.0703, 0.414], [0.0703, 0.646]], [[0.0703, 0.646], [0.0703, 0.69], [0.1172, 0.75], [0.3047, 0.75], [0.3594, 0.68]], [[0.3594, 0.68], [0.3906, 0.68], [0.4562, 0.764], [0.7734, 0.764], [0.7906, 0.742]], [[0.8703, 0.492], [0.7906, 0.594], [0.7906, 0.742]]], "SENS": [[[0.1406, 0.646], [0.1406, 0.612], [0.1617, 0.585], [0.1617, 0.21], [0.2398, 0.11], [0.75, 0.11], [0.7969, 0.17], [0.7969, 0.3], [0.8438, 0.36], [0.8703, 0.36]], [[0.5625, 0.26], [0.5625, 0.19], [0.625, 0.11]]], "REF": [[[0.3594, 0.486], [0.3906, 0.486], [0.4484, 0.56], [0.7344, 0.56], [0.8391, 0.426], [0.8703, 0.426]], [[0.5625, 0.68], [0.5625, 0.64], [0.625, 0.56]]], "OUT": [[[0.8703, 0.294], [0.8984, 0.294], [0.9297, 0.334], [0.9297, 0.866], [0.8672, 0.946], [0.4484, 0.946], [0.3594, 0.832]]], "LEDA": [[[0.5625, 0.832], [0.5969, 0.876], [0.7922, 0.876], [0.85, 0.802], [0.85, 0.742]]]}, "padnet": {"T2": "VCC", "R1a": "VCC", "A1": "VCC", "R3b": "VCC", "T1": "GND", "LDRL": "GND", "R4a": "GND", "LEDL": "GND", "B4": "GND", "LDRR": "SENS", "B2": "SENS", "R1b": "SENS", "R3a": "REF", "B3": "REF", "R4b": "REF", "B1": "OUT", "R2a": "OUT", "R2b": "LEDA", "LEDR": "LEDA"}};

/* ===== Konten penjelasan ===== */
const NET = {
 VCC:{name:'Jalur Positif (+) / VCC',pol:'pos',
  brief:'Jalur suplai positif. Semua komponen yang butuh tegangan + disambung ke jalur ini.',
  join:['Terminal + (pin kanan di tampak atas)','R1 (ujung atas pembagi sensor)','R3 (ujung atas pembagi referensi)','Pin 8 U1 (VCC)'],
  note:'Sambungkan kabel merah baterai/adaptor ke terminal +. Polaritas terbalik bisa merusak IC dan LED.'},
 GND:{name:'Jalur Negatif (−) / GND',pol:'neg',
  brief:'Jalur ground (0 V), acuan semua tegangan di rangkaian.',
  join:['Terminal − (pin kiri di tampak atas)','LDR1 (kaki bawah pembagi sensor)','R4 (ujung bawah pembagi referensi)','Katoda (−) LED D1','Pin 4 U1 (GND)'],
  note:'Kabel hitam baterai/adaptor masuk ke terminal −.'},
 SENS:{name:'Jalur Sinyal Sensor',pol:'sig',
  brief:'Titik tengah pembagi tegangan R1–LDR1. Tegangannya berubah mengikuti cahaya dan masuk ke input pembanding U1.',
  join:['LDR1 (kaki atas)','R1 (ujung bawah)','Pin 2 U1 (IN−)'],
  note:'Makin gelap, hambatan LDR makin besar sehingga tegangan jalur ini naik.'},
 REF:{name:'Jalur Tegangan Referensi',pol:'sig',
  brief:'Titik tengah pembagi R3–R4 (10k/10k) yang menghasilkan tegangan ambang sekitar setengah VCC.',
  join:['R3 (ujung bawah)','R4 (ujung atas)','Pin 3 U1 (IN+)'],
  note:'Ubah nilai R3/R4 untuk menggeser batas terang–gelap.'},
 OUT:{name:'Jalur Output U1',pol:'out',
  brief:'Keluaran pembanding (pin 1) menuju R2, lalu ke LED.',
  join:['Pin 1 U1 (OUT)','R2'],
  note:'Output tinggi = LED menyala, output rendah = LED mati.'},
 LEDA:{name:'Jalur ke Anoda LED',pol:'out',
  brief:'Dari R2 menuju kaki anoda (+) LED D1. R2 membatasi arus LED.',
  join:['R2','Anoda (+) D1'],
  note:'Kaki anoda ditandai “+” pada silkscreen D1.'}
};
const INFO = {
 J1:{name:'Terminal Block (input daya)',tag:'Input daya',short:'Terminal',
  title:'Terminal Block (input daya)',brief:'Tempat memasukkan tegangan baterai/adaptor. Pin kanan (dilihat dari atas) adalah + ke VCC, pin kiri adalah − ke GND. Jangan dibalik.',
  pts:['Pin + (kanan saat dilihat dari atas, T2) → jalur merah VCC','Pin − (kiri saat dilihat dari atas, T1) → jalur biru GND','Ketuk jalur di tampak bawah untuk melihat alirannya'],
  note:'Label komponen ini terpotong di video, jadi disebut “Terminal Block”.'},
 LDR1:{name:'LDR1 — Light Dependent Resistor',tag:'Sensor cahaya',short:'LDR1',
  title:'LDR1 (sensor cahaya)',brief:'Hambatan kecil saat terang, besar saat gelap atau terhalang barang. Tidak berpolaritas. Bersama R1 membentuk pembagi tegangan ke pin 2 IC.',
  pts:['Tidak berpolaritas','Satu kaki ke GND, satu kaki ke jalur sinyal sensor','Bersama R1 (10 kΩ) membentuk pembagi tegangan ke pin 2 U1']},
 U1:{name:'U1 — IC komparator 8 pin (DIP-8)',tag:'Pengolah / pembanding',short:'U1 (IC)',
  title:'U1 (IC komparator 8 pin)',brief:'Membandingkan tegangan sensor (pin 2) dengan referensi (pin 3), lalu mengatur output pin 1 ke LED. Pin 8 = VCC, pin 4 = GND. Tipe IC tidak terbaca di video; pola cocok dengan LM358/LM393.',
  pts:['Pin 8 (VCC) → jalur +','Pin 4 (GND) → jalur −','Pin 2 (IN−) ← sinyal sensor LDR/R1','Pin 3 (IN+) ← referensi R3/R4','Pin 1 (OUT) → R2 → LED D1','Pin 5, 6, 7 tidak terpakai','Titik/takik menandai pin 1'],
  note:'Tipe IC tidak terbaca di video. Pola sambungan ini cocok dengan pinout LM358 / LM393; cek datasheet IC yang kamu pasang.'},
 R1:{name:'R1 — 10 kΩ',tag:'Pembagi tegangan sensor',short:'R1',val:'10k',
  title:'R1 (resistor 10 kΩ)',brief:'Nilai: 10 kΩ (gelang cokelat, hitam, oranye). Pasangan LDR1 sebagai pembagi tegangan sensor; ujung atasnya ke VCC.',
  pts:['Nilai: 10 kΩ','Pita warna: cokelat – hitam – oranye – emas (±5%)','Tidak berpolaritas','Titik tengah R1–LDR1 → pin 2 U1']},
 R2:{name:'R2 — 220 Ω',tag:'Pembatas arus LED',short:'R2',val:'220',
  title:'R2 (resistor 220 Ω)',brief:'Nilai: 220 Ω (gelang merah, merah, cokelat). Membatasi arus dari output IC ke LED agar LED tidak rusak.',
  pts:['Nilai: 220 Ω','Pita warna: merah – merah – cokelat – emas (±5%)','Tidak berpolaritas','Satu kaki ke pin 1 U1, satu kaki ke anoda D1']},
 R3:{name:'R3 — 10 kΩ',tag:'Pembagi tegangan referensi',short:'R3',val:'10k',
  title:'R3 (resistor 10 kΩ)',brief:'Nilai: 10 kΩ (gelang cokelat, hitam, oranye). Pasangan R4 untuk membuat tegangan acuan (ambang) sekitar setengah VCC ke pin 3 IC.',
  pts:['Nilai: 10 kΩ','Pita warna: cokelat – hitam – oranye – emas (±5%)','Ujung atas ke VCC, ujung bawah ke pin 3 U1 dan R4']},
 R4:{name:'R4 — 10 kΩ',tag:'Pembagi tegangan referensi',short:'R4',val:'10k',
  title:'R4 (resistor 10 kΩ)',brief:'Nilai: 10 kΩ (gelang cokelat, hitam, oranye). Pasangan R3 untuk tegangan acuan; ujung bawahnya ke GND. Mengubah nilainya menggeser sensitivitas deteksi.',
  pts:['Nilai: 10 kΩ','Pita warna: cokelat – hitam – oranye – emas (±5%)','Ujung atas ke pin 3 U1 dan R3, ujung bawah ke GND']},
 D1:{name:'D1 — LED indikator (biru)',tag:'Indikator output',short:'D1 (LED)',
  title:'D1 (LED indikator)',brief:'Menyala saat output IC tinggi (cahaya terang), mati saat cahaya terhalang barang. Anoda (+) bertanda “+” ke R2, katoda (−) ke GND.',
  pts:['Anoda (+): sisi bertanda “+”, dari R2','Katoda (−): sisi satunya, ke GND','Dipasang terbalik = LED tidak menyala']}
};

/* ===== Konstanta papan ===== */
const W=64,D=50,T=1.6,PR=1.3;
const X=s=>(0.5-s)*W, Z=t=>(t-0.5)*D;
const pad=k=>({x:X(LAY.pads[k][0]),z:Z(LAY.pads[k][1])});
const padNetMap=LAY.padnet;
const NETCOL={VCC:'#ff4d4d',GND:'#4aa8ff',SENS:'#ffc83d',REF:'#ffc83d',OUT:'#ff9a3d',LEDA:'#ff9a3d'};

/* ===== Tekstur ===== */
const TW=1024, TH=Math.round(1024*D/W);
function mkCanvas(){const c=document.createElement('canvas');c.width=TW;c.height=TH;return c}
const topC=mkCanvas(), botC=mkCanvas();
const topTex=new THREE.CanvasTexture(topC), botTex=new THREE.CanvasTexture(botC);
topTex.anisotropy=botTex.anisotropy=8;
const mm=TW/W;
const sx=s=>s*TW, sy=t=>t*TH;
const tx=x=>(x/W+.5)*TW, ty=z=>(z/D+.5)*TH;

function drawTop(){
 const g=topC.getContext('2d');
 const gr=g.createLinearGradient(0,0,TW,TH);gr.addColorStop(0,'#1a8a41');gr.addColorStop(1,'#0b5426');g.fillStyle=gr;g.fillRect(0,0,TW,TH);
 g.strokeStyle='#e8d44a';g.lineWidth=3;g.font='bold 30px system-ui';g.textAlign='center';g.textBaseline='middle';
 for(const k in LAY.pads){const p=pad(k);const x=tx(p.x),y=ty(p.z);
  g.fillStyle='#b9bfb4';g.beginPath();g.arc(x,y,PR*mm,0,7);g.fill();
  g.fillStyle='#0a2a14';g.beginPath();g.arc(x,y,.5*mm,0,7);g.fill();}
 const outlineRect=(cx,cz,w,d)=>{g.strokeRect(tx(cx)-w*mm/2,ty(cz)-d*mm/2,w*mm,d*mm)};
 const label=(t,x,z)=>{g.fillStyle='#f2e45a';g.fillText(t,tx(x),ty(z))};
 const a=pad('A1'),a4=pad('A4'),b1=pad('B1');
 const icx=(a.x+b1.x)/2, icz=(a.z+a4.z)/2;
 outlineRect(icx,icz,(a.x-b1.x)+6,(a4.z-a.z)+6);label('U1',icx,icz-8.5);
 for(const r of [['R1','R1a','R1b','10k'],['R3','R3a','R3b','10k'],['R4','R4a','R4b','10k'],['R2','R2a','R2b','220']]){
  const p=pad(r[1]),q=pad(r[2]);const cx=(p.x+q.x)/2,cz=(p.z+q.z)/2;
  outlineRect(cx,cz,8.2,3.4);label(r[0]+' '+r[3],cx,cz+(r[0]==='R2'?3.8:-3.8));}
 const l1=pad('LEDL'),l2=pad('LEDR');const lx=(l1.x+l2.x)/2,lz=(l1.z+l2.z)/2;
 g.beginPath();g.arc(tx(lx),ty(lz),4.2*mm,0,7);g.stroke();label('D1',lx+1,lz-6);
 g.font='bold 40px system-ui';label('+',lx-6.2,lz-4);g.font='bold 30px system-ui';
 const q1=pad('LDRL'),q2=pad('LDRR');const qx=(q1.x+q2.x)/2,qz=(q1.z+q2.z)/2;
 g.beginPath();g.arc(tx(qx),ty(qz),5.4*mm,0,7);g.stroke();label('LDR1',qx,qz-7.2);
 const t1=pad('T1'),t2=pad('T2');const jx=(t1.x+t2.x)/2,jz=(t1.z+t2.z)/2;
 outlineRect(jx,jz,16,14);
 g.font='bold 30px system-ui';label('+',t2.x,t2.z+5.4);label('−',t1.x,t1.z+5.4);
 g.font='600 22px system-ui';g.fillStyle='#d6ead9';g.fillText('PCB LDR Pendeteksi Barang',tx(0),ty(D/2-2.2));
 topTex.needsUpdate=true;
}

let hiNet=null, showLabelsBottom=true;
function drawBottom(){
 const g=botC.getContext('2d');g.clearRect(0,0,TW,TH);
 const tw=1.2*mm;
 g.lineCap='round';g.lineJoin='round';
 for(const [n,paths] of Object.entries(LAY.nets)){
  g.globalAlpha=(hiNet&&hiNet!==n)?.28:1;
  const draw=(w,col)=>{g.strokeStyle=col;g.lineWidth=w;paths.forEach(pl=>{g.beginPath();pl.forEach((pt,i)=>{i?g.lineTo(sx(pt[0]),sy(pt[1])):g.moveTo(sx(pt[0]),sy(pt[1]))});g.stroke()})};
  draw(tw+7,'#07210f');draw(tw,NETCOL[n]);
  const sign=n==='VCC'?'+':(n==='GND'?'−':'');
  if(sign){paths.forEach(pl=>{
    let best=0,bi=0;for(let i=1;i<pl.length;i++){const d=Math.hypot((pl[i][0]-pl[i-1][0])*TW,(pl[i][1]-pl[i-1][1])*TH);if(d>best){best=d;bi=i}}
    if(best<110)return;
    const cx=(pl[bi][0]+pl[bi-1][0])/2*TW, cy=(pl[bi][1]+pl[bi-1][1])/2*TH;
    g.fillStyle='#0a1218';g.beginPath();g.arc(cx,cy,15,0,7);g.fill();
    g.fillStyle='#fff';g.font='bold 24px system-ui';g.textAlign='center';g.textBaseline='middle';g.fillText(sign,cx,cy+1);});}
 }
 g.globalAlpha=1;
 for(const k in LAY.pads){
  const [s,t]=LAY.pads[k];const n=padNetMap[k];
  g.globalAlpha=(hiNet&&hiNet!==n)?.3:1;
  g.fillStyle=n?NETCOL[n]:'#9aa59a';g.beginPath();g.arc(sx(s),sy(t),PR*mm,0,7);g.fill();
  g.strokeStyle='#07210f';g.lineWidth=4;g.stroke();
  g.fillStyle='#0a1a10';g.beginPath();g.arc(sx(s),sy(t),.5*mm,0,7);g.fill();
 }
 g.globalAlpha=1;
 if(showLabelsBottom){
  const tag=(txt,s,t,dx=0,dy=0,col='#fff',fs=22)=>{
   g.font='600 '+fs+'px system-ui';const w=g.measureText(txt).width+12;const x=sx(s)+dx,y=sy(t)+dy,h=fs+8;
   g.fillStyle='#08121be6';g.beginPath();g.rect(x-w/2,y-h/2,w,h);g.fill();
   g.fillStyle=col;g.textAlign='center';g.textBaseline='middle';g.fillText(txt,x,y+1);};
  const mid=(a,b)=>[(LAY.pads[a][0]+LAY.pads[b][0])/2,(LAY.pads[a][1]+LAY.pads[b][1])/2];
  [['R1','R1a','R1b','10k',-30],['R3','R3a','R3b','10k',-30],['R4','R4a','R4b','10k',-30],['R2','R2a','R2b','220',-30]].forEach(r=>{const m=mid(r[1],r[2]);tag(r[0]+' '+r[3],m[0],m[1],0,r[4])});
  tag('U1',(LAY.pads.A1[0]+LAY.pads.B1[0])/2,(LAY.pads.A1[1]+LAY.pads.A4[1])/2,0,0);
  ['B1','B2','B3','B4'].forEach((k,i)=>tag(String(i+1),LAY.pads[k][0],LAY.pads[k][1],-44,0,'#9fd9d3',18));
  ['A1','A2','A3','A4'].forEach((k,i)=>tag(String(8-i),LAY.pads[k][0],LAY.pads[k][1],44,0,'#9fd9d3',18));
  let m=mid('LDRL','LDRR');tag('LDR1',m[0],m[1],0,36);
  m=mid('T1','T2');tag('Terminal',m[0],m[1],0,-78);
  tag('− GND',LAY.pads.T1[0],LAY.pads.T1[1],-6,-38,'#8fc6ff');
  tag('+ VCC',LAY.pads.T2[0],LAY.pads.T2[1],4,40,'#ff8f8f');
  tag('D1 −',LAY.pads.LEDL[0],LAY.pads.LEDL[1],-14,38,'#8fc6ff');
  tag('D1 +',LAY.pads.LEDR[0],LAY.pads.LEDR[1],14,-38,'#ff8f8f');
 }
 botTex.needsUpdate=true;
}

/* ===== Scene ===== */
const $=id=>document.getElementById(id);
const stage=$('stage'), cv=$('c');
const renderer=new THREE.WebGLRenderer({canvas:cv,antialias:true,alpha:true});
renderer.setPixelRatio(Math.min(devicePixelRatio||1,2));
renderer.outputEncoding=THREE.sRGBEncoding;
const scene=new THREE.Scene();
const camera=new THREE.PerspectiveCamera(38,1,1,2000);
scene.add(new THREE.HemisphereLight(0xffffff,0x334455,.85));
const dl=new THREE.DirectionalLight(0xffffff,.9);dl.position.set(40,90,60);scene.add(dl);
const dl2=new THREE.DirectionalLight(0xffffff,.45);dl2.position.set(-50,-80,-30);scene.add(dl2);
const model=new THREE.Group();scene.add(model);

topTex.encoding=botTex.encoding=THREE.sRGBEncoding;
drawTop();drawBottom();

const edge=new THREE.MeshStandardMaterial({color:0x0b5a2a,roughness:.7,transparent:true});
const topM=new THREE.MeshStandardMaterial({map:topTex,roughness:.65,transparent:true});
const botBase=new THREE.MeshStandardMaterial({color:0x0b5a2a,roughness:.7,transparent:true});
const boardMats=[edge,edge,topM,botBase,edge,edge];
const board=new THREE.Mesh(new THREE.BoxGeometry(W,T,D),boardMats);board.position.y=-T/2;model.add(board);
const botGeo=new THREE.PlaneGeometry(W,D);botGeo.rotateX(Math.PI/2);
const botPlane=new THREE.Mesh(botGeo,new THREE.MeshBasicMaterial({map:botTex,transparent:true,side:THREE.DoubleSide,depthWrite:false}));
botPlane.rotation.y=Math.PI;botPlane.position.y=-T-0.02;model.add(botPlane);

/* ===== Komponen ===== */
const comps={};
const std=(c,r=.5,m=0)=>new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m});
const metal=std(0xc8ccd2,.35,.8);
function wire(x,z,y1,y2,r=.3){const m=new THREE.Mesh(new THREE.CylinderGeometry(r,r,Math.abs(y2-y1),10),metal);m.position.set(x,(y1+y2)/2,z);return m}
function reg(key,g,lp,off,proxy){g.userData.key=key;if(proxy){const p=new THREE.Mesh(new THREE.BoxGeometry(...proxy),new THREE.MeshBasicMaterial({transparent:true,opacity:0,depthWrite:false}));p.position.y=proxy[1]/2;g.add(p)}
 model.add(g);comps[key]={group:g,lp:lp,off:new THREE.Vector3(...off)};}

const BR={brown:0x7a3e12,black:0x151515,orange:0xff7a00,gold:0xd4af37,red:0xd02020};
function resistor(key,a,b,bands,off){
 const p=pad(a),q=pad(b);const cx=(p.x+q.x)/2,cz=(p.z+q.z)/2,L=Math.hypot(q.x-p.x,q.z-p.z);
 const g=new THREE.Group();g.position.set(cx,0,cz);g.rotation.y=-Math.atan2(q.z-p.z,q.x-p.x);
 const body=new THREE.Mesh(new THREE.CylinderGeometry(1.35,1.35,6.6,20),std(0xd8bb86,.6));body.rotation.z=Math.PI/2;body.position.y=1.8;g.add(body);
 const end=new THREE.CylinderGeometry(1.5,1.5,.9,20);
 [-3.1,3.1].forEach(x=>{const e=new THREE.Mesh(end,std(0xc9a56d,.6));e.rotation.z=Math.PI/2;e.position.set(x,1.8,0);g.add(e)});
 [-2.2,-1.1,0,2.3].forEach((x,i)=>{const bd=new THREE.Mesh(new THREE.CylinderGeometry(1.41,1.41,.62,20),std(BR[bands[i]],.5));bd.rotation.z=Math.PI/2;bd.position.set(x,1.8,0);g.add(bd)});
 const lead=new THREE.Mesh(new THREE.CylinderGeometry(.28,.28,L,8),metal);lead.rotation.z=Math.PI/2;lead.position.y=1.8;g.add(lead);
 [-L/2,L/2].forEach(x=>{const v=new THREE.Mesh(new THREE.CylinderGeometry(.28,.28,1.8+T+1.2,8),metal);v.position.set(x,(1.8-T-1.2)/2,0);g.add(v)});
 reg(key,g,new THREE.Vector3(cx,3.6,cz),off,[L+2,4,4]);
}
const B10K=['brown','black','orange','gold'], B220=['red','red','brown','gold'];
resistor('R1','R1a','R1b',B10K,[0,13,-9]);
resistor('R3','R3a','R3b',B10K,[-11,13,-1]);
resistor('R4','R4a','R4b',B10K,[13,13,3]);
resistor('R2','R2a','R2b',B220,[0,13,10]);

(function(){ // IC DIP-8
 const A=['A1','A2','A3','A4'].map(pad),B=['B1','B2','B3','B4'].map(pad);
 const cx=(A[0].x+B[0].x)/2,cz=(A[0].z+A[3].z)/2;const g=new THREE.Group();g.position.set(cx,0,cz);
 const body=new THREE.Mesh(new THREE.BoxGeometry(6.4,3.4,11.4),std(0x24262a,.55));body.position.y=2.6;g.add(body);
 const dot=new THREE.Mesh(new THREE.CylinderGeometry(.7,.7,.1,16),std(0xeeeeee,.5));dot.position.set(B[0].x-cx+1.8,4.35,B[0].z-cz-1.8);g.add(dot);
 const notch=new THREE.Mesh(new THREE.CylinderGeometry(1.2,1.2,.15,20,1,false,0,Math.PI),std(0x101114,.6));notch.rotation.x=Math.PI/2;notch.position.set(0,4.3,-5.7);g.add(notch);
 [...A,...B].forEach(p=>{const side=p.x<cx?-1:1;
  const leg=new THREE.Mesh(new THREE.BoxGeometry(1.9,.5,.9),metal);leg.position.set(side*4.1,1.9,p.z-cz);g.add(leg);
  g.add(wire(p.x-cx,p.z-cz,1.9,-T-1.2,.28));});
 reg('U1',g,new THREE.Vector3(cx,4.4,cz),[-9,14,-10],[8,6,12]);
})();

(function(){ // LED
 const a=pad('LEDR'),k=pad('LEDL');const cx=(a.x+k.x)/2,cz=(a.z+k.z)/2;const g=new THREE.Group();g.position.set(cx,0,cz);
 const mat=new THREE.MeshStandardMaterial({color:0x1b3be0,roughness:.2,metalness:.1,transparent:true,opacity:.92});
 const cyl=new THREE.Mesh(new THREE.CylinderGeometry(3,3,5.5,28),mat);cyl.position.y=3.6;g.add(cyl);
 const dome=new THREE.Mesh(new THREE.SphereGeometry(3,28,16,0,Math.PI*2,0,Math.PI/2),mat);dome.position.y=6.35;g.add(dome);
 const rim=new THREE.Mesh(new THREE.CylinderGeometry(3.5,3.5,.8,28),mat);rim.position.y=1.0;g.add(rim);
 g.add(wire(a.x-cx,a.z-cz,1,-T-2.2,.3));g.add(wire(k.x-cx,k.z-cz,1,-T-1.2,.3));
 reg('D1',g,new THREE.Vector3(cx,9.4,cz),[-12,6,8],[7.5,12,7.5]);
})();

(function(){ // LDR
 const a=pad('LDRL'),b=pad('LDRR');const cx=(a.x+b.x)/2,cz=(a.z+b.z)/2;const g=new THREE.Group();g.position.set(cx,0,cz);
 const c=document.createElement('canvas');c.width=c.height=256;const x=c.getContext('2d');x.fillStyle='#0f1d6e';x.fillRect(0,0,256,256);
 x.strokeStyle='#d9b45a';x.lineWidth=14;x.beginPath();for(let i=0;i<7;i++){const y=40+i*29;x.moveTo(40,y);x.lineTo(216,y);if(i<6)x.lineTo(216,y+29)}x.stroke();
 x.beginPath();x.arc(128,128,124,0,7);x.strokeStyle='#0f1d6e';x.lineWidth=16;x.stroke();
 const ct=new THREE.CanvasTexture(c);ct.encoding=THREE.sRGBEncoding;
 const side=std(0x121f7a,.45);
 const cyl=new THREE.Mesh(new THREE.CylinderGeometry(5,5,3.6,40),[side,new THREE.MeshStandardMaterial({map:ct,roughness:.4}),side]);cyl.position.y=3.4;g.add(cyl);
 g.add(wire(a.x-cx,a.z-cz,1.6,-T-1.2,.3));g.add(wire(b.x-cx,b.z-cz,1.6,-T-1.2,.3));
 reg('LDR1',g,new THREE.Vector3(cx,5.2,cz),[8,12,12],[11,5,11]);
})();

(function(){ // Terminal block
 const a=pad('T1'),b=pad('T2');const cx=(a.x+b.x)/2,cz=(a.z+b.z)/2;const g=new THREE.Group();g.position.set(cx,0,cz);
 const body=new THREE.Mesh(new THREE.BoxGeometry(15,11,12.5),std(0x1fa653,.5));body.position.y=5.5;g.add(body);
 const slot=new THREE.Mesh(new THREE.BoxGeometry(.4,6,10),std(0x0a0a0a,.9));slot.position.set(7.55,4.5,0);g.add(slot);
 [a,b].forEach(p=>{const sc=new THREE.Mesh(new THREE.CylinderGeometry(2.1,2.1,.6,24),metal);sc.position.set(p.x-cx,11.2,p.z-cz);g.add(sc);
  const sl=new THREE.Mesh(new THREE.BoxGeometry(3.6,.3,.7),std(0x333,.6));sl.position.set(p.x-cx,11.55,p.z-cz);g.add(sl);
  g.add(wire(p.x-cx,p.z-cz,0,-T-1.4,.45));});
 reg('J1',g,new THREE.Vector3(cx,11.6,cz),[9,12,-9],[16,12,13]);
})();

/* ===== Label + garis penghubung ===== */
const chipsEl=$('chips'), linesEl=$('lines');
const NS='http://www.w3.org/2000/svg';
const chips={},lns={},dots={};
for(const k in comps){
 const ln=document.createElementNS(NS,'line'),dt=document.createElementNS(NS,'circle');dt.setAttribute('r','4');
 linesEl.appendChild(ln);linesEl.appendChild(dt);lns[k]=ln;dots[k]=dt;
 const e=document.createElement('div');e.className='chip';
 e.innerHTML=INFO[k].short+(INFO[k].val?`<small>${INFO[k].val==='220'?'220Ω':'10kΩ'}</small>`:'');
 e.addEventListener('pointerdown',ev=>ev.stopPropagation());
 e.addEventListener('click',ev=>{ev.stopPropagation();selectComp(k)});chipsEl.appendChild(e);chips[k]=e}
let chipsOn=true;

/* ===== Seleksi & popup info ===== */
const pop=$('pop');
let selKey=null,popFixed=null;
const origEm=new Map();
function setEmissive(g,on){g.traverse(o=>{if(o.isMesh&&o.material&&o.material.emissive&&o.material.opacity!==0){
 if(on){if(!origEm.has(o))origEm.set(o,o.material.emissive.getHex());o.material.emissive.setHex(0x1b8f86)}else if(origEm.has(o)){o.material.emissive.setHex(origEm.get(o))}}})}
pop.addEventListener('pointerdown',e=>e.stopPropagation());
$('popX').onclick=()=>clearAll();
function showPop(title,text){$('popT').textContent=title;$('popB').textContent=text;pop.style.display='block'}
function placePop(ax,ay,gap){ // ax,ay = titik jangkar (tengah label); gap = jarak ke bawah label
 const w=stage.clientWidth,h=stage.clientHeight,pw=pop.offsetWidth,ph=pop.offsetHeight;
 let x=Math.max(8,Math.min(w-pw-8,ax-pw/2)),y=ay+gap;
 if(y+ph>h-8)y=ay-gap-ph-8;
 y=Math.max(8,Math.min(h-ph-8,y));
 pop.style.transform=`translate(${x}px,${y}px)`;
}
function selectComp(k){
 clearSel();selKey=k;popFixed=null;hiNet=null;drawBottom();setEmissive(comps[k].group,true);chips[k].classList.add('sel');lns[k].classList.add('sel');
 const i=INFO[k];showPop(i.title,i.brief);
}
function selectNet(n,px,py){
 clearSel();hiNet=n;drawBottom();const i=NET[n];
 showPop(i.name,i.brief+' Terhubung: '+i.join.join(', ')+'.');
 popFixed=[px,py];placePop(px,py,14);
}
function clearSel(){if(selKey){setEmissive(comps[selKey].group,false);chips[selKey].classList.remove('sel');lns[selKey].classList.remove('sel');selKey=null}}
function clearAll(){clearSel();popFixed=null;pop.style.display='none';if(hiNet){hiNet=null;drawBottom()}}

/* ===== Picking ===== */
const ray=new THREE.Raycaster();const ndc=new THREE.Vector2();
function netAtUV(u,v){
 const px=u*TW,py=(1-v)*TH;let best=null,bd=1e9;
 for(const [n,paths] of Object.entries(LAY.nets))paths.forEach(pl=>{for(let i=1;i<pl.length;i++){
  const ax=pl[i-1][0]*TW,ay=pl[i-1][1]*TH,bx=pl[i][0]*TW,by=pl[i][1]*TH;const dx=bx-ax,dy=by-ay;const l2=dx*dx+dy*dy||1;
  let t=((px-ax)*dx+(py-ay)*dy)/l2;t=Math.max(0,Math.min(1,t));const d=Math.hypot(px-(ax+t*dx),py-(ay+t*dy));if(d<bd){bd=d;best=n}}});
 if(bd<26)return best;
 for(const k in LAY.pads){const d=Math.hypot(px-LAY.pads[k][0]*TW,py-LAY.pads[k][1]*TH);if(d<30&&padNetMap[k])return padNetMap[k]}
 return null;
}
let xray=false,explode=false;
function pickAt(cx,cy){
 const r=cv.getBoundingClientRect();ndc.set((cx-r.left)/r.width*2-1,-((cy-r.top)/r.height)*2+1);ray.setFromCamera(ndc,camera);
 const hits=ray.intersectObjects(Object.values(comps).map(c=>c.group),true);
 let bp=null;if(camera.position.y<0||xray){const h=ray.intersectObject(botPlane);if(h.length)bp=h[0]}
 if(hits.length&&(!bp||hits[0].distance<bp.distance)){let o=hits[0].object;while(o&&!o.userData.key)o=o.parent;if(o){selectComp(o.userData.key);return}}
 if(bp){const n=netAtUV(bp.uv.x,bp.uv.y);if(n){const sr=stage.getBoundingClientRect();selectNet(n,cx-sr.left,cy-sr.top);return}}
 clearAll();
}

/* ===== Kontrol orbit 360° ===== */
const st={theta:.45,phi:.95,dist:150,tx:0,ty:0,tz:0};
const goal={...st};
const DEF={theta:.45,phi:.95,dist:150,tx:0,ty:0,tz:0};
function applyCam(){
 const sp=Math.sin(st.phi),cp=Math.cos(st.phi);
 camera.position.set(st.tx+st.dist*sp*Math.sin(st.theta),st.ty+st.dist*cp,st.tz+st.dist*sp*Math.cos(st.theta));
 camera.up.set(0,1,0);camera.lookAt(st.tx,st.ty,st.tz);
}
const ptrs=new Map();let moved=0,lastPinch=0,lastMid=null;
cv.addEventListener('pointerdown',e=>{cv.setPointerCapture(e.pointerId);ptrs.set(e.pointerId,{x:e.clientX,y:e.clientY,b:e.button});moved=0;
 if(ptrs.size===2){const[a,b]=[...ptrs.values()];lastPinch=Math.hypot(a.x-b.x,a.y-b.y);lastMid=[(a.x+b.x)/2,(a.y+b.y)/2]}});
cv.addEventListener('pointermove',e=>{const p=ptrs.get(e.pointerId);if(!p)return;const dx=e.clientX-p.x,dy=e.clientY-p.y;p.x=e.clientX;p.y=e.clientY;moved+=Math.abs(dx)+Math.abs(dy);
 if(ptrs.size===1){
  if(p.b===2||e.shiftKey)pan(dx,dy);else{goal.theta-=dx*.008;goal.phi=Math.max(.02,Math.min(Math.PI-.02,goal.phi-dy*.008));}
 }else if(ptrs.size===2){const[a,b]=[...ptrs.values()];const d=Math.hypot(a.x-b.x,a.y-b.y);goal.dist=Math.max(40,Math.min(400,goal.dist*lastPinch/d));lastPinch=d;
  const m=[(a.x+b.x)/2,(a.y+b.y)/2];pan(m[0]-lastMid[0],m[1]-lastMid[1]);lastMid=m}
 Object.assign(st,goal);});
function pan(dx,dy){const k=st.dist*.0016;const r=new THREE.Vector3().setFromMatrixColumn(camera.matrix,0),u=new THREE.Vector3().setFromMatrixColumn(camera.matrix,1);
 goal.tx-=r.x*dx*k;goal.ty-=r.y*dx*k;goal.tz-=r.z*dx*k;goal.tx+=u.x*dy*k;goal.ty+=u.y*dy*k;goal.tz+=u.z*dy*k}
const endp=e=>{const was=ptrs.has(e.pointerId);ptrs.delete(e.pointerId);if(was&&ptrs.size===0&&moved<6&&e.type==='pointerup')pickAt(e.clientX,e.clientY)};
cv.addEventListener('pointerup',endp);cv.addEventListener('pointercancel',endp);
cv.addEventListener('contextmenu',e=>e.preventDefault());
cv.addEventListener('wheel',e=>{e.preventDefault();goal.dist=Math.max(40,Math.min(400,goal.dist*Math.exp(e.deltaY*.0012)))},{passive:false});
let spin=false;
function animateCam(){
 if(spin&&ptrs.size===0)goal.theta+=0.0075;
 for(const k of ['theta','phi','dist','tx','ty','tz'])st[k]+=(goal[k]-st[k])*.16;
}

/* ===== Tombol & slider ===== */
function setBtn(id,on){$(id).classList.toggle('on',on)}
const TAU=Math.PI*2;
$('bTop').onclick=()=>{spin=false;setBtn('bSpin',false);Object.assign(goal,{theta:0,phi:.02,dist:Math.max(goal.dist,110)});};
$('bBot').onclick=()=>{spin=false;setBtn('bSpin',false);Object.assign(goal,{theta:Math.PI,phi:Math.PI-.02,dist:Math.max(goal.dist,110),tx:0,ty:0,tz:0});};
$('bX').onclick=()=>{xray=!xray;setBtn('bX',xray);boardMats.forEach(m=>{m.opacity=xray?.22:1;m.depthWrite=!xray});botPlane.material.depthTest=!xray;};
$('bLab').onclick=()=>{chipsOn=!chipsOn;setBtn('bLab',chipsOn);showLabelsBottom=chipsOn;drawBottom()};
$('bExp').onclick=()=>{explode=!explode;setBtn('bExp',explode)};
$('bSpin').onclick=()=>{spin=!spin;setBtn('bSpin',spin)};
$('bReset').onclick=()=>{spin=false;setBtn('bSpin',false);Object.assign(goal,DEF);goal.theta=Math.round((st.theta-DEF.theta)/TAU)*TAU+DEF.theta;clearAll();if(xray)$('bX').click();if(explode)$('bExp').click();};
let sliding=false;
for(const id of ['sRot','sTilt']){const el=$(id);el.addEventListener('pointerdown',()=>sliding=true);addEventListener('pointerup',()=>sliding=false);}
$('sRot').addEventListener('input',e=>{goal.theta=e.target.value*Math.PI/180;spin=false;setBtn('bSpin',false)});
$('sTilt').addEventListener('input',e=>{goal.phi=Math.max(.02,Math.min(Math.PI-.02,e.target.value*Math.PI/180))});
function syncSliders(){
 if(sliding)return;
 const r=Math.round(((st.theta%TAU)+TAU)%TAU*180/Math.PI)%360,t=Math.round(st.phi*180/Math.PI);
 $('sRot').value=r;$('oRot').textContent=r+'°';$('sTilt').value=t;$('oTilt').textContent=t+'°';
}
let explT=0;
function updateExplode(){explT+=((explode?1:0)-explT)*.12;
 for(const k in comps)comps[k].group.position.y=explT*(k==='U1'||k==='J1'?26:18);}

/* ===== Label ber-garis ===== */
const v3=new THREE.Vector3(),v4=new THREE.Vector3();
function updateChips(){
 const below=camera.position.y<0,w=stage.clientWidth,h=stage.clientHeight;
 for(const k in comps){
  const e=chips[k],ln=lns[k],dt=dots[k],c=comps[k];
  if(!chipsOn||below){e.style.display=ln.style.display=dt.style.display='none';continue}
  const dy=c.group.position.y;
  v3.copy(c.lp);v3.y+=dy;model.localToWorld(v3);v3.project(camera);
  v4.copy(c.lp).add(c.off);v4.y+=dy;model.localToWorld(v4);v4.project(camera);
  if(v3.z>1||v4.z>1){e.style.display=ln.style.display=dt.style.display='none';continue}
  const ax=(v3.x*.5+.5)*w,ay=(-v3.y*.5+.5)*h,lx=(v4.x*.5+.5)*w,ly=(-v4.y*.5+.5)*h;
  e.style.display='block';ln.style.display=dt.style.display='';
  e.style.transform=`translate(${lx}px,${ly}px) translate(-50%,-50%)`;
  ln.setAttribute('x1',lx);ln.setAttribute('y1',ly);ln.setAttribute('x2',ax);ln.setAttribute('y2',ay);
  dt.setAttribute('cx',ax);dt.setAttribute('cy',ay);
  if(selKey===k&&!popFixed&&pop.style.display==='block')placePop(lx,ly,16);
 }
 if(below&&selKey){clearAll()}
}

/* ===== Kamera AR (overlay, tanpa marker) ===== */
const cam=$('cam');let camStream=null;
const msg=$('msg');
function note(text,ok){msg.textContent=text;msg.className=ok?'ok':'';msg.style.display='block';clearTimeout(note._t);note._t=setTimeout(()=>msg.style.display='none',9000)}
async function toggleAR(){
 if(camStream){camStream.getTracks().forEach(t=>t.stop());camStream=null;cam.style.display='none';stage.classList.remove('ar');setBtn('bAR',false);$('bAR').textContent='Kamera AR';return}
 if(!navigator.mediaDevices||!navigator.mediaDevices.getUserMedia){note('Kamera tidak tersedia di tampilan ini. Buka file HTML lewat HTTPS (GitHub Pages, Netlify, dll.) langsung di browser.');return}
 try{
  camStream=await navigator.mediaDevices.getUserMedia({video:{facingMode:{ideal:'environment'},width:{ideal:1280},height:{ideal:720}},audio:false});
  cam.srcObject=camStream;await cam.play();cam.style.display='block';stage.classList.add('ar');setBtn('bAR',true);$('bAR').textContent='Tutup kamera';
  goal.dist=190;note('Mode AR aktif: arahkan kamera ke meja, lalu seret / cubit untuk menempatkan PCB. Ketuk label untuk info singkat.',true);
 }catch(err){camStream=null;note('Kamera diblokir atau ditolak ('+(err&&err.name||'error')+'). Di pratinjau tertanam kamera biasanya dikunci: buka file HTML ini dari hosting HTTPS milikmu, lalu izinkan kamera.')}
}
$('bAR').onclick=toggleAR;


/* ===== Jendela "Tentang rangkaian" ===== */
const ABOUT={
 'Tentang':`<p>Ini adalah rangkaian <b>pendeteksi barang berbasis LDR</b>. Rangkaian memakai sensor cahaya (LDR), IC pembanding 8 pin (U1), empat resistor, dan satu LED sebagai indikator, dengan catu daya DC dari terminal block.</p>
 <div class="box">Idenya sederhana: berkas cahaya diarahkan ke LDR. Ketika ada barang yang lewat dan menghalangi cahaya itu, rangkaian mengubah status LED.</div>
 <h4>Komponen utama</h4>
 <ul><li><b>LDR1</b>: sensor cahaya</li><li><b>U1</b>: IC komparator (pola cocok LM358/LM393)</li><li><b>R1, R3, R4</b>: 10 kΩ, <b>R2</b>: 220 Ω</li><li><b>D1</b>: LED biru indikator</li><li><b>Terminal block</b>: input daya + dan −</li></ul>`,
 'Fungsi':`<p>Rangkaian terdiri dari lima blok yang masing-masing punya tugas.</p>
 <ul><li><b>Sensor cahaya (LDR1 + R1).</b> Mengubah banyaknya cahaya menjadi tegangan lewat pembagi tegangan, lalu masuk ke pin 2 U1.</li>
 <li><b>Tegangan acuan (R3 + R4).</b> Dua resistor 10 kΩ menghasilkan tegangan sekitar setengah VCC sebagai batas (ambang) ke pin 3 U1.</li>
 <li><b>Pembanding (U1).</b> Membandingkan tegangan sensor dengan acuan, lalu menaikkan atau menurunkan output di pin 1.</li>
 <li><b>Indikator (R2 + D1).</b> R2 (220 Ω) membatasi arus, D1 menampilkan hasil deteksi.</li>
 <li><b>Catu daya (terminal block).</b> Memasukkan tegangan + dan − ke seluruh rangkaian.</li></ul>`,
 'Manfaat':`<ul><li><b>Deteksi tanpa sentuhan.</b> Keberadaan barang diketahui dari cahaya yang terhalang, tanpa kontak fisik.</li>
 <li><b>Sederhana dan murah.</b> Hanya beberapa komponen umum, mudah dibuat di PCB sederhana.</li>
 <li><b>Bahan belajar elektronika.</b> Mengajarkan pembagi tegangan, sensor LDR, dan komparator.</li>
 <li><b>Mudah dikembangkan.</b> Output bisa dipakai untuk buzzer, penghitung barang, atau saklar otomatis.</li>
 <li><b>Sensitivitas bisa disetel.</b> Nilai R3/R4 menggeser batas terang–gelap (misalnya diganti trimpot).</li></ul>
 <p>Contoh pemakaian: penanda ada barang di rak atau pintu, penghitung benda di jalur sederhana, alarm ringan, dan alat peraga praktikum.</p>`,
 'Cara kerja':`<ol><li>Cahaya mengenai LDR1. Terang membuat hambatan LDR kecil sehingga tegangan di titik sensor (pin 2) <b>rendah</b>.</li>
 <li>R3 dan R4 menjaga tegangan acuan di pin 3 tetap sekitar setengah VCC.</li>
 <li>Jika tegangan sensor di bawah acuan, output U1 (pin 1) menjadi <b>tinggi</b>, arus lewat R2 dan D1, sehingga <b>LED menyala</b>.</li>
 <li>Ketika barang menghalangi cahaya, hambatan LDR membesar, tegangan sensor naik melewati acuan, output turun, dan <b>LED mati</b>.</li></ol>
 <div class="box">Ringkas: cahaya terang → LED menyala. Cahaya terhalang barang → LED mati.</div>
 <p class="warn">Catatan: penjelasan ini disusun dari pembacaan video PCB. Tipe IC dan nilai resistor mengikuti dugaan terbaik, jadi cocokkan dengan skematik aslimu. Gunakan sumber cahaya terarah agar perubahan cahaya ruangan tidak mengganggu deteksi.</p>`
};
const abTabs=$('abTabs'),abBody=$('abBody'),about=$('about');
function abShow(name){[...abTabs.children].forEach(b=>b.classList.toggle('on',b.textContent===name));abBody.innerHTML=ABOUT[name];abBody.scrollTop=0}
for(const k of Object.keys(ABOUT)){const b=document.createElement('button');b.textContent=k;b.onclick=()=>abShow(k);abTabs.appendChild(b)}
function abOpen(on){about.classList.toggle('show',on);setBtn('bAbout',on);if(on){abShow('Tentang');$('abX').focus()}}
$('bAbout').onclick=()=>abOpen(!about.classList.contains('show'));
$('abX').onclick=()=>abOpen(false);
about.addEventListener('pointerdown',e=>{if(e.target===about)abOpen(false)});
addEventListener('keydown',e=>{if(e.key==='Escape')abOpen(false)});

/* ===== Loop ===== */
function resize(){const w=stage.clientWidth,h=stage.clientHeight;if(!w||!h)return;renderer.setSize(w,h,false);camera.aspect=w/h;camera.updateProjectionMatrix()}
new ResizeObserver(resize).observe(stage);addEventListener('resize',resize);resize();
function loop(){
 animateCam();applyCam();updateExplode();updateChips();syncSliders();
 renderer.render(scene,camera);
}
renderer.setAnimationLoop(loop);
window.__ar={st,goal,selectComp,selectNet,comps};
</script>
</body>
</html>
