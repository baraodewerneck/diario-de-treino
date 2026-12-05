# Trocar o usuário ou a senha do app

O app não guarda a senha, só um hash dela (constante `AUTH` no `index.html`). Para trocar, gere um hash novo e substitua essa linha. A senha nunca deve ser escrita em nenhum arquivo do repositório, que é público.

1. Abra o app no computador, pelo endereço do GitHub Pages, no Chrome ou no Edge.
2. Aperte **F12** e vá na aba **Console** (painel de comandos do navegador).
3. Cole o código abaixo e aperte Enter. Ele pede o usuário e a senha em duas caixas e não envia nada para a internet.

```js
(async()=>{const u=prompt('Usuário'),p=prompt('Senha');if(!u||!p)return;
const s=crypto.getRandomValues(new Uint8Array(16)),i=600000,h=b=>[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('');
const k=await crypto.subtle.importKey('raw',new TextEncoder().encode(u.trim().toLowerCase()+'\n'+p),'PBKDF2',false,['deriveBits']);
const d=await crypto.subtle.deriveBits({name:'PBKDF2',hash:'SHA-256',salt:s,iterations:i},k,256);
console.log("const AUTH={s:'"+h(s)+"',i:"+i+",v:'"+h(await crypto.subtle.digest('SHA-256',d))+"'},AK='ft1_auth';")})();
```

4. Copie a linha que aparece (começa com `const AUTH=`).
5. No `index.html`, troque a linha que começa com `const AUTH=` pela copiada.
6. No `sw.js`, suba a versão do cache (`diario-vN` para `diario-vN+1`).
7. Publique. Depois de 1 a 2 minutos, abra o app duas vezes. Quem estava conectado precisa entrar de novo com a senha nova.

Dica: use uma senha longa (uma frase de 4 ou 5 palavras, por exemplo). Como o hash fica público no repositório, uma senha curta pode ser adivinhada por tentativa.
