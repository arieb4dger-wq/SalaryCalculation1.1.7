<!DOCTYPE html>
<html lang="id"><head><meta http-equiv="Cache-Control" content="no-cache, must-revalidate"><meta name="build" content="1.7.0-r17"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,maximum-scale=1"><meta name="apple-mobile-web-app-capable" content="yes"><meta name="theme-color" content="#4a6678"><title>Salary Calculation Rev 1.7.0</title><style id="bootcss">html{background:#f5f6f6}@media(prefers-color-scheme:dark){html:not([data-theme=light]){background:#0e1114}}html[data-theme=dark]{background:#0e1114}#boot{position:fixed;inset:0;display:grid;place-items:center}#boot i{width:52px;height:52px;border-radius:16px;display:grid;place-items:center;color:#fff;font:800 18px system-ui,sans-serif;font-style:normal;background:linear-gradient(135deg,#56707f,#6b7f8c);animation:bp .9s ease-in-out infinite alternate}@keyframes bp{to{opacity:.5;transform:scale(.92)}}</style><script>try{var t=localStorage.getItem("sc_theme");if(t)document.documentElement.setAttribute("data-theme",t)}catch(e){}</script></head><body><div id="boot"><i>Rp</i></div>
<script type="text/plain" id="src-id"><!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,maximum-scale=1"><meta name="apple-mobile-web-app-capable" content="yes"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-status-bar-style" content="default"><meta name="theme-color" content="#4a6678">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin><link href="https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,400;9..40,500;9..40,600;9..40,700&display=swap" rel="stylesheet"><title>Salary Calculation Rev 1.7.0</title>

<style>
:root{--card:#fff;--bg:#f5f6f6;--ink:#2a2e32;--onink:#fff;--hov:#000;--mut:#6a7279;--line:#e3e5e6;--acc:#4a6678;--soft:#f0f3f4;--soft2:#fafbfb;--track:#eef0f1;--good:#3d6b4f;--bad:#9a4a4a;--warn:#b36b3c;--warn2:#9a6b3a;--goodbg:#e8f0ea;--warnbg:#f6ece1;--goodbg2:#f4f8f5;--warnbg2:#fbf6f1;--badbg2:#faf3f3;--goodbd:#d3e2d8;--warnbd:#ead9c9;--badbd:#e7d2d2;--calon:#e6edf1;--cgross:#cfd8de;--cnet:#9fb3c0;--ctax:#39424a;--ccut:#66707a;--cloan:#929ba3;--ccc:#b4bcc3;--coth:#d4d9dd;--cot:#c9d3d9;--sun:#c9b79a;--shadow:rgba(42,46,50,.10);--g1:#56707f;--g2:#6b7f8c;--grad:linear-gradient(135deg,var(--g1),var(--g2));--hero:linear-gradient(125deg,#586f7d 0%,#66798a 58%,#7a8794 100%);--font:"DM Sans","Helvetica Neue",Helvetica,"Segoe UI",system-ui,-apple-system,Roboto,Arial,sans-serif;color-scheme:light}
*{box-sizing:border-box}
body{margin:0;font:13px/1.5 var(--font);background:var(--bg);color:var(--ink);-webkit-print-color-adjust:exact;print-color-adjust:exact}
:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
.app{display:grid;grid-template-columns:clamp(330px,24vw,460px) minmax(0,1fr);gap:32px;padding:32px;align-items:start}
.main{display:grid;gap:20px;min-width:0}
.panel{background:var(--card);border:1px solid var(--line);padding:26px 24px 24px;position:sticky;top:16px;max-height:calc(100vh - 74px);overflow:auto}
.brand{margin-bottom:20px}.brand b{display:block;font-size:20px;font-weight:300;letter-spacing:.2px}.brand span{color:var(--mut);font-size:12px}
.tb{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.b{font:500 12px var(--font);padding:10px 8px;border:1px solid var(--line);background:var(--card);color:var(--ink);cursor:pointer;border-radius:2px;transition:border-color .15s,background .15s}
.b:hover{border-color:var(--ink)}.sav{background:var(--ink);border-color:var(--ink);color:var(--onink)}.sav:hover{background:var(--hov)}.del{color:var(--bad)}.del:hover{border-color:var(--bad)}
#savemsg{min-height:20px;margin:8px 0 0;font-size:12px;color:var(--mut)}
.panel h3,.panel .sh{margin:24px 0 12px;padding-bottom:6px;border-bottom:1px solid var(--line);font-size:13px;font-weight:600}
.g{display:grid;grid-template-columns:1fr 1fr;gap:14px 16px}
label{display:flex;flex-direction:column;gap:2px;font-size:12px;color:var(--mut)}
input,select{font:inherit;font-size:13px;color:var(--ink);padding:5px 0;border:0;border-bottom:1px solid var(--line);background:transparent;border-radius:0;width:100%}
input:focus,select:focus{outline:0;border-bottom-color:var(--acc)}
input::placeholder{color:#a9b0b6}
input[type=number]{-moz-appearance:textfield}input::-webkit-inner-spin-button,input::-webkit-outer-spin-button{-webkit-appearance:none;margin:0}
input[readonly]{color:var(--acc);font-weight:600}
.rp{position:relative;display:block}.rp::before{content:'Rp';position:absolute;left:0;top:50%;transform:translateY(-50%);color:var(--mut);font-size:12px;pointer-events:none}.rp input{padding-left:24px}
.tsw{max-height:340px;overflow:auto;border:1px solid var(--line)}
.ts{width:100%;border-collapse:collapse;font-size:11px}.ts th{position:sticky;top:0;z-index:1;background:var(--soft);color:var(--mut);padding:5px 2px;font-weight:500}
.ts td{border-bottom:1px solid var(--line);padding:0;text-align:center}.ts td:first-child{color:var(--mut);width:28px}
.ts input{padding:4px 2px;text-align:center;border:0}.ts input:focus{background:var(--soft)}
.ts td.c{color:var(--acc);padding:0 3px;background:var(--soft2)}
.panel .note{font-size:11px;color:var(--mut);margin:14px 0 0}.panel .note a{color:var(--acc)}
.kpi{display:grid;grid-template-columns:repeat(4,1fr);background:var(--card);border:1px solid var(--line)}
.kpi>div{padding:14px 18px;border-left:1px solid var(--line);min-width:0}.kpi>div:first-child{border-left:0}
.kpi small{display:block;color:var(--mut);font-size:12px}.kpi b{display:block;font-size:19px;font-weight:300;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.kpi .hl b{color:var(--acc);font-weight:500}
.slip{background:var(--card);width:100%;min-height:297mm;margin:0;padding:16mm 16mm 12mm;border:1px solid var(--line)}
.kop{padding-bottom:12px;border-bottom:1px solid var(--ink)}.kop b{font-size:20px;font-weight:300;letter-spacing:.2px}
.slip h2,.bill h2{margin:22px 0 12px;font-size:24px;font-weight:300;letter-spacing:.2px}
.id{width:100%;margin-bottom:22px;border-collapse:collapse}.id td{padding:5px 0;border-bottom:1px solid var(--line)}.id td:nth-child(odd){width:20%;color:var(--mut)}.id td:nth-child(even){font-weight:500}
.two,.tot{display:grid;grid-template-columns:1fr 1fr;gap:28px}
.two h4{margin:0 0 4px;padding-bottom:6px;border-bottom:1px solid var(--ink);font-size:14px;font-weight:600}
.row{display:flex;justify-content:space-between;gap:10px;padding:6px 0;border-bottom:1px solid var(--line)}
.row span:last-child{white-space:nowrap;font-variant-numeric:tabular-nums}
.tot{margin-top:6px}.tot>div{display:flex;justify-content:space-between;gap:8px;padding:8px 0;font-weight:600}
.net{margin-top:20px;display:flex;justify-content:space-between;align-items:baseline;gap:12px;padding:16px 20px;background:var(--soft);border-left:3px solid var(--acc)}
.net span:first-child{font-size:15px;color:var(--mut)}.net span:last-child{font-size:28px;font-weight:300;white-space:nowrap;font-variant-numeric:tabular-nums}
.ot{width:100%;border-collapse:collapse;margin-top:26px;font-size:12px}.ot th,.ot td{border-bottom:1px solid var(--line);padding:6px 4px;text-align:center;font-variant-numeric:tabular-nums}
.ot th{color:var(--mut);font-weight:500;border-bottom-color:var(--ink)}.ot td:first-child,.ot th:first-child{text-align:left}.ot td:first-child{color:var(--mut)}
.sig{display:grid;grid-template-columns:1fr 1fr;gap:60px;margin-top:30px;text-align:center;color:var(--mut)}.sig div{height:100px}
.slip .note{font-size:10px;color:#a3a9ae;margin-top:16px;text-align:center}
@media screen{.fin{background:var(--card);border:1px solid var(--line);padding:24px}}
.fin h3{margin:28px 0 12px;padding-bottom:6px;border-bottom:1px solid var(--line);font-size:13px;font-weight:600}.fin h3:first-child{margin-top:0}
.sgrow{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:6px 0;border-bottom:1px solid var(--line)}.sgrow>span:first-child{color:var(--mut)}
.sgrow .rp{width:190px}.sgrow .rp input{text-align:right}.sgrow b{font-weight:500;font-variant-numeric:tabular-nums}
.sgrow:not(.res){padding-right:40px}.sgrow.res{border:0;margin-top:12px;padding:16px 20px;background:var(--soft);border-left:3px solid var(--acc)}.sgrow.res b{font-size:30px;font-weight:300}
.ch,.cr{display:grid;grid-template-columns:1.5fr 1fr 150px 28px;gap:12px;align-items:center}.ch{color:var(--mut);font-size:11.5px}.cr{padding:2px 0}
.ur{display:grid;grid-template-columns:1.5fr 1fr 28px;gap:12px;align-items:center;padding:2px 0}
.x{border:0;background:none;color:var(--mut);cursor:pointer;font-size:14px;padding:0}.x:hover{color:var(--bad)}
.add{margin-top:12px;width:auto;padding:8px 14px}
.proj{display:grid;grid-template-columns:repeat(8,1fr);margin-top:18px;border:1px solid var(--line)}.proj div{padding:8px;border-left:1px solid var(--line);min-width:0}.proj div:first-child{border-left:0;background:var(--soft)}
.proj small{display:block;color:var(--mut);font-size:11px}.proj b{display:block;font-weight:500;font-size:12px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.cards{display:grid;grid-template-columns:1fr 1fr;gap:28px}.cname{font-weight:600;margin-bottom:8px}
.ctot{display:flex;justify-content:space-between;margin-top:10px;padding-top:10px;border-top:1px solid var(--ink);font-weight:600}
.sgrow>input{flex:1;color:var(--mut)}.sgrow>input:focus,.er .en:focus{color:var(--ink)}
.er{display:grid;grid-template-columns:1fr 190px 28px;gap:12px;align-items:center;padding:2px 0;border-bottom:1px solid var(--line)}.er .en{color:var(--mut)}.er .rp input{text-align:right}
.pr{display:grid;grid-template-columns:1fr 1fr 24px;gap:10px;align-items:center;padding:3px 0}.pr .rp input{text-align:right}
#cuts:empty::before,#lns:empty::before{content:'Belum ada data. Klik tombol di bawah untuk menambahkan.';color:var(--mut);font-size:12px;display:block;padding:2px 0 4px}
.fin .note{font-size:11px;color:var(--mut);margin:10px 0 0}
@media(max-width:700px){.cards{grid-template-columns:1fr}.proj{grid-template-columns:repeat(4,1fr)}.proj div:nth-child(5){border-left:0}.proj div:nth-child(n+5){border-top:1px solid var(--line)}.ch{display:none}.cr{grid-template-columns:1fr 1fr 28px}.cr .cm{grid-column:1/3}.sgrow .rp{width:140px}}
@media(max-width:700px){.er{grid-template-columns:1fr 130px 28px}}
@media(max-width:900px){.app{grid-template-columns:1fr;padding:12px;gap:16px}.panel{position:static;max-height:none}}
@media(max-width:700px){.kpi{grid-template-columns:1fr 1fr}.kpi>div:nth-child(3){border-left:0}.kpi>div:nth-child(n+3){border-top:1px solid var(--line)}}
@media(max-width:560px){.two,.tot{grid-template-columns:1fr;gap:14px}.net span:last-child{font-size:24px}.slip{padding:20px 14px}}
@media(min-width:1800px){.main{grid-template-columns:minmax(0,1.15fr) minmax(0,1fr);align-items:start}.kpi,.flow{grid-column:1/-1}}
.bill{display:none}.bill .sec{margin:22px 0 4px;padding-bottom:6px;border-bottom:1px solid var(--ink);font-size:13px;font-weight:600}.row{break-inside:avoid}.two.wide{grid-template-columns:1fr;row-gap:14px}
.kpi{position:sticky;top:0;z-index:5;box-shadow:0 10px 0 var(--bg)}
.flow{background:var(--card);border:1px solid var(--line);padding:16px 20px}.fh{display:flex;justify-content:space-between;align-items:baseline;gap:12px;margin-bottom:10px}.fh b{font-size:13px;font-weight:600}.fh small{color:var(--mut);font-size:12px}
.fbar{display:flex;height:12px;background:var(--soft);overflow:hidden}.fbar i{display:block;min-width:2px;transition:width .35s ease}
.fleg{display:flex;flex-wrap:wrap;gap:6px 18px;margin-top:12px;font-size:12px;color:var(--mut)}.fleg u,.calleg u{display:inline-block;width:9px;height:9px;margin-right:6px;text-decoration:none}.fleg b{color:var(--ink);font-weight:500;font-variant-numeric:tabular-nums}.fleg em{font-style:normal;opacity:.7}
.calh{margin:22px 0 8px;padding-bottom:6px;border-bottom:1px solid var(--ink);font-size:13px;font-weight:600}
.cal{display:grid;grid-template-columns:repeat(16,1fr);gap:3px}.d{display:flex;flex-direction:column;justify-content:space-between;aspect-ratio:1.3;padding:2px 3px;border:1px solid var(--line);font-size:.8em}
.d small{font-size:.8em;line-height:1;color:var(--mut)}.d b{align-self:flex-end;font-weight:500;font-size:1.1em;line-height:1}
.c-on{background:var(--calon);border-color:var(--calon)}.c-ot{background:#a9c0cd;border-color:#a9c0cd}.c-off{background:var(--acc);border-color:var(--acc)}.d.c-off,.d.c-off small{color:var(--onink)}
.calleg{display:flex;gap:16px;margin-top:8px;font-size:.8em;color:var(--mut)}
.pb{display:flex;align-items:flex-end;height:36px;margin-bottom:6px}.pb i{display:block;width:42%;min-height:2px;background:var(--cgross)}.proj div:first-child .pb i{background:var(--acc)}
body{padding-bottom:50px}
.tabs{position:fixed;left:0;right:0;bottom:0;z-index:30;display:flex;align-items:stretch;height:42px;background:var(--card);border-top:1px solid var(--line);overflow-x:auto}
.tab{flex:none;display:flex;align-items:center;gap:8px;padding:0 16px;border:0;border-right:1px solid var(--line);background:var(--soft2);color:var(--mut);font:500 12px var(--font);cursor:pointer;white-space:nowrap}
.tab:hover{color:var(--ink)}.tab.on{background:var(--card);color:var(--ink);box-shadow:inset 0 2px 0 var(--acc)}.tab.tabsum{font-weight:600}.tab.add{color:var(--acc)}
.tx{color:var(--mut);padding:0 2px}.tx:hover{color:var(--bad)}
#summary{display:none;padding:32px}body.sumv #summary{display:block}body.sumv .app{display:none}
.sumwrap{background:var(--card);border:1px solid var(--line);padding:28px}
.sumh{display:flex;justify-content:space-between;align-items:flex-end;gap:16px;flex-wrap:wrap}.sumh h2{margin:0;font-size:24px;font-weight:300}.sumh p{margin:4px 0 0;color:var(--mut)}.sumbtn{display:flex;gap:8px}
.sumleg{display:flex;gap:18px;margin:22px 0 8px;font-size:12px;color:var(--mut)}.sumleg u{display:inline-block;width:9px;height:9px;margin-right:6px;text-decoration:none}
.bn{background:var(--cgross)}.bl{background:var(--acc)}
.sumchart{display:flex;gap:18px;align-items:flex-end;overflow-x:auto;padding:8px 4px 4px;border-bottom:1px solid var(--line)}
.sc{flex:none;display:flex;flex-direction:column;align-items:center;gap:6px;cursor:pointer;min-width:46px}.bars{display:flex;align-items:flex-end;gap:3px;height:124px}.bars i{display:block;width:16px}.sc small{color:var(--mut);font-size:11px}.sc:hover small{color:var(--ink)}
.sumscroll{overflow-x:auto;margin-top:18px}.sumtab{width:100%;border-collapse:collapse;font-size:13px;font-variant-numeric:tabular-nums}
.sumtab th{text-align:right;color:var(--mut);font-weight:500;font-size:12px;padding:8px 10px;border-bottom:1px solid var(--ink);white-space:nowrap}.sumtab th:first-child,.sumtab td:first-child{text-align:left}
.sumtab td{padding:9px 10px;text-align:right;border-bottom:1px solid var(--line);white-space:nowrap}.sumtab tbody tr{cursor:pointer}.sumtab tbody tr:hover{background:var(--soft)}
.sumtab .sl{font-weight:600;color:var(--acc)}.sumtab .neg{color:var(--bad)}.sumtab tfoot td{font-weight:600;border-bottom:0;background:var(--soft2)}
.sumwrap .note{font-size:11px;color:var(--mut);margin:16px 0 0}
@media(max-width:900px){#summary{padding:12px}.sumwrap{padding:16px}}
.kpi em{display:block;font-style:normal;font-size:12px;color:var(--mut);margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ytdl{display:flex;flex-wrap:wrap;gap:2px 18px;margin-top:8px;font-size:.85em;color:var(--mut)}.ytdl:empty{display:none}.ytdl b{color:var(--ink);font-weight:600}.ytdl i{font-style:normal;color:var(--ink);font-variant-numeric:tabular-nums}
.rg{display:grid;grid-template-columns:1fr 1fr;gap:0 24px}.warn{margin-top:6px;font-size:.85em;color:var(--bad)}
.yh{margin:28px 0 6px;font-size:15px;font-weight:600}.sumnote{font-size:12px;color:var(--mut);margin:6px 0 0}
.sumtab th[colspan]{text-align:center;border-bottom:1px solid var(--line)}.sumtab th.ytd,.sumtab td.ytd{border-left:1px solid var(--line)}
.sh{list-style:none;cursor:pointer;display:flex;justify-content:space-between;align-items:center}.sh::-webkit-details-marker{display:none}.sh::after{content:'−';color:var(--mut);font-weight:400}details:not([open])>.sh::after{content:'+'}
.hint{background:var(--card);border:1px solid var(--line);border-left:3px solid var(--acc);padding:14px 20px}.hint b{display:block;margin-bottom:6px}.hint ol{margin:0;padding-left:18px;color:var(--mut)}
.pills{display:flex;gap:8px;margin:22px 0 4px;flex-wrap:wrap}.pill{border:1px solid var(--line);background:var(--card);color:var(--mut);padding:6px 14px;font:500 12px var(--font);cursor:pointer}.pill.on{background:var(--ink);border-color:var(--ink);color:var(--onink)}
.acards{display:grid;grid-template-columns:repeat(5,1fr);border:1px solid var(--line);margin-top:16px}.acards>div{padding:14px 16px;border-left:1px solid var(--line);min-width:0}.acards>div:first-child{border-left:0}
.acards small{display:block;color:var(--mut);font-size:12px}.acards b{display:block;font-size:19px;font-weight:300;white-space:nowrap}.acards em{display:block;font-style:normal;font-size:12px;color:var(--mut)}.acards .hl b{color:var(--acc);font-weight:500}
.ah{margin:26px 0 8px;padding-bottom:6px;border-bottom:1px solid var(--line);font-size:13px;font-weight:600}
.agrid{display:grid;grid-template-columns:1.6fr 1fr;gap:28px;align-items:start}.agrid svg{width:100%;height:auto}
.ins{margin:0;padding:0;list-style:none}.ins li{padding:8px 0;border-bottom:1px solid var(--line);line-height:1.5}
.tleg{display:flex;gap:18px;font-size:12px;color:var(--mut);margin-bottom:4px}.tleg u{display:inline-block;width:9px;height:9px;margin-right:6px;text-decoration:none}
@media(max-width:900px){.acards{grid-template-columns:1fr 1fr}.agrid{grid-template-columns:1fr}}
.tbar{height:6px;background:var(--soft);margin:6px 0 2px}.tbar.big{height:10px;margin:8px 0 4px}.tbar i{display:block;height:100%;width:0;background:var(--acc);transition:width .3s}
.bkbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;background:var(--card);border:1px solid var(--line);border-left:3px solid var(--warn);padding:10px 16px}.bkbar .b{margin-left:8px}
.acards.a4{grid-template-columns:repeat(4,1fr)}
@media(max-width:900px){.acards.a4{grid-template-columns:1fr 1fr}}
.until{display:block;margin-top:1px;color:var(--mut);font-size:.72em;line-height:1.15;font-weight:400}.cardh{padding:8px 0 2px;font-weight:600;color:var(--acc)}
@page{size:A4 landscape;margin:0}
@media print{.cal{gap:2px}.slip h2{margin:12px 0 8px}.slip .id{margin-bottom:14px}.slip .net{margin-top:12px}.slip .ot{margin-top:12px}.slip .calh{margin:14px 0 6px}.slip .sig{margin-top:14px}.slip .sig div{height:62px}.slip .note{margin-top:8px}.bill .row{padding:4px 9px}.bill .sec{margin:16px 0 4px}.bill .net{margin-top:14px}.bill .note{margin-top:8px}body{background:var(--card);padding:0}.no-print{display:none!important}.app{display:block;padding:0;max-width:none}.main{display:flex;align-items:flex-start;width:297mm}.slip,.bill{zoom:.7071;font-size:14px;flex:none;width:209mm;max-width:none;margin:0;border:0}.slip{height:295mm;min-height:0;overflow:hidden}.bill{display:block;padding:14mm 16mm 8mm;min-height:295mm;height:auto;overflow:visible;border-left:1px dashed #c9cdd0}}

/* ===== Annual Dashboard ===== */
#ana{display:none}
.dash{display:grid;gap:20px;margin-top:26px}
.dhero{display:grid;grid-template-columns:minmax(0,1.35fr) auto;align-items:end;gap:24px;padding:30px 32px;background:var(--card);border:1px solid var(--line);border-radius:22px}
.dhero h2{margin:0;font-size:34px;font-weight:300;letter-spacing:-.2px}
.dhero p{margin:8px 0 0;color:var(--mut);font-size:13px;max-width:640px}
.dhero .badge{display:inline-flex;align-items:center;gap:8px;padding:8px 15px;border:1px solid var(--line);border-radius:999px;background:var(--soft);color:var(--mut);font-size:12px;font-weight:500;white-space:nowrap}
.dhero .badge i{width:8px;height:8px;border-radius:50%;background:var(--acc)}
.dkpis{display:grid;grid-template-columns:repeat(6,1fr);gap:14px}
.dkpi{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:20px;min-width:0;box-shadow:0 1px 3px rgba(42,46,50,.05)}
.dkpi small{display:block;color:var(--mut);font-size:12px}
.dkpi b{display:block;margin-top:8px;font-size:24px;font-weight:300;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-variant-numeric:tabular-nums}
.dkpi em{display:block;font-style:normal;margin-top:5px;font-size:11.5px;color:var(--mut);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.dkpi .chip{display:inline-flex;margin-top:11px;padding:4px 11px;border-radius:999px;background:var(--soft);color:var(--acc);font-size:11px;font-weight:600}
.dkpi .chip.good{color:var(--good)}.dkpi .chip.bad{color:var(--bad)}.dkpi .chip.warn{color:var(--warn)}
.dkpi .kh{display:flex;align-items:center;gap:9px}.dkpi .kic{width:26px;height:26px;border-radius:50%;background:var(--soft);display:grid;place-items:center;font-size:12px;font-weight:600;flex:none}
.dkpi b{margin-top:12px;font-size:22px}
.dkpi .tr{display:block;margin-top:6px;font-size:11.5px;font-weight:600;white-space:nowrap}.dkpi .tr em{display:inline;margin:0;font-weight:400;color:var(--mut);font-size:11px}
.dkpi .tr.good{color:var(--good)}.dkpi .tr.bad{color:var(--bad)}.dkpi .tr.flat{color:var(--mut);font-weight:400}
.spk{position:relative;height:34px;margin:12px 0 4px}.spk svg{width:100%;height:100%;display:block;overflow:visible}
.spk .dot{position:absolute;width:8px;height:8px;border-radius:50%;background:var(--card);border:2px solid;transform:translate(-50%,-50%)}
.spk.one{border-bottom:1px dashed var(--line)}
.dkpi{transition:transform .15s,box-shadow .15s}.dkpi:hover{transform:translateY(-2px);box-shadow:0 6px 16px rgba(42,46,50,.08)}
@media print{.dkpi{transition:none}.dkpi:hover{transform:none}}
.dkpi.hl{background:linear-gradient(180deg,var(--card),var(--soft2))}
.dkpi.hl b{font-size:22px;color:var(--acc);font-weight:400}
.dgrid{display:grid;grid-template-columns:minmax(0,1.8fr) minmax(0,1fr);gap:20px;align-items:stretch}
.dgrid3{display:grid;grid-template-columns:minmax(0,1.35fr) minmax(0,1fr) minmax(0,1.15fr);gap:20px;align-items:stretch}
.dcard{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:24px;box-shadow:0 1px 3px rgba(42,46,50,.05);min-width:0;display:flex;flex-direction:column}
.dcard h3{margin:0 0 5px;font-size:16px;font-weight:600}
.dcard .sub{margin:0 0 18px;color:var(--mut);font-size:12px}
.dchart{width:100%;height:auto;display:block;flex:1}
.dlegend{display:flex;flex-wrap:wrap;gap:8px 18px;margin-top:16px;font-size:12px;color:var(--mut)}
.dlegend u{display:inline-block;width:10px;height:10px;margin-right:7px;border-radius:3px;text-decoration:none}
.dlegend b{color:var(--ink);font-weight:500;font-variant-numeric:tabular-nums}
.alloc{display:grid;grid-template-columns:170px minmax(0,1fr);gap:22px;align-items:center;flex:1}
.donut{width:170px;height:170px}
.donutcenter{font:300 20px var(--font);fill:var(--ink)}
.donutlabel{font:500 10.5px var(--font);fill:var(--mut)}
.dlist{display:grid;gap:10px}
.dlistrow{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:12px;align-items:center;padding:10px 0;border-bottom:1px solid var(--line);font-size:12.5px}
.dlistrow:last-child{border-bottom:0}
.dlistrow span:first-child{color:var(--mut)}
.dlistrow b{font-weight:500;font-variant-numeric:tabular-nums;white-space:nowrap}
.dlistrow b em{font-style:normal;opacity:.65;font-weight:400}
.dlistrow b.neg{color:var(--bad)}
.dprogress{height:12px;border-radius:999px;background:var(--soft);overflow:hidden;margin:12px 0 16px}
.dprogress i{display:block;height:100%;border-radius:999px;background:var(--acc);transition:width .4s ease}
.dprogress.good i{background:var(--good)}
.dprogress.bad i{background:var(--bad)}
.dbars{display:grid;gap:12px;flex:1;align-content:start}
.dbar{display:grid;grid-template-columns:52px minmax(0,1fr) 116px;gap:12px;align-items:center;font-size:12px}
.dbar .m{color:var(--mut);font-weight:500}
.dbar .track{height:9px;border-radius:999px;background:var(--soft);overflow:hidden}
.dbar .track i{display:block;height:100%;border-radius:999px;background:var(--acc);transition:width .35s ease}
.dbar .v{text-align:right;font-variant-numeric:tabular-nums;font-weight:500}
.dbar .v.neg{color:var(--bad)}
.dins{margin:0;padding:0;list-style:none;display:grid;gap:12px;flex:1;align-content:start}
.dins li{display:flex;gap:13px;align-items:flex-start;padding:14px 16px;border:1px solid var(--line);border-radius:16px;background:var(--soft2);font-size:12.5px;line-height:1.6}
.dins li.good{border-color:var(--goodbd);background:var(--goodbg2)}
.dins li.warn{border-color:var(--warnbd);background:var(--warnbg2)}
.dins li.bad{border-color:var(--badbd);background:var(--badbg2)}
.dins li .ic{flex:none;width:30px;height:30px;border-radius:50%;display:grid;place-items:center;background:var(--card);border:1px solid var(--line);font-size:13px;color:var(--acc)}
.dins li.good .ic{color:var(--good);border-color:var(--goodbd)}
.dins li.warn .ic{color:var(--warn);border-color:var(--warnbd)}
.dins li.bad .ic{color:var(--bad);border-color:var(--badbd)}
.dins li p{margin:0}
.dins b{font-weight:600}
.dins .k{display:block;margin-top:4px;font-size:11.5px;color:var(--mut)}
.dfoot{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.dfoot>div{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:18px 20px}
.dfoot small{display:block;color:var(--mut);font-size:12px}
.dfoot b{display:block;margin-top:7px;font-size:20px;font-weight:300;font-variant-numeric:tabular-nums}
.dfoot em{display:block;font-style:normal;margin-top:4px;font-size:11.5px;color:var(--mut)}
@media(max-width:1300px){.dkpis{grid-template-columns:repeat(3,1fr)}.dgrid,.dgrid3{grid-template-columns:1fr}.dfoot{grid-template-columns:1fr 1fr}.dhero{grid-template-columns:1fr}}
/* Tujuan Tabungan ring */
.ringw{position:relative;width:140px;height:140px;flex:none}.ringw svg{width:100%;height:100%}
.rmid{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center}.rmid b{font-size:24px;font-weight:300}.rmid small{color:var(--mut);font-size:11px}
.goal{display:flex;align-items:center;gap:24px;flex-wrap:wrap;flex:1}.gtxt{display:grid;gap:13px;min-width:0}.gtxt small{display:block;color:var(--mut);font-size:12px}.gtxt b{font-weight:500;font-size:15px;font-variant-numeric:tabular-nums}.gtxt b.neg{color:var(--bad)}
/* Wawasan Utama: ringkas dan proporsional */
.dins{gap:8px}.dins li{gap:10px;padding:9px 12px;border-radius:12px;font-size:12px;line-height:1.45}.dins li .ic{width:24px;height:24px;font-size:11px}.dins .k{margin-top:2px;font-size:11px}
@media(max-width:700px){.dkpis{grid-template-columns:1fr 1fr}.dfoot{grid-template-columns:1fr}.alloc{grid-template-columns:1fr}.donut{margin:0 auto}.dhero h2{font-size:27px}}


.dgrid3{align-items:stretch}
.dbars{flex:1;align-content:space-evenly;gap:8px}
.goal{justify-content:center;align-content:center}
.dins{flex:1;align-content:space-evenly;gap:10px}
.dins li{padding:12px 14px}

/* ===== iPhone / mobile ===== */
html{-webkit-text-size-adjust:100%;text-size-adjust:100%}
@media(max-width:700px){
 body{padding-bottom:calc(58px + env(safe-area-inset-bottom))}
 .app{padding:10px;gap:12px}
 .panel{padding:18px 16px}
 input,select,textarea{font-size:16px!important;min-height:36px}
 .ts input{font-size:14px!important;min-height:32px;padding:6px 1px}.ts{font-size:10px}.tsw{max-height:420px}
 .b{min-height:44px;font-size:14px}
 .tb{display:grid;grid-template-columns:1fr 1fr;gap:8px}.tb .b{width:100%}
 .g{grid-template-columns:1fr 1fr;gap:12px}
 .kpi{position:static;box-shadow:none;grid-template-columns:1fr 1fr}
 .kpi b{font-size:17px}.kpi em{white-space:normal}.flow .fh{flex-direction:column;align-items:flex-start;gap:4px}
 .slip,.bill{padding:18px 14px;min-height:0;overflow-x:auto}
 .slip .id,.bill .id{font-size:12px}.slip table.id td:nth-child(3){padding-left:8px}
 .ot{font-size:11px;min-width:0}.ot th,.ot td{padding:5px 3px}
 .cal{gap:2px}
 .sig{grid-template-columns:1fr 1fr;gap:10px}
 .bkbar{flex-direction:column;align-items:flex-start;gap:8px}
 .sgrow{flex-wrap:wrap;gap:6px}
 .fin{padding:16px 14px!important}
 .tabs{height:calc(50px + env(safe-area-inset-bottom));padding-bottom:env(safe-area-inset-bottom);-webkit-overflow-scrolling:touch}
 .tab{padding:0 18px;font-size:13px}
 #summary{padding:8px}.sumwrap{padding:12px}
 .sumh{flex-direction:column;align-items:flex-start;gap:12px}
 .sumbtn{display:grid;grid-template-columns:1fr 1fr;gap:8px;width:100%}.sumbtn .b{width:100%}
 .dkpis{grid-template-columns:1fr 1fr;gap:10px}.dkpi{padding:14px}.dkpi b,.dkpi.hl b{font-size:18px}
 .dcard{padding:18px 16px}.dhero{padding:20px 16px}
 .dgrid,.dgrid3{gap:14px}
 .goal{justify-content:center}
 .sumscroll{-webkit-overflow-scrolling:touch}
 .dfoot{gap:10px}
 .dkpi em{white-space:normal;overflow:visible}.dkpi b{font-size:17px!important}.dhero h2{font-size:24px!important}
}
.nofp .setfolder{display:none}
@media(max-width:380px){.g{grid-template-columns:1fr}.dkpis{grid-template-columns:1fr}}

#dlgov{position:fixed;inset:0;z-index:100;background:rgba(30,34,38,.45);display:none;align-items:center;justify-content:center;padding:20px}
#dlgov.on{display:flex}
#dlgbox{background:var(--card);color:var(--ink);max-width:420px;width:100%;padding:22px 20px 16px;border-radius:14px;box-shadow:0 20px 50px rgba(0,0,0,.25)}
#dlgbox p{margin:0 0 14px;font-size:14px;line-height:1.5;white-space:pre-line}
#dlgbox input{font-size:16px;margin:0 0 14px;border:1px solid var(--line);padding:9px 10px;border-radius:8px;width:100%;box-sizing:border-box}
#dlgbox .bt{display:flex;gap:8px;justify-content:flex-end}#dlgbox .bt .b{min-width:92px;min-height:42px}
#dlgbox .bt .ok{background:var(--ink);color:var(--onink);border-color:var(--ink)}

.ib{display:flex;align-items:center;gap:8px}.ib .rp,.ib .pcw{flex:1;min-width:0}.ib .rp::before,.ib .pcw::after{content:none}.ib .rp input{padding-left:0}.ib .pcw input{padding-right:0}
.seg{display:inline-flex;border:1px solid var(--line);border-radius:6px;overflow:hidden;flex:none}
.seg button{border:0;background:var(--card);color:var(--mut);font:600 11px var(--font);padding:2px 9px;cursor:pointer;line-height:1.5}
.seg button.on{background:var(--ink);color:var(--onink)}
.pcw{position:relative;display:block}.pcw::after{content:'%';position:absolute;right:2px;top:50%;transform:translateY(-50%);color:var(--mut);font-size:12px;pointer-events:none}.pcw input{padding-right:18px}
.rp[hidden],.pcw[hidden]{display:none}
.calc{color:var(--acc);font-size:11px;min-height:14px;font-variant-numeric:tabular-nums}
@media(max-width:700px){.seg button{padding:5px 12px;font-size:13px}}

.goal2{display:flex;flex-direction:column;align-items:center;justify-content:space-evenly;gap:16px;flex:1}
.goal2 .ringw{width:176px;height:176px}.goal2 .rmid b{font-size:34px}.goal2 .rmid small{font-size:11.5px}
.gchip{display:inline-block;padding:5px 12px;border-radius:999px;font-size:12px;font-weight:600;background:var(--goodbg);color:var(--good)}.gchip.no{background:var(--warnbg);color:var(--warn2)}
.gm{width:100%}.gh{display:flex;justify-content:space-between;align-items:baseline;font-size:12px;color:var(--mut);margin-bottom:8px}.gh b{color:var(--ink);font-weight:500;font-size:13px}
.gdots{display:grid;grid-template-columns:repeat(12,1fr);gap:5px}.gd{height:9px;border-radius:5px;background:var(--line);display:block}.gd.ok{background:#4a7a5c}.gd.no{background:#d4a373}
.gst{display:grid;grid-template-columns:1fr 1fr;gap:14px 16px;width:100%;padding-top:16px;border-top:1px solid var(--line)}.gst small{display:block;color:var(--mut);font-size:12px}.gst b{font-weight:500;font-size:14.5px;font-variant-numeric:tabular-nums}.gst b.neg{color:var(--bad)}.gst b.pos{color:var(--good)}
@media(max-width:700px){.goal2 .ringw{width:150px;height:150px}.goal2 .rmid b{font-size:28px}.gst{gap:12px}}
.brand{position:relative}.langsw{position:absolute;top:0;right:0;display:inline-flex;border:1px solid var(--line);border-radius:7px;overflow:hidden;background:var(--card)}.langsw button{border:0;background:transparent;color:var(--mut);font:600 11px var(--font);padding:4px 10px;cursor:pointer;line-height:1.4}.langsw button.on{background:var(--ink);color:var(--onink)}@media(max-width:700px){.langsw button{padding:7px 13px;font-size:12px}}.sumh{align-items:flex-start;margin-bottom:18px}.sumh .pills{margin:0}.sumh .sumnote{margin-top:10px;max-width:520px;line-height:1.5}.sumbtn{flex-wrap:wrap;justify-content:flex-end}
.nofp .sumnote{display:none}.dhero .badge{justify-self:start}.dhero{padding:24px 30px}.dhero h2{font-size:30px}
.donutcenter{font-size:19px}
@media(max-width:700px){.sumh .sumnote{max-width:none}.dhero{padding:18px 16px}.dhero h2{font-size:24px}}
@media screen and (prefers-color-scheme:dark){:root:not([data-theme="light"]){--card:#171b1f;--bg:#0e1114;--ink:#e7eaec;--onink:#101316;--hov:#fff;--mut:#97a0a7;--line:#292f35;--acc:#8db1c7;--soft:#1f2429;--soft2:#1b1f24;--track:#262c32;--good:#7cc596;--bad:#e28f8f;--warn:#e3a273;--warn2:#e3b07f;--goodbg:#1d3025;--warnbg:#392b1d;--goodbg2:#16221b;--warnbg2:#231c14;--badbg2:#251818;--goodbd:#2c4837;--warnbd:#4a3a28;--badbd:#4d2f2f;--calon:#2d3a44;--cgross:#4d5a65;--cnet:#7b93a4;--ctax:#c3ccd3;--ccut:#9aa5ae;--cloan:#78848d;--ccc:#5f6b75;--coth:#46515a;--cot:#46515a;--sun:#a89878;--shadow:rgba(0,0,0,.5);--g1:#3d4f5b;--g2:#4b5b66;--grad:linear-gradient(135deg,var(--g1),var(--g2));--hero:linear-gradient(125deg,#36464f 0%,#415360 58%,#4b5a65 100%);color-scheme:dark}}
@media screen{:root[data-theme="dark"]{--card:#171b1f;--bg:#0e1114;--ink:#e7eaec;--onink:#101316;--hov:#fff;--mut:#97a0a7;--line:#292f35;--acc:#8db1c7;--soft:#1f2429;--soft2:#1b1f24;--track:#262c32;--good:#7cc596;--bad:#e28f8f;--warn:#e3a273;--warn2:#e3b07f;--goodbg:#1d3025;--warnbg:#392b1d;--goodbg2:#16221b;--warnbg2:#231c14;--badbg2:#251818;--goodbd:#2c4837;--warnbd:#4a3a28;--badbd:#4d2f2f;--calon:#2d3a44;--cgross:#4d5a65;--cnet:#7b93a4;--ctax:#c3ccd3;--ccut:#9aa5ae;--cloan:#78848d;--ccc:#5f6b75;--coth:#46515a;--cot:#46515a;--sun:#a89878;--shadow:rgba(0,0,0,.5);--g1:#3d4f5b;--g2:#4b5b66;--grad:linear-gradient(135deg,var(--g1),var(--g2));--hero:linear-gradient(125deg,#36464f 0%,#415360 58%,#4b5a65 100%);color-scheme:dark}}
.tools{position:absolute;top:0;right:0;display:flex;gap:6px;align-items:center}.langsw{position:static!important}.thm{border:1px solid var(--line);background:var(--card);color:var(--mut);border-radius:7px;width:28px;height:24px;cursor:pointer;font-size:13px;line-height:1;padding:0}.thm:hover{color:var(--ink);border-color:var(--ink)}
.dkpi .spk{flex:1;min-height:34px;height:auto}.dkpi{display:flex!important;flex-direction:column}.dkpi b{display:block}
input,select,textarea{color:var(--ink)}select option{background:var(--card);color:var(--ink)}
@media(max-width:700px){.thm{width:34px;height:30px}}
.c-cto{background:transparent!important;border:1px dashed var(--mut)!important}.ts td.tr{text-align:center;color:var(--acc);font-size:.9em;font-variant-numeric:tabular-nums}.sgrow #ccl.fixlbl{flex:1 1 auto;width:auto!important;min-width:0;border:0!important;background:transparent!important;box-shadow:none!important;padding:0!important;margin:0;font:inherit!important;color:var(--mut);pointer-events:none;text-overflow:ellipsis;cursor:default;opacity:1;-webkit-text-fill-color:currentColor}/* ===== Rev 2.0.0 — new layout, motion, theme ===== */
@keyframes drift{to{transform:translate3d(70px,46px,0) scale(1.18)}}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(207,238,233,.65)}70%{box-shadow:0 0 0 9px rgba(207,238,233,0)}100%{box-shadow:0 0 0 0 rgba(207,238,233,0)}}
@keyframes stepin{from{opacity:0;transform:translateY(6px)}}
@keyframes rise{from{opacity:0;transform:translateY(10px)}}
@keyframes pop{0%{transform:scale(1)}40%{transform:scale(1.08)}100%{transform:scale(1)}}
@keyframes growx{from{transform:scaleX(0)}}
@keyframes sweep{from{opacity:0;transform:rotate(-130deg) scale(.72)}}
@keyframes drawl{to{stroke-dashoffset:0}}
@keyframes pop2{from{opacity:0;transform:translateY(-6px) scale(.97)}}
/* slip look (screen + print) */
.kop{display:flex;align-items:center;gap:12px;padding:18px 22px;border:0;border-radius:16px;background:var(--grad);color:#fff}
.kop b{font-size:21px;font-weight:600;letter-spacing:-.3px;color:#fff}
.slip h2,.bill h2{font-size:23px;font-weight:600;letter-spacing:-.4px;margin:22px 0 12px}
.slip h2::after,.bill h2::after{content:'';display:block;width:42px;height:4px;margin-top:8px;border-radius:4px;background:var(--grad)}
.id td{border-bottom:1px dashed var(--line)}.id td:nth-child(even){font-weight:600}
.two h4{padding:8px 12px;border:0;border-radius:10px;background:var(--goodbg2);color:var(--good);font-size:11.5px;font-weight:600;letter-spacing:.07em;text-transform:uppercase}
.two>div:nth-child(2) h4{background:var(--badbg2);color:var(--bad)}
.row{padding:7px 4px;border-bottom-color:var(--line)}
.tot>div{padding:10px 12px;border-radius:10px;background:var(--soft)}
.net{margin-top:20px;padding:18px 24px;border:0;border-left:0;border-radius:18px;background:var(--grad);color:#fff}
.net span:first-child{color:rgba(255,255,255,.88);font-weight:600}.net span:last-child{color:#fff;font-weight:600;font-size:30px;letter-spacing:-.5px}
.ot th{border-bottom-color:var(--acc);color:var(--acc);font-weight:600}
.sig div{border-bottom:1px dashed var(--line)}
.c-on{background:var(--calon);border-color:var(--calon)}.c-ot{background:var(--cot);border-color:var(--cot)}.c-off{background:var(--g1);border-color:var(--g1)}.d{border-radius:5px}.d.c-off,.d.c-off small{color:#fff}
.bill .sec,.calh{border-bottom:0;color:var(--acc);font-size:11.5px;letter-spacing:.07em;text-transform:uppercase}
.slip .note{color:var(--mut);opacity:.7}
.sgrow.res{border-left:0;border-radius:18px;background:var(--grad);color:#fff}.sgrow.res>span:first-child{color:rgba(255,255,255,.88)}.sgrow.res b{color:#fff;font-weight:600;font-size:30px;letter-spacing:-.5px}
@media print{
 body{padding:0!important;background:#fff!important}
 .work,.app{display:block!important;padding:0!important;margin:0!important;max-width:none!important}
 .preview{display:contents!important}
 .slip,.bill{border-radius:0;box-shadow:none}
 .kop{padding:12px 18px}.kop b{font-size:19px}
 .slip h2::after,.bill h2::after{margin-top:5px;height:3px}
 .two h4{padding:6px 10px}.tot>div{padding:7px 10px}.net{padding:12px 22px;border-radius:14px}
 .row{padding:5px 4px}
}
@media screen{

body{padding-bottom:0;background-color:var(--bg);background-image:radial-gradient(1100px 620px at 8% -12%,color-mix(in srgb,var(--g1) 13%,transparent),transparent 62%),radial-gradient(900px 560px at 104% 2%,color-mix(in srgb,var(--sun) 11%,transparent),transparent 62%),radial-gradient(1000px 700px at 55% 112%,color-mix(in srgb,var(--g2) 10%,transparent),transparent 62%);background-repeat:no-repeat;background-attachment:fixed;letter-spacing:-.005em}
button{font-family:var(--font)}
button:active:not(:disabled){transform:scale(.97)}
/* top bar */
.top{position:sticky;top:0;z-index:50;background:color-mix(in srgb,var(--bg) 94%,transparent);border-bottom:1px solid color-mix(in srgb,var(--line) 60%,transparent)}
.top-in{display:flex;align-items:center;gap:18px;max-width:1560px;margin:0 auto;padding:10px 28px}
.logo{display:flex;align-items:center;gap:11px;flex:none;color:var(--ink);text-decoration:none}
.mark{display:grid;place-items:center;width:38px;height:38px;border-radius:12px;background:var(--grad);color:#fff;font-size:12px;font-weight:600;box-shadow:0 8px 18px -8px var(--g1);transition:transform .4s cubic-bezier(.3,1.6,.5,1)}
.logo:hover .mark{transform:rotate(-8deg) scale(1.08)}
.lt b{display:block;font-size:15px;font-weight:600;letter-spacing:-.25px;line-height:1.15}.lt i{display:block;font-style:normal;font-size:11px;color:var(--mut)}
.tabs{position:static;flex:1;min-width:0;height:auto;display:flex;align-items:center;gap:6px;overflow:hidden;padding:4px;margin:0;border:0;border-radius:0;background:none;box-shadow:none;-webkit-backdrop-filter:none;backdrop-filter:none;scrollbar-width:none}
.tabs::-webkit-scrollbar{display:none}
.tabscroll{flex:1;min-width:0;display:flex;align-items:center;gap:6px;overflow-x:auto;scrollbar-width:none;padding:4px 2px;-webkit-mask-image:linear-gradient(90deg,transparent 0,#000 var(--fl,0px),#000 calc(100% - var(--fr,0px)),transparent 100%);mask-image:linear-gradient(90deg,transparent 0,#000 var(--fl,0px),#000 calc(100% - var(--fr,0px)),transparent 100%);cursor:grab}
.tabscroll::-webkit-scrollbar{display:none}.tabscroll.drag{cursor:grabbing;scroll-behavior:auto;user-select:none}
.tabsum,.tab.add{flex:none}
.tab{flex:none;height:36px;padding:0 15px;border:0;border-radius:999px;background:transparent;color:var(--mut);font:600 12.5px var(--font);box-shadow:none;transition:background .2s,color .2s,transform .2s}
.tab:hover{background:var(--soft);color:var(--ink)}
.tab.on{background:var(--ink);color:var(--onink);box-shadow:0 8px 18px -10px var(--ink)}
.tab.tabsum{color:var(--acc);background:var(--soft)}.tab.tabsum.on{background:var(--grad);color:#fff;box-shadow:0 8px 18px -8px var(--g1)}
.tab.add{color:var(--acc);box-shadow:inset 0 0 0 1.5px color-mix(in srgb,var(--acc) 40%,transparent);background:transparent}.tab.add:hover{background:var(--soft)}
.tx{opacity:.75;padding:0 2px}.tx:hover{opacity:1;color:inherit}
.top-r{display:flex;align-items:center;gap:8px;flex:none}
#savemsg{position:fixed;top:70px;right:28px;z-index:80;max-width:min(380px,calc(100vw - 24px));min-height:0;margin:0;padding:11px 16px;border-radius:14px;background:var(--card);box-shadow:0 18px 40px -16px rgba(0,0,0,.35),0 0 0 1px var(--line);font-size:12.5px;line-height:1.4;color:var(--ink);opacity:0;transform:translateY(-8px);pointer-events:none;transition:opacity .25s,transform .25s}#savemsg.toast{opacity:1;transform:none}#savemsg:empty{display:none}
.mini{display:none;align-items:center;gap:8px;padding:6px 12px;border-radius:999px;background:var(--soft);font-size:12px;color:var(--mut);white-space:nowrap;animation:pop2 .3s}.mini.show{display:inline-flex}.mini b{color:var(--ink);font-weight:600;font-variant-numeric:tabular-nums}
.mini u{width:7px;height:7px;border-radius:50%;background:var(--g1);text-decoration:none}
.top .b{border-radius:12px;font-weight:600;padding:9px 14px;background:var(--soft);border:0;min-height:0}
.top .b:hover{background:var(--track)}
.top .sav{position:relative;background:var(--grad);color:#fff}.top .sav:hover{background:var(--grad);filter:brightness(1.08)}.top .sav.pop{animation:pop .5s}
.top .sav.dirty::after{content:'';position:absolute;top:-3px;right:-3px;width:10px;height:10px;border-radius:50%;background:var(--sun);border:2px solid var(--bg)}
.langsw{position:static;display:inline-flex;border:0;border-radius:11px;background:var(--track);padding:3px;overflow:visible}
.langsw button{border-radius:8px;padding:5px 10px}.langsw button.on{background:var(--card);color:var(--ink);box-shadow:0 1px 3px var(--shadow)}
.thm{display:inline-grid;place-items:center;border:0;border-radius:11px;background:var(--track);width:34px;height:32px;color:var(--mut)}.thm:hover{color:var(--ink)}
.menu{position:relative}.mbtn{width:36px;padding:9px 0!important;font-size:16px;line-height:1;letter-spacing:1px}
.mpop{display:none;position:absolute;right:0;top:calc(100% + 10px);min-width:250px;padding:8px;border-radius:18px;background:var(--card);box-shadow:0 24px 50px -16px rgba(5,40,32,.4),0 0 0 1px var(--line)}
.menu.open .mpop{display:block;animation:pop2 .18s}
.mi{display:flex;align-items:center;gap:11px;width:100%;padding:11px 12px;border:0;border-radius:12px;background:none;color:var(--ink);font:600 13px var(--font);text-align:left;cursor:pointer}
.mi:hover{background:var(--soft)}.mi svg{width:17px;height:17px;flex:none;stroke:var(--acc);fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}.mi.dng{color:var(--bad)}.mi.dng svg{stroke:var(--bad)}
.mpop .note{margin:6px 8px 4px;font-size:11px;color:var(--mut);line-height:1.5}.mpop .note a{color:var(--acc)}
/* app + hero */
.app{display:block;max-width:1560px;margin:0 auto;padding:0;gap:0}
.bkbar{margin:16px 28px 0;border-radius:18px;border:0;border-left:0;box-shadow:inset 4px 0 0 var(--warn),0 1px 2px var(--shadow)}
.hero{position:relative;isolation:isolate;overflow:hidden;margin:22px 28px 0;padding:34px 36px 26px;border-radius:34px;color:#fff;background:var(--hero);box-shadow:0 34px 60px -38px var(--g2)}
.aurora{position:absolute;inset:0;z-index:-1;pointer-events:none}
.aurora i{position:absolute;border-radius:50%;will-change:transform;animation:drift 17s ease-in-out infinite alternate}.aurora.still i{animation-play-state:paused}
.aurora i:nth-child(1){width:520px;height:520px;left:-150px;top:-210px;background:radial-gradient(closest-side,rgba(159,211,212,.5),rgba(159,211,212,0))}
.aurora i:nth-child(2){width:440px;height:440px;right:8%;top:-200px;background:radial-gradient(closest-side,rgba(240,207,152,.4),rgba(240,207,152,0));animation-duration:22s;animation-delay:-7s}
.aurora i:nth-child(3){width:560px;height:560px;right:-190px;bottom:-270px;background:radial-gradient(closest-side,rgba(154,158,224,.55),rgba(154,158,224,0));animation-duration:27s;animation-delay:-3s}
.hero{--acc:#fff;--good:#bfe8d2;--ccut:#b9c3f2;--ccc:#d9c9f3;--coth:#dbe6ea;--ctax:#f4b79d;--cloan:#f1d79f;--track:rgba(255,255,255,.2)}
.hero-in{display:grid;grid-template-columns:minmax(0,1.05fr) minmax(0,1fr);gap:34px;align-items:center}
.hello{display:flex;align-items:center;flex-wrap:wrap;gap:10px;margin:0 0 20px;font-size:14px;font-weight:600}
.hello .live{width:8px;height:8px;border-radius:50%;background:#cfeee9;animation:pulse 2.2s infinite}
.chipw{padding:4px 12px;border-radius:999px;background:rgba(255,255,255,.18);font-size:12px;font-weight:600}.chipw:empty{display:none}
.hl-lab{margin:0 0 6px;font-size:12px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;opacity:.85}
.hl-row{display:flex;align-items:center;gap:28px;flex-wrap:wrap}
.hl-num{display:block;font-size:clamp(40px,5.2vw,68px);font-weight:600;letter-spacing:-.045em;line-height:1.04;font-variant-numeric:tabular-nums;white-space:nowrap}
.hl-sub{margin:10px 0 0;font-size:12.5px;line-height:1.45;opacity:.88;font-style:normal}
.hring{position:relative;width:122px;height:122px;flex:none}.hring svg{width:100%;height:100%;transform:rotate(-90deg)}
.hring circle{fill:none;stroke-width:9}.hring .tr{stroke:rgba(255,255,255,.22)}.hring .br{stroke:#fff;stroke-linecap:round;transition:stroke-dashoffset .4s cubic-bezier(.2,.8,.2,1)}
.hring .mid{position:absolute;inset:0;display:grid;place-content:center;text-align:center}.hring .mid b{display:block;font-size:25px;font-weight:600;letter-spacing:-.03em}.hring .mid small{font-size:10.5px;opacity:.85;line-height:1.2;max-width:70px}
.tiles{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.tile{padding:16px 16px 14px;border-radius:22px;background:rgba(255,255,255,.14);border:1px solid rgba(255,255,255,.26);transition:transform .3s cubic-bezier(.3,1.4,.5,1),background .3s;min-width:0}
.tile:hover{transform:translateY(-5px) rotate(-.4deg);background:rgba(255,255,255,.22)}
.tile small{display:flex;align-items:center;gap:8px;font-size:12px;font-weight:600;opacity:.92}.tile small::before{content:'';flex:none;width:8px;height:8px;border-radius:50%;background:var(--d,#fff)}
.tile{display:flex;flex-direction:column}.tile b{display:block;margin-top:auto;padding-top:12px;font-size:21px;font-weight:600;letter-spacing:-.025em;white-space:nowrap;font-variant-numeric:tabular-nums}
.tile em{display:block;margin-top:7px;font-style:normal;font-size:11px;line-height:1.35;opacity:.78}
.hero .flow{margin-top:26px;padding:16px 18px 14px;border:1px solid rgba(255,255,255,.22);border-radius:22px;background:rgba(255,255,255,.12);box-shadow:none}
.hero .fh b{font-size:13px;font-weight:600;letter-spacing:.01em}.hero .fh small{color:rgba(255,255,255,.85)}
.hero .fbar{display:flex;gap:3px;height:18px;border-radius:999px;background:rgba(255,255,255,.14);overflow:hidden}
.hero .fbar i{border-radius:6px;transition:width .3s cubic-bezier(.2,.8,.2,1);min-width:3px}
.hero .fleg{color:rgba(255,255,255,.85)}.hero .fleg b{color:#fff}
.hero .fleg span{animation:rise .26s both}.hero .fleg u{border-radius:50%}
.hint{margin:16px 28px 0;padding:18px 22px;border:0;border-radius:24px;background:var(--card);box-shadow:0 1px 2px var(--shadow),0 18px 36px -26px var(--shadow);display:grid;grid-template-columns:auto 1fr;gap:6px 22px;align-items:center}
.hint>b{font-size:15px;font-weight:600;margin:0}.hint ol{display:flex;gap:12px;margin:0;padding:0;list-style:none;counter-reset:s;grid-column:1/-1}
.hint li{flex:1;display:flex;gap:12px;align-items:flex-start;counter-increment:s;padding:12px 14px;border-radius:16px;background:var(--soft);color:var(--ink);font-size:12.5px;line-height:1.45}
.hint li::before{content:counter(s);flex:none;display:grid;place-items:center;width:26px;height:26px;border-radius:50%;background:var(--grad);color:#fff;font-weight:600;font-size:12px}
/* work area */
.work{padding:22px 28px 96px}
.main{display:grid;grid-template-columns:minmax(0,.94fr) minmax(0,1.06fr);gap:26px;align-items:start}
.studio{min-width:0}
.stepnav{position:relative;display:flex;gap:4px;overflow-x:auto;padding:6px;border-radius:22px;background:var(--card);box-shadow:0 1px 2px var(--shadow),0 18px 36px -28px var(--shadow);scrollbar-width:none}
.stepnav::-webkit-scrollbar{display:none}
.snind{position:absolute;top:6px;bottom:6px;left:0;width:0;border-radius:16px;background:var(--grad);box-shadow:0 10px 20px -10px var(--g1);transition:left .2s cubic-bezier(.3,.9,.3,1),width .2s cubic-bezier(.3,.9,.3,1);z-index:0}
.sn{position:relative;z-index:1;flex:1 0 auto;display:flex;align-items:center;justify-content:center;gap:6px;padding:10px 9px;border:0;border-radius:16px;background:none;color:var(--mut);font:600 12.5px var(--font);white-space:nowrap;cursor:pointer;transition:color .25s}
.sn .n{display:grid;place-items:center;width:20px;height:20px;border-radius:50%;background:var(--track);font-size:11px;font-weight:600;transition:background .25s,color .25s}
.sn:hover{color:var(--ink)}.sn.on{color:#fff}.sn.on .n{background:rgba(255,255,255,.26);color:#fff}.sn.done .n{background:var(--goodbg);color:var(--good)}
.stepbox{margin-top:14px}
.step{display:none;padding:26px 26px 22px;border-radius:30px;background:var(--card);box-shadow:0 1px 2px var(--shadow),0 22px 44px -30px var(--shadow)}
.step.on{display:block;animation:stepin .2s cubic-bezier(.2,.8,.2,1)}
.panel,.fin{position:static;max-height:none;overflow:visible;padding:0!important;border:0;border-radius:0;background:none;box-shadow:none}
.sh2{display:flex;align-items:center;gap:14px;margin-bottom:20px}
.sh2 .ic{flex:none;display:grid;place-items:center;width:46px;height:46px;border-radius:15px;background:var(--grad);box-shadow:0 10px 20px -10px var(--g1)}
.sh2 .ic svg{width:22px;height:22px;stroke:#fff;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.sh2 h2{margin:0;font-size:21px;font-weight:600;letter-spacing:-.4px}.sh2 p{margin:3px 0 0;color:var(--mut);font-size:12.5px;line-height:1.4}
.gt{display:flex;align-items:center;gap:12px;margin:26px 0 12px;font-size:11.5px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--acc)}.gt::after{content:'';flex:1;height:1px;background:var(--line)}
.step>.gt:first-of-type,.sh2+.gt{margin-top:4px}
.sfoot{display:flex;justify-content:space-between;gap:10px;margin-top:26px;padding-top:18px;border-top:1px dashed var(--line)}
.sfoot .b{padding:11px 18px;border-radius:14px;font-weight:600}.sfoot .nx{margin-left:auto;background:var(--grad);color:#fff;border:0}.sfoot .nx:hover{filter:brightness(1.08);background:var(--grad)}
.b{border-radius:12px;font-weight:600;padding:11px 8px;background:var(--soft);border:1px solid transparent;transition:background .2s,border-color .2s,transform .15s,filter .2s}
.b:hover{border-color:var(--acc);background:var(--card)}
.b.add{background:transparent;color:var(--acc);box-shadow:inset 0 0 0 1.5px color-mix(in srgb,var(--acc) 35%,transparent);border:0}.b.add:hover{background:var(--soft)}
.step label{font-weight:600}
.step input:not([type=checkbox]):not([type=hidden]),.step select{background:var(--soft);border:1.5px solid transparent;border-radius:12px;padding:10px 13px;transition:border-color .15s,box-shadow .15s,background .15s}
.step input:focus,.step select:focus{background:var(--card);border-color:var(--acc);box-shadow:0 0 0 4px color-mix(in srgb,var(--acc) 20%,transparent)}
.step input::placeholder{color:var(--mut);opacity:.55}
.rp::before{left:13px}.rp input{padding-left:38px!important}
.step .ib .rp input{padding-left:13px!important}.step .ib .pcw input{padding-right:26px}.pcw::after{right:13px}
.step .ts input:not([type=checkbox]):not([type=hidden]){background:transparent;border:0;border-radius:0;padding:4px 2px;box-shadow:none}.step .ts input:not([type=checkbox]):focus{background:var(--soft);box-shadow:none}
.step input[readonly]{background:transparent;padding-left:0;color:var(--acc);font-weight:600}
.seg,.langsw{border:0;border-radius:12px;background:var(--track);padding:3px}.seg button{border-radius:9px;background:transparent;padding:4px 11px;transition:background .2s,color .2s}.seg button.on{background:var(--card);color:var(--ink);box-shadow:0 1px 3px var(--shadow)}
.tsw{border-radius:16px;max-height:420px}.ts th{font-weight:600}
.sgrow,.er{border-bottom-color:var(--line)}.sgrow b{font-weight:600}
.sgrow.res{margin-top:14px;padding:18px 22px}
.proj{border:0;gap:8px}.proj div{border:0!important;border-radius:14px;background:var(--soft)}.proj div:first-child{background:var(--calon)}
.tbar,.tbar.big{height:10px;border-radius:999px;overflow:hidden;background:var(--track)}.tbar i{background:var(--grad);border-radius:999px}
.ctot{border-top-color:var(--acc)}
.cname{font-weight:600}.pr{grid-template-columns:1.1fr 1fr 22px}.pr .rp::before{left:10px}.pr .rp input{padding-left:30px!important;padding-right:10px}
/* preview */
.preview{position:sticky;top:84px;min-width:0}.pvscroll{max-height:calc(100vh - 150px);overflow:auto;border-radius:30px;scrollbar-width:thin;padding-bottom:6px}
.pvhead{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:0 4px 12px}
.pvhead b{font-size:15px;font-weight:600;letter-spacing:-.2px}
.pvhead span{display:inline-flex;align-items:center;gap:8px;font-size:12px;color:var(--mut)}.pvhead span::before{content:'';width:8px;height:8px;border-radius:50%;background:var(--g1);animation:pulse 2.2s infinite}
.slip{min-height:0;border:0;border-radius:30px;box-shadow:0 1px 2px var(--shadow),0 26px 50px -32px var(--shadow)}
.bill{border:0;border-radius:30px}
.hero,.step,.slip,.hint,.tile{animation-fill-mode:both}
.hero{animation:rise .26s cubic-bezier(.2,.8,.2,1) both}.hint{animation:rise .26s .03s both}.stepnav{animation:rise .26s .04s both}.preview{animation:rise .26s .06s both}
/* dashboard */
#summary{max-width:1560px;margin:0 auto;padding:22px 28px 96px}
.sumwrap{padding:0;border:0;border-radius:0;background:none;box-shadow:none}
.sumh{padding:12px 14px;margin-bottom:18px;border-radius:22px;background:var(--card);box-shadow:0 1px 2px var(--shadow);align-items:center}
.pill{border-radius:999px;border:0;background:var(--track);padding:8px 16px;font-weight:600;transition:background .2s,transform .2s}.pill:hover{transform:translateY(-2px)}.pill.on{background:var(--grad);color:#fff}
.sumbtn .b{background:var(--soft);border:0;font-weight:600;border-radius:12px}.sumbtn .b:hover{background:var(--track)}
.dash{margin-top:0}
.dash>*{animation:rise .26s cubic-bezier(.2,.8,.2,1) both}
.dash>*:nth-child(2){animation-delay:.03s}.dash>*:nth-child(3){animation-delay:.06s}.dash>*:nth-child(4){animation-delay:.08s}.dash>*:nth-child(5){animation-delay:.11s}.dash>*:nth-child(6){animation-delay:.14s}
.dhero{position:relative;isolation:isolate;overflow:hidden;border:0;border-radius:34px;padding:34px 38px;background:var(--hero);color:#fff;box-shadow:0 34px 60px -38px var(--g2)}
.dhero::before,.dhero::after{content:'';position:absolute;z-index:-1;border-radius:50%;will-change:transform;animation:drift 18s ease-in-out infinite alternate}
.dhero::before{width:500px;height:500px;left:-170px;top:-250px;background:radial-gradient(closest-side,rgba(159,211,212,.45),rgba(159,211,212,0))}.dhero::after{width:540px;height:540px;right:-190px;bottom:-290px;background:radial-gradient(closest-side,rgba(240,207,152,.35),rgba(240,207,152,0));animation-duration:24s}
.dhero h2{color:#fff;font-weight:600;font-size:38px;letter-spacing:-.04em}.dhero p{color:rgba(255,255,255,.88)}
.dhero .badge{background:rgba(255,255,255,.18);border:1px solid rgba(255,255,255,.3);color:#fff}.dhero .badge i{background:#fff;animation:pulse 2.2s infinite}
.dcard,.dkpi,.dfoot>div{border:0;border-radius:26px;box-shadow:0 1px 2px var(--shadow),0 20px 40px -30px var(--shadow)}
.dkpi{border-radius:24px;transition:transform .3s cubic-bezier(.3,1.4,.5,1),box-shadow .3s}.dkpi:hover{transform:translateY(-6px);box-shadow:0 1px 2px var(--shadow),0 28px 44px -24px var(--shadow)}
.dkpi.hl{border:0;background:var(--card);box-shadow:0 0 0 2px var(--acc),0 20px 40px -30px var(--shadow)}
.dkpi b{font-weight:600;letter-spacing:-.04em}.dcard h3{font-weight:600;letter-spacing:-.3px}.dfoot b{font-weight:600;letter-spacing:-.03em}
.dkpis .dkpi{animation:rise .26s cubic-bezier(.2,.8,.2,1) both}
.dkpis .dkpi:nth-child(2){animation-delay:.02s}.dkpis .dkpi:nth-child(3){animation-delay:.05s}.dkpis .dkpi:nth-child(4){animation-delay:.07s}.dkpis .dkpi:nth-child(5){animation-delay:.10s}.dkpis .dkpi:nth-child(6){animation-delay:.12s}
.dkpis .dkpi:nth-child(1) .kic{background:color-mix(in srgb,var(--cnet) 24%,transparent);color:var(--cnet)}
.dkpis .dkpi:nth-child(2) .kic{background:color-mix(in srgb,var(--acc) 22%,transparent);color:var(--acc)}
.dkpis .dkpi:nth-child(3) .kic{background:color-mix(in srgb,var(--good) 22%,transparent);color:var(--good)}
.dkpis .dkpi:nth-child(4) .kic{background:color-mix(in srgb,var(--ctax) 24%,transparent);color:var(--ctax)}
.dkpis .dkpi:nth-child(5) .kic{background:color-mix(in srgb,var(--ccut) 24%,transparent);color:var(--ccut)}
.dkpis .dkpi:nth-child(6) .kic{background:color-mix(in srgb,var(--cloan) 30%,transparent);color:var(--warn2)}
.dkpi .kic{width:30px;height:30px;font-weight:600}
.dprogress i,.dbar .track i,.gd{transform-origin:left center;animation:growx .4s cubic-bezier(.2,.8,.2,1) both}
.dprogress i,.dbar .track i{background:var(--grad)}.dprogress,.dbar .track{background:var(--track)}
.dbar:nth-child(2) .track i{animation-delay:.02s}.dbar:nth-child(3) .track i{animation-delay:.04s}.dbar:nth-child(4) .track i{animation-delay:.06s}.dbar:nth-child(5) .track i{animation-delay:.08s}.dbar:nth-child(6) .track i{animation-delay:.10s}.dbar:nth-child(n+7) .track i{animation-delay:.13s}
.gd.ok{background:var(--good)}.gd.no{background:var(--warn)}.gd{background:var(--track)}
.gd:nth-child(2){animation-delay:.02s}.gd:nth-child(3){animation-delay:.03s}.gd:nth-child(4){animation-delay:.05s}.gd:nth-child(5){animation-delay:.07s}.gd:nth-child(6){animation-delay:.09s}.gd:nth-child(n+7){animation-delay:.10s}
.donut,.ringw svg{animation:sweep .5s cubic-bezier(.2,.8,.2,1) both}
.dchart [data-draw]{stroke-dasharray:1;stroke-dashoffset:1;animation:drawl .6s cubic-bezier(.3,.7,.2,1) forwards}
.spk svg [data-draw]{stroke-dasharray:1;stroke-dashoffset:1;animation:drawl .5s cubic-bezier(.3,.7,.2,1) .05s forwards}
.dins li{animation:rise .26s both}.dins li:nth-child(2){animation-delay:.03s}.dins li:nth-child(3){animation-delay:.07s}.dins li:nth-child(4){animation-delay:.10s}
.dins li{border-radius:16px}
.sumtab th{border-bottom-color:var(--acc);font-weight:600}.sumtab tfoot td{background:var(--soft)}.sumtab tbody tr:hover{background:var(--soft2)}.sumtab .sl{color:var(--acc);font-weight:600}
.yh{font-weight:600}
.sumnote{color:var(--mut)}
#dlgbox{border-radius:24px}#dlgbox .bt .ok{background:var(--grad);border:0;color:#fff}
/* responsive */
@media(max-width:1180px){.hero-in{grid-template-columns:1fr}.main{grid-template-columns:1fr}.preview{position:static}.pvscroll{max-height:none;overflow:visible}.lt i{display:none}}
@media(max-width:900px){
 body{padding-bottom:calc(86px + env(safe-area-inset-bottom))}
 .top{-webkit-backdrop-filter:none;backdrop-filter:none;background:var(--bg)}
 .top-in{padding:9px 14px;gap:10px}.lt{display:none}.top-r{margin-left:auto}#savemsg{top:62px;right:12px}
 .tabs{position:fixed;left:8px;right:8px;bottom:max(8px,env(safe-area-inset-bottom));height:56px;padding:6px;overflow:hidden;gap:4px;z-index:60;border:1px solid var(--line);border-radius:22px;background:color-mix(in srgb,var(--card) 96%,transparent);box-shadow:0 16px 36px -10px rgba(5,40,32,.4)}
 .tab{height:42px;font-size:13px}.tab.add{font-size:0;width:44px;padding:0;display:grid;place-items:center}.tab.add::before{content:'+';font-size:22px;line-height:1}.tabsum{padding:0 12px}
 .hero{margin:14px 12px 0;padding:24px 20px 20px;border-radius:28px}.hint{margin:12px 12px 0;grid-template-columns:1fr}.hint ol{flex-direction:column}
 .bkbar{margin:12px 12px 0}.work{padding:14px 12px 24px}.main{gap:16px}
 .step{padding:20px 16px 18px;border-radius:26px}.slip,.bill{border-radius:24px}
 .tiles{grid-template-columns:1fr}.tile{display:grid;grid-template-columns:1fr auto;align-items:center;gap:2px 12px;padding:13px 16px}.tile small{grid-column:1}.tile b{grid-column:2;grid-row:1/3;margin:0;font-size:19px;text-align:right}.tile em{grid-column:1;margin:0}
 .hero .fleg{font-size:11.5px}.tile em{display:none}
 .hl-row{gap:16px}.hring{width:96px;height:96px}.hring .mid b{font-size:20px}.hring .mid small{font-size:9.5px}
 .sgrow.res b,.net span:last-child{font-size:24px}
 .mbtn,.thm{height:36px}.langsw button{padding:7px 12px}
 .sn{padding:10px 12px}
 #summary{padding:12px 12px 24px}.sumh{padding:10px}.dhero{padding:22px 18px;border-radius:26px}.dhero h2{font-size:27px}
 .dkpi:hover{transform:none}
}
/* dashboard bento */
.dhero{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,1fr);gap:28px;align-items:center}
.dhero .badge{margin-bottom:16px}
.dside{padding:20px 24px;border-radius:26px;background:rgba(255,255,255,.13);border:1px solid rgba(255,255,255,.24)}
.dside small{display:block;font-size:12px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;opacity:.88}
.dside .dnum{display:block;margin:8px 0 14px;font-size:clamp(34px,4.2vw,54px);font-weight:600;letter-spacing:-.045em;line-height:1.05;font-variant-numeric:tabular-nums;white-space:nowrap}
.dchips{display:flex;flex-wrap:wrap;gap:8px}.dchips span{display:inline-flex;align-items:center;gap:8px;padding:6px 12px;border-radius:999px;background:rgba(255,255,255,.16);font-size:12px}.dchips u{width:7px;height:7px;border-radius:50%;background:#fff;text-decoration:none}.dchips b{font-weight:600}
.dbars{display:block}
.dcols{display:grid;grid-template-columns:repeat(12,minmax(0,1fr));gap:8px;height:258px;align-items:end}
.dcol{display:flex;flex-direction:column;align-items:center;justify-content:flex-end;height:100%;cursor:pointer;min-width:0}
.dcol i{display:block;width:100%;max-width:36px;border-radius:12px 12px 6px 6px;background:var(--grad);transform-origin:bottom;animation:growy .4s cubic-bezier(.2,.8,.2,1) var(--d,0s) both;transition:filter .2s,transform .3s cubic-bezier(.3,1.4,.5,1)}
.dcol:hover i{filter:brightness(1.12);transform:translateY(-6px)}
.dcol .cv{margin-bottom:6px;font-size:10.5px;font-weight:600;color:var(--mut);font-variant-numeric:tabular-nums;white-space:nowrap;animation:rise .26s var(--d,0s) both}
.dcol .cm{margin-top:9px;font-size:11px;font-weight:600;color:var(--mut)}
.dcol.best i{background:linear-gradient(180deg,var(--sun),color-mix(in srgb,var(--sun) 55%,var(--g1)))}.dcol.best .cv{color:var(--warn2)}
.dcol.neg i{background:var(--bad)}
.dcol.off{cursor:default}.dcol.off i{background:var(--track);animation:none}.dcol.off:hover i{transform:none;filter:none}
@keyframes growy{from{transform:scaleY(0)}}
.donut path{transition:opacity .25s,stroke-width .25s}.donut.hov path{opacity:.28}.donut.hov path.on{opacity:1;stroke-width:27}
.dlistrow{transition:background .2s,padding .2s;border-radius:10px;cursor:default}.dlistrow:hover{background:var(--soft);padding-left:10px;padding-right:10px}
@media(min-width:1181px){
 .dash{display:grid;grid-template-columns:repeat(12,minmax(0,1fr));gap:20px}
 .dash>*{grid-column:1/-1}
 .dgrid,.dgrid3{display:contents}
 .dhero{order:1}.dkpis{order:2}
 .dgrid3>.dcard:nth-child(1){order:3;grid-column:span 7}.dgrid3>.dcard:nth-child(2){order:3;grid-column:span 5}
 .dgrid>.dcard:nth-child(1){order:4;grid-column:span 7}.dgrid>.dcard:nth-child(2){order:4;grid-column:span 5}
 .dgrid3>.dcard:nth-child(3){order:5;grid-column:1/-1}.dgrid3 .dins{grid-template-columns:repeat(4,minmax(0,1fr));align-content:start}
 .dfoot{order:6}
 .goal2{display:grid;grid-template-columns:auto minmax(0,1fr);grid-template-areas:"ring chip" "ring gm" "gst gst";gap:14px 28px;align-items:center;justify-items:stretch}
 .goal2 .ringw{grid-area:ring;width:170px;height:170px}.goal2 .gchip{grid-area:chip;justify-self:start;align-self:end}.goal2 .gm{grid-area:gm;align-self:start}.goal2 .gst{grid-area:gst;grid-template-columns:repeat(3,1fr)}
}
.dash .dcard{animation:rise .26s cubic-bezier(.2,.8,.2,1) .2s both}.dash .dfoot>div{animation:rise .26s .10s both}
@media(max-width:1180px){.dhero{grid-template-columns:1fr}.dcols{height:230px;gap:5px}.dcol .cv{font-size:9px}}
@media(max-width:700px){.dcols{gap:3px}.dcol .cv{display:none}.dside .dnum{font-size:34px}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;animation-delay:0s!important;transition-duration:.01ms!important}}
}
@media print{.pvscroll{display:contents!important}.top,.hero,.hint,.studio,.pvhead,.bkbar,#summary{display:none!important}}
@media screen{
.tabscroll{overscroll-behavior-x:contain}
.tarr{flex:none;width:30px;height:30px;border:0;border-radius:50%;display:grid;place-items:center;background:var(--soft);color:var(--acc);cursor:pointer;visibility:hidden;opacity:0;transition:opacity .2s,background .2s}
.tarr:hover{background:var(--track)}
.tabs.canL .tarr.l,.tabs.canR .tarr.r{visibility:visible;opacity:1}
@media(max-width:1180px),(hover:none){.tarr{display:none}}
}
@media screen and (max-width:760px){.mini,.mini.show{display:none!important}}
@media screen and (max-width:374px){
 .top-in{padding:8px 10px;gap:6px}.top-r{gap:5px}.logo .mark{width:34px;height:34px}
 .langsw button{padding:7px 8px;font-size:12px}.thm,.mbtn{width:32px;padding:0}.top .sav{padding:0 10px;font-size:12.5px}
 .tabs{left:6px;right:6px}.tab.tabsum{padding:0 10px}
}
@media screen and (max-width:900px){.tabs{background:var(--card)!important}}
/* speed: no main-thread (paint) animations */
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.35}}
@media screen and (hover:none),screen and (max-width:1180px){.aurora i,.dhero::before,.dhero::after{animation:none!important;will-change:auto!important}}
/* ===== phone fit ===== */
@media screen and (max-width:560px){
 .step input:not([type=checkbox]):not([type=hidden]),.step select{font-size:16px;padding:9px 11px;min-width:0}
 .step label{font-size:11.5px}
 .sh2 h2{font-size:19px}.sh2 p{font-size:12px}.sh2 .ic{width:40px;height:40px;border-radius:13px}.sh2{gap:12px;margin-bottom:16px}
 .hl-num{font-size:clamp(30px,10.4vw,44px)}
 .hero .hl-lab{font-size:11px}
 .tile b{font-size:17px}
 .step{padding:18px 14px 16px}
 /* timesheet fits without sideways scroll */
 .tsw{overflow-x:auto}
 .ts{table-layout:fixed;width:640px;font-size:10px}
 .ts th{padding:5px 1px;font-size:9px;line-height:1.15;word-break:break-word}
 .ts td{padding:2px 1px}
 .ts td:first-child,.ts th:first-child{width:26px;padding-left:2px}
 .ts input:not([type=checkbox]){width:100%;min-width:0;padding:6px 0!important;font-size:14px!important;text-align:center;border-radius:8px!important}
 /* payslip + expenses card */
 .slip,.bill{padding:16px 14px;overflow-x:hidden}
 .slip .kop,.bill .kop{padding:14px 16px;border-radius:16px}.slip .kop b,.bill .kop b{font-size:17px;line-height:1.25}
 .slip h2,.bill h2{font-size:19px;margin:16px 0 8px}
 .id,.id tbody{display:block}.id tr{display:grid;grid-template-columns:104px minmax(0,1fr);gap:4px 8px;padding:6px 0;border-bottom:1px dashed var(--line)}
 .id td{display:block;width:auto!important;min-width:0;border:0!important;padding:0!important;font-size:12.5px;overflow-wrap:anywhere}
 .id td:nth-child(odd){color:var(--mut)}
 .two h4,.bill .sec{font-size:11px}
 .row{font-size:13px;gap:10px}.row span:last-child{white-space:nowrap}
 .tot>div,.net{font-size:13px}.net span:last-child{font-size:21px}
 .ytdl{display:grid;gap:3px;font-size:12px}.ytdl span{display:flex;justify-content:space-between;gap:8px}
 .ot{font-size:11px;table-layout:fixed;width:100%}.ot th{font-size:10px;padding:5px 2px}.ot td{padding:5px 2px;text-align:center;overflow:hidden;white-space:nowrap}
 .ot td:first-child,.ot th:first-child{text-align:left;white-space:normal;line-height:1.2}
 .ot th:nth-child(1){width:19%}.ot th:nth-child(2),.ot th:nth-child(3){width:19%}.ot th:nth-child(4),.ot th:nth-child(5){width:8%}.ot th:nth-child(6){width:27%}
 .ot td:first-child,.ot th:first-child{font-size:9.5px;overflow-wrap:anywhere}
 .ot tr:last-child td{font-size:9.5px;letter-spacing:-.2px;padding-left:0;padding-right:0}
 .ot tr:last-child td:first-child::after{content:' (Rp)'}
 .cal{grid-template-columns:repeat(8,minmax(0,1fr));gap:3px}.d{aspect-ratio:1.1;font-size:10px;padding:2px}.d small{font-size:8px}
 .calleg{flex-wrap:wrap;gap:6px 12px;font-size:11px}
 .sig{gap:14px;font-size:12px}
 .sgrow{font-size:13px}
}
@media screen and (max-width:370px){.ot tr:last-child td{font-size:8.8px;letter-spacing:-.3px}}
@media screen and (max-width:360px){.hl-num{font-size:30px}.ts th{font-size:8px}}

@media screen and (max-width:560px){.top .sav{flex:none;white-space:nowrap}.top-r{min-width:0}}
@media screen and (max-width:374px){.langsw button{padding:7px 7px}.top .sav{padding:0 9px}.top-r{gap:4px}}
@media screen and (max-width:900px){.tabs{transform:translate3d(0,0,0);-webkit-transform:translate3d(0,0,0);-webkit-backface-visibility:hidden;backface-visibility:hidden}}

/* ---- phone: money fields never clip (credit, expenses, usage, installments) ---- */
@media screen and (max-width:560px){
 .step .cr{grid-template-columns:minmax(0,1fr) minmax(112px,40%) 28px;gap:8px 6px}.step .cr .cm{grid-column:1/3}
 .step .ur{grid-template-columns:minmax(0,1fr) minmax(112px,42%) 26px;gap:6px}
 .step .er{grid-template-columns:minmax(0,1fr) minmax(112px,42%) 26px;gap:6px}
 .step .pr{grid-template-columns:minmax(0,1fr) minmax(112px,42%) 24px}
 .step .rp input{padding-left:28px!important;padding-right:6px!important;font-size:14px!important;letter-spacing:-.2px;min-width:0}
 .step .rp::before{left:8px;font-size:11px}
 .step .ib .rp input{padding-left:13px!important}
 .step .cn,.step .un,.step .en,.step .pn{font-size:14px!important;min-width:0;text-overflow:ellipsis}
 .step .ib{display:flex!important;flex-wrap:wrap;gap:6px}.step .ib .seg{flex:1 1 100%}.step .ib>.rp,.step .ib>.pcw{flex:1 1 100%;width:100%;min-width:0}
 .step .proj{grid-template-columns:1fr 1fr!important}.step .proj div{overflow:visible!important}.step .proj div *{text-overflow:clip!important;white-space:normal!important;overflow:visible!important}
}

/* ---- phone v3: calmer type scale, text fields full width ---- */
@media screen and (max-width:560px){
 .step input:not([type=checkbox]):not([type=hidden]),.step select{font-size:15px!important;padding:9px 10px!important}
 .step .rp input{font-size:14.5px!important}
 .step label{font-size:11.5px}
 .step .g>label:has(#nama),.step .g>label:has(#co){grid-column:1/-1}
 .step .g>label:has(#per),.step .g>label:has(#st){min-width:0}
 .slip,.bill{font-size:12px}
 .sn{font-size:12px}
 .step .g>label:has(#st){grid-column:1/-1}
 .hl-num,.hero .hl-num{font-size:clamp(26px,8.4vw,32px)!important}
 .dhero h2{font-size:clamp(21px,6.4vw,25px)!important}
 .dhero p{font-size:12.5px}
 .step h2{font-size:17.5px}
 .dhero{grid-template-columns:minmax(0,1fr)!important}.dhero>*,.dside,.dside>*{min-width:0;max-width:100%}.dside{width:100%;box-sizing:border-box}.dnum{font-size:clamp(22px,7.6vw,30px)!important;overflow-wrap:anywhere}.dchips span{white-space:normal;max-width:100%}.dhero p,.dhero h2{overflow-wrap:anywhere}
}

/* ---- all screens: cards never clip numbers ---- */
.step .proj{grid-template-columns:repeat(auto-fit,minmax(96px,1fr))!important;gap:8px}
.step .proj div{min-width:0;overflow:visible!important}
.step .proj b,.step .proj small{white-space:nowrap!important;overflow:visible!important;text-overflow:clip!important;max-width:none!important;font-size:11.5px}
.step .ur,.step .er,.step .pr{grid-template-columns:minmax(0,1fr) minmax(128px,46%) 26px!important;gap:8px 6px}
@media(min-width:701px){.step .cr,.step .ch{grid-template-columns:minmax(0,1.5fr) minmax(124px,1fr) minmax(130px,150px) 28px!important}}
@media(max-width:700px){.step .cr{grid-template-columns:minmax(0,1fr) minmax(128px,44%) 28px!important;gap:8px 6px}.step .cr .cm{grid-column:1/3}}
.step .rp input{padding-left:36px!important;padding-right:8px!important;min-width:0}
.step .ib .rp input{padding-left:13px!important}
#dash em,.dkpi em{white-space:normal!important;overflow:visible!important;text-overflow:clip!important;overflow-wrap:anywhere}
.donutcenter{font-size:14px!important}.donutlabel{font-size:9.5px!important}
.dins{align-items:stretch!important}.dins li{height:auto}
.slip table.id td:nth-child(3){padding-left:14px}

.hero #k_s{color:#ffe3de!important;text-shadow:0 2px 14px rgba(20,30,50,.28)}
@media screen and (max-width:340px){.slip{padding:14px 10px!important}.slip .net span:last-child{font-size:19px!important}.slip table,.slip .row{font-size:11px}.slip .id td:nth-child(odd){width:auto!important}.slip .two,.slip .tot{gap:10px}}
.step .rp input:not([type=checkbox]):not([type=hidden]){padding-left:29px!important;padding-right:6px!important}
.step .ib .rp input:not([type=checkbox]):not([type=hidden]){padding-left:13px!important}
.step .pcw input:not([type=checkbox]):not([type=hidden]){padding-left:12px!important;padding-right:26px!important}

@media screen and (max-width:420px){.step .rp input:not([type=checkbox]):not([type=hidden]){font-size:14px!important;letter-spacing:-.3px}.step .rp::before{left:7px;font-size:10.5px}}

body.sumv #menu{display:none!important}

/* ---- December reconciliation + KPI numbers: never clipped ---- */
.rg>div{min-width:0}.rg .row{gap:10px}.rg .row>span:last-child{white-space:nowrap;text-align:right;flex:none}.rg .row>span:first-child{min-width:0}
@media screen and (max-width:700px){.rg{grid-template-columns:minmax(0,1fr)!important;gap:0!important}.recon .rg .row,.rg .row{font-size:12.5px}}
@media screen and (min-width:701px) and (max-width:1100px){.rg{gap:0 16px}.rg .row{font-size:12.5px}}
@media screen and (min-width:1301px){.dkpi b,.dkpi.hl b{font-size:clamp(13px,1.25vw,19px)!important;white-space:nowrap}}
@media screen and (min-width:561px){.cal{grid-template-columns:repeat(16,minmax(0,1fr))!important}.cal .d{min-width:0;overflow:hidden;padding-left:2px;padding-right:2px}}
/* Rev 1.7.0: nada calm abu / broken white dari 1.2.9 */
.aurora i:nth-child(1){background:radial-gradient(closest-side,rgba(255,255,255,.22),rgba(255,255,255,0))!important}
.aurora i:nth-child(2){background:radial-gradient(closest-side,rgba(214,222,228,.2),rgba(214,222,228,0))!important}
.aurora i:nth-child(3){background:radial-gradient(closest-side,rgba(190,202,212,.24),rgba(190,202,212,0))!important}
.dhero::before{background:radial-gradient(closest-side,rgba(255,255,255,.2),rgba(255,255,255,0))!important}.dhero::after{background:radial-gradient(closest-side,rgba(200,210,218,.2),rgba(200,210,218,0))!important}
.hero{--good:#d3e6da;--ccut:#cfd6dc;--ccc:#e0e4e8;--coth:#e4e8eb;--ctax:#f1d9cc;--cloan:#e6dfd2}
.hero #k_s{color:#f6f7f8!important;text-shadow:0 2px 14px rgba(20,28,34,.3)}
.hello .live{background:#dfe6ea}
.tabs{box-shadow:0 16px 36px -10px rgba(30,36,42,.35)!important}
/* Rev 1.7.0: tipografi simpel, tenang, tetap berkarakter */
body{font-weight:400;-webkit-font-smoothing:antialiased;letter-spacing:0}
/* angka besar: ringan & rapi, bukan tebal */
.hl-num,.dnum,.dhero h2,.net span:last-child,.sgrow.res b,.hring .mid b{font-weight:300!important;letter-spacing:-.02em!important}
.tile b,.dkpi b,.dfoot b{font-weight:500!important;letter-spacing:-.01em!important}
.hl-num{font-size:clamp(34px,4.4vw,56px)}
.dhero h2{font-size:32px}.dside .dnum{font-size:clamp(30px,3.6vw,46px)}
.tile b{font-size:19px}
/* judul: sedang, rapat secukupnya */
.kop b,.lt b,.pvhead b,.sh2 h2,.slip h2,.bill h2,.dcard h3,.hero .fh b{font-weight:500!important;letter-spacing:-.01em!important}
.sh2 h2{font-size:20px}.slip h2,.bill h2{font-size:22px}
/* label kecil kapital: tipis & renggang halus */
.hl-lab,.gt,.two h4,.bill .sec,.calh,.dside small,.ot th{font-weight:600!important;letter-spacing:.08em!important}
.hl-lab{font-size:11px}
/* tombol & tab: medium */
.b,.tab,.sn,.menu button,.btn{font-weight:500!important}
.tab.on,.sn.on{font-weight:600!important}
b,strong{font-weight:600}
/* Rev 1.7.0: skala huruf proporsional desktop & HP */
@media screen{
html:not(.pm) body{font-size:14px}
html:not(.pm) label,html:not(.pm) .lab{font-size:13px!important}
html:not(.pm) h4.gt{font-size:12.5px!important}
html:not(.pm) p.note,html:not(.pm) p.sub,html:not(.pm) p.sumnote,html:not(.pm) .sh2 p{font-size:13px!important}
html:not(.pm) small,html:not(.pm) em,html:not(.pm) span.n,html:not(.pm) span.cm,html:not(.pm) span.ic,html:not(.pm) span.k,html:not(.pm) span.chip,html:not(.pm) span.badge,html:not(.pm) span.tr,html:not(.pm) span.kic{font-size:12.5px!important}
html:not(.pm) .hero .hl-lab{font-size:12px!important}
html:not(.pm) .hero b,html:not(.pm) .hero span,html:not(.pm) .hero em,html:not(.pm) .hero small{font-size:max(12.5px,1em)}
html:not(.pm) button.sn,html:not(.pm) .top button,html:not(.pm) .topbar button{font-size:13.5px!important}
html:not(.pm) button.b,html:not(.pm) button.pill{font-size:13.5px!important}
html:not(.pm) .top .tab,html:not(.pm) .tabs .tab{font-size:13.5px!important}
html:not(.pm) .step input:not([type=checkbox]):not([type=hidden]),html:not(.pm) .step select,html:not(.pm) .step .rp input:not([type=checkbox]):not([type=hidden]){font-size:15px!important}
html:not(.pm) th,html:not(.pm) .ts th{font-size:12px}
html:not(.pm) td{font-size:13.5px}
html:not(.pm) .slip .row,html:not(.pm) .bill .row,html:not(.pm) .slip .id,html:not(.pm) .bill .id{font-size:13.5px}
html:not(.pm) .slip h4,html:not(.pm) .bill h4{font-size:12px}
html:not(.pm) .slip .note,html:not(.pm) .bill .note{font-size:11.5px}
html:not(.pm) .slip th,html:not(.pm) .slip td{font-size:12.5px}
}
@media screen and (max-width:700px){
html:not(.pm) .step input:not([type=checkbox]):not([type=hidden]),html:not(.pm) .step select,html:not(.pm) .step .rp input:not([type=checkbox]):not([type=hidden]){font-size:16px!important}
html:not(.pm) body{font-size:14px}
html:not(.pm) label,html:not(.pm) .lab{font-size:13px!important}
html:not(.pm) button.sn,html:not(.pm) .tabs .tab{font-size:13px!important}
html:not(.pm) .ts th{font-size:11px}
html:not(.pm) .ts td,html:not(.pm) .ts input{font-size:14px}
html:not(.pm) .slip .row,html:not(.pm) .bill .row,html:not(.pm) .slip .id,html:not(.pm) .bill .id{font-size:13px}
html:not(.pm) .slip th{font-size:10.5px}html:not(.pm) .slip td{font-size:10.5px}
}
@media screen and (max-width:340px){html:not(.pm) .step .cr .rp input:not([type=checkbox]):not([type=hidden]){font-size:14px!important}}
@media screen{html:not(.pm) .slip .id *,html:not(.pm) .bill .id *{font-size:inherit}}
/* ---- revisi 3: tidak ada yang terpotong; skala lebih besar; karakter huruf ---- */
@media screen and (min-width:1280px){html:not(.pm) .sumscroll{overflow-x:visible}}
@media screen and (min-width:701px){
html:not(.pm) .sumtab{width:100%;table-layout:auto}
html:not(.pm) .sumtab th,html:not(.pm) .sumtab td{font-size:12px!important;padding:9px 5px!important;white-space:nowrap}
html:not(.pm) .sumtab th[rowspan],html:not(.pm) .sumtab td:first-child{padding-left:10px!important}
html:not(.pm) .sumtab th{white-space:normal;line-height:1.25}
}
@media screen and (min-width:1500px){html:not(.pm) .sumtab th,html:not(.pm) .sumtab td{font-size:13px!important;padding:10px 8px!important}}
@media screen and (min-width:701px) and (max-width:1500px){html:not(.pm) .sn .n{display:none}html:not(.pm) .sn{padding:10px 8px;flex:1 1 auto;font-size:13px!important}}
/* skala lebih besar */
@media screen and (min-width:701px){
html:not(.pm) body{font-size:15px}
html:not(.pm) label,html:not(.pm) .lab{font-size:13.5px!important}
html:not(.pm) .step input:not([type=checkbox]):not([type=hidden]),html:not(.pm) .step select,html:not(.pm) .step .rp input:not([type=checkbox]):not([type=hidden]){font-size:16px!important}
html:not(.pm) p.note,html:not(.pm) p.sub,html:not(.pm) .sh2 p{font-size:13.5px!important}
html:not(.pm) .slip .row,html:not(.pm) .bill .row,html:not(.pm) .slip .id,html:not(.pm) .bill .id{font-size:13.5px}
html:not(.pm) .slip th,html:not(.pm) .slip td{font-size:13px}
html:not(.pm) .tile b{font-size:21px}
}
@media screen and (max-width:700px){
html:not(.pm) .slip .row,html:not(.pm) .bill .row,html:not(.pm) .slip .id,html:not(.pm) .bill .id{font-size:14px}
html:not(.pm) label,html:not(.pm) .lab{font-size:13.5px!important}
html:not(.pm) p.note,html:not(.pm) p.sub,html:not(.pm) .sh2 p{font-size:13.5px!important}
}
/* karakter: tebal sedang pada judul & angka, bukan tipis semua */
.hl-num,.dnum,.dhero h2,.hring .mid b{font-weight:400!important;letter-spacing:-.025em!important}
.net span:last-child,.sgrow.res b{font-weight:500!important;letter-spacing:-.02em!important}
.tile b,.dkpi b,.dfoot b{font-weight:600!important}
.kop b,.lt b,.pvhead b,.sh2 h2,.slip h2,.bill h2,.dcard h3,.hero .fh b{font-weight:600!important}
html:not(.pm) #co,html:not(.pm) #nama{font-size:15px!important}
html:not(.pm) .slip .tot>div,html:not(.pm) .bill .tot>div{font-size:13px}html:not(.pm) .slip .tot>div *,html:not(.pm) .bill .tot>div *{white-space:nowrap}
/* baris cicilan/pengeluaran: huruf ikut lebar baris (proporsional, tanpa pindah posisi) */
.step .ur,.step .er,.step .cr{container-type:inline-size}
@media screen{html:not(.pm) .step .ur input:not(.zz):not(.zy),html:not(.pm) .step .er input:not(.zz):not(.zy),html:not(.pm) .step .cr input:not(.zz):not(.zy){font-size:clamp(12px,4.1cqw,15px)!important}}
/* ---- hero lembar bulanan: informasi jelas & besar seperti 2.0.0 ---- */
@media screen{
html:not(.pm) .hero .hello{font-size:15px!important}
html:not(.pm) .hero .hl-lab{font-size:13px!important;letter-spacing:.1em}
html:not(.pm) .hero .hl-num{font-weight:500!important;letter-spacing:-.01em!important;font-size:clamp(40px,5.2vw,68px)!important}
html:not(.pm) .hero .hl-sub{font-size:14px!important}
html:not(.pm) .hero .hring .mid b{font-size:26px;font-weight:600!important}
html:not(.pm) .hero .tile{padding:16px 18px}
html:not(.pm) .hero .tile span,html:not(.pm) .hero .tile small,html:not(.pm) .hero .tile em{font-size:14px!important}
html:not(.pm) .hero .tile b{font-size:clamp(20px,1.9vw,26px)!important;font-weight:600!important;letter-spacing:-.02em!important}
html:not(.pm) .hero .fh b{font-size:15px!important}
html:not(.pm) .hero .fh small,html:not(.pm) .hero .fleg span,html:not(.pm) .hero .fleg em,html:not(.pm) .hero .fleg b{font-size:13.5px!important}
}
@media screen and (max-width:700px){
html:not(.pm) .hero .hl-num{font-size:clamp(30px,9.4vw,44px)!important}
html:not(.pm) .hero .tile b{font-size:clamp(17px,5.4vw,22px)!important}
html:not(.pm) .hero .tile span,html:not(.pm) .hero .tile small,html:not(.pm) .hero .tile em{font-size:13px!important}
html:not(.pm) .hero .hello{font-size:14px!important}
}
@media screen{html:not(.pm) .hero .tile{container-type:inline-size}
html:not(.pm) .hero .tile b{font-size:clamp(15px,12cqw,26px)!important}}
@media screen and (max-width:700px){html:not(.pm) .hero .tile b{font-size:clamp(17px,5.4vw,22px)!important}}
@media screen and (min-width:701px){html:not(.pm) .step .ur,html:not(.pm) .step .er,html:not(.pm) .step .pr{grid-template-columns:minmax(0,1fr) minmax(96px,34%) 24px!important}}
html:not(.pm) .step input{text-overflow:ellipsis}
@media screen and (min-width:701px){html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){font-size:clamp(11px,2.5cqw,14px)!important}html:not(.pm) .hero .hl-num{font-size:clamp(38px,4.2vw,64px)!important}}
@media screen and (min-width:1600px){html:not(.pm) .hero .hl-num{font-size:68px!important}}
@media screen and (min-width:701px){html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){font-size:clamp(11px,2.2cqw,13px)!important;padding-left:10px!important;padding-right:6px!important}}
/* ---- revisi 4: huruf DM Sans, lebih berkarakter, tetap tenang ---- */
html:not(.pm) body{font-optical-sizing:auto;letter-spacing:-.005em}
.hl-num,.dnum,.dhero h2,.hring .mid b{font-weight:600!important;letter-spacing:-.012em!important}
.hero .hl-num{font-weight:600!important}
.net span:last-child,.sgrow.res b,.tile b,.dkpi b,.dfoot b{font-weight:600!important}
.kop b,.lt b,.pvhead b,.sh2 h2,.slip h2,.bill h2,.dcard h3,.hero .fh b{font-weight:700!important;letter-spacing:-.015em!important}
.hl-lab,.gt,.two h4,.bill .sec,.calh,.dside small,.ot th{font-weight:700!important}
.b,.tab,.sn,.menu button,.btn{font-weight:600!important}
b,strong{font-weight:700}
.slip .row b,.bill .row b{font-weight:600}
@media screen and (min-width:1280px){html:not(.pm) .sumtab th,html:not(.pm) .sumtab td{font-size:clamp(11px,.9vw,13px)!important;padding-left:4px!important;padding-right:4px!important}}
/* revisi 5: cincin & tombol tambah di HP */
@media screen{
html:not(.pm) .rmid small,html:not(.pm) .hring .mid small{font-size:10.5px!important;line-height:1.2;max-width:74%;overflow-wrap:anywhere}
html:not(.pm) .rmid b{font-size:22px;font-weight:600}
}
@media screen and (max-width:900px){html:not(.pm) .tabs .tab.add{font-size:0!important}}
/* revisi 6: cincin lebih besar di HP + tombol tambah lembar rapi */
@media screen and (max-width:700px){
html:not(.pm) .hero .hring{width:124px!important;height:124px!important}
html:not(.pm) .hero .hring .mid b{font-size:26px}
html:not(.pm) .hero .hring .mid small{font-size:10.5px!important;max-width:72%;line-height:1.2}
html:not(.pm) .hero .hl-num{letter-spacing:-.01em!important}
html:not(.pm) .tabs{padding:6px 8px!important;gap:6px!important;align-items:center!important}
html:not(.pm) .tabs .tab.add{flex:none;width:44px!important;height:44px!important;padding:0!important;border:0!important;border-radius:14px!important;background:var(--grad)!important;color:#fff!important;display:grid;place-items:center;box-shadow:0 6px 14px -6px var(--g1)}
html:not(.pm) .tabs .tab.add::before{content:'+';font-size:24px!important;font-weight:500;line-height:1;color:#fff}
html:not(.pm) .tabs .tabscroll{margin:0!important;padding:0 2px!important;gap:4px!important;scroll-snap-type:x proximity;-webkit-mask-image:linear-gradient(90deg,transparent 0,#000 var(--fl,0px),#000 calc(100% - var(--fr,0px)),transparent 100%)}
html:not(.pm) .tabs .tab{scroll-snap-align:center;flex:none}
html:not(.pm) .tabs .tab.tabsum{flex:none}
}
/* revisi 7: teks cincin tepat di tengah; tombol + bulat & center */
@media screen{
html:not(.pm) .hring .mid,html:not(.pm) .ringw .rmid{display:flex!important;flex-direction:column;align-items:center!important;justify-content:center!important;text-align:center!important;padding:0!important}
html:not(.pm) .hring .mid small,html:not(.pm) .rmid small{display:block;width:62%;max-width:62%;margin:2px auto 0!important;text-align:center!important;font-size:10px!important;line-height:1.2}
}
@media screen and (max-width:900px){
html:not(.pm) .tabs{align-items:center!important}
html:not(.pm) .tabs .tab.add{width:42px!important;height:42px!important;min-width:42px;border-radius:50%!important;margin:0 2px 0 0!important;align-self:center!important;padding:0!important;border:0!important;font-size:0!important;line-height:0;display:block!important;
 background:linear-gradient(#fff,#fff) center/16px 2.2px no-repeat,linear-gradient(#fff,#fff) center/2.2px 16px no-repeat,var(--grad)!important;box-shadow:0 6px 14px -6px var(--g1)}
html:not(.pm) .tabs .tab.add::before,html:not(.pm) .tabs .tab.add::after{content:none!important;display:none!important}
}
/* revisi 8: Rp/% sejajar dengan kolom angka; kolom lebih proporsional di HP */
@media screen and (max-width:700px){
html:not(.pm) .step .ib{display:flex!important;flex-direction:row!important;align-items:center!important;gap:6px!important;flex-wrap:nowrap!important}
html:not(.pm) .step .ib .seg{flex:none!important;width:auto!important;min-width:0!important;display:inline-flex!important;padding:2px!important;height:44px!important;box-sizing:border-box;align-items:center}
html:not(.pm) .step .ib .seg button{width:auto!important;min-width:30px!important;height:34px!important;padding:0 8px!important;font-size:12.5px!important;line-height:1}
html:not(.pm) .step .ib .rp,html:not(.pm) .step .ib .pcw{flex:1 1 0!important;min-width:0!important;width:auto!important}
html:not(.pm) .step .ib input{height:44px!important;box-sizing:border-box}
html:not(.pm) .step input:not([type=checkbox]):not([type=hidden]):not(.un):not(.en):not(.cn),html:not(.pm) .step select{height:44px!important;box-sizing:border-box;padding-top:0!important;padding-bottom:0!important}
html:not(.pm) .step select{font-size:15px!important;padding-left:12px!important;padding-right:30px!important;background-position:right 10px center!important}
}
@media screen and (max-width:700px){html:not(.pm) .step small.calc:empty{display:none!important}}
/* revisi 9: bar sheet desktop berbentuk pil lembut, bukan kotak */
@media screen and (min-width:901px){
html:not(.pm) .top-in .tabs{background:var(--soft)!important;border-radius:999px!important;padding:5px 6px!important;box-shadow:inset 0 0 0 1px var(--line)!important;overflow:hidden}
html:not(.pm) .top-in .tabs .tabscroll{border-radius:999px}
}
@media screen and (min-width:901px){
html:not(.pm) .top-in .logo{flex:1 1 0!important;min-width:max-content;white-space:nowrap}
html:not(.pm) .top-in .top-r{flex:1 1 0!important;min-width:max-content;justify-content:flex-end;white-space:nowrap}
html:not(.pm) .top-in .tabs{flex:0 1 auto!important;min-width:0;max-width:100%;margin:0 auto}
}
/* revisi 10: tab aktif & ikon edit/hapus tepat di tengah (desktop) */
@media screen and (min-width:901px){
html:not(.pm) .tabs .tab{display:inline-flex!important;align-items:center!important;justify-content:center!important;line-height:1!important}
html:not(.pm) .tabs .tab .tx{display:inline-grid!important;place-items:center;width:18px;height:18px;line-height:1!important;margin:0 0 0 6px!important;padding:0!important;font-size:13px;transform:none!important;position:static!important}
html:not(.pm) .tabs .tab.on{box-shadow:0 2px 10px -3px rgba(20,26,32,.35)!important}
}
@media screen and (min-width:901px){
html:not(.pm) .tabs .tab.add{margin:0 0 0 8px!important;align-self:center!important;height:36px!important;flex:none}
}
/* revisi 11: baris Cicilan Tetap di HP: nama | jumlah | bulan | x dalam 1 baris */
@media screen and (max-width:700px){
html:not(.pm) .step .cr{grid-template-columns:minmax(0,1.05fr) minmax(0,1.2fr) minmax(0,1.1fr) 24px!important;gap:5px!important;align-items:center}
html:not(.pm) .step .cr>.cn{grid-column:auto!important}
html:not(.pm) .step .cr input:not(.zz):not(.zy){font-size:clamp(11px,3.3cqw,13px)!important;padding-left:8px!important;padding-right:6px!important}
html:not(.pm) .step .cr .rp input:not(.zz):not(.zy){padding-left:24px!important}
html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){padding-left:8px!important;padding-right:4px!important;min-width:0}
html:not(.pm) .step .cr input.cm::-webkit-calendar-picker-indicator{display:none}
html:not(.pm) .step .cr .x,html:not(.pm) .step .cr button{width:24px!important;min-width:24px!important;padding:0!important;justify-self:center}
}
@media screen and (max-width:700px){html:not(.pm) .step .cr>.cm,html:not(.pm) .step .cr>input.cm{grid-column:auto!important;grid-row:auto!important}html:not(.pm) .step .cr>*{grid-row:auto!important}}
@media screen and (max-width:700px){
html:not(.pm) .step .cr{grid-template-columns:minmax(0,.95fr) minmax(0,1.12fr) minmax(0,1.33fr) 22px!important;gap:4px!important}
html:not(.pm) .step .cr input:not(.zz):not(.zy){font-size:clamp(10.5px,3.3cqw,13px)!important}
html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){font-size:clamp(10.5px,3.2cqw,12.5px)!important;padding-left:7px!important;padding-right:2px!important;letter-spacing:-.01em}
html:not(.pm) .step .cr .x,html:not(.pm) .step .cr button{width:22px!important;min-width:22px!important}
}
@media screen and (max-width:340px){html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){font-size:10px!important;padding-left:5px!important}}
@page{size:A4 landscape;margin:0}
@media print{
 html,body{background:#fff!important;margin:0!important;padding:0!important;height:auto!important;overflow:visible!important}
 body>header,.top,.topbar,.hero,.hint,.studio,.pvhead,.bkbar,#summary,#tabs,.tabs,.dock,.panel,.fin,.mpop,.menu,.aurora,.stepnav,.no-print,#boot,.toast,#dlg{display:none!important}
 .app,.work{display:block!important;width:auto!important;max-width:none!important;height:auto!important;max-height:none!important;padding:0!important;margin:0!important;overflow:visible!important;position:static!important;zoom:1!important;border:0!important;background:transparent!important;box-shadow:none!important;transform:none!important}
 .main,.preview,.pvscroll{display:flex!important;flex-direction:row!important;align-items:flex-start!important;width:297mm!important;max-width:none!important;height:auto!important;max-height:none!important;padding:0!important;margin:0!important;overflow:visible!important;position:static!important;zoom:1!important;border:0!important;background:transparent!important;box-shadow:none!important;transform:none!important}
 .slip,.bill{display:block!important;box-sizing:border-box!important;transform:none!important;zoom:.7071;width:209mm!important;max-width:none!important;height:295mm!important;min-height:0!important;margin:0!important;padding:14mm 16mm 8mm!important;border:0!important;border-radius:0!important;box-shadow:none!important;background:#fff!important;overflow:hidden!important;column-count:1!important;font-size:14px!important;line-height:1.4;flex:none!important;break-inside:avoid;page-break-inside:avoid}
 .bill{border-left:1px dashed #c9cdd0!important}
 .slip>*,.bill>*{break-inside:avoid;page-break-inside:avoid}
 .slip .kop,.bill .kop{padding:12px 20px!important}.slip .kop b,.bill .kop b{font-size:19px!important}
 .slip h2,.bill h2{font-size:22px!important;margin:12px 0 8px!important}
 .slip .id,.bill .id{margin-bottom:14px!important;font-size:14px!important}
 .slip .two,.slip .tot,.bill .tot,.bill .two{grid-template-columns:1fr 1fr!important}
 .slip .row,.bill .row{padding:4px 9px!important;font-size:14px!important}
 .slip h4,.bill h4{font-size:12px!important}
 .slip .tot>div,.bill .tot>div{font-size:14px!important}
 .slip .net,.bill .net{margin-top:12px!important}.slip .net span:last-child,.bill .net span:last-child{font-size:26px!important}
 .slip .ot{margin-top:12px!important;width:100%!important;table-layout:fixed}.slip .ot th,.slip .ot td{font-size:12px!important;padding:5px 2px!important;white-space:nowrap!important;overflow:hidden}.slip .ot th:first-child,.slip .ot td:first-child{white-space:normal!important}
 .bill h4.sec{margin:16px 0 4px!important}
 .slip .calh{margin:14px 0 6px!important}
 .slip .cal{gap:2px!important;grid-template-columns:repeat(16,minmax(0,1fr))!important}.slip .d{font-size:11px!important;aspect-ratio:1.3!important;min-width:0!important;overflow:hidden}
 .slip .calleg{font-size:10px!important;gap:3px 10px;flex-wrap:wrap}
 .slip .sig{margin-top:14px!important;font-size:14px!important}.slip .sig div{height:auto!important}
 .slip .note,.bill .note{margin-top:8px!important;font-size:11px!important}
 [data-needrp]::before{content:'Rp '}
 *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
}
@media print{
 html.rot,html.rot body{width:210mm!important;height:297mm!important;overflow:hidden!important}
 html.rot .app,html.rot .work{position:relative!important;width:210mm!important;height:297mm!important;overflow:hidden!important}
 html.rot .main{position:absolute!important;left:0!important;top:0!important;width:297mm!important;height:210mm!important;transform-origin:0 0!important;transform:translateX(210mm) rotate(90deg)!important}
}
@media screen{html.pm html,html.pm body{background:#fff!important;margin:0!important;padding:0!important;height:auto!important;overflow:visible!important}
html.pm body>header,html.pm .top,html.pm .topbar,html.pm .hero,html.pm .hint,html.pm .studio,html.pm .pvhead,html.pm .bkbar,html.pm #summary,html.pm #tabs,html.pm .tabs,html.pm .dock,html.pm .panel,html.pm .fin,html.pm .mpop,html.pm .menu,html.pm .aurora,html.pm .stepnav,html.pm .no-print,html.pm #boot,html.pm .toast,html.pm #dlg{display:none!important}
html.pm .app,html.pm .work{display:block!important;width:auto!important;max-width:none!important;height:auto!important;max-height:none!important;padding:0!important;margin:0!important;overflow:visible!important;position:static!important;zoom:1!important;border:0!important;background:transparent!important;box-shadow:none!important;transform:none!important}
html.pm .main,html.pm .preview,html.pm .pvscroll{display:flex!important;flex-direction:row!important;align-items:flex-start!important;width:297mm!important;max-width:none!important;height:auto!important;max-height:none!important;padding:0!important;margin:0!important;overflow:visible!important;position:static!important;zoom:1!important;border:0!important;background:transparent!important;box-shadow:none!important;transform:none!important}
html.pm .slip,html.pm .bill{display:block!important;box-sizing:border-box!important;transform:none!important;zoom:.7071;width:209mm!important;max-width:none!important;height:295mm!important;min-height:0!important;margin:0!important;padding:14mm 16mm 8mm!important;border:0!important;border-radius:0!important;box-shadow:none!important;background:#fff!important;overflow:hidden!important;column-count:1!important;font-size:14px!important;line-height:1.4;flex:none!important;break-inside:avoid;page-break-inside:avoid}
html.pm .bill{border-left:1px dashed #c9cdd0!important}
html.pm .slip>*,html.pm .bill>*{break-inside:avoid;page-break-inside:avoid}
html.pm .slip .kop,html.pm .bill .kop{padding:12px 20px!important}
html.pm .slip .kop b,html.pm .bill .kop b{font-size:19px!important}
html.pm .slip h2,html.pm .bill h2{font-size:22px!important;margin:12px 0 8px!important}
html.pm .slip .id,html.pm .bill .id{margin-bottom:14px!important;font-size:14px!important}
html.pm .slip .two,html.pm .slip .tot,html.pm .bill .tot,html.pm .bill .two{grid-template-columns:1fr 1fr!important}
html.pm .slip .row,html.pm .bill .row{padding:4px 9px!important;font-size:14px!important}
html.pm .slip h4,html.pm .bill h4{font-size:12px!important}
html.pm .slip .tot>div,html.pm .bill .tot>div{font-size:14px!important}
html.pm .slip .net,html.pm .bill .net{margin-top:12px!important}
html.pm .slip .net span:last-child,html.pm .bill .net span:last-child{font-size:26px!important}
html.pm .slip .ot{margin-top:12px!important;width:100%!important;table-layout:fixed}
html.pm .slip .ot th,html.pm .slip .ot td{font-size:12px!important;padding:5px 2px!important;white-space:nowrap!important;overflow:hidden}
html.pm .slip .ot th:first-child,html.pm .slip .ot td:first-child{white-space:normal!important}
html.pm .bill h4.sec{margin:16px 0 4px!important}
html.pm .slip .calh{margin:14px 0 6px!important}
html.pm .slip .cal{gap:2px!important;grid-template-columns:repeat(16,minmax(0,1fr))!important}
html.pm .slip .d{font-size:11px!important;aspect-ratio:1.3!important;min-width:0!important;overflow:hidden}
html.pm .slip .calleg{font-size:10px!important;gap:3px 10px;flex-wrap:wrap}
html.pm .slip .sig{margin-top:14px!important;font-size:14px!important}
html.pm .slip .sig div{height:auto!important}
html.pm .slip .note,html.pm .bill .note{margin-top:8px!important;font-size:11px!important}
html.pm [data-needrp]::before{content:'Rp '}
html.pm *{-webkit-print-color-adjust:exact;print-color-adjust:exact}}
</style><script>try{var _t=localStorage.getItem('sc_theme');if(_t==='dark'||_t==='light')document.documentElement.setAttribute('data-theme',_t)}catch(e){}<@@/script></head><body>
<header class="top no-print"><div class="top-in"><a class="logo" href="#" onclick="return false"><span class="mark">Rp</span><span class="lt"><b>Salary Calculation</b><i>Rev 1.7.0</i></span></a><nav class="tabs" id="tabs" aria-label="Sheet"></nav><div class="top-r"><span class="mini" id="mini"><u></u><b id="mini_v"></b></span><div id="savemsg" role="status"></div><div class="langsw" role="group" aria-label="Language / Bahasa"><button type="button" data-lang="id" class="on">ID</button><button type="button" data-lang="en">EN</button></div><button type="button" class="thm" id="thm" aria-label="Theme" title="Theme"></button><button class="b sav" title="Simpan Data (Ctrl + S)" onclick="saveData()">Simpan Data</button><div class="menu" id="menu"><button type="button" class="b mbtn" id="mbtn" aria-label="Aksi" aria-haspopup="true">⋯</button><div class="mpop" id="mpop"><button type="button" class="mi" onclick="document.getElementById('fi').click()"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 16V4M7 9l5-5 5 5M4 20h16"/></svg>Unggah Timesheet</button><button type="button" class="mi" onclick="printNow()"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 9V3h12v6M6 18H4v-7h16v7h-2M7 14h10v7H7z"/></svg>Cetak / PDF</button><button type="button" class="mi dng" onclick="clearAll()"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 7h16M10 11v6M14 11v6M6 7l1 13h10l1-13M9 7V4h6v3"/></svg>Hapus Data</button><p class="note">Klik <b>Simpan Data</b> (atau Ctrl + S) untuk menyimpan semua lembar di browser ini. Setiap bulan memiliki lembar sendiri pada tab di bagian bawah. <a href="#" onclick="resetSaved();return false">Hapus Semua Data Tersimpan</a></p></div></div></div></div></header>
<input type="file" id="fi" accept=".xlsx,.xls,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet,application/vnd.ms-excel" style="position:absolute;width:1px;height:1px;opacity:0;pointer-events:none" tabindex="-1">
<div class="app">
<div class="bkbar no-print" id="bkbar" style="display:none"><span><b id="bktxt"></b> Data hanya tersimpan di browser ini, jadi unduh cadangan agar tetap aman.</span><span><button class="b" onclick="exportBackup()">Unduh Cadangan</button><button class="b" onclick="snoozeBk()">Ingatkan 7 Hari Lagi</button></span></div>
<section class="hero no-print" id="hero"><div class="aurora"><i></i><i></i><i></i></div><div class="hero-in"><div class="hero-main"><p class="hello"><span class="live"></span><span id="h_hello" data-hi="Halo">Halo!</span><span class="chipw" id="h_per"></span></p><p class="hl-lab">Sisa Gaji</p><div class="hl-row"><div><b class="hl-num" id="k_s">Rp 0</b><em class="hl-sub" id="y_s"></em></div><div class="hring"><svg viewBox="0 0 120 120"><circle class="tr" cx="60" cy="60" r="52"/><circle class="br" id="h_ring" cx="60" cy="60" r="52" stroke-dasharray="326.73" stroke-dashoffset="326.73"/></svg><div class="mid"><b id="h_pct">0%</b><small>dari bersih tersisa</small></div></div></div></div><div class="tiles"><div class="tile" style="--d:#b8f3e2"><small>Penghasilan Bruto</small><b id="k_g">Rp 0</b><em id="y_g"></em></div><div class="tile" style="--d:#ffb08f"><small>Pajak Penghasilan (PPh 21)</small><b id="k_t">Rp 0</b><em id="y_t"></em></div><div class="tile" style="--d:#fff"><small>Penghasilan Bersih</small><b id="k_n">Rp 0</b><em id="y_n"></em></div></div></div><div class="flow no-print"><div class="fh"><b>Alokasi Gaji</b><small id="fl_sum"></small></div><div class="fbar" id="fbar"></div><div class="fleg" id="fleg"></div></div></section>
<div class="hint no-print" id="hint"><b>Mulai di sini</b><ol><li>Isi nama dan gaji pokok pada panel kiri.</li><li>Pilih bulan dan tahun timesheet.</li><li>Klik Unggah Timesheet atau isi jam kerja pada tabel. Slip gaji dan analisis diperbarui otomatis.</li></ol></div>
<div class="work"><div class="main">
<div class="studio no-print"><div class="stepnav" id="stepnav" role="tablist"><span class="snind" id="snind"></span><button type="button" class="sn" data-go="1"><span class="n">1</span>Profil</button><button type="button" class="sn" data-go="2"><span class="n">2</span>Gaji</button><button type="button" class="sn" data-go="3"><span class="n">3</span>Timesheet</button><button type="button" class="sn" data-go="4"><span class="n">4</span>Potongan</button><button type="button" class="sn" data-go="5"><span class="n">5</span>Pengeluaran</button><button type="button" class="sn" data-go="6"><span class="n">6</span>Kartu</button></div><div class="stepbox">
<div class="panel"><section class="step" data-step="1"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4.4 3.6-7 8-7s8 2.6 8 7"/></svg></span><div><h2>Profil</h2><p>Siapa Anda dan bulan timesheet untuk slip ini.</p></div></div><h4 class="gt">Data Karyawan</h4><div class="g">
<label>Nama Perusahaan<input id="co" placeholder="Nama perusahaan"></label><label>Nama Karyawan<input id="nama"></label>
<label>Bulan Timesheet<select id="tsm"><option value="">-<option value="1">Januari<option value="2">Februari<option value="3">Maret<option value="4">April<option value="5">Mei<option value="6">Juni<option value="7">Juli<option value="8">Agustus<option value="9">September<option value="10">Oktober<option value="11">November<option value="12">Desember</select></label><label>Tahun Timesheet<input id="tsy" type="number" placeholder="mis. 2026"></label><label>Periode Slip Gaji<input id="per" readonly></label>
<label>Status Pajak<select id="st"><optgroup label="Lajang (Tidak Kawin)"><option value="TK0" selected>TK/0 - Rp54.000.000</option><option value="TK1">TK/1 - Rp58.500.000</option><option value="TK2">TK/2 - Rp63.000.000</option><option value="TK3">TK/3 - Rp67.500.000</option></optgroup><optgroup label="Kawin"><option value="K0">K/0 - Rp58.500.000</option><option value="K1">K/1 - Rp63.000.000</option><option value="K2">K/2 - Rp67.500.000</option><option value="K3">K/3 - Rp72.000.000</option></optgroup><optgroup label="Kawin + Penghasilan Istri Digabung"><option value="KI0">K/I/0 - Rp112.500.000</option><option value="KI1">K/I/1 - Rp117.000.000</option><option value="KI2">K/I/2 - Rp121.500.000</option><option value="KI3">K/I/3 - Rp126.000.000</option></optgroup></select></label></div>
<div class="sfoot no-print"><button type="button" class="b nx" data-next>Lanjut →</button></div></section><section class="step" data-step="2"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 7h15a3 3 0 0 1 3 3v8a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3z"/><path d="M3 7V6a2 2 0 0 1 2-2h11"/><circle cx="16.5" cy="14" r="1.2"/></svg></span><div><h2>Gaji</h2><p>Gaji pokok, tunjangan, kenaikan, dan bonus.</p></div></div><h4 class="gt">Komponen Gaji</h4><div class="g">
<label>Gaji Pokok<span class="rp"><input class="mny" id="basic"  placeholder="0" type="text" inputmode="numeric"></span></label><label>Kenaikan Gaji Pokok<span class="ib"><span class="seg" role="group" title="Isi dengan nilai Rupiah atau persen" data-for="incm"><button type="button" data-m="rp">Rp</button><button type="button" data-m="pct">%</button></span><span class="rp" id="incrw"><input class="mny" id="incr" type="text" inputmode="numeric" placeholder="0"></span><span class="pcw" id="incpw" hidden><input id="incp" type="number" step="any" placeholder="0"></span></span><input type="hidden" id="incm"><small class="calc" id="incnote"></small></label><label title="Pada bulan pertama, hanya selisih gaji pokok dan tunjangan lapangan yang dihitung (ditambah tunjangan cuti jika Januari). Bulan berikutnya menghitung semua komponen.">Kenaikan Berlaku Sejak<select id="incfrom"><option value="">Aturan standar</option><option value="1">Januari</option><option value="2">Februari</option><option value="3">Maret</option><option value="4">April</option><option value="5">Mei</option><option value="6">Juni</option><option value="7">Juli</option><option value="8">Agustus</option><option value="9">September</option><option value="10">Oktober</option><option value="11">November</option><option value="12">Desember</option></select></label><label>Bonus<span class="ib"><span class="seg" role="group" title="Isi dengan nilai Rupiah atau persen" data-for="bonm"><button type="button" data-m="rp">Rp</button><button type="button" data-m="pct">%</button></span><span class="rp" id="bonrw" hidden><input class="mny" id="bonr" type="text" inputmode="numeric" placeholder="0"></span><span class="pcw" id="bonpw"><input id="bonus" type="number" step="any" placeholder="0"></span></span><input type="hidden" id="bonm"><small class="calc" id="bonnote"></small></label><p class="note" id="newbasic" style="grid-column:1/-1;margin:0"></p>
<label>Tunjangan Lapangan (% dari Gaji Pokok)<input id="fal" type="number" value="17"></label><label>Tunjangan Kesulitan (% dari Gaji Pokok)<input id="halp" type="number" step="any" value="30"></label><label>Tarif Acting/Hari<span class="rp"><input class="mny" id="arate" placeholder="0" type="text" inputmode="numeric"></span></label>
<label>Acting (Hari)<input id="adays" type="number" placeholder="0"></label><label>Pelatihan (Hari)<input id="tdays" type="number" placeholder="0"></label>
<label>THR (x)<input id="thr" type="number" step="any" placeholder="0"></label>
<label>Meugang (Jumlah)<input id="meu" type="number" placeholder="0"></label><label>Tunjangan Cuti (x)<input id="la" type="number" step="any" placeholder="0"></label></div>
<p class="note">Pajak penghasilan dihitung otomatis dengan tarif TER berdasarkan total penghasilan bruto.</p><div class="sfoot no-print"><button type="button" class="b" data-prev>← Kembali</button><button type="button" class="b nx" data-next>Lanjut →</button></div></section><section class="step" data-step="3"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg></span><div><h2>Timesheet</h2><p>Jam kerja per hari. Lembur dihitung otomatis.</p></div></div><h4 class="gt">Timesheet (Jam)</h4><div style="margin:0 0 12px"><button type="button" class="b" onclick="document.getElementById('fi').click()">Unggah Timesheet</button></div><div class="tsw"><table class="ts" id="ts"></table></div>
<div class="sfoot no-print"><button type="button" class="b" data-prev>← Kembali</button><button type="button" class="b nx" data-next>Lanjut →</button></div></section><section class="step" data-step="4"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M8 12h8"/></svg></span><div><h2>Potongan</h2><p>Potongan dan pinjaman perusahaan dari gaji.</p></div></div><h4 class="gt">Potongan</h4><div id="cuts"></div><button class="b add" onclick="addDed('cuts')">+ Tambah Potongan</button>
<h4 class="gt">Pinjaman Perusahaan</h4><div id="lns"></div><button class="b add" onclick="addDed('lns')">+ Tambah Pinjaman</button>
<div class="sfoot no-print"><button type="button" class="b" data-prev>← Kembali</button><button type="button" class="b nx" data-next>Lanjut →</button></div></section></div>
<div class="fin"><section class="step" data-step="5"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 3h12v18l-3-2-3 2-3-2-3 2z"/><path d="M9 8h6M9 12h6"/></svg></span><div><h2>Pengeluaran</h2><p>Ke mana penghasilan bersih mengalir, dan berapa yang ditabung.</p></div></div><h4 class="gt">Sisa Gaji</h4>
<div class="sgrow"><span>Penghasilan Bersih</span><b id="f_net">Rp 0</b></div>

<div class="sgrow"><input id="ccl" class="fixlbl" value="Kartu Kredit" readonly tabindex="-1" aria-label="Kartu Kredit"><b id="f_cc">Rp 0</b></div>
<div id="exp"></div><button class="b add" onclick="addEx()">+ Tambah Pengeluaran</button>

<div class="sgrow"><span>Total Pengeluaran</span><b id="f_out">Rp 0</b></div>
<div class="sgrow res"><span>Sisa Gaji</span><b id="f_left">Rp 0</b></div>
<div class="sgrow"><span>Target Tabungan Bulanan</span><span class="rp"><input class="mny" id="tgt" type="text" inputmode="numeric" placeholder="0"></span></div>
<div class="sgrow"><span>Tabungan Aktual Bulanan</span><span class="rp"><input class="mny" id="sav" type="text" inputmode="numeric" placeholder="0"></span></div>
<div class="tbar"><i id="tgtbar"></i></div><p class="note" id="tgtmsg"></p>
<div class="sgrow"><span>Sisa Setelah Tabungan</span><b id="f_rem">Rp 0</b></div>
<div class="sfoot no-print"><button type="button" class="b" data-prev>← Kembali</button><button type="button" class="b nx" data-next>Lanjut →</button></div></section><section class="step" data-step="6"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="3"/><path d="M3 10h18M7 15h4"/></svg></span><div><h2>Kartu</h2><p>Cicilan tetap dan pemakaian kartu bulan ini.</p></div></div><h4 class="gt">Cicilan Tetap Kartu Kredit</h4>
<div class="ch"><span>Nama Cicilan</span><span>Jumlah per Bulan</span><span>Sampai Bulan</span><span></span></div>
<div id="cil"></div><button class="b add" onclick="addCil()">+ Tambah Cicilan</button>
<div class="proj" id="proj"></div><p class="note" id="pmnote"></p>
<h4 class="gt">Pemakaian Kartu Kredit Bulan Ini</h4>
<div class="cards">
<div><input class="cname" id="cn0" placeholder="Nama kartu 1"><div id="use0"></div><button class="b add" onclick="addUse(0)">+ Tambah Pemakaian</button><div class="ctot"><span>Total</span><b id="ut0">Rp 0</b></div></div>
<div><input class="cname" id="cn1" placeholder="Nama kartu 2"><div id="use1"></div><button class="b add" onclick="addUse(1)">+ Tambah Pemakaian</button><div class="ctot"><span>Total</span><b id="ut1">Rp 0</b></div></div>
</div>
<div class="sfoot no-print"><button type="button" class="b" data-prev>← Kembali</button><button type="button" class="b nx" onclick="showSummary()">Buka dasbor →</button></div></section></div>
</div></div>
<div class="preview"><div class="pvhead no-print"><b>Slip gaji langsung</b><span>Diperbarui saat Anda mengetik</span></div><div class="pvscroll"><div class="slip" id="slip">
<div class="kop"><b id="o_co">Nama Perusahaan</b></div>
<h2>Slip Gaji</h2>
<table class="id"><tr><td>Nama</td><td>: <span id="o_nama">-</span></td><td>Periode Slip Gaji</td><td>: <span id="o_per"></span></td></tr>
<tr><td>Status Pajak</td><td>: <span id="o_st"></span> (<span id="o_ter"></span>)</td><td>Periode Timesheet</td><td>: <span id="o_ts"></span></td></tr></table>
<div class="two"><div><h4>Penghasilan</h4><div id="inc_l"></div></div><div><h4>Potongan</h4><div id="ded_l"></div></div></div>
<div class="tot"><div><span>Total Penghasilan</span><span id="t_inc"></span></div><div><span>Total Potongan</span><span id="t_ded"></span></div></div>
<div class="net"><span>Penghasilan Bersih</span><span id="net"></span></div>
<div class="ytdl" id="ytdl"></div>
<div class="warn no-print" id="retrowarn"></div>
<div class="recon" id="recon"></div>
<table class="ot"><tr><th>Rincian Lembur</th><th>x1.5</th><th>x2</th><th>x3</th><th>x4</th><th>Total</th></tr>
<tr><td>Jam</td><td id="h1"></td><td id="h2"></td><td id="h3"></td><td id="h4"></td><td></td></tr>
<tr><td>Jam Setara</td><td id="e1"></td><td id="e2"></td><td id="e3"></td><td id="e4"></td><td id="eT"></td></tr>
<tr><td>Jumlah</td><td id="n1"></td><td id="n2"></td><td id="n3"></td><td id="n4"></td><td id="nT"></td></tr></table>
<div id="calbox"><div class="calh">Kalender Kehadiran</div><div class="cal" id="cal"></div><div class="calleg"><span><u class="c-on"></u>On Day (Working time, Acting, Training On Day)</span><span><u class="c-off"></u>Off Day (Working time off day, Non field, Training Off Day)</span><span><u class="c-cto"></u>Off (CTO)</span></div></div>
<div class="sig"><div>Diterima oleh,<br><br><br><br>(<span id="o_nama2">__________</span>)</div><div>Disetujui oleh,<br><br><br><br>(__________)</div></div>
<div class="note">Dokumen ini dibuat otomatis dan bersifat rahasia.</div>
</div>
<section class="bill" id="bill"><div class="kop"><b id="b_co"></b></div><h2>Pengeluaran dan Sisa Gaji</h2>
<table class="id"><tr><td>Nama</td><td>: <span id="b_nama"></span></td><td>Periode Slip Gaji</td><td>: <span id="b_per"></span></td></tr></table>
<div class="two" id="b_two"><div><h4>Cicilan Tetap</h4><div id="b_cil"></div></div><div><h4>Pemakaian Kartu</h4><div id="b_use"></div></div></div>
<div class="tot"><div><span>Total Cicilan Tetap</span><span id="b_tc"></span></div><div><span>Total Pemakaian Kartu</span><span id="b_tu"></span></div></div>
<h4 class="sec">Ringkasan Pengeluaran</h4><div id="b_exp"></div>
<div class="tot"><div><span>Penghasilan Bersih (sesuai Slip Gaji)</span><span id="b_net"></span></div><div><span>Total Pengeluaran</span><span id="b_out"></span></div></div>
<div class="net"><span>Sisa Gaji</span><span id="b_left"></span></div>
<div class="ytdl" id="b_sav"></div>
<div class="ytdl" id="b_ytd"></div>
<div class="note">Dokumen ini dibuat otomatis dan bersifat rahasia.</div></section>
</div></div>
</div></div></div>
<section id="summary" class="no-print"><div class="sumwrap">
<div class="sumh"><div><div class="pills" id="sumyears"></div><p class="sumnote" id="savefolder"></p></div>
<div class="sumbtn"><button class="b setfolder" onclick="setSaveFolder()">Atur Folder Simpan</button><button class="b" onclick="exportXLSX()">Unduh Excel (.xlsx)</button><button class="b" onclick="exportCSV()">Unduh Ringkasan (CSV)</button><button class="b" onclick="exportBackup()">Unduh Cadangan</button><button class="b" onclick="$('bk').click()">Pulihkan Cadangan</button><input type="file" id="bk" style="position:absolute;width:1px;height:1px;opacity:0;pointer-events:none" tabindex="-1"></div></div>
<div id="dash" class="dash"></div>
<div id="ana"></div>
<div id="sumtables"></div>
<p class="note">Data disimpan di browser ini, terpisah untuk setiap lembar, dan tidak ikut terbawa saat file HTML dibagikan. Unduh cadangan secara berkala atau sebelum pindah komputer.</p>
</div></section>

<script>
const TER={"A":[[0,0],[5400001,0.0025],[5650001,0.005],[5950001,0.0075],[6300001,0.01],[6750001,0.0125],[7500001,0.015],[8550001,0.0175],[9650001,0.02],[10050001,0.0225],[10350001,0.025],[10700001,0.03],[11050001,0.035],[11600001,0.04],[12500001,0.05],[13750001,0.06],[15100001,0.07],[16950001,0.08],[19750001,0.09],[24150001,0.1],[26450001,0.11],[28000001,0.12],[30050001,0.13],[32400001,0.14],[35400001,0.15],[39100001,0.16],[43850001,0.17],[47800001,0.18],[51400001,0.19],[56300001,0.2],[62200001,0.21],[68600001,0.22],[77500001,0.23],[89000001,0.24],[103000001,0.25],[125000001,0.26],[157000001,0.27],[206000001,0.28],[337000001,0.29],[454000001,0.3],[550000001,0.31],[695000001,0.32],[910000001,0.33],[1400000001,0.34]],"B":[[0,0],[6200001,0.0025],[6500001,0.005],[6850001,0.0075],[7300001,0.01],[9200001,0.015],[10750001,0.02],[11250001,0.025],[11600001,0.03],[12600001,0.04],[13600001,0.05],[14950001,0.06],[16400001,0.07],[18450001,0.08],[21850001,0.09],[26000001,0.1],[27700001,0.11],[29350001,0.12],[31450001,0.13],[33950001,0.14],[37100001,0.15],[41100001,0.16],[45800001,0.17],[49500001,0.18],[53800001,0.19],[58500001,0.2],[64000001,0.21],[71000001,0.22],[80000001,0.23],[93000001,0.24],[109000001,0.25],[129000001,0.26],[163000001,0.27],[211000001,0.28],[374000001,0.29],[459000001,0.3],[555000001,0.31],[704000001,0.32],[957000001,0.33],[1405000001,0.34]],"C":[[0,0],[6600001,0.0025],[6950001,0.005],[7350001,0.0075],[7800001,0.01],[8850001,0.0125],[9800001,0.015],[10950001,0.0175],[11200001,0.02],[12050001,0.03],[12950001,0.04],[14150001,0.05],[15550001,0.06],[17050001,0.07],[19500001,0.08],[22700001,0.09],[26600001,0.1],[28100001,0.11],[30100001,0.12],[32600001,0.13],[35400001,0.14],[38900001,0.15],[43000001,0.16],[47400001,0.17],[51200001,0.18],[55800001,0.19],[60400001,0.2],[66700001,0.21],[74500001,0.22],[83200001,0.23],[95600001,0.24],[110000001,0.25],[134000001,0.26],[169000001,0.27],[221000001,0.28],[390000001,0.29],[463000001,0.3],[561000001,0.31],[709000001,0.32],[965000001,0.33],[1419000001,0.34]]};
const ST={TK0:'A',TK1:'A',K0:'A',TK2:'B',TK3:'B',K1:'B',K2:'B',K3:'C',KI0:'A',KI1:'B',KI2:'B',KI3:'C'};
const DEF=[[null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null]];
// PURE-START
function compute(p){
 const basic=p.basic+(p.incr||0), fal=basic*p.fal/100, base=basic+fal;
 let H=0,I=0,J=0,K=0,hal=0;
 p.rows.forEach((r,ri)=>{
  const [D,E,F,G]=r; const has=v=>v!==null&&v!==''&&!isNaN(v);
  if(has(F))hal++; if(has(G))hal++;
  r.calc=[null,null,null,null];r.t='';r.h=null;
  if(has(E)||has(G)){const j=has(E)?+E:+G;
   r.t='on';r.h=j;if(j>7){r.calc[0]=1;r.calc[1]=j-8}else r.calc[0]=0}
  else if(has(D)||has(F)){const j=has(D)?+D:+F;r.t='off';r.h=j;
   if(j>7){r.calc[1]=7;r.calc[2]=1;r.calc[3]=j-8}else r.calc[1]=j}
  {const f=p.flags&&p.flags[ri];if(f)r.t=f}
  H+=r.calc[0]||0;I+=r.calc[1]||0;J+=r.calc[2]||0;K+=r.calc[3]||0;
 });
 const eq=[H*1.5,I*2,J*3,K*4], nom=eq.map(h=>base/173*h), lembur=nom.reduce((a,b)=>a+b,0);
 const halAmt=hal*((p.halp/100)*basic/30), acting=p.arate*p.adays, training=p.tdays*(basic/30);
 const bonusPct=p.bonusAmt>0?p.bonusAmt:Math.round(p.bonus/100*(p.bonusBasis!=null?p.bonusBasis:p.basic)/1000)*1000,bonus=bonusPct+p.meu*295000+base*p.thr+basic*p.la;
 const gross=lembur+halAmt+basic+fal+acting+training+bonus;
 const ter=ST[p.st], tbl=TER[ter]; let rate=0;
 for(const [s,r] of tbl){if(gross>=s)rate=r;else break}
 const tax=(p.taxOverride!=null)?p.taxOverride:gross*rate;
 const dedList=[[(p.taxOverride!=null?p.taxLabel:'Pajak PPh 21 (TER '+(rate*100).toFixed(2).replace(/\.?0+$/,'')+'%)'),tax],...p.cuts.map(c=>[c.k||'Potongan',c.v]),...p.loans.map(l=>[l.k||'Pinjaman',l.v])];
 const totDed=dedList.reduce((a,b)=>a+b[1],0);
 return {basic,fal,lembur,halAmt,acting,training,bonus,bonusPct,gross,ter,rate,tax,mode:(p.taxOverride!=null?'rec':'ter'),dedList,totDed,net:gross-totDed,H,I,J,K,eq,nom,days:p.rows.map(r=>({t:r.t,h:r.h}))};
}
let TF=[],TR=[];function setTR(a){TR=(a||[]).map(x=>x?x.slice():['','']);document.querySelectorAll('#ts input[data-tr]').forEach(e=>{const q=e.dataset.tr.split(':');e.value=(TR[q[0]]||[])[q[1]]??''})}
const ATT_ON=[1001,1002,1005,1007,1105],ATT_OFF=[2001,2002,2005,2007,2105];
function mapAttendance(src){
 const rows=Array.from({length:31},()=>[null,null,null,null]);let c95=0,c2105=0;const flags=Array(31).fill(''),trs=Array.from({length:31},()=>['','']);
 src.forEach(s=>{
  if(s.m===''||s.m==null)return;
  const d=parseInt(String(s.m).split('/')[0])||0; if(d<1||d>31)return;
  const k=parseInt(s.o)||0, q=parseFloat(s.q), j=isNaN(q)?0:q, r=rows[d-1];
  if(ATT_ON.includes(k))flags[d-1]='on';else if(ATT_OFF.includes(k)&&!flags[d-1])flags[d-1]='off';
  if(k===1001){if(j===9.5){r[3]=7;c95++}else r[3]=j}
  else if(k===2001)r[2]=j;
  else if(k===1002||k===1005||k===1007)r[1]=j;
  else if(k===2002||k===2005||k===2007)r[0]=j;
  else if(k===2105){c2105++;trs[d-1][0]=j>0?j:1}
  else if(k===1105)trs[d-1][1]=j>0?j:1;
  if(s.x&&/\bCTO\b/i.test(s.x)&&flags[d-1]!=='on')flags[d-1]='cto';
 });
 return {rows,c95,c2105,flags,trs};
}
function derivePeriod(src){for(const s of src){const p=String(s.m||'').split('/');if(p.length>=3){const mo=parseInt(p[1]);let y=parseInt(p[2]);if(mo>=1&&mo<=12&&y){if(y<100)y+=2000;return{mo,y}}}}return null}
function monthIdx(s){const m=/^(\d{4})-(\d{2})$/.exec(s||'');return m?(+m[1])*12+(+m[2])-1:null}
function cilTotal(items,pm,j){return items.reduce((a,i)=>{const e=monthIdx(i.m);return a+((pm===null||e===null||e>=pm+j)?i.a:0)},0)}
function finance(p){const cil=cilTotal(p.items,p.pm,0),use=p.use.reduce((a,b)=>a+b,0),cc=cil+use;
 const out=p.extra+cc;return{cil,use,cc,out,left:p.net-out}}
const PTKP={TK0:54000000,TK1:58500000,TK2:63000000,TK3:67500000,K0:58500000,K1:63000000,K2:67500000,K3:72000000,KI0:112500000,KI1:117000000,KI2:121500000,KI3:126000000};
function pph17(pkp){const L=[[60e6,.05],[250e6,.15],[500e6,.25],[5e9,.30],[Infinity,.35]];let prev=0,tax=0;
 for(const[cap,r]of L){const w=Math.min(pkp,cap)-prev;if(w>0)tax+=w*r;prev=cap;if(pkp<=cap)break}return tax}
function annualRecon(st,grossYear,paid){const ptkp=PTKP[st]||0,pkp=Math.max(0,Math.floor((grossYear-ptkp)/1000)*1000),tax=pph17(pkp);return{ptkp,pkp,tax,paid,des:tax-paid}}
// PURE-END
const BLN=['Januari','Februari','Maret','April','Mei','Juni','Juli','Agustus','September','Oktober','November','Desember'];
const $=id=>document.getElementById(id), rp=n=>(n<0?'-':'')+'Rp '+Math.abs(Math.round(n)).toLocaleString('id-ID'), parse=e=>parseFloat(e.classList.contains('mny')?e.value.replace(/\./g,''):e.value)||0,num=id=>parse($(id));
const ts=$('ts');
ts.innerHTML='<tr><th>Tgl</th><th>Non field<br>during off</th><th>Non field<br>during on</th><th>Working time<br>off day</th><th>Working time</th><th>Training<br>off day</th><th>Training<br>on day</th><th>x1.5</th><th>x2</th><th>x3</th><th>x4</th></tr>'+
DEF.map((r,i)=>'<tr><td>'+(i+1)+'</td>'+r.map((v,k)=>'<td><input type="number" step="any" data-r="'+i+'" data-c="'+k+'" value="'+(v??'')+'"></td>').join('')+'<td><input type="number" step="any" data-tr="'+i+':0"></td><td><input type="number" step="any" data-tr="'+i+':1"></td><td class="c"></td><td class="c"></td><td class="c"></td><td class="c"></td></tr>').join('');
function esc(s){return String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]))}
function cilLine(i){const e=monthIdx(i.m);return '<div class="row"><span>'+esc(i.n||'Cicilan')+(e!==null?'<small class="until">Sampai '+BLN[e%12].slice(0,3)+' '+Math.floor(e/12)+'</small>':'')+'</span><span>'+rp(i.a)+'</span></div>'}
function fmtNum(v){const n=Math.round(parseFloat(v));return(isNaN(n)||!n)?'':n.toLocaleString('id-ID')}
function fmt(e){const pos=e.selectionStart,old=e.value,d=old.replace(/\D/g,''),f=d?Number(d).toLocaleString('id-ID'):'';
 if(f!==old){const before=old.slice(0,pos).replace(/\D/g,'').length;e.value=f;let n=0,p=0;while(p<f.length&&n<before){if(/\d/.test(f[p]))n++;p++}e.setSelectionRange(p,p)}}
const RM=matchMedia('(prefers-reduced-motion: reduce)').matches;
function anim(id,v){const el=$(id),from=el._v||0;el._v=v;cancelAnimationFrame(el._r);if(RM||from===v||document.hidden){el.textContent=rp(v);return}
 const t0=performance.now(),step=t=>{const k=Math.min(1,(t-t0)/320),e=1-Math.pow(1-k,3);el.textContent=rp(from+(v-from)*e);if(k<1)el._r=requestAnimationFrame(step);else el.textContent=rp(v)};el._r=requestAnimationFrame(step)}
function setBar(parts,tot){const bar=$('fbar');const ch=[...bar.children];while(ch.length<parts.length){const i=document.createElement('i');i.style.width='0%';bar.appendChild(i);ch.push(i);void i.offsetWidth}while(ch.length>parts.length)ch.pop().remove();parts.forEach((x,k)=>{const i=ch[k];i.style.background=x[2];i.title=x[0];i.style.width=(x[1]/tot*100)+'%'})}
function renderFlow(c,z,p){const sum=a=>a.reduce((s,x)=>s+x.v,0);
 const parts=[['Pajak',c.tax,'var(--ctax)'],['Potongan Lainnya',sum(p.cuts),'var(--ccut)'],['Pinjaman Perusahaan',sum(p.loans),'var(--cloan)'],['Kartu Kredit',z.cc,'var(--ccc)'],['Pengeluaran Lainnya',z.out-z.cc,'var(--coth)'],...(num('sav')>0?[['Tabungan Aktual',Math.min(num('sav'),Math.max(z.left,0)),'var(--good)'],['Sisa Setelah Tabungan',Math.max(z.left-num('sav'),0),'var(--acc)']]:[['Sisa Gaji',Math.max(z.left,0),'var(--acc)']])].filter(x=>x[1]>0);
 const tot=parts.reduce((s,x)=>s+x[1],0);
 if(!tot){$('fbar').innerHTML='';$('fleg').innerHTML='<span>Isi data untuk melihat alokasi gaji.</span>';$('fl_sum').textContent='';return}
 setBar(parts,tot);
 $('fleg').innerHTML=parts.map(x=>'<span><u style="background:'+x[2]+'"></u>'+x[0]+' <b>'+rp(x[1])+'</b> <em>'+Math.round(x[1]/tot*100)+'%</em></span>').join('');
 $('fl_sum').textContent=z.left<0?'Pengeluaran melebihi penghasilan bersih sebesar '+rp(-z.left):'Dari penghasilan bruto sebesar '+rp(c.gross)}
function renderCal(c){const mm=parseInt($('tsm').value),yy=parseInt($('tsy').value),dim=(mm&&yy)?new Date(yy,mm,0).getDate():31;
 $('calbox').style.display=c.days.some(d=>d.t)?'':'none';
 $('cal').innerHTML=c.days.slice(0,dim).map((d,i)=>'<div class="d'+(d.t?' c-'+d.t:'')+'"><small>'+(i+1)+'</small><b>'+(d.t&&d.h!=null?d.h:'')+'</b></div>').join('')}
function stLabel(v){return String(v||'').replace(/^(TK|K)(I?)(\d)$/,(m,a,i,d)=>a+'/'+(i?'I/':'')+d)}
function line(l,v){return '<div class="row"><span>'+esc(l)+'</span><span>'+rp(v)+'</span></div>'}
function tsText(){const m=parseInt($('tsm').value),y=parseInt($('tsy').value);return m?BLN[m-1]+(y?' '+y:''):'-'}
function updatePer(){const m=parseInt($('tsm').value),y=parseInt($('tsy').value);$('per').value=m?BLN[m%12]+(y?' '+(m===12?y+1:y):''):''}
function render(){$('ccl').value='Kartu Kredit';syncModes();updatePer();renderTabs();
 const rows=DEF.map(()=>[null,null,null,null]);
 ts.querySelectorAll('input[data-c]').forEach(e=>{rows[e.dataset.r][e.dataset.c]=e.value===''?null:+e.value});
  ts.querySelectorAll('input[data-tr]').forEach(e=>{const q=e.dataset.tr.split(':');(TR[q[0]]=TR[q[0]]||['',''])[q[1]]=e.value});
 const p={rows,flags:TF,st:$('st').value,basic:num('basic'),incr:effIncr(num('basic'),num('incr'),num('incp'),modeOf('incm','rp')),incfrom:$('incfrom').value,fal:num('fal'),halp:num('halp'),arate:num('arate'),adays:num('adays'),tdays:num('tdays'),bonus:modeOf('bonm','pct')==='pct'?num('bonus'):0,bonusAmt:modeOf('bonm','pct')==='rp'?num('bonr'):0,thr:num('thr'),meu:num('meu'),la:num('la'),cuts:dedData('cuts'),loans:dedData('lns')};
 let c;
 const salaryNow=salaryPeriodFromTimesheet($('tsm').value,$('tsy').value);
 let retro={amount:0,months:[],label:''};
 // Jika kenaikan basic berlaku mulai Juli, gaji Juli masih dihitung memakai basic lama
 // (karena timesheet Juni), sedangkan selisih basic ditambahkan sebagai baris terpisah.
 // Mulai bulan berikutnya basic otomatis menjadi basic baru.
 if(p.incfrom&&p.incr&&salaryNow){const X=+p.incfrom,M=salaryNow.month;
   if(M<X){const oi=p.incr;p.incr=0;c=compute(p);p.incr=oi;retro={amount:0,months:[],label:''}}
   else if(M===X){const r=raiseFirstMonth(p,'Selisih '+BLN[M-1],M===1);c=r.c;retro=r.retro}
   else{c=compute(p);retro=retroRange(p.basic+p.incr,X,M-1,salaryNow.year);
    if(retro.amount)retro.label='Selisih '+SH[X-1]+(M-1>X?'–'+SH[M-2]:'')}
  }else if(salaryNow&&salaryNow.month===7&&p.incr){
  const r=raiseFirstMonth(p,'Selisih '+BLN[salaryNow.index]);c=r.c;retro=r.retro;
 }else{
  c=compute(p);
  retro=retroForApril(p.basic+(p.incr||0));
 }
 if(retro.amount){
  c.retro=retro.amount;
  c.retroLabel=retro.label||'Rapel Gaji';
  c.gross+=retro.amount;
  c.tax=null;
  // TER dihitung ulang atas bruto setelah selisih ditambahkan.
  const tbl=TER[c.ter]; let rate=0; for(const [s,r] of tbl){if(c.gross>=s)rate=r;else break}
  c.rate=rate;c.tax=c.gross*rate;c.mode='ter';
  c.dedList[0]=['Pajak PPh 21 (TER '+(rate*100).toFixed(2).replace(/\.?0+$/,'')+'%)',c.tax];
  c.totDed=c.dedList.reduce((a,b)=>a+b[1],0);c.net=c.gross-c.totDed;
 }
 const rc=reconFor(c.gross,p.st);
 if(rc){p.taxOverride=rc.des;p.taxLabel=rc.des<0?'PPh 21 Desember (Lebih Potong)':'PPh 21 Desember (Rekonsiliasi Tahunan)';c=compute(p)}
 [...ts.rows].slice(1).forEach((tr,i)=>{for(let k=0;k<4;k++)tr.cells[7+k].textContent=rows[i].calc[k]??''});
 $('o_co').textContent=$('co').value||'Nama Perusahaan';$('o_nama').textContent=$('o_nama2').textContent=$('nama').value||'-';
 if(!$('nama').value)$('o_nama2').textContent='__________';
 $('o_per').textContent=$('per').value;$('o_ts').textContent=tsText();$('o_st').textContent=stLabel(p.st);$('o_ter').textContent=c.mode==='rec'?'Rekonsiliasi Tahunan':'TER '+c.ter;
 let inc=line('Gaji Pokok',c.basic)+line('Tunjangan Lapangan',c.fal)+line('Lembur',c.lembur)+line('Tunjangan Kesulitan',c.halAmt);
 if(c.acting)inc+=line('Tunjangan Acting',c.acting);if(c.training)inc+=line('Pelatihan',c.training);if(c.bonus)inc+=line('Bonus / THR / Meugang / Tunjangan Cuti',c.bonus);if(c.retro)inc+=line(c.retroLabel||'Rapel Gaji',c.retro);
 $('inc_l').innerHTML=inc;
 $('ded_l').innerHTML=c.dedList.filter((d,i)=>i<1||d[1]).map(d=>line(d[0],d[1])).join('');
 $('t_inc').textContent=rp(c.gross);$('t_ded').textContent=rp(c.totDed);$('net').textContent=rp(c.net);anim('k_g',c.gross);anim('k_t',c.tax);anim('k_n',c.net);
 [c.H,c.I,c.J,c.K].forEach((v,i)=>{$('h'+(i+1)).textContent=v;$('e'+(i+1)).textContent=c.eq[i];$('n'+(i+1)).textContent=rp(c.nom[i])});
 const z=renderFin(c.net);LAST={gross:c.gross,tax:c.tax,net:c.net,left:z.left,retro:c.retro||0,cc:z.cc,oth:z.out-z.cc,loan:p.loans.reduce((a,x)=>a+x.v,0),cut:p.cuts.reduce((a,x)=>a+x.v,0),tgt:num('tgt'),sav:num('sav'),lines:{inc:incList(c),ded:c.dedList.map(d=>[d[0],d[1]])},exl:[[$('ccl').value||'Kartu Kredit',z.cc],...exData().filter(e=>e.a).map(e=>[e.n||'Pengeluaran',e.a])]};
 {const tg=num('tgt'),sv=num('sav'),bs=sv>0?sv:z.left,src=sv>0?' (dari tabungan aktual).':' (dari sisa gaji).';
 $('tgtbar').style.width=tg>0?Math.max(0,Math.min(100,bs/tg*100))+'%':'0%';
 $('tgtmsg').textContent=tg>0?(bs>=tg?'Target tercapai, '+rp(bs-tg)+' di atas target'+src:rp(tg-bs)+' kurang dari target'+src):"Isi target untuk melihat progres bulan ini.";
 $('f_rem').textContent=rp(z.left-sv);$('f_rem').style.color=z.left-sv<0?'var(--bad)':'';
 $('b_sav').innerHTML=sv>0?'<b>Tabungan</b><span>Tabungan Aktual <i>'+rp(sv)+'</i></span><span>Sisa Setelah Tabungan <i>'+rp(z.left-sv)+'</i></span>':''}$('incnote').textContent=(modeOf('incm','rp')==='pct'&&p.incr)?'= '+rp(p.incr):'';$('bonnote').textContent=(modeOf('bonm','pct')==='pct'&&c.bonusPct)?'= '+rp(c.bonusPct):'';$('newbasic').textContent=p.incr>0?'Gaji pokok baru: '+rp(p.basic+p.incr)+' (naik '+rp(p.incr)+')':'';$('hint').style.display=c.gross>0?'none':'';$('retrowarn').textContent=(retro.missing&&retro.missing.length&&retro.amount)?'Lembar '+retro.missing.join(', ')+' belum tersedia, sehingga selisih kenaikan hanya dihitung dari lembar yang tersedia.':'';renderYTD();renderRecon(rc);renderFlow(c,z,p);renderCal(c);$('eT').textContent=c.eq.reduce((a,b)=>a+b,0);$('nT').textContent=rp(c.lembur);
}
$('fi').addEventListener('change',e=>{const f=e.target.files[0];if(!f)return;
 if(typeof XLSX==='undefined'){loadXLSX(()=>$('fi').dispatchEvent(new Event('change')));return}
 const rd=new FileReader();rd.onload=ev=>{try{
  const wb=XLSX.read(ev.target.result,{type:'array'}),ws=wb.Sheets[wb.SheetNames.find(n=>{const w=wb.Sheets[n];return w&&[4,5,6,7,8,9,10].some(r=>w['M'+r])})||wb.SheetNames[0]];
  const g=(c,r,raw)=>{const x=ws[c+r];return x?(raw||x.w===undefined?x.v:x.w):''};
  const src=[];for(let r=4;r<=34;r++)src.push({m:g('M',r),o:g('O',r,1),q:g('Q',r,1),x:'ABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('').map(c=>g(c,r)).join(' ')});
  if(!src.some(s=>s.m!==''&&s.m!=null)){alert('Data absensi tidak ditemukan di file ini (kolom M/O/Q baris 4-34). Data di tabel tidak diubah.');e.target.value='';return}
  const m=mapAttendance(src),pd=derivePeriod(src);
  if(pd){$('tsm').value=pd.mo;$('tsy').value=pd.y}
  ts.querySelectorAll('input[data-c]').forEach(i=>{const v=m.rows[i.dataset.r][i.dataset.c];i.value=v===null?'':v});
  TF=m.flags;setTR(m.trs);$('adays').value=m.c95;$('tdays').value=m.c2105;
  let del=0;if(pd){const pm2=pd.y*12+pd.mo;document.querySelectorAll('#cil .cr').forEach(r=>{const e=monthIdx(r.querySelector('.cm').value);if(e!==null&&e<pm2){r.remove();del++}})}
  $('savemsg').textContent=del?del+' cicilan yang sudah berakhir dihapus otomatis. Klik Simpan Data untuk menyimpan perubahan.':'';render();
  }catch(err){alert('Gagal membaca file: '+err.message)}e.target.value=''};rd.readAsArrayBuffer(f)});
function addCil(d){const r=document.createElement('div');r.className='cr';
 r.innerHTML='<input class="cn" placeholder="Nama cicilan"><span class="rp"><input class="mny ca"  placeholder="0" type="text" inputmode="numeric"></span><input class="cm" type="month" placeholder="2027-02"><button class="x" aria-label="Hapus baris" onclick="this.parentNode.remove();render()">✕</button>';
 if(d){r.querySelector('.cn').value=d.n||'';r.querySelector('.ca').value=fmtNum(d.a);r.querySelector('.cm').value=d.m||''}$('cil').appendChild(r)}
function useData(k){return[...document.querySelectorAll('#use'+k+' .ur')].map(r=>({n:r.querySelector('.un').value,a:parse(r.querySelector('.ua'))}))}
function addUse(k,d){const r=document.createElement('div');r.className='ur';
 r.innerHTML='<input class="un" placeholder="Keterangan"><span class="rp"><input class="mny ua"  placeholder="0" type="text" inputmode="numeric"></span><button class="x" aria-label="Hapus baris" onclick="this.parentNode.remove();render()">✕</button>';
 if(d){r.querySelector('.un').value=d.n||'';r.querySelector('.ua').value=fmtNum(d.a)}$('use'+k).appendChild(r)}
const TC={'Cicilan emas':'Cicilan Emas','Cicilan rumah':'Cicilan Rumah','Cicilan mobil':'Cicilan Mobil','Expense rumah':'Pengeluaran Rumah Tangga','Expense bayi':'Pengeluaran Anak','Pengeluaran Rumah':'Pengeluaran Rumah Tangga','Pengeluaran Bayi':'Pengeluaran Anak','Kartu kredit (cicilan tetap + pemakaian bulan ini)':'Kartu Kredit (Cicilan Tetap + Pemakaian Bulan Ini)','Gold Installment':'Cicilan Emas','Home Installment':'Cicilan Rumah','Vehicle Installment':'Cicilan Mobil','Household Expense':'Pengeluaran Rumah Tangga','Child Expense':'Pengeluaran Anak','Spare':'Cadangan','Expense':'Pengeluaran','Credit Card (Fixed Installments + Current Usage)':'Kartu Kredit (Cicilan Tetap + Pemakaian Bulan Ini)'};
const EXD=['Cadangan','Cicilan Emas','Cicilan Rumah','Cicilan Mobil','Pengeluaran','Pengeluaran Rumah Tangga','Pengeluaran Anak'];
function addEx(d){const r=document.createElement('div');r.className='er';
 r.innerHTML='<input class="en" placeholder="Keterangan"><span class="rp"><input class="mny ea"  placeholder="0" type="text" inputmode="numeric"></span><button class="x" aria-label="Hapus baris" onclick="this.parentNode.remove();render()">✕</button>';
 if(d){r.querySelector('.en').value=d.n||'';r.querySelector('.ea').value=fmtNum(d.a)}$('exp').appendChild(r)}
function exData(){return[...document.querySelectorAll('#exp .er')].map(r=>({n:r.querySelector('.en').value,a:parse(r.querySelector('.ea'))}))}
const PH={cuts:'Keterangan potongan (mis. BPJS)',lns:'Keterangan pinjaman (mis. kendaraan)'};
function addDed(box,d){const r=document.createElement('div');r.className='pr';
 r.innerHTML='<input class="pn" placeholder="'+PH[box]+'"><span class="rp"><input class="mny pa"  placeholder="0" type="text" inputmode="numeric"></span><button class="x" aria-label="Hapus baris" onclick="this.parentNode.remove();render()">✕</button>';
 if(d){r.querySelector('.pn').value=d.k||'';r.querySelector('.pa').value=fmtNum(d.v)}$(box).appendChild(r)}
function dedData(box){return[...document.querySelectorAll('#'+box+' .pr')].map(r=>({k:r.querySelector('.pn').value,v:parse(r.querySelector('.pa'))}))}
function initFin(){$('cuts').innerHTML='';$('lns').innerHTML='';$('ccl').value='Kartu Kredit (Cicilan Tetap + Pemakaian Bulan Ini)';$('exp').innerHTML='';EXD.forEach(n=>addEx({n}));$('cil').innerHTML='';for(let i=0;i<3;i++)addCil();[0,1].forEach(k=>{$('use'+k).innerHTML='';for(let i=0;i<3;i++)addUse(k)})}
function cilData(){return[...document.querySelectorAll('#cil .cr')].map(r=>({n:r.querySelector('.cn').value,a:parse(r.querySelector('.ca')),m:r.querySelector('.cm').value}))}
function useSum(k){return[...document.querySelectorAll('#use'+k+' .ua')].reduce((a,e)=>a+parse(e),0)}
function renderFin(net){const mm=parseInt($('tsm').value),yy=parseInt($('tsy').value),pm=(mm&&yy)?yy*12+mm:null,items=cilData(),use=[useSum(0),useSum(1)];
 const z=finance({net,items,pm,use,extra:exData().reduce((a,e)=>a+e.a,0)});
 $('ut0').textContent=rp(use[0]);$('ut1').textContent=rp(use[1]);
 $('f_net').textContent=rp(net);$('f_cc').textContent=rp(z.cc);$('f_out').textContent=rp(z.out);anim('f_left',z.left);anim('k_s',z.left);
 $('f_left').style.color=$('k_s').style.color=z.left<0?'var(--bad)':'';
 const pv=[0,1,2,3,4,5,6,7].map(j=>cilTotal(items,pm,j)),pmax=Math.max(...pv,1);
 $('proj').innerHTML=pv.map((v,j)=>'<div><span class="pb"><i style="height:'+Math.max(2,Math.round(v/pmax*34))+'px"></i></span><small>'+(pm===null?(j?'+'+j+' bln':'Bulan ini'):BLN[(pm+j)%12].slice(0,3)+' '+Math.floor((pm+j)/12))+'</small><b>'+rp(v)+'</b></div>').join('');
 const act=items.filter(i=>(i.a||i.n)&&(pm===null||monthIdx(i.m)===null||monthIdx(i.m)>=pm));
 $('b_co').textContent=$('co').value||'Nama Perusahaan';$('b_nama').textContent=$('nama').value||'-';$('b_per').textContent=$('per').value||'-';
 $('b_cil').innerHTML=act.length?act.map(cilLine).join(''):'<div class="row"><span>-</span><span></span></div>';
 const cols=act.length>16?3:act.length>8?2:1;$('b_cil').style.columnCount=cols;$('b_cil').style.columnGap='20px';$('b_two').classList.toggle('wide',cols>1);
 let bu='';[0,1].forEach(k=>{if(use[k])bu+=line($('cn'+k).value||'Kartu '+(k+1),use[k])});
 $('b_use').innerHTML=bu||'<div class="row"><span>-</span><span></span></div>';
 $('b_tc').textContent=rp(z.cil);$('b_tu').textContent=rp(z.use);const ex=[[$('ccl').value||'Kartu Kredit',z.cc],...exData().map(e=>[e.n||'Pengeluaran',e.a])];
 $('b_exp').innerHTML=ex.filter(e=>e[1]).map(e=>line(e[0],e[1])).join('')||'<div class="row"><span>-</span><span></span></div>';
 $('b_net').textContent=rp(net);$('b_out').textContent=rp(z.out);$('b_left').textContent=rp(z.left);
 $('pmnote').textContent=pm===null?'Isi bulan dan tahun timesheet agar cicilan mengikuti bulan slip gaji. Untuk saat ini, semua cicilan dianggap aktif.':'Cicilan tetap aktif sampai bulan yang diisi. Kolom pertama adalah bulan slip gaji saat ini.';return z}
const KEEP=['co','nama','tsm','tsy','st','basic','incr','fal','halp','arate','adays','tdays','bonus','thr','meu','la','cn0','cn1','tgt','sav','incfrom','incp','incm','bonr','bonm'],KEY='slipgaji_v1',KEY2='slipgaji_v2';
initFin();
let LAST=null,dirty=false,sumView=false,tabSig='',ST8={active:null,sheets:[]};
const uid=()=>'s'+Date.now().toString(36)+Math.random().toString(36).slice(2,5);
function modeOf(id,d){return $(id).value||d}
function effIncr(b,r,p,m){return m==='pct'?Math.ceil((b||0)*(p||0)/100/1000-1e-9)*1000:(r||0)}
function syncModes(){[['incm','rp','incrw','incpw'],['bonm','pct','bonrw','bonpw']].forEach(([id,d,rw,pw])=>{const m=modeOf(id,d);$(rw).hidden=m!=='rp';$(pw).hidden=m!=='pct';document.querySelectorAll('.seg[data-for="'+id+'"] button').forEach(b=>b.classList.toggle('on',b.dataset.m===m))})}
document.addEventListener('click',e=>{const b=e.target.closest&&e.target.closest('.seg button');if(!b)return;const id=b.parentNode.dataset.for;$(id).value=b.dataset.m;$(id).dispatchEvent(new Event('input',{bubbles:true}))});
function collect(){const o={};KEEP.forEach(i=>o[i]=$(i).classList.contains('mny')?parse($(i)):$(i).value);o.cil=cilData();o.cuts=dedData('cuts');o.lns=dedData('lns');o.ex=exData();o.ccl=$('ccl').value;o.ts=[...ts.querySelectorAll('input[data-c]')].map(e=>e.value);o.use=[useData(0),useData(1)];o.tf=TF.slice();o.tr=TR.slice();o.calc=LAST;return o}
function normSnap(o){o=o||{};const n={...o};
 if(o.incr===undefined&&o.inc!==undefined)n.incr=Math.round((parseFloat(o.basic)||0)*(parseFloat(o.inc)||0)/100);
 n.cuts=o.cuts||[['BPJS','bpjs'],['JHT','jht'],['TKJP','tkjp'],['Potongan','ded'],['Lainnya','sp']].filter(([,k])=>parseFloat(o[k])>0).map(([k,key])=>({k,v:parseFloat(o[key])}));
 n.lns=o.lns||[1,2,3,4].filter(i=>parseFloat(o['l'+i])>0||o['k'+i]).map(i=>({k:o['k'+i]||'Pinjaman '+i,v:parseFloat(o['l'+i])||0}));
 const old={xsp:'Cadangan',xemas:'Cicilan Emas',xrumah:'Cicilan Rumah',xmobil:'Cicilan Mobil',xexp:'Pengeluaran',xexpr:'Pengeluaran Rumah Tangga',xbayi:'Pengeluaran Anak'};
 n.ex=Array.isArray(o.ex)?o.ex.map(d=>({n:TC[d.n]||d.n,a:d.a})):(Object.keys(old).some(k=>o[k]!==undefined)?Object.keys(old).map(k=>({n:old[k],a:parseFloat(o[k])||0})):null);
 n.ccl=o.ccl?(TC[o.ccl]||o.ccl):'';n.cil=o.cil||[];n.ts=o.ts||[];n.use=o.use||[[],[]];return n}
function resetForm(){TF=[];setTR([]);document.querySelectorAll('.panel input,.panel select,.fin input').forEach(e=>{if(e.type!=='file')e.value=''});initFin();$('fal').value=17;$('halp').value=30;$('st').value='TK0'}
function applySnap(o){if(!o)return;const n=normSnap(o);TF=(n.tf||[]).slice();setTR(n.tr);
 KEEP.forEach(i=>{if(n[i]!==undefined)$(i).value=$(i).classList.contains('mny')?fmtNum(n[i]):n[i]});
 if(n.ccl)$('ccl').value=n.ccl;
 n.cuts.forEach(d=>addDed('cuts',d));n.lns.forEach(d=>addDed('lns',d));
 if(n.ex){$('exp').innerHTML='';n.ex.forEach(d=>addEx(d))}
 if(n.cil.length){$('cil').innerHTML='';n.cil.forEach(d=>addCil(d))}
 if(n.ts.length)ts.querySelectorAll('input[data-c]').forEach((e,i)=>{e.value=n.ts[i]??''});
 [0,1].forEach(k=>{if(n.use[k]&&n.use[k].length){$('use'+k).innerHTML='';n.use[k].forEach(d=>addUse(k,d))}})}
const cur=()=>ST8.sheets.find(s=>s.id===ST8.active);
function stash(){const s=cur();if(s)s.data=collect()}
function persist(){try{localStorage.setItem(KEY2,JSON.stringify(ST8));return true}catch(e){return false}}
function save(){stash();return persist()}
function saveData(){const m=$('savemsg'),ok=save();if(ok){dirty=false;bkCheck()}m.textContent=ok?'✓ Semua lembar tersimpan. Data dimuat otomatis saat file ini dibuka kembali.':'Gagal menyimpan (penyimpanan browser diblokir).';m.style.color=ok?'var(--good)':'var(--bad)'}
function sheetLabel(s,i){if(s.name)return s.name;let mm,yy;if(s.id===ST8.active){mm=parseInt($('tsm').value);yy=parseInt($('tsy').value)}else{mm=parseInt(s.data&&s.data.tsm);yy=parseInt(s.data&&s.data.tsy)}
 return mm?BLN[mm%12].slice(0,3)+(yy?' '+(mm===12?yy+1:yy):''):'Lembar '+(i+1)}
function renderTabs(){const h='<button class="tab tabsum'+(sumView?' on':'')+'" onclick="showSummary()">Dasbor</button>'+
 ST8.sheets.map((s,i)=>{const on=!sumView&&s.id===ST8.active;return'<button class="tab'+(on?' on':'')+'" data-id="'+s.id+'">'+esc(sheetLabel(s,i))+(on?'<span class="tx" data-ren="'+s.id+'" title="Ubah nama lembar">✎</span><span class="tx" data-del="'+s.id+'" title="Hapus lembar">✕</span>':'')+'</button>'}).join('')+
 '<button class="tab add" onclick="addSheet()" title="Salin data tetap, kosongkan data bulanan, bulan +1">+ Lembar Baru</button>';
 if(h!==tabSig&&window.tabsBuild){tabSig=h;tabsBuild(h)}}
function hideSummary(){sumView=false;document.body.classList.remove('sumv')}
function switchTo(id){if(id===ST8.active){if(sumView){hideSummary();renderTabs()}return}
 stash();ST8.active=id;hideSummary();resetForm();applySnap(cur().data);
 $('savemsg').textContent=dirty?'Ada perubahan yang belum disimpan (Ctrl + S).':'';render();renderTabs();window.scrollTo(0,0)}
function addSheet(){stash();const base=collect(),d={...base};
 d.ts=[];d.tf=[];d.tr=[];['adays','tdays','bonus','bonr','thr','meu','la','sav'].forEach(k=>d[k]='');d.use=[[],[]];d.calc=null;
 const mm=parseInt(base.tsm),yy=parseInt(base.tsy);
 if(mm){d.tsm=String(mm%12+1);if(yy)d.tsy=String(mm===12?yy+1:yy)}
 // Jika sheet sebelumnya memiliki kenaikan basic (%), bulan berikutnya otomatis
 // memakai basic baru dan persentase kenaikannya di-reset agar tidak terhitung dua kali.
 const prevBasic=parseFloat(base.basic)||0, prevInc=effIncr(prevBasic,parseFloat(base.incr)||0,parseFloat(base.incp)||0,base.incm||'rp');
 if(prevBasic&&prevInc&&!(base.incfrom&&((parseInt(d.tsm)%12)+1)<+base.incfrom)){d.basic=prevBasic+prevInc;d.incr=0;d.incp='';d.incfrom=''}
 const m2=parseInt(d.tsm),y2=parseInt(d.tsy),pm=(m2&&y2)?y2*12+m2:null;
 d.cil=(base.cil||[]).filter(i=>{const e=monthIdx(i.m);return pm===null||e===null||e>=pm});
 const id=uid();ST8.sheets.push({id,name:'',data:d});dirty=true;switchTo(id)}
async function renameSheet(id){const s=ST8.sheets.find(x=>x.id===id);if(!s)return;const v=await askText('Nama lembar (kosongkan agar mengikuti periode gaji secara otomatis):',s.name||'');if(v===null)return;s.name=v.trim();dirty=true;$('savemsg').textContent='Ada perubahan yang belum disimpan (Ctrl + S).';tabSig='';renderTabs()}
async function deleteSheet(id){const i=ST8.sheets.findIndex(s=>s.id===id);if(i<0)return;if(ST8.sheets.length<2){alert('Minimal harus ada satu lembar.');return}
 if(!(await ask('Hapus lembar "'+sheetLabel(ST8.sheets[i],i)+'"? Isinya akan hilang setelah Anda menyimpan.')))return;
 const was=id===ST8.active;ST8.sheets.splice(i,1);
 if(was){ST8.active=ST8.sheets[Math.min(i,ST8.sheets.length-1)].id;resetForm();applySnap(cur().data);render()}
 dirty=true;$('savemsg').textContent='Ada perubahan yang belum disimpan (Ctrl + S).';tabSig='';renderTabs();if(sumView)renderSummary()}
function pFromSnap(n){const g=k=>parseFloat(n[k])||0;
 const rows=Array.from({length:31},(_,i)=>[0,1,2,3].map(k=>{const v=n.ts[i*4+k];return(v===''||v==null)?null:+v}));
 return{rows,flags:n.tf||[],st:n.st||'TK0',basic:g('basic'),incr:effIncr(g('basic'),g('incr'),g('incp'),n.incm||'rp'),fal:g('fal'),halp:g('halp'),arate:g('arate'),adays:g('adays'),tdays:g('tdays'),bonus:(n.bonm||'pct')==='pct'?g('bonus'):0,bonusAmt:(n.bonm||'pct')==='rp'?g('bonr'):0,thr:g('thr'),meu:g('meu'),la:g('la'),cuts:n.cuts,loans:n.lns}}

function salaryPeriodFromTimesheet(mm,yy){
 const m=parseInt(mm),y=parseInt(yy);
 if(!(m>=1&&m<=12&&y))return null;
 const sm=m===12?1:m+1, sy=m===12?y+1:y;
 return{month:sm,year:sy,index:sm-1,label:BLN[sm-1]+' '+sy};
}
function raiseFirstMonth(p,label,withLA){const o=compute({...p,incr:0}),nw=compute(p),dB=nw.basic-o.basic;return{c:o,retro:{amount:dB+(nw.fal-o.fal)+(withLA?dB*(p.la||0):0),months:[],label}}}
function retroRange(newBasic,from,to,year){let amount=0;const months=[],seen=new Set();
 entries().forEach(e=>{if(e.live||e.pm===null||!e.calc||e.year!==year)return;const mo=e.mon+1;if(mo<from||mo>to)return;seen.add(mo);
  const sh=ST8.sheets.find(x=>x.id===e.id);if(!sh||!sh.data)return;const n=normSnap(sh.data),oldBasic=parseFloat(n.basic)||0;if(!oldBasic||newBasic<=oldBasic)return;
  const oldC=compute(pFromSnap(n)),np=pFromSnap(n);np.basic=newBasic;np.bonusBasis=oldBasic;const newC=compute(np);
  const dB=newC.basic-oldC.basic,diff=mo===from?dB+(newC.fal-oldC.fal)+(mo===1?dB*(np.la||0):0):(newC.basic-oldC.basic)+(newC.fal-oldC.fal)+(newC.lembur-oldC.lembur)+(newC.halAmt-oldC.halAmt)+(newC.acting-oldC.acting)+(newC.training-oldC.training)+(newC.bonus-oldC.bonus);
  if(diff){amount+=diff;months.push({label:e.label,amount:diff})}});
 const missing=[];for(let m=from;m<=to;m++)if(!seen.has(m))missing.push(BLN[m-1]);return{amount,months,missing}}
function retroForApril(nb){const a=salaryPeriodFromTimesheet($('tsm').value,$('tsy').value);if(!a||a.month!==4||!nb)return{amount:0,months:[]};return retroRange(nb,1,3,a.year)}
function metrics(d){const n=normSnap(d),c=compute(pFromSnap(n)),mm=parseInt(n.tsm),yy=parseInt(n.tsy),pm=(mm&&yy)?yy*12+mm:null;
 const items=n.cil.map(i=>({n:i.n,a:+i.a||0,m:i.m})),use=[0,1].map(k=>(n.use[k]||[]).reduce((s,x)=>s+(+x.a||0),0)),extra=(n.ex||[]).reduce((s,x)=>s+(+x.a||0),0);
 const z=finance({net:c.net,items,pm,use,extra});return{gross:c.gross,tax:c.tax,ded:c.totDed,net:c.net,cc:z.cc,other:extra,left:z.left,retro:c.retro||0,loan:n.lns.reduce((a,x)=>a+(+x.v||0),0),cut:n.cuts.reduce((a,x)=>a+(+x.v||0),0)}}
const SH=['Jan','Feb','Mar','Apr','Mei','Jun','Jul','Agu','Sep','Okt','Nov','Des'];
function entries(){return ST8.sheets.map((s,i)=>{const live=s.id===ST8.active;let mm,yy,calc;
 if(live){mm=parseInt($('tsm').value);yy=parseInt($('tsy').value);calc=LAST}
 else{const d=s.data||{};mm=parseInt(d.tsm);yy=parseInt(d.tsy);calc=s.data?{...metrics(d),...(d.calc||{})}:null}
 const pm=(mm&&yy)?yy*12+mm:null;return{id:s.id,label:sheetLabel(s,i),pm,mon:pm===null?null:pm%12,year:pm===null?null:Math.floor(pm/12),calc,live}})}
function reconFor(grossDec,st){const mm=parseInt($('tsm').value),yy=parseInt($('tsy').value);if(!(mm&&yy))return null;const pm=yy*12+mm;if(pm%12!==11)return null;
 const Y=Math.floor(pm/12),have=new Set();let g=0,paid=0;
 entries().forEach(e=>{if(!e.live&&e.pm!==null&&e.year===Y&&e.mon<11&&e.calc){g+=e.calc.gross;paid+=e.calc.tax;have.add(e.mon)}});
 const missing=[];for(let m=0;m<11;m++)if(!have.has(m))missing.push(BLN[m]);
 return{...annualRecon(st,g+grossDec,paid),year:Y,grossYear:g+grossDec,missing}}
function ytdFor(){const mm=parseInt($('tsm').value),yy=parseInt($('tsy').value);if(!(mm&&yy)||!LAST)return null;
 const pm=yy*12+mm,Y=Math.floor(pm/12),m=pm%12,s={gross:LAST.gross,tax:LAST.tax,net:LAST.net,left:LAST.left};
 entries().forEach(e=>{if(!e.live&&e.pm!==null&&e.year===Y&&e.mon<m&&e.calc)['gross','tax','net','left'].forEach(k=>s[k]+=e.calc[k]||0)});
 s.lab=(m===0?SH[0]:SH[0]+'–'+SH[m])+' '+Y;return s}
function renderYTD(){const y=ytdFor();
 if(!y){['y_g','y_t','y_n','y_s','ytdl','b_ytd'].forEach(i=>$(i).textContent='');return}
 [['y_g','gross'],['y_t','tax'],['y_n','net'],['y_s','left']].forEach(([i,k])=>$(i).textContent='Kumulatif '+y.lab+': '+rp(y[k]));
 const it=(l,v)=>'<span>'+l+' <i>'+rp(v)+'</i></span>';
 $('ytdl').innerHTML='<b>Kumulatif '+y.lab+'</b>'+it('Penghasilan Bruto',y.gross)+it('PPh 21',y.tax)+it('Penghasilan Bersih',y.net);
 $('b_ytd').innerHTML='<b>Kumulatif '+y.lab+'</b>'+it('Penghasilan Bersih',y.net)+it('Sisa Gaji',y.left)}
function renderRecon(rc){const el=$('recon');if(!rc){el.innerHTML='';return}
 const r=(l,v,b)=>'<div class="row"'+(b?' style="font-weight:600"':'')+'><span>'+l+'</span><span>'+rp(v)+'</span></div>';
 el.innerHTML='<div class="calh">Rekonsiliasi PPh 21 Tahunan '+rc.year+'</div><div class="rg"><div>'+r('Penghasilan Bruto Setahun',rc.grossYear)+r('PTKP ('+stLabel($('st').value)+')',rc.ptkp)+r('Penghasilan Kena Pajak (Dibulatkan ke Ribuan)',rc.pkp)+'</div><div>'+
  r('PPh 21 Terutang Setahun',rc.tax)+r('PPh 21 Dipotong Januari–November',rc.paid)+r(rc.des<0?'PPh 21 Desember (Lebih Potong)':'PPh 21 Desember',rc.des,1)+'</div></div>'+
  (rc.missing.length?'<div class="warn">Lembar '+rc.missing.join(', ')+' belum tersedia, sehingga rekonsiliasi belum lengkap.</div>':'')}
function showSummary(){showSaveFolder();stash();sumView=true;document.body.classList.add('sumv');renderSummary();tabSig='';renderTabs();window.scrollTo(0,0)}
let anaKey=null,SUMROWS=[];
const fm=v=>(v/1e6).toLocaleString('id-ID',{maximumFractionDigits:1})+' jt';
function stOf(r){return r.live?$('st').value:((ST8.sheets.find(s=>s.id===r.id).data||{}).st||'TK0')}
function trendSVG(rows,tg){const W=760,H=230,L=52,R2=14,T=14,B=30,pw=W-L-R2,ph=H-T-B,vals=rows.flatMap(r=>[r.calc.net,r.calc.left,r.calc.sav||0]).concat(tg>0?[tg]:[]),mx=Math.max(...vals,1),mn=Math.min(...vals,0),sp=(mx-mn)||1;
 const X=m=>L+pw*(m+.5)/12,Y=v=>T+ph*(1-(v-mn)/sp),tx='style="font:11px var(--font);fill:var(--mut)"';
 let s='<svg viewBox="0 0 '+W+' '+H+'" role="img" aria-label="Tren Bersih dan Sisa Gaji per bulan">';
 for(let i=0;i<=4;i++){const v=mn+sp*i/4,y=Y(v);s+='<line x1="'+L+'" x2="'+(W-R2)+'" y1="'+y+'" y2="'+y+'" style="stroke:var(--line)"/><text x="'+(L-8)+'" y="'+(y+4)+'" text-anchor="end" '+tx+'>'+fm(v)+'</text>'}
 if(tg>0)s+='<line x1="'+L+'" x2="'+(W-R2)+'" y1="'+Y(tg)+'" y2="'+Y(tg)+'" style="stroke:var(--warn);stroke-dasharray:5 4"/><text x="'+(W-R2)+'" y="'+(Y(tg)-5)+'" text-anchor="end" style="font:11px var(--font);fill:var(--warn)">Target</text>';
 SH.forEach((m,i)=>{s+='<text x="'+X(i)+'" y="'+(H-8)+'" text-anchor="middle" '+tx+'>'+m+'</text>'});
 [['net','var(--cnet)','Bersih '],['left','var(--acc)','Sisa Gaji ']].concat(rows.some(r=>r.calc.sav>0)?[['sav','var(--good)','Tabungan Aktual ']]:[]).forEach(([k,c,l])=>{
  s+='<polyline points="'+rows.map(r=>X(r.mon)+','+Y(r.calc[k])).join(' ')+'" style="fill:none;stroke:'+c+';stroke-width:2"/>';
  rows.forEach(r=>{s+='<circle cx="'+X(r.mon)+'" cy="'+Y(r.calc[k])+'" r="4" data-id="'+r.id+'" style="fill:'+c+';cursor:pointer"><title>'+esc(r.label)+': '+l+rp(r.calc[k])+'</title></circle>'})});
 return s+'</svg>'}
function renderAnalysis(rows){const n=rows.length,S=k=>rows.reduce((a,r)=>a+(r.calc[k]||0),0),pc=(a,b)=>b>0?Math.round(a/b*1000)/10:0;
 const T={gross:S('gross'),tax:S('tax'),net:S('net'),left:S('left'),cc:S('cc'),oth:S('oth'),loan:S('loan'),cut:S('cut')},sav=pc(T.left,T.net),etr=pc(T.tax,T.gross),debt=pc(T.loan+T.cc,T.net);const SV=S('sav'),RM=T.left-SV;
 const nn=n<12?'Perkiraan dari pola '+n+' bulan':'Setahun penuh',savBlock=SV>0?'<div class="ah">Tabungan Aktual</div><div class="acards a4">'+[['Total Tabungan Aktual',rp(SV),'Rata-rata '+rp(SV/n)+' per bulan',1],['Sisa Setelah Tabungan',rp(RM),'Sisa gaji dikurangi tabungan aktual'],['Proyeksi Tabungan, Setahun Penuh',rp(SV/n*12),nn],['Proyeksi Sisa, Setahun Penuh',rp(RM/n*12),nn]].map(c=>'<div'+(c[3]?' class="hl"':'')+'><small>'+c[0]+'</small><b>'+c[1]+'</b><em>'+c[2]+'</em></div>').join('')+'</div>':'<p class="sumnote">Isi Tabungan Aktual Bulanan pada setiap lembar untuk melihat total tabungan tahunan dan sisa saldo setelah tabungan.</p>';
 const cards=[['Total Penghasilan Bruto',rp(T.gross),'Rata-rata '+rp(T.gross/n)+' per bulan'],['Total Penghasilan Bersih',rp(T.net),'Rata-rata '+rp(T.net/n)+' per bulan'],['Total Sisa Gaji',rp(T.left),'Sisa gaji sebesar '+sav+'% dari penghasilan bersih',1],['Tarif Pajak Efektif',etr+'%',rp(T.tax)+' dari bruto'],['Rasio Utang',debt+'%','Pinjaman dan kartu kredit sebagai porsi penghasilan bersih']];
 const seg=[['Pajak',T.tax,'var(--ctax)'],['Potongan Lainnya',T.cut,'var(--ccut)'],['Pinjaman Perusahaan',T.loan,'var(--cloan)'],['Kartu Kredit',T.cc,'var(--ccc)'],['Pengeluaran Lainnya',T.oth,'var(--coth)'],...(SV>0?[['Tabungan Aktual',Math.min(SV,Math.max(T.left,0)),'var(--good)'],['Sisa Setelah Tabungan',Math.max(T.left-SV,0),'var(--acc)']]:[['Sisa Gaji',Math.max(T.left,0),'var(--acc)']])].filter(x=>x[1]>0),tot=seg.reduce((a,x)=>a+x[1],0)||1;
 const ins=[],tgs=rows.filter(r=>r.calc.tgt>0),tg=tgs.length?tgs[tgs.length-1].calc.tgt:0;
 if(n>1){const hi=rows.reduce((a,r)=>r.calc.left>a.calc.left?r:a),lo=rows.reduce((a,r)=>r.calc.left<a.calc.left?r:a);ins.push('Sisa gaji tertinggi terjadi pada <b>'+esc(hi.label)+'</b> ('+rp(hi.calc.left)+'); terendah pada <b>'+esc(lo.label)+'</b> ('+rp(lo.calc.left)+').')}
 ins.push('Rata-rata sisa gaji adalah <b>'+rp(T.left/n)+'</b> per bulan, atau '+sav+'% dari penghasilan bersih. '+(sav>=20?'Ini umumnya dianggap sehat.':'Patokan umum adalah 20% atau lebih.'));
 ins.push('Pinjaman dan kartu kredit memakai <b>'+debt+'%</b> dari penghasilan bersih.'+(debt>35?' Rasio di atas sekitar 35% umumnya dianggap tinggi.':''));
 if(SV>0){ins.push('Total tabungan aktual mencapai <b>'+rp(SV)+'</b> selama '+n+' bulan, rata-rata '+rp(SV/n)+' per bulan. Sisa saldo setelah tabungan adalah <b>'+rp(RM)+'</b>.');if(n<12)ins.push('Jika pola ini berlanjut, proyeksi tabungan setahun adalah <b>'+rp(SV/n*12)+'</b>, dengan sisa sekitar '+rp(RM/n*12)+' setelah tabungan.')}
 if(tg>0){const bsr=r=>SV>0?(r.calc.sav||0):r.calc.left,hit=tgs.filter(r=>bsr(r)>=r.calc.tgt).length;ins.push('Target tabungan bulanan <b>'+rp(tg)+'</b> tercapai pada <b>'+hit+' dari '+tgs.length+'</b> bulan.');
  if(n<12){const P=(SV>0?SV:T.left)/n*12,at=tg*12;ins.push('Berdasarkan pola ini, proyeksi '+(SV>0?'tabungan aktual':'sisa gaji')+' setahun adalah <b>'+rp(P)+'</b> (penghasilan bersih setahun sekitar '+rp(T.net/n*12)+'), '+(P>=at?'melampaui target tahunan '+rp(at)+'.':'kurang dari target tahunan '+rp(at)+' sebesar '+rp(at-P)+'.'))}}
 if(n<12&&!(tg>0))ins.push('Jika pola ini berlanjut, proyeksi sisa gaji setahun sekitar <b>'+rp(T.left/n*12)+'</b>, sedangkan penghasilan bersih setahun sekitar '+rp(T.net/n*12)+'.');
 const jn=rows.filter(r=>r.mon<11);
 if(jn.length&&!rows.some(r=>r.mon===11)){const ag=jn.reduce((a,r)=>a+r.calc.gross,0)/jn.length,at=jn.reduce((a,r)=>a+r.calc.tax,0)/jn.length,gap=11-jn.length,
  rc=annualRecon(stOf(rows[rows.length-1]),jn.reduce((a,r)=>a+r.calc.gross,0)+ag*gap+ag,jn.reduce((a,r)=>a+r.calc.tax,0)+at*gap);
  ins.push('Perkiraan PPh 21 Desember: <b>'+(rc.des>=0?rp(rc.des)+'</b> perlu disiapkan.':rp(-rc.des)+'</b> lebih dipotong.')+' Perkiraan ini mengasumsikan bulan yang belum tersedia sama dengan rata-rata bulan yang tersedia, tidak termasuk THR atau bonus khusus.')}
 return'<div class="acards">'+cards.map(c=>'<div'+(c[3]?' class="hl"':'')+'><small>'+c[0]+'</small><b>'+c[1]+'</b><em>'+c[2]+'</em></div>').join('')+'</div>'+savBlock+
 (tg>0?'<div class="ah">Target Tabungan Tahunan</div><div class="tbar big"><i style="width:'+Math.max(0,Math.min(100,(SV>0?SV:T.left)/(tg*12)*100))+'%"></i></div><div class="tleg"><span>'+rp(SV>0?SV:T.left)+(SV>0?' tabungan aktual':' sisa gaji')+' dari target '+rp(tg*12)+' ('+Math.round((SV>0?SV:T.left)/(tg*12)*100)+'%)</span></div>':'')+'<div class="ah">Alokasi Gaji Tahunan</div><div class="fbar">'+seg.map(x=>'<i style="width:'+x[1]/tot*100+'%;background:'+x[2]+'" title="'+x[0]+'"></i>').join('')+'</div>'+
 '<div class="fleg">'+seg.map(x=>'<span><u style="background:'+x[2]+'"></u>'+x[0]+' <b>'+rp(x[1])+'</b> <em>'+Math.round(x[1]/tot*100)+'%</em></span>').join('')+'</div>'+
 '<div class="agrid"><div><div class="ah">Tren Bulanan</div><div class="tleg"><span><u style="background:var(--cnet)"></u>Penghasilan Bersih</span><span><u style="background:var(--acc)"></u>Sisa Gaji</span>'+(rows.some(r=>r.calc.sav>0)?'<span><u style="background:var(--good)"></u>Tabungan Aktual</span>':'')+(tg>0?'<span><u style="background:var(--warn)"></u>Target</span>':'')+'</div>'+trendSVG(rows,tg)+'</div><div><div class="ah">Wawasan Otomatis</div><ul class="ins">'+ins.map(i=>'<li>'+i+'</li>').join('')+'</ul></div></div>'}
function incList(c){const a=[['Gaji Pokok',c.basic],['Tunjangan Lapangan',c.fal],['Lembur',c.lembur],['Tunjangan Kesulitan',c.halAmt]];if(c.acting)a.push(['Tunjangan Acting',c.acting]);if(c.training)a.push(['Pelatihan',c.training]);if(c.bonus)a.push(['Bonus / THR / Meugang / Tunjangan Cuti',c.bonus]);if(c.retro)a.push([c.retroLabel||'Rapel Gaji',c.retro]);return a}
function xlsxBook(){const R=SUMROWS,KS=['gross','tax','net','left','cc','loan','cut','oth','sav','rem'],r0=v=>Math.round(v||0),used=new Set();
 const sums=KS.map(k=>R.reduce((a,r)=>a+r0(r.calc[k]),0)),sheets=[];
 sheets.push({n:'Dasbor',a:[['Periode','Penghasilan Bruto','Pajak','Penghasilan Bersih','Sisa Gaji','Kartu Kredit','Pinjaman Perusahaan','Potongan Lainnya','Pengeluaran Lainnya','Tabungan Aktual','Setelah Tabungan'],...R.map(r=>[r.label,...KS.map(k=>r0(r.calc[k]))]),['Total',...sums]]});
 R.forEach(r=>{const d=(ST8.sheets.find(s=>s.id===r.id)||{}).data||{},c=r.calc,L=c.lines,sum=a=>a.reduce((s,x)=>s+r0(x[1]),0);
  const a=[['Slip Gaji',r.label],['Nama',d.nama||'-'],['Status Pajak',stLabel(d.st)],[]];
  if(L){a.push(['Penghasilan',''],...L.inc.map(x=>[x[0],r0(x[1])]),['Total Penghasilan',r0(c.gross)],[],['Potongan',''],...L.ded.map(x=>[x[0],r0(x[1])]),['Total Potongan',sum(L.ded)])}
  else a.push(['Total Penghasilan',r0(c.gross)],['Pajak PPh 21',r0(c.tax)]);
  a.push(['Penghasilan Bersih',r0(c.net)],[]);
  if(c.exl&&c.exl.length)a.push(['Pengeluaran',''],...c.exl.map(x=>[x[0],r0(x[1])]),['Total Pengeluaran',sum(c.exl)]);
  a.push(['Sisa Gaji',r0(c.left)]);if(c.sav>0)a.push(['Tabungan Aktual',r0(c.sav)],['Sisa Setelah Tabungan',r0(c.rem)]);
  let n=r.label.replace(/[\\\/\?\*\[\]:]/g,'').slice(0,28)||'Lembar',k=2,b=n;while(used.has(b.toLowerCase()))b=n+' '+k++;used.add(b.toLowerCase());sheets.push({n:b,a})});
 return sheets}
function exportXLSX(){if(typeof XLSX==='undefined'){loadXLSX(exportXLSX);return}
 stash();renderSummary();if(!SUMROWS.length)return;const wb=XLSX.utils.book_new();
 xlsxBook().forEach(s=>{const ws=XLSX.utils.aoa_to_sheet(s.a);Object.keys(ws).forEach(k=>{if(k[0]!=='!'&&ws[k].t==='n')ws[k].z='#,##0'});ws['!cols']=[{wch:38},{wch:18},{wch:16},{wch:16},{wch:16},{wch:16},{wch:16},{wch:16},{wch:18},{wch:16},{wch:16}];XLSX.utils.book_append_sheet(wb,ws,s.n)});
 const nm='Salary Calculation '+(anaKey==='-'?'Tanpa Periode':anaKey)+'.xlsx',mt='application/vnd.openxmlformats-officedocument.spreadsheetml.sheet';
 if(XLSX.write)saveFile(new Blob([XLSX.write(wb,{bookType:'xlsx',type:'array'})],{type:mt}),nm,'Buku kerja Excel',mt,'.xlsx');else XLSX.writeFile(wb,nm)}
function csvText(){const f=v=>Math.round(v||0);return['Periode','Penghasilan Bruto','Pajak','Penghasilan Bersih','Sisa Gaji','Kartu Kredit','Pinjaman Perusahaan','Potongan Lainnya','Pengeluaran Lainnya','Tabungan Aktual','Setelah Tabungan'].join(';')+'\n'+
 SUMROWS.map(r=>['"'+r.label.replace(/"/g,'""')+'"',...['gross','tax','net','left','cc','loan','cut','oth','sav','rem'].map(k=>f(r.calc[k]))].join(';')).join('\n')}
function exportCSV(){stash();renderSummary();saveFile(new Blob(['\ufeff'+csvText()],{type:'text/csv'}),'Ringkasan Salary Calculation '+(anaKey==='-'?'Tanpa Periode':anaKey)+'.csv','File CSV','text/csv','.csv')}
function fold(){document.querySelectorAll('.panel h3').forEach(h=>{const d=document.createElement('details'),s=document.createElement('summary');d.open=true;s.className='sh';s.textContent=h.textContent;d.appendChild(s);
 let n=h.nextElementSibling;while(n&&n.tagName!=='H3'&&!n.classList.contains('note')){const x=n.nextElementSibling;d.appendChild(n);n=x}h.replaceWith(d)})}
function renderSummary(){
 const E=entries().map(e=>({...e,calc:(c=>({...c,sav:c.sav||0,rem:(c.left||0)-(c.sav||0)}))(e.calc||{gross:0,tax:0,net:0,left:0})})),G={};
 E.forEach(e=>{const k=e.pm===null?'-':e.year;(G[k]=G[k]||[]).push(e)});
 const keys=Object.keys(G).sort((a,b)=>a==='-'?1:b==='-'?-1:a-b);keys.forEach(k=>G[k].sort((a,b)=>(a.mon||0)-(b.mon||0)));
 if(!keys.includes(anaKey)){const a=E.find(e=>e.live),ak=a&&a.pm!==null?String(a.year):null;anaKey=ak&&keys.includes(ak)?ak:keys[keys.length-1]}
 $('sumyears').innerHTML=keys.map(k=>'<button class="pill'+(k===anaKey?' on':'')+'" data-y="'+k+'">'+(k==='-'?'Tanpa Periode':'Tahun '+k)+'</button>').join('');
 SUMROWS=G[anaKey]||[];$('ana').innerHTML=anaKey!=='-'&&SUMROWS.length?renderAnalysis(SUMROWS):'';
 const ord=keys.flatMap(k=>G[k]),max=Math.max(...ord.map(r=>Math.max(r.calc.net,r.calc.left,0)),1),H=v=>Math.max(2,Math.round(Math.max(v,0)/max*120)),KS=['gross','tax','net','left','sav','rem'];
  $('sumtables').innerHTML=keys.filter(k=>k===anaKey).map(k=>{const rows=G[k],dated=k!=='-',n=rows.length,S=x=>rows.reduce((a,r)=>a+(r.calc[x]||0),0);
  const body=rows.map(r=>'<tr data-id="'+r.id+'"><td>'+esc(r.label)+'</td>'+KS.map(x=>'<td>'+rp(r.calc[x])+'</td>').join('')+KS.map((x,i)=>'<td'+(i===0?' class="ytd"':'')+'>'+(dated?rp(rows.filter(o=>o.mon<r.mon||o===r).reduce((a,o)=>a+(o.calc[x]||0),0)):'-')+'</td>').join('')+'</tr>').join('');
  const fr=(l,f)=>'<tr><td>'+l+'</td>'+KS.map(x=>'<td>'+rp(f(S(x)))+'</td>').join('')+'<td class="ytd" colspan="6"></td></tr>';
  let note='';if(dated){const have=new Set(rows.map(r=>r.mon)),mx=Math.max(...rows.map(r=>r.mon)),miss=[];for(let m=0;m<mx;m++)if(!have.has(m))miss.push(BLN[m]);
   if(miss.length)note+='<p class="sumnote">Belum ada lembar untuk '+miss.join(', ')+', sehingga angka kumulatif belum lengkap.</p>';
   if(have.has(3))note+='<p class="sumnote">April: selisih kenaikan Januari–Maret ditambahkan ke April sebagai baris "Rapel Gaji". Januari (timesheet Desember) hanya menghitung selisih gaji pokok, tunjangan lapangan, dan tunjangan cuti. Februari dan Maret menghitung semua komponen.</p>';
   if(have.has(6))note+='<p class="sumnote">Juli: kenaikan hanya memengaruhi gaji pokok dan tunjangan lapangan. Perhitungan penuh dengan gaji pokok baru dimulai dari timesheet Juli (slip gaji Agustus).</p>';
   if(have.has(11))note+='<p class="sumnote">Pajak Desember memakai rekonsiliasi PPh 21 tahunan sesuai Pasal 17. Januari sampai November memakai TER.</p>'}
  return'<h4 class="yh">'+(dated?'Tahun '+k:'Tanpa Periode (isi bulan dan tahun timesheet)')+'</h4><div class="sumscroll"><table class="sumtab"><thead><tr><th rowspan="2">Periode</th><th colspan="6">Bulan Berjalan</th><th colspan="6" class="ytd">Kumulatif (Januari s.d. Bulan Berjalan)</th></tr><tr><th>Penghasilan Bruto</th><th>Pajak</th><th>Penghasilan Bersih</th><th>Sisa Gaji</th><th>Tabungan Aktual</th><th>Setelah Tabungan</th><th class="ytd">Penghasilan Bruto</th><th>Pajak</th><th>Penghasilan Bersih</th><th>Sisa Gaji</th><th>Tabungan Aktual</th><th>Setelah Tabungan</th></tr></thead><tbody>'+body+'</tbody><tfoot>'+fr('Total',x=>x)+fr('Rata-rata',x=>x/n)+'</tfoot></table></div>'+note}).join('')}
const KEYBK='slipgaji_bk',KEYSN='slipgaji_bksn';
function bkCheck(){let last=0,sn=0;try{last=+localStorage.getItem(KEYBK)||0;sn=+localStorage.getItem(KEYSN)||0}catch(e){}
 const has=ST8.sheets.some(s=>s.data&&s.data.calc&&s.data.calc.gross>0),now=Date.now(),days=last?Math.floor((now-last)/864e5):0,due=has&&(!last||days>=30)&&now-sn>7*864e5;
 $('bkbar').style.display=due?'':'none';if(due)$('bktxt').textContent=last?'Sudah '+days+' hari sejak cadangan terakhir.':'Belum ada cadangan yang diunduh.'}
function snoozeBk(){try{localStorage.setItem(KEYSN,String(Date.now()))}catch(e){}bkCheck()}
function idb(m,v){return new Promise((res,rej)=>{const r=indexedDB.open('salcalc',1);r.onupgradeneeded=()=>r.result.createObjectStore('kv');
 r.onsuccess=()=>{const st=r.result.transaction('kv',m==='get'?'readonly':'readwrite').objectStore('kv'),q=m==='get'?st.get('dir'):st.put(v,'dir');q.onsuccess=()=>res(q.result);q.onerror=()=>rej(q.error)};r.onerror=()=>rej(r.error)})}
async function saveFile(blob,name,desc,mime,ext){
 if(window.showSaveFilePicker){
  let dir=null;try{dir=await idb('get')}catch(e){}
  const opt=s=>({id:'salcalc',startIn:s,suggestedName:name,types:[{description:desc,accept:{[mime]:[ext]}}]});
  for(const s of(dir?[dir,'documents']:['documents'])){
   try{const h=await window.showSaveFilePicker(opt(s));const w=await h.createWritable();await w.write(blob);await w.close();return true}
   catch(e){if(e&&e.name==='AbortError')return false}
  }
 }
 const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;a.style.display='none';document.body.appendChild(a);a.click();setTimeout(()=>{a.remove();URL.revokeObjectURL(a.href)},4000);return true}
async function setSaveFolder(){if(!window.showDirectoryPicker){alert('Browser ini tidak mendukung pemilihan folder bawaan. Gunakan Chrome atau Edge.');return}
 try{const h=await window.showDirectoryPicker({id:'salcalc',mode:'readwrite',startIn:'documents'});await idb('put',h);showSaveFolder()}
 catch(e){if(!(e&&e.name==='AbortError'))alert('Gagal memilih folder: '+(e.message||e))}}
async function showSaveFolder(){let n='';try{const h=await idb('get');n=h?h.name:''}catch(e){}const el=$('savefolder');if(el)el.textContent=window.showSaveFilePicker?(n?'Folder simpan bawaan: '+n:'Folder simpan bawaan belum dipilih. Klik Atur Folder Simpan lalu pilih folder tujuan; ini hanya perlu dilakukan sekali.'):'Browser ini menyimpan file langsung ke folder Download. Gunakan Chrome atau Edge untuk memilih folder.'}
async function exportBackup(){stash();const b=new Blob([JSON.stringify({app:'salary-calculation',v:2,state:ST8},null,1)],{type:'application/json'});
 if(await saveFile(b,'Cadangan Salary Calculation.json','Cadangan JSON','application/json','.json')){try{localStorage.setItem(KEYBK,String(Date.now()))}catch(e){}bkCheck()}}
function importBackup(file){const r=new FileReader();r.onload=async ev=>{try{const j=JSON.parse(ev.target.result),st=j.state||j;if(!st.sheets||!st.sheets.length)throw new Error('format tidak dikenali');
 if(!(await ask('Ganti semua lembar saat ini dengan '+st.sheets.length+' lembar dari file cadangan?')))return;
 ST8=st;if(!ST8.sheets.some(s=>s.id===ST8.active))ST8.active=ST8.sheets[0].id;resetForm();applySnap(cur().data);save();dirty=false;$('savemsg').textContent='✓ Cadangan dimuat dan disimpan di browser ini.';render();tabSig='';renderTabs();renderSummary()}catch(err){alert('Gagal membaca cadangan: '+err.message)}};r.readAsText(file)}
async function clearAll(){if(!(await ask('Kosongkan semua isian pada lembar ini (timesheet, gaji, potongan, nama, periode, dll.)?\n\nLembar lain tidak terpengaruh. Perubahan baru tersimpan permanen setelah Anda klik "Simpan Data".')))return;resetForm();dirty=true;$('savemsg').textContent='Lembar ini telah dikosongkan. Klik Simpan Data untuk menyimpan perubahan.';render()}
async function resetSaved(){if(await ask('Hapus semua lembar dan data tersimpan di browser ini?\n\nTindakan ini tidak dapat dibatalkan. Unduh cadangan dari tab Dasbor terlebih dahulu jika perlu.')){try{localStorage.removeItem(KEY2);localStorage.removeItem(KEY)}catch(e){}dirty=false;location.reload()}}
(function boot(){let st=null;try{st=JSON.parse(localStorage.getItem(KEY2)||'null')}catch(e){}
 if(!st||!st.sheets||!st.sheets.length){let old=null;try{old=JSON.parse(localStorage.getItem(KEY)||'null')}catch(e){}const id=uid();st={active:id,sheets:[{id,name:'',data:old}]}}
 if(!st.sheets.some(s=>s.id===st.active))st.active=st.sheets[0].id;ST8=st;const s=cur();
 if(s&&s.data){applySnap(s.data);$('savemsg').textContent='Data yang tersimpan sebelumnya telah dimuat.'}})();
fold();bkCheck();showSaveFolder();
$('tabs').addEventListener('click',e=>{const t=e.target;if(t.dataset.ren){renameSheet(t.dataset.ren);return}if(t.dataset.del){deleteSheet(t.dataset.del);return}const b=t.closest('.tab');if(b&&b.dataset.id)switchTo(b.dataset.id)});
$('summary').addEventListener('click',e=>{const y=e.target.closest('[data-y]');if(y){anaKey=y.dataset.y;renderSummary();return}const el=e.target.closest('[data-id]');if(el)switchTo(el.dataset.id)});
$('bk').addEventListener('change',e=>{const f=e.target.files[0];if(f)importBackup(f);e.target.value=''});
window.addEventListener('beforeunload',e=>{if(dirty){e.preventDefault();e.returnValue=''}});
document.addEventListener('keydown',e=>{if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()==='s'){e.preventDefault();saveData()}});
document.addEventListener('input',e=>{const x=e.target;if(x.classList&&x.classList.contains('mny'))fmt(x);if(x.id!=='fi'&&x.id!=='bk'){dirty=true;$('savemsg').textContent='Ada perubahan yang belum disimpan (Ctrl + S).';$('savemsg').style.color=''}},true);
document.querySelectorAll('input,select').forEach(e=>e.addEventListener('input',render));document.querySelector('.fin').addEventListener('input',render);['cuts','lns'].forEach(b=>$(b).addEventListener('input',render));render();

/* ===== Annual Dashboard ===== */
const DC={gross:'var(--cgross)',net:'var(--cnet)',left:'var(--acc)',sav:'var(--good)',tax:'var(--ctax)',cut:'var(--ccut)',loan:'var(--cloan)',cc:'var(--ccc)',oth:'var(--coth)'};
function arc(cx,cy,r,a0,a1){const p=a=>[cx+r*Math.cos(a),cy+r*Math.sin(a)];const[x0,y0]=p(a0),[x1,y1]=p(a1),large=(a1-a0)>Math.PI?1:0;return'M '+x0+' '+y0+' A '+r+' '+r+' 0 '+large+' 1 '+x1+' '+y1}
function rpc(v){const a=Math.abs(v),f=(x)=>(Math.round(x*10)/10).toString().replace('.',',');return (v<0?'-':'')+'Rp '+(a>=1e9?f(a/1e9)+' M':a>=1e6?f(a/1e6)+' jt':rp(a).replace('Rp ',''))}
function donutSVG(items,total,center,sub){const R=70,cx=85,cy=85;let a=-Math.PI/2,s='<svg class="donut" viewBox="0 0 170 170" role="img" aria-label="Alokasi gaji">';
 if(!total){s+='<circle cx="85" cy="85" r="59" fill="none" stroke="var(--line)" stroke-width="22"/></svg>';return s}
 items.forEach(x=>{const sw=x[1]/total*Math.PI*2;if(sw<=0)return;const e=a+Math.min(sw,Math.PI*2-.0001);
 s+='<path d="'+arc(cx,cy,R,a,e)+'" fill="none" stroke="'+x[2]+'" stroke-width="22"><title>'+esc(x[0])+': '+rp(x[1])+' ('+Math.round(x[1]/total*100)+'%)</title></path>';a=e});
 s+='<text x="85" y="81" text-anchor="middle" class="donutcenter">'+esc(center)+'</text><text x="85" y="99" text-anchor="middle" class="donutlabel">'+esc(sub)+'</text></svg>';return s}
function dashTrend(rows){const MB=innerWidth<=700,W=MB?420:940,H=MB?310:320,L=MB?44:68,R=MB?12:24,T=24,B=42,pw=W-L-R,ph=H-T-B;
 const tgs=rows.filter(r=>r.calc.tgt>0),tg=tgs.length?tgs[tgs.length-1].calc.tgt:0;
 const vals=rows.flatMap(r=>[r.calc.gross,r.calc.net,r.calc.left,r.calc.sav||0]).concat(tg>0?[tg]:[]),mx=Math.max(...vals,1),mn=Math.min(...vals,0),sp=(mx-mn)||1;
 const X=i=>L+pw*(i+.5)/12,Y=v=>T+ph*(1-(v-mn)/sp);
 let s='<svg class="dchart" viewBox="0 0 '+W+' '+H+'" role="img" aria-label="Tren tahunan penghasilan bruto, penghasilan bersih, sisa gaji, tabungan, dan target tabungan">';
 for(let i=0;i<=4;i++){const v=mn+sp*i/4,y=Y(v);s+='<line x1="'+L+'" x2="'+(W-R)+'" y1="'+y+'" y2="'+y+'" style="stroke:var(--track)"/><text x="'+(L-11)+'" y="'+(y+4)+'" text-anchor="end" style="font:11.5px var(--font);fill:var(--mut)">'+fm(v)+'</text>'}
 SH.forEach((m,i)=>{s+='<text x="'+X(i)+'" y="'+(H-12)+'" text-anchor="middle" style="font:11.5px var(--font);fill:var(--mut)">'+m+'</text>'});
 const area='M '+rows.map(r=>X(r.mon)+','+Y(r.calc.left)).join(' L ')+' L '+X(rows[rows.length-1].mon)+','+(H-B)+' L '+X(rows[0].mon)+','+(H-B)+' Z';
 s+='<path d="'+area+'" fill="var(--acc)" opacity=".07"/>';
 const series=[['gross','Penghasilan Bruto',DC.gross],['net','Penghasilan Bersih',DC.net],['left','Sisa Gaji',DC.left]];
 if(rows.some(r=>r.calc.sav>0))series.push(['sav','Tabungan Aktual',DC.sav]);
 series.forEach(([key,label,color])=>{s+='<polyline points="'+rows.map(r=>X(r.mon)+','+Y(r.calc[key])).join(' ')+'" style="fill:none;stroke:'+color+';stroke-width:3;stroke-linejoin:round;stroke-linecap:round"/>';
 rows.forEach(r=>{s+='<circle cx="'+X(r.mon)+'" cy="'+Y(r.calc[key])+'" r="5" data-id="'+r.id+'" style="fill:var(--card);stroke:'+color+';stroke-width:3;cursor:pointer"><title>'+esc(r.label)+': '+label+' '+rp(r.calc[key])+'</title></circle>'})});
 if(tg>0)s+='<line x1="'+L+'" x2="'+(W-R)+'" y1="'+Y(tg)+'" y2="'+Y(tg)+'" style="stroke:var(--warn);stroke-width:2.5;stroke-dasharray:7 6"/><text x="'+(W-R)+'" y="'+(Y(tg)-8)+'" text-anchor="end" style="font:11.5px var(--font);fill:var(--warn)">Target Tabungan '+fm(tg)+'</text>';
 return s+'</svg>'}
function dashBars(rows,key){const mx=Math.max(...rows.map(r=>Math.abs(r.calc[key]||0)),1),by={};rows.forEach(r=>{by[r.mon]=r});
 const bestV=Math.max(...rows.map(r=>r.calc[key]||0));
 return '<div class="dcols">'+SH.map((m,i)=>{const r=by[i];if(!r)return'<div class="dcol off"><span class="cv"></span><i style="height:6px"></i><span class="cm">'+m+'</span></div>';
  const v=r.calc[key]||0,h=Math.max(8,Math.round(Math.abs(v)/mx*170)),cls=(v<0?' neg':'')+((v===bestV&&rows.length>1)?' best':'');
  return'<div class="dcol'+cls+'" data-id="'+r.id+'" title="'+esc(r.label)+': '+rp(v)+'" style="--d:'+(i*0.05)+'s"><span class="cv">'+fm(v)+'</span><i style="height:'+h+'px"></i><span class="cm">'+m+'</span></div>'}).join('')+'</div>'}
function ring(p,c,mid,sub){const v=Math.max(0,Math.min(100,p||0));return'<div class="ringw"><svg viewBox="0 0 42 42"><circle cx="21" cy="21" r="15.9155" style="fill:none;stroke:var(--track);stroke-width:4.5"/><circle cx="21" cy="21" r="15.9155" transform="rotate(-90 21 21)" style="fill:none;stroke:'+c+';stroke-width:4.5;stroke-dasharray:'+v+' '+(100-v)+'"/></svg><div class="rmid"><b>'+mid+'</b><small>'+sub+'</small></div></div>'}
try{matchMedia('(max-width:700px)').addEventListener('change',()=>{if(typeof renderDashboard==='function')renderDashboard()})}catch(e){}
function loadXLSX(cb,quiet){if(typeof XLSX!=='undefined'){cb&&cb();return}if(window._xl){window._xl.push(cb);return}window._xl=[cb];const sc=document.createElement('script');sc.src='https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js';sc.onload=()=>{const q=window._xl;window._xl=null;q.forEach(f=>f&&f())};sc.onerror=()=>{window._xl=null;sc.remove();if(!quiet)alert('Pustaka XLSX gagal dimuat. Pastikan komputer ini terhubung ke internet.')};document.head.appendChild(sc)}
(window.requestIdleCallback||setTimeout)(()=>setTimeout(()=>loadXLSX(null,true),2500));
function renderDashboard(){const box=$('dash');if(!box)return;
 if(!Array.isArray(SUMROWS)||!SUMROWS.length){box.innerHTML='<div class="dcard"><div class="dempty">Belum ada data ringkasan. Lengkapi minimal satu lembar bulanan, lalu klik Simpan Data.</div></div>';return}
 const rows=SUMROWS.filter(r=>r.calc);if(!rows.length){box.innerHTML='<div class="dcard"><div class="dempty">Tidak ada data ringkasan untuk ditampilkan.</div></div>';return}
 const n=rows.length,sum=k=>rows.reduce((a,r)=>a+(r.calc[k]||0),0);
 const gross=sum('gross'),tax=sum('tax'),net=sum('net'),left=sum('left'),cc=sum('cc'),loan=sum('loan'),cut=sum('cut'),oth=sum('oth'),sav=sum('sav'),rem=sum('rem');
 const pct=(a,b)=>b>0?Math.round(a/b*1000)/10:0,savingsRate=pct(sav>0?sav:left,net),taxRate=pct(tax,gross),debtRate=pct(loan+cc,net),expenseRate=pct(gross-net,gross);
 const best=rows.reduce((a,r)=>(r.calc.left||0)>(a.calc.left||0)?r:a,rows[0]),worst=rows.reduce((a,r)=>(r.calc.left||0)<(a.calc.left||0)?r:a,rows[0]);
 const avgLeft=left/n,avgNet=net/n,avgSav=sav/n,avgGross=gross/n;
 const projectedSav=(sav>0?sav:left)/n*12,projectedLeft=(sav>0?rem:left)/n*12,projectedNet=net/n*12;
 const tgs=rows.filter(r=>r.calc.tgt>0),tg=tgs.length?tgs[tgs.length-1].calc.tgt:0;
 const targetBasis=sav>0?sav:left,targetTotal=tg>0?tg*n:0,targetPct=tg>0?Math.max(0,Math.min(100,targetBasis/targetTotal*100)):0;
 const hit=tg>0?tgs.filter(r=>(sav>0?(r.calc.sav||0):r.calc.left)>=r.calc.tgt).length:0;
 const alloc=[['Pajak',tax,DC.tax],['Potongan Lainnya',cut,DC.cut],['Pinjaman Perusahaan',loan,DC.loan],['Kartu Kredit',cc,DC.cc],['Pengeluaran Lainnya',oth,DC.oth]];
 if(sav>0){alloc.push(['Tabungan Aktual',Math.min(sav,Math.max(left,0)),DC.sav]);alloc.push(['Sisa Setelah Tabungan',Math.max(rem,0),DC.left])}
 else alloc.push(['Sisa Gaji',Math.max(left,0),DC.left]);
 const allocItems=alloc.filter(x=>x[1]>0),allocTotal=allocItems.reduce((a,x)=>a+x[1],0)||1;
 const ser=f=>rows.map(f);let cum=0;
 const sGross=ser(r=>r.calc.gross),sNet=ser(r=>r.calc.net),sLeft=ser(r=>r.calc.left),sTax=ser(r=>r.calc.gross>0?r.calc.tax/r.calc.gross*100:0),sDebt=ser(r=>r.calc.net>0?((r.calc.loan||0)+(r.calc.cc||0))/r.calc.net*100:0),sCum=ser(r=>(cum+=(r.calc.sav>0?r.calc.sav:r.calc.left),cum));
 const spark=(a,c)=>{if(a.length<2)return'<div class="spk one"><i></i></div>';const mx=Math.max(...a),mn=Math.min(...a),sp=(mx-mn)||1,W=100,H=32,P=4;
  const pts=a.map((v,i)=>[i/(a.length-1)*W,P+(H-2*P)*(1-(v-mn)/sp)]);const ln=pts.map(p=>p[0].toFixed(1)+','+p[1].toFixed(1)).join(' ');const e=pts[pts.length-1];
  return'<div class="spk"><svg viewBox="0 0 '+W+' '+H+'" preserveAspectRatio="none"><polygon points="0,'+H+' '+ln+' '+W+','+H+'" style="fill:'+c+';opacity:.1"/><polyline points="'+ln+'" style="fill:none;stroke:'+c+';stroke-width:2;vector-effect:non-scaling-stroke;stroke-linejoin:round;stroke-linecap:round"/></svg><span class="dot" style="left:'+e[0]+'%;top:'+(e[1]/H*100)+'%;border-color:'+c+'"></span></div>'};
 const trend=(a,upGood,isRate)=>{if(a.length<2)return'<span class="tr flat">Bulan pertama</span>';const p=a[a.length-2],c=a[a.length-1];let d=isRate?c-p:(p!==0?(c-p)/Math.abs(p)*100:0);if(Math.abs(d)<0.05)return'<span class="tr flat">■ Tidak berubah</span>';const up=d>0,good=up===upGood;return'<span class="tr '+(good?'good':'bad')+'">'+(up?'▲ ':'▼ ')+Math.abs(d).toFixed(1)+(isRate?' poin':'%')+' <em>vs bulan lalu</em></span>'};
 const kpi=(l,v,note,cls,chip,ic,sr,col,upGood,isRate)=>'<div class="dkpi '+cls+'"><div class="kh"><span class="kic" style="color:'+col+'">'+ic+'</span><small>'+l+'</small></div><b>'+v+'</b>'+trend(sr,upGood,isRate)+spark(sr,col)+'<em>'+note+'</em>'+(chip?'<span class="chip '+chip[1]+'">'+chip[0]+'</span>':'')+'</div>';
 const kpis=kpi('Penghasilan Bruto',rp(gross),'Rata-rata '+rp(avgGross)+' / bulan','',null,'↗',sGross,'var(--cnet)',true,false)+
 kpi('Penghasilan Bersih',rp(net),'Rata-rata '+rp(avgNet)+' / bulan','',null,'◎',sNet,'var(--acc)',true,false)+
 kpi('Sisa Gaji',rp(left),sav>0?'Sisa tabungan '+rp(rem):'Rata-rata '+rp(avgLeft)+' / bulan','hl',null,'◈',sLeft,DC.left,true,false)+
 kpi('Tarif Pajak Efektif',taxRate+'%',rp(tax)+' dari bruto','',tax>0?[taxRate<=10?'Efisien':'Perlu Ditinjau',taxRate<=10?'good':'warn']:null,'%',sTax,DC.tax,false,true)+
 kpi('Rasio Utang',debtRate+'%','Utang vs penghasilan bersih','',debtRate>35?['Tinggi','bad']:debtRate>0?['Terkendali','good']:null,'⊖',sDebt,'var(--ccut)',false,true)+
 kpi('Proyeksi Tahunan',rp(projectedSav),(sav>0?'Proyeksi tabungan aktual':'Proyeksi sisa gaji')+'','hl',null,'✦',sCum,DC.sav,true,false);
 const insights=[],add=(tone,icon,title,body)=>insights.push('<li class="'+tone+'"><span class="ic">'+icon+'</span><p><b>'+title+'</b><br>'+body+'</p></li>');
 add(savingsRate>=20?'good':'warn','◎','Sisa Gaji','Rata-rata <b>'+rp(avgLeft)+'</b> per bulan, atau <b>'+savingsRate+'%</b> dari penghasilan bersih.<span class="k">'+(savingsRate>=20?'Sehat: di atas patokan 20%.':'Patokan: sisakan 20% atau lebih.')+'</span>');
 if(n>1)add('info','↕','Kinerja Bulanan','Sisa gaji tertinggi pada <b>'+esc(best.label)+'</b> at <b>'+rp(best.calc.left)+'</b>.<span class="k">Terendah pada <b>'+esc(worst.label)+'</b> at <b>'+rp(worst.calc.left)+'</b>.</span>');
 add(debtRate>35||taxRate>20?'bad':(debtRate>0||taxRate>10)?'warn':'good','%','Pajak & Utang','Pajak <b>'+taxRate+'%</b> dari bruto; utang <b>'+debtRate+'%</b> dari penghasilan bersih.<span class="k">Pajak '+rp(tax)+' · Pinjaman '+rp(loan)+' · Kartu '+rp(cc)+'</span>');
 if(tg>0)add(hit===tgs.length?'good':hit>0?'warn':'bad','✓','Target Tabungan','Target <b>'+rp(tg)+'</b> tercapai pada <b>'+hit+' dari '+tgs.length+'</b> bulan.<span class="k">Tercapai '+rp(targetBasis)+' dari '+rp(targetTotal)+'.</span>');
 else add('warn','!','Target Tabungan','Target tabungan bulanan belum diisi.<span class="k">Isi pada lembar untuk memantau tujuan Anda.</span>');
 const gAt=tg*12,gPct=tg>0?targetBasis/gAt*100:0,
 goalHTML=(()=>{const basis=r=>sav>0?(r.calc.sav||0):r.calc.left,diff=targetBasis-gAt,over=diff>=0,
  st=(l,v,c)=>'<div><small>'+l+'</small><b class="'+(c||'')+'">'+v+'</b></div>';
  const dots=Array.from({length:12},(_,i)=>{const r=rows[i];if(!r||!(r.calc.tgt>0))return'<i class="gd"></i>';const ok=basis(r)>=r.calc.tgt;return'<i class="gd '+(ok?'ok':'no')+'" title="'+esc(r.label)+': '+rp(basis(r))+'"></i>'}).join('');
  const chip=tg>0?'<span class="gchip '+(over?'':'no')+'">'+(over?'▲ ':'▼ ')+rp(Math.abs(diff))+' '+(over?'di atas target':'kurang dari target')+'</span>':'';
  const grid=st(sav>0?'Tabungan Aktual':'Sisa Gaji',rp(targetBasis))+st('Target Tahunan',tg>0?rp(gAt):'-')+st('Rata-rata / Bulan',rp(targetBasis/n))+st('Target Bulanan',tg>0?rp(tg):'-')+st('Proyeksi Setahun',rp(projectedSav))+(sav>0?st('Sisa Setelah Tabungan',rp(rem),rem<0?'neg':''):(tg>0?st('Selisih dari Target',(over?'+':'-')+rp(Math.abs(diff)),over?'pos':'neg'):st('Rata-rata / Bulan',rp(avgLeft))));
  return'<div class="goal2">'+ring(gPct,DC.sav,tg>0?Math.round(gPct)+'%':'-',tg>0?'dari target tahunan':'tanpa target')+chip+(tg>0?'<div class="gm"><div class="gh"><span>Bulan Target Tercapai</span><b>'+hit+' dari '+tgs.length+'</b></div><div class="gdots">'+dots+'</div></div>':'')+'<div class="gst">'+grid+'</div></div>'})();
 box.innerHTML='<div class="dhero"><div><span class="badge"><i></i>'+n+' bulan aktif</span><h2>Dasbor Keuangan Tahunan</h2><p>Ringkasan penghasilan, potongan, sisa gaji, kinerja tabungan, dan proyeksi tahunan untuk '+(anaKey==='-'?'lembar terpilih':' '+esc(anaKey))+'.</p></div>'+'<div class="dside"><small>Rata-rata sisa gaji / bulan</small><b class="dnum">'+rp(avgLeft)+'</b><div class="dchips"><span><u></u>Bulan terbaik <b>'+esc(best.label)+' · '+rp(best.calc.left)+'</b></span><span><u></u><b>'+savingsRate+'%</b> dari penghasilan bersih</span></div></div>'+'</div>'+
 '<div class="dkpis">'+kpis+'</div>'+
 '<div class="dgrid"><div class="dcard"><h3>Tren Tahunan</h3><p class="sub">Penghasilan bruto, penghasilan bersih, sisa gaji'+(rows.some(r=>r.calc.sav>0)?', tabungan aktual':'')+(tg>0?', dan target tabungan':'')+'. Klik sebuah titik untuk membuka lembar bulan terkait.</p>'+dashTrend(rows)+
 '<div class="dlegend"><span><u style="background:'+DC.gross+'"></u>Penghasilan Bruto</span><span><u style="background:'+DC.net+'"></u>Penghasilan Bersih</span><span><u style="background:'+DC.left+'"></u>Sisa Gaji</span>'+(rows.some(r=>r.calc.sav>0)?'<span><u style="background:'+DC.sav+'"></u>Tabungan Aktual</span>':'')+(tg>0?'<span><u style="background:var(--warn)"></u>Target Tabungan</span>':'')+'</div></div>'+
 '<div class="dcard"><h3>Alokasi Gaji</h3><p class="sub">Alokasi penghasilan tahunan selama '+n+' bulan.</p><div class="alloc">'+donutSVG(allocItems,allocTotal,rpc(allocTotal),n+' bulan')+'<div class="dlist">'+allocItems.map(x=>'<div class="dlistrow"><span>'+esc(x[0])+'</span><b>'+rp(x[1])+' <em>('+Math.round(x[1]/allocTotal*100)+'%)</em></b></div>').join('')+'</div></div></div></div>'+
 '<div class="dgrid3"><div class="dcard"><h3>Sisa Gaji Bulanan</h3><p class="sub">'+esc(best.label)+' memiliki sisa gaji tertinggi; '+esc(worst.label)+' terendah.</p><div class="dbars">'+dashBars(rows,'left')+'</div></div>'+
 '<div class="dcard"><h3>Tujuan Tabungan</h3><p class="sub">'+(tg>0?'Target tabungan bulanan: '+rp(tg)+'.':'Target tabungan bulanan belum diisi.')+'</p>'+goalHTML+'</div>'+
 '<div class="dcard"><h3>Wawasan Utama</h3><p class="sub">Ringkasan posisi keuangan Anda.</p><ul class="dins">'+insights.join('')+'</ul></div></div>'+
 '<div class="dfoot"><div><small>Rata-rata Penghasilan Bruto</small><b>'+rp(avgGross)+'</b><em>per bulan</em></div><div><small>Rata-rata Penghasilan Bersih</small><b>'+rp(avgNet)+'</b><em>per bulan</em></div><div><small>Rata-rata Sisa Gaji</small><b>'+rp(avgLeft)+'</b><em>'+savingsRate+'% dari penghasilan bersih</em></div><div><small>Proyeksi Sisa Gaji Setahun</small><b>'+rp(projectedLeft)+'</b><em>'+(n<12?'berdasarkan '+n+' bulan':'setahun penuh')+'</em></div></div>'}
new MutationObserver(()=>renderDashboard()).observe(document.getElementById('sumtables'),{childList:true,subtree:true});
document.addEventListener('click',e=>{const y=e.target.closest('[data-y]');if(y)setTimeout(renderDashboard,0);
 const dot=e.target.closest('circle[data-id],.dcol[data-id]');if(dot){const id=dot.getAttribute('data-id');if(id)setTimeout(()=>switchTo(id),0)}});

if(!window.showSaveFilePicker)document.documentElement.classList.add('nofp');

(function(){const ov=document.createElement('div');ov.id='dlgov';ov.innerHTML='<div id="dlgbox" role="dialog" aria-modal="true"><p id="dlgmsg"></p><input id="dlgin" style="display:none"><div class="bt"><button class="b" id="dlgno" type="button">Batal</button><button class="b ok" id="dlgok" type="button">OK</button></div></div>';document.body.appendChild(ov);
 function open(msg,o){return new Promise(res=>{const $m=document.getElementById('dlgmsg'),$i=document.getElementById('dlgin'),$o=document.getElementById('dlgok'),$n=document.getElementById('dlgno');
  $m.textContent=msg;$i.style.display=o.input!=null?'':'none';$i.value=o.input||'';$n.style.display=o.alert?'none':'';ov.classList.add('on');
  const done=v=>{ov.classList.remove('on');$o.onclick=$n.onclick=null;res(v)};
  $o.onclick=()=>done(o.input!=null?$i.value:true);$n.onclick=()=>done(o.input!=null?null:false);if(o.input!=null)setTimeout(()=>$i.focus(),50)})}
 window.ask=m=>open(m,{});window.askText=(m,d)=>open(m,{input:d||''});window.alert=m=>{open(String(m),{alert:1})}})();
document.querySelectorAll('.langsw button').forEach(b=>b.addEventListener('click',()=>{const l=b.dataset.lang;if(b.classList.contains('on'))return;try{if(typeof saveData==='function')saveData()}catch(e){}try{localStorage.setItem('sc_lang',l)}catch(e){}location.reload()}));
(function(){const bt=document.getElementById('thm');if(!bt)return;const L={auto:'Tema: otomatis',dark:'Tema: gelap',light:'Tema: terang'};function cur(){return document.documentElement.getAttribute('data-theme')||'auto'}function lab(){const c=cur();bt.title=L[c];bt.setAttribute('aria-label',L[c]);bt.innerHTML='<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">'+({dark:'<path d="M20 14.5A8 8 0 0 1 9.5 4 8 8 0 1 0 20 14.5z"/>',light:'<circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M2 12h2M20 12h2M5 5l1.5 1.5M17.5 17.5L19 19M19 5l-1.5 1.5M6.5 17.5L5 19"/>',auto:'<circle cx="12" cy="12" r="8"/><path d="M12 4a8 8 0 0 1 0 16z" fill="currentColor"/>'})[c]+'</svg>'}lab();bt.addEventListener('click',()=>{const n={auto:'dark',dark:'light',light:'auto'}[cur()];if(n==='auto')document.documentElement.removeAttribute('data-theme');else document.documentElement.setAttribute('data-theme',n);try{if(n==='auto')localStorage.removeItem('sc_theme');else localStorage.setItem('sc_theme',n)}catch(e){}lab()})})();

ts.addEventListener('input',e=>{const r=e.target&&e.target.dataset?e.target.dataset.r:undefined;if(r!==undefined&&TF[r])TF[r]='';const tt=e.target&&e.target.dataset?e.target.dataset.tr:undefined;if(tt){const q=tt.split(':');(TR[q[0]]=TR[q[0]]||['',''])[q[1]]=e.target.value}});

(function(){let saved=null,on=false;const H=document.documentElement;
 const MM=3.7795;
 function fit(){H.classList.add('pm');
  document.querySelectorAll('.slip,.bill').forEach(e=>{let z=0.7071,ok=false;const S=(k,v)=>e.style.setProperty(k,v,'important');
   for(let i=0;i<40;i++){S('zoom',z.toFixed(4));S('width',(148.5*MM/z).toFixed(1)+'px');S('height','auto');if(e.scrollHeight<=209*MM/z-2){ok=true;break}z*=0.97}
   S('zoom',z.toFixed(4));S('width',(148.5*MM/z).toFixed(1)+'px');S('height',(209*MM/z).toFixed(1)+'px')});
  H.classList.remove('pm')}
 function unfit(){document.querySelectorAll('.slip,.bill').forEach(e=>['zoom','width','height'].forEach(k=>e.style.removeProperty(k)))}
 function rp(){['n1','n2','n3','n4','nT'].forEach(i=>{const e=document.getElementById(i);if(e&&e.textContent.trim()&&!/Rp/.test(e.textContent))e.setAttribute('data-needrp','1')})}
 function unrp(){document.querySelectorAll('[data-needrp]').forEach(e=>e.removeAttribute('data-needrp'))}
 const IOS=/iPad|iPhone|iPod/.test(navigator.userAgent)||(navigator.platform==='MacIntel'&&navigator.maxTouchPoints>1);
 function toLight(){if(on)return;on=true;if(IOS)H.classList.add('rot');rp();saved=H.getAttribute('data-theme');H.setAttribute('data-theme','light');try{fit()}catch(e){}}
 function back(){if(!on)return;on=false;H.classList.remove('rot');unrp();if(saved===null)H.removeAttribute('data-theme');else H.setAttribute('data-theme',saved);unfit()}
 window.printNow=function(){toLight();let t0=Date.now();try{window.print()}finally{if(IOS){const g=()=>{if(on&&Date.now()-t0>2500){['touchstart','pointerdown','keydown'].forEach(k=>removeEventListener(k,g,true));back()}};['touchstart','pointerdown','keydown'].forEach(k=>addEventListener(k,g,true));setTimeout(()=>{if(on)back()},120000)}else setTimeout(()=>{if(on)back()},3000)}};addEventListener('beforeprint',toLight);addEventListener('afterprint',back);
 try{const m=matchMedia('print');const f=e=>e.matches?toLight():back();m.addEventListener?m.addEventListener('change',f):m.addListener(f)}catch(e){}
})();
/* ===== Rev 2.0.0 UI layer ===== */
(function(){
 const g=id=>document.getElementById(id),Q=(s,r)=>[...(r||document).querySelectorAll(s)];
 const RMo=window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches;
 /* steps */
 const sn=Q('.sn'),st=Q('[data-step]'),ind=g('snind');let cur=1;
 try{cur=+sessionStorage.getItem('sc_step')||1}catch(e){}
 function place(){const b=sn.find(x=>x.classList.contains('on'));if(!b||!ind)return;ind.style.left=b.offsetLeft+'px';ind.style.width=b.offsetWidth+'px';const nv=g('stepnav');if(nv&&nv.scrollWidth>nv.clientWidth)nv.scrollTo({left:b.offsetLeft-(nv.clientWidth-b.offsetWidth)/2,behavior:'auto'})}
 function go(n,scroll){n=Math.max(1,Math.min(st.length,n));cur=n;st.forEach(x=>x.classList.toggle('on',+x.dataset.step===n));sn.forEach(b=>{const k=+b.dataset.go;b.classList.toggle('on',k===n);b.classList.toggle('done',k<n)});place();try{sessionStorage.setItem('sc_step',n)}catch(e){}
  if(scroll){const bx=g('stepnav');if(bx){const y=bx.getBoundingClientRect().top+scrollY-84;if(y<scrollY)scrollTo({top:Math.max(0,y),behavior:'auto'})}}}
 sn.forEach(b=>b.addEventListener('click',()=>go(+b.dataset.go,false)));
 document.addEventListener('click',e=>{const n=e.target.closest('[data-next]'),p=e.target.closest('[data-prev]');if(n)go(cur+1,true);else if(p)go(cur-1,true)});
 addEventListener('resize',place);go(cur);setTimeout(place,60);if(document.fonts&&document.fonts.ready)document.fonts.ready.then(place);
 /* menu */
 const mn=g('menu'),mb=g('mbtn');
 if(mb){mb.addEventListener('click',e=>{e.stopPropagation();mn.classList.toggle('open')});document.addEventListener('click',e=>{if(!mn.contains(e.target))mn.classList.remove('open')});mn.addEventListener('click',e=>{if(e.target.closest('.mi'))setTimeout(()=>mn.classList.remove('open'),50)});document.addEventListener('keydown',e=>{if(e.key==='Escape')mn.classList.remove('open')})}
 /* hero hooks */
 const C=2*Math.PI*52,ring=g('h_ring'),pct=g('h_pct');
 function upd(){const n=g('k_n')._v||0,s=g('k_s')._v||0;const p=n>0?Math.max(0,Math.min(100,s/n*100)):0;ring.style.strokeDashoffset=C*(1-p/100);pct.textContent=Math.round(p)+'%'}
 const mo=(id,fn)=>{const el=g(id);if(el)new MutationObserver(fn).observe(el,{childList:true,characterData:true,subtree:true})};
 mo('k_s',()=>{upd();mini()});mo('k_n',upd);
 const hh=g('h_hello'),hp=g('h_per');
 function who(){const n=(g('o_nama')?g('o_nama').textContent:'').trim(),p=(g('o_per')?g('o_per').textContent:'').trim();const hi=hh.dataset.hi;hh.textContent=(n&&n!=='-')?hi+', '+n.split(' ')[0]:hi+'!';hp.textContent=p&&p!=='-'?p:''}
 mo('o_nama',who);mo('o_per',who);who();
 /* mini pill when hero leaves view */
 const mini_=g('mini'),mv=g('mini_v');
 function mini(){if(mv&&g('k_s'))mv.textContent=g('k_s').textContent}
 if('IntersectionObserver' in window&&g('hero')){new IntersectionObserver(es=>{mini_.classList.toggle('show',!es[0].isIntersecting&&!document.body.classList.contains('sumv'))},{threshold:0,rootMargin:'-70px 0px 0px 0px'}).observe(g('hero'))}
 mini();
 if('IntersectionObserver' in window&&g('hero')){const au=document.querySelector('.aurora');new IntersectionObserver(es=>{au.classList.toggle('still',!es[0].isIntersecting)}).observe(g('hero'));document.addEventListener('visibilitychange',()=>au.classList.toggle('still',document.hidden))}
 /* save indicator */
 const sm=g('savemsg'),sv=document.querySelector('.top .sav');
 let tt;if(sm&&sv)new MutationObserver(()=>{const t=sm.textContent.trim();const dirty=/Ctrl/.test(t);sv.classList.toggle('dirty',dirty);sv.title=dirty?t:sv.title;if(t&&!dirty){sv.classList.remove('pop');void sv.offsetWidth;sv.classList.add('pop');sm.classList.add('toast');clearTimeout(tt);tt=setTimeout(()=>sm.classList.remove('toast'),3400)}else if(dirty){sm.classList.remove('toast')}}).observe(sm,{childList:true,characterData:true,subtree:true});

 /* tab strip: persistent scroll, arrows, wheel, drag */
 const TB=g('tabs'),cs=()=>TB&&TB.querySelector('.tabscroll');
 function reveal(sc,el,smooth){const a=sc.getBoundingClientRect(),b=el.getBoundingClientRect(),pad=26;if(b.left<a.left+pad||b.right>a.right-pad){sc.scrollTo({left:sc.scrollLeft+(b.left-a.left)-(a.width-b.width)/2,behavior:'instant'})}}
 function fastBy(sc,dx){const s=sc.scrollLeft,mx=sc.scrollWidth-sc.clientWidth,to=Math.max(0,Math.min(mx,s+dx)),t0=performance.now(),D=150;sc.style.scrollBehavior='auto';const f=t=>{const k=Math.min(1,(t-t0)/D);sc.scrollLeft=s+(to-s)*(1-Math.pow(1-k,3));if(k<1)requestAnimationFrame(f);else sc.style.scrollBehavior=''};requestAnimationFrame(f)}
 window.tabsBuild=function(h){const old=cs(),keep=old?old.scrollLeft:0;TB.innerHTML=h;
  const add=TB.querySelector('.tab.add'),sc=document.createElement('div');sc.className='tabscroll';
  [...TB.querySelectorAll('.tab:not(.tabsum):not(.add)')].forEach(x=>sc.appendChild(x));
  const ar=d=>{const b=document.createElement('button');b.type='button';b.className='tarr '+d;b.setAttribute('aria-label',d==='l'?'Scroll left':'Scroll right');b.tabIndex=-1;b.innerHTML='<svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="'+(d==='l'?'M15 6l-6 6 6 6':'M9 6l6 6-6 6')+'"/></svg>';return b};
  TB.insertBefore(sc,add);TB.insertBefore(ar('l'),sc);TB.insertBefore(ar('r'),add);
  const on=sc.querySelector('.tab.on'),act=on?on.dataset.id:(TB.querySelector('.tabsum.on')?'#sum':''),prev=window._tabAct;window._tabAct=act;
  sc.style.scrollBehavior='auto';sc.scrollLeft=keep;
  if(on&&act!==prev){window._tabHold=Date.now()+1000;reveal(sc,on,prev!==undefined)}else if(on&&Date.now()<(window._tabHold||0))reveal(sc,on,false);
  sc.style.scrollBehavior='';
  const f=()=>{sc.style.setProperty('--fl',sc.scrollLeft>2?'30px':'0px');sc.style.setProperty('--fr',sc.scrollLeft+sc.clientWidth<sc.scrollWidth-2?'30px':'0px');TB.classList.toggle('canL',sc.scrollLeft>2);TB.classList.toggle('canR',sc.scrollLeft+sc.clientWidth<sc.scrollWidth-2)};
  sc.addEventListener('scroll',f,{passive:true});f();requestAnimationFrame(f);setTimeout(f,350)};
 if(TB){
  TB.addEventListener('click',e=>{const b=e.target.closest('.tarr');if(!b)return;const sc=cs();if(sc)fastBy(sc,(b.classList.contains('l')?-1:1)*Math.max(160,sc.clientWidth*.7))});
  TB.addEventListener('wheel',e=>{const sc=cs();if(!sc||!e.target.closest('.tabscroll'))return;const dx=Math.abs(e.deltaX)>Math.abs(e.deltaY)?e.deltaX:e.deltaY,mx=sc.scrollWidth-sc.clientWidth;if(mx<=0||!dx)return;if((dx<0&&sc.scrollLeft<=0)||(dx>0&&sc.scrollLeft>=mx-1))return;e.preventDefault();sc.scrollBy({left:dx,behavior:'instant'})},{passive:false});
  let down=false,sx=0,sl=0,moved=false,swallow=false;
  TB.addEventListener('pointerdown',e=>{const sc=cs();if(e.pointerType!=='mouse'||e.button!==0||!sc||!e.target.closest('.tabscroll'))return;down=true;moved=false;sx=e.clientX;sl=sc.scrollLeft});
  addEventListener('pointermove',e=>{if(!down)return;const sc=cs();if(!sc)return;const dx=e.clientX-sx;if(!moved&&Math.abs(dx)>5){moved=true;sc.classList.add('drag')}if(moved)sc.scrollLeft=sl-dx});
  addEventListener('pointerup',()=>{if(!down)return;down=false;const sc=cs();if(sc)sc.classList.remove('drag');if(moved){swallow=true;setTimeout(()=>{swallow=false},0)}moved=false});
  TB.addEventListener('click',e=>{if(swallow){e.stopPropagation();e.preventDefault();swallow=false}},true);
  addEventListener('resize',()=>{const sc=cs();if(sc)sc.dispatchEvent(new Event('scroll'))})}
 try{tabSig='';renderTabs()}catch(e){}
 /* dashboard motion */
 function cnt(el){if(RMo)return;const t=el.textContent.trim();let m=t.match(/^(-?Rp\s?-?)([\d.]+)$/),to,fmt;
  if(m){to=parseInt(m[2].replace(/\./g,''),10);if(!isFinite(to)||to<2)return;fmt=v=>m[1]+Math.round(v).toLocaleString('id-ID')}
  else{m=t.match(/^(-?\d+(?:[.,]\d+)?)%$/);if(!m)return;const sep=m[1].indexOf(',')>=0?',':'.',d=(m[1].split(/[.,]/)[1]||'').length;to=parseFloat(m[1].replace(',','.'));if(!isFinite(to)||to===0)return;fmt=v=>v.toFixed(d).replace('.',sep)+'%'}
  const t0=performance.now(),D=450;el.textContent=fmt(0);const step=now=>{const k=Math.min(1,(now-t0)/D),e=1-Math.pow(1-k,4);el.textContent=fmt(to*e);if(k<1)requestAnimationFrame(step);else el.textContent=t};requestAnimationFrame(step)}
 function enh(){const d=g('dash');if(!d)return;
  Q('.dchart polyline,.dchart path,.spk svg polyline,.spk svg path',d).forEach(el=>{const cs=getComputedStyle(el);if(cs.fill==='none'&&cs.stroke!=='none'){el.setAttribute('pathLength','1');el.setAttribute('data-draw','')}});
  Q('.dkpi>b,.dfoot b,.gst b,.rmid b,.dnum',d).forEach(cnt);
  const dn=d.querySelector('.donut');if(dn){const ps=Q('path',dn);const find=nm=>ps.find(p=>{const t=p.querySelector('title');return t&&t.textContent.indexOf(nm+':')===0});
   Q('.dlistrow',d).forEach(r=>{const nm=r.firstElementChild.textContent.trim();r.addEventListener('mouseenter',()=>{const p=find(nm);if(p){dn.classList.add('hov');p.classList.add('on')}});r.addEventListener('mouseleave',()=>{dn.classList.remove('hov');ps.forEach(p=>p.classList.remove('on'))})});
   ps.forEach(p=>{p.addEventListener('mouseenter',()=>{dn.classList.add('hov');p.classList.add('on');const t=p.querySelector('title');if(t){const nm=t.textContent.split(':')[0];Q('.dlistrow',d).forEach(r=>r.style.background=r.firstElementChild.textContent.trim()===nm?'var(--soft)':'')}});p.addEventListener('mouseleave',()=>{dn.classList.remove('hov');p.classList.remove('on');Q('.dlistrow',d).forEach(r=>r.style.background='')})})}}
 if(g('dash'))new MutationObserver(enh).observe(g('dash'),{childList:true});
 /* when the sheet tab changes via JS, keep hero fresh */
 upd();
})();

(function(){const g=id=>document.getElementById(id),ids=['n1','n2','n3','n4','nT'];
 function trim(){const m=matchMedia('(max-width:560px)').matches;ids.forEach(i=>{const e=g(i);if(!e)return;const t=e.textContent;if(m){if(/^\s*Rp\s/.test(t))e.textContent=t.replace(/^\s*Rp\s*/,'')}else if(!/Rp/.test(t)&&t.trim()){e.textContent='Rp '+t.trim()}})}
 ids.forEach(i=>{const e=g(i);if(e)new MutationObserver(trim).observe(e,{childList:true,characterData:true,subtree:true})});
 addEventListener('resize',trim);trim()})();

(function(){const TB=document.getElementById('tabs'),mq=matchMedia('(max-width:900px)');if(!TB)return;
 function place(){const slot=document.querySelector('.top-in');if(!slot)return;
  if(mq.matches){if(TB.parentNode!==document.body)document.body.appendChild(TB)}
  else if(TB.parentNode!==slot)slot.insertBefore(TB,slot.querySelector('.top-r'))}
 place();(mq.addEventListener?mq.addEventListener('change',place):mq.addListener(place))})();
;(function(){
 const SEL='.step input.un,.step input.en,.step input.cn,.step input.cm,.step .rp input,#co,#nama,.step input[type=text]';
 let q=0;
 function fitOne(e){if(e.type==='checkbox'||e.type==='hidden'||e.type==='file'||e.type==='date'||e.type==='month'||!e.offsetParent)return;
  e.style.removeProperty('font-size');let fs=parseFloat(getComputedStyle(e).fontSize),n=0;
  while(e.scrollWidth>e.clientWidth+1&&fs>11&&n++<30){fs-=.5;e.style.setProperty('font-size',fs+'px','important')}}
 function run(){q=0;const els=[...document.querySelectorAll(SEL)];els.forEach(fitOne);
  const g={};els.forEach(e=>{if(!e.offsetParent||!e.style.fontSize)return;const k=(e.parentElement&&e.parentElement.className||'')+'|'+e.className;const f=parseFloat(e.style.fontSize);if(!(k in g)||f<g[k])g[k]=f});
  els.forEach(e=>{if(!e.offsetParent)return;const k=(e.parentElement&&e.parentElement.className||'')+'|'+e.className;if(k in g)e.style.setProperty('font-size',g[k]+'px','important')})}
 function sched(){if(!q)q=requestAnimationFrame(run)}
 document.addEventListener('input',sched,true);document.addEventListener('change',sched,true);document.addEventListener('click',()=>setTimeout(sched,60),true);
 addEventListener('resize',sched);
 try{new MutationObserver(sched).observe(document.body,{childList:true,subtree:true})}catch(e){}
 setTimeout(sched,300);
})();
<@@/script></body></html>
</script>
<script type="text/plain" id="src-en"><!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,maximum-scale=1"><meta name="apple-mobile-web-app-capable" content="yes"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-status-bar-style" content="default"><meta name="theme-color" content="#4a6678">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin><link href="https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,400;9..40,500;9..40,600;9..40,700&display=swap" rel="stylesheet"><title>Salary Calculation Rev 1.7.0</title>

<style>
:root{--card:#fff;--bg:#f5f6f6;--ink:#2a2e32;--onink:#fff;--hov:#000;--mut:#6a7279;--line:#e3e5e6;--acc:#4a6678;--soft:#f0f3f4;--soft2:#fafbfb;--track:#eef0f1;--good:#3d6b4f;--bad:#9a4a4a;--warn:#b36b3c;--warn2:#9a6b3a;--goodbg:#e8f0ea;--warnbg:#f6ece1;--goodbg2:#f4f8f5;--warnbg2:#fbf6f1;--badbg2:#faf3f3;--goodbd:#d3e2d8;--warnbd:#ead9c9;--badbd:#e7d2d2;--calon:#e6edf1;--cgross:#cfd8de;--cnet:#9fb3c0;--ctax:#39424a;--ccut:#66707a;--cloan:#929ba3;--ccc:#b4bcc3;--coth:#d4d9dd;--cot:#c9d3d9;--sun:#c9b79a;--shadow:rgba(42,46,50,.10);--g1:#56707f;--g2:#6b7f8c;--grad:linear-gradient(135deg,var(--g1),var(--g2));--hero:linear-gradient(125deg,#586f7d 0%,#66798a 58%,#7a8794 100%);--font:"DM Sans","Helvetica Neue",Helvetica,"Segoe UI",system-ui,-apple-system,Roboto,Arial,sans-serif;color-scheme:light}
*{box-sizing:border-box}
body{margin:0;font:13px/1.5 var(--font);background:var(--bg);color:var(--ink);-webkit-print-color-adjust:exact;print-color-adjust:exact}
:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
.app{display:grid;grid-template-columns:clamp(330px,24vw,460px) minmax(0,1fr);gap:32px;padding:32px;align-items:start}
.main{display:grid;gap:20px;min-width:0}
.panel{background:var(--card);border:1px solid var(--line);padding:26px 24px 24px;position:sticky;top:16px;max-height:calc(100vh - 74px);overflow:auto}
.brand{margin-bottom:20px}.brand b{display:block;font-size:20px;font-weight:300;letter-spacing:.2px}.brand span{color:var(--mut);font-size:12px}
.tb{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.b{font:500 12px var(--font);padding:10px 8px;border:1px solid var(--line);background:var(--card);color:var(--ink);cursor:pointer;border-radius:2px;transition:border-color .15s,background .15s}
.b:hover{border-color:var(--ink)}.sav{background:var(--ink);border-color:var(--ink);color:var(--onink)}.sav:hover{background:var(--hov)}.del{color:var(--bad)}.del:hover{border-color:var(--bad)}
#savemsg{min-height:20px;margin:8px 0 0;font-size:12px;color:var(--mut)}
.panel h3,.panel .sh{margin:24px 0 12px;padding-bottom:6px;border-bottom:1px solid var(--line);font-size:13px;font-weight:600}
.g{display:grid;grid-template-columns:1fr 1fr;gap:14px 16px}
label{display:flex;flex-direction:column;gap:2px;font-size:12px;color:var(--mut)}
input,select{font:inherit;font-size:13px;color:var(--ink);padding:5px 0;border:0;border-bottom:1px solid var(--line);background:transparent;border-radius:0;width:100%}
input:focus,select:focus{outline:0;border-bottom-color:var(--acc)}
input::placeholder{color:#a9b0b6}
input[type=number]{-moz-appearance:textfield}input::-webkit-inner-spin-button,input::-webkit-outer-spin-button{-webkit-appearance:none;margin:0}
input[readonly]{color:var(--acc);font-weight:600}
.rp{position:relative;display:block}.rp::before{content:'Rp';position:absolute;left:0;top:50%;transform:translateY(-50%);color:var(--mut);font-size:12px;pointer-events:none}.rp input{padding-left:24px}
.tsw{max-height:340px;overflow:auto;border:1px solid var(--line)}
.ts{width:100%;border-collapse:collapse;font-size:11px}.ts th{position:sticky;top:0;z-index:1;background:var(--soft);color:var(--mut);padding:5px 2px;font-weight:500}
.ts td{border-bottom:1px solid var(--line);padding:0;text-align:center}.ts td:first-child{color:var(--mut);width:28px}
.ts input{padding:4px 2px;text-align:center;border:0}.ts input:focus{background:var(--soft)}
.ts td.c{color:var(--acc);padding:0 3px;background:var(--soft2)}
.panel .note{font-size:11px;color:var(--mut);margin:14px 0 0}.panel .note a{color:var(--acc)}
.kpi{display:grid;grid-template-columns:repeat(4,1fr);background:var(--card);border:1px solid var(--line)}
.kpi>div{padding:14px 18px;border-left:1px solid var(--line);min-width:0}.kpi>div:first-child{border-left:0}
.kpi small{display:block;color:var(--mut);font-size:12px}.kpi b{display:block;font-size:19px;font-weight:300;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.kpi .hl b{color:var(--acc);font-weight:500}
.slip{background:var(--card);width:100%;min-height:297mm;margin:0;padding:16mm 16mm 12mm;border:1px solid var(--line)}
.kop{padding-bottom:12px;border-bottom:1px solid var(--ink)}.kop b{font-size:20px;font-weight:300;letter-spacing:.2px}
.slip h2,.bill h2{margin:22px 0 12px;font-size:24px;font-weight:300;letter-spacing:.2px}
.id{width:100%;margin-bottom:22px;border-collapse:collapse}.id td{padding:5px 0;border-bottom:1px solid var(--line)}.id td:nth-child(odd){width:20%;color:var(--mut)}.id td:nth-child(even){font-weight:500}
.two,.tot{display:grid;grid-template-columns:1fr 1fr;gap:28px}
.two h4{margin:0 0 4px;padding-bottom:6px;border-bottom:1px solid var(--ink);font-size:14px;font-weight:600}
.row{display:flex;justify-content:space-between;gap:10px;padding:6px 0;border-bottom:1px solid var(--line)}
.row span:last-child{white-space:nowrap;font-variant-numeric:tabular-nums}
.tot{margin-top:6px}.tot>div{display:flex;justify-content:space-between;gap:8px;padding:8px 0;font-weight:600}
.net{margin-top:20px;display:flex;justify-content:space-between;align-items:baseline;gap:12px;padding:16px 20px;background:var(--soft);border-left:3px solid var(--acc)}
.net span:first-child{font-size:15px;color:var(--mut)}.net span:last-child{font-size:28px;font-weight:300;white-space:nowrap;font-variant-numeric:tabular-nums}
.ot{width:100%;border-collapse:collapse;margin-top:26px;font-size:12px}.ot th,.ot td{border-bottom:1px solid var(--line);padding:6px 4px;text-align:center;font-variant-numeric:tabular-nums}
.ot th{color:var(--mut);font-weight:500;border-bottom-color:var(--ink)}.ot td:first-child,.ot th:first-child{text-align:left}.ot td:first-child{color:var(--mut)}
.sig{display:grid;grid-template-columns:1fr 1fr;gap:60px;margin-top:30px;text-align:center;color:var(--mut)}.sig div{height:100px}
.slip .note{font-size:10px;color:#a3a9ae;margin-top:16px;text-align:center}
@media screen{.fin{background:var(--card);border:1px solid var(--line);padding:24px}}
.fin h3{margin:28px 0 12px;padding-bottom:6px;border-bottom:1px solid var(--line);font-size:13px;font-weight:600}.fin h3:first-child{margin-top:0}
.sgrow{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:6px 0;border-bottom:1px solid var(--line)}.sgrow>span:first-child{color:var(--mut)}
.sgrow .rp{width:190px}.sgrow .rp input{text-align:right}.sgrow b{font-weight:500;font-variant-numeric:tabular-nums}
.sgrow:not(.res){padding-right:40px}.sgrow.res{border:0;margin-top:12px;padding:16px 20px;background:var(--soft);border-left:3px solid var(--acc)}.sgrow.res b{font-size:30px;font-weight:300}
.ch,.cr{display:grid;grid-template-columns:1.5fr 1fr 150px 28px;gap:12px;align-items:center}.ch{color:var(--mut);font-size:11.5px}.cr{padding:2px 0}
.ur{display:grid;grid-template-columns:1.5fr 1fr 28px;gap:12px;align-items:center;padding:2px 0}
.x{border:0;background:none;color:var(--mut);cursor:pointer;font-size:14px;padding:0}.x:hover{color:var(--bad)}
.add{margin-top:12px;width:auto;padding:8px 14px}
.proj{display:grid;grid-template-columns:repeat(8,1fr);margin-top:18px;border:1px solid var(--line)}.proj div{padding:8px;border-left:1px solid var(--line);min-width:0}.proj div:first-child{border-left:0;background:var(--soft)}
.proj small{display:block;color:var(--mut);font-size:11px}.proj b{display:block;font-weight:500;font-size:12px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.cards{display:grid;grid-template-columns:1fr 1fr;gap:28px}.cname{font-weight:600;margin-bottom:8px}
.ctot{display:flex;justify-content:space-between;margin-top:10px;padding-top:10px;border-top:1px solid var(--ink);font-weight:600}
.sgrow>input{flex:1;color:var(--mut)}.sgrow>input:focus,.er .en:focus{color:var(--ink)}
.er{display:grid;grid-template-columns:1fr 190px 28px;gap:12px;align-items:center;padding:2px 0;border-bottom:1px solid var(--line)}.er .en{color:var(--mut)}.er .rp input{text-align:right}
.pr{display:grid;grid-template-columns:1fr 1fr 24px;gap:10px;align-items:center;padding:3px 0}.pr .rp input{text-align:right}
#cuts:empty::before,#lns:empty::before{content:'Belum ada data. Klik tombol di bawah untuk menambahkan.';color:var(--mut);font-size:12px;display:block;padding:2px 0 4px}
.fin .note{font-size:11px;color:var(--mut);margin:10px 0 0}
@media(max-width:700px){.cards{grid-template-columns:1fr}.proj{grid-template-columns:repeat(4,1fr)}.proj div:nth-child(5){border-left:0}.proj div:nth-child(n+5){border-top:1px solid var(--line)}.ch{display:none}.cr{grid-template-columns:1fr 1fr 28px}.cr .cm{grid-column:1/3}.sgrow .rp{width:140px}}
@media(max-width:700px){.er{grid-template-columns:1fr 130px 28px}}
@media(max-width:900px){.app{grid-template-columns:1fr;padding:12px;gap:16px}.panel{position:static;max-height:none}}
@media(max-width:700px){.kpi{grid-template-columns:1fr 1fr}.kpi>div:nth-child(3){border-left:0}.kpi>div:nth-child(n+3){border-top:1px solid var(--line)}}
@media(max-width:560px){.two,.tot{grid-template-columns:1fr;gap:14px}.net span:last-child{font-size:24px}.slip{padding:20px 14px}}
@media(min-width:1800px){.main{grid-template-columns:minmax(0,1.15fr) minmax(0,1fr);align-items:start}.kpi,.flow{grid-column:1/-1}}
.bill{display:none}.bill .sec{margin:22px 0 4px;padding-bottom:6px;border-bottom:1px solid var(--ink);font-size:13px;font-weight:600}.row{break-inside:avoid}.two.wide{grid-template-columns:1fr;row-gap:14px}
.kpi{position:sticky;top:0;z-index:5;box-shadow:0 10px 0 var(--bg)}
.flow{background:var(--card);border:1px solid var(--line);padding:16px 20px}.fh{display:flex;justify-content:space-between;align-items:baseline;gap:12px;margin-bottom:10px}.fh b{font-size:13px;font-weight:600}.fh small{color:var(--mut);font-size:12px}
.fbar{display:flex;height:12px;background:var(--soft);overflow:hidden}.fbar i{display:block;min-width:2px;transition:width .35s ease}
.fleg{display:flex;flex-wrap:wrap;gap:6px 18px;margin-top:12px;font-size:12px;color:var(--mut)}.fleg u,.calleg u{display:inline-block;width:9px;height:9px;margin-right:6px;text-decoration:none}.fleg b{color:var(--ink);font-weight:500;font-variant-numeric:tabular-nums}.fleg em{font-style:normal;opacity:.7}
.calh{margin:22px 0 8px;padding-bottom:6px;border-bottom:1px solid var(--ink);font-size:13px;font-weight:600}
.cal{display:grid;grid-template-columns:repeat(16,1fr);gap:3px}.d{display:flex;flex-direction:column;justify-content:space-between;aspect-ratio:1.3;padding:2px 3px;border:1px solid var(--line);font-size:.8em}
.d small{font-size:.8em;line-height:1;color:var(--mut)}.d b{align-self:flex-end;font-weight:500;font-size:1.1em;line-height:1}
.c-on{background:var(--calon);border-color:var(--calon)}.c-ot{background:#a9c0cd;border-color:#a9c0cd}.c-off{background:var(--acc);border-color:var(--acc)}.d.c-off,.d.c-off small{color:var(--onink)}
.calleg{display:flex;gap:16px;margin-top:8px;font-size:.8em;color:var(--mut)}
.pb{display:flex;align-items:flex-end;height:36px;margin-bottom:6px}.pb i{display:block;width:42%;min-height:2px;background:var(--cgross)}.proj div:first-child .pb i{background:var(--acc)}
body{padding-bottom:50px}
.tabs{position:fixed;left:0;right:0;bottom:0;z-index:30;display:flex;align-items:stretch;height:42px;background:var(--card);border-top:1px solid var(--line);overflow-x:auto}
.tab{flex:none;display:flex;align-items:center;gap:8px;padding:0 16px;border:0;border-right:1px solid var(--line);background:var(--soft2);color:var(--mut);font:500 12px var(--font);cursor:pointer;white-space:nowrap}
.tab:hover{color:var(--ink)}.tab.on{background:var(--card);color:var(--ink);box-shadow:inset 0 2px 0 var(--acc)}.tab.tabsum{font-weight:600}.tab.add{color:var(--acc)}
.tx{color:var(--mut);padding:0 2px}.tx:hover{color:var(--bad)}
#summary{display:none;padding:32px}body.sumv #summary{display:block}body.sumv .app{display:none}
.sumwrap{background:var(--card);border:1px solid var(--line);padding:28px}
.sumh{display:flex;justify-content:space-between;align-items:flex-end;gap:16px;flex-wrap:wrap}.sumh h2{margin:0;font-size:24px;font-weight:300}.sumh p{margin:4px 0 0;color:var(--mut)}.sumbtn{display:flex;gap:8px}
.sumleg{display:flex;gap:18px;margin:22px 0 8px;font-size:12px;color:var(--mut)}.sumleg u{display:inline-block;width:9px;height:9px;margin-right:6px;text-decoration:none}
.bn{background:var(--cgross)}.bl{background:var(--acc)}
.sumchart{display:flex;gap:18px;align-items:flex-end;overflow-x:auto;padding:8px 4px 4px;border-bottom:1px solid var(--line)}
.sc{flex:none;display:flex;flex-direction:column;align-items:center;gap:6px;cursor:pointer;min-width:46px}.bars{display:flex;align-items:flex-end;gap:3px;height:124px}.bars i{display:block;width:16px}.sc small{color:var(--mut);font-size:11px}.sc:hover small{color:var(--ink)}
.sumscroll{overflow-x:auto;margin-top:18px}.sumtab{width:100%;border-collapse:collapse;font-size:13px;font-variant-numeric:tabular-nums}
.sumtab th{text-align:right;color:var(--mut);font-weight:500;font-size:12px;padding:8px 10px;border-bottom:1px solid var(--ink);white-space:nowrap}.sumtab th:first-child,.sumtab td:first-child{text-align:left}
.sumtab td{padding:9px 10px;text-align:right;border-bottom:1px solid var(--line);white-space:nowrap}.sumtab tbody tr{cursor:pointer}.sumtab tbody tr:hover{background:var(--soft)}
.sumtab .sl{font-weight:600;color:var(--acc)}.sumtab .neg{color:var(--bad)}.sumtab tfoot td{font-weight:600;border-bottom:0;background:var(--soft2)}
.sumwrap .note{font-size:11px;color:var(--mut);margin:16px 0 0}
@media(max-width:900px){#summary{padding:12px}.sumwrap{padding:16px}}
.kpi em{display:block;font-style:normal;font-size:12px;color:var(--mut);margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ytdl{display:flex;flex-wrap:wrap;gap:2px 18px;margin-top:8px;font-size:.85em;color:var(--mut)}.ytdl:empty{display:none}.ytdl b{color:var(--ink);font-weight:600}.ytdl i{font-style:normal;color:var(--ink);font-variant-numeric:tabular-nums}
.rg{display:grid;grid-template-columns:1fr 1fr;gap:0 24px}.warn{margin-top:6px;font-size:.85em;color:var(--bad)}
.yh{margin:28px 0 6px;font-size:15px;font-weight:600}.sumnote{font-size:12px;color:var(--mut);margin:6px 0 0}
.sumtab th[colspan]{text-align:center;border-bottom:1px solid var(--line)}.sumtab th.ytd,.sumtab td.ytd{border-left:1px solid var(--line)}
.sh{list-style:none;cursor:pointer;display:flex;justify-content:space-between;align-items:center}.sh::-webkit-details-marker{display:none}.sh::after{content:'−';color:var(--mut);font-weight:400}details:not([open])>.sh::after{content:'+'}
.hint{background:var(--card);border:1px solid var(--line);border-left:3px solid var(--acc);padding:14px 20px}.hint b{display:block;margin-bottom:6px}.hint ol{margin:0;padding-left:18px;color:var(--mut)}
.pills{display:flex;gap:8px;margin:22px 0 4px;flex-wrap:wrap}.pill{border:1px solid var(--line);background:var(--card);color:var(--mut);padding:6px 14px;font:500 12px var(--font);cursor:pointer}.pill.on{background:var(--ink);border-color:var(--ink);color:var(--onink)}
.acards{display:grid;grid-template-columns:repeat(5,1fr);border:1px solid var(--line);margin-top:16px}.acards>div{padding:14px 16px;border-left:1px solid var(--line);min-width:0}.acards>div:first-child{border-left:0}
.acards small{display:block;color:var(--mut);font-size:12px}.acards b{display:block;font-size:19px;font-weight:300;white-space:nowrap}.acards em{display:block;font-style:normal;font-size:12px;color:var(--mut)}.acards .hl b{color:var(--acc);font-weight:500}
.ah{margin:26px 0 8px;padding-bottom:6px;border-bottom:1px solid var(--line);font-size:13px;font-weight:600}
.agrid{display:grid;grid-template-columns:1.6fr 1fr;gap:28px;align-items:start}.agrid svg{width:100%;height:auto}
.ins{margin:0;padding:0;list-style:none}.ins li{padding:8px 0;border-bottom:1px solid var(--line);line-height:1.5}
.tleg{display:flex;gap:18px;font-size:12px;color:var(--mut);margin-bottom:4px}.tleg u{display:inline-block;width:9px;height:9px;margin-right:6px;text-decoration:none}
@media(max-width:900px){.acards{grid-template-columns:1fr 1fr}.agrid{grid-template-columns:1fr}}
.tbar{height:6px;background:var(--soft);margin:6px 0 2px}.tbar.big{height:10px;margin:8px 0 4px}.tbar i{display:block;height:100%;width:0;background:var(--acc);transition:width .3s}
.bkbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;background:var(--card);border:1px solid var(--line);border-left:3px solid var(--warn);padding:10px 16px}.bkbar .b{margin-left:8px}
.acards.a4{grid-template-columns:repeat(4,1fr)}
@media(max-width:900px){.acards.a4{grid-template-columns:1fr 1fr}}
.until{display:block;margin-top:1px;color:var(--mut);font-size:.72em;line-height:1.15;font-weight:400}.cardh{padding:8px 0 2px;font-weight:600;color:var(--acc)}
@page{size:A4 landscape;margin:0}
@media print{.cal{gap:2px}.slip h2{margin:12px 0 8px}.slip .id{margin-bottom:14px}.slip .net{margin-top:12px}.slip .ot{margin-top:12px}.slip .calh{margin:14px 0 6px}.slip .sig{margin-top:14px}.slip .sig div{height:62px}.slip .note{margin-top:8px}.bill .row{padding:4px 9px}.bill .sec{margin:16px 0 4px}.bill .net{margin-top:14px}.bill .note{margin-top:8px}body{background:var(--card);padding:0}.no-print{display:none!important}.app{display:block;padding:0;max-width:none}.main{display:flex;align-items:flex-start;width:297mm}.slip,.bill{zoom:.7071;font-size:14px;flex:none;width:209mm;max-width:none;margin:0;border:0}.slip{height:295mm;min-height:0;overflow:hidden}.bill{display:block;padding:14mm 16mm 8mm;min-height:295mm;height:auto;overflow:visible;border-left:1px dashed #c9cdd0}}

/* ===== Annual Dashboard ===== */
#ana{display:none}
.dash{display:grid;gap:20px;margin-top:26px}
.dhero{display:grid;grid-template-columns:minmax(0,1.35fr) auto;align-items:end;gap:24px;padding:30px 32px;background:var(--card);border:1px solid var(--line);border-radius:22px}
.dhero h2{margin:0;font-size:34px;font-weight:300;letter-spacing:-.2px}
.dhero p{margin:8px 0 0;color:var(--mut);font-size:13px;max-width:640px}
.dhero .badge{display:inline-flex;align-items:center;gap:8px;padding:8px 15px;border:1px solid var(--line);border-radius:999px;background:var(--soft);color:var(--mut);font-size:12px;font-weight:500;white-space:nowrap}
.dhero .badge i{width:8px;height:8px;border-radius:50%;background:var(--acc)}
.dkpis{display:grid;grid-template-columns:repeat(6,1fr);gap:14px}
.dkpi{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:20px;min-width:0;box-shadow:0 1px 3px rgba(42,46,50,.05)}
.dkpi small{display:block;color:var(--mut);font-size:12px}
.dkpi b{display:block;margin-top:8px;font-size:24px;font-weight:300;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-variant-numeric:tabular-nums}
.dkpi em{display:block;font-style:normal;margin-top:5px;font-size:11.5px;color:var(--mut);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.dkpi .chip{display:inline-flex;margin-top:11px;padding:4px 11px;border-radius:999px;background:var(--soft);color:var(--acc);font-size:11px;font-weight:600}
.dkpi .chip.good{color:var(--good)}.dkpi .chip.bad{color:var(--bad)}.dkpi .chip.warn{color:var(--warn)}
.dkpi .kh{display:flex;align-items:center;gap:9px}.dkpi .kic{width:26px;height:26px;border-radius:50%;background:var(--soft);display:grid;place-items:center;font-size:12px;font-weight:600;flex:none}
.dkpi b{margin-top:12px;font-size:22px}
.dkpi .tr{display:block;margin-top:6px;font-size:11.5px;font-weight:600;white-space:nowrap}.dkpi .tr em{display:inline;margin:0;font-weight:400;color:var(--mut);font-size:11px}
.dkpi .tr.good{color:var(--good)}.dkpi .tr.bad{color:var(--bad)}.dkpi .tr.flat{color:var(--mut);font-weight:400}
.spk{position:relative;height:34px;margin:12px 0 4px}.spk svg{width:100%;height:100%;display:block;overflow:visible}
.spk .dot{position:absolute;width:8px;height:8px;border-radius:50%;background:var(--card);border:2px solid;transform:translate(-50%,-50%)}
.spk.one{border-bottom:1px dashed var(--line)}
.dkpi{transition:transform .15s,box-shadow .15s}.dkpi:hover{transform:translateY(-2px);box-shadow:0 6px 16px rgba(42,46,50,.08)}
@media print{.dkpi{transition:none}.dkpi:hover{transform:none}}
.dkpi.hl{background:linear-gradient(180deg,var(--card),var(--soft2))}
.dkpi.hl b{font-size:22px;color:var(--acc);font-weight:400}
.dgrid{display:grid;grid-template-columns:minmax(0,1.8fr) minmax(0,1fr);gap:20px;align-items:stretch}
.dgrid3{display:grid;grid-template-columns:minmax(0,1.35fr) minmax(0,1fr) minmax(0,1.15fr);gap:20px;align-items:stretch}
.dcard{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:24px;box-shadow:0 1px 3px rgba(42,46,50,.05);min-width:0;display:flex;flex-direction:column}
.dcard h3{margin:0 0 5px;font-size:16px;font-weight:600}
.dcard .sub{margin:0 0 18px;color:var(--mut);font-size:12px}
.dchart{width:100%;height:auto;display:block;flex:1}
.dlegend{display:flex;flex-wrap:wrap;gap:8px 18px;margin-top:16px;font-size:12px;color:var(--mut)}
.dlegend u{display:inline-block;width:10px;height:10px;margin-right:7px;border-radius:3px;text-decoration:none}
.dlegend b{color:var(--ink);font-weight:500;font-variant-numeric:tabular-nums}
.alloc{display:grid;grid-template-columns:170px minmax(0,1fr);gap:22px;align-items:center;flex:1}
.donut{width:170px;height:170px}
.donutcenter{font:300 20px var(--font);fill:var(--ink)}
.donutlabel{font:500 10.5px var(--font);fill:var(--mut)}
.dlist{display:grid;gap:10px}
.dlistrow{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:12px;align-items:center;padding:10px 0;border-bottom:1px solid var(--line);font-size:12.5px}
.dlistrow:last-child{border-bottom:0}
.dlistrow span:first-child{color:var(--mut)}
.dlistrow b{font-weight:500;font-variant-numeric:tabular-nums;white-space:nowrap}
.dlistrow b em{font-style:normal;opacity:.65;font-weight:400}
.dlistrow b.neg{color:var(--bad)}
.dprogress{height:12px;border-radius:999px;background:var(--soft);overflow:hidden;margin:12px 0 16px}
.dprogress i{display:block;height:100%;border-radius:999px;background:var(--acc);transition:width .4s ease}
.dprogress.good i{background:var(--good)}
.dprogress.bad i{background:var(--bad)}
.dbars{display:grid;gap:12px;flex:1;align-content:start}
.dbar{display:grid;grid-template-columns:52px minmax(0,1fr) 116px;gap:12px;align-items:center;font-size:12px}
.dbar .m{color:var(--mut);font-weight:500}
.dbar .track{height:9px;border-radius:999px;background:var(--soft);overflow:hidden}
.dbar .track i{display:block;height:100%;border-radius:999px;background:var(--acc);transition:width .35s ease}
.dbar .v{text-align:right;font-variant-numeric:tabular-nums;font-weight:500}
.dbar .v.neg{color:var(--bad)}
.dins{margin:0;padding:0;list-style:none;display:grid;gap:12px;flex:1;align-content:start}
.dins li{display:flex;gap:13px;align-items:flex-start;padding:14px 16px;border:1px solid var(--line);border-radius:16px;background:var(--soft2);font-size:12.5px;line-height:1.6}
.dins li.good{border-color:var(--goodbd);background:var(--goodbg2)}
.dins li.warn{border-color:var(--warnbd);background:var(--warnbg2)}
.dins li.bad{border-color:var(--badbd);background:var(--badbg2)}
.dins li .ic{flex:none;width:30px;height:30px;border-radius:50%;display:grid;place-items:center;background:var(--card);border:1px solid var(--line);font-size:13px;color:var(--acc)}
.dins li.good .ic{color:var(--good);border-color:var(--goodbd)}
.dins li.warn .ic{color:var(--warn);border-color:var(--warnbd)}
.dins li.bad .ic{color:var(--bad);border-color:var(--badbd)}
.dins li p{margin:0}
.dins b{font-weight:600}
.dins .k{display:block;margin-top:4px;font-size:11.5px;color:var(--mut)}
.dfoot{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.dfoot>div{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:18px 20px}
.dfoot small{display:block;color:var(--mut);font-size:12px}
.dfoot b{display:block;margin-top:7px;font-size:20px;font-weight:300;font-variant-numeric:tabular-nums}
.dfoot em{display:block;font-style:normal;margin-top:4px;font-size:11.5px;color:var(--mut)}
@media(max-width:1300px){.dkpis{grid-template-columns:repeat(3,1fr)}.dgrid,.dgrid3{grid-template-columns:1fr}.dfoot{grid-template-columns:1fr 1fr}.dhero{grid-template-columns:1fr}}
/* Savings Goal ring */
.ringw{position:relative;width:140px;height:140px;flex:none}.ringw svg{width:100%;height:100%}
.rmid{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center}.rmid b{font-size:24px;font-weight:300}.rmid small{color:var(--mut);font-size:11px}
.goal{display:flex;align-items:center;gap:24px;flex-wrap:wrap;flex:1}.gtxt{display:grid;gap:13px;min-width:0}.gtxt small{display:block;color:var(--mut);font-size:12px}.gtxt b{font-weight:500;font-size:15px;font-variant-numeric:tabular-nums}.gtxt b.neg{color:var(--bad)}
/* Key Insights: ringkas dan proporsional */
.dins{gap:8px}.dins li{gap:10px;padding:9px 12px;border-radius:12px;font-size:12px;line-height:1.45}.dins li .ic{width:24px;height:24px;font-size:11px}.dins .k{margin-top:2px;font-size:11px}
@media(max-width:700px){.dkpis{grid-template-columns:1fr 1fr}.dfoot{grid-template-columns:1fr}.alloc{grid-template-columns:1fr}.donut{margin:0 auto}.dhero h2{font-size:27px}}


.dgrid3{align-items:stretch}
.dbars{flex:1;align-content:space-evenly;gap:8px}
.goal{justify-content:center;align-content:center}
.dins{flex:1;align-content:space-evenly;gap:10px}
.dins li{padding:12px 14px}

/* ===== iPhone / mobile ===== */
html{-webkit-text-size-adjust:100%;text-size-adjust:100%}
@media(max-width:700px){
 body{padding-bottom:calc(58px + env(safe-area-inset-bottom))}
 .app{padding:10px;gap:12px}
 .panel{padding:18px 16px}
 input,select,textarea{font-size:16px!important;min-height:36px}
 .ts input{font-size:14px!important;min-height:32px;padding:6px 1px}.ts{font-size:10px}.tsw{max-height:420px}
 .b{min-height:44px;font-size:14px}
 .tb{display:grid;grid-template-columns:1fr 1fr;gap:8px}.tb .b{width:100%}
 .g{grid-template-columns:1fr 1fr;gap:12px}
 .kpi{position:static;box-shadow:none;grid-template-columns:1fr 1fr}
 .kpi b{font-size:17px}.kpi em{white-space:normal}.flow .fh{flex-direction:column;align-items:flex-start;gap:4px}
 .slip,.bill{padding:18px 14px;min-height:0;overflow-x:auto}
 .slip .id,.bill .id{font-size:12px}.slip table.id td:nth-child(3){padding-left:8px}
 .ot{font-size:11px;min-width:0}.ot th,.ot td{padding:5px 3px}
 .cal{gap:2px}
 .sig{grid-template-columns:1fr 1fr;gap:10px}
 .bkbar{flex-direction:column;align-items:flex-start;gap:8px}
 .sgrow{flex-wrap:wrap;gap:6px}
 .fin{padding:16px 14px!important}
 .tabs{height:calc(50px + env(safe-area-inset-bottom));padding-bottom:env(safe-area-inset-bottom);-webkit-overflow-scrolling:touch}
 .tab{padding:0 18px;font-size:13px}
 #summary{padding:8px}.sumwrap{padding:12px}
 .sumh{flex-direction:column;align-items:flex-start;gap:12px}
 .sumbtn{display:grid;grid-template-columns:1fr 1fr;gap:8px;width:100%}.sumbtn .b{width:100%}
 .dkpis{grid-template-columns:1fr 1fr;gap:10px}.dkpi{padding:14px}.dkpi b,.dkpi.hl b{font-size:18px}
 .dcard{padding:18px 16px}.dhero{padding:20px 16px}
 .dgrid,.dgrid3{gap:14px}
 .goal{justify-content:center}
 .sumscroll{-webkit-overflow-scrolling:touch}
 .dfoot{gap:10px}
 .dkpi em{white-space:normal;overflow:visible}.dkpi b{font-size:17px!important}.dhero h2{font-size:24px!important}
}
.nofp .setfolder{display:none}
@media(max-width:380px){.g{grid-template-columns:1fr}.dkpis{grid-template-columns:1fr}}

#dlgov{position:fixed;inset:0;z-index:100;background:rgba(30,34,38,.45);display:none;align-items:center;justify-content:center;padding:20px}
#dlgov.on{display:flex}
#dlgbox{background:var(--card);color:var(--ink);max-width:420px;width:100%;padding:22px 20px 16px;border-radius:14px;box-shadow:0 20px 50px rgba(0,0,0,.25)}
#dlgbox p{margin:0 0 14px;font-size:14px;line-height:1.5;white-space:pre-line}
#dlgbox input{font-size:16px;margin:0 0 14px;border:1px solid var(--line);padding:9px 10px;border-radius:8px;width:100%;box-sizing:border-box}
#dlgbox .bt{display:flex;gap:8px;justify-content:flex-end}#dlgbox .bt .b{min-width:92px;min-height:42px}
#dlgbox .bt .ok{background:var(--ink);color:var(--onink);border-color:var(--ink)}

.ib{display:flex;align-items:center;gap:8px}.ib .rp,.ib .pcw{flex:1;min-width:0}.ib .rp::before,.ib .pcw::after{content:none}.ib .rp input{padding-left:0}.ib .pcw input{padding-right:0}
.seg{display:inline-flex;border:1px solid var(--line);border-radius:6px;overflow:hidden;flex:none}
.seg button{border:0;background:var(--card);color:var(--mut);font:600 11px var(--font);padding:2px 9px;cursor:pointer;line-height:1.5}
.seg button.on{background:var(--ink);color:var(--onink)}
.pcw{position:relative;display:block}.pcw::after{content:'%';position:absolute;right:2px;top:50%;transform:translateY(-50%);color:var(--mut);font-size:12px;pointer-events:none}.pcw input{padding-right:18px}
.rp[hidden],.pcw[hidden]{display:none}
.calc{color:var(--acc);font-size:11px;min-height:14px;font-variant-numeric:tabular-nums}
@media(max-width:700px){.seg button{padding:5px 12px;font-size:13px}}

.goal2{display:flex;flex-direction:column;align-items:center;justify-content:space-evenly;gap:16px;flex:1}
.goal2 .ringw{width:176px;height:176px}.goal2 .rmid b{font-size:34px}.goal2 .rmid small{font-size:11.5px}
.gchip{display:inline-block;padding:5px 12px;border-radius:999px;font-size:12px;font-weight:600;background:var(--goodbg);color:var(--good)}.gchip.no{background:var(--warnbg);color:var(--warn2)}
.gm{width:100%}.gh{display:flex;justify-content:space-between;align-items:baseline;font-size:12px;color:var(--mut);margin-bottom:8px}.gh b{color:var(--ink);font-weight:500;font-size:13px}
.gdots{display:grid;grid-template-columns:repeat(12,1fr);gap:5px}.gd{height:9px;border-radius:5px;background:var(--line);display:block}.gd.ok{background:#4a7a5c}.gd.no{background:#d4a373}
.gst{display:grid;grid-template-columns:1fr 1fr;gap:14px 16px;width:100%;padding-top:16px;border-top:1px solid var(--line)}.gst small{display:block;color:var(--mut);font-size:12px}.gst b{font-weight:500;font-size:14.5px;font-variant-numeric:tabular-nums}.gst b.neg{color:var(--bad)}.gst b.pos{color:var(--good)}
@media(max-width:700px){.goal2 .ringw{width:150px;height:150px}.goal2 .rmid b{font-size:28px}.gst{gap:12px}}
.brand{position:relative}.langsw{position:absolute;top:0;right:0;display:inline-flex;border:1px solid var(--line);border-radius:7px;overflow:hidden;background:var(--card)}.langsw button{border:0;background:transparent;color:var(--mut);font:600 11px var(--font);padding:4px 10px;cursor:pointer;line-height:1.4}.langsw button.on{background:var(--ink);color:var(--onink)}@media(max-width:700px){.langsw button{padding:7px 13px;font-size:12px}}.sumh{align-items:flex-start;margin-bottom:18px}.sumh .pills{margin:0}.sumh .sumnote{margin-top:10px;max-width:520px;line-height:1.5}.sumbtn{flex-wrap:wrap;justify-content:flex-end}
.nofp .sumnote{display:none}.dhero .badge{justify-self:start}.dhero{padding:24px 30px}.dhero h2{font-size:30px}
.donutcenter{font-size:19px}
@media(max-width:700px){.sumh .sumnote{max-width:none}.dhero{padding:18px 16px}.dhero h2{font-size:24px}}
@media screen and (prefers-color-scheme:dark){:root:not([data-theme="light"]){--card:#171b1f;--bg:#0e1114;--ink:#e7eaec;--onink:#101316;--hov:#fff;--mut:#97a0a7;--line:#292f35;--acc:#8db1c7;--soft:#1f2429;--soft2:#1b1f24;--track:#262c32;--good:#7cc596;--bad:#e28f8f;--warn:#e3a273;--warn2:#e3b07f;--goodbg:#1d3025;--warnbg:#392b1d;--goodbg2:#16221b;--warnbg2:#231c14;--badbg2:#251818;--goodbd:#2c4837;--warnbd:#4a3a28;--badbd:#4d2f2f;--calon:#2d3a44;--cgross:#4d5a65;--cnet:#7b93a4;--ctax:#c3ccd3;--ccut:#9aa5ae;--cloan:#78848d;--ccc:#5f6b75;--coth:#46515a;--cot:#46515a;--sun:#a89878;--shadow:rgba(0,0,0,.5);--g1:#3d4f5b;--g2:#4b5b66;--grad:linear-gradient(135deg,var(--g1),var(--g2));--hero:linear-gradient(125deg,#36464f 0%,#415360 58%,#4b5a65 100%);color-scheme:dark}}
@media screen{:root[data-theme="dark"]{--card:#171b1f;--bg:#0e1114;--ink:#e7eaec;--onink:#101316;--hov:#fff;--mut:#97a0a7;--line:#292f35;--acc:#8db1c7;--soft:#1f2429;--soft2:#1b1f24;--track:#262c32;--good:#7cc596;--bad:#e28f8f;--warn:#e3a273;--warn2:#e3b07f;--goodbg:#1d3025;--warnbg:#392b1d;--goodbg2:#16221b;--warnbg2:#231c14;--badbg2:#251818;--goodbd:#2c4837;--warnbd:#4a3a28;--badbd:#4d2f2f;--calon:#2d3a44;--cgross:#4d5a65;--cnet:#7b93a4;--ctax:#c3ccd3;--ccut:#9aa5ae;--cloan:#78848d;--ccc:#5f6b75;--coth:#46515a;--cot:#46515a;--sun:#a89878;--shadow:rgba(0,0,0,.5);--g1:#3d4f5b;--g2:#4b5b66;--grad:linear-gradient(135deg,var(--g1),var(--g2));--hero:linear-gradient(125deg,#36464f 0%,#415360 58%,#4b5a65 100%);color-scheme:dark}}
.tools{position:absolute;top:0;right:0;display:flex;gap:6px;align-items:center}.langsw{position:static!important}.thm{border:1px solid var(--line);background:var(--card);color:var(--mut);border-radius:7px;width:28px;height:24px;cursor:pointer;font-size:13px;line-height:1;padding:0}.thm:hover{color:var(--ink);border-color:var(--ink)}
.dkpi .spk{flex:1;min-height:34px;height:auto}.dkpi{display:flex!important;flex-direction:column}.dkpi b{display:block}
input,select,textarea{color:var(--ink)}select option{background:var(--card);color:var(--ink)}
@media(max-width:700px){.thm{width:34px;height:30px}}
.c-cto{background:transparent!important;border:1px dashed var(--mut)!important}.ts td.tr{text-align:center;color:var(--acc);font-size:.9em;font-variant-numeric:tabular-nums}.sgrow #ccl.fixlbl{flex:1 1 auto;width:auto!important;min-width:0;border:0!important;background:transparent!important;box-shadow:none!important;padding:0!important;margin:0;font:inherit!important;color:var(--mut);pointer-events:none;text-overflow:ellipsis;cursor:default;opacity:1;-webkit-text-fill-color:currentColor}/* ===== Rev 2.0.0 — new layout, motion, theme ===== */
@keyframes drift{to{transform:translate3d(70px,46px,0) scale(1.18)}}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(207,238,233,.65)}70%{box-shadow:0 0 0 9px rgba(207,238,233,0)}100%{box-shadow:0 0 0 0 rgba(207,238,233,0)}}
@keyframes stepin{from{opacity:0;transform:translateY(6px)}}
@keyframes rise{from{opacity:0;transform:translateY(10px)}}
@keyframes pop{0%{transform:scale(1)}40%{transform:scale(1.08)}100%{transform:scale(1)}}
@keyframes growx{from{transform:scaleX(0)}}
@keyframes sweep{from{opacity:0;transform:rotate(-130deg) scale(.72)}}
@keyframes drawl{to{stroke-dashoffset:0}}
@keyframes pop2{from{opacity:0;transform:translateY(-6px) scale(.97)}}
/* slip look (screen + print) */
.kop{display:flex;align-items:center;gap:12px;padding:18px 22px;border:0;border-radius:16px;background:var(--grad);color:#fff}
.kop b{font-size:21px;font-weight:600;letter-spacing:-.3px;color:#fff}
.slip h2,.bill h2{font-size:23px;font-weight:600;letter-spacing:-.4px;margin:22px 0 12px}
.slip h2::after,.bill h2::after{content:'';display:block;width:42px;height:4px;margin-top:8px;border-radius:4px;background:var(--grad)}
.id td{border-bottom:1px dashed var(--line)}.id td:nth-child(even){font-weight:600}
.two h4{padding:8px 12px;border:0;border-radius:10px;background:var(--goodbg2);color:var(--good);font-size:11.5px;font-weight:600;letter-spacing:.07em;text-transform:uppercase}
.two>div:nth-child(2) h4{background:var(--badbg2);color:var(--bad)}
.row{padding:7px 4px;border-bottom-color:var(--line)}
.tot>div{padding:10px 12px;border-radius:10px;background:var(--soft)}
.net{margin-top:20px;padding:18px 24px;border:0;border-left:0;border-radius:18px;background:var(--grad);color:#fff}
.net span:first-child{color:rgba(255,255,255,.88);font-weight:600}.net span:last-child{color:#fff;font-weight:600;font-size:30px;letter-spacing:-.5px}
.ot th{border-bottom-color:var(--acc);color:var(--acc);font-weight:600}
.sig div{border-bottom:1px dashed var(--line)}
.c-on{background:var(--calon);border-color:var(--calon)}.c-ot{background:var(--cot);border-color:var(--cot)}.c-off{background:var(--g1);border-color:var(--g1)}.d{border-radius:5px}.d.c-off,.d.c-off small{color:#fff}
.bill .sec,.calh{border-bottom:0;color:var(--acc);font-size:11.5px;letter-spacing:.07em;text-transform:uppercase}
.slip .note{color:var(--mut);opacity:.7}
.sgrow.res{border-left:0;border-radius:18px;background:var(--grad);color:#fff}.sgrow.res>span:first-child{color:rgba(255,255,255,.88)}.sgrow.res b{color:#fff;font-weight:600;font-size:30px;letter-spacing:-.5px}
@media print{
 body{padding:0!important;background:#fff!important}
 .work,.app{display:block!important;padding:0!important;margin:0!important;max-width:none!important}
 .preview{display:contents!important}
 .slip,.bill{border-radius:0;box-shadow:none}
 .kop{padding:12px 18px}.kop b{font-size:19px}
 .slip h2::after,.bill h2::after{margin-top:5px;height:3px}
 .two h4{padding:6px 10px}.tot>div{padding:7px 10px}.net{padding:12px 22px;border-radius:14px}
 .row{padding:5px 4px}
}
@media screen{

body{padding-bottom:0;background-color:var(--bg);background-image:radial-gradient(1100px 620px at 8% -12%,color-mix(in srgb,var(--g1) 13%,transparent),transparent 62%),radial-gradient(900px 560px at 104% 2%,color-mix(in srgb,var(--sun) 11%,transparent),transparent 62%),radial-gradient(1000px 700px at 55% 112%,color-mix(in srgb,var(--g2) 10%,transparent),transparent 62%);background-repeat:no-repeat;background-attachment:fixed;letter-spacing:-.005em}
button{font-family:var(--font)}
button:active:not(:disabled){transform:scale(.97)}
/* top bar */
.top{position:sticky;top:0;z-index:50;background:color-mix(in srgb,var(--bg) 94%,transparent);border-bottom:1px solid color-mix(in srgb,var(--line) 60%,transparent)}
.top-in{display:flex;align-items:center;gap:18px;max-width:1560px;margin:0 auto;padding:10px 28px}
.logo{display:flex;align-items:center;gap:11px;flex:none;color:var(--ink);text-decoration:none}
.mark{display:grid;place-items:center;width:38px;height:38px;border-radius:12px;background:var(--grad);color:#fff;font-size:12px;font-weight:600;box-shadow:0 8px 18px -8px var(--g1);transition:transform .4s cubic-bezier(.3,1.6,.5,1)}
.logo:hover .mark{transform:rotate(-8deg) scale(1.08)}
.lt b{display:block;font-size:15px;font-weight:600;letter-spacing:-.25px;line-height:1.15}.lt i{display:block;font-style:normal;font-size:11px;color:var(--mut)}
.tabs{position:static;flex:1;min-width:0;height:auto;display:flex;align-items:center;gap:6px;overflow:hidden;padding:4px;margin:0;border:0;border-radius:0;background:none;box-shadow:none;-webkit-backdrop-filter:none;backdrop-filter:none;scrollbar-width:none}
.tabs::-webkit-scrollbar{display:none}
.tabscroll{flex:1;min-width:0;display:flex;align-items:center;gap:6px;overflow-x:auto;scrollbar-width:none;padding:4px 2px;-webkit-mask-image:linear-gradient(90deg,transparent 0,#000 var(--fl,0px),#000 calc(100% - var(--fr,0px)),transparent 100%);mask-image:linear-gradient(90deg,transparent 0,#000 var(--fl,0px),#000 calc(100% - var(--fr,0px)),transparent 100%);cursor:grab}
.tabscroll::-webkit-scrollbar{display:none}.tabscroll.drag{cursor:grabbing;scroll-behavior:auto;user-select:none}
.tabsum,.tab.add{flex:none}
.tab{flex:none;height:36px;padding:0 15px;border:0;border-radius:999px;background:transparent;color:var(--mut);font:600 12.5px var(--font);box-shadow:none;transition:background .2s,color .2s,transform .2s}
.tab:hover{background:var(--soft);color:var(--ink)}
.tab.on{background:var(--ink);color:var(--onink);box-shadow:0 8px 18px -10px var(--ink)}
.tab.tabsum{color:var(--acc);background:var(--soft)}.tab.tabsum.on{background:var(--grad);color:#fff;box-shadow:0 8px 18px -8px var(--g1)}
.tab.add{color:var(--acc);box-shadow:inset 0 0 0 1.5px color-mix(in srgb,var(--acc) 40%,transparent);background:transparent}.tab.add:hover{background:var(--soft)}
.tx{opacity:.75;padding:0 2px}.tx:hover{opacity:1;color:inherit}
.top-r{display:flex;align-items:center;gap:8px;flex:none}
#savemsg{position:fixed;top:70px;right:28px;z-index:80;max-width:min(380px,calc(100vw - 24px));min-height:0;margin:0;padding:11px 16px;border-radius:14px;background:var(--card);box-shadow:0 18px 40px -16px rgba(0,0,0,.35),0 0 0 1px var(--line);font-size:12.5px;line-height:1.4;color:var(--ink);opacity:0;transform:translateY(-8px);pointer-events:none;transition:opacity .25s,transform .25s}#savemsg.toast{opacity:1;transform:none}#savemsg:empty{display:none}
.mini{display:none;align-items:center;gap:8px;padding:6px 12px;border-radius:999px;background:var(--soft);font-size:12px;color:var(--mut);white-space:nowrap;animation:pop2 .3s}.mini.show{display:inline-flex}.mini b{color:var(--ink);font-weight:600;font-variant-numeric:tabular-nums}
.mini u{width:7px;height:7px;border-radius:50%;background:var(--g1);text-decoration:none}
.top .b{border-radius:12px;font-weight:600;padding:9px 14px;background:var(--soft);border:0;min-height:0}
.top .b:hover{background:var(--track)}
.top .sav{position:relative;background:var(--grad);color:#fff}.top .sav:hover{background:var(--grad);filter:brightness(1.08)}.top .sav.pop{animation:pop .5s}
.top .sav.dirty::after{content:'';position:absolute;top:-3px;right:-3px;width:10px;height:10px;border-radius:50%;background:var(--sun);border:2px solid var(--bg)}
.langsw{position:static;display:inline-flex;border:0;border-radius:11px;background:var(--track);padding:3px;overflow:visible}
.langsw button{border-radius:8px;padding:5px 10px}.langsw button.on{background:var(--card);color:var(--ink);box-shadow:0 1px 3px var(--shadow)}
.thm{display:inline-grid;place-items:center;border:0;border-radius:11px;background:var(--track);width:34px;height:32px;color:var(--mut)}.thm:hover{color:var(--ink)}
.menu{position:relative}.mbtn{width:36px;padding:9px 0!important;font-size:16px;line-height:1;letter-spacing:1px}
.mpop{display:none;position:absolute;right:0;top:calc(100% + 10px);min-width:250px;padding:8px;border-radius:18px;background:var(--card);box-shadow:0 24px 50px -16px rgba(5,40,32,.4),0 0 0 1px var(--line)}
.menu.open .mpop{display:block;animation:pop2 .18s}
.mi{display:flex;align-items:center;gap:11px;width:100%;padding:11px 12px;border:0;border-radius:12px;background:none;color:var(--ink);font:600 13px var(--font);text-align:left;cursor:pointer}
.mi:hover{background:var(--soft)}.mi svg{width:17px;height:17px;flex:none;stroke:var(--acc);fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}.mi.dng{color:var(--bad)}.mi.dng svg{stroke:var(--bad)}
.mpop .note{margin:6px 8px 4px;font-size:11px;color:var(--mut);line-height:1.5}.mpop .note a{color:var(--acc)}
/* app + hero */
.app{display:block;max-width:1560px;margin:0 auto;padding:0;gap:0}
.bkbar{margin:16px 28px 0;border-radius:18px;border:0;border-left:0;box-shadow:inset 4px 0 0 var(--warn),0 1px 2px var(--shadow)}
.hero{position:relative;isolation:isolate;overflow:hidden;margin:22px 28px 0;padding:34px 36px 26px;border-radius:34px;color:#fff;background:var(--hero);box-shadow:0 34px 60px -38px var(--g2)}
.aurora{position:absolute;inset:0;z-index:-1;pointer-events:none}
.aurora i{position:absolute;border-radius:50%;will-change:transform;animation:drift 17s ease-in-out infinite alternate}.aurora.still i{animation-play-state:paused}
.aurora i:nth-child(1){width:520px;height:520px;left:-150px;top:-210px;background:radial-gradient(closest-side,rgba(159,211,212,.5),rgba(159,211,212,0))}
.aurora i:nth-child(2){width:440px;height:440px;right:8%;top:-200px;background:radial-gradient(closest-side,rgba(240,207,152,.4),rgba(240,207,152,0));animation-duration:22s;animation-delay:-7s}
.aurora i:nth-child(3){width:560px;height:560px;right:-190px;bottom:-270px;background:radial-gradient(closest-side,rgba(154,158,224,.55),rgba(154,158,224,0));animation-duration:27s;animation-delay:-3s}
.hero{--acc:#fff;--good:#bfe8d2;--ccut:#b9c3f2;--ccc:#d9c9f3;--coth:#dbe6ea;--ctax:#f4b79d;--cloan:#f1d79f;--track:rgba(255,255,255,.2)}
.hero-in{display:grid;grid-template-columns:minmax(0,1.05fr) minmax(0,1fr);gap:34px;align-items:center}
.hello{display:flex;align-items:center;flex-wrap:wrap;gap:10px;margin:0 0 20px;font-size:14px;font-weight:600}
.hello .live{width:8px;height:8px;border-radius:50%;background:#cfeee9;animation:pulse 2.2s infinite}
.chipw{padding:4px 12px;border-radius:999px;background:rgba(255,255,255,.18);font-size:12px;font-weight:600}.chipw:empty{display:none}
.hl-lab{margin:0 0 6px;font-size:12px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;opacity:.85}
.hl-row{display:flex;align-items:center;gap:28px;flex-wrap:wrap}
.hl-num{display:block;font-size:clamp(40px,5.2vw,68px);font-weight:600;letter-spacing:-.045em;line-height:1.04;font-variant-numeric:tabular-nums;white-space:nowrap}
.hl-sub{margin:10px 0 0;font-size:12.5px;line-height:1.45;opacity:.88;font-style:normal}
.hring{position:relative;width:122px;height:122px;flex:none}.hring svg{width:100%;height:100%;transform:rotate(-90deg)}
.hring circle{fill:none;stroke-width:9}.hring .tr{stroke:rgba(255,255,255,.22)}.hring .br{stroke:#fff;stroke-linecap:round;transition:stroke-dashoffset .4s cubic-bezier(.2,.8,.2,1)}
.hring .mid{position:absolute;inset:0;display:grid;place-content:center;text-align:center}.hring .mid b{display:block;font-size:25px;font-weight:600;letter-spacing:-.03em}.hring .mid small{font-size:10.5px;opacity:.85;line-height:1.2;max-width:70px}
.tiles{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.tile{padding:16px 16px 14px;border-radius:22px;background:rgba(255,255,255,.14);border:1px solid rgba(255,255,255,.26);transition:transform .3s cubic-bezier(.3,1.4,.5,1),background .3s;min-width:0}
.tile:hover{transform:translateY(-5px) rotate(-.4deg);background:rgba(255,255,255,.22)}
.tile small{display:flex;align-items:center;gap:8px;font-size:12px;font-weight:600;opacity:.92}.tile small::before{content:'';flex:none;width:8px;height:8px;border-radius:50%;background:var(--d,#fff)}
.tile{display:flex;flex-direction:column}.tile b{display:block;margin-top:auto;padding-top:12px;font-size:21px;font-weight:600;letter-spacing:-.025em;white-space:nowrap;font-variant-numeric:tabular-nums}
.tile em{display:block;margin-top:7px;font-style:normal;font-size:11px;line-height:1.35;opacity:.78}
.hero .flow{margin-top:26px;padding:16px 18px 14px;border:1px solid rgba(255,255,255,.22);border-radius:22px;background:rgba(255,255,255,.12);box-shadow:none}
.hero .fh b{font-size:13px;font-weight:600;letter-spacing:.01em}.hero .fh small{color:rgba(255,255,255,.85)}
.hero .fbar{display:flex;gap:3px;height:18px;border-radius:999px;background:rgba(255,255,255,.14);overflow:hidden}
.hero .fbar i{border-radius:6px;transition:width .3s cubic-bezier(.2,.8,.2,1);min-width:3px}
.hero .fleg{color:rgba(255,255,255,.85)}.hero .fleg b{color:#fff}
.hero .fleg span{animation:rise .26s both}.hero .fleg u{border-radius:50%}
.hint{margin:16px 28px 0;padding:18px 22px;border:0;border-radius:24px;background:var(--card);box-shadow:0 1px 2px var(--shadow),0 18px 36px -26px var(--shadow);display:grid;grid-template-columns:auto 1fr;gap:6px 22px;align-items:center}
.hint>b{font-size:15px;font-weight:600;margin:0}.hint ol{display:flex;gap:12px;margin:0;padding:0;list-style:none;counter-reset:s;grid-column:1/-1}
.hint li{flex:1;display:flex;gap:12px;align-items:flex-start;counter-increment:s;padding:12px 14px;border-radius:16px;background:var(--soft);color:var(--ink);font-size:12.5px;line-height:1.45}
.hint li::before{content:counter(s);flex:none;display:grid;place-items:center;width:26px;height:26px;border-radius:50%;background:var(--grad);color:#fff;font-weight:600;font-size:12px}
/* work area */
.work{padding:22px 28px 96px}
.main{display:grid;grid-template-columns:minmax(0,.94fr) minmax(0,1.06fr);gap:26px;align-items:start}
.studio{min-width:0}
.stepnav{position:relative;display:flex;gap:4px;overflow-x:auto;padding:6px;border-radius:22px;background:var(--card);box-shadow:0 1px 2px var(--shadow),0 18px 36px -28px var(--shadow);scrollbar-width:none}
.stepnav::-webkit-scrollbar{display:none}
.snind{position:absolute;top:6px;bottom:6px;left:0;width:0;border-radius:16px;background:var(--grad);box-shadow:0 10px 20px -10px var(--g1);transition:left .2s cubic-bezier(.3,.9,.3,1),width .2s cubic-bezier(.3,.9,.3,1);z-index:0}
.sn{position:relative;z-index:1;flex:1 0 auto;display:flex;align-items:center;justify-content:center;gap:6px;padding:10px 9px;border:0;border-radius:16px;background:none;color:var(--mut);font:600 12.5px var(--font);white-space:nowrap;cursor:pointer;transition:color .25s}
.sn .n{display:grid;place-items:center;width:20px;height:20px;border-radius:50%;background:var(--track);font-size:11px;font-weight:600;transition:background .25s,color .25s}
.sn:hover{color:var(--ink)}.sn.on{color:#fff}.sn.on .n{background:rgba(255,255,255,.26);color:#fff}.sn.done .n{background:var(--goodbg);color:var(--good)}
.stepbox{margin-top:14px}
.step{display:none;padding:26px 26px 22px;border-radius:30px;background:var(--card);box-shadow:0 1px 2px var(--shadow),0 22px 44px -30px var(--shadow)}
.step.on{display:block;animation:stepin .2s cubic-bezier(.2,.8,.2,1)}
.panel,.fin{position:static;max-height:none;overflow:visible;padding:0!important;border:0;border-radius:0;background:none;box-shadow:none}
.sh2{display:flex;align-items:center;gap:14px;margin-bottom:20px}
.sh2 .ic{flex:none;display:grid;place-items:center;width:46px;height:46px;border-radius:15px;background:var(--grad);box-shadow:0 10px 20px -10px var(--g1)}
.sh2 .ic svg{width:22px;height:22px;stroke:#fff;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.sh2 h2{margin:0;font-size:21px;font-weight:600;letter-spacing:-.4px}.sh2 p{margin:3px 0 0;color:var(--mut);font-size:12.5px;line-height:1.4}
.gt{display:flex;align-items:center;gap:12px;margin:26px 0 12px;font-size:11.5px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--acc)}.gt::after{content:'';flex:1;height:1px;background:var(--line)}
.step>.gt:first-of-type,.sh2+.gt{margin-top:4px}
.sfoot{display:flex;justify-content:space-between;gap:10px;margin-top:26px;padding-top:18px;border-top:1px dashed var(--line)}
.sfoot .b{padding:11px 18px;border-radius:14px;font-weight:600}.sfoot .nx{margin-left:auto;background:var(--grad);color:#fff;border:0}.sfoot .nx:hover{filter:brightness(1.08);background:var(--grad)}
.b{border-radius:12px;font-weight:600;padding:11px 8px;background:var(--soft);border:1px solid transparent;transition:background .2s,border-color .2s,transform .15s,filter .2s}
.b:hover{border-color:var(--acc);background:var(--card)}
.b.add{background:transparent;color:var(--acc);box-shadow:inset 0 0 0 1.5px color-mix(in srgb,var(--acc) 35%,transparent);border:0}.b.add:hover{background:var(--soft)}
.step label{font-weight:600}
.step input:not([type=checkbox]):not([type=hidden]),.step select{background:var(--soft);border:1.5px solid transparent;border-radius:12px;padding:10px 13px;transition:border-color .15s,box-shadow .15s,background .15s}
.step input:focus,.step select:focus{background:var(--card);border-color:var(--acc);box-shadow:0 0 0 4px color-mix(in srgb,var(--acc) 20%,transparent)}
.step input::placeholder{color:var(--mut);opacity:.55}
.rp::before{left:13px}.rp input{padding-left:38px!important}
.step .ib .rp input{padding-left:13px!important}.step .ib .pcw input{padding-right:26px}.pcw::after{right:13px}
.step .ts input:not([type=checkbox]):not([type=hidden]){background:transparent;border:0;border-radius:0;padding:4px 2px;box-shadow:none}.step .ts input:not([type=checkbox]):focus{background:var(--soft);box-shadow:none}
.step input[readonly]{background:transparent;padding-left:0;color:var(--acc);font-weight:600}
.seg,.langsw{border:0;border-radius:12px;background:var(--track);padding:3px}.seg button{border-radius:9px;background:transparent;padding:4px 11px;transition:background .2s,color .2s}.seg button.on{background:var(--card);color:var(--ink);box-shadow:0 1px 3px var(--shadow)}
.tsw{border-radius:16px;max-height:420px}.ts th{font-weight:600}
.sgrow,.er{border-bottom-color:var(--line)}.sgrow b{font-weight:600}
.sgrow.res{margin-top:14px;padding:18px 22px}
.proj{border:0;gap:8px}.proj div{border:0!important;border-radius:14px;background:var(--soft)}.proj div:first-child{background:var(--calon)}
.tbar,.tbar.big{height:10px;border-radius:999px;overflow:hidden;background:var(--track)}.tbar i{background:var(--grad);border-radius:999px}
.ctot{border-top-color:var(--acc)}
.cname{font-weight:600}.pr{grid-template-columns:1.1fr 1fr 22px}.pr .rp::before{left:10px}.pr .rp input{padding-left:30px!important;padding-right:10px}
/* preview */
.preview{position:sticky;top:84px;min-width:0}.pvscroll{max-height:calc(100vh - 150px);overflow:auto;border-radius:30px;scrollbar-width:thin;padding-bottom:6px}
.pvhead{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:0 4px 12px}
.pvhead b{font-size:15px;font-weight:600;letter-spacing:-.2px}
.pvhead span{display:inline-flex;align-items:center;gap:8px;font-size:12px;color:var(--mut)}.pvhead span::before{content:'';width:8px;height:8px;border-radius:50%;background:var(--g1);animation:pulse 2.2s infinite}
.slip{min-height:0;border:0;border-radius:30px;box-shadow:0 1px 2px var(--shadow),0 26px 50px -32px var(--shadow)}
.bill{border:0;border-radius:30px}
.hero,.step,.slip,.hint,.tile{animation-fill-mode:both}
.hero{animation:rise .26s cubic-bezier(.2,.8,.2,1) both}.hint{animation:rise .26s .03s both}.stepnav{animation:rise .26s .04s both}.preview{animation:rise .26s .06s both}
/* dashboard */
#summary{max-width:1560px;margin:0 auto;padding:22px 28px 96px}
.sumwrap{padding:0;border:0;border-radius:0;background:none;box-shadow:none}
.sumh{padding:12px 14px;margin-bottom:18px;border-radius:22px;background:var(--card);box-shadow:0 1px 2px var(--shadow);align-items:center}
.pill{border-radius:999px;border:0;background:var(--track);padding:8px 16px;font-weight:600;transition:background .2s,transform .2s}.pill:hover{transform:translateY(-2px)}.pill.on{background:var(--grad);color:#fff}
.sumbtn .b{background:var(--soft);border:0;font-weight:600;border-radius:12px}.sumbtn .b:hover{background:var(--track)}
.dash{margin-top:0}
.dash>*{animation:rise .26s cubic-bezier(.2,.8,.2,1) both}
.dash>*:nth-child(2){animation-delay:.03s}.dash>*:nth-child(3){animation-delay:.06s}.dash>*:nth-child(4){animation-delay:.08s}.dash>*:nth-child(5){animation-delay:.11s}.dash>*:nth-child(6){animation-delay:.14s}
.dhero{position:relative;isolation:isolate;overflow:hidden;border:0;border-radius:34px;padding:34px 38px;background:var(--hero);color:#fff;box-shadow:0 34px 60px -38px var(--g2)}
.dhero::before,.dhero::after{content:'';position:absolute;z-index:-1;border-radius:50%;will-change:transform;animation:drift 18s ease-in-out infinite alternate}
.dhero::before{width:500px;height:500px;left:-170px;top:-250px;background:radial-gradient(closest-side,rgba(159,211,212,.45),rgba(159,211,212,0))}.dhero::after{width:540px;height:540px;right:-190px;bottom:-290px;background:radial-gradient(closest-side,rgba(240,207,152,.35),rgba(240,207,152,0));animation-duration:24s}
.dhero h2{color:#fff;font-weight:600;font-size:38px;letter-spacing:-.04em}.dhero p{color:rgba(255,255,255,.88)}
.dhero .badge{background:rgba(255,255,255,.18);border:1px solid rgba(255,255,255,.3);color:#fff}.dhero .badge i{background:#fff;animation:pulse 2.2s infinite}
.dcard,.dkpi,.dfoot>div{border:0;border-radius:26px;box-shadow:0 1px 2px var(--shadow),0 20px 40px -30px var(--shadow)}
.dkpi{border-radius:24px;transition:transform .3s cubic-bezier(.3,1.4,.5,1),box-shadow .3s}.dkpi:hover{transform:translateY(-6px);box-shadow:0 1px 2px var(--shadow),0 28px 44px -24px var(--shadow)}
.dkpi.hl{border:0;background:var(--card);box-shadow:0 0 0 2px var(--acc),0 20px 40px -30px var(--shadow)}
.dkpi b{font-weight:600;letter-spacing:-.04em}.dcard h3{font-weight:600;letter-spacing:-.3px}.dfoot b{font-weight:600;letter-spacing:-.03em}
.dkpis .dkpi{animation:rise .26s cubic-bezier(.2,.8,.2,1) both}
.dkpis .dkpi:nth-child(2){animation-delay:.02s}.dkpis .dkpi:nth-child(3){animation-delay:.05s}.dkpis .dkpi:nth-child(4){animation-delay:.07s}.dkpis .dkpi:nth-child(5){animation-delay:.10s}.dkpis .dkpi:nth-child(6){animation-delay:.12s}
.dkpis .dkpi:nth-child(1) .kic{background:color-mix(in srgb,var(--cnet) 24%,transparent);color:var(--cnet)}
.dkpis .dkpi:nth-child(2) .kic{background:color-mix(in srgb,var(--acc) 22%,transparent);color:var(--acc)}
.dkpis .dkpi:nth-child(3) .kic{background:color-mix(in srgb,var(--good) 22%,transparent);color:var(--good)}
.dkpis .dkpi:nth-child(4) .kic{background:color-mix(in srgb,var(--ctax) 24%,transparent);color:var(--ctax)}
.dkpis .dkpi:nth-child(5) .kic{background:color-mix(in srgb,var(--ccut) 24%,transparent);color:var(--ccut)}
.dkpis .dkpi:nth-child(6) .kic{background:color-mix(in srgb,var(--cloan) 30%,transparent);color:var(--warn2)}
.dkpi .kic{width:30px;height:30px;font-weight:600}
.dprogress i,.dbar .track i,.gd{transform-origin:left center;animation:growx .4s cubic-bezier(.2,.8,.2,1) both}
.dprogress i,.dbar .track i{background:var(--grad)}.dprogress,.dbar .track{background:var(--track)}
.dbar:nth-child(2) .track i{animation-delay:.02s}.dbar:nth-child(3) .track i{animation-delay:.04s}.dbar:nth-child(4) .track i{animation-delay:.06s}.dbar:nth-child(5) .track i{animation-delay:.08s}.dbar:nth-child(6) .track i{animation-delay:.10s}.dbar:nth-child(n+7) .track i{animation-delay:.13s}
.gd.ok{background:var(--good)}.gd.no{background:var(--warn)}.gd{background:var(--track)}
.gd:nth-child(2){animation-delay:.02s}.gd:nth-child(3){animation-delay:.03s}.gd:nth-child(4){animation-delay:.05s}.gd:nth-child(5){animation-delay:.07s}.gd:nth-child(6){animation-delay:.09s}.gd:nth-child(n+7){animation-delay:.10s}
.donut,.ringw svg{animation:sweep .5s cubic-bezier(.2,.8,.2,1) both}
.dchart [data-draw]{stroke-dasharray:1;stroke-dashoffset:1;animation:drawl .6s cubic-bezier(.3,.7,.2,1) forwards}
.spk svg [data-draw]{stroke-dasharray:1;stroke-dashoffset:1;animation:drawl .5s cubic-bezier(.3,.7,.2,1) .05s forwards}
.dins li{animation:rise .26s both}.dins li:nth-child(2){animation-delay:.03s}.dins li:nth-child(3){animation-delay:.07s}.dins li:nth-child(4){animation-delay:.10s}
.dins li{border-radius:16px}
.sumtab th{border-bottom-color:var(--acc);font-weight:600}.sumtab tfoot td{background:var(--soft)}.sumtab tbody tr:hover{background:var(--soft2)}.sumtab .sl{color:var(--acc);font-weight:600}
.yh{font-weight:600}
.sumnote{color:var(--mut)}
#dlgbox{border-radius:24px}#dlgbox .bt .ok{background:var(--grad);border:0;color:#fff}
/* responsive */
@media(max-width:1180px){.hero-in{grid-template-columns:1fr}.main{grid-template-columns:1fr}.preview{position:static}.pvscroll{max-height:none;overflow:visible}.lt i{display:none}}
@media(max-width:900px){
 body{padding-bottom:calc(86px + env(safe-area-inset-bottom))}
 .top{-webkit-backdrop-filter:none;backdrop-filter:none;background:var(--bg)}
 .top-in{padding:9px 14px;gap:10px}.lt{display:none}.top-r{margin-left:auto}#savemsg{top:62px;right:12px}
 .tabs{position:fixed;left:8px;right:8px;bottom:max(8px,env(safe-area-inset-bottom));height:56px;padding:6px;overflow:hidden;gap:4px;z-index:60;border:1px solid var(--line);border-radius:22px;background:color-mix(in srgb,var(--card) 96%,transparent);box-shadow:0 16px 36px -10px rgba(5,40,32,.4)}
 .tab{height:42px;font-size:13px}.tab.add{font-size:0;width:44px;padding:0;display:grid;place-items:center}.tab.add::before{content:'+';font-size:22px;line-height:1}.tabsum{padding:0 12px}
 .hero{margin:14px 12px 0;padding:24px 20px 20px;border-radius:28px}.hint{margin:12px 12px 0;grid-template-columns:1fr}.hint ol{flex-direction:column}
 .bkbar{margin:12px 12px 0}.work{padding:14px 12px 24px}.main{gap:16px}
 .step{padding:20px 16px 18px;border-radius:26px}.slip,.bill{border-radius:24px}
 .tiles{grid-template-columns:1fr}.tile{display:grid;grid-template-columns:1fr auto;align-items:center;gap:2px 12px;padding:13px 16px}.tile small{grid-column:1}.tile b{grid-column:2;grid-row:1/3;margin:0;font-size:19px;text-align:right}.tile em{grid-column:1;margin:0}
 .hero .fleg{font-size:11.5px}.tile em{display:none}
 .hl-row{gap:16px}.hring{width:96px;height:96px}.hring .mid b{font-size:20px}.hring .mid small{font-size:9.5px}
 .sgrow.res b,.net span:last-child{font-size:24px}
 .mbtn,.thm{height:36px}.langsw button{padding:7px 12px}
 .sn{padding:10px 12px}
 #summary{padding:12px 12px 24px}.sumh{padding:10px}.dhero{padding:22px 18px;border-radius:26px}.dhero h2{font-size:27px}
 .dkpi:hover{transform:none}
}
/* dashboard bento */
.dhero{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,1fr);gap:28px;align-items:center}
.dhero .badge{margin-bottom:16px}
.dside{padding:20px 24px;border-radius:26px;background:rgba(255,255,255,.13);border:1px solid rgba(255,255,255,.24)}
.dside small{display:block;font-size:12px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;opacity:.88}
.dside .dnum{display:block;margin:8px 0 14px;font-size:clamp(34px,4.2vw,54px);font-weight:600;letter-spacing:-.045em;line-height:1.05;font-variant-numeric:tabular-nums;white-space:nowrap}
.dchips{display:flex;flex-wrap:wrap;gap:8px}.dchips span{display:inline-flex;align-items:center;gap:8px;padding:6px 12px;border-radius:999px;background:rgba(255,255,255,.16);font-size:12px}.dchips u{width:7px;height:7px;border-radius:50%;background:#fff;text-decoration:none}.dchips b{font-weight:600}
.dbars{display:block}
.dcols{display:grid;grid-template-columns:repeat(12,minmax(0,1fr));gap:8px;height:258px;align-items:end}
.dcol{display:flex;flex-direction:column;align-items:center;justify-content:flex-end;height:100%;cursor:pointer;min-width:0}
.dcol i{display:block;width:100%;max-width:36px;border-radius:12px 12px 6px 6px;background:var(--grad);transform-origin:bottom;animation:growy .4s cubic-bezier(.2,.8,.2,1) var(--d,0s) both;transition:filter .2s,transform .3s cubic-bezier(.3,1.4,.5,1)}
.dcol:hover i{filter:brightness(1.12);transform:translateY(-6px)}
.dcol .cv{margin-bottom:6px;font-size:10.5px;font-weight:600;color:var(--mut);font-variant-numeric:tabular-nums;white-space:nowrap;animation:rise .26s var(--d,0s) both}
.dcol .cm{margin-top:9px;font-size:11px;font-weight:600;color:var(--mut)}
.dcol.best i{background:linear-gradient(180deg,var(--sun),color-mix(in srgb,var(--sun) 55%,var(--g1)))}.dcol.best .cv{color:var(--warn2)}
.dcol.neg i{background:var(--bad)}
.dcol.off{cursor:default}.dcol.off i{background:var(--track);animation:none}.dcol.off:hover i{transform:none;filter:none}
@keyframes growy{from{transform:scaleY(0)}}
.donut path{transition:opacity .25s,stroke-width .25s}.donut.hov path{opacity:.28}.donut.hov path.on{opacity:1;stroke-width:27}
.dlistrow{transition:background .2s,padding .2s;border-radius:10px;cursor:default}.dlistrow:hover{background:var(--soft);padding-left:10px;padding-right:10px}
@media(min-width:1181px){
 .dash{display:grid;grid-template-columns:repeat(12,minmax(0,1fr));gap:20px}
 .dash>*{grid-column:1/-1}
 .dgrid,.dgrid3{display:contents}
 .dhero{order:1}.dkpis{order:2}
 .dgrid3>.dcard:nth-child(1){order:3;grid-column:span 7}.dgrid3>.dcard:nth-child(2){order:3;grid-column:span 5}
 .dgrid>.dcard:nth-child(1){order:4;grid-column:span 7}.dgrid>.dcard:nth-child(2){order:4;grid-column:span 5}
 .dgrid3>.dcard:nth-child(3){order:5;grid-column:1/-1}.dgrid3 .dins{grid-template-columns:repeat(4,minmax(0,1fr));align-content:start}
 .dfoot{order:6}
 .goal2{display:grid;grid-template-columns:auto minmax(0,1fr);grid-template-areas:"ring chip" "ring gm" "gst gst";gap:14px 28px;align-items:center;justify-items:stretch}
 .goal2 .ringw{grid-area:ring;width:170px;height:170px}.goal2 .gchip{grid-area:chip;justify-self:start;align-self:end}.goal2 .gm{grid-area:gm;align-self:start}.goal2 .gst{grid-area:gst;grid-template-columns:repeat(3,1fr)}
}
.dash .dcard{animation:rise .26s cubic-bezier(.2,.8,.2,1) .2s both}.dash .dfoot>div{animation:rise .26s .10s both}
@media(max-width:1180px){.dhero{grid-template-columns:1fr}.dcols{height:230px;gap:5px}.dcol .cv{font-size:9px}}
@media(max-width:700px){.dcols{gap:3px}.dcol .cv{display:none}.dside .dnum{font-size:34px}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;animation-delay:0s!important;transition-duration:.01ms!important}}
}
@media print{.pvscroll{display:contents!important}.top,.hero,.hint,.studio,.pvhead,.bkbar,#summary{display:none!important}}
@media screen{
.tabscroll{overscroll-behavior-x:contain}
.tarr{flex:none;width:30px;height:30px;border:0;border-radius:50%;display:grid;place-items:center;background:var(--soft);color:var(--acc);cursor:pointer;visibility:hidden;opacity:0;transition:opacity .2s,background .2s}
.tarr:hover{background:var(--track)}
.tabs.canL .tarr.l,.tabs.canR .tarr.r{visibility:visible;opacity:1}
@media(max-width:1180px),(hover:none){.tarr{display:none}}
}
@media screen and (max-width:760px){.mini,.mini.show{display:none!important}}
@media screen and (max-width:374px){
 .top-in{padding:8px 10px;gap:6px}.top-r{gap:5px}.logo .mark{width:34px;height:34px}
 .langsw button{padding:7px 8px;font-size:12px}.thm,.mbtn{width:32px;padding:0}.top .sav{padding:0 10px;font-size:12.5px}
 .tabs{left:6px;right:6px}.tab.tabsum{padding:0 10px}
}
@media screen and (max-width:900px){.tabs{background:var(--card)!important}}
/* speed: no main-thread (paint) animations */
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.35}}
@media screen and (hover:none),screen and (max-width:1180px){.aurora i,.dhero::before,.dhero::after{animation:none!important;will-change:auto!important}}
/* ===== phone fit ===== */
@media screen and (max-width:560px){
 .step input:not([type=checkbox]):not([type=hidden]),.step select{font-size:16px;padding:9px 11px;min-width:0}
 .step label{font-size:11.5px}
 .sh2 h2{font-size:19px}.sh2 p{font-size:12px}.sh2 .ic{width:40px;height:40px;border-radius:13px}.sh2{gap:12px;margin-bottom:16px}
 .hl-num{font-size:clamp(30px,10.4vw,44px)}
 .hero .hl-lab{font-size:11px}
 .tile b{font-size:17px}
 .step{padding:18px 14px 16px}
 /* timesheet fits without sideways scroll */
 .tsw{overflow-x:auto}
 .ts{table-layout:fixed;width:640px;font-size:10px}
 .ts th{padding:5px 1px;font-size:9px;line-height:1.15;word-break:break-word}
 .ts td{padding:2px 1px}
 .ts td:first-child,.ts th:first-child{width:26px;padding-left:2px}
 .ts input:not([type=checkbox]){width:100%;min-width:0;padding:6px 0!important;font-size:14px!important;text-align:center;border-radius:8px!important}
 /* payslip + expenses card */
 .slip,.bill{padding:16px 14px;overflow-x:hidden}
 .slip .kop,.bill .kop{padding:14px 16px;border-radius:16px}.slip .kop b,.bill .kop b{font-size:17px;line-height:1.25}
 .slip h2,.bill h2{font-size:19px;margin:16px 0 8px}
 .id,.id tbody{display:block}.id tr{display:grid;grid-template-columns:104px minmax(0,1fr);gap:4px 8px;padding:6px 0;border-bottom:1px dashed var(--line)}
 .id td{display:block;width:auto!important;min-width:0;border:0!important;padding:0!important;font-size:12.5px;overflow-wrap:anywhere}
 .id td:nth-child(odd){color:var(--mut)}
 .two h4,.bill .sec{font-size:11px}
 .row{font-size:13px;gap:10px}.row span:last-child{white-space:nowrap}
 .tot>div,.net{font-size:13px}.net span:last-child{font-size:21px}
 .ytdl{display:grid;gap:3px;font-size:12px}.ytdl span{display:flex;justify-content:space-between;gap:8px}
 .ot{font-size:11px;table-layout:fixed;width:100%}.ot th{font-size:10px;padding:5px 2px}.ot td{padding:5px 2px;text-align:center;overflow:hidden;white-space:nowrap}
 .ot td:first-child,.ot th:first-child{text-align:left;white-space:normal;line-height:1.2}
 .ot th:nth-child(1){width:19%}.ot th:nth-child(2),.ot th:nth-child(3){width:19%}.ot th:nth-child(4),.ot th:nth-child(5){width:8%}.ot th:nth-child(6){width:27%}
 .ot td:first-child,.ot th:first-child{font-size:9.5px;overflow-wrap:anywhere}
 .ot tr:last-child td{font-size:9.5px;letter-spacing:-.2px;padding-left:0;padding-right:0}
 .ot tr:last-child td:first-child::after{content:' (Rp)'}
 .cal{grid-template-columns:repeat(8,minmax(0,1fr));gap:3px}.d{aspect-ratio:1.1;font-size:10px;padding:2px}.d small{font-size:8px}
 .calleg{flex-wrap:wrap;gap:6px 12px;font-size:11px}
 .sig{gap:14px;font-size:12px}
 .sgrow{font-size:13px}
}
@media screen and (max-width:370px){.ot tr:last-child td{font-size:8.8px;letter-spacing:-.3px}}
@media screen and (max-width:360px){.hl-num{font-size:30px}.ts th{font-size:8px}}

@media screen and (max-width:560px){.top .sav{flex:none;white-space:nowrap}.top-r{min-width:0}}
@media screen and (max-width:374px){.langsw button{padding:7px 7px}.top .sav{padding:0 9px}.top-r{gap:4px}}
@media screen and (max-width:900px){.tabs{transform:translate3d(0,0,0);-webkit-transform:translate3d(0,0,0);-webkit-backface-visibility:hidden;backface-visibility:hidden}}

/* ---- phone: money fields never clip (credit, expenses, usage, installments) ---- */
@media screen and (max-width:560px){
 .step .cr{grid-template-columns:minmax(0,1fr) minmax(112px,40%) 28px;gap:8px 6px}.step .cr .cm{grid-column:1/3}
 .step .ur{grid-template-columns:minmax(0,1fr) minmax(112px,42%) 26px;gap:6px}
 .step .er{grid-template-columns:minmax(0,1fr) minmax(112px,42%) 26px;gap:6px}
 .step .pr{grid-template-columns:minmax(0,1fr) minmax(112px,42%) 24px}
 .step .rp input{padding-left:28px!important;padding-right:6px!important;font-size:14px!important;letter-spacing:-.2px;min-width:0}
 .step .rp::before{left:8px;font-size:11px}
 .step .ib .rp input{padding-left:13px!important}
 .step .cn,.step .un,.step .en,.step .pn{font-size:14px!important;min-width:0;text-overflow:ellipsis}
 .step .ib{display:flex!important;flex-wrap:wrap;gap:6px}.step .ib .seg{flex:1 1 100%}.step .ib>.rp,.step .ib>.pcw{flex:1 1 100%;width:100%;min-width:0}
 .step .proj{grid-template-columns:1fr 1fr!important}.step .proj div{overflow:visible!important}.step .proj div *{text-overflow:clip!important;white-space:normal!important;overflow:visible!important}
}

/* ---- phone v3: calmer type scale, text fields full width ---- */
@media screen and (max-width:560px){
 .step input:not([type=checkbox]):not([type=hidden]),.step select{font-size:15px!important;padding:9px 10px!important}
 .step .rp input{font-size:14.5px!important}
 .step label{font-size:11.5px}
 .step .g>label:has(#nama),.step .g>label:has(#co){grid-column:1/-1}
 .step .g>label:has(#per),.step .g>label:has(#st){min-width:0}
 .slip,.bill{font-size:12px}
 .sn{font-size:12px}
 .step .g>label:has(#st){grid-column:1/-1}
 .hl-num,.hero .hl-num{font-size:clamp(26px,8.4vw,32px)!important}
 .dhero h2{font-size:clamp(21px,6.4vw,25px)!important}
 .dhero p{font-size:12.5px}
 .step h2{font-size:17.5px}
 .dhero{grid-template-columns:minmax(0,1fr)!important}.dhero>*,.dside,.dside>*{min-width:0;max-width:100%}.dside{width:100%;box-sizing:border-box}.dnum{font-size:clamp(22px,7.6vw,30px)!important;overflow-wrap:anywhere}.dchips span{white-space:normal;max-width:100%}.dhero p,.dhero h2{overflow-wrap:anywhere}
}

/* ---- all screens: cards never clip numbers ---- */
.step .proj{grid-template-columns:repeat(auto-fit,minmax(96px,1fr))!important;gap:8px}
.step .proj div{min-width:0;overflow:visible!important}
.step .proj b,.step .proj small{white-space:nowrap!important;overflow:visible!important;text-overflow:clip!important;max-width:none!important;font-size:11.5px}
.step .ur,.step .er,.step .pr{grid-template-columns:minmax(0,1fr) minmax(128px,46%) 26px!important;gap:8px 6px}
@media(min-width:701px){.step .cr,.step .ch{grid-template-columns:minmax(0,1.5fr) minmax(124px,1fr) minmax(130px,150px) 28px!important}}
@media(max-width:700px){.step .cr{grid-template-columns:minmax(0,1fr) minmax(128px,44%) 28px!important;gap:8px 6px}.step .cr .cm{grid-column:1/3}}
.step .rp input{padding-left:36px!important;padding-right:8px!important;min-width:0}
.step .ib .rp input{padding-left:13px!important}
#dash em,.dkpi em{white-space:normal!important;overflow:visible!important;text-overflow:clip!important;overflow-wrap:anywhere}
.donutcenter{font-size:14px!important}.donutlabel{font-size:9.5px!important}
.dins{align-items:stretch!important}.dins li{height:auto}
.slip table.id td:nth-child(3){padding-left:14px}

.hero #k_s{color:#ffe3de!important;text-shadow:0 2px 14px rgba(20,30,50,.28)}
@media screen and (max-width:340px){.slip{padding:14px 10px!important}.slip .net span:last-child{font-size:19px!important}.slip table,.slip .row{font-size:11px}.slip .id td:nth-child(odd){width:auto!important}.slip .two,.slip .tot{gap:10px}}
.step .rp input:not([type=checkbox]):not([type=hidden]){padding-left:29px!important;padding-right:6px!important}
.step .ib .rp input:not([type=checkbox]):not([type=hidden]){padding-left:13px!important}
.step .pcw input:not([type=checkbox]):not([type=hidden]){padding-left:12px!important;padding-right:26px!important}

@media screen and (max-width:420px){.step .rp input:not([type=checkbox]):not([type=hidden]){font-size:14px!important;letter-spacing:-.3px}.step .rp::before{left:7px;font-size:10.5px}}

body.sumv #menu{display:none!important}

/* ---- December reconciliation + KPI numbers: never clipped ---- */
.rg>div{min-width:0}.rg .row{gap:10px}.rg .row>span:last-child{white-space:nowrap;text-align:right;flex:none}.rg .row>span:first-child{min-width:0}
@media screen and (max-width:700px){.rg{grid-template-columns:minmax(0,1fr)!important;gap:0!important}.recon .rg .row,.rg .row{font-size:12.5px}}
@media screen and (min-width:701px) and (max-width:1100px){.rg{gap:0 16px}.rg .row{font-size:12.5px}}
@media screen and (min-width:1301px){.dkpi b,.dkpi.hl b{font-size:clamp(13px,1.25vw,19px)!important;white-space:nowrap}}
@media screen and (min-width:561px){.cal{grid-template-columns:repeat(16,minmax(0,1fr))!important}.cal .d{min-width:0;overflow:hidden;padding-left:2px;padding-right:2px}}
/* Rev 1.7.0: nada calm abu / broken white dari 1.2.9 */
.aurora i:nth-child(1){background:radial-gradient(closest-side,rgba(255,255,255,.22),rgba(255,255,255,0))!important}
.aurora i:nth-child(2){background:radial-gradient(closest-side,rgba(214,222,228,.2),rgba(214,222,228,0))!important}
.aurora i:nth-child(3){background:radial-gradient(closest-side,rgba(190,202,212,.24),rgba(190,202,212,0))!important}
.dhero::before{background:radial-gradient(closest-side,rgba(255,255,255,.2),rgba(255,255,255,0))!important}.dhero::after{background:radial-gradient(closest-side,rgba(200,210,218,.2),rgba(200,210,218,0))!important}
.hero{--good:#d3e6da;--ccut:#cfd6dc;--ccc:#e0e4e8;--coth:#e4e8eb;--ctax:#f1d9cc;--cloan:#e6dfd2}
.hero #k_s{color:#f6f7f8!important;text-shadow:0 2px 14px rgba(20,28,34,.3)}
.hello .live{background:#dfe6ea}
.tabs{box-shadow:0 16px 36px -10px rgba(30,36,42,.35)!important}
/* Rev 1.7.0: tipografi simpel, tenang, tetap berkarakter */
body{font-weight:400;-webkit-font-smoothing:antialiased;letter-spacing:0}
/* angka besar: ringan & rapi, bukan tebal */
.hl-num,.dnum,.dhero h2,.net span:last-child,.sgrow.res b,.hring .mid b{font-weight:300!important;letter-spacing:-.02em!important}
.tile b,.dkpi b,.dfoot b{font-weight:500!important;letter-spacing:-.01em!important}
.hl-num{font-size:clamp(34px,4.4vw,56px)}
.dhero h2{font-size:32px}.dside .dnum{font-size:clamp(30px,3.6vw,46px)}
.tile b{font-size:19px}
/* judul: sedang, rapat secukupnya */
.kop b,.lt b,.pvhead b,.sh2 h2,.slip h2,.bill h2,.dcard h3,.hero .fh b{font-weight:500!important;letter-spacing:-.01em!important}
.sh2 h2{font-size:20px}.slip h2,.bill h2{font-size:22px}
/* label kecil kapital: tipis & renggang halus */
.hl-lab,.gt,.two h4,.bill .sec,.calh,.dside small,.ot th{font-weight:600!important;letter-spacing:.08em!important}
.hl-lab{font-size:11px}
/* tombol & tab: medium */
.b,.tab,.sn,.menu button,.btn{font-weight:500!important}
.tab.on,.sn.on{font-weight:600!important}
b,strong{font-weight:600}
/* Rev 1.7.0: skala huruf proporsional desktop & HP */
@media screen{
html:not(.pm) body{font-size:14px}
html:not(.pm) label,html:not(.pm) .lab{font-size:13px!important}
html:not(.pm) h4.gt{font-size:12.5px!important}
html:not(.pm) p.note,html:not(.pm) p.sub,html:not(.pm) p.sumnote,html:not(.pm) .sh2 p{font-size:13px!important}
html:not(.pm) small,html:not(.pm) em,html:not(.pm) span.n,html:not(.pm) span.cm,html:not(.pm) span.ic,html:not(.pm) span.k,html:not(.pm) span.chip,html:not(.pm) span.badge,html:not(.pm) span.tr,html:not(.pm) span.kic{font-size:12.5px!important}
html:not(.pm) .hero .hl-lab{font-size:12px!important}
html:not(.pm) .hero b,html:not(.pm) .hero span,html:not(.pm) .hero em,html:not(.pm) .hero small{font-size:max(12.5px,1em)}
html:not(.pm) button.sn,html:not(.pm) .top button,html:not(.pm) .topbar button{font-size:13.5px!important}
html:not(.pm) button.b,html:not(.pm) button.pill{font-size:13.5px!important}
html:not(.pm) .top .tab,html:not(.pm) .tabs .tab{font-size:13.5px!important}
html:not(.pm) .step input:not([type=checkbox]):not([type=hidden]),html:not(.pm) .step select,html:not(.pm) .step .rp input:not([type=checkbox]):not([type=hidden]){font-size:15px!important}
html:not(.pm) th,html:not(.pm) .ts th{font-size:12px}
html:not(.pm) td{font-size:13.5px}
html:not(.pm) .slip .row,html:not(.pm) .bill .row,html:not(.pm) .slip .id,html:not(.pm) .bill .id{font-size:13.5px}
html:not(.pm) .slip h4,html:not(.pm) .bill h4{font-size:12px}
html:not(.pm) .slip .note,html:not(.pm) .bill .note{font-size:11.5px}
html:not(.pm) .slip th,html:not(.pm) .slip td{font-size:12.5px}
}
@media screen and (max-width:700px){
html:not(.pm) .step input:not([type=checkbox]):not([type=hidden]),html:not(.pm) .step select,html:not(.pm) .step .rp input:not([type=checkbox]):not([type=hidden]){font-size:16px!important}
html:not(.pm) body{font-size:14px}
html:not(.pm) label,html:not(.pm) .lab{font-size:13px!important}
html:not(.pm) button.sn,html:not(.pm) .tabs .tab{font-size:13px!important}
html:not(.pm) .ts th{font-size:11px}
html:not(.pm) .ts td,html:not(.pm) .ts input{font-size:14px}
html:not(.pm) .slip .row,html:not(.pm) .bill .row,html:not(.pm) .slip .id,html:not(.pm) .bill .id{font-size:13px}
html:not(.pm) .slip th{font-size:10.5px}html:not(.pm) .slip td{font-size:10.5px}
}
@media screen and (max-width:340px){html:not(.pm) .step .cr .rp input:not([type=checkbox]):not([type=hidden]){font-size:14px!important}}
@media screen{html:not(.pm) .slip .id *,html:not(.pm) .bill .id *{font-size:inherit}}
/* ---- revisi 3: tidak ada yang terpotong; skala lebih besar; karakter huruf ---- */
@media screen and (min-width:1280px){html:not(.pm) .sumscroll{overflow-x:visible}}
@media screen and (min-width:701px){
html:not(.pm) .sumtab{width:100%;table-layout:auto}
html:not(.pm) .sumtab th,html:not(.pm) .sumtab td{font-size:12px!important;padding:9px 5px!important;white-space:nowrap}
html:not(.pm) .sumtab th[rowspan],html:not(.pm) .sumtab td:first-child{padding-left:10px!important}
html:not(.pm) .sumtab th{white-space:normal;line-height:1.25}
}
@media screen and (min-width:1500px){html:not(.pm) .sumtab th,html:not(.pm) .sumtab td{font-size:13px!important;padding:10px 8px!important}}
@media screen and (min-width:701px) and (max-width:1500px){html:not(.pm) .sn .n{display:none}html:not(.pm) .sn{padding:10px 8px;flex:1 1 auto;font-size:13px!important}}
/* skala lebih besar */
@media screen and (min-width:701px){
html:not(.pm) body{font-size:15px}
html:not(.pm) label,html:not(.pm) .lab{font-size:13.5px!important}
html:not(.pm) .step input:not([type=checkbox]):not([type=hidden]),html:not(.pm) .step select,html:not(.pm) .step .rp input:not([type=checkbox]):not([type=hidden]){font-size:16px!important}
html:not(.pm) p.note,html:not(.pm) p.sub,html:not(.pm) .sh2 p{font-size:13.5px!important}
html:not(.pm) .slip .row,html:not(.pm) .bill .row,html:not(.pm) .slip .id,html:not(.pm) .bill .id{font-size:13.5px}
html:not(.pm) .slip th,html:not(.pm) .slip td{font-size:13px}
html:not(.pm) .tile b{font-size:21px}
}
@media screen and (max-width:700px){
html:not(.pm) .slip .row,html:not(.pm) .bill .row,html:not(.pm) .slip .id,html:not(.pm) .bill .id{font-size:14px}
html:not(.pm) label,html:not(.pm) .lab{font-size:13.5px!important}
html:not(.pm) p.note,html:not(.pm) p.sub,html:not(.pm) .sh2 p{font-size:13.5px!important}
}
/* karakter: tebal sedang pada judul & angka, bukan tipis semua */
.hl-num,.dnum,.dhero h2,.hring .mid b{font-weight:400!important;letter-spacing:-.025em!important}
.net span:last-child,.sgrow.res b{font-weight:500!important;letter-spacing:-.02em!important}
.tile b,.dkpi b,.dfoot b{font-weight:600!important}
.kop b,.lt b,.pvhead b,.sh2 h2,.slip h2,.bill h2,.dcard h3,.hero .fh b{font-weight:600!important}
html:not(.pm) #co,html:not(.pm) #nama{font-size:15px!important}
html:not(.pm) .slip .tot>div,html:not(.pm) .bill .tot>div{font-size:13px}html:not(.pm) .slip .tot>div *,html:not(.pm) .bill .tot>div *{white-space:nowrap}
/* baris cicilan/pengeluaran: huruf ikut lebar baris (proporsional, tanpa pindah posisi) */
.step .ur,.step .er,.step .cr{container-type:inline-size}
@media screen{html:not(.pm) .step .ur input:not(.zz):not(.zy),html:not(.pm) .step .er input:not(.zz):not(.zy),html:not(.pm) .step .cr input:not(.zz):not(.zy){font-size:clamp(12px,4.1cqw,15px)!important}}
/* ---- hero lembar bulanan: informasi jelas & besar seperti 2.0.0 ---- */
@media screen{
html:not(.pm) .hero .hello{font-size:15px!important}
html:not(.pm) .hero .hl-lab{font-size:13px!important;letter-spacing:.1em}
html:not(.pm) .hero .hl-num{font-weight:500!important;letter-spacing:-.01em!important;font-size:clamp(40px,5.2vw,68px)!important}
html:not(.pm) .hero .hl-sub{font-size:14px!important}
html:not(.pm) .hero .hring .mid b{font-size:26px;font-weight:600!important}
html:not(.pm) .hero .tile{padding:16px 18px}
html:not(.pm) .hero .tile span,html:not(.pm) .hero .tile small,html:not(.pm) .hero .tile em{font-size:14px!important}
html:not(.pm) .hero .tile b{font-size:clamp(20px,1.9vw,26px)!important;font-weight:600!important;letter-spacing:-.02em!important}
html:not(.pm) .hero .fh b{font-size:15px!important}
html:not(.pm) .hero .fh small,html:not(.pm) .hero .fleg span,html:not(.pm) .hero .fleg em,html:not(.pm) .hero .fleg b{font-size:13.5px!important}
}
@media screen and (max-width:700px){
html:not(.pm) .hero .hl-num{font-size:clamp(30px,9.4vw,44px)!important}
html:not(.pm) .hero .tile b{font-size:clamp(17px,5.4vw,22px)!important}
html:not(.pm) .hero .tile span,html:not(.pm) .hero .tile small,html:not(.pm) .hero .tile em{font-size:13px!important}
html:not(.pm) .hero .hello{font-size:14px!important}
}
@media screen{html:not(.pm) .hero .tile{container-type:inline-size}
html:not(.pm) .hero .tile b{font-size:clamp(15px,12cqw,26px)!important}}
@media screen and (max-width:700px){html:not(.pm) .hero .tile b{font-size:clamp(17px,5.4vw,22px)!important}}
@media screen and (min-width:701px){html:not(.pm) .step .ur,html:not(.pm) .step .er,html:not(.pm) .step .pr{grid-template-columns:minmax(0,1fr) minmax(96px,34%) 24px!important}}
html:not(.pm) .step input{text-overflow:ellipsis}
@media screen and (min-width:701px){html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){font-size:clamp(11px,2.5cqw,14px)!important}html:not(.pm) .hero .hl-num{font-size:clamp(38px,4.2vw,64px)!important}}
@media screen and (min-width:1600px){html:not(.pm) .hero .hl-num{font-size:68px!important}}
@media screen and (min-width:701px){html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){font-size:clamp(11px,2.2cqw,13px)!important;padding-left:10px!important;padding-right:6px!important}}
/* ---- revisi 4: huruf DM Sans, lebih berkarakter, tetap tenang ---- */
html:not(.pm) body{font-optical-sizing:auto;letter-spacing:-.005em}
.hl-num,.dnum,.dhero h2,.hring .mid b{font-weight:600!important;letter-spacing:-.012em!important}
.hero .hl-num{font-weight:600!important}
.net span:last-child,.sgrow.res b,.tile b,.dkpi b,.dfoot b{font-weight:600!important}
.kop b,.lt b,.pvhead b,.sh2 h2,.slip h2,.bill h2,.dcard h3,.hero .fh b{font-weight:700!important;letter-spacing:-.015em!important}
.hl-lab,.gt,.two h4,.bill .sec,.calh,.dside small,.ot th{font-weight:700!important}
.b,.tab,.sn,.menu button,.btn{font-weight:600!important}
b,strong{font-weight:700}
.slip .row b,.bill .row b{font-weight:600}
@media screen and (min-width:1280px){html:not(.pm) .sumtab th,html:not(.pm) .sumtab td{font-size:clamp(11px,.9vw,13px)!important;padding-left:4px!important;padding-right:4px!important}}
/* revisi 5: cincin & tombol tambah di HP */
@media screen{
html:not(.pm) .rmid small,html:not(.pm) .hring .mid small{font-size:10.5px!important;line-height:1.2;max-width:74%;overflow-wrap:anywhere}
html:not(.pm) .rmid b{font-size:22px;font-weight:600}
}
@media screen and (max-width:900px){html:not(.pm) .tabs .tab.add{font-size:0!important}}
/* revisi 6: cincin lebih besar di HP + tombol tambah lembar rapi */
@media screen and (max-width:700px){
html:not(.pm) .hero .hring{width:124px!important;height:124px!important}
html:not(.pm) .hero .hring .mid b{font-size:26px}
html:not(.pm) .hero .hring .mid small{font-size:10.5px!important;max-width:72%;line-height:1.2}
html:not(.pm) .hero .hl-num{letter-spacing:-.01em!important}
html:not(.pm) .tabs{padding:6px 8px!important;gap:6px!important;align-items:center!important}
html:not(.pm) .tabs .tab.add{flex:none;width:44px!important;height:44px!important;padding:0!important;border:0!important;border-radius:14px!important;background:var(--grad)!important;color:#fff!important;display:grid;place-items:center;box-shadow:0 6px 14px -6px var(--g1)}
html:not(.pm) .tabs .tab.add::before{content:'+';font-size:24px!important;font-weight:500;line-height:1;color:#fff}
html:not(.pm) .tabs .tabscroll{margin:0!important;padding:0 2px!important;gap:4px!important;scroll-snap-type:x proximity;-webkit-mask-image:linear-gradient(90deg,transparent 0,#000 var(--fl,0px),#000 calc(100% - var(--fr,0px)),transparent 100%)}
html:not(.pm) .tabs .tab{scroll-snap-align:center;flex:none}
html:not(.pm) .tabs .tab.tabsum{flex:none}
}
/* revisi 7: teks cincin tepat di tengah; tombol + bulat & center */
@media screen{
html:not(.pm) .hring .mid,html:not(.pm) .ringw .rmid{display:flex!important;flex-direction:column;align-items:center!important;justify-content:center!important;text-align:center!important;padding:0!important}
html:not(.pm) .hring .mid small,html:not(.pm) .rmid small{display:block;width:62%;max-width:62%;margin:2px auto 0!important;text-align:center!important;font-size:10px!important;line-height:1.2}
}
@media screen and (max-width:900px){
html:not(.pm) .tabs{align-items:center!important}
html:not(.pm) .tabs .tab.add{width:42px!important;height:42px!important;min-width:42px;border-radius:50%!important;margin:0 2px 0 0!important;align-self:center!important;padding:0!important;border:0!important;font-size:0!important;line-height:0;display:block!important;
 background:linear-gradient(#fff,#fff) center/16px 2.2px no-repeat,linear-gradient(#fff,#fff) center/2.2px 16px no-repeat,var(--grad)!important;box-shadow:0 6px 14px -6px var(--g1)}
html:not(.pm) .tabs .tab.add::before,html:not(.pm) .tabs .tab.add::after{content:none!important;display:none!important}
}
/* revisi 8: Rp/% sejajar dengan kolom angka; kolom lebih proporsional di HP */
@media screen and (max-width:700px){
html:not(.pm) .step .ib{display:flex!important;flex-direction:row!important;align-items:center!important;gap:6px!important;flex-wrap:nowrap!important}
html:not(.pm) .step .ib .seg{flex:none!important;width:auto!important;min-width:0!important;display:inline-flex!important;padding:2px!important;height:44px!important;box-sizing:border-box;align-items:center}
html:not(.pm) .step .ib .seg button{width:auto!important;min-width:30px!important;height:34px!important;padding:0 8px!important;font-size:12.5px!important;line-height:1}
html:not(.pm) .step .ib .rp,html:not(.pm) .step .ib .pcw{flex:1 1 0!important;min-width:0!important;width:auto!important}
html:not(.pm) .step .ib input{height:44px!important;box-sizing:border-box}
html:not(.pm) .step input:not([type=checkbox]):not([type=hidden]):not(.un):not(.en):not(.cn),html:not(.pm) .step select{height:44px!important;box-sizing:border-box;padding-top:0!important;padding-bottom:0!important}
html:not(.pm) .step select{font-size:15px!important;padding-left:12px!important;padding-right:30px!important;background-position:right 10px center!important}
}
@media screen and (max-width:700px){html:not(.pm) .step small.calc:empty{display:none!important}}
/* revisi 9: bar sheet desktop berbentuk pil lembut, bukan kotak */
@media screen and (min-width:901px){
html:not(.pm) .top-in .tabs{background:var(--soft)!important;border-radius:999px!important;padding:5px 6px!important;box-shadow:inset 0 0 0 1px var(--line)!important;overflow:hidden}
html:not(.pm) .top-in .tabs .tabscroll{border-radius:999px}
}
@media screen and (min-width:901px){
html:not(.pm) .top-in .logo{flex:1 1 0!important;min-width:max-content;white-space:nowrap}
html:not(.pm) .top-in .top-r{flex:1 1 0!important;min-width:max-content;justify-content:flex-end;white-space:nowrap}
html:not(.pm) .top-in .tabs{flex:0 1 auto!important;min-width:0;max-width:100%;margin:0 auto}
}
/* revisi 10: tab aktif & ikon edit/hapus tepat di tengah (desktop) */
@media screen and (min-width:901px){
html:not(.pm) .tabs .tab{display:inline-flex!important;align-items:center!important;justify-content:center!important;line-height:1!important}
html:not(.pm) .tabs .tab .tx{display:inline-grid!important;place-items:center;width:18px;height:18px;line-height:1!important;margin:0 0 0 6px!important;padding:0!important;font-size:13px;transform:none!important;position:static!important}
html:not(.pm) .tabs .tab.on{box-shadow:0 2px 10px -3px rgba(20,26,32,.35)!important}
}
@media screen and (min-width:901px){
html:not(.pm) .tabs .tab.add{margin:0 0 0 8px!important;align-self:center!important;height:36px!important;flex:none}
}
/* revisi 11: baris Cicilan Tetap di HP: nama | jumlah | bulan | x dalam 1 baris */
@media screen and (max-width:700px){
html:not(.pm) .step .cr{grid-template-columns:minmax(0,1.05fr) minmax(0,1.2fr) minmax(0,1.1fr) 24px!important;gap:5px!important;align-items:center}
html:not(.pm) .step .cr>.cn{grid-column:auto!important}
html:not(.pm) .step .cr input:not(.zz):not(.zy){font-size:clamp(11px,3.3cqw,13px)!important;padding-left:8px!important;padding-right:6px!important}
html:not(.pm) .step .cr .rp input:not(.zz):not(.zy){padding-left:24px!important}
html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){padding-left:8px!important;padding-right:4px!important;min-width:0}
html:not(.pm) .step .cr input.cm::-webkit-calendar-picker-indicator{display:none}
html:not(.pm) .step .cr .x,html:not(.pm) .step .cr button{width:24px!important;min-width:24px!important;padding:0!important;justify-self:center}
}
@media screen and (max-width:700px){html:not(.pm) .step .cr>.cm,html:not(.pm) .step .cr>input.cm{grid-column:auto!important;grid-row:auto!important}html:not(.pm) .step .cr>*{grid-row:auto!important}}
@media screen and (max-width:700px){
html:not(.pm) .step .cr{grid-template-columns:minmax(0,.95fr) minmax(0,1.12fr) minmax(0,1.33fr) 22px!important;gap:4px!important}
html:not(.pm) .step .cr input:not(.zz):not(.zy){font-size:clamp(10.5px,3.3cqw,13px)!important}
html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){font-size:clamp(10.5px,3.2cqw,12.5px)!important;padding-left:7px!important;padding-right:2px!important;letter-spacing:-.01em}
html:not(.pm) .step .cr .x,html:not(.pm) .step .cr button{width:22px!important;min-width:22px!important}
}
@media screen and (max-width:340px){html:not(.pm) .step .cr input.cm:not(.zz):not(.zy){font-size:10px!important;padding-left:5px!important}}
@page{size:A4 landscape;margin:0}
@media print{
 html,body{background:#fff!important;margin:0!important;padding:0!important;height:auto!important;overflow:visible!important}
 body>header,.top,.topbar,.hero,.hint,.studio,.pvhead,.bkbar,#summary,#tabs,.tabs,.dock,.panel,.fin,.mpop,.menu,.aurora,.stepnav,.no-print,#boot,.toast,#dlg{display:none!important}
 .app,.work{display:block!important;width:auto!important;max-width:none!important;height:auto!important;max-height:none!important;padding:0!important;margin:0!important;overflow:visible!important;position:static!important;zoom:1!important;border:0!important;background:transparent!important;box-shadow:none!important;transform:none!important}
 .main,.preview,.pvscroll{display:flex!important;flex-direction:row!important;align-items:flex-start!important;width:297mm!important;max-width:none!important;height:auto!important;max-height:none!important;padding:0!important;margin:0!important;overflow:visible!important;position:static!important;zoom:1!important;border:0!important;background:transparent!important;box-shadow:none!important;transform:none!important}
 .slip,.bill{display:block!important;box-sizing:border-box!important;transform:none!important;zoom:.7071;width:209mm!important;max-width:none!important;height:295mm!important;min-height:0!important;margin:0!important;padding:14mm 16mm 8mm!important;border:0!important;border-radius:0!important;box-shadow:none!important;background:#fff!important;overflow:hidden!important;column-count:1!important;font-size:14px!important;line-height:1.4;flex:none!important;break-inside:avoid;page-break-inside:avoid}
 .bill{border-left:1px dashed #c9cdd0!important}
 .slip>*,.bill>*{break-inside:avoid;page-break-inside:avoid}
 .slip .kop,.bill .kop{padding:12px 20px!important}.slip .kop b,.bill .kop b{font-size:19px!important}
 .slip h2,.bill h2{font-size:22px!important;margin:12px 0 8px!important}
 .slip .id,.bill .id{margin-bottom:14px!important;font-size:14px!important}
 .slip .two,.slip .tot,.bill .tot,.bill .two{grid-template-columns:1fr 1fr!important}
 .slip .row,.bill .row{padding:4px 9px!important;font-size:14px!important}
 .slip h4,.bill h4{font-size:12px!important}
 .slip .tot>div,.bill .tot>div{font-size:14px!important}
 .slip .net,.bill .net{margin-top:12px!important}.slip .net span:last-child,.bill .net span:last-child{font-size:26px!important}
 .slip .ot{margin-top:12px!important;width:100%!important;table-layout:fixed}.slip .ot th,.slip .ot td{font-size:12px!important;padding:5px 2px!important;white-space:nowrap!important;overflow:hidden}.slip .ot th:first-child,.slip .ot td:first-child{white-space:normal!important}
 .bill h4.sec{margin:16px 0 4px!important}
 .slip .calh{margin:14px 0 6px!important}
 .slip .cal{gap:2px!important;grid-template-columns:repeat(16,minmax(0,1fr))!important}.slip .d{font-size:11px!important;aspect-ratio:1.3!important;min-width:0!important;overflow:hidden}
 .slip .calleg{font-size:10px!important;gap:3px 10px;flex-wrap:wrap}
 .slip .sig{margin-top:14px!important;font-size:14px!important}.slip .sig div{height:auto!important}
 .slip .note,.bill .note{margin-top:8px!important;font-size:11px!important}
 [data-needrp]::before{content:'Rp '}
 *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
}
@media print{
 html.rot,html.rot body{width:210mm!important;height:297mm!important;overflow:hidden!important}
 html.rot .app,html.rot .work{position:relative!important;width:210mm!important;height:297mm!important;overflow:hidden!important}
 html.rot .main{position:absolute!important;left:0!important;top:0!important;width:297mm!important;height:210mm!important;transform-origin:0 0!important;transform:translateX(210mm) rotate(90deg)!important}
}
@media screen{html.pm html,html.pm body{background:#fff!important;margin:0!important;padding:0!important;height:auto!important;overflow:visible!important}
html.pm body>header,html.pm .top,html.pm .topbar,html.pm .hero,html.pm .hint,html.pm .studio,html.pm .pvhead,html.pm .bkbar,html.pm #summary,html.pm #tabs,html.pm .tabs,html.pm .dock,html.pm .panel,html.pm .fin,html.pm .mpop,html.pm .menu,html.pm .aurora,html.pm .stepnav,html.pm .no-print,html.pm #boot,html.pm .toast,html.pm #dlg{display:none!important}
html.pm .app,html.pm .work{display:block!important;width:auto!important;max-width:none!important;height:auto!important;max-height:none!important;padding:0!important;margin:0!important;overflow:visible!important;position:static!important;zoom:1!important;border:0!important;background:transparent!important;box-shadow:none!important;transform:none!important}
html.pm .main,html.pm .preview,html.pm .pvscroll{display:flex!important;flex-direction:row!important;align-items:flex-start!important;width:297mm!important;max-width:none!important;height:auto!important;max-height:none!important;padding:0!important;margin:0!important;overflow:visible!important;position:static!important;zoom:1!important;border:0!important;background:transparent!important;box-shadow:none!important;transform:none!important}
html.pm .slip,html.pm .bill{display:block!important;box-sizing:border-box!important;transform:none!important;zoom:.7071;width:209mm!important;max-width:none!important;height:295mm!important;min-height:0!important;margin:0!important;padding:14mm 16mm 8mm!important;border:0!important;border-radius:0!important;box-shadow:none!important;background:#fff!important;overflow:hidden!important;column-count:1!important;font-size:14px!important;line-height:1.4;flex:none!important;break-inside:avoid;page-break-inside:avoid}
html.pm .bill{border-left:1px dashed #c9cdd0!important}
html.pm .slip>*,html.pm .bill>*{break-inside:avoid;page-break-inside:avoid}
html.pm .slip .kop,html.pm .bill .kop{padding:12px 20px!important}
html.pm .slip .kop b,html.pm .bill .kop b{font-size:19px!important}
html.pm .slip h2,html.pm .bill h2{font-size:22px!important;margin:12px 0 8px!important}
html.pm .slip .id,html.pm .bill .id{margin-bottom:14px!important;font-size:14px!important}
html.pm .slip .two,html.pm .slip .tot,html.pm .bill .tot,html.pm .bill .two{grid-template-columns:1fr 1fr!important}
html.pm .slip .row,html.pm .bill .row{padding:4px 9px!important;font-size:14px!important}
html.pm .slip h4,html.pm .bill h4{font-size:12px!important}
html.pm .slip .tot>div,html.pm .bill .tot>div{font-size:14px!important}
html.pm .slip .net,html.pm .bill .net{margin-top:12px!important}
html.pm .slip .net span:last-child,html.pm .bill .net span:last-child{font-size:26px!important}
html.pm .slip .ot{margin-top:12px!important;width:100%!important;table-layout:fixed}
html.pm .slip .ot th,html.pm .slip .ot td{font-size:12px!important;padding:5px 2px!important;white-space:nowrap!important;overflow:hidden}
html.pm .slip .ot th:first-child,html.pm .slip .ot td:first-child{white-space:normal!important}
html.pm .bill h4.sec{margin:16px 0 4px!important}
html.pm .slip .calh{margin:14px 0 6px!important}
html.pm .slip .cal{gap:2px!important;grid-template-columns:repeat(16,minmax(0,1fr))!important}
html.pm .slip .d{font-size:11px!important;aspect-ratio:1.3!important;min-width:0!important;overflow:hidden}
html.pm .slip .calleg{font-size:10px!important;gap:3px 10px;flex-wrap:wrap}
html.pm .slip .sig{margin-top:14px!important;font-size:14px!important}
html.pm .slip .sig div{height:auto!important}
html.pm .slip .note,html.pm .bill .note{margin-top:8px!important;font-size:11px!important}
html.pm [data-needrp]::before{content:'Rp '}
html.pm *{-webkit-print-color-adjust:exact;print-color-adjust:exact}}
</style><script>try{var _t=localStorage.getItem('sc_theme');if(_t==='dark'||_t==='light')document.documentElement.setAttribute('data-theme',_t)}catch(e){}<@@/script></head><body>
<header class="top no-print"><div class="top-in"><a class="logo" href="#" onclick="return false"><span class="mark">Rp</span><span class="lt"><b>Salary Calculation</b><i>Rev 1.7.0</i></span></a><nav class="tabs" id="tabs" aria-label="Sheet"></nav><div class="top-r"><span class="mini" id="mini"><u></u><b id="mini_v"></b></span><div id="savemsg" role="status"></div><div class="langsw" role="group" aria-label="Language / Bahasa"><button type="button" data-lang="id">ID</button><button type="button" data-lang="en" class="on">EN</button></div><button type="button" class="thm" id="thm" aria-label="Theme" title="Theme"></button><button class="b sav" title="Save Data (Ctrl + S)" onclick="saveData()">Save Data</button><div class="menu" id="menu"><button type="button" class="b mbtn" id="mbtn" aria-label="Actions" aria-haspopup="true">⋯</button><div class="mpop" id="mpop"><button type="button" class="mi" onclick="document.getElementById('fi').click()"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 16V4M7 9l5-5 5 5M4 20h16"/></svg>Upload Timesheet</button><button type="button" class="mi" onclick="printNow()"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 9V3h12v6M6 18H4v-7h16v7h-2M7 14h10v7H7z"/></svg>Print / PDF</button><button type="button" class="mi dng" onclick="clearAll()"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 7h16M10 11v6M14 11v6M6 7l1 13h10l1-13M9 7V4h6v3"/></svg>Delete Data</button><p class="note">Click <b>Save Data</b> (or Ctrl + S) to save all sheets in this browser. Each month has its own sheet in the tabs at the bottom. <a href="#" onclick="resetSaved();return false">Delete All Saved Data</a></p></div></div></div></div></header>
<input type="file" id="fi" accept=".xlsx,.xls,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet,application/vnd.ms-excel" style="position:absolute;width:1px;height:1px;opacity:0;pointer-events:none" tabindex="-1">
<div class="app">
<div class="bkbar no-print" id="bkbar" style="display:none"><span><b id="bktxt"></b> Data is saved only in this browser, so download a backup to keep it safe.</span><span><button class="b" onclick="exportBackup()">Download Backup</button><button class="b" onclick="snoozeBk()">Remind Me in 7 Days</button></span></div>
<section class="hero no-print" id="hero"><div class="aurora"><i></i><i></i><i></i></div><div class="hero-in"><div class="hero-main"><p class="hello"><span class="live"></span><span id="h_hello" data-hi="Hello">Hello!</span><span class="chipw" id="h_per"></span></p><p class="hl-lab">Salary Balance</p><div class="hl-row"><div><b class="hl-num" id="k_s">Rp 0</b><em class="hl-sub" id="y_s"></em></div><div class="hring"><svg viewBox="0 0 120 120"><circle class="tr" cx="60" cy="60" r="52"/><circle class="br" id="h_ring" cx="60" cy="60" r="52" stroke-dasharray="326.73" stroke-dashoffset="326.73"/></svg><div class="mid"><b id="h_pct">0%</b><small>of net income kept</small></div></div></div></div><div class="tiles"><div class="tile" style="--d:#b8f3e2"><small>Gross Income</small><b id="k_g">Rp 0</b><em id="y_g"></em></div><div class="tile" style="--d:#ffb08f"><small>Income Tax (PPh 21)</small><b id="k_t">Rp 0</b><em id="y_t"></em></div><div class="tile" style="--d:#fff"><small>Net Income</small><b id="k_n">Rp 0</b><em id="y_n"></em></div></div></div><div class="flow no-print"><div class="fh"><b>Salary Allocation</b><small id="fl_sum"></small></div><div class="fbar" id="fbar"></div><div class="fleg" id="fleg"></div></div></section>
<div class="hint no-print" id="hint"><b>Get started</b><ol><li>Enter the name and basic salary in the left panel.</li><li>Select the timesheet month and year.</li><li>Click Upload Timesheet or enter working hours in the table. The payslip and analysis are updated automatically.</li></ol></div>
<div class="work"><div class="main">
<div class="studio no-print"><div class="stepnav" id="stepnav" role="tablist"><span class="snind" id="snind"></span><button type="button" class="sn" data-go="1"><span class="n">1</span>Profile</button><button type="button" class="sn" data-go="2"><span class="n">2</span>Salary</button><button type="button" class="sn" data-go="3"><span class="n">3</span>Timesheet</button><button type="button" class="sn" data-go="4"><span class="n">4</span>Deductions</button><button type="button" class="sn" data-go="5"><span class="n">5</span>Expenses</button><button type="button" class="sn" data-go="6"><span class="n">6</span>Cards</button></div><div class="stepbox">
<div class="panel"><section class="step" data-step="1"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4.4 3.6-7 8-7s8 2.6 8 7"/></svg></span><div><h2>Profile</h2><p>Who you are and which month this payslip covers.</p></div></div><h4 class="gt">Employee Details</h4><div class="g">
<label>Company Name<input id="co" placeholder="Company name"></label><label>Employee Name<input id="nama"></label>
<label>Timesheet Month<select id="tsm"><option value="">-<option value="1">January<option value="2">February<option value="3">March<option value="4">April<option value="5">May<option value="6">June<option value="7">July<option value="8">August<option value="9">September<option value="10">October<option value="11">November<option value="12">December</select></label><label>Timesheet Year<input id="tsy" type="number" placeholder="e.g., 2026"></label><label>Payslip Period<input id="per" readonly></label>
<label>Tax Status<select id="st"><optgroup label="Single"><option value="TK0" selected>TK/0 - Rp54.000.000</option><option value="TK1">TK/1 - Rp58.500.000</option><option value="TK2">TK/2 - Rp63.000.000</option><option value="TK3">TK/3 - Rp67.500.000</option></optgroup><optgroup label="Married"><option value="K0">K/0 - Rp58.500.000</option><option value="K1">K/1 - Rp63.000.000</option><option value="K2">K/2 - Rp67.500.000</option><option value="K3">K/3 - Rp72.000.000</option></optgroup><optgroup label="Married + Spouse Income Combined"><option value="KI0">K/I/0 - Rp112.500.000</option><option value="KI1">K/I/1 - Rp117.000.000</option><option value="KI2">K/I/2 - Rp121.500.000</option><option value="KI3">K/I/3 - Rp126.000.000</option></optgroup></select></label></div>
<div class="sfoot no-print"><button type="button" class="b nx" data-next>Next →</button></div></section><section class="step" data-step="2"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 7h15a3 3 0 0 1 3 3v8a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3z"/><path d="M3 7V6a2 2 0 0 1 2-2h11"/><circle cx="16.5" cy="14" r="1.2"/></svg></span><div><h2>Salary</h2><p>Basic salary, allowances, raise and bonus.</p></div></div><h4 class="gt">Salary Components</h4><div class="g">
<label>Basic Salary<span class="rp"><input class="mny" id="basic"  placeholder="0" type="text" inputmode="numeric"></span></label><label>Basic Salary Increase<span class="ib"><span class="seg" role="group" title="Enter as a Rupiah amount or a percentage" data-for="incm"><button type="button" data-m="rp">Rp</button><button type="button" data-m="pct">%</button></span><span class="rp" id="incrw"><input class="mny" id="incr" type="text" inputmode="numeric" placeholder="0"></span><span class="pcw" id="incpw" hidden><input id="incp" type="number" step="any" placeholder="0"></span></span><input type="hidden" id="incm"><small class="calc" id="incnote"></small></label><label title="In the first month, only the difference in basic salary and field allowance is calculated (plus leave allowance if January). The following months calculate all components.">Increase Effective From<select id="incfrom"><option value="">Default rule</option><option value="1">January</option><option value="2">February</option><option value="3">March</option><option value="4">April</option><option value="5">May</option><option value="6">June</option><option value="7">July</option><option value="8">August</option><option value="9">September</option><option value="10">October</option><option value="11">November</option><option value="12">December</option></select></label><label>Bonus<span class="ib"><span class="seg" role="group" title="Enter as a Rupiah amount or a percentage" data-for="bonm"><button type="button" data-m="rp">Rp</button><button type="button" data-m="pct">%</button></span><span class="rp" id="bonrw" hidden><input class="mny" id="bonr" type="text" inputmode="numeric" placeholder="0"></span><span class="pcw" id="bonpw"><input id="bonus" type="number" step="any" placeholder="0"></span></span><input type="hidden" id="bonm"><small class="calc" id="bonnote"></small></label><p class="note" id="newbasic" style="grid-column:1/-1;margin:0"></p>
<label>Field Allowance (% of Basic Salary)<input id="fal" type="number" value="17"></label><label>Hardship Allowance (% of Basic Salary)<input id="halp" type="number" step="any" value="30"></label><label>Act Rate/Day<span class="rp"><input class="mny" id="arate" placeholder="0" type="text" inputmode="numeric"></span></label>
<label>Acting (Days)<input id="adays" type="number" placeholder="0"></label><label>Training (Days)<input id="tdays" type="number" placeholder="0"></label>
<label>THR (x)<input id="thr" type="number" step="any" placeholder="0"></label>
<label>Meugang (Amount)<input id="meu" type="number" placeholder="0"></label><label>Leave Allowance (x)<input id="la" type="number" step="any" placeholder="0"></label></div>
<p class="note">Income tax is calculated automatically using the TER rate based on total gross income.</p><div class="sfoot no-print"><button type="button" class="b" data-prev>← Back</button><button type="button" class="b nx" data-next>Next →</button></div></section><section class="step" data-step="3"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg></span><div><h2>Timesheet</h2><p>Working hours per day. Overtime is calculated automatically.</p></div></div><h4 class="gt">Timesheet (Hours)</h4><div style="margin:0 0 12px"><button type="button" class="b" onclick="document.getElementById('fi').click()">Upload Timesheet</button></div><div class="tsw"><table class="ts" id="ts"></table></div>
<div class="sfoot no-print"><button type="button" class="b" data-prev>← Back</button><button type="button" class="b nx" data-next>Next →</button></div></section><section class="step" data-step="4"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M8 12h8"/></svg></span><div><h2>Deductions</h2><p>Deductions and company loans taken from your pay.</p></div></div><h4 class="gt">Deductions</h4><div id="cuts"></div><button class="b add" onclick="addDed('cuts')">+ Add Deduction</button>
<h4 class="gt">Company Loans</h4><div id="lns"></div><button class="b add" onclick="addDed('lns')">+ Add Loan</button>
<div class="sfoot no-print"><button type="button" class="b" data-prev>← Back</button><button type="button" class="b nx" data-next>Next →</button></div></section></div>
<div class="fin"><section class="step" data-step="5"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 3h12v18l-3-2-3 2-3-2-3 2z"/><path d="M9 8h6M9 12h6"/></svg></span><div><h2>Expenses</h2><p>Where your net income goes, and what you save.</p></div></div><h4 class="gt">Salary Balance</h4>
<div class="sgrow"><span>Net Income</span><b id="f_net">Rp 0</b></div>

<div class="sgrow"><input id="ccl" class="fixlbl" value="Credit Card" readonly tabindex="-1" aria-label="Credit Card"><b id="f_cc">Rp 0</b></div>
<div id="exp"></div><button class="b add" onclick="addEx()">+ Add Expense</button>

<div class="sgrow"><span>Total Expenses</span><b id="f_out">Rp 0</b></div>
<div class="sgrow res"><span>Salary Balance</span><b id="f_left">Rp 0</b></div>
<div class="sgrow"><span>Monthly Savings Target</span><span class="rp"><input class="mny" id="tgt" type="text" inputmode="numeric" placeholder="0"></span></div>
<div class="sgrow"><span>Actual Monthly Savings</span><span class="rp"><input class="mny" id="sav" type="text" inputmode="numeric" placeholder="0"></span></div>
<div class="tbar"><i id="tgtbar"></i></div><p class="note" id="tgtmsg"></p>
<div class="sgrow"><span>Remaining After Savings</span><b id="f_rem">Rp 0</b></div>
<div class="sfoot no-print"><button type="button" class="b" data-prev>← Back</button><button type="button" class="b nx" data-next>Next →</button></div></section><section class="step" data-step="6"><div class="sh2"><span class="ic"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="3"/><path d="M3 10h18M7 15h4"/></svg></span><div><h2>Cards</h2><p>Fixed installments and this month’s card usage.</p></div></div><h4 class="gt">Fixed Credit Card Installments</h4>
<div class="ch"><span>Installment Name</span><span>Monthly Amount</span><span>Until Month</span><span></span></div>
<div id="cil"></div><button class="b add" onclick="addCil()">+ Add Installment</button>
<div class="proj" id="proj"></div><p class="note" id="pmnote"></p>
<h4 class="gt">Credit Card Usage This Month</h4>
<div class="cards">
<div><input class="cname" id="cn0" placeholder="Card 1 name"><div id="use0"></div><button class="b add" onclick="addUse(0)">+ Add Usage</button><div class="ctot"><span>Total</span><b id="ut0">Rp 0</b></div></div>
<div><input class="cname" id="cn1" placeholder="Card 2 name"><div id="use1"></div><button class="b add" onclick="addUse(1)">+ Add Usage</button><div class="ctot"><span>Total</span><b id="ut1">Rp 0</b></div></div>
</div>
<div class="sfoot no-print"><button type="button" class="b" data-prev>← Back</button><button type="button" class="b nx" onclick="showSummary()">Open dashboard →</button></div></section></div>
</div></div>
<div class="preview"><div class="pvhead no-print"><b>Live payslip</b><span>Updates as you type</span></div><div class="pvscroll"><div class="slip" id="slip">
<div class="kop"><b id="o_co">Company Name</b></div>
<h2>Payslip</h2>
<table class="id"><tr><td>Name</td><td>: <span id="o_nama">-</span></td><td>Payslip Period</td><td>: <span id="o_per"></span></td></tr>
<tr><td>Tax Status</td><td>: <span id="o_st"></span> (<span id="o_ter"></span>)</td><td>Timesheet Period</td><td>: <span id="o_ts"></span></td></tr></table>
<div class="two"><div><h4>Income</h4><div id="inc_l"></div></div><div><h4>Deductions</h4><div id="ded_l"></div></div></div>
<div class="tot"><div><span>Total Income</span><span id="t_inc"></span></div><div><span>Total Deductions</span><span id="t_ded"></span></div></div>
<div class="net"><span>Net Income</span><span id="net"></span></div>
<div class="ytdl" id="ytdl"></div>
<div class="warn no-print" id="retrowarn"></div>
<div class="recon" id="recon"></div>
<table class="ot"><tr><th>Overtime Details</th><th>x1.5</th><th>x2</th><th>x3</th><th>x4</th><th>Total</th></tr>
<tr><td>Hours</td><td id="h1"></td><td id="h2"></td><td id="h3"></td><td id="h4"></td><td></td></tr>
<tr><td>Equivalent Hours</td><td id="e1"></td><td id="e2"></td><td id="e3"></td><td id="e4"></td><td id="eT"></td></tr>
<tr><td>Amount</td><td id="n1"></td><td id="n2"></td><td id="n3"></td><td id="n4"></td><td id="nT"></td></tr></table>
<div id="calbox"><div class="calh">Attendance Calendar</div><div class="cal" id="cal"></div><div class="calleg"><span><u class="c-on"></u>On Day (Working time, Acting, Training On Day)</span><span><u class="c-off"></u>Off Day (Working time off day, Non field, Training Off Day)</span><span><u class="c-cto"></u>Off (CTO)</span></div></div>
<div class="sig"><div>Received by,<br><br><br><br>(<span id="o_nama2">__________</span>)</div><div>Approved by,<br><br><br><br>(__________)</div></div>
<div class="note">This document is generated automatically and is confidential.</div>
</div>
<section class="bill" id="bill"><div class="kop"><b id="b_co"></b></div><h2>Expenses and Salary Balance</h2>
<table class="id"><tr><td>Name</td><td>: <span id="b_nama"></span></td><td>Payslip Period</td><td>: <span id="b_per"></span></td></tr></table>
<div class="two" id="b_two"><div><h4>Fixed Installments</h4><div id="b_cil"></div></div><div><h4>Card Usage</h4><div id="b_use"></div></div></div>
<div class="tot"><div><span>Total Fixed Installments</span><span id="b_tc"></span></div><div><span>Total Card Usage</span><span id="b_tu"></span></div></div>
<h4 class="sec">Expense Summary</h4><div id="b_exp"></div>
<div class="tot"><div><span>Net Income (per Payslip)</span><span id="b_net"></span></div><div><span>Total Expenses</span><span id="b_out"></span></div></div>
<div class="net"><span>Salary Balance</span><span id="b_left"></span></div>
<div class="ytdl" id="b_sav"></div>
<div class="ytdl" id="b_ytd"></div>
<div class="note">This document is generated automatically and is confidential.</div></section>
</div></div>
</div></div></div>
<section id="summary" class="no-print"><div class="sumwrap">
<div class="sumh"><div><div class="pills" id="sumyears"></div><p class="sumnote" id="savefolder"></p></div>
<div class="sumbtn"><button class="b setfolder" onclick="setSaveFolder()">Set Save Folder</button><button class="b" onclick="exportXLSX()">Download Excel (.xlsx)</button><button class="b" onclick="exportCSV()">Download Summary (CSV)</button><button class="b" onclick="exportBackup()">Download Backup</button><button class="b" onclick="$('bk').click()">Restore Backup</button><input type="file" id="bk" style="position:absolute;width:1px;height:1px;opacity:0;pointer-events:none" tabindex="-1"></div></div>
<div id="dash" class="dash"></div>
<div id="ana"></div>
<div id="sumtables"></div>
<p class="note">Data is saved in this browser, separately for each sheet, and is not included when the HTML file is shared. Download a backup regularly or before moving to another computer.</p>
</div></section>

<script>
const TER={"A":[[0,0],[5400001,0.0025],[5650001,0.005],[5950001,0.0075],[6300001,0.01],[6750001,0.0125],[7500001,0.015],[8550001,0.0175],[9650001,0.02],[10050001,0.0225],[10350001,0.025],[10700001,0.03],[11050001,0.035],[11600001,0.04],[12500001,0.05],[13750001,0.06],[15100001,0.07],[16950001,0.08],[19750001,0.09],[24150001,0.1],[26450001,0.11],[28000001,0.12],[30050001,0.13],[32400001,0.14],[35400001,0.15],[39100001,0.16],[43850001,0.17],[47800001,0.18],[51400001,0.19],[56300001,0.2],[62200001,0.21],[68600001,0.22],[77500001,0.23],[89000001,0.24],[103000001,0.25],[125000001,0.26],[157000001,0.27],[206000001,0.28],[337000001,0.29],[454000001,0.3],[550000001,0.31],[695000001,0.32],[910000001,0.33],[1400000001,0.34]],"B":[[0,0],[6200001,0.0025],[6500001,0.005],[6850001,0.0075],[7300001,0.01],[9200001,0.015],[10750001,0.02],[11250001,0.025],[11600001,0.03],[12600001,0.04],[13600001,0.05],[14950001,0.06],[16400001,0.07],[18450001,0.08],[21850001,0.09],[26000001,0.1],[27700001,0.11],[29350001,0.12],[31450001,0.13],[33950001,0.14],[37100001,0.15],[41100001,0.16],[45800001,0.17],[49500001,0.18],[53800001,0.19],[58500001,0.2],[64000001,0.21],[71000001,0.22],[80000001,0.23],[93000001,0.24],[109000001,0.25],[129000001,0.26],[163000001,0.27],[211000001,0.28],[374000001,0.29],[459000001,0.3],[555000001,0.31],[704000001,0.32],[957000001,0.33],[1405000001,0.34]],"C":[[0,0],[6600001,0.0025],[6950001,0.005],[7350001,0.0075],[7800001,0.01],[8850001,0.0125],[9800001,0.015],[10950001,0.0175],[11200001,0.02],[12050001,0.03],[12950001,0.04],[14150001,0.05],[15550001,0.06],[17050001,0.07],[19500001,0.08],[22700001,0.09],[26600001,0.1],[28100001,0.11],[30100001,0.12],[32600001,0.13],[35400001,0.14],[38900001,0.15],[43000001,0.16],[47400001,0.17],[51200001,0.18],[55800001,0.19],[60400001,0.2],[66700001,0.21],[74500001,0.22],[83200001,0.23],[95600001,0.24],[110000001,0.25],[134000001,0.26],[169000001,0.27],[221000001,0.28],[390000001,0.29],[463000001,0.3],[561000001,0.31],[709000001,0.32],[965000001,0.33],[1419000001,0.34]]};
const ST={TK0:'A',TK1:'A',K0:'A',TK2:'B',TK3:'B',K1:'B',K2:'B',K3:'C',KI0:'A',KI1:'B',KI2:'B',KI3:'C'};
const DEF=[[null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null], [null, null, null, null]];
// PURE-START
function compute(p){
 const basic=p.basic+(p.incr||0), fal=basic*p.fal/100, base=basic+fal;
 let H=0,I=0,J=0,K=0,hal=0;
 p.rows.forEach((r,ri)=>{
  const [D,E,F,G]=r; const has=v=>v!==null&&v!==''&&!isNaN(v);
  if(has(F))hal++; if(has(G))hal++;
  r.calc=[null,null,null,null];r.t='';r.h=null;
  if(has(E)||has(G)){const j=has(E)?+E:+G;
   r.t='on';r.h=j;if(j>7){r.calc[0]=1;r.calc[1]=j-8}else r.calc[0]=0}
  else if(has(D)||has(F)){const j=has(D)?+D:+F;r.t='off';r.h=j;
   if(j>7){r.calc[1]=7;r.calc[2]=1;r.calc[3]=j-8}else r.calc[1]=j}
  {const f=p.flags&&p.flags[ri];if(f)r.t=f}
  H+=r.calc[0]||0;I+=r.calc[1]||0;J+=r.calc[2]||0;K+=r.calc[3]||0;
 });
 const eq=[H*1.5,I*2,J*3,K*4], nom=eq.map(h=>base/173*h), lembur=nom.reduce((a,b)=>a+b,0);
 const halAmt=hal*((p.halp/100)*basic/30), acting=p.arate*p.adays, training=p.tdays*(basic/30);
 const bonusPct=p.bonusAmt>0?p.bonusAmt:Math.round(p.bonus/100*(p.bonusBasis!=null?p.bonusBasis:p.basic)/1000)*1000,bonus=bonusPct+p.meu*295000+base*p.thr+basic*p.la;
 const gross=lembur+halAmt+basic+fal+acting+training+bonus;
 const ter=ST[p.st], tbl=TER[ter]; let rate=0;
 for(const [s,r] of tbl){if(gross>=s)rate=r;else break}
 const tax=(p.taxOverride!=null)?p.taxOverride:gross*rate;
 const dedList=[[(p.taxOverride!=null?p.taxLabel:'Tax PPh 21 (TER '+(rate*100).toFixed(2).replace(/\.?0+$/,'')+'%)'),tax],...p.cuts.map(c=>[c.k||'Deduction',c.v]),...p.loans.map(l=>[l.k||'Loan',l.v])];
 const totDed=dedList.reduce((a,b)=>a+b[1],0);
 return {basic,fal,lembur,halAmt,acting,training,bonus,bonusPct,gross,ter,rate,tax,mode:(p.taxOverride!=null?'rec':'ter'),dedList,totDed,net:gross-totDed,H,I,J,K,eq,nom,days:p.rows.map(r=>({t:r.t,h:r.h}))};
}
let TF=[],TR=[];function setTR(a){TR=(a||[]).map(x=>x?x.slice():['','']);document.querySelectorAll('#ts input[data-tr]').forEach(e=>{const q=e.dataset.tr.split(':');e.value=(TR[q[0]]||[])[q[1]]??''})}
const ATT_ON=[1001,1002,1005,1007,1105],ATT_OFF=[2001,2002,2005,2007,2105];
function mapAttendance(src){
 const rows=Array.from({length:31},()=>[null,null,null,null]);let c95=0,c2105=0;const flags=Array(31).fill(''),trs=Array.from({length:31},()=>['','']);
 src.forEach(s=>{
  if(s.m===''||s.m==null)return;
  const d=parseInt(String(s.m).split('/')[0])||0; if(d<1||d>31)return;
  const k=parseInt(s.o)||0, q=parseFloat(s.q), j=isNaN(q)?0:q, r=rows[d-1];
  if(ATT_ON.includes(k))flags[d-1]='on';else if(ATT_OFF.includes(k)&&!flags[d-1])flags[d-1]='off';
  if(k===1001){if(j===9.5){r[3]=7;c95++}else r[3]=j}
  else if(k===2001)r[2]=j;
  else if(k===1002||k===1005||k===1007)r[1]=j;
  else if(k===2002||k===2005||k===2007)r[0]=j;
  else if(k===2105){c2105++;trs[d-1][0]=j>0?j:1}
  else if(k===1105)trs[d-1][1]=j>0?j:1;
  if(s.x&&/\bCTO\b/i.test(s.x)&&flags[d-1]!=='on')flags[d-1]='cto';
 });
 return {rows,c95,c2105,flags,trs};
}
function derivePeriod(src){for(const s of src){const p=String(s.m||'').split('/');if(p.length>=3){const mo=parseInt(p[1]);let y=parseInt(p[2]);if(mo>=1&&mo<=12&&y){if(y<100)y+=2000;return{mo,y}}}}return null}
function monthIdx(s){const m=/^(\d{4})-(\d{2})$/.exec(s||'');return m?(+m[1])*12+(+m[2])-1:null}
function cilTotal(items,pm,j){return items.reduce((a,i)=>{const e=monthIdx(i.m);return a+((pm===null||e===null||e>=pm+j)?i.a:0)},0)}
function finance(p){const cil=cilTotal(p.items,p.pm,0),use=p.use.reduce((a,b)=>a+b,0),cc=cil+use;
 const out=p.extra+cc;return{cil,use,cc,out,left:p.net-out}}
const PTKP={TK0:54000000,TK1:58500000,TK2:63000000,TK3:67500000,K0:58500000,K1:63000000,K2:67500000,K3:72000000,KI0:112500000,KI1:117000000,KI2:121500000,KI3:126000000};
function pph17(pkp){const L=[[60e6,.05],[250e6,.15],[500e6,.25],[5e9,.30],[Infinity,.35]];let prev=0,tax=0;
 for(const[cap,r]of L){const w=Math.min(pkp,cap)-prev;if(w>0)tax+=w*r;prev=cap;if(pkp<=cap)break}return tax}
function annualRecon(st,grossYear,paid){const ptkp=PTKP[st]||0,pkp=Math.max(0,Math.floor((grossYear-ptkp)/1000)*1000),tax=pph17(pkp);return{ptkp,pkp,tax,paid,des:tax-paid}}
// PURE-END
const BLN=['January','February','March','April','May','June','July','August','September','October','November','December'];
const $=id=>document.getElementById(id), rp=n=>(n<0?'-':'')+'Rp '+Math.abs(Math.round(n)).toLocaleString('id-ID'), parse=e=>parseFloat(e.classList.contains('mny')?e.value.replace(/\./g,''):e.value)||0,num=id=>parse($(id));
const ts=$('ts');
ts.innerHTML='<tr><th>Tgl</th><th>Non field<br>during off</th><th>Non field<br>during on</th><th>Working time<br>off day</th><th>Working time</th><th>Training<br>off day</th><th>Training<br>on day</th><th>x1.5</th><th>x2</th><th>x3</th><th>x4</th></tr>'+
DEF.map((r,i)=>'<tr><td>'+(i+1)+'</td>'+r.map((v,k)=>'<td><input type="number" step="any" data-r="'+i+'" data-c="'+k+'" value="'+(v??'')+'"></td>').join('')+'<td><input type="number" step="any" data-tr="'+i+':0"></td><td><input type="number" step="any" data-tr="'+i+':1"></td><td class="c"></td><td class="c"></td><td class="c"></td><td class="c"></td></tr>').join('');
function esc(s){return String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]))}
function cilLine(i){const e=monthIdx(i.m);return '<div class="row"><span>'+esc(i.n||'Installment')+(e!==null?'<small class="until">Until '+BLN[e%12].slice(0,3)+' '+Math.floor(e/12)+'</small>':'')+'</span><span>'+rp(i.a)+'</span></div>'}
function fmtNum(v){const n=Math.round(parseFloat(v));return(isNaN(n)||!n)?'':n.toLocaleString('id-ID')}
function fmt(e){const pos=e.selectionStart,old=e.value,d=old.replace(/\D/g,''),f=d?Number(d).toLocaleString('id-ID'):'';
 if(f!==old){const before=old.slice(0,pos).replace(/\D/g,'').length;e.value=f;let n=0,p=0;while(p<f.length&&n<before){if(/\d/.test(f[p]))n++;p++}e.setSelectionRange(p,p)}}
const RM=matchMedia('(prefers-reduced-motion: reduce)').matches;
function anim(id,v){const el=$(id),from=el._v||0;el._v=v;cancelAnimationFrame(el._r);if(RM||from===v||document.hidden){el.textContent=rp(v);return}
 const t0=performance.now(),step=t=>{const k=Math.min(1,(t-t0)/320),e=1-Math.pow(1-k,3);el.textContent=rp(from+(v-from)*e);if(k<1)el._r=requestAnimationFrame(step);else el.textContent=rp(v)};el._r=requestAnimationFrame(step)}
function setBar(parts,tot){const bar=$('fbar');const ch=[...bar.children];while(ch.length<parts.length){const i=document.createElement('i');i.style.width='0%';bar.appendChild(i);ch.push(i);void i.offsetWidth}while(ch.length>parts.length)ch.pop().remove();parts.forEach((x,k)=>{const i=ch[k];i.style.background=x[2];i.title=x[0];i.style.width=(x[1]/tot*100)+'%'})}
function renderFlow(c,z,p){const sum=a=>a.reduce((s,x)=>s+x.v,0);
 const parts=[['Tax',c.tax,'var(--ctax)'],['Other Deductions',sum(p.cuts),'var(--ccut)'],['Company Loans',sum(p.loans),'var(--cloan)'],['Credit Cards',z.cc,'var(--ccc)'],['Other Expenses',z.out-z.cc,'var(--coth)'],...(num('sav')>0?[['Actual Savings',Math.min(num('sav'),Math.max(z.left,0)),'var(--good)'],['Remaining After Savings',Math.max(z.left-num('sav'),0),'var(--acc)']]:[['Salary Balance',Math.max(z.left,0),'var(--acc)']])].filter(x=>x[1]>0);
 const tot=parts.reduce((s,x)=>s+x[1],0);
 if(!tot){$('fbar').innerHTML='';$('fleg').innerHTML='<span>Enter data to see the salary allocation.</span>';$('fl_sum').textContent='';return}
 setBar(parts,tot);
 $('fleg').innerHTML=parts.map(x=>'<span><u style="background:'+x[2]+'"></u>'+x[0]+' <b>'+rp(x[1])+'</b> <em>'+Math.round(x[1]/tot*100)+'%</em></span>').join('');
 $('fl_sum').textContent=z.left<0?'Expenses exceed net income by '+rp(-z.left):'From gross income of '+rp(c.gross)}
function renderCal(c){const mm=parseInt($('tsm').value),yy=parseInt($('tsy').value),dim=(mm&&yy)?new Date(yy,mm,0).getDate():31;
 $('calbox').style.display=c.days.some(d=>d.t)?'':'none';
 $('cal').innerHTML=c.days.slice(0,dim).map((d,i)=>'<div class="d'+(d.t?' c-'+d.t:'')+'"><small>'+(i+1)+'</small><b>'+(d.t&&d.h!=null?d.h:'')+'</b></div>').join('')}
function stLabel(v){return String(v||'').replace(/^(TK|K)(I?)(\d)$/,(m,a,i,d)=>a+'/'+(i?'I/':'')+d)}
function line(l,v){return '<div class="row"><span>'+esc(l)+'</span><span>'+rp(v)+'</span></div>'}
function tsText(){const m=parseInt($('tsm').value),y=parseInt($('tsy').value);return m?BLN[m-1]+(y?' '+y:''):'-'}
function updatePer(){const m=parseInt($('tsm').value),y=parseInt($('tsy').value);$('per').value=m?BLN[m%12]+(y?' '+(m===12?y+1:y):''):''}
function render(){$('ccl').value='Credit Card';syncModes();updatePer();renderTabs();
 const rows=DEF.map(()=>[null,null,null,null]);
 ts.querySelectorAll('input[data-c]').forEach(e=>{rows[e.dataset.r][e.dataset.c]=e.value===''?null:+e.value});
  ts.querySelectorAll('input[data-tr]').forEach(e=>{const q=e.dataset.tr.split(':');(TR[q[0]]=TR[q[0]]||['',''])[q[1]]=e.value});
 const p={rows,flags:TF,st:$('st').value,basic:num('basic'),incr:effIncr(num('basic'),num('incr'),num('incp'),modeOf('incm','rp')),incfrom:$('incfrom').value,fal:num('fal'),halp:num('halp'),arate:num('arate'),adays:num('adays'),tdays:num('tdays'),bonus:modeOf('bonm','pct')==='pct'?num('bonus'):0,bonusAmt:modeOf('bonm','pct')==='rp'?num('bonr'):0,thr:num('thr'),meu:num('meu'),la:num('la'),cuts:dedData('cuts'),loans:dedData('lns')};
 let c;
 const salaryNow=salaryPeriodFromTimesheet($('tsm').value,$('tsy').value);
 let retro={amount:0,months:[],label:''};
 // Jika kenaikan basic berlaku mulai Juli, gaji Juli masih dihitung memakai basic lama
 // (karena timesheet Juni), sedangkan selisih basic ditambahkan sebagai baris terpisah.
 // Mulai bulan berikutnya basic otomatis menjadi basic baru.
 if(p.incfrom&&p.incr&&salaryNow){const X=+p.incfrom,M=salaryNow.month;
   if(M<X){const oi=p.incr;p.incr=0;c=compute(p);p.incr=oi;retro={amount:0,months:[],label:''}}
   else if(M===X){const r=raiseFirstMonth(p,'Difference '+BLN[M-1],M===1);c=r.c;retro=r.retro}
   else{c=compute(p);retro=retroRange(p.basic+p.incr,X,M-1,salaryNow.year);
    if(retro.amount)retro.label='Difference '+SH[X-1]+(M-1>X?'–'+SH[M-2]:'')}
  }else if(salaryNow&&salaryNow.month===7&&p.incr){
  const r=raiseFirstMonth(p,'Difference '+BLN[salaryNow.index]);c=r.c;retro=r.retro;
 }else{
  c=compute(p);
  retro=retroForApril(p.basic+(p.incr||0));
 }
 if(retro.amount){
  c.retro=retro.amount;
  c.retroLabel=retro.label||'Balance to Employee';
  c.gross+=retro.amount;
  c.tax=null;
  // TER dihitung ulang atas bruto setelah selisih ditambahkan.
  const tbl=TER[c.ter]; let rate=0; for(const [s,r] of tbl){if(c.gross>=s)rate=r;else break}
  c.rate=rate;c.tax=c.gross*rate;c.mode='ter';
  c.dedList[0]=['Tax PPh 21 (TER '+(rate*100).toFixed(2).replace(/\.?0+$/,'')+'%)',c.tax];
  c.totDed=c.dedList.reduce((a,b)=>a+b[1],0);c.net=c.gross-c.totDed;
 }
 const rc=reconFor(c.gross,p.st);
 if(rc){p.taxOverride=rc.des;p.taxLabel=rc.des<0?'December PPh 21 (Overwithheld)':'December PPh 21 (Annual Reconciliation)';c=compute(p)}
 [...ts.rows].slice(1).forEach((tr,i)=>{for(let k=0;k<4;k++)tr.cells[7+k].textContent=rows[i].calc[k]??''});
 $('o_co').textContent=$('co').value||'Company Name';$('o_nama').textContent=$('o_nama2').textContent=$('nama').value||'-';
 if(!$('nama').value)$('o_nama2').textContent='__________';
 $('o_per').textContent=$('per').value;$('o_ts').textContent=tsText();$('o_st').textContent=stLabel(p.st);$('o_ter').textContent=c.mode==='rec'?'Annual Reconciliation':'TER '+c.ter;
 let inc=line('Basic Salary',c.basic)+line('Field Allowance',c.fal)+line('Overtime',c.lembur)+line('Hardship Allowance',c.halAmt);
 if(c.acting)inc+=line('Uprate Acting',c.acting);if(c.training)inc+=line('Training',c.training);if(c.bonus)inc+=line('Bonus / THR / Meugang / Leave Allowance',c.bonus);if(c.retro)inc+=line(c.retroLabel||'Balance to Employee',c.retro);
 $('inc_l').innerHTML=inc;
 $('ded_l').innerHTML=c.dedList.filter((d,i)=>i<1||d[1]).map(d=>line(d[0],d[1])).join('');
 $('t_inc').textContent=rp(c.gross);$('t_ded').textContent=rp(c.totDed);$('net').textContent=rp(c.net);anim('k_g',c.gross);anim('k_t',c.tax);anim('k_n',c.net);
 [c.H,c.I,c.J,c.K].forEach((v,i)=>{$('h'+(i+1)).textContent=v;$('e'+(i+1)).textContent=c.eq[i];$('n'+(i+1)).textContent=rp(c.nom[i])});
 const z=renderFin(c.net);LAST={gross:c.gross,tax:c.tax,net:c.net,left:z.left,retro:c.retro||0,cc:z.cc,oth:z.out-z.cc,loan:p.loans.reduce((a,x)=>a+x.v,0),cut:p.cuts.reduce((a,x)=>a+x.v,0),tgt:num('tgt'),sav:num('sav'),lines:{inc:incList(c),ded:c.dedList.map(d=>[d[0],d[1]])},exl:[[$('ccl').value||'Credit Card',z.cc],...exData().filter(e=>e.a).map(e=>[e.n||'Expense',e.a])]};
 {const tg=num('tgt'),sv=num('sav'),bs=sv>0?sv:z.left,src=sv>0?' (from actual savings).':' (from salary balance).';
 $('tgtbar').style.width=tg>0?Math.max(0,Math.min(100,bs/tg*100))+'%':'0%';
 $('tgtmsg').textContent=tg>0?(bs>=tg?'Target met, '+rp(bs-tg)+' above target'+src:rp(tg-bs)+' short of target'+src):"Enter a target to see this month's progress.";
 $('f_rem').textContent=rp(z.left-sv);$('f_rem').style.color=z.left-sv<0?'var(--bad)':'';
 $('b_sav').innerHTML=sv>0?'<b>Savings</b><span>Actual Savings <i>'+rp(sv)+'</i></span><span>Remaining After Savings <i>'+rp(z.left-sv)+'</i></span>':''}$('incnote').textContent=(modeOf('incm','rp')==='pct'&&p.incr)?'= '+rp(p.incr):'';$('bonnote').textContent=(modeOf('bonm','pct')==='pct'&&c.bonusPct)?'= '+rp(c.bonusPct):'';$('newbasic').textContent=p.incr>0?'New basic salary: '+rp(p.basic+p.incr)+' (up '+rp(p.incr)+')':'';$('hint').style.display=c.gross>0?'none':'';$('retrowarn').textContent=(retro.missing&&retro.missing.length&&retro.amount)?'Sheets for '+retro.missing.join(', ')+' are not available yet, so the increase difference is calculated only from the available sheets.':'';renderYTD();renderRecon(rc);renderFlow(c,z,p);renderCal(c);$('eT').textContent=c.eq.reduce((a,b)=>a+b,0);$('nT').textContent=rp(c.lembur);
}
$('fi').addEventListener('change',e=>{const f=e.target.files[0];if(!f)return;
 if(typeof XLSX==='undefined'){loadXLSX(()=>$('fi').dispatchEvent(new Event('change')));return}
 const rd=new FileReader();rd.onload=ev=>{try{
  const wb=XLSX.read(ev.target.result,{type:'array'}),ws=wb.Sheets[wb.SheetNames.find(n=>{const w=wb.Sheets[n];return w&&[4,5,6,7,8,9,10].some(r=>w['M'+r])})||wb.SheetNames[0]];
  const g=(c,r,raw)=>{const x=ws[c+r];return x?(raw||x.w===undefined?x.v:x.w):''};
  const src=[];for(let r=4;r<=34;r++)src.push({m:g('M',r),o:g('O',r,1),q:g('Q',r,1),x:'ABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('').map(c=>g(c,r)).join(' ')});
  if(!src.some(s=>s.m!==''&&s.m!=null)){alert('No attendance data was found in this file (columns M/O/Q, rows 4-34). The table was not changed.');e.target.value='';return}
  const m=mapAttendance(src),pd=derivePeriod(src);
  if(pd){$('tsm').value=pd.mo;$('tsy').value=pd.y}
  ts.querySelectorAll('input[data-c]').forEach(i=>{const v=m.rows[i.dataset.r][i.dataset.c];i.value=v===null?'':v});
  TF=m.flags;setTR(m.trs);$('adays').value=m.c95;$('tdays').value=m.c2105;
  let del=0;if(pd){const pm2=pd.y*12+pd.mo;document.querySelectorAll('#cil .cr').forEach(r=>{const e=monthIdx(r.querySelector('.cm').value);if(e!==null&&e<pm2){r.remove();del++}})}
  $('savemsg').textContent=del?del+' expired installments were removed automatically. Click Save Data to save the changes.':'';render();
  }catch(err){alert('Failed to read file: '+err.message)}e.target.value=''};rd.readAsArrayBuffer(f)});
function addCil(d){const r=document.createElement('div');r.className='cr';
 r.innerHTML='<input class="cn" placeholder="Installment name"><span class="rp"><input class="mny ca"  placeholder="0" type="text" inputmode="numeric"></span><input class="cm" type="month" placeholder="2027-02"><button class="x" aria-label="Delete row" onclick="this.parentNode.remove();render()">✕</button>';
 if(d){r.querySelector('.cn').value=d.n||'';r.querySelector('.ca').value=fmtNum(d.a);r.querySelector('.cm').value=d.m||''}$('cil').appendChild(r)}
function useData(k){return[...document.querySelectorAll('#use'+k+' .ur')].map(r=>({n:r.querySelector('.un').value,a:parse(r.querySelector('.ua'))}))}
function addUse(k,d){const r=document.createElement('div');r.className='ur';
 r.innerHTML='<input class="un" placeholder="Description"><span class="rp"><input class="mny ua"  placeholder="0" type="text" inputmode="numeric"></span><button class="x" aria-label="Delete row" onclick="this.parentNode.remove();render()">✕</button>';
 if(d){r.querySelector('.un').value=d.n||'';r.querySelector('.ua').value=fmtNum(d.a)}$('use'+k).appendChild(r)}
const TC={'Cicilan emas':'Gold Installment','Cicilan rumah':'Home Installment','Cicilan mobil':'Vehicle Installment','Expense rumah':'Household Expense','Expense bayi':'Child Expense','Kartu kredit (cicilan tetap + pemakaian bulan ini)':'Credit Card (Fixed Installments + Current Usage)'};
const EXD=['Spare','Gold Installment','Home Installment','Vehicle Installment','Expense','Household Expense','Child Expense'];
function addEx(d){const r=document.createElement('div');r.className='er';
 r.innerHTML='<input class="en" placeholder="Description"><span class="rp"><input class="mny ea"  placeholder="0" type="text" inputmode="numeric"></span><button class="x" aria-label="Delete row" onclick="this.parentNode.remove();render()">✕</button>';
 if(d){r.querySelector('.en').value=d.n||'';r.querySelector('.ea').value=fmtNum(d.a)}$('exp').appendChild(r)}
function exData(){return[...document.querySelectorAll('#exp .er')].map(r=>({n:r.querySelector('.en').value,a:parse(r.querySelector('.ea'))}))}
const PH={cuts:'Deduction description (e.g., BPJS)',lns:'Loan description (e.g., vehicle)'};
function addDed(box,d){const r=document.createElement('div');r.className='pr';
 r.innerHTML='<input class="pn" placeholder="'+PH[box]+'"><span class="rp"><input class="mny pa"  placeholder="0" type="text" inputmode="numeric"></span><button class="x" aria-label="Delete row" onclick="this.parentNode.remove();render()">✕</button>';
 if(d){r.querySelector('.pn').value=d.k||'';r.querySelector('.pa').value=fmtNum(d.v)}$(box).appendChild(r)}
function dedData(box){return[...document.querySelectorAll('#'+box+' .pr')].map(r=>({k:r.querySelector('.pn').value,v:parse(r.querySelector('.pa'))}))}
function initFin(){$('cuts').innerHTML='';$('lns').innerHTML='';$('ccl').value='Credit Card (Fixed Installments + Current Usage)';$('exp').innerHTML='';EXD.forEach(n=>addEx({n}));$('cil').innerHTML='';for(let i=0;i<3;i++)addCil();[0,1].forEach(k=>{$('use'+k).innerHTML='';for(let i=0;i<3;i++)addUse(k)})}
function cilData(){return[...document.querySelectorAll('#cil .cr')].map(r=>({n:r.querySelector('.cn').value,a:parse(r.querySelector('.ca')),m:r.querySelector('.cm').value}))}
function useSum(k){return[...document.querySelectorAll('#use'+k+' .ua')].reduce((a,e)=>a+parse(e),0)}
function renderFin(net){const mm=parseInt($('tsm').value),yy=parseInt($('tsy').value),pm=(mm&&yy)?yy*12+mm:null,items=cilData(),use=[useSum(0),useSum(1)];
 const z=finance({net,items,pm,use,extra:exData().reduce((a,e)=>a+e.a,0)});
 $('ut0').textContent=rp(use[0]);$('ut1').textContent=rp(use[1]);
 $('f_net').textContent=rp(net);$('f_cc').textContent=rp(z.cc);$('f_out').textContent=rp(z.out);anim('f_left',z.left);anim('k_s',z.left);
 $('f_left').style.color=$('k_s').style.color=z.left<0?'var(--bad)':'';
 const pv=[0,1,2,3,4,5,6,7].map(j=>cilTotal(items,pm,j)),pmax=Math.max(...pv,1);
 $('proj').innerHTML=pv.map((v,j)=>'<div><span class="pb"><i style="height:'+Math.max(2,Math.round(v/pmax*34))+'px"></i></span><small>'+(pm===null?(j?'+'+j+' mo':'This month'):BLN[(pm+j)%12].slice(0,3)+' '+Math.floor((pm+j)/12))+'</small><b>'+rp(v)+'</b></div>').join('');
 const act=items.filter(i=>(i.a||i.n)&&(pm===null||monthIdx(i.m)===null||monthIdx(i.m)>=pm));
 $('b_co').textContent=$('co').value||'Company Name';$('b_nama').textContent=$('nama').value||'-';$('b_per').textContent=$('per').value||'-';
 $('b_cil').innerHTML=act.length?act.map(cilLine).join(''):'<div class="row"><span>-</span><span></span></div>';
 const cols=act.length>16?3:act.length>8?2:1;$('b_cil').style.columnCount=cols;$('b_cil').style.columnGap='20px';$('b_two').classList.toggle('wide',cols>1);
 let bu='';[0,1].forEach(k=>{if(use[k])bu+=line($('cn'+k).value||'Card '+(k+1),use[k])});
 $('b_use').innerHTML=bu||'<div class="row"><span>-</span><span></span></div>';
 $('b_tc').textContent=rp(z.cil);$('b_tu').textContent=rp(z.use);const ex=[[$('ccl').value||'Credit Card',z.cc],...exData().map(e=>[e.n||'Expense',e.a])];
 $('b_exp').innerHTML=ex.filter(e=>e[1]).map(e=>line(e[0],e[1])).join('')||'<div class="row"><span>-</span><span></span></div>';
 $('b_net').textContent=rp(net);$('b_out').textContent=rp(z.out);$('b_left').textContent=rp(z.left);
 $('pmnote').textContent=pm===null?'Set the timesheet month and year so installments follow the payslip month. For now, all installments are treated as active.':'Installments stay active until the month entered. The first column is the current payslip month.';return z}
const KEEP=['co','nama','tsm','tsy','st','basic','incr','fal','halp','arate','adays','tdays','bonus','thr','meu','la','cn0','cn1','tgt','sav','incfrom','incp','incm','bonr','bonm'],KEY='slipgaji_v1',KEY2='slipgaji_v2';
initFin();
let LAST=null,dirty=false,sumView=false,tabSig='',ST8={active:null,sheets:[]};
const uid=()=>'s'+Date.now().toString(36)+Math.random().toString(36).slice(2,5);
function modeOf(id,d){return $(id).value||d}
function effIncr(b,r,p,m){return m==='pct'?Math.ceil((b||0)*(p||0)/100/1000-1e-9)*1000:(r||0)}
function syncModes(){[['incm','rp','incrw','incpw'],['bonm','pct','bonrw','bonpw']].forEach(([id,d,rw,pw])=>{const m=modeOf(id,d);$(rw).hidden=m!=='rp';$(pw).hidden=m!=='pct';document.querySelectorAll('.seg[data-for="'+id+'"] button').forEach(b=>b.classList.toggle('on',b.dataset.m===m))})}
document.addEventListener('click',e=>{const b=e.target.closest&&e.target.closest('.seg button');if(!b)return;const id=b.parentNode.dataset.for;$(id).value=b.dataset.m;$(id).dispatchEvent(new Event('input',{bubbles:true}))});
function collect(){const o={};KEEP.forEach(i=>o[i]=$(i).classList.contains('mny')?parse($(i)):$(i).value);o.cil=cilData();o.cuts=dedData('cuts');o.lns=dedData('lns');o.ex=exData();o.ccl=$('ccl').value;o.ts=[...ts.querySelectorAll('input[data-c]')].map(e=>e.value);o.use=[useData(0),useData(1)];o.tf=TF.slice();o.tr=TR.slice();o.calc=LAST;return o}
function normSnap(o){o=o||{};const n={...o};
 if(o.incr===undefined&&o.inc!==undefined)n.incr=Math.round((parseFloat(o.basic)||0)*(parseFloat(o.inc)||0)/100);
 n.cuts=o.cuts||[['BPJS','bpjs'],['JHT','jht'],['TKJP','tkjp'],['Deducted','ded'],['Lainnya','sp']].filter(([,k])=>parseFloat(o[k])>0).map(([k,key])=>({k,v:parseFloat(o[key])}));
 n.lns=o.lns||[1,2,3,4].filter(i=>parseFloat(o['l'+i])>0||o['k'+i]).map(i=>({k:o['k'+i]||'Loan '+i,v:parseFloat(o['l'+i])||0}));
 const old={xsp:'Spare',xemas:'Cicilan Emas',xrumah:'Cicilan Rumah',xmobil:'Cicilan Mobil',xexp:'Expense',xexpr:'Expense Rumah',xbayi:'Expense Bayi'};
 n.ex=Array.isArray(o.ex)?o.ex.map(d=>({n:TC[d.n]||d.n,a:d.a})):(Object.keys(old).some(k=>o[k]!==undefined)?Object.keys(old).map(k=>({n:old[k],a:parseFloat(o[k])||0})):null);
 n.ccl=o.ccl?(TC[o.ccl]||o.ccl):'';n.cil=o.cil||[];n.ts=o.ts||[];n.use=o.use||[[],[]];return n}
function resetForm(){TF=[];setTR([]);document.querySelectorAll('.panel input,.panel select,.fin input').forEach(e=>{if(e.type!=='file')e.value=''});initFin();$('fal').value=17;$('halp').value=30;$('st').value='TK0'}
function applySnap(o){if(!o)return;const n=normSnap(o);TF=(n.tf||[]).slice();setTR(n.tr);
 KEEP.forEach(i=>{if(n[i]!==undefined)$(i).value=$(i).classList.contains('mny')?fmtNum(n[i]):n[i]});
 if(n.ccl)$('ccl').value=n.ccl;
 n.cuts.forEach(d=>addDed('cuts',d));n.lns.forEach(d=>addDed('lns',d));
 if(n.ex){$('exp').innerHTML='';n.ex.forEach(d=>addEx(d))}
 if(n.cil.length){$('cil').innerHTML='';n.cil.forEach(d=>addCil(d))}
 if(n.ts.length)ts.querySelectorAll('input[data-c]').forEach((e,i)=>{e.value=n.ts[i]??''});
 [0,1].forEach(k=>{if(n.use[k]&&n.use[k].length){$('use'+k).innerHTML='';n.use[k].forEach(d=>addUse(k,d))}})}
const cur=()=>ST8.sheets.find(s=>s.id===ST8.active);
function stash(){const s=cur();if(s)s.data=collect()}
function persist(){try{localStorage.setItem(KEY2,JSON.stringify(ST8));return true}catch(e){return false}}
function save(){stash();return persist()}
function saveData(){const m=$('savemsg'),ok=save();if(ok){dirty=false;bkCheck()}m.textContent=ok?'✓ All sheets saved. They will load automatically the next time this file is opened.':'Save failed (browser storage is blocked).';m.style.color=ok?'var(--good)':'var(--bad)'}
function sheetLabel(s,i){if(s.name)return s.name;let mm,yy;if(s.id===ST8.active){mm=parseInt($('tsm').value);yy=parseInt($('tsy').value)}else{mm=parseInt(s.data&&s.data.tsm);yy=parseInt(s.data&&s.data.tsy)}
 return mm?BLN[mm%12].slice(0,3)+(yy?' '+(mm===12?yy+1:yy):''):'Sheet '+(i+1)}
function renderTabs(){const h='<button class="tab tabsum'+(sumView?' on':'')+'" onclick="showSummary()">Dashboard</button>'+
 ST8.sheets.map((s,i)=>{const on=!sumView&&s.id===ST8.active;return'<button class="tab'+(on?' on':'')+'" data-id="'+s.id+'">'+esc(sheetLabel(s,i))+(on?'<span class="tx" data-ren="'+s.id+'" title="Rename sheet">✎</span><span class="tx" data-del="'+s.id+'" title="Delete sheet">✕</span>':'')+'</button>'}).join('')+
 '<button class="tab add" onclick="addSheet()" title="Copy fixed data, clear monthly data, month +1">+ New Sheet</button>';
 if(h!==tabSig&&window.tabsBuild){tabSig=h;tabsBuild(h)}}
function hideSummary(){sumView=false;document.body.classList.remove('sumv')}
function switchTo(id){if(id===ST8.active){if(sumView){hideSummary();renderTabs()}return}
 stash();ST8.active=id;hideSummary();resetForm();applySnap(cur().data);
 $('savemsg').textContent=dirty?'There are unsaved changes (Ctrl + S).':'';render();renderTabs();window.scrollTo(0,0)}
function addSheet(){stash();const base=collect(),d={...base};
 d.ts=[];d.tf=[];d.tr=[];['adays','tdays','bonus','bonr','thr','meu','la','sav'].forEach(k=>d[k]='');d.use=[[],[]];d.calc=null;
 const mm=parseInt(base.tsm),yy=parseInt(base.tsy);
 if(mm){d.tsm=String(mm%12+1);if(yy)d.tsy=String(mm===12?yy+1:yy)}
 // Jika sheet sebelumnya memiliki kenaikan basic (%), bulan berikutnya otomatis
 // memakai basic baru dan persentase kenaikannya di-reset agar tidak terhitung dua kali.
 const prevBasic=parseFloat(base.basic)||0, prevInc=effIncr(prevBasic,parseFloat(base.incr)||0,parseFloat(base.incp)||0,base.incm||'rp');
 if(prevBasic&&prevInc&&!(base.incfrom&&((parseInt(d.tsm)%12)+1)<+base.incfrom)){d.basic=prevBasic+prevInc;d.incr=0;d.incp='';d.incfrom=''}
 const m2=parseInt(d.tsm),y2=parseInt(d.tsy),pm=(m2&&y2)?y2*12+m2:null;
 d.cil=(base.cil||[]).filter(i=>{const e=monthIdx(i.m);return pm===null||e===null||e>=pm});
 const id=uid();ST8.sheets.push({id,name:'',data:d});dirty=true;switchTo(id)}
async function renameSheet(id){const s=ST8.sheets.find(x=>x.id===id);if(!s)return;const v=await askText('Sheet name (leave empty to follow the salary period automatically):',s.name||'');if(v===null)return;s.name=v.trim();dirty=true;$('savemsg').textContent='There are unsaved changes (Ctrl + S).';tabSig='';renderTabs()}
async function deleteSheet(id){const i=ST8.sheets.findIndex(s=>s.id===id);if(i<0)return;if(ST8.sheets.length<2){alert('At least one sheet is required.');return}
 if(!(await ask('Delete sheet "'+sheetLabel(ST8.sheets[i],i)+'"? Its contents will be lost after you save.')))return;
 const was=id===ST8.active;ST8.sheets.splice(i,1);
 if(was){ST8.active=ST8.sheets[Math.min(i,ST8.sheets.length-1)].id;resetForm();applySnap(cur().data);render()}
 dirty=true;$('savemsg').textContent='There are unsaved changes (Ctrl + S).';tabSig='';renderTabs();if(sumView)renderSummary()}
function pFromSnap(n){const g=k=>parseFloat(n[k])||0;
 const rows=Array.from({length:31},(_,i)=>[0,1,2,3].map(k=>{const v=n.ts[i*4+k];return(v===''||v==null)?null:+v}));
 return{rows,flags:n.tf||[],st:n.st||'TK0',basic:g('basic'),incr:effIncr(g('basic'),g('incr'),g('incp'),n.incm||'rp'),fal:g('fal'),halp:g('halp'),arate:g('arate'),adays:g('adays'),tdays:g('tdays'),bonus:(n.bonm||'pct')==='pct'?g('bonus'):0,bonusAmt:(n.bonm||'pct')==='rp'?g('bonr'):0,thr:g('thr'),meu:g('meu'),la:g('la'),cuts:n.cuts,loans:n.lns}}

function salaryPeriodFromTimesheet(mm,yy){
 const m=parseInt(mm),y=parseInt(yy);
 if(!(m>=1&&m<=12&&y))return null;
 const sm=m===12?1:m+1, sy=m===12?y+1:y;
 return{month:sm,year:sy,index:sm-1,label:BLN[sm-1]+' '+sy};
}
function raiseFirstMonth(p,label,withLA){const o=compute({...p,incr:0}),nw=compute(p),dB=nw.basic-o.basic;return{c:o,retro:{amount:dB+(nw.fal-o.fal)+(withLA?dB*(p.la||0):0),months:[],label}}}
function retroRange(newBasic,from,to,year){let amount=0;const months=[],seen=new Set();
 entries().forEach(e=>{if(e.live||e.pm===null||!e.calc||e.year!==year)return;const mo=e.mon+1;if(mo<from||mo>to)return;seen.add(mo);
  const sh=ST8.sheets.find(x=>x.id===e.id);if(!sh||!sh.data)return;const n=normSnap(sh.data),oldBasic=parseFloat(n.basic)||0;if(!oldBasic||newBasic<=oldBasic)return;
  const oldC=compute(pFromSnap(n)),np=pFromSnap(n);np.basic=newBasic;np.bonusBasis=oldBasic;const newC=compute(np);
  const dB=newC.basic-oldC.basic,diff=mo===from?dB+(newC.fal-oldC.fal)+(mo===1?dB*(np.la||0):0):(newC.basic-oldC.basic)+(newC.fal-oldC.fal)+(newC.lembur-oldC.lembur)+(newC.halAmt-oldC.halAmt)+(newC.acting-oldC.acting)+(newC.training-oldC.training)+(newC.bonus-oldC.bonus);
  if(diff){amount+=diff;months.push({label:e.label,amount:diff})}});
 const missing=[];for(let m=from;m<=to;m++)if(!seen.has(m))missing.push(BLN[m-1]);return{amount,months,missing}}
function retroForApril(nb){const a=salaryPeriodFromTimesheet($('tsm').value,$('tsy').value);if(!a||a.month!==4||!nb)return{amount:0,months:[]};return retroRange(nb,1,3,a.year)}
function metrics(d){const n=normSnap(d),c=compute(pFromSnap(n)),mm=parseInt(n.tsm),yy=parseInt(n.tsy),pm=(mm&&yy)?yy*12+mm:null;
 const items=n.cil.map(i=>({n:i.n,a:+i.a||0,m:i.m})),use=[0,1].map(k=>(n.use[k]||[]).reduce((s,x)=>s+(+x.a||0),0)),extra=(n.ex||[]).reduce((s,x)=>s+(+x.a||0),0);
 const z=finance({net:c.net,items,pm,use,extra});return{gross:c.gross,tax:c.tax,ded:c.totDed,net:c.net,cc:z.cc,other:extra,left:z.left,retro:c.retro||0,loan:n.lns.reduce((a,x)=>a+(+x.v||0),0),cut:n.cuts.reduce((a,x)=>a+(+x.v||0),0)}}
const SH=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
function entries(){return ST8.sheets.map((s,i)=>{const live=s.id===ST8.active;let mm,yy,calc;
 if(live){mm=parseInt($('tsm').value);yy=parseInt($('tsy').value);calc=LAST}
 else{const d=s.data||{};mm=parseInt(d.tsm);yy=parseInt(d.tsy);calc=s.data?{...metrics(d),...(d.calc||{})}:null}
 const pm=(mm&&yy)?yy*12+mm:null;return{id:s.id,label:sheetLabel(s,i),pm,mon:pm===null?null:pm%12,year:pm===null?null:Math.floor(pm/12),calc,live}})}
function reconFor(grossDec,st){const mm=parseInt($('tsm').value),yy=parseInt($('tsy').value);if(!(mm&&yy))return null;const pm=yy*12+mm;if(pm%12!==11)return null;
 const Y=Math.floor(pm/12),have=new Set();let g=0,paid=0;
 entries().forEach(e=>{if(!e.live&&e.pm!==null&&e.year===Y&&e.mon<11&&e.calc){g+=e.calc.gross;paid+=e.calc.tax;have.add(e.mon)}});
 const missing=[];for(let m=0;m<11;m++)if(!have.has(m))missing.push(BLN[m]);
 return{...annualRecon(st,g+grossDec,paid),year:Y,grossYear:g+grossDec,missing}}
function ytdFor(){const mm=parseInt($('tsm').value),yy=parseInt($('tsy').value);if(!(mm&&yy)||!LAST)return null;
 const pm=yy*12+mm,Y=Math.floor(pm/12),m=pm%12,s={gross:LAST.gross,tax:LAST.tax,net:LAST.net,left:LAST.left};
 entries().forEach(e=>{if(!e.live&&e.pm!==null&&e.year===Y&&e.mon<m&&e.calc)['gross','tax','net','left'].forEach(k=>s[k]+=e.calc[k]||0)});
 s.lab=(m===0?SH[0]:SH[0]+'–'+SH[m])+' '+Y;return s}
function renderYTD(){const y=ytdFor();
 if(!y){['y_g','y_t','y_n','y_s','ytdl','b_ytd'].forEach(i=>$(i).textContent='');return}
 [['y_g','gross'],['y_t','tax'],['y_n','net'],['y_s','left']].forEach(([i,k])=>$(i).textContent='Cumulative '+y.lab+': '+rp(y[k]));
 const it=(l,v)=>'<span>'+l+' <i>'+rp(v)+'</i></span>';
 $('ytdl').innerHTML='<b>Cumulative '+y.lab+'</b>'+it('Gross Income',y.gross)+it('PPh 21',y.tax)+it('Net Income',y.net);
 $('b_ytd').innerHTML='<b>Cumulative '+y.lab+'</b>'+it('Net Income',y.net)+it('Salary Balance',y.left)}
function renderRecon(rc){const el=$('recon');if(!rc){el.innerHTML='';return}
 const r=(l,v,b)=>'<div class="row"'+(b?' style="font-weight:600"':'')+'><span>'+l+'</span><span>'+rp(v)+'</span></div>';
 el.innerHTML='<div class="calh">Annual PPh 21 Reconciliation '+rc.year+'</div><div class="rg"><div>'+r('Annual Gross Income',rc.grossYear)+r('PTKP ('+stLabel($('st').value)+')',rc.ptkp)+r('Taxable Income (Rounded to Thousands)',rc.pkp)+'</div><div>'+
  r('Annual PPh 21 Payable',rc.tax)+r('PPh 21 Withheld from January to November',rc.paid)+r(rc.des<0?'December PPh 21 (Overwithheld)':'December PPh 21',rc.des,1)+'</div></div>'+
  (rc.missing.length?'<div class="warn">Sheet '+rc.missing.join(', ')+' are not available yet, so the reconciliation is incomplete.</div>':'')}
function showSummary(){showSaveFolder();stash();sumView=true;document.body.classList.add('sumv');renderSummary();tabSig='';renderTabs();window.scrollTo(0,0)}
let anaKey=null,SUMROWS=[];
const fm=v=>(v/1e6).toLocaleString('id-ID',{maximumFractionDigits:1})+' jt';
function stOf(r){return r.live?$('st').value:((ST8.sheets.find(s=>s.id===r.id).data||{}).st||'TK0')}
function trendSVG(rows,tg){const W=760,H=230,L=52,R2=14,T=14,B=30,pw=W-L-R2,ph=H-T-B,vals=rows.flatMap(r=>[r.calc.net,r.calc.left,r.calc.sav||0]).concat(tg>0?[tg]:[]),mx=Math.max(...vals,1),mn=Math.min(...vals,0),sp=(mx-mn)||1;
 const X=m=>L+pw*(m+.5)/12,Y=v=>T+ph*(1-(v-mn)/sp),tx='style="font:11px var(--font);fill:var(--mut)"';
 let s='<svg viewBox="0 0 '+W+' '+H+'" role="img" aria-label="Net Income and Salary Balance trend by month">';
 for(let i=0;i<=4;i++){const v=mn+sp*i/4,y=Y(v);s+='<line x1="'+L+'" x2="'+(W-R2)+'" y1="'+y+'" y2="'+y+'" style="stroke:var(--line)"/><text x="'+(L-8)+'" y="'+(y+4)+'" text-anchor="end" '+tx+'>'+fm(v)+'</text>'}
 if(tg>0)s+='<line x1="'+L+'" x2="'+(W-R2)+'" y1="'+Y(tg)+'" y2="'+Y(tg)+'" style="stroke:var(--warn);stroke-dasharray:5 4"/><text x="'+(W-R2)+'" y="'+(Y(tg)-5)+'" text-anchor="end" style="font:11px var(--font);fill:var(--warn)">Target</text>';
 SH.forEach((m,i)=>{s+='<text x="'+X(i)+'" y="'+(H-8)+'" text-anchor="middle" '+tx+'>'+m+'</text>'});
 [['net','var(--cnet)','Nett '],['left','var(--acc)','Salary Balance ']].concat(rows.some(r=>r.calc.sav>0)?[['sav','var(--good)','Actual Savings ']]:[]).forEach(([k,c,l])=>{
  s+='<polyline points="'+rows.map(r=>X(r.mon)+','+Y(r.calc[k])).join(' ')+'" style="fill:none;stroke:'+c+';stroke-width:2"/>';
  rows.forEach(r=>{s+='<circle cx="'+X(r.mon)+'" cy="'+Y(r.calc[k])+'" r="4" data-id="'+r.id+'" style="fill:'+c+';cursor:pointer"><title>'+esc(r.label)+': '+l+rp(r.calc[k])+'</title></circle>'})});
 return s+'</svg>'}
function renderAnalysis(rows){const n=rows.length,S=k=>rows.reduce((a,r)=>a+(r.calc[k]||0),0),pc=(a,b)=>b>0?Math.round(a/b*1000)/10:0;
 const T={gross:S('gross'),tax:S('tax'),net:S('net'),left:S('left'),cc:S('cc'),oth:S('oth'),loan:S('loan'),cut:S('cut')},sav=pc(T.left,T.net),etr=pc(T.tax,T.gross),debt=pc(T.loan+T.cc,T.net);const SV=S('sav'),RM=T.left-SV;
 const nn=n<12?'Estimated from a '+n+'-month pattern':'Full year',savBlock=SV>0?'<div class="ah">Actual Savings</div><div class="acards a4">'+[['Total Actual Savings',rp(SV),'Average '+rp(SV/n)+' per month',1],['Remaining After Savings',rp(RM),'Salary balance less actual savings'],['Projected Savings, Full Year',rp(SV/n*12),nn],['Projected Remaining, Full Year',rp(RM/n*12),nn]].map(c=>'<div'+(c[3]?' class="hl"':'')+'><small>'+c[0]+'</small><b>'+c[1]+'</b><em>'+c[2]+'</em></div>').join('')+'</div>':'<p class="sumnote">Enter Actual Monthly Savings on each sheet to view the annual savings total and the remaining balance after savings.</p>';
 const cards=[['Total Gross Income',rp(T.gross),'Average '+rp(T.gross/n)+' per month'],['Total Net Income',rp(T.net),'Average '+rp(T.net/n)+' per month'],['Total Salary Balance',rp(T.left),'Salary balance is '+sav+'% of net income',1],['Effective Tax Rate',etr+'%',rp(T.tax)+' of gross income'],['Debt Ratio',debt+'%','Loans and credit cards as a share of net income']];
 const seg=[['Tax',T.tax,'var(--ctax)'],['Other Deductions',T.cut,'var(--ccut)'],['Company Loans',T.loan,'var(--cloan)'],['Credit Cards',T.cc,'var(--ccc)'],['Other Expenses',T.oth,'var(--coth)'],...(SV>0?[['Actual Savings',Math.min(SV,Math.max(T.left,0)),'var(--good)'],['Remaining After Savings',Math.max(T.left-SV,0),'var(--acc)']]:[['Salary Balance',Math.max(T.left,0),'var(--acc)']])].filter(x=>x[1]>0),tot=seg.reduce((a,x)=>a+x[1],0)||1;
 const ins=[],tgs=rows.filter(r=>r.calc.tgt>0),tg=tgs.length?tgs[tgs.length-1].calc.tgt:0;
 if(n>1){const hi=rows.reduce((a,r)=>r.calc.left>a.calc.left?r:a),lo=rows.reduce((a,r)=>r.calc.left<a.calc.left?r:a);ins.push('The highest salary balance was in <b>'+esc(hi.label)+'</b> ('+rp(hi.calc.left)+'); the lowest was in <b>'+esc(lo.label)+'</b> ('+rp(lo.calc.left)+').')}
 ins.push('The average salary balance is <b>'+rp(T.left/n)+'</b> per month, or '+sav+'% of net income. '+(sav>=20?'This is generally considered healthy.':'A common benchmark is 20% or more.'));
 ins.push('Loans and credit cards use <b>'+debt+'%</b> of net income.'+(debt>35?' A ratio above approximately 35% is generally considered high.':''));
 if(SV>0){ins.push('Total actual savings reached <b>'+rp(SV)+'</b> over '+n+' months, averaging '+rp(SV/n)+' per month. The remaining balance after savings is <b>'+rp(RM)+'</b>.');if(n<12)ins.push('If this pattern continues, projected annual savings are <b>'+rp(SV/n*12)+'</b>, with approximately '+rp(RM/n*12)+' remaining after savings.')}
 if(tg>0){const bsr=r=>SV>0?(r.calc.sav||0):r.calc.left,hit=tgs.filter(r=>bsr(r)>=r.calc.tgt).length;ins.push('The <b>'+rp(tg)+'</b> monthly savings target was met in <b>'+hit+' of '+tgs.length+'</b> months.');
  if(n<12){const P=(SV>0?SV:T.left)/n*12,at=tg*12;ins.push('Based on this pattern, projected annual '+(SV>0?'actual savings':'salary balance')+' are <b>'+rp(P)+'</b> (annual net income is approximately '+rp(T.net/n*12)+'), '+(P>=at?'exceeding the annual target of '+rp(at)+'.':'short of the annual target of '+rp(at)+' by '+rp(at-P)+'.'))}}
 if(n<12&&!(tg>0))ins.push('If this pattern continues, the projected annual salary balance is approximately <b>'+rp(T.left/n*12)+'</b>, while annual net income is approximately '+rp(T.net/n*12)+'.');
 const jn=rows.filter(r=>r.mon<11);
 if(jn.length&&!rows.some(r=>r.mon===11)){const ag=jn.reduce((a,r)=>a+r.calc.gross,0)/jn.length,at=jn.reduce((a,r)=>a+r.calc.tax,0)/jn.length,gap=11-jn.length,
  rc=annualRecon(stOf(rows[rows.length-1]),jn.reduce((a,r)=>a+r.calc.gross,0)+ag*gap+ag,jn.reduce((a,r)=>a+r.calc.tax,0)+at*gap);
  ins.push('Estimated December PPh 21: <b>'+(rc.des>=0?rp(rc.des)+'</b> needs to be prepared.':rp(-rc.des)+'</b> was overwithheld.')+' This assumes that unavailable months match the average of the available months, excluding THR or special bonuses.')}
 return'<div class="acards">'+cards.map(c=>'<div'+(c[3]?' class="hl"':'')+'><small>'+c[0]+'</small><b>'+c[1]+'</b><em>'+c[2]+'</em></div>').join('')+'</div>'+savBlock+
 (tg>0?'<div class="ah">Annual Savings Target</div><div class="tbar big"><i style="width:'+Math.max(0,Math.min(100,(SV>0?SV:T.left)/(tg*12)*100))+'%"></i></div><div class="tleg"><span>'+rp(SV>0?SV:T.left)+(SV>0?' actual savings':' salary balance')+' of target '+rp(tg*12)+' ('+Math.round((SV>0?SV:T.left)/(tg*12)*100)+'%)</span></div>':'')+'<div class="ah">Annual Salary Allocation</div><div class="fbar">'+seg.map(x=>'<i style="width:'+x[1]/tot*100+'%;background:'+x[2]+'" title="'+x[0]+'"></i>').join('')+'</div>'+
 '<div class="fleg">'+seg.map(x=>'<span><u style="background:'+x[2]+'"></u>'+x[0]+' <b>'+rp(x[1])+'</b> <em>'+Math.round(x[1]/tot*100)+'%</em></span>').join('')+'</div>'+
 '<div class="agrid"><div><div class="ah">Monthly Trend</div><div class="tleg"><span><u style="background:var(--cnet)"></u>Nett</span><span><u style="background:var(--acc)"></u>Salary Balance</span>'+(rows.some(r=>r.calc.sav>0)?'<span><u style="background:var(--good)"></u>Actual Savings</span>':'')+(tg>0?'<span><u style="background:var(--warn)"></u>Target</span>':'')+'</div>'+trendSVG(rows,tg)+'</div><div><div class="ah">Automatic Insights</div><ul class="ins">'+ins.map(i=>'<li>'+i+'</li>').join('')+'</ul></div></div>'}
function incList(c){const a=[['Basic Salary',c.basic],['Field Allowance',c.fal],['Overtime',c.lembur],['Hardship Allowance',c.halAmt]];if(c.acting)a.push(['Uprate Acting',c.acting]);if(c.training)a.push(['Training',c.training]);if(c.bonus)a.push(['Bonus / THR / Meugang / Leave Allowance',c.bonus]);if(c.retro)a.push([c.retroLabel||'Balance to Employee',c.retro]);return a}
function xlsxBook(){const R=SUMROWS,KS=['gross','tax','net','left','cc','loan','cut','oth','sav','rem'],r0=v=>Math.round(v||0),used=new Set();
 const sums=KS.map(k=>R.reduce((a,r)=>a+r0(r.calc[k]),0)),sheets=[];
 sheets.push({n:'Dashboard',a:[['Period','Gross Income','Tax','Net Income','Salary Balance','Credit Cards','Company Loans','Other Deductions','Other Expenses','Actual Savings','After Savings'],...R.map(r=>[r.label,...KS.map(k=>r0(r.calc[k]))]),['Total',...sums]]});
 R.forEach(r=>{const d=(ST8.sheets.find(s=>s.id===r.id)||{}).data||{},c=r.calc,L=c.lines,sum=a=>a.reduce((s,x)=>s+r0(x[1]),0);
  const a=[['Payslip',r.label],['Name',d.nama||'-'],['Tax Status',stLabel(d.st)],[]];
  if(L){a.push(['Income',''],...L.inc.map(x=>[x[0],r0(x[1])]),['Total Income',r0(c.gross)],[],['Deductions',''],...L.ded.map(x=>[x[0],r0(x[1])]),['Total Deductions',sum(L.ded)])}
  else a.push(['Total Income',r0(c.gross)],['PPh 21 Tax',r0(c.tax)]);
  a.push(['Net Income',r0(c.net)],[]);
  if(c.exl&&c.exl.length)a.push(['Expenses',''],...c.exl.map(x=>[x[0],r0(x[1])]),['Total Expenses',sum(c.exl)]);
  a.push(['Salary Balance',r0(c.left)]);if(c.sav>0)a.push(['Actual Savings',r0(c.sav)],['Remaining After Savings',r0(c.rem)]);
  let n=r.label.replace(/[\\\/\?\*\[\]:]/g,'').slice(0,28)||'Sheet',k=2,b=n;while(used.has(b.toLowerCase()))b=n+' '+k++;used.add(b.toLowerCase());sheets.push({n:b,a})});
 return sheets}
function exportXLSX(){if(typeof XLSX==='undefined'){loadXLSX(exportXLSX);return}
 stash();renderSummary();if(!SUMROWS.length)return;const wb=XLSX.utils.book_new();
 xlsxBook().forEach(s=>{const ws=XLSX.utils.aoa_to_sheet(s.a);Object.keys(ws).forEach(k=>{if(k[0]!=='!'&&ws[k].t==='n')ws[k].z='#,##0'});ws['!cols']=[{wch:38},{wch:18},{wch:16},{wch:16},{wch:16},{wch:16},{wch:16},{wch:16},{wch:18},{wch:16},{wch:16}];XLSX.utils.book_append_sheet(wb,ws,s.n)});
 const nm='Salary Calculation '+(anaKey==='-'?'No Period':anaKey)+'.xlsx',mt='application/vnd.openxmlformats-officedocument.spreadsheetml.sheet';
 if(XLSX.write)saveFile(new Blob([XLSX.write(wb,{bookType:'xlsx',type:'array'})],{type:mt}),nm,'Excel workbook',mt,'.xlsx');else XLSX.writeFile(wb,nm)}
function csvText(){const f=v=>Math.round(v||0);return['Period','Gross Income','Tax','Net Income','Salary Balance','Credit Cards','Company Loans','Other Deductions','Other Expenses','Actual Savings','After Savings'].join(';')+'\n'+
 SUMROWS.map(r=>['"'+r.label.replace(/"/g,'""')+'"',...['gross','tax','net','left','cc','loan','cut','oth','sav','rem'].map(k=>f(r.calc[k]))].join(';')).join('\n')}
function exportCSV(){stash();renderSummary();saveFile(new Blob(['\ufeff'+csvText()],{type:'text/csv'}),'Salary Calculation Summary '+(anaKey==='-'?'No Period':anaKey)+'.csv','CSV file','text/csv','.csv')}
function fold(){document.querySelectorAll('.panel h3').forEach(h=>{const d=document.createElement('details'),s=document.createElement('summary');d.open=true;s.className='sh';s.textContent=h.textContent;d.appendChild(s);
 let n=h.nextElementSibling;while(n&&n.tagName!=='H3'&&!n.classList.contains('note')){const x=n.nextElementSibling;d.appendChild(n);n=x}h.replaceWith(d)})}
function renderSummary(){
 const E=entries().map(e=>({...e,calc:(c=>({...c,sav:c.sav||0,rem:(c.left||0)-(c.sav||0)}))(e.calc||{gross:0,tax:0,net:0,left:0})})),G={};
 E.forEach(e=>{const k=e.pm===null?'-':e.year;(G[k]=G[k]||[]).push(e)});
 const keys=Object.keys(G).sort((a,b)=>a==='-'?1:b==='-'?-1:a-b);keys.forEach(k=>G[k].sort((a,b)=>(a.mon||0)-(b.mon||0)));
 if(!keys.includes(anaKey)){const a=E.find(e=>e.live),ak=a&&a.pm!==null?String(a.year):null;anaKey=ak&&keys.includes(ak)?ak:keys[keys.length-1]}
 $('sumyears').innerHTML=keys.map(k=>'<button class="pill'+(k===anaKey?' on':'')+'" data-y="'+k+'">'+(k==='-'?'No Period':'Year '+k)+'</button>').join('');
 SUMROWS=G[anaKey]||[];$('ana').innerHTML=anaKey!=='-'&&SUMROWS.length?renderAnalysis(SUMROWS):'';
 const ord=keys.flatMap(k=>G[k]),max=Math.max(...ord.map(r=>Math.max(r.calc.net,r.calc.left,0)),1),H=v=>Math.max(2,Math.round(Math.max(v,0)/max*120)),KS=['gross','tax','net','left','sav','rem'];
  $('sumtables').innerHTML=keys.filter(k=>k===anaKey).map(k=>{const rows=G[k],dated=k!=='-',n=rows.length,S=x=>rows.reduce((a,r)=>a+(r.calc[x]||0),0);
  const body=rows.map(r=>'<tr data-id="'+r.id+'"><td>'+esc(r.label)+'</td>'+KS.map(x=>'<td>'+rp(r.calc[x])+'</td>').join('')+KS.map((x,i)=>'<td'+(i===0?' class="ytd"':'')+'>'+(dated?rp(rows.filter(o=>o.mon<r.mon||o===r).reduce((a,o)=>a+(o.calc[x]||0),0)):'-')+'</td>').join('')+'</tr>').join('');
  const fr=(l,f)=>'<tr><td>'+l+'</td>'+KS.map(x=>'<td>'+rp(f(S(x)))+'</td>').join('')+'<td class="ytd" colspan="6"></td></tr>';
  let note='';if(dated){const have=new Set(rows.map(r=>r.mon)),mx=Math.max(...rows.map(r=>r.mon)),miss=[];for(let m=0;m<mx;m++)if(!have.has(m))miss.push(BLN[m]);
   if(miss.length)note+='<p class="sumnote">No sheet exists yet for '+miss.join(', ')+', so the cumulative figures are incomplete.</p>';
   if(have.has(3))note+='<p class="sumnote">April: the January–March increase difference is added to April as a "Balance to Employee" line. January (December timesheet) calculates only the difference in basic salary, field allowance, and leave allowance. February and March calculate all components.</p>';
   if(have.has(6))note+='<p class="sumnote">July: the increase affects only basic salary and field allowance. Full calculation using the new basic salary starts from the July timesheet (August payslip).</p>';
   if(have.has(11))note+='<p class="sumnote">December tax uses the annual PPh 21 reconciliation under Article 17. January to November use TER.</p>'}
  return'<h4 class="yh">'+(dated?'Year '+k:'No Period (set the timesheet month and year)')+'</h4><div class="sumscroll"><table class="sumtab"><thead><tr><th rowspan="2">Period</th><th colspan="6">Current Month</th><th colspan="6" class="ytd">Cumulative (January to Current Month)</th></tr><tr><th>Gross Income</th><th>Tax</th><th>Net Income</th><th>Salary Balance</th><th>Actual Savings</th><th>After Savings</th><th class="ytd">Gross Income</th><th>Tax</th><th>Net Income</th><th>Salary Balance</th><th>Actual Savings</th><th>After Savings</th></tr></thead><tbody>'+body+'</tbody><tfoot>'+fr('Total',x=>x)+fr('Average',x=>x/n)+'</tfoot></table></div>'+note}).join('')}
const KEYBK='slipgaji_bk',KEYSN='slipgaji_bksn';
function bkCheck(){let last=0,sn=0;try{last=+localStorage.getItem(KEYBK)||0;sn=+localStorage.getItem(KEYSN)||0}catch(e){}
 const has=ST8.sheets.some(s=>s.data&&s.data.calc&&s.data.calc.gross>0),now=Date.now(),days=last?Math.floor((now-last)/864e5):0,due=has&&(!last||days>=30)&&now-sn>7*864e5;
 $('bkbar').style.display=due?'':'none';if(due)$('bktxt').textContent=last?'It has been '+days+' days since the last backup.':'No backup has been downloaded yet.'}
function snoozeBk(){try{localStorage.setItem(KEYSN,String(Date.now()))}catch(e){}bkCheck()}
function idb(m,v){return new Promise((res,rej)=>{const r=indexedDB.open('salcalc',1);r.onupgradeneeded=()=>r.result.createObjectStore('kv');
 r.onsuccess=()=>{const st=r.result.transaction('kv',m==='get'?'readonly':'readwrite').objectStore('kv'),q=m==='get'?st.get('dir'):st.put(v,'dir');q.onsuccess=()=>res(q.result);q.onerror=()=>rej(q.error)};r.onerror=()=>rej(r.error)})}
async function saveFile(blob,name,desc,mime,ext){
 if(window.showSaveFilePicker){
  let dir=null;try{dir=await idb('get')}catch(e){}
  const opt=s=>({id:'salcalc',startIn:s,suggestedName:name,types:[{description:desc,accept:{[mime]:[ext]}}]});
  for(const s of(dir?[dir,'documents']:['documents'])){
   try{const h=await window.showSaveFilePicker(opt(s));const w=await h.createWritable();await w.write(blob);await w.close();return true}
   catch(e){if(e&&e.name==='AbortError')return false}
  }
 }
 const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;a.style.display='none';document.body.appendChild(a);a.click();setTimeout(()=>{a.remove();URL.revokeObjectURL(a.href)},4000);return true}
async function setSaveFolder(){if(!window.showDirectoryPicker){alert('This browser does not support selecting a default folder. Use Chrome or Edge.');return}
 try{const h=await window.showDirectoryPicker({id:'salcalc',mode:'readwrite',startIn:'documents'});await idb('put',h);showSaveFolder()}
 catch(e){if(!(e&&e.name==='AbortError'))alert('Failed to select folder: '+(e.message||e))}}
async function showSaveFolder(){let n='';try{const h=await idb('get');n=h?h.name:''}catch(e){}const el=$('savefolder');if(el)el.textContent=window.showSaveFilePicker?(n?'Default save folder: '+n:'No default save folder has been selected. Click Set Save Folder and choose the destination folder; this only needs to be done once.'):'This browser saves files directly to the Downloads folder. Use Chrome or Edge to choose a folder.'}
async function exportBackup(){stash();const b=new Blob([JSON.stringify({app:'salary-calculation',v:2,state:ST8},null,1)],{type:'application/json'});
 if(await saveFile(b,'Salary Calculation Backup.json','JSON backup','application/json','.json')){try{localStorage.setItem(KEYBK,String(Date.now()))}catch(e){}bkCheck()}}
function importBackup(file){const r=new FileReader();r.onload=async ev=>{try{const j=JSON.parse(ev.target.result),st=j.state||j;if(!st.sheets||!st.sheets.length)throw new Error('unrecognized format');
 if(!(await ask('Replace all current sheets with the '+st.sheets.length+' sheets from the backup file?')))return;
 ST8=st;if(!ST8.sheets.some(s=>s.id===ST8.active))ST8.active=ST8.sheets[0].id;resetForm();applySnap(cur().data);save();dirty=false;$('savemsg').textContent='✓ Backup loaded and saved in this browser.';render();tabSig='';renderTabs();renderSummary()}catch(err){alert('Failed to read backup: '+err.message)}};r.readAsText(file)}
async function clearAll(){if(!(await ask('Clear all entries on this sheet (timesheet, salary, deductions, name, period, etc.)?\n\nOther sheets are not affected. Changes are saved permanently only after you click "Save Data".')))return;resetForm();dirty=true;$('savemsg').textContent='This sheet has been cleared. Click Save Data to save the changes.';render()}
async function resetSaved(){if(await ask('Delete all sheets and saved data in this browser?\n\nThis action cannot be undone. Download a backup from the Dashboard tab first if needed.')){try{localStorage.removeItem(KEY2);localStorage.removeItem(KEY)}catch(e){}dirty=false;location.reload()}}
(function boot(){let st=null;try{st=JSON.parse(localStorage.getItem(KEY2)||'null')}catch(e){}
 if(!st||!st.sheets||!st.sheets.length){let old=null;try{old=JSON.parse(localStorage.getItem(KEY)||'null')}catch(e){}const id=uid();st={active:id,sheets:[{id,name:'',data:old}]}}
 if(!st.sheets.some(s=>s.id===st.active))st.active=st.sheets[0].id;ST8=st;const s=cur();
 if(s&&s.data){applySnap(s.data);$('savemsg').textContent='Previously saved data has been loaded.'}})();
fold();bkCheck();showSaveFolder();
$('tabs').addEventListener('click',e=>{const t=e.target;if(t.dataset.ren){renameSheet(t.dataset.ren);return}if(t.dataset.del){deleteSheet(t.dataset.del);return}const b=t.closest('.tab');if(b&&b.dataset.id)switchTo(b.dataset.id)});
$('summary').addEventListener('click',e=>{const y=e.target.closest('[data-y]');if(y){anaKey=y.dataset.y;renderSummary();return}const el=e.target.closest('[data-id]');if(el)switchTo(el.dataset.id)});
$('bk').addEventListener('change',e=>{const f=e.target.files[0];if(f)importBackup(f);e.target.value=''});
window.addEventListener('beforeunload',e=>{if(dirty){e.preventDefault();e.returnValue=''}});
document.addEventListener('keydown',e=>{if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()==='s'){e.preventDefault();saveData()}});
document.addEventListener('input',e=>{const x=e.target;if(x.classList&&x.classList.contains('mny'))fmt(x);if(x.id!=='fi'&&x.id!=='bk'){dirty=true;$('savemsg').textContent='There are unsaved changes (Ctrl + S).';$('savemsg').style.color=''}},true);
document.querySelectorAll('input,select').forEach(e=>e.addEventListener('input',render));document.querySelector('.fin').addEventListener('input',render);['cuts','lns'].forEach(b=>$(b).addEventListener('input',render));render();

/* ===== Annual Dashboard ===== */
const DC={gross:'var(--cgross)',net:'var(--cnet)',left:'var(--acc)',sav:'var(--good)',tax:'var(--ctax)',cut:'var(--ccut)',loan:'var(--cloan)',cc:'var(--ccc)',oth:'var(--coth)'};
function arc(cx,cy,r,a0,a1){const p=a=>[cx+r*Math.cos(a),cy+r*Math.sin(a)];const[x0,y0]=p(a0),[x1,y1]=p(a1),large=(a1-a0)>Math.PI?1:0;return'M '+x0+' '+y0+' A '+r+' '+r+' 0 '+large+' 1 '+x1+' '+y1}
function rpc(v){const a=Math.abs(v),f=(x)=>(Math.round(x*10)/10).toString().replace('.',',');return (v<0?'-':'')+'Rp '+(a>=1e9?f(a/1e9)+' M':a>=1e6?f(a/1e6)+' jt':rp(a).replace('Rp ',''))}
function donutSVG(items,total,center,sub){const R=70,cx=85,cy=85;let a=-Math.PI/2,s='<svg class="donut" viewBox="0 0 170 170" role="img" aria-label="Salary allocation">';
 if(!total){s+='<circle cx="85" cy="85" r="59" fill="none" stroke="var(--line)" stroke-width="22"/></svg>';return s}
 items.forEach(x=>{const sw=x[1]/total*Math.PI*2;if(sw<=0)return;const e=a+Math.min(sw,Math.PI*2-.0001);
 s+='<path d="'+arc(cx,cy,R,a,e)+'" fill="none" stroke="'+x[2]+'" stroke-width="22"><title>'+esc(x[0])+': '+rp(x[1])+' ('+Math.round(x[1]/total*100)+'%)</title></path>';a=e});
 s+='<text x="85" y="81" text-anchor="middle" class="donutcenter">'+esc(center)+'</text><text x="85" y="99" text-anchor="middle" class="donutlabel">'+esc(sub)+'</text></svg>';return s}
function dashTrend(rows){const MB=innerWidth<=700,W=MB?420:940,H=MB?310:320,L=MB?44:68,R=MB?12:24,T=24,B=42,pw=W-L-R,ph=H-T-B;
 const tgs=rows.filter(r=>r.calc.tgt>0),tg=tgs.length?tgs[tgs.length-1].calc.tgt:0;
 const vals=rows.flatMap(r=>[r.calc.gross,r.calc.net,r.calc.left,r.calc.sav||0]).concat(tg>0?[tg]:[]),mx=Math.max(...vals,1),mn=Math.min(...vals,0),sp=(mx-mn)||1;
 const X=i=>L+pw*(i+.5)/12,Y=v=>T+ph*(1-(v-mn)/sp);
 let s='<svg class="dchart" viewBox="0 0 '+W+' '+H+'" role="img" aria-label="Annual trend of gross income, net income, salary balance, savings, and savings target">';
 for(let i=0;i<=4;i++){const v=mn+sp*i/4,y=Y(v);s+='<line x1="'+L+'" x2="'+(W-R)+'" y1="'+y+'" y2="'+y+'" style="stroke:var(--track)"/><text x="'+(L-11)+'" y="'+(y+4)+'" text-anchor="end" style="font:11.5px var(--font);fill:var(--mut)">'+fm(v)+'</text>'}
 SH.forEach((m,i)=>{s+='<text x="'+X(i)+'" y="'+(H-12)+'" text-anchor="middle" style="font:11.5px var(--font);fill:var(--mut)">'+m+'</text>'});
 const area='M '+rows.map(r=>X(r.mon)+','+Y(r.calc.left)).join(' L ')+' L '+X(rows[rows.length-1].mon)+','+(H-B)+' L '+X(rows[0].mon)+','+(H-B)+' Z';
 s+='<path d="'+area+'" fill="var(--acc)" opacity=".07"/>';
 const series=[['gross','Gross Income',DC.gross],['net','Net Income',DC.net],['left','Salary Balance',DC.left]];
 if(rows.some(r=>r.calc.sav>0))series.push(['sav','Actual Savings',DC.sav]);
 series.forEach(([key,label,color])=>{s+='<polyline points="'+rows.map(r=>X(r.mon)+','+Y(r.calc[key])).join(' ')+'" style="fill:none;stroke:'+color+';stroke-width:3;stroke-linejoin:round;stroke-linecap:round"/>';
 rows.forEach(r=>{s+='<circle cx="'+X(r.mon)+'" cy="'+Y(r.calc[key])+'" r="5" data-id="'+r.id+'" style="fill:var(--card);stroke:'+color+';stroke-width:3;cursor:pointer"><title>'+esc(r.label)+': '+label+' '+rp(r.calc[key])+'</title></circle>'})});
 if(tg>0)s+='<line x1="'+L+'" x2="'+(W-R)+'" y1="'+Y(tg)+'" y2="'+Y(tg)+'" style="stroke:var(--warn);stroke-width:2.5;stroke-dasharray:7 6"/><text x="'+(W-R)+'" y="'+(Y(tg)-8)+'" text-anchor="end" style="font:11.5px var(--font);fill:var(--warn)">Savings Target '+fm(tg)+'</text>';
 return s+'</svg>'}
function dashBars(rows,key){const mx=Math.max(...rows.map(r=>Math.abs(r.calc[key]||0)),1),by={};rows.forEach(r=>{by[r.mon]=r});
 const bestV=Math.max(...rows.map(r=>r.calc[key]||0));
 return '<div class="dcols">'+SH.map((m,i)=>{const r=by[i];if(!r)return'<div class="dcol off"><span class="cv"></span><i style="height:6px"></i><span class="cm">'+m+'</span></div>';
  const v=r.calc[key]||0,h=Math.max(8,Math.round(Math.abs(v)/mx*170)),cls=(v<0?' neg':'')+((v===bestV&&rows.length>1)?' best':'');
  return'<div class="dcol'+cls+'" data-id="'+r.id+'" title="'+esc(r.label)+': '+rp(v)+'" style="--d:'+(i*0.05)+'s"><span class="cv">'+fm(v)+'</span><i style="height:'+h+'px"></i><span class="cm">'+m+'</span></div>'}).join('')+'</div>'}
function ring(p,c,mid,sub){const v=Math.max(0,Math.min(100,p||0));return'<div class="ringw"><svg viewBox="0 0 42 42"><circle cx="21" cy="21" r="15.9155" style="fill:none;stroke:var(--track);stroke-width:4.5"/><circle cx="21" cy="21" r="15.9155" transform="rotate(-90 21 21)" style="fill:none;stroke:'+c+';stroke-width:4.5;stroke-dasharray:'+v+' '+(100-v)+'"/></svg><div class="rmid"><b>'+mid+'</b><small>'+sub+'</small></div></div>'}
try{matchMedia('(max-width:700px)').addEventListener('change',()=>{if(typeof renderDashboard==='function')renderDashboard()})}catch(e){}
function loadXLSX(cb,quiet){if(typeof XLSX!=='undefined'){cb&&cb();return}if(window._xl){window._xl.push(cb);return}window._xl=[cb];const sc=document.createElement('script');sc.src='https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js';sc.onload=()=>{const q=window._xl;window._xl=null;q.forEach(f=>f&&f())};sc.onerror=()=>{window._xl=null;sc.remove();if(!quiet)alert('The XLSX library failed to load. Make sure this computer is connected to the internet.')};document.head.appendChild(sc)}
(window.requestIdleCallback||setTimeout)(()=>setTimeout(()=>loadXLSX(null,true),2500));
function renderDashboard(){const box=$('dash');if(!box)return;
 if(!Array.isArray(SUMROWS)||!SUMROWS.length){box.innerHTML='<div class="dcard"><div class="dempty">No summary data is available yet. Complete at least one monthly sheet, then click Save Data.</div></div>';return}
 const rows=SUMROWS.filter(r=>r.calc);if(!rows.length){box.innerHTML='<div class="dcard"><div class="dempty">No summary data is available to display.</div></div>';return}
 const n=rows.length,sum=k=>rows.reduce((a,r)=>a+(r.calc[k]||0),0);
 const gross=sum('gross'),tax=sum('tax'),net=sum('net'),left=sum('left'),cc=sum('cc'),loan=sum('loan'),cut=sum('cut'),oth=sum('oth'),sav=sum('sav'),rem=sum('rem');
 const pct=(a,b)=>b>0?Math.round(a/b*1000)/10:0,savingsRate=pct(sav>0?sav:left,net),taxRate=pct(tax,gross),debtRate=pct(loan+cc,net),expenseRate=pct(gross-net,gross);
 const best=rows.reduce((a,r)=>(r.calc.left||0)>(a.calc.left||0)?r:a,rows[0]),worst=rows.reduce((a,r)=>(r.calc.left||0)<(a.calc.left||0)?r:a,rows[0]);
 const avgLeft=left/n,avgNet=net/n,avgSav=sav/n,avgGross=gross/n;
 const projectedSav=(sav>0?sav:left)/n*12,projectedLeft=(sav>0?rem:left)/n*12,projectedNet=net/n*12;
 const tgs=rows.filter(r=>r.calc.tgt>0),tg=tgs.length?tgs[tgs.length-1].calc.tgt:0;
 const targetBasis=sav>0?sav:left,targetTotal=tg>0?tg*n:0,targetPct=tg>0?Math.max(0,Math.min(100,targetBasis/targetTotal*100)):0;
 const hit=tg>0?tgs.filter(r=>(sav>0?(r.calc.sav||0):r.calc.left)>=r.calc.tgt).length:0;
 const alloc=[['Tax',tax,DC.tax],['Other Deductions',cut,DC.cut],['Company Loans',loan,DC.loan],['Credit Cards',cc,DC.cc],['Other Expenses',oth,DC.oth]];
 if(sav>0){alloc.push(['Actual Savings',Math.min(sav,Math.max(left,0)),DC.sav]);alloc.push(['Remaining After Savings',Math.max(rem,0),DC.left])}
 else alloc.push(['Salary Balance',Math.max(left,0),DC.left]);
 const allocItems=alloc.filter(x=>x[1]>0),allocTotal=allocItems.reduce((a,x)=>a+x[1],0)||1;
 const ser=f=>rows.map(f);let cum=0;
 const sGross=ser(r=>r.calc.gross),sNet=ser(r=>r.calc.net),sLeft=ser(r=>r.calc.left),sTax=ser(r=>r.calc.gross>0?r.calc.tax/r.calc.gross*100:0),sDebt=ser(r=>r.calc.net>0?((r.calc.loan||0)+(r.calc.cc||0))/r.calc.net*100:0),sCum=ser(r=>(cum+=(r.calc.sav>0?r.calc.sav:r.calc.left),cum));
 const spark=(a,c)=>{if(a.length<2)return'<div class="spk one"><i></i></div>';const mx=Math.max(...a),mn=Math.min(...a),sp=(mx-mn)||1,W=100,H=32,P=4;
  const pts=a.map((v,i)=>[i/(a.length-1)*W,P+(H-2*P)*(1-(v-mn)/sp)]);const ln=pts.map(p=>p[0].toFixed(1)+','+p[1].toFixed(1)).join(' ');const e=pts[pts.length-1];
  return'<div class="spk"><svg viewBox="0 0 '+W+' '+H+'" preserveAspectRatio="none"><polygon points="0,'+H+' '+ln+' '+W+','+H+'" style="fill:'+c+';opacity:.1"/><polyline points="'+ln+'" style="fill:none;stroke:'+c+';stroke-width:2;vector-effect:non-scaling-stroke;stroke-linejoin:round;stroke-linecap:round"/></svg><span class="dot" style="left:'+e[0]+'%;top:'+(e[1]/H*100)+'%;border-color:'+c+'"></span></div>'};
 const trend=(a,upGood,isRate)=>{if(a.length<2)return'<span class="tr flat">First month</span>';const p=a[a.length-2],c=a[a.length-1];let d=isRate?c-p:(p!==0?(c-p)/Math.abs(p)*100:0);if(Math.abs(d)<0.05)return'<span class="tr flat">■ No change</span>';const up=d>0,good=up===upGood;return'<span class="tr '+(good?'good':'bad')+'">'+(up?'▲ ':'▼ ')+Math.abs(d).toFixed(1)+(isRate?' pt':'%')+' <em>vs prev. month</em></span>'};
 const kpi=(l,v,note,cls,chip,ic,sr,col,upGood,isRate)=>'<div class="dkpi '+cls+'"><div class="kh"><span class="kic" style="color:'+col+'">'+ic+'</span><small>'+l+'</small></div><b>'+v+'</b>'+trend(sr,upGood,isRate)+spark(sr,col)+'<em>'+note+'</em>'+(chip?'<span class="chip '+chip[1]+'">'+chip[0]+'</span>':'')+'</div>';
 const kpis=kpi('Gross Income',rp(gross),'Average '+rp(avgGross)+' / month','',null,'↗',sGross,'var(--cnet)',true,false)+
 kpi('Net Income',rp(net),'Average '+rp(avgNet)+' / month','',null,'◎',sNet,'var(--acc)',true,false)+
 kpi('Salary Balance',rp(left),sav>0?'After savings '+rp(rem):'Average '+rp(avgLeft)+' / month','hl',null,'◈',sLeft,DC.left,true,false)+
 kpi('Effective Tax Rate',taxRate+'%',rp(tax)+' of gross income','',tax>0?[taxRate<=10?'Efficient':'Review',taxRate<=10?'good':'warn']:null,'%',sTax,DC.tax,false,true)+
 kpi('Debt Ratio',debtRate+'%','Loans + credit cards of net income','',debtRate>35?['High','bad']:debtRate>0?['Controlled','good']:null,'⊖',sDebt,'var(--ccut)',false,true)+
 kpi('Annual Projection',rp(projectedSav),(sav>0?'Projected actual savings':'Projected salary balance')+'','hl',null,'✦',sCum,DC.sav,true,false);
 const insights=[],add=(tone,icon,title,body)=>insights.push('<li class="'+tone+'"><span class="ic">'+icon+'</span><p><b>'+title+'</b><br>'+body+'</p></li>');
 add(savingsRate>=20?'good':'warn','◎','Salary Balance','Average <b>'+rp(avgLeft)+'</b> per month, or <b>'+savingsRate+'%</b> of net income.<span class="k">'+(savingsRate>=20?'Healthy: above the 20% benchmark.':'Benchmark: retain 20% or more.')+'</span>');
 if(n>1)add('info','↕','Monthly Performance','Highest salary balance in <b>'+esc(best.label)+'</b> at <b>'+rp(best.calc.left)+'</b>.<span class="k">Lowest in <b>'+esc(worst.label)+'</b> at <b>'+rp(worst.calc.left)+'</b>.</span>');
 add(debtRate>35||taxRate>20?'bad':(debtRate>0||taxRate>10)?'warn':'good','%','Tax & Debt','Tax <b>'+taxRate+'%</b> of gross; debt <b>'+debtRate+'%</b> of net income.<span class="k">Tax '+rp(tax)+' · Loans '+rp(loan)+' · Cards '+rp(cc)+'</span>');
 if(tg>0)add(hit===tgs.length?'good':hit>0?'warn':'bad','✓','Savings Target','Target of <b>'+rp(tg)+'</b> met in <b>'+hit+' of '+tgs.length+'</b> months.<span class="k">Achieved '+rp(targetBasis)+' of '+rp(targetTotal)+'.</span>');
 else add('warn','!','Savings Target','No monthly savings target set.<span class="k">Set one on a sheet to track your goal.</span>');
 const gAt=tg*12,gPct=tg>0?targetBasis/gAt*100:0,
 goalHTML=(()=>{const basis=r=>sav>0?(r.calc.sav||0):r.calc.left,diff=targetBasis-gAt,over=diff>=0,
  st=(l,v,c)=>'<div><small>'+l+'</small><b class="'+(c||'')+'">'+v+'</b></div>';
  const dots=Array.from({length:12},(_,i)=>{const r=rows[i];if(!r||!(r.calc.tgt>0))return'<i class="gd"></i>';const ok=basis(r)>=r.calc.tgt;return'<i class="gd '+(ok?'ok':'no')+'" title="'+esc(r.label)+': '+rp(basis(r))+'"></i>'}).join('');
  const chip=tg>0?'<span class="gchip '+(over?'':'no')+'">'+(over?'▲ ':'▼ ')+rp(Math.abs(diff))+' '+(over?'above target':'short of target')+'</span>':'';
  const grid=st(sav>0?'Actual Savings':'Salary Balance',rp(targetBasis))+st('Annual Target',tg>0?rp(gAt):'-')+st('Average / Month',rp(targetBasis/n))+st('Monthly Target',tg>0?rp(tg):'-')+st('Full-Year Projection',rp(projectedSav))+(sav>0?st('Remaining After Savings',rp(rem),rem<0?'neg':''):(tg>0?st('Gap to Target',(over?'+':'-')+rp(Math.abs(diff)),over?'pos':'neg'):st('Average / Month',rp(avgLeft))));
  return'<div class="goal2">'+ring(gPct,DC.sav,tg>0?Math.round(gPct)+'%':'-',tg>0?'of annual target':'no target')+chip+(tg>0?'<div class="gm"><div class="gh"><span>Months Target Met</span><b>'+hit+' of '+tgs.length+'</b></div><div class="gdots">'+dots+'</div></div>':'')+'<div class="gst">'+grid+'</div></div>'})();
 box.innerHTML='<div class="dhero"><div><span class="badge"><i></i>'+n+(n===1?' active month':' active months')+'</span><h2>Annual Financial Dashboard</h2><p>Consolidated view of income, deductions, salary balance, savings performance, and annual projection for '+(anaKey==='-'?'the selected sheets':' '+esc(anaKey))+'.</p></div>'+'<div class="dside"><small>Average salary balance / month</small><b class="dnum">'+rp(avgLeft)+'</b><div class="dchips"><span><u></u>Best month <b>'+esc(best.label)+' · '+rp(best.calc.left)+'</b></span><span><u></u><b>'+savingsRate+'%</b> of net income</span></div></div>'+'</div>'+
 '<div class="dkpis">'+kpis+'</div>'+
 '<div class="dgrid"><div class="dcard"><h3>Annual Trend</h3><p class="sub">Gross income, net income, salary balance'+(rows.some(r=>r.calc.sav>0)?', actual savings':'')+(tg>0?', and savings target':'')+'. Click a point to open the related monthly sheet.</p>'+dashTrend(rows)+
 '<div class="dlegend"><span><u style="background:'+DC.gross+'"></u>Gross Income</span><span><u style="background:'+DC.net+'"></u>Net Income</span><span><u style="background:'+DC.left+'"></u>Salary Balance</span>'+(rows.some(r=>r.calc.sav>0)?'<span><u style="background:'+DC.sav+'"></u>Actual Savings</span>':'')+(tg>0?'<span><u style="background:var(--warn)"></u>Savings Target</span>':'')+'</div></div>'+
 '<div class="dcard"><h3>Salary Allocation</h3><p class="sub">How annual income was allocated across '+n+' months.</p><div class="alloc">'+donutSVG(allocItems,allocTotal,rpc(allocTotal),n+' months')+'<div class="dlist">'+allocItems.map(x=>'<div class="dlistrow"><span>'+esc(x[0])+'</span><b>'+rp(x[1])+' <em>('+Math.round(x[1]/allocTotal*100)+'%)</em></b></div>').join('')+'</div></div></div></div>'+
 '<div class="dgrid3"><div class="dcard"><h3>Monthly Salary Balance</h3><p class="sub">'+esc(best.label)+' has the highest balance; '+esc(worst.label)+' has the lowest.</p><div class="dbars">'+dashBars(rows,'left')+'</div></div>'+
 '<div class="dcard"><h3>Savings Goal</h3><p class="sub">'+(tg>0?'Monthly savings target: '+rp(tg)+'.':'No monthly savings target has been set.')+'</p>'+goalHTML+'</div>'+
 '<div class="dcard"><h3>Key Insights</h3><p class="sub">A concise readout of your financial position.</p><ul class="dins">'+insights.join('')+'</ul></div></div>'+
 '<div class="dfoot"><div><small>Average Gross Income</small><b>'+rp(avgGross)+'</b><em>per month</em></div><div><small>Average Net Income</small><b>'+rp(avgNet)+'</b><em>per month</em></div><div><small>Average Salary Balance</small><b>'+rp(avgLeft)+'</b><em>'+savingsRate+'% of net income</em></div><div><small>Projected Annual Salary Balance</small><b>'+rp(projectedLeft)+'</b><em>'+(n<12?'based on '+n+' months':'full year')+'</em></div></div>'}
new MutationObserver(()=>renderDashboard()).observe(document.getElementById('sumtables'),{childList:true,subtree:true});
document.addEventListener('click',e=>{const y=e.target.closest('[data-y]');if(y)setTimeout(renderDashboard,0);
 const dot=e.target.closest('circle[data-id],.dcol[data-id]');if(dot){const id=dot.getAttribute('data-id');if(id)setTimeout(()=>switchTo(id),0)}});

if(!window.showSaveFilePicker)document.documentElement.classList.add('nofp');

(function(){const ov=document.createElement('div');ov.id='dlgov';ov.innerHTML='<div id="dlgbox" role="dialog" aria-modal="true"><p id="dlgmsg"></p><input id="dlgin" style="display:none"><div class="bt"><button class="b" id="dlgno" type="button">Cancel</button><button class="b ok" id="dlgok" type="button">OK</button></div></div>';document.body.appendChild(ov);
 function open(msg,o){return new Promise(res=>{const $m=document.getElementById('dlgmsg'),$i=document.getElementById('dlgin'),$o=document.getElementById('dlgok'),$n=document.getElementById('dlgno');
  $m.textContent=msg;$i.style.display=o.input!=null?'':'none';$i.value=o.input||'';$n.style.display=o.alert?'none':'';ov.classList.add('on');
  const done=v=>{ov.classList.remove('on');$o.onclick=$n.onclick=null;res(v)};
  $o.onclick=()=>done(o.input!=null?$i.value:true);$n.onclick=()=>done(o.input!=null?null:false);if(o.input!=null)setTimeout(()=>$i.focus(),50)})}
 window.ask=m=>open(m,{});window.askText=(m,d)=>open(m,{input:d||''});window.alert=m=>{open(String(m),{alert:1})}})();
document.querySelectorAll('.langsw button').forEach(b=>b.addEventListener('click',()=>{const l=b.dataset.lang;if(b.classList.contains('on'))return;try{if(typeof saveData==='function')saveData()}catch(e){}try{localStorage.setItem('sc_lang',l)}catch(e){}location.reload()}));
(function(){const bt=document.getElementById('thm');if(!bt)return;const L={auto:'Theme: auto',dark:'Theme: dark',light:'Theme: light'};function cur(){return document.documentElement.getAttribute('data-theme')||'auto'}function lab(){const c=cur();bt.title=L[c];bt.setAttribute('aria-label',L[c]);bt.innerHTML='<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">'+({dark:'<path d="M20 14.5A8 8 0 0 1 9.5 4 8 8 0 1 0 20 14.5z"/>',light:'<circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M2 12h2M20 12h2M5 5l1.5 1.5M17.5 17.5L19 19M19 5l-1.5 1.5M6.5 17.5L5 19"/>',auto:'<circle cx="12" cy="12" r="8"/><path d="M12 4a8 8 0 0 1 0 16z" fill="currentColor"/>'})[c]+'</svg>'}lab();bt.addEventListener('click',()=>{const n={auto:'dark',dark:'light',light:'auto'}[cur()];if(n==='auto')document.documentElement.removeAttribute('data-theme');else document.documentElement.setAttribute('data-theme',n);try{if(n==='auto')localStorage.removeItem('sc_theme');else localStorage.setItem('sc_theme',n)}catch(e){}lab()})})();

ts.addEventListener('input',e=>{const r=e.target&&e.target.dataset?e.target.dataset.r:undefined;if(r!==undefined&&TF[r])TF[r]='';const tt=e.target&&e.target.dataset?e.target.dataset.tr:undefined;if(tt){const q=tt.split(':');(TR[q[0]]=TR[q[0]]||['',''])[q[1]]=e.target.value}});

(function(){let saved=null,on=false;const H=document.documentElement;
 const MM=3.7795;
 function fit(){H.classList.add('pm');
  document.querySelectorAll('.slip,.bill').forEach(e=>{let z=0.7071,ok=false;const S=(k,v)=>e.style.setProperty(k,v,'important');
   for(let i=0;i<40;i++){S('zoom',z.toFixed(4));S('width',(148.5*MM/z).toFixed(1)+'px');S('height','auto');if(e.scrollHeight<=209*MM/z-2){ok=true;break}z*=0.97}
   S('zoom',z.toFixed(4));S('width',(148.5*MM/z).toFixed(1)+'px');S('height',(209*MM/z).toFixed(1)+'px')});
  H.classList.remove('pm')}
 function unfit(){document.querySelectorAll('.slip,.bill').forEach(e=>['zoom','width','height'].forEach(k=>e.style.removeProperty(k)))}
 function rp(){['n1','n2','n3','n4','nT'].forEach(i=>{const e=document.getElementById(i);if(e&&e.textContent.trim()&&!/Rp/.test(e.textContent))e.setAttribute('data-needrp','1')})}
 function unrp(){document.querySelectorAll('[data-needrp]').forEach(e=>e.removeAttribute('data-needrp'))}
 const IOS=/iPad|iPhone|iPod/.test(navigator.userAgent)||(navigator.platform==='MacIntel'&&navigator.maxTouchPoints>1);
 function toLight(){if(on)return;on=true;if(IOS)H.classList.add('rot');rp();saved=H.getAttribute('data-theme');H.setAttribute('data-theme','light');try{fit()}catch(e){}}
 function back(){if(!on)return;on=false;H.classList.remove('rot');unrp();if(saved===null)H.removeAttribute('data-theme');else H.setAttribute('data-theme',saved);unfit()}
 window.printNow=function(){toLight();let t0=Date.now();try{window.print()}finally{if(IOS){const g=()=>{if(on&&Date.now()-t0>2500){['touchstart','pointerdown','keydown'].forEach(k=>removeEventListener(k,g,true));back()}};['touchstart','pointerdown','keydown'].forEach(k=>addEventListener(k,g,true));setTimeout(()=>{if(on)back()},120000)}else setTimeout(()=>{if(on)back()},3000)}};addEventListener('beforeprint',toLight);addEventListener('afterprint',back);
 try{const m=matchMedia('print');const f=e=>e.matches?toLight():back();m.addEventListener?m.addEventListener('change',f):m.addListener(f)}catch(e){}
})();
/* ===== Rev 2.0.0 UI layer ===== */
(function(){
 const g=id=>document.getElementById(id),Q=(s,r)=>[...(r||document).querySelectorAll(s)];
 const RMo=window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches;
 /* steps */
 const sn=Q('.sn'),st=Q('[data-step]'),ind=g('snind');let cur=1;
 try{cur=+sessionStorage.getItem('sc_step')||1}catch(e){}
 function place(){const b=sn.find(x=>x.classList.contains('on'));if(!b||!ind)return;ind.style.left=b.offsetLeft+'px';ind.style.width=b.offsetWidth+'px';const nv=g('stepnav');if(nv&&nv.scrollWidth>nv.clientWidth)nv.scrollTo({left:b.offsetLeft-(nv.clientWidth-b.offsetWidth)/2,behavior:'auto'})}
 function go(n,scroll){n=Math.max(1,Math.min(st.length,n));cur=n;st.forEach(x=>x.classList.toggle('on',+x.dataset.step===n));sn.forEach(b=>{const k=+b.dataset.go;b.classList.toggle('on',k===n);b.classList.toggle('done',k<n)});place();try{sessionStorage.setItem('sc_step',n)}catch(e){}
  if(scroll){const bx=g('stepnav');if(bx){const y=bx.getBoundingClientRect().top+scrollY-84;if(y<scrollY)scrollTo({top:Math.max(0,y),behavior:'auto'})}}}
 sn.forEach(b=>b.addEventListener('click',()=>go(+b.dataset.go,false)));
 document.addEventListener('click',e=>{const n=e.target.closest('[data-next]'),p=e.target.closest('[data-prev]');if(n)go(cur+1,true);else if(p)go(cur-1,true)});
 addEventListener('resize',place);go(cur);setTimeout(place,60);if(document.fonts&&document.fonts.ready)document.fonts.ready.then(place);
 /* menu */
 const mn=g('menu'),mb=g('mbtn');
 if(mb){mb.addEventListener('click',e=>{e.stopPropagation();mn.classList.toggle('open')});document.addEventListener('click',e=>{if(!mn.contains(e.target))mn.classList.remove('open')});mn.addEventListener('click',e=>{if(e.target.closest('.mi'))setTimeout(()=>mn.classList.remove('open'),50)});document.addEventListener('keydown',e=>{if(e.key==='Escape')mn.classList.remove('open')})}
 /* hero hooks */
 const C=2*Math.PI*52,ring=g('h_ring'),pct=g('h_pct');
 function upd(){const n=g('k_n')._v||0,s=g('k_s')._v||0;const p=n>0?Math.max(0,Math.min(100,s/n*100)):0;ring.style.strokeDashoffset=C*(1-p/100);pct.textContent=Math.round(p)+'%'}
 const mo=(id,fn)=>{const el=g(id);if(el)new MutationObserver(fn).observe(el,{childList:true,characterData:true,subtree:true})};
 mo('k_s',()=>{upd();mini()});mo('k_n',upd);
 const hh=g('h_hello'),hp=g('h_per');
 function who(){const n=(g('o_nama')?g('o_nama').textContent:'').trim(),p=(g('o_per')?g('o_per').textContent:'').trim();const hi=hh.dataset.hi;hh.textContent=(n&&n!=='-')?hi+', '+n.split(' ')[0]:hi+'!';hp.textContent=p&&p!=='-'?p:''}
 mo('o_nama',who);mo('o_per',who);who();
 /* mini pill when hero leaves view */
 const mini_=g('mini'),mv=g('mini_v');
 function mini(){if(mv&&g('k_s'))mv.textContent=g('k_s').textContent}
 if('IntersectionObserver' in window&&g('hero')){new IntersectionObserver(es=>{mini_.classList.toggle('show',!es[0].isIntersecting&&!document.body.classList.contains('sumv'))},{threshold:0,rootMargin:'-70px 0px 0px 0px'}).observe(g('hero'))}
 mini();
 if('IntersectionObserver' in window&&g('hero')){const au=document.querySelector('.aurora');new IntersectionObserver(es=>{au.classList.toggle('still',!es[0].isIntersecting)}).observe(g('hero'));document.addEventListener('visibilitychange',()=>au.classList.toggle('still',document.hidden))}
 /* save indicator */
 const sm=g('savemsg'),sv=document.querySelector('.top .sav');
 let tt;if(sm&&sv)new MutationObserver(()=>{const t=sm.textContent.trim();const dirty=/Ctrl/.test(t);sv.classList.toggle('dirty',dirty);sv.title=dirty?t:sv.title;if(t&&!dirty){sv.classList.remove('pop');void sv.offsetWidth;sv.classList.add('pop');sm.classList.add('toast');clearTimeout(tt);tt=setTimeout(()=>sm.classList.remove('toast'),3400)}else if(dirty){sm.classList.remove('toast')}}).observe(sm,{childList:true,characterData:true,subtree:true});

 /* tab strip: persistent scroll, arrows, wheel, drag */
 const TB=g('tabs'),cs=()=>TB&&TB.querySelector('.tabscroll');
 function reveal(sc,el,smooth){const a=sc.getBoundingClientRect(),b=el.getBoundingClientRect(),pad=26;if(b.left<a.left+pad||b.right>a.right-pad){sc.scrollTo({left:sc.scrollLeft+(b.left-a.left)-(a.width-b.width)/2,behavior:'instant'})}}
 function fastBy(sc,dx){const s=sc.scrollLeft,mx=sc.scrollWidth-sc.clientWidth,to=Math.max(0,Math.min(mx,s+dx)),t0=performance.now(),D=150;sc.style.scrollBehavior='auto';const f=t=>{const k=Math.min(1,(t-t0)/D);sc.scrollLeft=s+(to-s)*(1-Math.pow(1-k,3));if(k<1)requestAnimationFrame(f);else sc.style.scrollBehavior=''};requestAnimationFrame(f)}
 window.tabsBuild=function(h){const old=cs(),keep=old?old.scrollLeft:0;TB.innerHTML=h;
  const add=TB.querySelector('.tab.add'),sc=document.createElement('div');sc.className='tabscroll';
  [...TB.querySelectorAll('.tab:not(.tabsum):not(.add)')].forEach(x=>sc.appendChild(x));
  const ar=d=>{const b=document.createElement('button');b.type='button';b.className='tarr '+d;b.setAttribute('aria-label',d==='l'?'Scroll left':'Scroll right');b.tabIndex=-1;b.innerHTML='<svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="'+(d==='l'?'M15 6l-6 6 6 6':'M9 6l6 6-6 6')+'"/></svg>';return b};
  TB.insertBefore(sc,add);TB.insertBefore(ar('l'),sc);TB.insertBefore(ar('r'),add);
  const on=sc.querySelector('.tab.on'),act=on?on.dataset.id:(TB.querySelector('.tabsum.on')?'#sum':''),prev=window._tabAct;window._tabAct=act;
  sc.style.scrollBehavior='auto';sc.scrollLeft=keep;
  if(on&&act!==prev){window._tabHold=Date.now()+1000;reveal(sc,on,prev!==undefined)}else if(on&&Date.now()<(window._tabHold||0))reveal(sc,on,false);
  sc.style.scrollBehavior='';
  const f=()=>{sc.style.setProperty('--fl',sc.scrollLeft>2?'30px':'0px');sc.style.setProperty('--fr',sc.scrollLeft+sc.clientWidth<sc.scrollWidth-2?'30px':'0px');TB.classList.toggle('canL',sc.scrollLeft>2);TB.classList.toggle('canR',sc.scrollLeft+sc.clientWidth<sc.scrollWidth-2)};
  sc.addEventListener('scroll',f,{passive:true});f();requestAnimationFrame(f);setTimeout(f,350)};
 if(TB){
  TB.addEventListener('click',e=>{const b=e.target.closest('.tarr');if(!b)return;const sc=cs();if(sc)fastBy(sc,(b.classList.contains('l')?-1:1)*Math.max(160,sc.clientWidth*.7))});
  TB.addEventListener('wheel',e=>{const sc=cs();if(!sc||!e.target.closest('.tabscroll'))return;const dx=Math.abs(e.deltaX)>Math.abs(e.deltaY)?e.deltaX:e.deltaY,mx=sc.scrollWidth-sc.clientWidth;if(mx<=0||!dx)return;if((dx<0&&sc.scrollLeft<=0)||(dx>0&&sc.scrollLeft>=mx-1))return;e.preventDefault();sc.scrollBy({left:dx,behavior:'instant'})},{passive:false});
  let down=false,sx=0,sl=0,moved=false,swallow=false;
  TB.addEventListener('pointerdown',e=>{const sc=cs();if(e.pointerType!=='mouse'||e.button!==0||!sc||!e.target.closest('.tabscroll'))return;down=true;moved=false;sx=e.clientX;sl=sc.scrollLeft});
  addEventListener('pointermove',e=>{if(!down)return;const sc=cs();if(!sc)return;const dx=e.clientX-sx;if(!moved&&Math.abs(dx)>5){moved=true;sc.classList.add('drag')}if(moved)sc.scrollLeft=sl-dx});
  addEventListener('pointerup',()=>{if(!down)return;down=false;const sc=cs();if(sc)sc.classList.remove('drag');if(moved){swallow=true;setTimeout(()=>{swallow=false},0)}moved=false});
  TB.addEventListener('click',e=>{if(swallow){e.stopPropagation();e.preventDefault();swallow=false}},true);
  addEventListener('resize',()=>{const sc=cs();if(sc)sc.dispatchEvent(new Event('scroll'))})}
 try{tabSig='';renderTabs()}catch(e){}
 /* dashboard motion */
 function cnt(el){if(RMo)return;const t=el.textContent.trim();let m=t.match(/^(-?Rp\s?-?)([\d.]+)$/),to,fmt;
  if(m){to=parseInt(m[2].replace(/\./g,''),10);if(!isFinite(to)||to<2)return;fmt=v=>m[1]+Math.round(v).toLocaleString('id-ID')}
  else{m=t.match(/^(-?\d+(?:[.,]\d+)?)%$/);if(!m)return;const sep=m[1].indexOf(',')>=0?',':'.',d=(m[1].split(/[.,]/)[1]||'').length;to=parseFloat(m[1].replace(',','.'));if(!isFinite(to)||to===0)return;fmt=v=>v.toFixed(d).replace('.',sep)+'%'}
  const t0=performance.now(),D=450;el.textContent=fmt(0);const step=now=>{const k=Math.min(1,(now-t0)/D),e=1-Math.pow(1-k,4);el.textContent=fmt(to*e);if(k<1)requestAnimationFrame(step);else el.textContent=t};requestAnimationFrame(step)}
 function enh(){const d=g('dash');if(!d)return;
  Q('.dchart polyline,.dchart path,.spk svg polyline,.spk svg path',d).forEach(el=>{const cs=getComputedStyle(el);if(cs.fill==='none'&&cs.stroke!=='none'){el.setAttribute('pathLength','1');el.setAttribute('data-draw','')}});
  Q('.dkpi>b,.dfoot b,.gst b,.rmid b,.dnum',d).forEach(cnt);
  const dn=d.querySelector('.donut');if(dn){const ps=Q('path',dn);const find=nm=>ps.find(p=>{const t=p.querySelector('title');return t&&t.textContent.indexOf(nm+':')===0});
   Q('.dlistrow',d).forEach(r=>{const nm=r.firstElementChild.textContent.trim();r.addEventListener('mouseenter',()=>{const p=find(nm);if(p){dn.classList.add('hov');p.classList.add('on')}});r.addEventListener('mouseleave',()=>{dn.classList.remove('hov');ps.forEach(p=>p.classList.remove('on'))})});
   ps.forEach(p=>{p.addEventListener('mouseenter',()=>{dn.classList.add('hov');p.classList.add('on');const t=p.querySelector('title');if(t){const nm=t.textContent.split(':')[0];Q('.dlistrow',d).forEach(r=>r.style.background=r.firstElementChild.textContent.trim()===nm?'var(--soft)':'')}});p.addEventListener('mouseleave',()=>{dn.classList.remove('hov');p.classList.remove('on');Q('.dlistrow',d).forEach(r=>r.style.background='')})})}}
 if(g('dash'))new MutationObserver(enh).observe(g('dash'),{childList:true});
 /* when the sheet tab changes via JS, keep hero fresh */
 upd();
})();

(function(){const g=id=>document.getElementById(id),ids=['n1','n2','n3','n4','nT'];
 function trim(){const m=matchMedia('(max-width:560px)').matches;ids.forEach(i=>{const e=g(i);if(!e)return;const t=e.textContent;if(m){if(/^\s*Rp\s/.test(t))e.textContent=t.replace(/^\s*Rp\s*/,'')}else if(!/Rp/.test(t)&&t.trim()){e.textContent='Rp '+t.trim()}})}
 ids.forEach(i=>{const e=g(i);if(e)new MutationObserver(trim).observe(e,{childList:true,characterData:true,subtree:true})});
 addEventListener('resize',trim);trim()})();

(function(){const TB=document.getElementById('tabs'),mq=matchMedia('(max-width:900px)');if(!TB)return;
 function place(){const slot=document.querySelector('.top-in');if(!slot)return;
  if(mq.matches){if(TB.parentNode!==document.body)document.body.appendChild(TB)}
  else if(TB.parentNode!==slot)slot.insertBefore(TB,slot.querySelector('.top-r'))}
 place();(mq.addEventListener?mq.addEventListener('change',place):mq.addListener(place))})();
;(function(){
 const SEL='.step input.un,.step input.en,.step input.cn,.step input.cm,.step .rp input,#co,#nama,.step input[type=text]';
 let q=0;
 function fitOne(e){if(e.type==='checkbox'||e.type==='hidden'||e.type==='file'||e.type==='date'||e.type==='month'||!e.offsetParent)return;
  e.style.removeProperty('font-size');let fs=parseFloat(getComputedStyle(e).fontSize),n=0;
  while(e.scrollWidth>e.clientWidth+1&&fs>11&&n++<30){fs-=.5;e.style.setProperty('font-size',fs+'px','important')}}
 function run(){q=0;const els=[...document.querySelectorAll(SEL)];els.forEach(fitOne);
  const g={};els.forEach(e=>{if(!e.offsetParent||!e.style.fontSize)return;const k=(e.parentElement&&e.parentElement.className||'')+'|'+e.className;const f=parseFloat(e.style.fontSize);if(!(k in g)||f<g[k])g[k]=f});
  els.forEach(e=>{if(!e.offsetParent)return;const k=(e.parentElement&&e.parentElement.className||'')+'|'+e.className;if(k in g)e.style.setProperty('font-size',g[k]+'px','important')})}
 function sched(){if(!q)q=requestAnimationFrame(run)}
 document.addEventListener('input',sched,true);document.addEventListener('change',sched,true);document.addEventListener('click',()=>setTimeout(sched,60),true);
 addEventListener('resize',sched);
 try{new MutationObserver(sched).observe(document.body,{childList:true,subtree:true})}catch(e){}
 setTimeout(sched,300);
})();
<@@/script></body></html>
</script>
<script>(function(){var l='id';try{if(localStorage.getItem('sc_lang')==='en')l='en'}catch(e){}['boot','bootcss'].forEach(function(i){var e=document.getElementById(i);if(e)e.remove()});var h=document.getElementById('src-'+l).textContent.split('<@@/script').join('</script').split('<@@!--').join('<!--');document.open();document.write(h);document.close();document.title=(l==='en'?'Salary Calculation':'Salary Calculation')+' Rev 1.7.0'})();</script>
</body></html>
