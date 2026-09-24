# MVP - Engenharia de Dados
> Obs: Todos as respostas aqui presentes fazem menção ao projeto desenvolvido no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb) incluindo qualquer referência a númeração de seções.

# Contexto de Negócios e Perguntas (Etapa 2. e 4.1)

## Objetivo

O Objetivo deste trabalho é construir um pipeline de dados para avaliar como o ciclo de juros (taxa SELIC) e inflação (IPCA) se relacionam com o mercado de Fundos de Investimento Imobiliário (FII) negociados na B3, a bolsa de valores brasileira.

## Questões de Negócio

1. _O mercado de FIIs é mais afetado pela SELIC ou pelo IPCA?_
2. _O mercado de FIIs cresce ou decresce em número de investidores com aumentos na SELIC e no IPCA?_
3. _Quais segmentos atraem mais investidores em cenários de alta SELIC?_
4. _Quais fundos cresceram mais nos últimos 12 meses? Existe alguma relação com a tendência da SELIC ou do IPCA?_
5. _Além da SELIC e do IPCA, existe relação entre crédito imobiliário e crescimento do mercado de FIIs?_
6. _Os FIIs do segmento de Papéis tem um aumento de investidores nos períodos em que as taxas SELIC e IPCA estão mais altas?_

## Contexto dos Dados Brutos

Para atender ao objetivo e responder às perguntas, a coleta de dados se concentrou em dados brutos sobre os indicadores macroeconômicos SELIC e IPCA dos últimos 10 anos, nos resultados mensais apresentados pelos fundos imobiliários nesse mesmo período e no cadastro de FIIs na bolsa de valores brasileira. O universo de análise de FIIs foi delimitado para somente aqueles negociados atualmente na B3, e seus resultados mensais comparados com a tendência da SELIC e do IPCA.

As fontes de dados utilizadas são:

* **[CVM (Comissão de Valores Mobiliários)](https://dados.cvm.gov.br/dataset/?groups=fundos-de-investimento-imobiliarios)** — Informes mensais de FIIs: três arquivos CSV (geral, complemento e ativo/passivo) publicados mensalmente, contendo dados cadastrais, de desempenho e de composição patrimonial dos fundos como: PL, cotistas, cotas emitidas, patrimônio por cota, rendimentos, segmento, características da carteira etc..
* **[B3 (Bolsa de Valores brasileira)](https://arquivos.b3.com.br/bdi/tabelas)** — Arquivo consolidado de instrumentos financeiros, com a lista de ativos negociados na bolsa, usado para filtrar os FIIs atualmente negociados.
* **[Banco Central do Brasil (SGS)](https://dadosabertos.bcb.gov.br)** — Séries temporais da taxa Selic (série 1178) e do IPCA (série 433), obtidas via sistema SGS (Sistema Gerenciador de Séries Temporais).

  | Fonte |Papel no projeto |
  | ----- |---------------- |
  | **BACEN – SGS** | **Cenário macroeconômico** em que os FIIs estão inseridos|
  | **CVM – Informes de FIIs**| **Fundamentos e características dos FIIs** |
  | **B3 – Cadastro de Instrumentos** | **Delimitação dos fundo da CVM e com os ativos referentes a FIIs negociados na bolsa** |


> Essas fontes de dados estão disponibilizadas sob a **Licença Aberta para Bases de Dados** (ODbL) do Open Data Commons, configurando-se como dados abertos.

## Estrutura dos Dados Brutos (Camada Bronze)

A camada bronze contém 6 tabelas no schema `fiis_project.bronze`, que armazenam os dados brutos conforme extraídos das fontes originais, com mínimo tratamento. Para correlacionar os 3 arquivos obtidos da CVM, fez-se necessário adicionar uma coluna nessa etapa com a numeração da linha de cada registro da fonte.

### 1. `bcdata_sgs_1178` (Banco Central — Série Selic)

Tabela com dados mensais da taxa Selic (série 1178 do SGS do Banco Central), representando a taxa básica de juros da economia brasileira. Contém 2 colunas (`data` e `valor`).

> Catálogo completo (colunas, tipos e descrições) também disponível no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), seção **3.2.1.1.1 Catálogo da SGS 1178 Taxa de juros - Selic anualizada**.

![image_1790124118702.png](./img/image_1790124118702.png "image_1790124118702.png")

### 2. `bcdata_sgs_433` (Banco Central — Série IPCA)

Tabela com dados mensais relacionados à variação percentual do IPCA (série 433 do SGS do Banco Central), representando o índice oficial de inflação do Brasil. Contém 2 colunas (`data` e `valor`).

> Catálogo completo (colunas, tipos e descrições) disponível no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), seção **3.2.1.2.1 Catálogo da SGS 433 - Índice nacional de preços ao consumidor-amplo (IPCA) (Var. % mensal)**.

![image_1790124134885.png](./img/image_1790124134885.png "image_1790124134885.png")

### 3. `b3_instrumentsconsolidatedfile` (B3 — Instrumentos Consolidados)

Tabela contém as informações de instrumento financeiro dos ativos negociados na B3. Será utilizada para identificar os FIIs atualmente negociados na bolsa. Contém 30 colunas.

> Catálogo completo (colunas, tipos e descrições) disponível no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), seção **3.2.2.1.1 Catálogo da Bolsa do Brasil - B3**.

