# F1 Race Intelligence

Painel interativo do laboratório de Fórmula 1 no Oracle AI Data Platform, publicado como site estático no GitHub Pages.

[Abrir o painel](https://vcarlotti.github.io/f1_race_analytics/)

## Escolher o GP

Use **Circuito · temporada** no topo. Cada corrida carrega seu próprio snapshot, com os 22 pilotos, suas voltas e sua classificação. Ao trocar de GP, a reprodução e os filtros voltam ao início; curvas e exportações passam a usar somente a corrida selecionada. A reprodução para automaticamente na última volta (50 em Vegas, 58 em Yas), preservando o quadro final. Para assistir novamente, clique em Reproduzir; é esse novo clique que reinicia a sequência.

- [Las Vegas 2026](https://vcarlotti.github.io/f1_race_analytics/?gp=las-vegas-2026): 50 voltas, 989 registros de volta e 984 curvas de telemetria.
- [Yas Marina 2026](https://vcarlotti.github.io/f1_race_analytics/?gp=yas-marina-2026): 58 voltas, 1.157 registros de volta e 1.154 curvas de telemetria.

Os números de registros de volta incluem linhas sem tempo ou sem intervalo completo. Uma curva representa uma combinação piloto/volta com amostras recebidas; isso não implica cobertura contínua de todo o traçado. Lacunas continuam visíveis.

## Seis análises

1. Corrida em movimento: heatmap de ritmo relativo e, logo abaixo, trajetórias de posição dos 22 pilotos desde o grid de largada, com bolinhas nas mudanças observadas, paradas e compostos antes/depois. Os badges permitem selecionar vários pilotos com cliques simples; clicar novamente remove um piloto, e Mostrar todos limpa a seleção. O hover acrescenta um destaque temporário sem apagar a seleção. Os dois gráficos compartilham volta, reprodução, seleção de pilotos e rolagem horizontal; o heatmap mantém sua ordenação por ritmo, posição ou resultado final.
2. Melhor volta × corrida: ponto da melhor volta e distribuição dos tempos por piloto.
3. Ondas de velocidade: seleção de pilotos, reprodução volta a volta e curvas sobrepostas com faixas.
4. Mapa de frenagens: mesmas seleções em faixas individuais por piloto.
5. Setores: comparação com referência escolhida, na melhor volta ou na mesma volta de corrida.
6. Contexto: tempo, composto e idade reportada do pneu; a escala de tempo permanece fixa ao trocar de volta dentro do mesmo GP.

O gráfico de posições tem download SVG próprio. A coluna **Resultado**, à direita, mostra a classificação final dos resultados Jolpica para os 22 pilotos, também no SVG. A linha tracejada separa o último snapshot da última volta do resultado classificado. Os resultados de participantes cuja linha terminou antes permanecem visíveis sem prolongar sua atividade. A coluna **Grid** usa a posição de largada dos resultados Jolpica e se liga separadamente à volta 1. Os controles começam no Grid; o heatmap só recebe cores a partir da volta 1. O JSON exportado mantém os 50/58 quadros de volta e inclui o grid como objeto separado. As posições durante a corrida são amostradas no primeiro término de cada volta; as paradas ficam na volta reportada do piloto. As linhas terminam na última atividade cronometrada disponível. Mudanças de posição entre snapshots incluem efeitos das paradas e não são contagem de ultrapassagens.

Os downloads SVG e JSON de quadros pertencem ao GP aberto. A distribuição é normalizada por piloto: espessura significa concentração relativa, e extensão horizontal mostra dispersão. Ausência de tempo não retira um participante do universo.

## Arquivos e atualização

- `index.html`: seletor, links diretos e carregamento de uma corrida por vez.
- `races.json`: catálogo público das corridas, cobertura e hash dos snapshots de entrada.
- `races/*.html`: seis painéis e dados de cada GP, em arquivos independentes.
- `.nojekyll`: publicação estática a partir de `main`, na raiz.

O painel funciona como site estático e usa os dados exportados do AIDP. A página principal usa [GoatCounter](https://www.goatcounter.com/) no GitHub Pages para medir visitas e aberturas de cada GP. Os gráficos usam os snapshots já incorporados aos arquivos da corrida.

Para adicionar um GP, publique e valide suas tabelas no laboratório e exporte um snapshot no mesmo contrato. No projeto original, o gerador `scripts/build_multi_gp_site.py` recebe `--race id-do-gp=caminho/snapshot.json` para cada corrida, renderiza os painéis e atualiza o seletor. O primeiro GP informado é o padrão. Revise os arquivos e teste os controles antes de atualizar este repositório. Configurações de conexão, credenciais e notebooks do laboratório permanecem fora deste repositório público.

## Fontes e interpretação

Dados públicos: [OpenF1](https://openf1.org/) e [Jolpica](https://github.com/jolpica/jolpica-f1). Preparação e métricas no laboratório Oracle AIDP. Sessões OpenF1: Las Vegas `11420`; Yas Marina `11436`. A versão Gold de cada snapshot aparece em **Dados, cobertura e exportação para o vídeo**.

Ritmo relativo compara os pares definidos pelo laboratório. Idade do pneu é reportada no início da volta e não mede desgaste físico. Posição final e mudanças de posição não demonstram ultrapassagens em pista. IDs e números de piloto permanecem no contexto da corrida e do vínculo entre fontes preparado na Silver.
