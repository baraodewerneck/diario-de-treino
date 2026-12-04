# Dias treinados

Cada nota em `Treinos` cujo nome começa com a data (AAAA-MM-DD) marca o dia.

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
const days=new Set(dv.pages('"Treinos"').file.name.array().filter(n=>/^\d{4}-\d{2}-\d{2}/.test(n)).map(n=>n.slice(0,10)));
const M=['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'];
let yr=new Date().getFullYear();
const root=dv.container.createEl('div');
const nav=root.createEl('div');nav.style.cssText='display:flex;justify-content:space-between;align-items:center;margin:8px 0';
const bp=nav.createEl('button',{text:'‹'}),lb=nav.createEl('b'),bn=nav.createEl('button',{text:'›'});
bp.onclick=()=>{yr--;draw()};bn.onclick=()=>{yr++;draw()};
const g=root.createEl('div');g.style.cssText='display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:12px';
function draw(){
let tot=0,h='';
for(let m=0;m<12;m++){
const off=(new Date(yr,m,1).getDay()+6)%7,dim=new Date(yr,m+1,0).getDate();let c=0,cells='';
for(let i=0;i<off;i++)cells+='<div></div>';
for(let d=1;d<=dim;d++){const k=yr+'-'+pad(m+1)+'-'+pad(d),on=days.has(k);if(on)c++;
cells+='<div style="aspect-ratio:1;border-radius:4px;font-size:10px;display:flex;align-items:center;justify-content:center;'+(on?'background:var(--color-green);color:#fff;font-weight:600':'background:var(--background-secondary);color:var(--text-muted)')+(k===today?';outline:2px solid var(--interactive-accent)':'')+'">'+d+'</div>'}
tot+=c;
h+='<div style="border:1px solid var(--background-modifier-border);border-radius:10px;padding:8px"><div style="display:flex;justify-content:space-between"><b>'+M[m]+'</b><span style="color:var(--text-muted)">'+c+'</span></div><div style="display:grid;grid-template-columns:repeat(7,1fr);gap:3px;margin-top:6px">'+cells+'</div></div>'}
lb.textContent=yr+' · '+tot+(tot==1?' dia treinado':' dias treinados');g.innerHTML=h}
draw();
```