![image_1790124102995.png](./img/image_1790124102995.png "image_1790124102995.png")

### 4. `inf_mensal_fii_geral` (CVM — Informe Mensal Geral)

Tabela com informações cadastrais e gerais dos fundos imobiliários (FII), como dados do administrador, endereço, mandato e mercado de negociação, reportadas mensalmente à CVM. Contém 40 colunas.

> Catálogo completo (colunas, tipos e descrições) disponível no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), seção **3.2.3.2 Catálogo da fonte Comissão de Valores Mobiliários - CVM**.

![image_1790123575533.png](./img/image_1790123575533.png "image_1790123575533.png")

### 5. `inf_mensal_fii_complemento` (CVM — Informe Mensal Complementar)

Tabela com informações complementares dos fundos imobiliários (FII), como número de cotistas, patrimônio líquido e indicadores de rentabilidade, reportadas mensalmente à CVM. Contém 32 colunas.

> Catálogo completo (colunas, tipos e descrições) disponível no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), seção **3.2.3.2 Catálogo da fonte Comissão de Valores Mobiliários - CVM**.

![image_1790124066802.png](./img/image_1790124066802.png "image_1790124066802.png")

### 6. `inf_mensal_fii_ativo_passivo` (CVM — Informe Mensal de Ativo e Passivo)

Tabela com as informações de ativo e passivo dos fundos imobiliários (FII) reportadas mensalmente à CVM. Contém o detalhamento da composição patrimonial do fundo, incluindo investimentos em imóveis, títulos, valores mobiliários, obrigações e passivos. Contém 53 colunas.

> Catálogo completo (colunas, tipos e descrições) disponível no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), seção **3.2.3.2 Catálogo da fonte Comissão de Valores Mobiliários - CVM**.

![image_1790124082948.png](./img/image_1790124082948.png "image_1790124082948.png")

# Carga dos Dados (Etapa 4.2)

A carga dos dados foi realizada inteiramente no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), seção **3. Seleção e carga dos dados**. Os dados brutos das três fontes foram baixados via API/URL pública e armazenados como arquivos CSV em volumes do Unity Catalog (`/Volumes/fiis_project/bronze/{bcb,b3,cvm}`), em seguida carregados como tabelas Delta no schema `fiis_project.bronze`.

* **Banco Central (SGS)** — Seções **3.2.1.1** (Selic 1178) e **3.2.1.2** (IPCA 433): os arquivos CSV são obtidos através de uma URL de download da API do SGS com parâmetro de data inicial (últimos 10 anos). O CSV é salvo no volume `bronze.bcb` e logo depois carregado como tabela Delta.

![image_1790126411939.png](./img/image_1790126411939.png "image_1790126411939.png")

* **B3 (Bolsa do Brasil)** — Seção **3.2.2.1**: Para obtenção do endpoint, foi realizada uma inspeção na página de download do arquivo para obtenção não só da URL de requisição do download, mas também do formato em que os parâmetros de pesquisa são passados, uma vez que não é disponibilizada diretamente uma API para essa consulta.

