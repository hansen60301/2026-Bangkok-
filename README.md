<!DOCTYPE html>

<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bangkok 2026 · Songkran 🇹🇭</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@400;700&family=Noto+Sans+TC:wght@300;400;500;700&family=Sarabun:wght@300;400;700&display=swap" rel="stylesheet">
<style>
:root{
  --sky:#0B2545;--sky2:#163E6E;--sky3:#1A5C99;
  --water:#00C9E8;--water2:#00A8C8;--water3:#0077A8;
  --foam:#B8F0FF;--gold:#FFD166;--gold2:#FFA500;
  --pink:#FF6B9D;--pink2:#FF9EC4;--orange:#FF8C42;
  --white:#FFFDF8;
  --text-light:rgba(255,255,255,0.92);
  --text-muted:rgba(255,255,255,0.5);
  --card-bg:rgba(255,255,255,0.08);
  --card-border:rgba(255,255,255,0.15);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:'Noto Sans TC',sans-serif;color:var(--text-light);min-height:100vh;overflow-x:hidden;background:var(--sky);}

#bg-canvas{position:fixed;inset:0;z-index:0;pointer-events:none}
.bg-gradient{position:fixed;inset:0;z-index:1;pointer-events:none;
background:radial-gradient(ellipse 80% 50% at 20% 10%,rgba(0,180,230,0.25) 0%,transparent 60%),
radial-gradient(ellipse 60% 40% at 80% 20%,rgba(255,107,157,0.18) 0%,transparent 55%),
radial-gradient(ellipse 100% 60% at 50% 90%,rgba(0,80,140,0.5) 0%,transparent 70%),
linear-gradient(175deg,#0B2545 0%,#163E6E 40%,#0D4A7A 70%,#0A2040 100%);}
.thai-pattern{position:fixed;inset:0;z-index:2;pointer-events:none;opacity:0.055;
background-image:url(“data:image/svg+xml,%3Csvg xmlns=‘http://www.w3.org/2000/svg’ width=‘80’ height=‘80’%3E%3Cg fill=‘none’ stroke=’%23FFD166’ stroke-width=‘0.8’%3E%3Cpath d=‘M40 5 C50 5 60 15 60 25 C60 35 52 42 40 42 C28 42 20 35 20 25 C20 15 30 5 40 5Z’/%3E%3Ccircle cx=‘40’ cy=‘25’ r=‘5’/%3E%3Cpath d=‘M40 0 L40 5 M40 42 L40 47 M0 25 L20 25 M60 25 L80 25’/%3E%3C/g%3E%3C/svg%3E”);}
.floaters{position:fixed;inset:0;z-index:3;pointer-events:none;overflow:hidden}
.floater{position:absolute;animation:floatUp linear infinite;will-change:transform,opacity;}
@keyframes floatUp{
0%{transform:translateY(110vh) translateX(0) rotate(0deg);opacity:0}
10%{opacity:1}90%{opacity:0.7}
100%{transform:translateY(-15vh) translateX(var(–drift)) rotate(var(–spin));opacity:0}}
.ripples{position:fixed;inset:0;z-index:3;pointer-events:none;overflow:hidden}
.ripple{position:absolute;border-radius:50%;border:2px solid rgba(0,200,230,0.5);animation:rippleOut ease-out forwards;}
@keyframes rippleOut{0%{transform:scale(0);opacity:0.8}100%{transform:scale(1);opacity:0}}

.thai-corner{position:fixed;pointer-events:none;z-index:4;opacity:0.25;}
.thai-corner.tl{top:0;left:0}.thai-corner.tr{top:0;right:0;transform:scaleX(-1)}
.thai-corner.bl{bottom:0;left:0;transform:scaleY(-1)}.thai-corner.br{bottom:0;right:0;transform:scale(-1)}

.header{position:relative;z-index:10;padding:36px 20px 0;text-align:center;overflow:visible;}
.splash-bg{position:absolute;top:0;left:50%;transform:translateX(-50%);width:340px;height:200px;pointer-events:none;z-index:9;opacity:0.35;}
.splash-ring{transform-origin:center;animation:splashPulse 3s ease-in-out infinite;}
.splash-ring:nth-child(2){animation-delay:.6s}.splash-ring:nth-child(3){animation-delay:1.2s}
@keyframes splashPulse{0%,100%{transform:scale(1);opacity:0.6}50%{transform:scale(1.12);opacity:1}}
.header-emoji{font-size:3rem;display:block;position:relative;z-index:11;animation:bobble 3s ease-in-out infinite;filter:drop-shadow(0 0 20px rgba(0,200,230,0.6));}
@keyframes bobble{0%,100%{transform:translateY(0) rotate(-3deg)}50%{transform:translateY(-10px) rotate(3deg)}}
.header-title{font-family:‘Cinzel Decorative’,serif;font-size:clamp(1.6rem,6vw,2.6rem);color:var(–white);
text-shadow:0 0 40px rgba(0,200,230,0.8),0 0 80px rgba(0,200,230,0.4),0 4px 20px rgba(0,0,0,0.5);
letter-spacing:.06em;position:relative;z-index:11;margin-top:6px;animation:titleGlow 4s ease-in-out infinite;}
@keyframes titleGlow{
0%,100%{text-shadow:0 0 40px rgba(0,200,230,0.8),0 0 80px rgba(0,200,230,0.3),0 4px 20px rgba(0,0,0,0.5)}
50%{text-shadow:0 0 60px rgba(0,200,230,1),0 0 120px rgba(0,200,230,0.6),0 0 40px rgba(255,209,102,0.4),0 4px 20px rgba(0,0,0,0.5)}}
.header-sub{font-family:‘Sarabun’,sans-serif;font-size:.75rem;color:rgba(0,230,255,0.7);letter-spacing:.3em;text-transform:uppercase;position:relative;z-index:11;margin-top:4px;}
.songkran-badge{display:inline-flex;align-items:center;gap:6px;
background:linear-gradient(135deg,rgba(255,107,157,0.25),rgba(255,140,66,0.25));
border:1px solid rgba(255,180,100,0.4);border-radius:30px;padding:5px 16px;
font-size:.72rem;color:var(–gold);letter-spacing:.1em;position:relative;z-index:11;margin-top:10px;
backdrop-filter:blur(10px);animation:badgePulse 2.5s ease-in-out infinite;}
@keyframes badgePulse{0%,100%{box-shadow:0 0 0 0 rgba(255,209,102,0)}50%{box-shadow:0 0 0 6px rgba(255,209,102,0.15)}}
.hdates{display:flex;justify-content:center;gap:8px;margin-top:12px;flex-wrap:wrap;position:relative;z-index:11;padding-bottom:20px;}
.hdates span{background:rgba(0,200,230,0.12);border:1px solid rgba(0,200,230,0.3);color:var(–foam);font-size:.7rem;padding:4px 12px;border-radius:20px;backdrop-filter:blur(8px);}

.action-bar{position:relative;z-index:10;display:flex;justify-content:center;gap:8px;padding:12px 16px;
background:rgba(0,30,60,0.5);backdrop-filter:blur(16px);border-bottom:1px solid rgba(0,200,230,0.15);flex-wrap:wrap;}
.action-btn{display:flex;align-items:center;gap:5px;padding:8px 16px;border-radius:20px;
border:1px solid rgba(0,200,230,0.3);background:rgba(0,200,230,0.08);color:var(–foam);
font-family:‘Noto Sans TC’,sans-serif;font-size:.72rem;cursor:pointer;transition:all .25s;white-space:nowrap;backdrop-filter:blur(8px);}
.action-btn:hover{background:rgba(0,200,230,0.2);border-color:var(–water);box-shadow:0 0 16px rgba(0,200,230,0.3);transform:translateY(-1px);}
.action-btn.on{background:linear-gradient(135deg,var(–water3),var(–water2));border-color:var(–water);color:white;font-weight:700;box-shadow:0 0 20px rgba(0,200,230,0.5);}
.action-btn svg{width:13px;height:13px;flex-shrink:0}

.tabs{position:relative;z-index:10;display:flex;overflow-x:auto;background:rgba(0,20,50,0.6);
backdrop-filter:blur(16px);padding:10px 14px 12px;gap:7px;scrollbar-width:none;border-bottom:1px solid rgba(0,200,230,0.1);}
.tabs::-webkit-scrollbar{display:none}
.tab{flex:0 0 auto;padding:7px 16px;border-radius:20px;cursor:pointer;font-size:.75rem;font-weight:500;
color:rgba(180,240,255,0.55);transition:all .22s;border:1px solid transparent;white-space:nowrap;}
.tab.active{background:linear-gradient(135deg,rgba(0,180,220,0.35),rgba(0,140,200,0.2));border-color:rgba(0,200,230,0.5);
color:var(–foam);font-weight:700;box-shadow:0 0 12px rgba(0,200,230,0.25),inset 0 1px 0 rgba(255,255,255,0.1);}
.tab:hover:not(.active){color:var(–foam);border-color:rgba(0,200,230,0.25)}

main{position:relative;z-index:10;padding:18px 14px 70px;max-width:620px;margin:0 auto;}

.day-header{display:flex;align-items:center;gap:14px;margin-bottom:16px;padding:16px 18px;
background:linear-gradient(135deg,rgba(0,80,140,0.6),rgba(0,50,100,0.5));
border:1px solid rgba(0,200,230,0.2);border-radius:18px;backdrop-filter:blur(16px);
box-shadow:0 8px 32px rgba(0,0,0,0.3),inset 0 1px 0 rgba(255,255,255,0.07);position:relative;overflow:hidden;}
.day-header::before{content:’’;position:absolute;top:-50%;right:-20px;width:180px;height:200%;
background:linear-gradient(90deg,transparent,rgba(0,200,230,0.06),transparent);animation:shimmer 4s ease-in-out infinite;}
@keyframes shimmer{0%{transform:translateX(-100%)}100%{transform:translateX(200%)}}
.day-num{font-family:‘Cinzel Decorative’,serif;font-size:2rem;color:var(–water);line-height:1;min-width:44px;text-align:center;text-shadow:0 0 20px rgba(0,200,230,0.8);}
.day-label{font-size:.65rem;color:rgba(180,240,255,0.6);letter-spacing:.15em;text-transform:uppercase}
.day-date{font-size:.98rem;font-weight:700;color:var(–foam);margin-top:2px}
.day-count{font-size:.68rem;color:rgba(180,240,255,0.5);margin-top:2px}

.cost-summary{display:flex;justify-content:space-around;gap:8px;margin-bottom:14px;flex-wrap:wrap;}
.cs-item{text-align:center;background:linear-gradient(135deg,rgba(255,107,157,0.15),rgba(255,140,66,0.1));
border:1px solid rgba(255,180,100,0.25);border-radius:12px;padding:8px 14px;backdrop-filter:blur(8px);}
.cs-val{font-family:‘Cinzel Decorative’,serif;font-size:1.2rem;color:var(–gold);display:block;text-shadow:0 0 15px rgba(255,209,102,0.6);}
.cs-label{font-size:.6rem;color:rgba(255,220,150,0.6);text-transform:uppercase;letter-spacing:.08em;margin-top:1px}

.activity{display:flex;position:relative}
.tl-col{display:flex;flex-direction:column;align-items:center;width:42px;flex-shrink:0;padding-top:18px}
.tl-dot{width:12px;height:12px;border-radius:50%;background:var(–water);
box-shadow:0 0 10px rgba(0,200,230,0.8),0 0 20px rgba(0,200,230,0.4);flex-shrink:0;z-index:1;animation:dotPulse 2.5s ease-in-out infinite;}
@keyframes dotPulse{0%,100%{box-shadow:0 0 8px rgba(0,200,230,0.8),0 0 16px rgba(0,200,230,0.3)}50%{box-shadow:0 0 16px rgba(0,200,230,1),0 0 32px rgba(0,200,230,0.6)}}
.tl-line{width:2px;flex:1;min-height:20px;background:linear-gradient(to bottom,rgba(0,200,230,0.5),rgba(0,200,230,0.05));}
.activity:last-of-type .tl-line{display:none}
.activity-card{flex:1;background:rgba(255,255,255,0.06);border:1px solid rgba(255,255,255,0.1);border-radius:16px;padding:14px 15px;margin-bottom:10px;
backdrop-filter:blur(12px);transition:all .25s;position:relative;overflow:hidden;box-shadow:0 4px 20px rgba(0,0,0,0.2);}
.activity-card::before{content:’’;position:absolute;inset:0;border-radius:16px;background:linear-gradient(135deg,rgba(255,255,255,0.05),transparent);pointer-events:none;}
.activity-card:hover{transform:translateX(4px) translateY(-2px);border-color:rgba(0,200,230,0.35);box-shadow:0 8px 32px rgba(0,0,0,0.3),0 0 20px rgba(0,200,230,0.1);background:rgba(255,255,255,0.09);}
.activity-card.food{border-left:3px solid #FF8C42;box-shadow:0 4px 20px rgba(0,0,0,0.2),-3px 0 12px rgba(255,140,66,0.3)}
.activity-card.transport{border-left:3px solid #5CE8FF;box-shadow:0 4px 20px rgba(0,0,0,0.2),-3px 0 12px rgba(92,232,255,0.3)}
.activity-card.leisure{border-left:3px solid #7AE582;box-shadow:0 4px 20px rgba(0,0,0,0.2),-3px 0 12px rgba(122,229,130,0.3)}
.activity-card.hotel{border-left:3px solid #FFD166;box-shadow:0 4px 20px rgba(0,0,0,0.2),-3px 0 12px rgba(255,209,102,0.3)}
.activity-card.spa{border-left:3px solid #E070FF;box-shadow:0 4px 20px rgba(0,0,0,0.2),-3px 0 12px rgba(224,112,255,0.3)}
.activity-card.shopping{border-left:3px solid #FF6B9D;box-shadow:0 4px 20px rgba(0,0,0,0.2),-3px 0 12px rgba(255,107,157,0.3)}
.activity-card.night{border-left:3px solid #A78BFA;box-shadow:0 4px 20px rgba(0,0,0,0.2),-3px 0 12px rgba(167,139,250,0.3)}
.activity-card.flight{border-left:3px solid #38BDF8;box-shadow:0 4px 20px rgba(0,0,0,0.2),-3px 0 12px rgba(56,189,248,0.3)}

.act-time{font-size:.68rem;color:rgba(180,240,255,0.6);font-weight:500;margin-bottom:3px;display:flex;align-items:center;gap:5px}
.act-name{font-size:.93rem;font-weight:700;color:var(–white);line-height:1.3}
.act-meta{display:flex;flex-wrap:wrap;gap:5px;margin-top:7px;align-items:center}
.tag{font-size:.62rem;padding:2px 8px;border-radius:10px;font-weight:600;backdrop-filter:blur(4px)}
.tag-food{background:rgba(255,140,66,0.2);color:#FFB480;border:1px solid rgba(255,140,66,0.3)}
.tag-transport{background:rgba(92,232,255,0.15);color:#5CE8FF;border:1px solid rgba(92,232,255,0.3)}
.tag-leisure{background:rgba(122,229,130,0.15);color:#7AE582;border:1px solid rgba(122,229,130,0.3)}
.tag-hotel{background:rgba(255,209,102,0.15);color:#FFD166;border:1px solid rgba(255,209,102,0.3)}
.tag-spa{background:rgba(224,112,255,0.15);color:#E070FF;border:1px solid rgba(224,112,255,0.3)}
.tag-shopping{background:rgba(255,107,157,0.15);color:#FF9EC4;border:1px solid rgba(255,107,157,0.3)}
.tag-night{background:rgba(167,139,250,0.15);color:#C4B5FD;border:1px solid rgba(167,139,250,0.3)}
.tag-flight{background:rgba(56,189,248,0.15);color:#7DD3FC;border:1px solid rgba(56,189,248,0.3)}
.act-price{margin-top:7px;font-size:.73rem;color:var(–gold);font-weight:700;display:flex;align-items:center;gap:3px;text-shadow:0 0 10px rgba(255,209,102,0.5)}
.map-link{display:inline-flex;align-items:center;gap:3px;font-size:.65rem;color:var(–water);text-decoration:none;
background:rgba(0,200,230,0.12);border:1px solid rgba(0,200,230,0.3);padding:2px 8px;border-radius:10px;font-weight:600;transition:all .18s;backdrop-filter:blur(4px);}
.map-link:hover{background:rgba(0,200,230,0.3);border-color:var(–water);box-shadow:0 0 10px rgba(0,200,230,0.3)}

.edit-btn{position:absolute;top:10px;right:10px;background:rgba(0,200,230,0.1);border:1px solid rgba(0,200,230,0.25);
border-radius:7px;padding:3px 9px;cursor:pointer;font-size:.63rem;color:rgba(180,240,255,0.6);opacity:0;transition:all .18s;font-family:‘Noto Sans TC’,sans-serif;}
.activity-card:hover .edit-btn{opacity:1}
.edit-btn:hover{background:rgba(0,200,230,0.25);color:var(–foam);border-color:var(–water)}
.edit-form{display:none;margin-top:10px;border-top:1px solid rgba(0,200,230,0.15);padding-top:10px;flex-direction:column;gap:7px}
.edit-form.show{display:flex}
.ef-label{font-size:.6rem;color:rgba(180,240,255,0.5);font-weight:600;letter-spacing:.08em;text-transform:uppercase;margin-bottom:2px}
.ef-input{border:1px solid rgba(0,200,230,0.25);border-radius:8px;padding:7px 10px;font-size:.82rem;
font-family:‘Noto Sans TC’,sans-serif;color:var(–white);background:rgba(0,30,60,0.5);outline:none;transition:border .15s;width:100%;backdrop-filter:blur(4px);}
.ef-input:focus{border-color:var(–water);box-shadow:0 0 10px rgba(0,200,230,0.2)}
.ef-input option{background:#0B2545;color:white}
.ef-row2{display:flex;gap:8px}.ef-row2>div{flex:1}
.ef-actions{display:flex;gap:6px}
.ef-save{flex:1;padding:8px;background:linear-gradient(135deg,var(–water3),var(–water2));color:white;border:none;border-radius:9px;font-weight:700;font-size:.78rem;cursor:pointer;font-family:‘Noto Sans TC’,sans-serif;box-shadow:0 0 14px rgba(0,200,230,0.3)}
.ef-cancel{padding:8px 12px;background:transparent;color:rgba(180,240,255,0.6);border:1px solid rgba(255,255,255,0.15);border-radius:9px;font-size:.78rem;cursor:pointer;font-family:‘Noto Sans TC’,sans-serif}
.ef-del{padding:8px 10px;background:rgba(255,80,80,0.15);color:#FF8080;border:1px solid rgba(255,80,80,0.3);border-radius:9px;font-size:.78rem;cursor:pointer;font-family:‘Noto Sans TC’,sans-serif}
.add-act-btn{display:flex;align-items:center;justify-content:center;gap:7px;width:100%;padding:11px;
border:2px dashed rgba(0,200,230,0.25);border-radius:16px;background:rgba(0,200,230,0.04);color:rgba(180,240,255,0.5);
font-size:.78rem;cursor:pointer;transition:all .2s;font-family:‘Noto Sans TC’,sans-serif;margin-top:2px;margin-bottom:10px;}
.add-act-btn:hover{border-color:var(–water);color:var(–foam);background:rgba(0,200,230,0.1);box-shadow:0 0 15px rgba(0,200,230,0.15)}

.cost-panel{display:none;background:linear-gradient(135deg,rgba(0,40,80,0.7),rgba(0,20,50,0.8));
border:1px solid rgba(0,200,230,0.2);border-radius:18px;padding:18px;margin-bottom:18px;backdrop-filter:blur(16px);box-shadow:0 8px 32px rgba(0,0,0,0.3);animation:fadeUp .25s ease;}
.cost-panel.show{display:block}
.cp-title{font-family:‘Cinzel Decorative’,serif;color:var(–gold);font-size:1rem;margin-bottom:14px;display:flex;align-items:center;gap:8px;text-shadow:0 0 15px rgba(255,209,102,0.5)}
.cp-pax{display:flex;align-items:center;gap:10px;margin-bottom:14px}
.cp-pax label{color:rgba(180,240,255,0.6);font-size:.72rem;letter-spacing:.08em;text-transform:uppercase}
.cp-pax input{width:60px;background:rgba(0,200,230,0.1);border:1px solid rgba(0,200,230,0.3);border-radius:8px;padding:6px 8px;color:var(–foam);font-size:.85rem;font-family:‘Noto Sans TC’,sans-serif;text-align:center;outline:none}
.cp-pax input:focus{border-color:var(–water)}
.cp-row{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid rgba(255,255,255,0.06);font-size:.8rem}
.cp-row-day{font-size:.65rem;color:rgba(180,240,255,0.4);margin-right:8px;flex-shrink:0}
.cp-row-name{color:rgba(255,255,255,0.7);flex:1}
.cp-row-amt{color:var(–gold);font-weight:700;font-size:.85rem;flex-shrink:0;text-shadow:0 0 8px rgba(255,209,102,0.4)}
.cp-total{margin-top:14px;padding-top:14px;border-top:1px solid rgba(0,200,230,0.2);display:flex;justify-content:space-between;align-items:flex-end}
.cp-total-label{color:rgba(180,240,255,0.5);font-size:.72rem;letter-spacing:.1em;text-transform:uppercase}
.cp-total-note{font-size:.62rem;color:rgba(180,240,255,0.35);margin-top:2px;font-style:italic}
.cp-total-val{font-family:‘Cinzel Decorative’,serif;color:var(–gold);font-size:1.5rem;text-shadow:0 0 20px rgba(255,209,102,0.6)}
.cp-empty{color:rgba(180,240,255,0.4);font-size:.78rem;padding:8px 0}

.modal-bg{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.75);z-index:200;align-items:center;justify-content:center;padding:20px;backdrop-filter:blur(6px)}
.modal-bg.show{display:flex}
.modal{background:linear-gradient(160deg,rgba(0,40,80,0.95),rgba(0,20,50,0.98));border:1px solid rgba(0,200,230,0.25);
border-radius:20px;padding:26px;width:100%;max-width:420px;animation:popIn .25s ease;box-shadow:0 20px 60px rgba(0,0,0,0.5),0 0 40px rgba(0,200,230,0.1);}
@keyframes popIn{from{opacity:0;transform:scale(.92) translateY(10px)}to{opacity:1;transform:scale(1) translateY(0)}}
.modal-title{font-family:‘Cinzel Decorative’,serif;color:var(–gold);font-size:1.2rem;margin-bottom:5px;text-shadow:0 0 15px rgba(255,209,102,0.4)}
.modal-sub{font-size:.73rem;color:rgba(180,240,255,0.55);margin-bottom:18px;line-height:1.6}
.share-row{display:flex;gap:8px;margin-bottom:12px}
.share-input{flex:1;background:rgba(0,200,230,0.08);border:1px solid rgba(0,200,230,0.2);border-radius:10px;padding:9px 12px;color:var(–foam);font-size:.7rem;font-family:monospace;overflow:hidden;white-space:nowrap;text-overflow:ellipsis;outline:none}
.copy-btn{padding:9px 15px;background:linear-gradient(135deg,var(–water3),var(–water2));color:white;border:none;border-radius:10px;font-weight:700;font-size:.75rem;cursor:pointer;white-space:nowrap;font-family:‘Noto Sans TC’,sans-serif;transition:all .15s;box-shadow:0 0 16px rgba(0,200,230,0.3)}
.copy-btn.ok{background:linear-gradient(135deg,#4A7C59,#2E8B57)}
.share-note{font-size:.7rem;color:rgba(180,240,255,0.5);line-height:1.6;background:rgba(0,200,230,0.06);border-radius:10px;padding:11px 13px;border:1px solid rgba(0,200,230,0.1)}
.modal-close{width:100%;padding:10px;background:transparent;border:1px solid rgba(255,255,255,0.12);border-radius:11px;color:rgba(180,240,255,0.5);font-size:.8rem;cursor:pointer;margin-top:14px;font-family:‘Noto Sans TC’,sans-serif;transition:all .15s}
.modal-close:hover{border-color:rgba(0,200,230,0.4);color:var(–foam)}

.toast{position:fixed;bottom:28px;left:50%;transform:translateX(-50%) translateY(60px);
background:linear-gradient(135deg,rgba(0,40,80,0.95),rgba(0,30,60,0.98));border:1px solid rgba(0,200,230,0.4);
color:var(–foam);padding:10px 22px;border-radius:25px;font-size:.78rem;z-index:300;
transition:transform .32s cubic-bezier(.34,1.56,.64,1),opacity .32s;opacity:0;pointer-events:none;white-space:nowrap;
box-shadow:0 8px 24px rgba(0,0,0,0.4),0 0 20px rgba(0,200,230,0.2);}
.toast.show{transform:translateX(-50%) translateY(0);opacity:1}

.day-content{display:none}
.day-content.active{display:block}
@keyframes fadeUp{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}
.day-content.active .activity{animation:fadeUp .3s ease both}
.day-content.active .activity:nth-child(1){animation-delay:.04s}
.day-content.active .activity:nth-child(2){animation-delay:.08s}
.day-content.active .activity:nth-child(3){animation-delay:.12s}
.day-content.active .activity:nth-child(4){animation-delay:.16s}
.day-content.active .activity:nth-child(5){animation-delay:.20s}
.day-content.active .activity:nth-child(6){animation-delay:.24s}
.day-content.active .activity:nth-child(7){animation-delay:.28s}
.day-content.active .activity:nth-child(n+8){animation-delay:.32s}

footer{position:relative;z-index:10;text-align:center;padding:18px;font-size:.67rem;color:rgba(180,240,255,0.3);letter-spacing:.12em;}
</style>

</head>
<body>

<canvas id="bg-canvas"></canvas>

<div class="bg-gradient"></div>
<div class="thai-pattern"></div>
<div class="floaters" id="floaters"></div>
<div class="ripples" id="ripples"></div>

<svg class="thai-corner tl" width="120" height="120" viewBox="0 0 120 120">
  <g fill="none" stroke="#FFD166" stroke-width="1.2">
    <path d="M0 0 Q60 0 60 60 Q60 0 120 0"/>
    <path d="M0 10 Q55 10 55 65"/><path d="M10 0 Q10 55 65 55"/>
    <circle cx="20" cy="20" r="8"/><circle cx="20" cy="20" r="5"/><circle cx="20" cy="20" r="2"/>
    <path d="M0 30 Q30 30 30 60"/><path d="M30 0 Q30 30 60 30"/>
    <circle cx="8" cy="8" r="3" fill="rgba(255,209,102,0.3)"/>
  </g>
</svg>
<svg class="thai-corner tr" width="120" height="120" viewBox="0 0 120 120">
  <g fill="none" stroke="#FFD166" stroke-width="1.2">
    <path d="M0 0 Q60 0 60 60 Q60 0 120 0"/>
    <path d="M0 10 Q55 10 55 65"/><path d="M10 0 Q10 55 65 55"/>
    <circle cx="20" cy="20" r="8"/><circle cx="20" cy="20" r="5"/><circle cx="20" cy="20" r="2"/>
    <circle cx="8" cy="8" r="3" fill="rgba(255,209,102,0.3)"/>
  </g>
</svg>

<div class="header">
  <svg class="splash-bg" viewBox="0 0 340 200">
    <ellipse class="splash-ring" cx="170" cy="130" rx="140" ry="60" fill="none" stroke="rgba(0,200,230,0.4)" stroke-width="2"/>
    <ellipse class="splash-ring" cx="170" cy="130" rx="100" ry="40" fill="none" stroke="rgba(0,200,230,0.5)" stroke-width="1.5"/>
    <ellipse class="splash-ring" cx="170" cy="130" rx="60" ry="22" fill="none" stroke="rgba(0,200,230,0.6)" stroke-width="1"/>
    <path d="M60 130 Q80 50 120 80" fill="none" stroke="rgba(0,200,230,0.5)" stroke-width="2" stroke-linecap="round"/>
    <path d="M280 130 Q260 50 220 80" fill="none" stroke="rgba(0,200,230,0.5)" stroke-width="2" stroke-linecap="round"/>
    <path d="M100 130 Q110 60 150 85" fill="none" stroke="rgba(180,240,255,0.4)" stroke-width="1.5" stroke-linecap="round"/>
    <path d="M240 130 Q230 60 190 85" fill="none" stroke="rgba(180,240,255,0.4)" stroke-width="1.5" stroke-linecap="round"/>
    <circle cx="120" cy="78" r="4" fill="rgba(0,200,230,0.7)"/>
    <circle cx="220" cy="78" r="4" fill="rgba(0,200,230,0.7)"/>
    <circle cx="150" cy="83" r="3" fill="rgba(180,240,255,0.6)"/>
    <circle cx="190" cy="83" r="3" fill="rgba(180,240,255,0.6)"/>
    <circle cx="80" cy="52" r="3" fill="rgba(0,200,230,0.5)"/>
    <circle cx="260" cy="52" r="3" fill="rgba(0,200,230,0.5)"/>
  </svg>
  <span class="header-emoji">🇹🇭</span>
  <div class="header-title">Bangkok 2026</div>
  <div class="header-sub">Songkran Festival Journey</div>
  <div class="songkran-badge">💦 สงกรานต์ · 潑水節限定行程</div>
  <div class="hdates">
    <span>✈ 04/10 出發</span>
    <span>🌊 5天4夜</span>
    <span>🏠 04/14 返台</span>
  </div>
</div>

<svg width="100%" height="28" viewBox="0 0 400 28" preserveAspectRatio="none" style="position:relative;z-index:10;display:block;margin-top:-1px">
  <path d="M0 0 Q50 28 100 14 Q150 0 200 14 Q250 28 300 14 Q350 0 400 14 L400 28 L0 28Z" fill="rgba(0,20,50,0.4)"/>
  <path d="M0 8 Q50 28 100 16 Q150 4 200 16 Q250 28 300 16 Q350 4 400 16" fill="none" stroke="rgba(0,200,230,0.2)" stroke-width="1"/>
  <g fill="rgba(255,209,102,0.5)">
    <polygon points="100,14 103,10 106,14 103,18"/>
    <polygon points="200,14 203,10 206,14 203,18"/>
    <polygon points="300,14 303,10 306,14 303,18"/>
    <polygon points="50,21 53,17 56,21 53,25"/>
    <polygon points="150,7 153,3 156,7 153,11"/>
    <polygon points="250,7 253,3 256,7 253,11"/>
    <polygon points="350,21 353,17 356,21 353,25"/>
  </g>
</svg>

<div class="action-bar">
  <button class="action-btn" id="btnEdit" onclick="toggleEdit()">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M11 4H4a2 2 0 00-2 2v14a2 2 0 002 2h14a2 2 0 002-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 013 3L12 15l-4 1 1-4 9.5-9.5z"/></svg>
    編輯行程
  </button>
  <button class="action-btn" id="btnCost" onclick="toggleCost()">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg>
    費用計算
  </button>
  <button class="action-btn" id="btnNote" onclick="openNotes()">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="12" y1="18" x2="12" y2="12"/><line x1="9" y1="15" x2="15" y2="15"/></svg>
    行程備註
  </button>
</div>

<div class="tabs" id="tabs"></div>
<main id="main"></main>

<div class="modal-bg" id="notesModal">
  <div class="modal" style="max-width:480px">
    <div class="modal-title">📝 行程備註</div>
    <div class="modal-sub">為這趟旅程記下重要提醒、訂位資訊、或任何想法。</div>
    <div id="notesList"></div>
    <div style="display:flex;gap:8px;margin-top:12px">
      <input class="share-input" id="noteInput" placeholder="新增備註…" style="font-family:'Noto Sans TC',sans-serif;font-size:.8rem" onkeydown="if(event.key==='Enter')addNote()">
      <button class="copy-btn" onclick="addNote()" style="padding:9px 14px">新增</button>
    </div>
    <button class="modal-close" onclick="closeNotes()">關閉</button>
  </div>
</div>

<div class="toast" id="toast"></div>
<footer>🇹🇭 Bangkok 2026 · Songkran Festival · 5 Days 4 Nights</footer>

<script>
const canvas=document.getElementById('bg-canvas');
const ctx=canvas.getContext('2d');
let W,H,particles=[],waterArcs=[];
function resize(){W=canvas.width=window.innerWidth;H=canvas.height=window.innerHeight;}
resize();window.addEventListener('resize',resize);

function createParticle(){
  const types=['drop','spark','lotus','diamond'];
  const t=types[Math.floor(Math.random()*types.length)];
  return{x:Math.random()*W,y:H+20,vx:(Math.random()-.5)*0.8,vy:-(1+Math.random()*2.5),
    size:1.5+Math.random()*4,alpha:0.7+Math.random()*0.3,
    color:`hsl(${185+Math.random()*30},100%,${65+Math.random()*25}%)`,
    type:t,rot:Math.random()*Math.PI*2,rotV:(Math.random()-.5)*0.04,life:0,maxLife:200+Math.random()*300};
}
function createArc(){
  const side=Math.random()<0.5?'left':'right';
  const sx=side==='left'?-20:W+20;
  const sy=H*0.3+Math.random()*H*0.5;
  const ex=(0.3+Math.random()*0.4)*W;
  const ey=H*0.2+Math.random()*H*0.5;
  const cx=(sx+ex)/2+(Math.random()-.5)*200;
  const cy=Math.min(sy,ey)-80-Math.random()*120;
  return{sx,sy,ex,ey,cx,cy,t:0,speed:0.003+Math.random()*0.004,
    color:`rgba(${Math.random()<.5?'0,200,230':'180,240,255'},${0.15+Math.random()*0.2})`,
    width:1+Math.random()*2,trail:[]};
}
for(let i=0;i<60;i++){const p=createParticle();p.y=Math.random()*H;p.life=Math.random()*p.maxLife;particles.push(p);}
for(let i=0;i<6;i++) waterArcs.push(createArc());

function drawDrop(x,y,r,alpha,color){
  ctx.save();ctx.globalAlpha=alpha;ctx.fillStyle=color;ctx.beginPath();
  ctx.moveTo(x,y-r*1.4);ctx.bezierCurveTo(x+r,y-r*0.4,x+r,y+r*0.4,x,y+r);
  ctx.bezierCurveTo(x-r,y+r*0.4,x-r,y-r*0.4,x,y-r*1.4);ctx.fill();ctx.restore();
}
function drawSpark(x,y,r,alpha,color,rot){
  ctx.save();ctx.globalAlpha=alpha;ctx.fillStyle=color;ctx.translate(x,y);ctx.rotate(rot);
  ctx.beginPath();ctx.arc(0,0,r,0,Math.PI*2);ctx.fill();ctx.restore();
}
function drawDiamond(x,y,r,alpha,color,rot){
  ctx.save();ctx.globalAlpha=alpha;ctx.strokeStyle=color;ctx.lineWidth=1;
  ctx.translate(x,y);ctx.rotate(rot);ctx.beginPath();
  ctx.moveTo(0,-r*1.5);ctx.lineTo(r,0);ctx.lineTo(0,r*1.5);ctx.lineTo(-r,0);ctx.closePath();ctx.stroke();ctx.restore();
}
function drawLotus(x,y,r,alpha,color){
  ctx.save();ctx.globalAlpha=alpha*0.7;ctx.strokeStyle=color;ctx.lineWidth=0.8;
  for(let i=0;i<6;i++){const a=i*Math.PI/3;ctx.beginPath();ctx.ellipse(x+Math.cos(a)*r*0.6,y+Math.sin(a)*r*0.6,r*0.5,r*0.25,a,0,Math.PI*2);ctx.stroke();}
  ctx.restore();
}
function animFrame(){
  ctx.clearRect(0,0,W,H);
  waterArcs.forEach((arc,i)=>{
    arc.t+=arc.speed;const t=arc.t;
    const bx=(1-t)*(1-t)*arc.sx+2*(1-t)*t*arc.cx+t*t*arc.ex;
    const by=(1-t)*(1-t)*arc.sy+2*(1-t)*t*arc.cy+t*t*arc.ey;
    arc.trail.push({x:bx,y:by});if(arc.trail.length>40)arc.trail.shift();
    if(arc.trail.length>1){
      ctx.save();ctx.strokeStyle=arc.color;ctx.lineWidth=arc.width;ctx.lineCap='round';ctx.beginPath();
      arc.trail.forEach((p,j)=>{ctx.globalAlpha=(j/arc.trail.length)*0.8;j===0?ctx.moveTo(p.x,p.y):ctx.lineTo(p.x,p.y);});
      ctx.stroke();ctx.restore();
    }
    if(arc.t>=1)waterArcs[i]=createArc();
  });
  particles.forEach((p,i)=>{
    p.x+=p.vx;p.y+=p.vy;p.rot+=p.rotV;p.life++;
    const fadeIn=Math.min(1,p.life/30);const fadeOut=p.life>p.maxLife-40?1-(p.life-(p.maxLife-40))/40:1;
    const a=p.alpha*fadeIn*fadeOut;
    if(a<=0||p.life>=p.maxLife){particles[i]=createParticle();return;}
    if(p.type==='drop')drawDrop(p.x,p.y,p.size,a,p.color);
    else if(p.type==='spark')drawSpark(p.x,p.y,p.size,a,p.color,p.rot);
    else if(p.type==='diamond')drawDiamond(p.x,p.y,p.size,a,p.color,p.rot);
    else if(p.type==='lotus')drawLotus(p.x,p.y,p.size*2,a,p.color);
  });
  requestAnimationFrame(animFrame);
}
animFrame();

document.addEventListener('click',e=>{
  if(e.target.closest('button')||e.target.closest('a')||e.target.closest('input')||e.target.closest('select'))return;
  const r=document.createElement('div');r.className='ripple';
  const size=80+Math.random()*120;
  r.style.cssText=`width:${size}px;height:${size}px;left:${e.clientX-size/2}px;top:${e.clientY-size/2}px;animation:rippleOut ${0.8+Math.random()*0.4}s ease-out forwards`;
  document.getElementById('ripples').appendChild(r);setTimeout(()=>r.remove(),1400);
});

const floaterContainer=document.getElementById('floaters');
const FLOATER_EMOJIS=['💧','🌸','✨','💦','🌺','⭐','🔵','💎'];
for(let i=0;i<22;i++){
  const f=document.createElement('div');f.className='floater';
  const dur=8+Math.random()*18;const delay=-Math.random()*20;
  const drift=((Math.random()-.5)*150)+'px';const spin=((Math.random()-.5)*720)+'deg';
  const size=0.6+Math.random()*1.4;
  f.style.cssText=`left:${Math.random()*100}%;font-size:${size}rem;--drift:${drift};--spin:${spin};animation-duration:${dur}s;animation-delay:${delay}s;`;
  f.textContent=FLOATER_EMOJIS[Math.floor(Math.random()*FLOATER_EMOJIS.length)];
  floaterContainer.appendChild(f);
}

const CAT={
  food:{label:'餐飲',tc:'tag-food',icon:'🍽'},
  transport:{label:'交通',tc:'tag-transport',icon:'🚕'},
  leisure:{label:'娛樂',tc:'tag-leisure',icon:'🎯'},
  hotel:{label:'飯店',tc:'tag-hotel',icon:'🏨'},
  spa:{label:'按摩',tc:'tag-spa',icon:'💆'},
  shopping:{label:'購物',tc:'tag-shopping',icon:'🛍'},
  night:{label:'夜生活',tc:'tag-night',icon:'🌙'},
  flight:{label:'航班',tc:'tag-flight',icon:'✈️'},
};
const DNAMES=['One','Two','Three','Four','Five'];

const DEFAULT={
  title:'Bangkok 2026',
  days:[
    {id:1,label:'Day 1 抵達',date:'04/10 (五) 抵達曼谷',activities:[
      {id:'1-1',time:'08:20 – 11:10',name:'TPE → BKK 飛行',cat:'flight',tags:['航班','2h 50m'],price:0,map:'https://maps.google.com/?q=Suvarnabhumi+Airport+Bangkok'},
      {id:'1-2',time:'11:10 – 13:00',name:'前往 Nana BTS',cat:'transport',tags:['交通','BTS'],price:0,map:'https://maps.google.com/?q=Nana+BTS+Station+Bangkok'},
      {id:'1-3',time:'13:00 – 13:15',name:'代購商品',cat:'shopping',tags:['購物'],price:0,map:''},
      {id:'1-4',time:'13:15 – 13:50',name:'前往朱拉 50 巷',cat:'transport',tags:['交通'],price:0,map:'https://maps.google.com/?q=Chulalongkorn+Soi+50+Bangkok'},
      {id:'1-5',time:'13:50 – 14:30',name:'朱拉 50 巷午餐',cat:'food',tags:['午餐','泰式'],price:0,map:'https://maps.google.com/?q=Chulalongkorn+Soi+50+Bangkok'},
      {id:'1-6',time:'14:30 – 17:00',name:'Hilton Silom Check-in ＆ 休息',cat:'hotel',tags:['飯店','Hilton'],price:0,map:'https://maps.google.com/?q=Hilton+Millennium+Bangkok+Silom'},
      {id:'1-7',time:'17:00 – 18:00',name:'飯店健身房',cat:'leisure',tags:['運動'],price:0,map:''},
      {id:'1-8',time:'18:00 – 20:00',name:'Maxwell Onsen ＋ 晚餐',cat:'spa',tags:['溫泉','晚餐'],price:0,map:'https://maps.google.com/?q=Maxwell+Onsen+Bangkok'},
      {id:'1-9',time:'21:00 –',name:'夜生活',cat:'night',tags:['夜生活'],price:0,map:''},
    ]},
    {id:2,label:'Day 2 夜市',date:'04/11 (六) 河濱夜市＋郵輪',activities:[
      {id:'2-1',time:'11:00 – 11:30',name:'前往 Seacon Bangkae',cat:'transport',tags:['交通'],price:0,map:'https://maps.google.com/?q=Seacon+Bangkae+Mall+Bangkok'},
      {id:'2-2',time:'11:30 – 12:30',name:'เตี๋ยวบางกอก ซีคอนบางแค',cat:'food',tags:['午餐','泰式麵'],price:0,map:'https://maps.google.com/?q=Seacon+Bangkae+Mall+Bangkok'},
      {id:'2-3',time:'12:30 – 13:00',name:'百貨晃晃',cat:'shopping',tags:['購物'],price:0,map:''},
      {id:'2-4',time:'13:00 – 15:00',name:'Space & Time Cube+',cat:'leisure',tags:['娛樂'],price:796,map:'https://maps.google.com/?q=Space+and+Time+Cube+Bangkok'},
      {id:'2-5',time:'16:00 – 16:30',name:'前往 Asiatique 河濱夜市',cat:'transport',tags:['交通'],price:0,map:'https://maps.google.com/?q=Asiatique+The+Riverfront+Bangkok'},
      {id:'2-6',time:'16:30 – 17:30',name:'Asiatique 夜市晃晃',cat:'leisure',tags:['夜市'],price:0,map:'https://maps.google.com/?q=Asiatique+The+Riverfront+Bangkok'},
      {id:'2-7',time:'17:30 – 19:30',name:'Samadul Thai Massage（腳底）',cat:'spa',tags:['按摩','泰式'],price:0,map:'https://maps.google.com/?q=Samadul+Massage+Asiatique+Bangkok'},
      {id:'2-8',time:'19:30 – 22:00',name:'郵輪晚餐（報到＋用餐）',cat:'food',tags:['晚餐','郵輪'],price:1507,map:'https://maps.google.com/?q=Asiatique+The+Riverfront+Bangkok'},
      {id:'2-9',time:'22:00 –',name:'回飯店＋夜生活',cat:'night',tags:['夜生活'],price:0,map:''},
    ]},
    {id:3,label:'Day 3 市場',date:'04/12 (日) 購物＋洽圖洽',activities:[
      {id:'3-1',time:'11:00 – 12:00',name:'前往 Jey Spa',cat:'transport',tags:['交通'],price:0,map:'https://maps.google.com/?q=Jey+Spa+Bangkok'},
      {id:'3-2',time:'12:00 – 13:00',name:'Jey Spa 按摩',cat:'spa',tags:['按摩'],price:0,map:'https://maps.google.com/?q=Jey+Spa+Bangkok'},
      {id:'3-3',time:'13:00 – 14:00',name:'KrobKun 吃午餐',cat:'food',tags:['午餐','泰式'],price:0,map:'https://maps.google.com/?q=Krobkun+Restaurant+Bangkok'},
      {id:'3-4',time:'14:00 – 16:00',name:'CentralWorld 中央世界採購',cat:'shopping',tags:['購物','百貨'],price:0,map:'https://maps.google.com/?q=CentralWorld+Bangkok'},
      {id:'3-5',time:'16:00 – 16:30',name:'前往洽圖洽市集',cat:'transport',tags:['交通'],price:0,map:'https://maps.google.com/?q=Chatuchak+Weekend+Market+Bangkok'},
      {id:'3-6',time:'16:30 – 18:00',name:'洽圖洽市集＋晚餐',cat:'leisure',tags:['市集','晚餐'],price:0,map:'https://maps.google.com/?q=Chatuchak+Weekend+Market+Bangkok'},
      {id:'3-7',time:'18:00 – 20:00',name:'回飯店休息',cat:'hotel',tags:['飯店'],price:0,map:''},
      {id:'3-8',time:'20:00 –',name:'找朋友＋夜生活',cat:'night',tags:['夜生活'],price:0,map:''},
    ]},
    {id:4,label:'Day 4 潑水節',date:'04/13 (一) 潑水節 🎉',activities:[
      {id:'4-1',time:'11:00 – 12:00',name:'麥當勞吃午餐',cat:'food',tags:['午餐','速食'],price:0,map:'https://maps.google.com/?q=McDonald+Silom+Bangkok'},
      {id:'4-2',time:'12:00 – 15:00',name:'享受潑水節氛圍 💦',cat:'leisure',tags:['節慶','Songkran'],price:0,map:'https://maps.google.com/?q=Silom+Road+Bangkok'},
      {id:'4-3',time:'15:00 – 16:00',name:'回飯店休息',cat:'hotel',tags:['飯店'],price:0,map:''},
      {id:'4-4',time:'16:00 – 18:30',name:'1/0 Sauna BKK',cat:'spa',tags:['三溫暖','桑拿'],price:0,map:'https://maps.google.com/?q=1/0+Sauna+Bangkok'},
      {id:'4-5',time:'18:30 – 21:00',name:'YOU&I Premium Suki Buffet（ICS 4F）',cat:'food',tags:['晚餐','壽喜燒','Buffet'],price:901,map:'https://maps.google.com/?q=ICS+Shopping+Center+Silom+Bangkok'},
      {id:'4-6',time:'21:30 –',name:'飯店休息＋夜生活',cat:'night',tags:['夜生活'],price:0,map:''},
    ]},
    {id:5,label:'Day 5 返程',date:'04/14 (二) 返台',activities:[
      {id:'5-1',time:'10:30 – 11:30',name:'起床洗漱＋Checkout',cat:'hotel',tags:['退房'],price:0,map:''},
      {id:'5-2',time:'11:30 – 13:00',name:'前往機場',cat:'transport',tags:['交通'],price:0,map:'https://maps.google.com/?q=Suvarnabhumi+Airport+Bangkok'},
      {id:'5-3',time:'13:00 – 16:45',name:'機場貴賓室＋午餐',cat:'leisure',tags:['貴賓室','午餐'],price:0,map:'https://maps.google.com/?q=Suvarnabhumi+Airport+Bangkok'},
      {id:'5-4',time:'16:45 – 21:35',name:'BKK → TPE 返程 🏠',cat:'flight',tags:['航班','回家'],price:0,map:'https://maps.google.com/?q=Suvarnabhumi+Airport+Bangkok'},
    ]},
  ]
};

let data=loadData(),curDay=1,editOn=false,costOn=false;

function loadData(){
  try{const s=localStorage.getItem('bkk26_v2');if(s)return JSON.parse(s);}catch(e){}
  return JSON.parse(JSON.stringify(DEFAULT));
}
function save(){try{localStorage.setItem('bkk26_v2',JSON.stringify(data));}catch(e){}}
function render(){renderTabs();renderMain();}

function renderTabs(){
  document.getElementById('tabs').innerHTML=data.days.map(d=>
    `<div class="tab${d.id===curDay?' active':''}" onclick="switchDay(${d.id})">${d.label}</div>`
  ).join('');
}

function renderMain(){
  const m=document.getElementById('main');
  m.innerHTML=data.days.map(d=>`
    <div class="day-content${d.id===curDay?' active':''}" id="dc-${d.id}">
      <div class="day-header">
        <div class="day-num">0${d.id}</div>
        <div>
          <div class="day-label">Day ${DNAMES[d.id-1]||d.id}</div>
          <div class="day-date">${d.date}</div>
          <div class="day-count">${d.activities.length} 個行程</div>
        </div>
      </div>
      ${renderCS(d)}
      ${costOn?renderCP():''}
      ${d.activities.map(a=>renderAct(a,d.id)).join('')}
      ${editOn?`<button class="add-act-btn" onclick="addAct(${d.id})">💦 新增行程</button>`:''}
    </div>`
  ).join('');
}

function renderCS(d){
  const p=d.activities.filter(a=>a.price>0);
  if(!p.length)return '';
  return `<div class="cost-summary">${p.map(a=>`<div class="cs-item"><span class="cs-val">$${a.price.toLocaleString()}</span><span class="cs-label">${a.name.substring(0,7)}…/人</span></div>`).join('')}</div>`;
}

function renderCP(){
  const pax=parseInt(document.getElementById('paxVal')?.value||1)||1;
  let all=[];data.days.forEach(d=>d.activities.filter(a=>a.price>0).forEach(a=>all.push({name:a.name,price:a.price,day:d.id})));
  const total=all.reduce((s,i)=>s+i.price,0)*pax;
  const rows=all.length?all.map(i=>`<div class="cp-row"><span class="cp-row-day">D${i.day}</span><span class="cp-row-name">${i.name}</span><span class="cp-row-amt">$${(i.price*pax).toLocaleString()}</span></div>`).join(''):`<div class="cp-empty">尚無記錄費用</div>`;
  return `<div class="cost-panel show">
    <div class="cp-title">💰 費用試算</div>
    <div class="cp-pax"><label>人數</label><input type="number" id="paxVal" value="${pax}" min="1" max="30" oninput="renderMain()"><span style="font-size:.72rem;color:rgba(180,240,255,0.5)">人</span></div>
    <div>${rows}</div>
    <div class="cp-total"><div><div class="cp-total-label">總費用（已知項目）</div><div class="cp-total-note">每人 × ${pax} 人</div></div><div class="cp-total-val">$${total.toLocaleString()}</div></div>
  </div>`;
}

function renderAct(a,dayId){
  const m=CAT[a.cat]||CAT.leisure;
  const tags=a.tags.map(t=>`<span class="tag ${m.tc}">${t}</span>`).join('');
  const mapBtn=a.map?`<a href="${a.map}" target="_blank" class="map-link">📍 地圖</a>`:'';
  const price=a.price>0?`<div class="act-price">💰 $${a.price.toLocaleString()} / 人</div>`:'';
  const editBtn=editOn?`<button class="edit-btn" onclick="toggleEF('${a.id}')">✏️ 編輯</button>`:'';
  const form=editOn?renderEF(a,dayId):'';
  return `<div class="activity"><div class="tl-col"><div class="tl-dot"></div><div class="tl-line"></div></div>
    <div class="activity-card ${a.cat}">${editBtn}
      <div class="act-time">${m.icon} ${a.time}</div>
      <div class="act-name">${a.name}</div>
      <div class="act-meta">${tags}${mapBtn}</div>${price}${form}
    </div></div>`;
}

function renderEF(a,dayId){
  const opts=Object.entries(CAT).map(([k,v])=>`<option value="${k}"${a.cat===k?' selected':''}>${v.icon} ${v.label}</option>`).join('');
  return `<div class="edit-form" id="ef-${a.id}">
    <div><div class="ef-label">時間</div><input class="ef-input" id="et-${a.id}" value="${a.time}"></div>
    <div><div class="ef-label">名稱</div><input class="ef-input" id="en-${a.id}" value="${a.name}"></div>
    <div class="ef-row2">
      <div><div class="ef-label">類別</div><select class="ef-input" id="ec-${a.id}">${opts}</select></div>
      <div><div class="ef-label">費用/人</div><input class="ef-input" id="ep-${a.id}" type="number" value="${a.price}"></div>
    </div>
    <div><div class="ef-label">Google Maps 連結</div><input class="ef-input" id="em-${a.id}" value="${a.map}" placeholder="https://maps.google.com/..."></div>
    <div class="ef-actions">
      <button class="ef-del" onclick="delAct('${a.id}',${dayId})">🗑</button>
      <button class="ef-cancel" onclick="toggleEF('${a.id}')">取消</button>
      <button class="ef-save" onclick="saveAct('${a.id}',${dayId})">儲存 💾</button>
    </div></div>`;
}

function switchDay(id){curDay=id;render();window.scrollTo({top:0,behavior:'smooth'});}

function toggleEdit(){
  editOn=!editOn;
  const btn=document.getElementById('btnEdit');
  btn.classList.toggle('on',editOn);
  btn.innerHTML=editOn
    ?`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="20 6 9 17 4 12"/></svg> 完成編輯`
    :`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M11 4H4a2 2 0 00-2 2v14a2 2 0 002 2h14a2 2 0 002-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 013 3L12 15l-4 1 1-4 9.5-9.5z"/></svg> 編輯行程`;
  render();
  if(!editOn){save();showToast('✅ 行程已儲存 💾');}
}

function toggleCost(){
  costOn=!costOn;
  document.getElementById('btnCost').classList.toggle('on',costOn);
  render();
}

function toggleEF(id){const f=document.getElementById('ef-'+id);if(f)f.classList.toggle('show');}

function saveAct(id,dayId){
  const day=data.days.find(d=>d.id===dayId);
  const act=day.activities.find(a=>a.id===id);
  act.time=document.getElementById('et-'+id).value;
  act.name=document.getElementById('en-'+id).value;
  act.cat=document.getElementById('ec-'+id).value;
  act.price=parseInt(document.getElementById('ep-'+id).value)||0;
  act.map=document.getElementById('em-'+id).value;
  act.tags=[CAT[act.cat]?.label||act.cat];
  save();render();showToast('✅ 已更新！');
}
function delAct(id,dayId){
  if(!confirm('確定刪除？'))return;
  data.days.find(d=>d.id===dayId).activities=data.days.find(d=>d.id===dayId).activities.filter(a=>a.id!==id);
  save();render();showToast('🗑 已刪除');
}
function addAct(dayId){
  const nid=`${dayId}-${Date.now()}`;
  data.days.find(d=>d.id===dayId).activities.push({id:nid,time:'00:00 – 00:00',name:'新行程',cat:'leisure',tags:['娛樂'],price:0,map:''});
  save();render();
  setTimeout(()=>{const f=document.getElementById('ef-'+nid);if(f){f.classList.add('show');f.scrollIntoView({behavior:'smooth',block:'center'});}},80);
}

function openNotes(){renderNotes();document.getElementById('notesModal').classList.add('show');}
function closeNotes(){document.getElementById('notesModal').classList.remove('show');}
function renderNotes(){
  const list=document.getElementById('notesList');
  if(!data.notes||!data.notes.length){
    list.innerHTML=`<div style="color:rgba(180,240,255,0.35);font-size:.78rem;padding:10px 0;text-align:center">還沒有備註，快來新增第一條吧！</div>`;
    return;
  }
  list.innerHTML=data.notes.map((n,i)=>`
    <div style="display:flex;align-items:flex-start;gap:8px;padding:9px 12px;background:rgba(0,200,230,0.07);border:1px solid rgba(0,200,230,0.15);border-radius:10px;margin-bottom:7px">
      <span style="font-size:.75rem;color:rgba(180,240,255,0.8);flex:1;line-height:1.5">${n.text}</span>
      <span style="font-size:.6rem;color:rgba(180,240,255,0.3);white-space:nowrap;margin-top:2px">${n.date}</span>
      <button onclick="delNote(${i})" style="background:rgba(255,80,80,0.15);border:1px solid rgba(255,80,80,0.25);color:#FF8080;border-radius:6px;padding:2px 7px;cursor:pointer;font-size:.65rem;flex-shrink:0">✕</button>
    </div>`).join('');
}
function addNote(){
  const inp=document.getElementById('noteInput');const txt=inp.value.trim();if(!txt)return;
  if(!data.notes)data.notes=[];
  const now=new Date();
  data.notes.unshift({text:txt,date:`${now.getMonth()+1}/${now.getDate()} ${now.getHours().toString().padStart(2,'0')}:${now.getMinutes().toString().padStart(2,'0')}`});
  inp.value='';save();renderNotes();showToast('📝 備註已新增');
}
function delNote(i){data.notes.splice(i,1);save();renderNotes();showToast('🗑 已刪除');}

let _tt;
function showToast(msg){
  const t=document.getElementById('toast');t.textContent=msg;t.classList.add('show');
  clearTimeout(_tt);_tt=setTimeout(()=>t.classList.remove('show'),2400);
}

render();
</script>

</body>
</html>