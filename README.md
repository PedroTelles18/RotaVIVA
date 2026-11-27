# RotaViva — Enxame de Drones para Busca e Salvamento

Projeto de Teoria dos Grafos (ADC2 · UNISAL 2026) — Tema 1: Enxames de VANTs em Busca e Salvamento.

Aplicação web interativa que coordena drones de resgate em uma área alagada usando o **algoritmo de Dijkstra**.
Quando o cenário muda (zona de exclusão aérea, chuva, bateria baixa, pane), as rotas são recalculadas na hora.

## Como abrir
- **Local:** dê dois cliques em `index.html` (abre em qualquer navegador, sem instalar nada).
- **Link público (GitHub Pages):**
  1. Crie um repositório público no GitHub e envie o `index.html`.
  2. Settings → Pages → Branch: `main` → Save.
  3. O link fica `https://SEU-USUARIO.github.io/NOME-DO-REPO`.

## Estrutura do site (4 pilares)
1. **Cenário** — enchentes do RS em 2024 e o problema das rotas manuais.
2. **Motor Lógico** — Dijkstra passo a passo e comparação com BFS, A*, Bellman-Ford e Floyd-Warshall.
3. **Arquitetura** — módulos, estruturas de dados e o código real em execução.
4. **Simulador** — mapa interativo com recálculo em tempo real.
+ **Planejamento & Mercado** — conteúdo da prévia (tema, plataforma, entradas, saídas, concorrentes, diferencial).

## Tecnologias
HTML + CSS + JavaScript puro (Canvas 2D e SVG). Dijkstra e heap binário implementados do zero, sem bibliotecas de grafos.

## Antes de entregar
Troque `[Nome 1] … [Nome 4]` no topo do `index.html` pelos nomes da equipe.

## Roteiro sugerido do seminário (~10 min)
1. Cenário (1 min).
2. Grafo passo a passo, ligando a “zona de exclusão em C” (3 min).
3. Código real, aba `dijkstra()` (2 min).
4. Simulador: Iniciar missão → “Evento: zona proibida na rota” → alguém da turma baixa a bateria de um drone (3 min).
5. Mercado e diferencial (1 min).