![image_1788488270357.png](./img/image_1788488270357.png "image_1788488270357.png")

![image_1788488309815.png](./img/image_1788488309815.png "image_1788488309815.png")

Assim, foi possível replicar a requisição no notebook. O arquivo é baixado do endpoint de exportação CSV da B3, salvo no volume `bronze.b3` e carregado como tabela Delta.

![image_1790126317850.png](./img/image_1790126317850.png "image_1790126317850.png")

* **CVM (Comissão de Valores Mobiliários)** — Seções **3.2.3.1** e **3.2.3.2**: os informes mensais de FIIs são baixados como arquivos ZIP anuais (2016–2026) do portal de dados abertos da CVM, armazenados no volume `bronze.cvm`. Cada ZIP também foi armazenado no volume e descompactado e os três arquivos CSV (geral, complemento e ativo/passivo) foram persistidos como tabelas Delta (`inf_mensal_fii_geral`, `inf_mensal_fii_complemento`, `inf_mensal_fii_ativo_passivo`).

![image_1790126464970.png](./img/image_1790126464970.png "image_1790126464970.png")

# Modelagem e Catálogo de Dados (Etapa 4.3)

A modelagem segue uma arquitetura de três camadas (medalhão) no catálogo `fiis_project`:

* **Camada Bronze** — Seções **3.2.1** a **3.2.3**: 6 tabelas com dados brutos conforme extraídos das fontes e com mínimo tratamento, alguns arquivos em sua conversão para o formato dataframe precisaram de uma definição de tipo mais explícita para algumas colunas (como CNPJ) para contornar erros na inferência de tipo. O catálogo completo de cada tabela está documentado no notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), nas subseções de catálogo de cada fonte.

![image_1790122654857.png](./img/image_1790122654857.png "image_1790122654857.png")

* **Camada Silver** — Seções **3.3.1** (Limpeza e Padronização) e **3.3.2** (Modelo Dimensional): modelo dimensional em Star Schema com as seguintes tabelas no schema `fiis_project.silver`:

  ![image_1790127931682.png](./img/image_1790127931682.png "image_1790127931682.png")

  | Tabela | Tipo | Grão | Descrição |
  | --- | --- | --- | --- |
  | `dim_tempo` | Dimensão | Mensal | Calendário com `sk_tempo`, `data`, `ano`, `mes`, `trimestre`, `ano_mes` |
  | `dim_fundo_imobiliario` | Dimensão (SCD Tipo 2) | Por fundo/versão | FIIs listados na B3 com `sk_fundo_imobiliario`, `ticker_instrumento_financeiro`, `CNPJ_Fundo_Classe`, `segmento_atuacao`, `tipo_gestao`, `data_inicio`, `data_fim`, `vigente` — rastreia mudanças de segmento ao longo do tempo |
  | `fato_resultado_fii_mensal` | Fato | Fundo × Mês | Métricas mensais por fundo: `total_numero_cotistas`, `patrimonio_liquido`, `valor_patrimonial_cotas`, `percentual_rentabilidade_efetiva_mes`, `percentual_dividend_yield_mes`, `ativos_credito_imobiliario`, `flag_atende_data_quality` |
  | `fato_indicador_macro_mensal` | Fato | Mês | Indicadores macroeconômicos: `selic` (SGS-1178) e `ipca` (SGS-433), consolidados mensalmente |

  O padrão **SCD Tipo 2** (Slowly Changing Dimension) foi adotado na `dim_fundo_imobiliario` porque os FIIs alteram de segmento de atuação ao longo do tempo, mantendo a mesma chave natural (CNPJ do fundo / Código ISIN). A cada mudança de segmento, uma nova versão do registro é criada com uma nova chave substituta (`sk_fundo_imobiliario`) e colunas de vigência (`data_inicio`, `data_fim`). Isso garante que cada registro da fato mensal seja associado à versão correta do fundo — aquela vigente no mês de referência — preservando o histórico de mudanças sem perder rastreabilidade. 
  
  Abaixo o modelo entidade-relacionamento das tabelas fato:

  ![image_1790127637770.png](./img/image_1790127637770.png "image_1790127637770.png")

  ![image_1790127662015.png](./img/image_1790127662015.png "image_1790127662015.png")

  ![diagram-1789001629393_1789608625188.png](./img/diagram-1789001629393_1789608625188.png "diagram-1789001629393_1789608625188.png")

  Os diagramas do Star Schema e do modelo entidade-relacionamento também estão disponíveis no notebook (Seções **3.3.2.1** e **3.3.2.3**).

