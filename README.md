# F1 Race Intelligence — Las Vegas 2026

Painel estático e interativo preparado para GitHub Pages. Esta pasta é o pacote de publicação; ela não depende do projeto de notebooks.

## Abrir o painel

https://vcarlotti.github.io/f1_race_analytics/

Publicado pelo GitHub Pages a partir da branch `main`, na raiz do repositório.

## Conteúdo

- Seis análises: corrida em movimento; melhor volta × distribuição; velocidade; frenagens; setores; contexto.
- 22 pilotos no universo e 984 tempos de volta disponíveis.
- A distribuição é normalizada por piloto: espessura significa concentração relativa; extensão horizontal mostra dispersão.
- Snapshot congelado dos dados públicos. Não consulta AIDP, OpenF1 ou Jolpica ao abrir.
- A nuvem começa na escala aproximada; o seletor permite ver todo o intervalo.
- `index.html` contém os dados e a apresentação. Não exige instalação nem backend.

## Fontes e interpretação

Dados: OpenF1 (https://openf1.org/) e Jolpica (https://github.com/jolpica/jolpica-f1).
Preparação e métricas do laboratório Oracle AIDP, sessão OpenF1 11420.
As métricas de ritmo comparam os pares definidos no laboratório; posição final não mede ultrapassagens em pista. As ausências permanecem explícitas.

As configurações do AIDP e os notebooks ficam no projeto original. Para atualizar o site, gere uma nova exportação validada e substitua o `index.html`.
