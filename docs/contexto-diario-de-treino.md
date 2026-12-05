# Diário de Treino: contexto do projeto

Documento de referência do projeto. Versão atual do app: **v8** (dezembro de 2026).

## Visão geral
Webapp pessoal, instalável no Android como PWA, para registrar treinos da ficha ULPPL de 5 dias (Upper, Lower, Push, Pull, Legs). Registra carga por exercício (com aquecimento no primeiro exercício do dia), mostra a evolução por semana, controla o peso corporal com média semanal e marca os dias treinados num calendário anual. Dieta e metodologia do PDF original foram ignoradas de propósito.

- Repositório: https://github.com/baraodewerneck/diario-de-treino (público, branch `main`)
- Publicado em: https://baraodewerneck.github.io/diario-de-treino/ (GitHub Pages, pasta raiz da `main`)
- Autor e único usuário: Filipe. Trabalha com design gráfico e estuda eletrotécnica.

## Funcionalidades (v8)
- **Login:** tela de usuário e senha ao abrir; "Manter conectado neste aparelho" (padrão marcado); botão "Sair do app" na aba Ano. Sair não apaga dados.
- **Treino:** escolha do dia e da data; carga de trabalho por exercício; dois campos de aquecimento só no primeiro exercício do dia; botões − e + com passo de 1, 2,5 ou 5 kg; barra de progresso do dia; valores em cinza mostram a última carga; nome de cada exercício editável (botão de lápis); cronômetro de descanso por exercício (−15 s, +15 s, som, vibração e tela acesa); número do exercício vira ✓ quando a carga é preenchida; selo "Recorde" quando a carga supera todas as anteriores (calculado do histórico) e aviso ao salvar; cronômetro com anel circular.
- **Evolução:** gráfico da maior carga por semana por exercício; visão da semana com ▲/▼ em relação à semana anterior; navegação entre semanas; indicadores Recorde, Última e Desde o início; gráfico com área preenchida e destaque no maior valor; selo de recorde na visão da semana.
- **Peso:** registro por data; gráfico de segunda a domingo com linha da média da semana; comparação com a semana anterior; histórico das últimas 8 médias semanais.
- **Ano:** habit tracker com os 12 meses; salvar um treino marca o dia; marcar ou desmarcar manualmente; backup em arquivo (exportar, compartilhar e importar `.json`).
- **Geral:** funciona offline; animações nas trocas de aba, botões, exercícios concluídos, recordes e cronômetro (todas respeitam "reduzir movimento"); tema claro e escuro automático; ajustes de comportamento nativo no celular.

## A ficha (fonte dos exercícios)
Formato: exercício, séries, repetições, RIR, descanso. O primeiro exercício de cada dia tem 2 campos de aquecimento.

| Dia | Exercícios |
|---|---|
| 1 Upper | Supino Inclinado com Halteres 5×8–10 · Puxada Alta Pegada Pronada 5×8–10 · Elevação Lateral com Halteres 3×12–15 · Rosca Direta com Barra W 3×10–12 · Tríceps Testa na Polia 3×10–12 |
| 2 Lower | Agachamento Livre com Barra 4×6–8 · Cadeira Extensora 3×10–12 · Stiff com Halteres / Barra 5×8–10 · Gêmeos em Pé no Aparelho 4×12–15 |
| 3 Push | Supino Reto com Barra 4×6–8 · Crossover na Polia Média 3×12–15 · Desenvolvimento com Halteres 4×8–10 · Tríceps Corda na Polia 4×10–12 |
| 4 Pull | Remada Curvada com Barra 4×8–10 · Pulldown na Polia (Braços Estendidos) 3×12–15 · Crucifixo Invertido no Pec Deck 3×12–15 · Rosca Inclinada com Halteres 4×10–12 |
| 5 Legs | Leg Press 45° 4×8–10 · Passada / Afundo com Halteres 3×10–12 por perna · Mesa Flexora 5×10–12 · Gêmeos Sentado (Aparelho) 4×12–15 |

Descansos: de 1,5 min (isoladores) a 2,5–3 min (compostos pesados). O cronômetro usa o maior valor da faixa. A ficha completa, estruturada, está em `dados/ficha.json`.

## Estrutura do repositório
```
index.html                 app inteiro (HTML + CSS + JS)
sw.js                      service worker (cache offline; nome diario-vN)
manifest.webmanifest       nome, cores e ícones do app instalável
icon-192.png, icon-512.png, icon-maskable-512.png
README.md, CHANGELOG.md
dados/ficha.json           ficha em formato estruturado
docs/                      passo a passo do GitHub Pages e da importação Obsidian/Notion
obsidian/Diario de Treino/ versão para Obsidian (Dataview): ficha, modelos e painéis
notion/                    4 CSVs para importar no Notion
```