* **Camada Gold** — Seção **4.2** (Preparando agrupamentos para análise): 3 tabelas analíticas no schema `fiis_project.gold`, criadas a partir da camada silver com filtros de qualidade e agregações:

  ![image_1790128062390.png](./img/image_1790128062390.png "image_1790128062390.png")

  | Tabela | Descrição |
  | --- | --- |
  | `fato_mercado_fii_mensal` | Evolução mensal agregada do mercado de FIIs (total de cotistas, patrimônio, dividend yield, crédito imobiliário) com variações mês a mês e indicadores macroeconômicos (Selic e IPCA) |
  | `fato_segmento_fii_mensal` | Evolução mensal do número de cotistas por segmento de atuação, com Selic e IPCA classificados em faixas de Alta/Baixa (definido como acima/abaixo da mediana desses indicadores no período de 10 anos com o objetivo de evitar uma definição arbitrária) |
  | `fundo_crescimento_12m` | Ranking de fundos por crescimento percentual de patrimônio e cotistas em intervalo de 12 meses, com indicadores macroeconômicos do período |

Todas as tabelas em todas as camadas foram catalogadas no próprio notebook com descrições atribuidas para cada coluna e às tabelas.

# Pipeline de Dados (Etapa 4.4)

Todo o pipeline ETL foi implementado em um único notebook: [MVP_EngDados.ipynb](./MVP_EngDados.ipynb). O fluxo é sequencial e divide-se nas seguintes etapas:

1. **Ambiente e reprodutibilidade** (Seções **2.1** a **2.3**): criação do catálogo `fiis_project`, schemas (`bronze`, `silver`, `gold`) e volumes do Unity Catalog; importação de bibliotecas; definição de funções auxiliares para normalização de CNPJ, inferência de nulos e perfil de qualidade.

2. **Ingestão — Camada Bronze** (Seções **3.2.1** a **3.2.3**): download de arquivos CSV das fontes BCB (via API SGS), B3 (endpoint de exportação) e CVM (ZIPs anuais 2016–2026); persistência dos arquivos originais em volumes no Unity Catalog e carga como tabelas Delta.

3. **Transformação — Camada Silver** (Seções **3.3.1** e **3.3.2**): limpeza e padronização (conversão de tipos, normalização de CNPJ, filtragem de FIIs negociados na B3); construção do modelo dimensional em Star Schema (`dim_tempo`, `dim_fundo_imobiliario`, `fato_resultado_fii_mensal`, `fato_indicador_macro_mensal`); adição de constraints de integridade referencial.

4. **Qualidade de dados** (Seção **4.1**): validação de nulos, duplicidade de chaves, integridade referencial e avaliação de regras de negócio (valores negativos) na fato de resultados mensais dos FIIs.

5. **Agregação — Camada Gold** (Seção **4.2**): criação de tabelas analíticas agregadas (`fato_mercado_fii_mensal`, `fato_segmento_fii_mensal`, `fundo_crescimento_12m`) a partir da silver, filtrando apenas registros válidos.

  | Tabela | Descrição Transformação|
  | --- | --- |
  | `fato_mercado_fii_mensal` | A partir da tabela `fato_resultado_fii_mensal` (silver), filtrada pela flag de qualidade, foram agregados os dados mensais de todos os FIIs em uma visão consolidada de mercado. As transformações incluem: soma de cotistas e patrimônio líquido, média de dividend yield e rentabilidade, e soma de crédito imobiliário. Em seguida, foi feito um join com a tabela de indicadores macroeconômicos (`fato_indicador_macro_mensal`) e calculadas as variações mês a mês de cotistas, patrimônio, Selic e IPCA.|
  | `fato_segmento_fii_mensal` | Partindo da tabela `fato_resultado_fii_mensal` (silver) com filtro de qualidade, foi feito um join com `dim_tempo` e `dim_fundo_imobiliario` e agregado o total de cotistas por mês e por segmento de atuação. Em seguida, calculou-se a mediana histórica da Selic e do IPCA para classificar cada mês em faixa “ALTA” ou “BAIXA”. Foi adicionada também a variação mês a mês de cotistas dentro de cada segmento (window function particionada por segmento).|
  | `fundo_crescimento_12m` | A partir de `fato_resultado_fii_mensal` (silver) com filtro de qualidade, identificou-se o último mês de referência disponível e o mês correspondente 12 meses antes. Para cada fundo presente em ambos os períodos, calculou-se o crescimento percentual do patrimônio líquido e do número de cotistas nessa janela de 12 meses. Complementarmente, agregou-se a média da Selic e do IPCA no período, bem como a variação absoluta de cada indicador entre os dois extremos da janela. |
    

