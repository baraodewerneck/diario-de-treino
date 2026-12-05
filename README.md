# Diário de Treino

Registro de treinos baseado na ficha ULPPL de 5 dias (Upper, Lower, Push, Pull, Legs): carga por exercício, evolução por semana, peso com média semanal e controle de dias treinados no ano. Os dados ficam salvos no próprio aparelho.

## O que há aqui

| Pasta ou arquivo | Conteúdo |
|---|---|
| `index.html`, `manifest.webmanifest`, `sw.js`, `icon-*.png` | App instalável (PWA). É a raiz que o GitHub Pages publica. |
| `obsidian/Diario de Treino/` | Versão para Obsidian: ficha, modelos de treino e painéis (Dataview). |
| `notion/` | Quatro CSVs para importar no Notion: ficha, registro de treino, peso e habit tracker. |
| `dados/ficha.json` | A ficha de treino em formato estruturado (exercícios, séries, repetições, RIR, descanso). |
| `docs/` | Passo a passo de publicação no GitHub Pages e de importação no Obsidian e no Notion. |
| `docs/contexto-diario-de-treino.md`, `docs/instrucoes-do-projeto.md` | Contexto e instruções para o projeto "Diário de Treino" no Claude. Atualizar a cada versão. |
| `CHANGELOG.md` | Histórico das versões do app. |

## Funcionalidades do app
- Cinco treinos com os exercícios da ficha. Carga de trabalho por exercício e dois campos de aquecimento no primeiro exercício de cada dia.
- Nome de cada exercício editável (botão ✎). O histórico continua ligado ao exercício, não ao nome.
- Evolução: gráfico da maior carga por semana e visão semanal com a variação em relação à semana anterior.
- Peso: registro por data, gráfico de segunda a domingo com a média da semana e histórico de médias semanais.
- Habit tracker anual: salvar um treino marca o dia; também dá para marcar e desmarcar manualmente.
- Botões − e + para ajustar a carga (passo de 1, 2,5 ou 5 kg) e cronômetro de descanso por exercício.
- Backup em arquivo: exportar, compartilhar e importar um `.json` com todo o histórico.
- Recordes de carga destacados no treino e na evolução, com indicadores de recorde, última carga e progresso desde o início.
- Animações nas trocas de aba, nos botões, nos exercícios concluídos e no cronômetro, desativadas automaticamente se o aparelho pedir menos movimento.
- Tela de login (usuário e senha) com opção de manter conectado e botão "Sair do app" na aba Ano. Só o hash da senha fica no código; para trocar, veja `docs/trocar-senha.md`.
- Funciona offline depois da primeira abertura.

## Publicar no GitHub Pages
Suba os arquivos da raiz (`index.html`, `manifest.webmanifest`, `sw.js` e os três ícones) para o repositório e ative o Pages em *Settings → Pages* (branch `main`, pasta `/ (root)`). O passo a passo completo está em `docs/publicar-no-github-pages.md`.

## Atualizar o app
1. Altere os arquivos e envie para o repositório.
2. Se mudou o `index.html`, aumente a versão do cache no `sw.js` (por exemplo, `diario-v8` para `diario-v9`). Sem isso, o celular pode continuar com a versão antiga.
3. Abra o app duas vezes no celular para carregar a versão nova.

## Dados e backup
- Tudo fica no navegador onde o app foi instalado. Limpar os dados do navegador ou desinstalar o app apaga o histórico.
- Use *Ano → Backup dos dados → Exportar backup* de vez em quando.
- O login é uma barreira de tela no aparelho, não uma proteção de servidor: o site é estático e o código é público. Os dados nunca saem do aparelho.
- As versões do Obsidian e do Notion têm dados próprios e não sincronizam com o app.
