# Peso corporal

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
const W={};
dv.current().file.lists.array().forEach(l=>{if(l.data&&l.peso!=null){const v=num(l.peso);if(!isNaN(v))W[ds(l.data)]=v}});
const avgOf=s=>{let t=0,c=0;for(let i=0;i<7;i++){const v=W[addD(s,i)];if(v!=null){t+=v;c++}}return c?t/c:null};
let wk=mon(today);
const root=dv.container.createEl('div');
const nav=root.createEl('div');nav.style.cssText='display:flex;justify-content:space-between;align-items:center;margin:8px 0';
const bp=nav.createEl('button',{text:'‹'}),lb=nav.createEl('b'),bn=nav.createEl('button',{text:'›'});
bp.onclick=()=>{wk=addD(wk,-7);draw()};bn.onclick=()=>{wk=addD(wk,7);draw()};
const ch=root.createEl('div'),inf=root.createEl('p'),ls=root.createEl('div');
function draw(){
lb.textContent=fmt(wk)+' – '+fmt(addD(wk,6));
const pts=[];for(let i=0;i<7;i++){const v=W[addD(wk,i)];if(v!=null)pts.push({i,v})}
const a=avgOf(wk),p=avgOf(addD(wk,-7));
ch.innerHTML=chart(pts,{labels:['Seg','Ter','Qua','Qui','Sex','Sáb','Dom'],avg:a});
inf.innerHTML=a==null?'':'<b>Média da semana: '+fN(a)+' kg</b>'+(p!=null?' ('+(a-p>=0?'+':'')+fN(a-p)+' kg vs. semana anterior)':'');
const ws=[...new Set(Object.keys(W).map(mon))].sort().reverse().slice(0,8);
ls.innerHTML=ws.length?'<h4>Médias semanais</h4><table><tr><th>Semana de</th><th>Média</th><th>Variação</th></tr>'+ws.map(s=>{const x=avgOf(s),y=avgOf(addD(s,-7));return '<tr><td>'+fmt(s)+'</td><td><b>'+fN(x)+' kg</b></td><td>'+(y!=null?(x-y>=0?'+':'')+fN(x-y):'')+'</td></tr>'}).join('')+'</table>':''}
draw();
```

## Registro

Adicione uma linha por pesagem, no formato `- [data:: AAAA-MM-DD] [peso:: 75.4]`. Para apagar um registro, apague a linha.