6. **Análise** (Seção **4.3**): consultas SQL sobre a camada gold para responder às quesões de negócio.

Todas as tabelas foram persistidas como tabelas Delta no Databricks (Unity Catalog), evidenciadas pela execução bem-sucedida das células e pela consulta ao `information_schema`.

![image_1790223646263.png](./img/image_1790223646263.png "image_1790223646263.png")

# Etapa 4.5

## Qualidade de Dados

A verificação de qualidade dos dados foi implementada na Seção **4.1** do notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb). Foram checados presença de nulos, duplicidade de chaves e integridade referencial, além de regras de negócio específicas.

### Problemas detectados e soluções

| Problema | Detalhe | Solução |
| --- | --- | --- |
| **Nulos em `dim_fundo_imobiliario`** | `tipo_gestao`: 3.44% de nulos; `segmento_atuacao`: 1.38% de nulos | Mantidos como NULL, não representam impacto significativo |
| **Nulos em `fato_resultado_fii_mensal`** | `percentual_dividend_yield_mes`: 3.24% de nulos; `total_numero_cotistas`: 0.12% de nulos |  Mantidos como NULL, não representam impacto significativo |
| **Patrimônio líquido negativo** | 10 registros (fundo PABY11) | Flagueados com `flag_atende_data_quality = FALSE` |
| **Valor patrimonial da cota negativo** | 11 registros (fundos PABY11 e IBCR11) | Flagueados com `flag_atende_data_quality = FALSE` |
| **Crédito imobiliário negativo** | 0 registros | Nenhuma ação necessária |
| **Cotistas negativos** | 0 registros | Nenhuma ação necessária |

![image_1790212563206.png](./img/image_1790212563206.png "image_1790212563206.png")

Ao todo, 11 registros (de 5.169) foram marcados como `flag_atende_data_quality = FALSE` e excluídos das agregações da camada gold. A cobertura da análise foi de 581 fundos após filtragem por negociação na B3, representando 35.5% dos 1.635 fundos cadastrados na CVM.

![image_1790212583443.png](./img/image_1790212583443.png "image_1790212583443.png")

![image_1790212678815.png](./img/image_1790212678815.png "image_1790212678815.png")

## Análise de Dados

As análises foram conduzidas na Seção **4.3** do notebook [MVP_EngDados.ipynb](./MVP_EngDados.ipynb), com consultas SQL sobre as tabelas da camada gold. Em análises que investigam impacto/relação, foi utilizada a função da correlação de Pearson: escolhida por ser a medida padrão de associação linear entre variáveis contínuas, adequada para uma primeira investigação entre indicadores macroeconômicos e métricas do mercado de FIIs. A seguir, as respostas às perguntas de negócio:

### 1. _O mercado de FIIs é mais afetado pela SELIC ou pelo IPCA?_ (Seção **4.3.1**)