## Como o app funciona por dentro
- **Estado:** uma variável global `S`, salva em `localStorage` na chave `ft1` a cada alteração.
  - `S.sessions[AAAA-MM-DD] = { day: 0–4, ex: { "d0e0": { w, a1?, a2? } } }` (`w` carga de trabalho, `a1`/`a2` aquecimentos, em kg)
  - `S.weights[AAAA-MM-DD] = número` (kg)
  - `S.habit[AAAA-MM-DD] = true`
  - `S.names[id] = "nome personalizado"`
  - `S.step` (passo da carga) e `S.lastBackup` (data do último backup)
- **Login (v8):** o código guarda só `AUTH = {s: salt, i: iterações, v: hash}`. Ao entrar, o app calcula a chave PBKDF2-SHA256 (600 mil iterações) de `usuário (sem espaços, minúsculo) + "\n" + senha` com o salt e compara o SHA-256 dessa chave com `v`. A chave vai para `ft1_auth` no `localStorage` (ou `sessionStorage` se "Manter conectado" estiver desmarcado); na abertura, o app confere o SHA-256 dela de novo. `ft1_auth` fica fora do `S` e do backup. Para trocar usuário ou senha: `docs/trocar-senha.md` (nunca escrever a senha em texto no repositório).
- **IDs de exercício:** `d{dia}e{posição}` a partir de 0 (por exemplo `d0e0` é o Supino Inclinado). O histórico depende deles. O nome exibido vem de `S.names[id]` ou do nome da ficha.
- **Semana:** começa na segunda-feira. As datas são texto `AAAA-MM-DD`, calculadas no fuso local.
- **Rascunhos:** o que é digitado e ainda não salvo fica em memória (`DR`) e sobrevive à troca de abas, mas não a recarregar a página.
- **Renderização:** cada aba é uma função que devolve HTML (`rT` treino, `rP` evolução, `rW` peso, `rY` ano); `R()` redesenha. Gráficos são SVG gerados no código.
- **Backup:** arquivo `diario-treino-backup-AAAA-MM-DD.json` com todo o `S`. A importação valida `sessions`, `weights` e `habit` e substitui os dados atuais.
- **Design:** fonte Barlow / Barlow Condensed; paleta laranja (`#c2410c` no claro, `#fb923c` no escuro) e verde para concluído, âmbar para recordes; fundo escuro `#0b0f17` e cartões `#151a23`; cartões com raio de 16 px e sombra suave no claro; variáveis CSS; tema segue o sistema. Referências visuais: Hevy, Strong e Fitbod.

## Publicação e atualização
1. Alterar os arquivos (nunca esquecer o `sw.js`: subir `diario-vN` para `diario-vN+1` quando o `index.html` mudar).
2. Commit direto na `main`. O GitHub Pages publica em 1 a 2 minutos (aba Actions do repositório mostra o andamento).
3. No celular, fechar e abrir o app duas vezes para carregar a versão nova.
- Os dados ficam só no aparelho: limpar dados do navegador ou desinstalar o app apaga o histórico. Exportar o backup de vez em quando.
- Se o ícone do app instalado não atualizar, reinstalar o app (depois de exportar o backup).

## Histórico de versões
- **v1** registro de carga e aquecimento, evolução, peso, habit tracker; pacotes Obsidian e Notion; PWA no GitHub Pages.
- **v2** edição do nome dos exercícios e animações.
- **v3** backup em arquivo.
- **v4** interface renovada (paleta laranja, ícones SVG, progresso do dia, calendário por mês).
- **v5** botões − e + com passo e cronômetro de descanso.
- **v6** ajustes de comportamento nativo no celular (toque, hover, pull-to-refresh, barra de status).
- **v7** visual e animações revisados (exercício concluído, recordes, indicadores da evolução, cronômetro circular, tema escuro mais profundo).
- **v8** tela de login com hash PBKDF2, manter conectado e botão Sair.

## Pontos de atenção (aprendidos no caminho)
- Um `sw.js` vazio (já aconteceu por erro ao regravar o arquivo) quebra o funcionamento offline e as atualizações. Sempre conferir o tamanho do arquivo depois de editar.
- Mudou o `index.html` e esqueceu o cache? O celular continua na versão antiga.
- Compatibilidade de dados vem primeiro: novos campos opcionais, nunca renomear chaves.
- Notificações com o app fechado não são possíveis neste modelo: o cronômetro depende da tela aberta, e o navegador pode atrasar o aviso se a tela for bloqueada.
- O repositório é público: nada de dados pessoais nele.
- O login é só uma barreira de tela: quem lê o código público pode contorná-lo, e o hash publicado permite tentar adivinhar a senha fora do app. Ele impede que alguém com o celular na mão abra o app, não mais que isso. Senha longa deixa a adivinhação inviável.
- Testar em celular real: clarão ao tocar, hover, teclado, área segura, som e vibração só aparecem no aparelho.

## Ideias para o futuro
- Registro por série (repetições feitas e carga por série) e anotações por treino.
- Gráfico de volume semanal (séries × repetições × carga).
- Sincronização entre aparelhos (hoje só por backup manual).
- Lembretes de treino.
- Tela de edição da própria ficha (adicionar, remover e reordenar exercícios).
- Revisão de animações com a skill `/review-animations`.
