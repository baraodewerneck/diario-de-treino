# Evolução da carga

Maior carga de trabalho por semana (semanas iniciadas na segunda-feira). Escolha o exercício na lista.

```dataviewjs
const pad=n=>String(n).padStart(2,'0');
const P=s=>{const a=s.split('-');return new Date(+a[0],a[1]-1,+a[2])};
const iso=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
const addD=(s,n)=>{const d=P(s);d.setDate(d.getDate()+n);return iso(d)};
const mon=s=>{const d=P(s);d.setDate(d.getDate()-((d.getDay()+6)%7));return iso(d)};
const fmt=s=>s.slice(8,10)+'/'+s.slice(5,7);
const fN=v=>(Math.round(v*10)/10).toString().replace('.',',');
const num=v=>typeof v==='number'?v:parseFloat(String(v).replace(',','.'));
const ds=v=>v&&v.toISODate?v.toISODate():String(v).slice(0,10);
const today=iso(new Date());
function chart(pts,o){
const W=340,H=170,L=36,R=12,T=16,B=26,n=o.labels.length;
if(!pts.length)return '<p style="color:var(--text-muted)">Sem registros ainda.</p>';
const vs=pts.map(p=>p.v);if(o.avg!=null)vs.push(o.avg);
let lo=Math.min(...vs),hi=Math.max(...vs);if(hi-lo<1){lo-=.5;hi+=.5}
const pd=(hi-lo)*.18;lo-=pd;hi+=pd;
const X=i=>n==1?(L+W-R)/2:L+i*(W-L-R)/(n-1),Y=v=>T+(hi-v)/(hi-lo)*(H-T-B);
const mu='fill:var(--text-muted);font-size:11px';
let s='<svg viewBox="0 0 '+W+' '+H+'" style="width:100%;max-width:560px">';
for(let k=0;k<3;k++){const v=lo+(hi-lo)*k/2,y=Y(v);s+='<line x1="'+L+'" x2="'+(W-R)+'" y1="'+y+'" y2="'+y+'" stroke="var(--background-modifier-border)"/><text x="'+(L-5)+'" y="'+(y+4)+'" text-anchor="end" style="'+mu+'">'+fN(v)+'</text>'}
o.labels.forEach((l,i)=>{s+='<text x="'+X(i)+'" y="'+(H-8)+'" text-anchor="middle" style="'+mu+'">'+l+'</text>'});
if(o.avg!=null)s+='<line x1="'+L+'" x2="'+(W-R)+'" y1="'+Y(o.avg)+'" y2="'+Y(o.avg)+'" stroke="var(--color-green)" stroke-width="2" stroke-dasharray="5 4"/><text x="'+(W-R)+'" y="'+(Y(o.avg)-5)+'" text-anchor="end" style="fill:var(--color-green);font-size:11px;font-weight:600">média '+fN(o.avg)+'</text>';
s+='<polyline fill="none" stroke="var(--interactive-accent)" stroke-width="2.5" points="'+pts.map(p=>X(p.i)+','+Y(p.v)).join(' ')+'"/>';
pts.forEach(p=>{s+='<circle cx="'+X(p.i)+'" cy="'+Y(p.v)+'" r="4" fill="var(--interactive-accent)"/><text x="'+X(p.i)+'" y="'+(Y(p.v)-8)+'" text-anchor="middle" style="fill:var(--text-normal);font-size:11px">'+fN(p.v)+'</text>'});
return s+'</svg>'}
const EX=[["Upper","Supino Inclinado com Halteres"],["Upper","Puxada Alta Pegada Pronada"],["Upper","Elevação Lateral com Halteres"],["Upper","Rosca Direta com Barra W"],["Upper","Tríceps Testa na Polia"],["Lower","Agachamento Livre com Barra"],["Lower","Cadeira Extensora"],["Lower","Stiff com Halteres / Barra"],["Lower","Gêmeos em Pé no Aparelho"],["Push","Supino Reto com Barra"],["Push","Crossover na Polia Média"],["Push","Desenvolvimento com Halteres"],["Push","Tríceps Corda na Polia"],["Pull","Remada Curvada com Barra"],["Pull","Pulldown na Polia (Braços Estendidos)"],["Pull","Crucifixo Invertido no Pec Deck"],["Pull","Rosca Inclinada com Halteres"],["Legs","Leg Press 45°"],["Legs","Passada / Afundo com Halteres"],["Legs","Mesa Flexora"],["Legs","Gêmeos Sentado (Aparelho)"]];
const rows=dv.pages('"Treinos"').file.lists.array().filter(l=>l.ex&&l.carga!=null&&!isNaN(num(l.carga))).map(l=>({d:l.path.split('/').pop().slice(0,10),ex:String(l.ex).trim(),w:num(l.carga)}));
const series=n=>{const m={};rows.filter(r=>r.ex===n).forEach(r=>{const k=mon(r.d);m[k]=Math.max(m[k]||0,r.w)});return Object.keys(m).sort().map(k=>[k,m[k]])};
let cur=0,wk=mon(today);
const root=dv.container.createEl('div');
const sel=root.createEl('select');EX.forEach((e,i)=>sel.createEl('option',{text:e[0]+' · '+e[1],value:String(i)}));
sel.onchange=()=>{cur=+sel.value;draw()};
const ch=root.createEl('div');
const nav=root.createEl('div');nav.style.cssText='display:flex;justify-content:space-between;align-items:center;margin:12px 0';
const bp=nav.createEl('button',{text:'‹'}),lb=nav.createEl('b'),bn=nav.createEl('button',{text:'›'});
bp.onclick=()=>{wk=addD(wk,-7);draw()};bn.onclick=()=>{wk=addD(wk,7);draw()};
const ls=root.createEl('div');
function draw(){
const sr=series(EX[cur][1]).slice(-12);
ch.innerHTML=chart(sr.map((a,i)=>({i,v:a[1]})),{labels:sr.map(a=>fmt(a[0]))});
lb.textContent=fmt(wk)+' – '+fmt(addD(wk,6));
const days=new Set(rows.filter(r=>mon(r.d)===wk).map(r=>r.d));
let h='<p>'+days.size+(days.size==1?' treino':' treinos')+' nesta semana.</p><table><tr><th>Exercício</th><th>Carga</th><th>vs. semana anterior</th></tr>';
let any=false;
EX.forEach(e=>{const s=series(e[1]),c=s.find(a=>a[0]===wk);if(!c)return;any=true;const pv=s.filter(a=>a[0]<wk).pop();let d='';
if(pv){const df=c[1]-pv[1];d=df==0?'= '+fN(pv[1]):'<span style="color:var(--color-'+(df>0?'green':'red')+')">'+(df>0?'▲ +':'▼ ')+fN(df)+'</span>'}
h+='<tr><td>'+e[1]+' <small style="color:var(--text-muted)">'+e[0]+'</small></td><td><b>'+fN(c[1])+' kg</b></td><td>'+d+'</td></tr>'});
ls.innerHTML=any?h+'</table>':h+'</table><p style="color:var(--text-muted)">Nenhum treino registrado nesta semana.</p>'}
draw();
```