Foi identificado que a Selic afeta mais o mercado do que o IPCA. A correlação desses indicadores macroeconômicos com o DY (dividend yield) foi irrisória, contudo a correlação da Selic com o patrimônio líquido total se mostrou positiva (0,20), enquanto a do IPCA negativa (-0,17). Ambas demonstraram pouco impacto no curto prazo mas com coerência: juros mais altos estão associados a um mercado maior (provavelmente pela atração de FIIs de renda fixa), enquanto inflação mais alta está associada a um mercado menor (a inflação corroi o valor real dos fluxos de renda dos fundos imobiliários, reduzindo seu valor de mercado) e o DY é determinado principalmente pelos rendimentos distribuídos pelos fundos, que não se ajustam imediatamente a variações de juros ou inflação.

![image_1790213110715.png](./img/image_1790213110715.png "image_1790213110715.png")

### 2. _O mercado de FIIs cresce ou decresce em número de investidores com aumentos na SELIC e no IPCA?_ (Seção **4.3.2**)

As correlações entre a variação mensal de cotistas e as variações mensais de Selic (0,05) e IPCA (0,15) se mostraram muito fracas, indicando ao menos que o impacto não ocorre no curto prazo refletido nessa análise.

![image_1790213239173.png](./img/image_1790213239173.png "image_1790213239173.png")

### 3. _Quais segmentos atraem mais investidores em cenários de alta SELIC?_ (Seção **4.3.3**)

Os segmentos que mais atraem investidores nesse cenário são Híbrido (+340.706 cotistas em média) e Títulos e Valores Mobiliários (+282.128), seguidos por Residencial e Varejo com um crescimento mais modesto. Por outro lado, os segmentos tradicionais de imóveis comerciais (Logística, Shoppings e Lajes Corporativas) mostraram perda de investidores nesse cenário. Demonstrando que quando os juros sobem, investidores migram de FIIs de imóveis físicos para FIIs de títulos de renda fixa, que passam a oferecer retornos mais atrativos e previsíveis.

![image_1790132915174.png](./img/image_1790132915174.png "image_1790132915174.png")

### 4. _Quais fundos cresceram mais nos últimos 12 meses? Existe alguma relação com a tendência da SELIC ou do IPCA?_ (Seção **4.3.4**)

A consulta realizada focou no Top 10 FIIs com base no crescimento percentual do patrimônio líquido dos últimos 12 meses. Os fundos que mais cresceram em patrimônio foram BTML11 (+14,53%), ATCR11 (+9,76%) e RBOP11 (+6,91%), respectivamente dos segmentos de Shoppings, Multicategoria e Outros. 

Em pesquisa, o segmento "Multicategoria" para o ATCR11 ocorre por este possuir uma carteira diversificada entre vários segmentos nomeados ao mesmo tempo (ex.: parte em shoppings, parte em lajes, parte em logística). Por outro lado, o RBOP11 foi identificado como do segmento de Lajes Corporativas. O período foi marcado por queda da Selic (-1,0 p.p.) e desaceleração do IPCA (-0,21 p.p.).

Esse resultado encontrado é consistente com o que foi identificado na pergunta anterior, a teoria de que juros menores valorizam ativos mais relacionados a imóveis físicos. No entanto, apesar do crescimento em patrimônio a maioria dos fundos perdeu cotistas, indicando que outros fatores também influenciam na confiança do investidor.

![image_1790213399225.png](./img/image_1790213399225.png "image_1790213399225.png")

### 5. _Além da SELIC e do IPCA, existe relação entre crédito imobiliário e crescimento do mercado de FIIs?_ (Seção **4.3.5**)

Para essa análise, o crédito imobiliário foi considerado como uma consolidação dos recursos em títulos de renda fixa lastreados em crédito imobiliário (CRI, CRA, Letras Hipotecárias, LCI, LCA e LIG) de cada FII nos resultados mensais.

A correlação encontrada entre o patrimônio líquido total do mercado de FIIs e o volume total de crédito imobiliário foi de 0,9887, uma correlação forte e superior à Selic (0,20) e ao IPCA (-0,15).

Esse resultado encontrado também é coerente no sentido econômico: os FIIs são fundos imobiliários que investem diretamente em imóveis ou em títulos ligados ao setor imobiliário. Quando há expansão do crédito imobiliário, há mais financiamento disponível para aquisição e construção de imóveis, o que tende a valorizar os ativos imobiliários e, consequentemente, o patrimônio dos fundos que os detêm. Da mesma forma, um cenário de contração de crédito reduz a liquidez e a valorização dos imóveis, impactando negativamente o patrimônio dos FIIs.

