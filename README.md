# Cidades e rodovias de SP

Mapa interativo dos 645 municípios e das rodovias do estado de São Paulo. Roda inteiro no navegador, sem servidor e sem chave de API. Funciona no celular e no computador.

**Abrir o mapa:** https://ederfmatos.github.io/mapa-sp/

## O que dá para fazer

- **Rota:** escolha origem e destino e compare até 4 caminhos por estrada, com tempo estimado, distância, pedágios, estradas na ordem e municípios atravessados. A última opção é a linha reta entre as duas cidades.
- **Vizinhas:** toque numa cidade para ver as que fazem divisa com ela, as vizinhas das vizinhas (até 3 voltas) e as rodovias que passam ali.
- **Rodovias:** busque por nome ou número (Washington Luís, SP-253, José Corona) ou toque numa rodovia no mapa para ver por onde ela passa.

## Rodar localmente

A página carrega os dados com `fetch`, então precisa de um servidor local. Abrir o arquivo direto não funciona.

```sh
python3 -m http.server 8000
```

Depois, acesse http://localhost:8000.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Página inteira: HTML, CSS e JavaScript puro, sem dependências nem build |
| `dados/cidades.json` | Municípios: nome, sede, população, vizinhas e contorno |
| `dados/vias.json` | Rodovias e vicinais: número, nome, extensão e municípios |
| `dados/nos.json` | Coordenadas dos cruzamentos da malha |
| `dados/malha.json` | Trechos de estrada: sentido, distância, tempo e traçado |
| `dados/extra.json` | Nó de cada sede, balsas e pedágios |

## Como funciona

As rotas são calculadas com Dijkstra sobre uma malha de cerca de 60 mil trechos. Para achar alternativas, o algoritmo penaliza os trechos já usados e calcula de novo. Depois, descarta os caminhos parecidos demais ou muito mais demorados.

## Limitações

- O tempo é estimado pelos limites de velocidade, sem trânsito nem obras.
- Os pedágios são só contados, sem preço, e pode faltar algum que não esteja no OpenStreetMap.
- Algumas vicinais têm trecho de terra, e o mapa não avisa.
- Só entram estradas dentro de SP.
- Restrições de conversão não são consideradas.

Confira a rota antes de viajar.

## Fontes dos dados

- Rodovias, pedágios e posição das cidades: © [colaboradores do OpenStreetMap](https://www.openstreetmap.org/copyright), sob a licença [ODbL](https://opendatacommons.org/licenses/odbl/). Os arquivos derivados em `dados/` (`vias`, `nos`, `malha` e `extra`) seguem a mesma licença. Extração de dezembro de 2026.
- Divisas municipais: malha municipal do IBGE, simplificada.
- População: Censo 2022, IBGE.
