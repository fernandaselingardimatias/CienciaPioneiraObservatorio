# Observatório Ciência Pioneira

Mapa interativo dos pesquisadores e bolsistas apoiados pelo Ciência Pioneira, por estado, instituição e área de
pesquisa: https://fernandaselingardimatias.github.io/CienciaPioneiraObservatorio/

Iniciativa independente do NeuroLab (Instituto de Física, UFAL). **Não é uma página oficial do Ciência Pioneira
nem do IDOR.** Os dados vêm da página pública
[Who We Support](https://cienciapioneira.org/en/supported-researchers/), lida em 06/12/2026; a instituição atual
de cada pessoa foi tirada da bio do perfil. Quem a bio não localiza aparece como "instituição a levantar".

- `index.html`: a página (Leaflet 1.9.4 e malha de estados da API do IBGE).
- `dados.js`: os dados, gerados a partir do levantamento. Não edite à mão.
- `coautoria.html`: a rede de coautoria entre as mesmas pessoas (D3 7.8.5). Duas pessoas ficam ligadas quando o
  mesmo artigo em periódico aparece no Lattes das duas; a espessura é o número de artigos. Os Lattes foram lidos
  em 06 e 07/12/2026, e o método está no fim da própria página.
- `coautoria-dados.js`: os dados da rede, com a lista dos artigos de cada ligação. Não edite à mão.

Correções: abra uma issue neste repositório.