![image_1790214382834.png](./img/image_1790214382834.png "image_1790214382834.png")

### 6. _Os FIIs do segmento de Papéis tem um aumento de investidores nos períodos em que as taxas SELIC e IPCA estão mais altas?_ (Seção **4.3.6**)

Alinhado ao encontrado nas perguntas 3 e 4, essa análise identificou que o segmento de Papéis (Títulos e Val. Mob.) atrai investidores quando a Selic está alta mas tem efeito atenuado quando o IPCA também é alto. O cenário ideal para esse segmento seria Selic Alta + IPCA Baixo (+679.315 cotistas em média), sugerindo que investidores buscam FIIs de Papéis como alternativa de renda em cenários de juros elevados, especialmente quando a inflação está controlada.

Quando ambas estão altas, o crescimento é positivo mas ~6,7x menor (+101.734). Quando apenas o IPCA está alto (Selic baixa), o segmento perde investidores (-7.690).

![image_1790216127688.png](./img/image_1790216127688.png "image_1790216127688.png")

### Perguntas adicionais (Seção **4.3.7**)

Durante a análise das perguntas anteriores e dos dados disponíveis, surgiram três perguntas durante o desenvolvimento, investigadas após a obtenção das respostas das questões de negócio principais detalhadas anteriormente: 

* a) Como os tipos de gestão (Ativa, Passiva, Definida) afetam dividend yield e rentabilidade em cenários de Selic alta/baixa (Seção **4.3.7.1**)

  O objetivo foi avaliar para além do segmento de atuação o modelo de gestão dos FIIs. O resultado demonstrou que a gestão ativa é positivamente relevante: fundos de gestão ativa tendem a ter comportamento mais dinâmico frente a mudanças de cenário macroeconômico (podem realocar a carteira em resposta a juros altos, por exemplo), enquanto fundos de gestão passiva têm a composição travada por regulamento.

  ![image_1790217526989.png](./img/image_1790217526989.png "image_1790217526989.png")

* b) O mercado está ficando mais concentrado ao longo do tempo? (Seção **4.3.7.2**)

  O objetivo da consulta é investigar se o mercado de FIIs está se tornando mais concentrado ao longo do tempo, calculando a participação percentual do patrimônio dos 10 maiores fundos em relação ao patrimônio total do mercado por ano.

  ![image_1790217808741.png](./img/image_1790217808741.png "image_1790217808741.png")

  Inicialmente, os anos de 2022 e 2024 chamam atenção pela altíssima concentração. Assim, levantou-se uma questão importante: essa concentração estaria refletindo anos com poucos fundos reportando dados?

  ![image_1790217947739.png](./img/image_1790217947739.png "image_1790217947739.png")

  A apuração revelou que o ano de 2022 teve apenas 4 fundos únicos e 2024 teve apenas 37 fundos. Já os anos com centenas de fundos (2021, 2025, 2026) mostram concentração naturalmente baixa (3–8%). 
  
  Portanto, para essa pergunta, o conjunto atual de dados não é suficiente para respondê-la, uma vez que não reflete uma tendência real de concentração do mercado por falta de uma distribuição/padronização mais equivalente de registros de fundos por mês entre os anos.

* c) Se o efeito da Selic/IPCA no curto prazo foi fraco, como é esse comportamento no longo prazo? (Seção **4.3.7.3**)

  Foram analisadas defasagens de impacto nos períodos de 1, 3 e 6 meses para ambos indicadores.

  ![image_1790218246762.png](./img/image_1790218246762.png "image_1790218246762.png")

  ![image_1790218302420.png](./img/image_1790218302420.png "image_1790218302420.png")

  Os resultados mostram que tanto a Selic quanto o IPCA exercem seus impactos mais significativos sobre o patrimônio do mercado de FIIs com um atraso de aproximadamente 6 meses. Esse comportamento defasado é consistente com a literatura de mercado imobiliário, onde a transmissão de políticas monetárias e inflacionárias para os fundamentos dos fundos ocorre gradualmente.

# Autoavaliação

