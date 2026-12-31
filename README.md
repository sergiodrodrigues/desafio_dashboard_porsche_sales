# Dashboard Porsche — Sales Intelligence

Dashboard estática e interativa para explorar as 100 vendas da base Porsche sanitizada. O projeto usa os dados de `dados.xlsx`.

## Ficheiros

- [`dashboard_porsche_html.html`](dashboard_porsche_html.html) — dashboard completa, num único ficheiro HTML.
- [`dados.xlsx`](dados.xlsx) — base original, com dados crus e respetivas versões sanitizadas na folha `Sanitized`.

## Agente Usado

Hermes Agent com Claude Code CLI

## Prompt 

> Atue como um profissional em desenvolvimento de Web. A partir da planilha dados.xlsx, crie uma dashboard em HTML único no Canvas, com filtros e três perguntas respondidas em gráfico.

> Compare com a dashboard com 'https://digitalinnovationone.github.io/dashboard_porsche_sales/'

> Recrie de novo a dashboard.

## O que a dashboard mostra

Indicadores no topo:

- Número de vendas no recorte selecionado.
- Valor total registado no recorte, calculado com os preços sanitizados e sem filtrar pela situação da venda.
- Valor médio por venda (valor total registado dividido pelo número de registos).
- Percentagem de vendas com estado `Delivered`, acompanhada da contagem correspondente.

Três perguntas de negócio, respondidas por gráficos:

1. Como evoluem o volume de vendas e o valor registado por ano?
2. Que modelos concentram mais valor registado? O gráfico apresenta até aos oito modelos líderes no recorte.
3. Como se distribuem as vendas pelos meios de pagamento?

Filtros combináveis: ano da venda, modelo, estado e método de pagamento. O botão **Limpar filtros** repõe o conjunto completo. Os indicadores e os três gráficos atualizam-se em conjunto.

## Como abrir

Não é necessário instalar dependências nem iniciar um servidor. Abra `dashboard_porsche_html.html` num navegador moderno. Para executar localmente, também pode abrir o ficheiro diretamente no navegador a partir do gestor de ficheiros.

A dashboard é autocontida: os registos usados estão incorporados no JavaScript do HTML. O ficheiro Excel não é carregado em tempo de execução.

## Dados e regras de leitura

A dashboard usa os campos sanitizados da folha `Sanitized`, incluindo data, modelo, preço, método de pagamento, estado e situação de entrega. Os dados pessoais de clientes e vendedores não são apresentados.

- Datas válidas são usadas na série temporal e no filtro de ano.
- Datas inválidas, identificadas como `INVALID` na base, continuam incluídas na contagem de vendas e nos cálculos de valor total e valor médio por venda quando pertencem ao recorte; não aparecem num ano nem na série temporal.
- Os filtros de modelo, estado e pagamento também podem incluir registos sem data válida.
- O valor total registado é a soma dos preços, independentemente do estado da venda. Portanto, deve ser interpretado como valor registado na base, não necessariamente como receita realizada ou recebida.
- O indicador **Entregues** é a percentagem de registos cujo estado sanitizado é exatamente `Delivered`.
- Os valores monetários são apresentados em USD.

## Atualizar os dados

Como os dados estão embutidos no HTML, atualizar `dados.xlsx` não atualiza a dashboard automaticamente. Ao alterar a base, atualize também o array `SALES` no `<script>` de `dashboard_porsche_html.html`, mantendo os campos usados pelo código: `date`, `year`, `model`, `price`, `payment`, `city`, `state` e `status`. Para datas inválidas, use `null` em `date` e `year`.

Depois da atualização, confirme que a dashboard abre no navegador, que os filtros apresentam as categorias esperadas e que os totais e gráficos refletem os novos registos.

## Implementação

HTML, CSS e JavaScript sem dependências externas. Os gráficos são construídos no próprio ficheiro (SVG e elementos HTML); o layout adapta-se a ecrãs menores. A identidade visual usa fundo escuro, detalhes vermelhos e tipografia Arial/Helvetica.

## Publicação em github Pages

https://sergiodrodrigues.github.io/desafio_dashboard_porsche_sales/
