# Diário de Treino

Plugins necessários: **Dataview** (em *Configurações → Dataview*, ative **Enable JavaScript Queries**) e o plugin central **Modelos** (Templates), com a pasta de modelos apontando para `Templates`.

## Registrar um treino
1. Crie uma nota dentro de `Treinos` com o nome `AAAA-MM-DD Dia` (por exemplo `2026-11-12 Upper`).
2. Insira o modelo do dia (comando *Modelos: inserir modelo*). Ele traz os exercícios da ficha.
3. Preencha `aq1` e `aq2` (aquecimento, só no primeiro exercício) e `carga` (trabalho), em kg. Use ponto nos decimais: `30.5`.

A nota criada marca o dia automaticamente no **Habit Tracker**. Para marcar um dia sem registrar cargas, crie uma nota vazia com a data no nome.

## Registrar o peso
Abra [[03 Peso]] e adicione uma linha no final, neste formato:

```
- [data:: 2026-11-12] [peso:: 75.4]
```

## Painéis
- [[01 Ficha]]: a ficha de treino.
- [[02 Evolucao]]: gráfico da carga por exercício e visão semanal.
- [[03 Peso]]: gráfico da semana com a média e histórico de médias semanais.
- [[04 Habit Tracker]]: dias treinados no ano.