> Neste trabalho foi desenvolvido um pipeline completo de engenharia de dados no Databricks, com arquitetura em três camadas (medalhão: bronze, silver e gold), modelagem dimensional em Star Schema e catálogo de dados no Unity Catalog. O objetivo foi construir uma base permitisse avaliar como a SELIC e o IPCA se relacionam com o mercado de FIIs negociados na B3, respondendo a seis perguntas de negócio formuladas na etapa de planejamento, complementadas por três perguntas adicionais durante a análise. Foram comparadas diferentes abordagens de análise, incluindo correlações diretas, análises por faixas (Alta/Baixa), rankings de crescimento e análise de defasagem (lags) para capturar efeitos não imediatos.

> As perguntas formuladas no início do trabalho foram respondidas. A primeira pergunta — se o mercado é mais afetado pela SELIC ou pelo IPCA — foi respondida com clareza: a SELIC tem maior influência, embora ambas sejam fracas no curto prazo. A segunda pergunta — se o mercado cresce ou decresce com aumentos nessas taxas — revelou que não há efeito imediato sobre o número de cotistas, mas o efeito defasado é relevante. A terceira, sobre segmentos que atraem investidores em cenários de alta SELIC, identificou os segmentos Híbrido e de Títulos como principais beneficiados. A quarta, sobre os fundos que mais cresceram, mostrou que o crescimento de patrimônio ocorreu em um cenário de queda da SELIC, consistente com a teoria, mas com perda de cotistas. A quinta pergunta trouxe o achado mais expressivo: a correlação fortíssima (0,9887) entre crédito imobiliário e patrimônio do mercado de FIIs. A sexta pergunta confirmou que os FIIs de Papéis atraem investidores quando a SELIC está alta, com efeito atenuado pelo IPCA. Adicionalmente a estrutura desenvolvida também apoiou a análise de perguntas que surgiram após as respostas das questões inicialmente planejadas, reforçando a qualidade e preparo da modelagem dimensional e agregações para lidar com novas perguntas.

> As dificuldades encontradas durante o desenvolvimento do projeto se refletiram em aprendizados obtidos. A análise exploratória revelou que o impacto das variáveis macroeconômicas sobre o mercado de FIIs não é imediato, exigindo a construção de uma análise de defasagem (lags de 1, 3 e 6 meses) para capturar o efeito real. A etapa de modelagem mostrou a importância do SCD Tipo 2 na dimensão de fundos, já que fundos mudam de segmento ao longo do tempo, e o uso de chaves substitutas (surrogate keys) foi essencial para garantir a integridade do modelo. A etapa de qualidade de dados evidenciou a necessidade de flaguear registros com valores negativos de patrimônio e cota, que poderiam distorcer agregações.

> Apesar dos resultados positivos, algumas limitações e abordagens devem ser consideradas. O recorte metodológico limitou a análise aos FIIs negociados na B3 (581 fundos), representando apenas 35.5% dos 1.635 fundos cadastrados na CVM, o que excluiu fundos não listados em bolsa. As correlações diretas entre SELIC/IPCA e o mercado de FIIs no mês a mês foram fracas, sugerindo que a relação é multifatorial e não se captura completamente com apenas duas variáveis macroeconômicas. A consolidação dos recursos em títulos de renda fixa lastreados em crédito imobiliário (CRI, CRA, Letras Hipotecárias, LCI, LCA e LIG) como indicador de exposição ao setor imobiliário é uma aproximação importante, mas ainda indireta, e não captura a totalidade dos fatores que influenciam o mercado de FIIs. 

## Trabalhos Futuros:
* Expandir fontes de dados: incorporar o CDI, a taxa de câmbio (USD/BRL) e índices imobiliários (como o IFNC da B3) para enriquecer a análise multivariada.
* Ampliar cobertura: incluir FIIs não negociados na B3 ou explorar dados de fundos imobiliários internacionais (REITs) para análise comparativa.
* Análise de dados de cotação: integrar preços de negociação dos FIIs (candles diários da B3) para correlacionar não apenas o patrimônio, mas também o comportamento de mercado (preço × valor patrimonial — P/VP).
* Modelagem preditiva (séries temporais)
* Construção de dashboard interativo
