# Histórico de versões

## Documentação
- Adicionados `docs/contexto-diario-de-treino.md` e `docs/instrucoes-do-projeto.md`, para criar e manter o projeto no Claude.

## v6
- Ajustes para parecer app nativo no celular: sem o clarão cinza ao tocar, hover só em dispositivos com mouse (some o estado "preso" após o toque), sem puxar-para-atualizar acidental, sem seleção de texto ao segurar botões, toque sem atraso e campos com no mínimo 16 px (sem zoom no iOS).
- Cor da barra de status por tema (claro e escuro) e teclado que redimensiona a tela corretamente no Android.
- Cache do service worker: `diario-v6`.

## v5
- Botões − e + em cada campo de carga, com passo escolhido por você (1, 2,5 ou 5 kg). Se o campo está vazio, parte da última carga registrada.
- Cronômetro de descanso: botão em cada exercício, com o tempo da ficha (maior valor da faixa). Fica visível em qualquer aba, aceita −15 s e +15 s, avisa com som e vibração ao terminar e mantém a tela acesa enquanto conta.
- Cache do service worker: `diario-v5`.

## v4
- Interface renovada: paleta laranja com contraste revisado (claro e escuro), cabeçalho com a data e o total de treinos da semana, ícones em SVG no lugar de símbolos de texto.
- Aba Treino: barra de progresso do dia, exercícios numerados, séries/repetições/RIR/descanso em etiquetas, campos de carga maiores e centralizados, marcação nos dias já treinados na semana.
- Alvos de toque de pelo menos 44 px, anel de foco visível, rótulos de acessibilidade e navegação inferior com ícones.
- Habit tracker: um mês por linha com dias da semana, mês atual destacado e rolagem automática até ele; barra do ano fixa no topo.
- Novo ícone do app (laranja). Cache do service worker: `diario-v4`.

## v3
- Backup em arquivo: exportar, compartilhar (menu do aparelho) e importar um `.json`, com a data do último backup.
- Cache do service worker: `diario-v3`.

## v2
- Nome de cada exercício editável, mantendo o histórico.
- Animações nas trocas de aba, nos botões, nos gráficos e no habit tracker.
- Cargas digitadas e ainda não salvas são mantidas ao trocar de aba.
- Cache do service worker: `diario-v2`.

## v1
- Registro de carga e aquecimento por exercício, evolução semanal, peso com média da semana e habit tracker anual.
- Versão instalável (PWA) para publicar no GitHub Pages, além de pacotes para Obsidian (Dataview) e Notion (CSV).
