# Diário de Treino: Obsidian e Notion

Esta pasta traz a mesma estrutura do diário em HTML: ficha, carga por exercício (com aquecimento no primeiro de cada dia), evolução por semana, peso com média semanal e habit tracker anual.

## Obsidian
1. Copie a pasta `Obsidian/Diario de Treino` para dentro do seu vault (ou abra-a como um vault novo).
2. Instale e ative o plugin comunitário **Dataview**. Nas opções dele, ligue **Enable JavaScript Queries**.
3. Ative o plugin central **Modelos** e aponte a pasta de modelos para `Templates`.
4. Siga a nota `00 Como usar`.

Todos os gráficos e painéis são calculados a partir das suas notas, sem precisar de outros plugins.

## Notion
Importe cada CSV em *Configurações → Importar → CSV* (ou pelo menu `Importar` da barra lateral). Cada arquivo vira um banco de dados.

| Arquivo | Ajustes depois de importar |
|---|---|
| `1 Ficha.csv` | Nenhum. É a sua ficha. |
| `2 Registro de Treino.csv` | Converta **Exercício** e **Dia** para *Seleção*. Confirme que as colunas de carga estão como *Número* e **Data** como *Data*. Apague a linha de exemplo. |
| `3 Peso.csv` | Confirme **Peso (kg)** como *Número* e **Data** como *Data*. Apague a linha de exemplo. |
| `4 Habit Tracker.csv` | Converta **Treinou** para *Caixa de seleção* (os valores Yes/No viram marcado/desmarcado). Ele já traz todos os dias de 2026 e 2027. |

Como reproduzir os recursos:
- **Evolução por semana**: no *Registro de Treino*, crie uma visualização *Gráfico* (linha). Eixo X: **Data** agrupada por semana. Eixo Y: **Carga (kg)** com o valor máximo. Filtre por **Exercício** para ver um de cada vez.
- **Média semanal do peso**: no banco *Peso*, crie um gráfico de linha com **Data** agrupada por semana e **Peso (kg)** como média. Uma visualização filtrada na semana atual mostra os pesos do dia a dia.
- **Habit tracker**: no banco *Habit Tracker*, use a visualização *Calendário* (por **Data**) para marcar os dias, e uma tabela agrupada por **Mês** com a contagem de **Treinou** marcado.
- **Semana como coluna** (opcional): adicione uma propriedade *Fórmula* com `dateSubtract(prop("Data"), day(prop("Data")) - 1, "days")` para obter a segunda-feira da semana.

Observações: o Notion não importa fórmulas, relações nem gráficos por CSV, por isso eles são recriados nas visualizações acima. A visualização de gráfico depende do seu plano do Notion. No Notion o habit tracker é marcado manualmente.
