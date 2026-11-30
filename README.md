
# Dashboard de Operações e Atendimento — Power BI

## Sobre o projeto

Projeto educacional de Business Intelligence desenvolvido em Power BI, voltado à análise de operações, atendimento ao cliente e gestão de chamados.

## Objetivo

Transformar dados operacionais em informações gerenciais, permitindo acompanhar o volume de atendimentos, identificar gargalos, monitorar reclamações e avaliar a distribuição de chamados entre analistas e unidades.

## Indicadores analisados

- Volume de atendimentos por canal.
- Atendimento humano e automatizado.
- Evolução diária dos atendimentos.
- Monitoramento e limite de reclamações.
- Chamados em aberto e concluídos.
- Distribuição de chamados por analista.
- Desempenho operacional por loja.
- Indicadores de alerta operacional.

## Tecnologias utilizadas

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)

## Competências aplicadas

- Tratamento e transformação de dados.
- Modelagem de dados.
- Desenvolvimento de indicadores operacionais.
- Construção de dashboards interativos.
- Formatação condicional.
- Segmentação de dados.
- Navegação entre páginas.
- Detalhamento de informações gerenciais.

## Estrutura do relatório

### 1. Capa

Apresentação e acesso ao painel de operações.

![Capa do dashboard](./Capa.png)

### 2. Visão geral dos atendimentos

Monitoramento dos canais de atendimento, reclamações e evolução diária dos indicadores.

![Visão geral dos atendimentos](./Vis%C3%A3o%20geral.png)

### 3. Gestão de chamados

Análise de chamados em aberto e concluídos, distribuição por analista e desempenho por loja.

![Gestão de chamados](./Chamados.png)

### 4. Detalhamento de chamados

Análise individual da carga operacional e indicadores de alerta.

![Detalhamento de chamados](./Detalhamento.png)

## Apresentação completa em PDF

[Acessar apresentação do projeto em PDF](./Dashboard_Operacoes_Atendimento_Portfolio.pdf)



### 1. Capa

Apresentação e acesso ao painel de operações.

### 2. Visão geral dos atendimentos

Monitoramento dos canais de atendimento, reclamações e evolução diária dos indicadores.

### 3. Gestão de chamados

Análise de chamados em aberto e concluídos, distribuição por analista e desempenho por loja.

### 4. Detalhamento de chamados

Análise individual da carga operacional e indicadores de alerta.

## Aplicação de negócio

O dashboard permite identificar oportunidades de melhoria operacional, acompanhar a qualidade do atendimento e avaliar possíveis desequilíbrios na distribuição de chamados entre os responsáveis.

## Sobre o projeto educacional

Projeto desenvolvido para estudo e demonstração de competências em Business Intelligence e Análise de Dados.

## Autor

Daniel Viana dos Santos

Business Intelligence | Análise de Dados | Power BI | SQL

[LinkedIn](https://www.linkedin.com/in/daniel-viana-powerbi/)

---

Viana BI Solutions


---

## Documentação técnica

### Modelagem de dados

O modelo é composto por nove tabelas, organizadas para análise de indicadores operacionais e de atendimento.

- Dimensão Calendario compartilhada.
- Sete relacionamentos ativos.
- Cardinalidade de um para muitos (1:N).
- Propagação de filtros unidirecional.
- Tabela BASE mantida sem relacionamento direto.
- Estrutura compatível com modelagem do tipo constelação de fatos.

### ETL — Power Query

Durante o processo de extração, transformação e carregamento dos dados, foram utilizadas as seguintes operações:

- Importação de dados de arquivos Excel.
- Remoção de linhas desnecessárias.
- Promoção de cabeçalhos.
- Alteração dos tipos de dados.
- Seleção de colunas relevantes.
- Criação de coluna condicional.
- Organização das tabelas para análise.
- Verificação das dependências entre consultas.

### Medidas DAX

#### Chamados concluídos

```dax
CHAMADOS CONCLUIDOS =
CALCULATE(
    COUNT(CHAMADOS[STATUS CHAMADOS]),
    FILTER(
        CHAMADOS,
        CHAMADOS[STATUS CHAMADOS] = "CONCLUÍDO"
    )
)
```

Contabiliza os registros classificados como concluídos.

#### Chamados em aberto

```dax
CHAMADOS EM ABERTO =
CALCULATE(
    COUNT(CHAMADOS[STATUS CHAMADOS]),
    FILTER(
        CHAMADOS,
        CHAMADOS[STATUS CHAMADOS] = "EM ABERTO"
    )
)
```

Permite acompanhar os chamados pendentes de resolução.

#### Total de chamados

```dax
tt chamados =
COUNTA(CHAMADOS[EMPRESA QUE ABRIU])
```

Contabiliza os registros com a empresa solicitante preenchida.

#### Alerta operacional

```dax
LIMITE DE CHAMADOS =
IF(
    [CHAMADOS EM ABERTO] >= 4,
    "RED",
    "GREEN"
)
```

Define a cor de alerta conforme o volume de chamados em aberto.

#### Limites de referência

```dax
ALTO = 4.0

MEDIO = 2.0

BAIXO = 0.0
```

Medidas constantes utilizadas como referências para indicadores operacionais.

### Troubleshooting — Diagnóstico e resolução de problemas

Durante a revisão técnica do projeto, foi identificado um erro de conexão com a fonte de dados:

`DataSource.NotFound`

O problema estava relacionado à alteração do caminho do arquivo Excel utilizado como fonte.

Procedimentos realizados:

1. Identificação das consultas afetadas.
2. Análise das configurações da fonte de dados.
3. Correção do caminho do arquivo Excel.
4. Verificação das dependências entre consultas.
5. Atualização das visualizações do Power Query.
6. Aplicação das alterações ao modelo.
7. Teste de propagação dos filtros de calendário.
8. Validação da abertura do arquivo PBIX disponibilizado no GitHub.

### Testes de funcionamento

- Validação dos relacionamentos ativos.
- Verificação da resposta dos indicadores aos filtros de data.
- Conferência dos registros da tabela CHAMADOS.
- Revisão de sete medidas DAX.
- Teste de abertura do arquivo publicado no GitHub.


### Melhorias implementadas — Versão 2

- Correção da conexão com a fonte de dados Excel.
- Correção dos títulos dos gráficos de chamados por loja e por analista.
- Aplicação de formatação condicional dinâmica utilizando DAX.
- Reutilização da medida LIMITE DE CHAMADOS.
- Teste das regras de alerta operacional.
- Atualização das imagens do dashboard.
- Atualização da apresentação em PDF.

### Melhorias futuras

- Otimização das medidas de contagem.
- Centralização dos limites operacionais em medidas reutilizáveis.
- Parametrização do caminho da fonte de dados.
- Ampliação dos indicadores de desempenho operacional.

## Download — Versão atualizada

[Baixar projeto Power BI — Versão 2](Dashboard_Operacoes_Atendimento_v2.pbix)

O arquivo pode ser aberto no Power BI Desktop. Para atualizar os dados, será necessário ter acesso à fonte Excel correspondente e configurar seu caminho.

A versão 2 incorpora a correção da conexão com a fonte de dados, a revisão dos títulos dos gráficos e a aplicação de formatação condicional dinâmica utilizando DAX. A apresentação em PDF e as imagens de Chamados e Detalhamento foram atualizadas para acompanhar as melhorias realizadas.

---

Projeto educacional desenvolvido por Daniel Viana, como parte do portfólio de Business Intelligence e Análise de Dados.



