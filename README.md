# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

> **Challenge Motiva 2026.2 — Sprint 1**  
> Documento de pesquisa, análise e proposta técnica.

## Identificação da equipe

- **Equipe:** Grupo 25
- **Integrantes e RMs:**
  - Gabriel Ferreira da Silva — RM574677
  - José Kauan Medeiros Machado — RM574820
  - Murilo Ribeiro Falconeri — RM576351
  - Gustavo Rocha Caxias — RM576609
- **Repositório GitHub:** https://github.com/FIAP-CC2026/challange

---

## Sumário

1. [Contexto e descrição do problema](#1-contexto-e-descrição-do-problema)
2. [Frente 1 — Contexto e problema](#2-frente-1--contexto-e-problema)
3. [Frente 2 — Base técnica e organização dos dados](#3-frente-2--base-técnica-e-organização-dos-dados)
4. [Frente 3 — Arquitetura e inteligência de decisão](#4-frente-3--arquitetura-e-inteligência-de-decisão)
5. [Proposta de funcionalidades do painel](#5-proposta-de-funcionalidades-do-painel)
6. [Papel da análise computacional e da inteligência artificial](#6-papel-da-análise-computacional-e-da-inteligência-artificial)
7. [Plano da Sprint 2](#7-plano-da-sprint-2)
8. [Limitações e premissas da Sprint 1](#8-limitações-e-premissas-da-sprint-1)
9. [Referências](#9-referências)

---

## 1. Contexto e descrição do problema

A operação de uma infraestrutura rodoviária depende de equipamentos tecnológicos que apoiam a segurança dos usuários, o acompanhamento do tráfego e a continuidade dos serviços. Entre esses ativos e sistemas estão câmeras de circuito fechado de televisão (CFTV), painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas (SCA) e dispositivos de comunicação de emergência (*Callbox*).

Esses equipamentos e sistemas produzem informações de funcionamento, alarmes, ocorrências e históricos de manutenção. Quando os registros ficam distribuídos entre diferentes sistemas e planilhas, a equipe responsável pode ter dificuldade para identificar padrões, comparar a condição dos ativos e decidir quais atendimentos devem ser priorizados.

A quantidade de alarmes, isoladamente, não representa necessariamente o risco de um equipamento. Um ativo pode emitir vários avisos de baixa gravidade e continuar operacional, enquanto outro pode apresentar uma falha menos frequente, mas com impacto elevado para a operação. Por isso, a análise deve considerar o contexto, a evolução dos sinais e a importância operacional de cada equipamento.

O **Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)** é proposto como uma plataforma para centralizar dados, acompanhar a condição dos equipamentos, identificar possíveis anomalias e apoiar a priorização da manutenção por meio de critérios rastreáveis.

### 1.1 Objetivo geral

Propor uma solução capaz de transformar dados de condição de ativos rodoviários em informações úteis para a tomada de decisão, apoiando a identificação antecipada de degradações e a priorização de atividades de manutenção conforme o risco e o impacto operacional.

### 1.2 Objetivos específicos

- Organizar o cadastro e o histórico dos equipamentos em uma estrutura padronizada.
- Consolidar informações de telemetria, alarmes, inspeções e intervenções.
- Definir indicadores para acompanhar a condição dos ativos.
- Classificar os equipamentos em condições normal, atenção e crítica.
- Combinar condição, probabilidade de falha e criticidade operacional na priorização.
- Apresentar os resultados em um painel de acompanhamento.
- Manter o histórico das informações e das recomendações para permitir auditoria e análise posterior.

### 1.3 Escopo e premissas

Este documento apresenta uma proposta conceitual para a Sprint 1. Os exemplos numéricos e registros utilizados nas demonstrações são **simulados** e não representam dados reais da Motiva. Os limites, pesos e regras apresentados são hipóteses iniciais da equipe e deverão ser calibrados com especialistas da operação e validados com dados históricos antes de serem utilizados em produção.

---

## 2. Frente 1 — Contexto e problema

### 2.1 Equipamentos e sua importância operacional

Os equipamentos tecnológicos rodoviários possuem funções diferentes. Por esse motivo, os sinais relevantes para avaliar sua condição também variam de acordo com o tipo de ativo.

| Equipamento ou sistema | Função operacional | Exemplos de dados monitoráveis | Possíveis consequências de indisponibilidade |
|---|---|---|---|
| Câmera de CFTV | Permitir o acompanhamento visual de trechos, acessos e ocorrências | Estado de conexão, disponibilidade, perda de comunicação, qualidade da imagem, reinicializações e temperatura interna, quando disponível | Redução da capacidade de verificação visual de ocorrências e do acompanhamento do trecho |
| Painel de Mensagens Variáveis (PMV) | Exibir orientações, alertas e mensagens aos usuários da rodovia | Estado de comunicação, disponibilidade, falhas de módulos, falha de exibição, temperatura e registros de comandos | Impossibilidade de transmitir mensagens operacionais pelo painel afetado |
| Sistema de Análise de Tráfego (SAT) | Apoiar a coleta e a análise de informações relacionadas ao fluxo de veículos | Estado dos sensores, disponibilidade, volume de registros, falhas de comunicação e consistência das leituras | Redução da disponibilidade ou da confiabilidade das informações utilizadas para acompanhar o tráfego |
| Estação meteorológica (SCA) | Coletar informações ambientais relevantes para a operação | Chuva, temperatura, umidade, visibilidade, vento, disponibilidade dos sensores e qualidade das leituras | Redução da disponibilidade de dados ambientais para apoiar decisões operacionais |
| Callbox | Permitir a comunicação de emergência a partir de pontos da rodovia | Estado de comunicação, disponibilidade, teste de chamada, falhas de alimentação e histórico de acionamentos | Indisponibilidade de um canal de comunicação de emergência naquele ponto |

Os dados efetivamente disponíveis dependem dos sensores, controladores, protocolos e integrações de cada fabricante. Portanto, o CMA deverá permitir atributos específicos por categoria de equipamento, sem exigir que todos os ativos possuam exatamente os mesmos sinais.

### 2.2 Falhas, sinais e impactos

A identificação de problemas deve relacionar três elementos:

1. **Falha ou anomalia:** comportamento diferente do esperado, como perda de comunicação, leitura inconsistente ou indisponibilidade.
2. **Evidência:** dado que permite observar o comportamento, como duração da interrupção, frequência de alarmes, variação de uma medição ou resultado de inspeção.
3. **Impacto:** consequência operacional caso o problema persista ou evolua.

Exemplos:

| Equipamento ou sistema | Possível problema | Evidências que podem indicar o problema | Impacto potencial |
|---|---|---|---|
| CFTV | Perda intermitente de comunicação | Quantidade de desconexões, duração das interrupções e reinicializações | Perda temporária de acompanhamento visual |
| PMV | Falha de exibição | Confirmação de comando sem retorno esperado, falha de módulo e indisponibilidade | Mensagem planejada deixa de ser exibida |
| SAT | Falha ou inconsistência de sensores | Ausência de atualização, leituras incompatíveis e falhas de comunicação | Informações de tráfego incompletas ou pouco confiáveis |
| SCA | Sensor com leitura inconsistente | Leituras fora de faixa plausível, ausência de atualização e divergência em relação a verificações | Decisões podem ser tomadas com dados ambientais incompletos ou pouco confiáveis |
| Callbox | Falha no canal de comunicação | Testes sem sucesso, falhas de conexão e indisponibilidade registrada | Canal de comunicação de emergência pode não estar disponível |

Uma ocorrência isolada deve ser analisada com cautela. Por exemplo, uma desconexão breve pode decorrer de uma interrupção pontual de comunicação. Quando as desconexões se tornam frequentes ou duradouras, podem indicar degradação ou instabilidade que merece investigação.

### 2.3 Manutenção corretiva, preventiva e preditiva

| Abordagem | Como funciona | Exemplo | Característica |
|---|---|---|---|
| Corretiva | A intervenção ocorre após a identificação de uma falha | Substituir um componente após a perda de funcionamento de um PMV | Atua sobre uma falha já ocorrida |
| Preventiva | A intervenção é programada em intervalos definidos ou conforme recomendações técnicas | Realizar inspeções periódicas e substituições previstas no plano de manutenção | Busca reduzir a probabilidade de falhas por meio de ações programadas |
| Preditiva | A decisão é apoiada pelo acompanhamento da condição e pela análise de tendências | Investigar aumento progressivo de reinicializações ou instabilidade de comunicação | Busca identificar sinais de degradação e estimar a necessidade de intervenção |

O acompanhamento contínuo permite observar a evolução do comportamento de um equipamento, em vez de considerar apenas uma fotografia de sua condição. Isso pode contribuir para identificar alterações antes que provoquem indisponibilidade, organizar inspeções e direcionar recursos para ativos que apresentam maior risco.

A manutenção preditiva não elimina a necessidade das estratégias preventiva e corretiva. As três abordagens podem coexistir, de acordo com a natureza do ativo, a recomendação do fabricante, a criticidade e as condições operacionais.

### 2.4 Aprofundamento escolhido — Opção A: análise de equipamentos rodoviários

Nesta versão, foi selecionada a análise de equipamentos porque ela permite relacionar diretamente a função de cada ativo aos dados que podem ser coletados e às consequências de uma falha.

A análise de CFTV, PMV, SAT, SCA e Callbox demonstra que não existe um único indicador técnico adequado a todos os equipamentos. O CMA deverá combinar indicadores comuns — como disponibilidade e quantidade de ocorrências — com sinais específicos de cada categoria.

### 2.5 Fontes consultadas e evidências por equipamento

Para sustentar a análise da opção A com documentos verificáveis, foram consultados documentos técnicos de órgãos reguladores e de referência. A tabela reproduz apenas o que cada fonte afirma. Os documentos da ARTESP são metodologias de fiscalização de rodovias paulistas e foram usados como referência técnica, não como especificação da Motiva.

| Equipamento | O que a fonte descreve | Dados, falhas e verificações citados | Fonte |
|---|---|---|---|
| CFTV | Sistema de monitoramento por câmeras, cujas imagens são transmitidas ao CCO. A ANTT acompanha em tempo real imagens e dados de operação das rodovias federais concedidas | Equipamento inoperante quando não transmite imagens ao CCO ou não tem registro de gravação; defeitos de imagem (chuviscos, tela suja, câmera travada, falha de zoom, pouca definição); períodos de inoperância (início e fim); alertas da análise inteligente de vídeo | [1], [5] |
| PMV | Painéis fixos ligados permanentemente veiculando mensagens; painéis móveis posicionados conforme a necessidade (obras, congestionamentos); mensagens de advertência, orientação ou institucionais | Inoperante quando está offline para o CCO; LEDs apagados ou queimados; baixa luminosidade; nitidez; teste manual de troca de mensagem; duração máxima de 15 minutos por mensagem | [2] |
| Callbox | Caixas de chamada ao longo da rodovia para comunicação por voz entre o usuário e o CCO | Vistoria mensal de pelo menos 50% dos equipamentos de cada lote; causas de falha: sem sinal, não conecta, CCO não ouve, ruído, áudio baixo, ausência de totem ou de componentes; conservação (limpeza, pichação, ferrugem, fixação) | [3] |
| SAT | Sensor Automático de Tráfego, que conta e classifica veículos por faixa e registra a velocidade | Verificação do estado ativo do equipamento; comparação com contagem manual: volume dentro do erro admissível do fabricante ou 7%; velocidade média com diferença de até 7 km/h (até 100 km/h) ou 7% (acima) | [4] |
| SCA (estação meteorológica) | Estação fixa de sensores ambientais, parte de um sistema que apoia decisões de manutenção da via em condições adversas | Sensores de vento, visibilidade, umidade, precipitação e temperatura, além de superfície do pavimento e nível de água | [6], [7] |

Observações sobre o uso das fontes:

- **Sigla SAT.** A ARTESP define SAT como "Sensor Automático de Tráfego", enquanto o enunciado do Challenge usa "sistemas de análise de tráfego". A função de contagem e classificação é compatível, mas a sigla é expandida de modo diferente.
- **SCA.** As fontes da FHWA são norte-americanas e tratam de estações de sensores ambientais em rodovias. Foram usadas para os tipos de sensor, não para regras brasileiras.
- **Variáveis não confirmadas.** Os documentos da ARTESP não tratam de temperatura interna, de alimentação elétrica nem de diagnóstico interno de módulos. Essas variáveis, quando citadas nas tabelas das seções 2.1 e 2.2, são hipóteses de monitoramento que dependem do fabricante e da integração disponível.

**Manutenção e gestão de ativos.** Azevedo et al. [8] descrevem a manutenção preditiva como a que usa dados de sensores para acompanhar a deterioração do equipamento, a preventiva como a executada em intervalos programados e a corretiva como a que atua após a falha, programada ou não, e citam a norma NBR 5462 como referência. A norma ISO 55000 [9] define vocabulário e princípios para a gestão de ativos ao longo de todo o ciclo de vida, o que sustenta tratar os equipamentos como ativos com cadastro e histórico, como proposto na Frente 2.

### 2.5 Fontes consultadas e evidências por equipamento

Para sustentar a análise da opção A com documentos verificáveis, foram consultados documentos técnicos de órgãos reguladores e de referência. A tabela reproduz apenas o que cada fonte afirma. Os documentos da ARTESP são metodologias de fiscalização de rodovias paulistas e foram usados como referência técnica, não como especificação da Motiva.

| Equipamento | O que a fonte descreve | Dados, falhas e verificações citados | Fonte |
|---|---|---|---|
| CFTV | Sistema de monitoramento por câmeras, cujas imagens são transmitidas ao CCO. A ANTT acompanha em tempo real imagens e dados de operação das rodovias federais concedidas | Equipamento inoperante quando não transmite imagens ao CCO ou não tem registro de gravação; defeitos de imagem (chuviscos, tela suja, câmera travada, falha de zoom, pouca definição); períodos de inoperância (início e fim); alertas da análise inteligente de vídeo | [1], [5] |
| PMV | Painéis fixos ligados permanentemente veiculando mensagens; painéis móveis posicionados conforme a necessidade (obras, congestionamentos); mensagens de advertência, orientação ou institucionais | Inoperante quando está offline para o CCO; LEDs apagados ou queimados; baixa luminosidade; nitidez; teste manual de troca de mensagem; duração máxima de 15 minutos por mensagem | [2] |
| Callbox | Caixas de chamada ao longo da rodovia para comunicação por voz entre o usuário e o CCO | Vistoria mensal de pelo menos 50% dos equipamentos de cada lote; causas de falha: sem sinal, não conecta, CCO não ouve, ruído, áudio baixo, ausência de totem ou de componentes; conservação (limpeza, pichação, ferrugem, fixação) | [3] |
| SAT | Sensor Automático de Tráfego, que conta e classifica veículos por faixa e registra a velocidade | Verificação do estado ativo do equipamento; comparação com contagem manual: volume dentro do erro admissível do fabricante ou 7%; velocidade média com diferença de até 7 km/h (até 100 km/h) ou 7% (acima) | [4] |
| SCA (estação meteorológica) | Estação fixa de sensores ambientais, parte de um sistema que apoia decisões de manutenção da via em condições adversas | Sensores de vento, visibilidade, umidade, precipitação e temperatura, além de superfície do pavimento e nível de água | [6], [7] |

Observações sobre o uso das fontes:

- **Sigla SAT.** A ARTESP define SAT como "Sensor Automático de Tráfego", enquanto o enunciado do Challenge usa "sistemas de análise de tráfego". A função de contagem e classificação é compatível, mas a sigla é expandida de modo diferente.
- **SCA.** As fontes da FHWA são norte-americanas e tratam de estações de sensores ambientais em rodovias. Foram usadas para os tipos de sensor, não para regras brasileiras.
- **Variáveis não confirmadas.** Os documentos da ARTESP não tratam de temperatura interna, de alimentação elétrica nem de diagnóstico interno de módulos. Essas variáveis, quando citadas nas tabelas das seções 2.1 e 2.2, são hipóteses de monitoramento que dependem do fabricante e da integração disponível.

**Manutenção e gestão de ativos.** Azevedo et al. [8] descrevem a manutenção preditiva como a que usa dados de sensores para acompanhar a deterioração do equipamento, a preventiva como a executada em intervalos programados e a corretiva como a que atua após a falha, programada ou não, e citam a norma NBR 5462 como referência. A norma ISO 55000 [9] define vocabulário e princípios para a gestão de ativos ao longo de todo o ciclo de vida, o que sustenta tratar os equipamentos como ativos com cadastro e histórico, como proposto na Frente 2.

**Conclusão da Frente 1:** monitorar apenas a quantidade de alarmes é insuficiente. A solução deve considerar duração, recorrência, tendência, confiabilidade da informação e impacto operacional.

---

## 3. Frente 2 — Base técnica e organização dos dados

### 3.1 Cadastro e histórico dos ativos

Para permitir consultas e análises, cada equipamento deverá possuir uma identificação única e um conjunto padronizado de atributos.

| Grupo | Atributos propostos | Finalidade |
|---|---|---|
| Identificação | ID, código patrimonial, nome e tipo | Identificar unicamente o ativo |
| Localização | Rodovia, trecho, km, sentido, latitude e longitude | Localizar o equipamento e relacioná-lo ao contexto operacional |
| Características | Fabricante, modelo, número de série e data de instalação | Apoiar consultas técnicas e manutenção |
| Operação | Estado atual, data da última comunicação e disponibilidade | Acompanhar o funcionamento |
| Criticidade | Nível de criticidade e justificativa | Representar a importância operacional |
| Histórico | Alarmes, inspeções, manutenções e intervenções | Permitir análise temporal |
| Indicadores | Índice de saúde, risco calculado e data de cálculo | Registrar os resultados da análise |

Além do cadastro principal, recomenda-se separar os eventos e as intervenções em registros próprios. Isso evita que o cadastro do equipamento seja sobrescrito a cada nova ocorrência e permite manter um histórico cronológico.

### 3.2 Estrutura lógica proposta

A estrutura inicial pode ser organizada nas seguintes entidades:

- **Ativo:** cadastro e características do equipamento.
- **Leitura:** medições coletadas ao longo do tempo.
- **Alarme:** evento emitido pelo equipamento ou sistema integrado.
- **Inspeção:** avaliação realizada por uma equipe ou procedimento técnico.
- **Manutenção:** intervenção executada ou programada.
- **Avaliação de saúde:** resultado do cálculo do índice de saúde em determinado instante.
- **Recomendação:** decisão sugerida pelo CMA, com os critérios que levaram à recomendação.

Relacionamentos principais:

- Um ativo pode possuir várias leituras.
- Um ativo pode possuir vários alarmes.
- Um ativo pode possuir várias inspeções e manutenções.
- Um ativo pode possuir várias avaliações de saúde ao longo do tempo.
- Uma avaliação pode originar uma ou mais recomendações.

### 3.3 Exemplo de registro simulado

```json
{
  "id": "ATV-0001",
  "type": "CFTV",
  "location": {
    "highway": "SP-000",
    "kilometer": 42.5,
    "direction": "Norte"
  },
  "operationalStatus": "OPERATIONAL",
  "criticality": 4,
  "lastCommunication": "2026-11-29T18:30:00-03:00",
  "metrics": {
    "availabilityPercentage": 96.5,
    "communicationFailures7d": 8,
    "totalDowntimeMinutes7d": 42
  },
  "healthIndex": 82.85,
  "healthStatus": "NORMAL"
}
```

O exemplo é fictício e serve apenas para demonstrar uma possível representação dos dados. Em uma implementação real, as medições deverão possuir data e hora, origem, unidade de medida e informação de qualidade, sempre que aplicável.

### 3.4 Organização, consulta e atualização

A proposta é utilizar um banco de dados relacional para armazenar o cadastro e o histórico dos ativos, permitindo relacionar equipamentos, eventos, inspeções e manutenções.

As consultas poderão utilizar filtros por:

- Identificador ou tipo de equipamento.
- Rodovia, trecho, quilômetro ou sentido.
- Estado operacional e classificação de saúde.
- Nível de criticidade.
- Período de ocorrência.
- Faixa do índice de saúde.

Os resultados também poderão ser ordenados por índice de saúde crescente, criticidade ou data da última ocorrência. Essa ordenação ajuda a apresentar primeiro os equipamentos que exigem maior atenção, de acordo com o critério selecionado.

### 3.5 Aplicação de algoritmos e estruturas de programação

O processamento dos dados pode utilizar conceitos fundamentais de programação:

| Conceito | Aplicação no CMA |
|---|---|
| Variáveis e tipos | Armazenar disponibilidade, duração de interrupções, criticidade e índices |
| Estruturas condicionais | Classificar o equipamento conforme os limites definidos |
| Repetições | Percorrer os ativos e processar seus registros |
| Funções | Separar cálculos de disponibilidade, saúde, risco e priorização |
| Busca | Localizar equipamentos por ID, tipo ou localização |
| Ordenação | Exibir ativos por criticidade, risco ou índice de saúde |
| Estruturas de dados | Organizar coleções de ativos, leituras, alarmes e recomendações |

A separação das regras em funções permite testar cada cálculo individualmente e facilita alterações futuras nos critérios.

### 3.6 Aprofundamento escolhido — Opção C: modelagem matemática do índice de saúde

O índice de saúde tem como objetivo resumir a condição observada do equipamento em uma escala de 0 a 100. Quanto maior o índice, melhor a condição estimada.

Propõe-se inicialmente um modelo baseado em quatro fatores normalizados:

- **D — Disponibilidade:** percentual de tempo em que o equipamento esteve disponível.
- **A — Alarmes:** pontuação normalizada que representa a frequência e a gravidade dos alarmes. Uma pontuação maior representa uma condição mais favorável.
- **I — Inspeções:** avaliação técnica mais recente, convertida para uma escala de 0 a 100.
- **T — Tendência:** pontuação que representa a evolução recente dos indicadores de condição. Uma pontuação maior representa estabilidade ou melhora.

A fórmula proposta é:

\[
IH = 0{,}35D + 0{,}25A + 0{,}25I + 0{,}15T
\]

Em que:

\[
0 \leq D,A,I,T \leq 100
\]

Os pesos são uma hipótese inicial de modelagem, não valores definidos pela Motiva. A disponibilidade recebeu maior peso por representar diretamente o tempo de funcionamento; alarmes e inspeções representam evidências complementares; a tendência permite considerar a evolução da condição.

#### 3.6.1 Normalização dos fatores

- **Disponibilidade:** utilizar o percentual observado no período analisado.
- **Alarmes:** transformar frequência e severidade em uma pontuação, na qual maior quantidade ou gravidade de eventos reduz a nota.
- **Inspeções:** converter a avaliação técnica para uma escala de 0 a 100, conforme critérios definidos por especialistas.
- **Tendência:** atribuir uma pontuação maior quando os indicadores permanecem estáveis e menor quando apresentam degradação.

É importante evitar a interpretação de que mais alarmes sempre significam pior condição. Os alarmes devem ser classificados por severidade, recorrência e contexto, evitando que eventos informativos tenham o mesmo peso de falhas relevantes.

Caso uma variável necessária não esteja disponível, o sistema não deverá tratá-la automaticamente como zero. A ausência deverá ser identificada como dado faltante e tratada por uma regra explícita, como sinalizar avaliação incompleta ou recalcular os pesos disponíveis mediante critério previamente definido.

#### 3.6.2 Exemplos simulados de cálculo

| Equipamento | D | A | I | T | Índice de saúde |
|---|---:|---:|---:|---:|---:|
| CFTV — ATV-0001 | 96 | 80 | 75 | 70 | 82,85 |
| PMV — ATV-0002 | 90 | 60 | 65 | 55 | 71,00 |
| SCA — ATV-0003 | 70 | 45 | 50 | 40 | 54,25 |

Exemplo do cálculo do CFTV:

\[
IH = (0{,}35 \times 96) + (0{,}25 \times 80) +
(0{,}25 \times 75) + (0{,}15 \times 70)
\]

\[
IH = 33{,}6 + 20 + 18{,}75 + 10{,}5 = 82{,}85
\]

A classificação inicial proposta é:

| Índice de saúde | Classificação | Interpretação |
|---|---|---|
| 80 a 100 | Normal | Condição geral satisfatória, mantendo o monitoramento |
| 50 a 79,99 | Atenção | Existem sinais que justificam acompanhamento ou inspeção |
| 0 a 49,99 | Crítica | Condição desfavorável, exigindo avaliação prioritária |

Esses intervalos são parâmetros iniciais para simulação. Eles deverão ser validados por categoria de equipamento, pois um mesmo valor pode representar condições diferentes em ativos com tecnologias e funções distintas.

**Conclusão da Frente 2:** a organização histórica dos dados é tão importante quanto o cálculo do indicador. Sem registros confiáveis e comparáveis ao longo do tempo, o índice pode transmitir uma percepção incorreta da condição do equipamento.

---

## 4. Frente 3 — Arquitetura e inteligência de decisão

### 4.1 Camadas e funcionalidades do CMA

A arquitetura proposta separa a entrada de dados, o armazenamento, o processamento das regras e a apresentação das informações.

| Camada | Responsabilidade | Exemplos de funcionalidades |
|---|---|---|
| Aquisição e integração | Receber dados dos equipamentos e sistemas existentes | Integração por API, importação de arquivos e recebimento de eventos |
| Tratamento e validação | Padronizar formatos, unidades, datas e qualidade dos registros | Validação de campos, identificação de duplicidades e tratamento de dados ausentes |
| Armazenamento | Manter cadastro, leituras e histórico | Persistência dos ativos, alarmes, inspeções e manutenções |
| Processamento | Calcular indicadores e executar regras | Disponibilidade, índice de saúde, tendência e classificação |
| Decisão | Relacionar condição e criticidade | Cálculo de risco e recomendação de atendimento |
| Apresentação | Exibir informações para os gestores | Painel, filtros, gráficos, mapa e histórico de recomendações |

### 4.2 Fluxo de informações

```mermaid
flowchart TD
    A["Equipamentos e sistemas externos"] --> B["Aquisição e integração"]
    B --> C["Validação e padronização"]
    C --> D["Armazenamento histórico"]
    D --> E["Processamento dos indicadores"]
    E --> F["Índice de saúde e análise de tendência"]
    F --> G["Regras de risco e priorização"]
    G --> H["Recomendações de manutenção"]
    H --> I["Painel operacional"]
    I --> J["Análise e decisão do gestor"]
    J --> K["Registro de inspeções e intervenções"]
    K --> D
```

O fluxo representa uma visão lógica. A forma de integração com os equipamentos dependerá das interfaces e dos sistemas disponibilizados para o projeto.

### 4.3 Condição, probabilidade de falha e criticidade

O índice de saúde representa a condição estimada do equipamento, mas não deve ser utilizado sozinho para determinar a prioridade de manutenção.

A priorização deve considerar pelo menos três dimensões:

1. **Condição:** resultado do índice de saúde e dos sinais observados.
2. **Probabilidade de falha:** estimativa baseada no histórico, na recorrência de eventos e na tendência de degradação.
3. **Impacto operacional:** consequência de uma eventual falha, considerando a função do ativo e sua importância para a operação.

Uma proposta inicial é utilizar uma matriz de risco:

\[
R = P \times I
\]

Em que:

- \(P\) = probabilidade de falha, classificada de 1 a 5.
- \(I\) = impacto operacional, classificado de 1 a 5.
- \(R\) = pontuação de risco, variando de 1 a 25.

A pontuação não é uma probabilidade percentual. É uma escala de apoio à priorização, que deverá possuir critérios objetivos para atribuição das notas.

| Pontuação de risco | Faixa proposta | Tratamento sugerido |
|---|---|---|
| 1 a 4 | Baixo | Manter monitoramento |
| 5 a 9 | Moderado | Acompanhar e avaliar necessidade de inspeção |
| 10 a 16 | Alto | Programar inspeção ou manutenção prioritária |
| 17 a 25 | Muito alto | Priorizar avaliação e atendimento operacional |

A classificação final deverá considerar também regras específicas de segurança. Um evento de severidade elevada pode exigir avaliação imediata mesmo que a pontuação agregada ainda não indique risco muito alto.

### 4.4 Aprofundamento escolhido — Opção A: regras de diagnóstico e priorização

Nesta versão, foi selecionada a definição de regras de diagnóstico e priorização, pois ela conecta os indicadores calculados à recomendação que será apresentada ao gestor.

Regras iniciais propostas:

| Condição observada | Classificação | Recomendação |
|---|---|---|
| Índice de saúde igual ou superior a 80, sem alarmes relevantes | Normal | Manter monitoramento |
| Índice entre 50 e 79,99 ou tendência de degradação | Atenção | Acompanhar indicadores e avaliar inspeção |
| Índice inferior a 50 | Crítica | Solicitar avaliação técnica prioritária |
| Alarme de severidade elevada ou indisponibilidade de função essencial | Exceção crítica | Gerar alerta prioritário, independentemente do índice |

As regras devem considerar o tipo de equipamento. Por exemplo, a ausência de comunicação de um Callbox pode ter implicação diferente da ausência temporária de uma leitura secundária de uma estação meteorológica.

#### 4.4.1 Exemplos de aplicação

**Cenário 1 — CFTV com condição estável**

- Índice de saúde: 88.
- Criticidade operacional: 3.
- Sem alarmes relevantes recentes.
- Recomendação: manter monitoramento e seguir o plano de inspeção.

**Cenário 2 — PMV com degradação gradual**

- Índice de saúde: 68.
- Criticidade operacional: 4.
- Aumento da frequência de falhas de comunicação.
- Recomendação: acompanhar a tendência e programar inspeção técnica.

**Cenário 3 — Callbox indisponível**

- Índice de saúde: 42.
- Criticidade operacional: 5.
- Falha de comunicação identificada em teste.
- Recomendação: priorizar avaliação e atendimento, devido à função operacional do equipamento.

Os cenários são hipotéticos. A recomendação final deverá ser validada por profissionais responsáveis pela operação e pela manutenção.

### 4.5 Análise de tendências e previsão

Além de avaliar o índice atual, o CMA poderá acompanhar sua evolução ao longo do tempo. Uma queda contínua pode indicar degradação, mesmo quando o valor atual ainda está dentro da faixa normal.

Uma possibilidade de análise é utilizar regressão linear simples para estimar a tendência de um indicador. Nesse modelo:

\[
y = ax + b
\]

Em que:

- \(x\) representa o tempo, que pode ser medido em dias ou semanas.
- \(y\) representa o indicador observado, como o índice de saúde.
- \(a\) representa a inclinação da reta, indicando a direção e a velocidade média da variação.
- \(b\) representa o valor estimado quando \(x = 0\).

Se o coeficiente \(a\) for negativo, o indicador apresenta tendência de queda no período analisado. Essa informação pode servir como sinal para investigação, mas não deve ser interpretada isoladamente como uma previsão garantida de falha.

### 4.6 Critérios de rastreabilidade

Cada classificação ou recomendação deverá registrar, sempre que possível:

- Identificador do ativo.
- Data e hora do processamento.
- Valores de entrada utilizados.
- Versão dos pesos e das regras aplicadas.
- Índice de saúde calculado.
- Probabilidade e impacto atribuídos.
- Resultado da classificação.
- Recomendação emitida.
- Eventual decisão do responsável e justificativa.

Esse histórico permite compreender por que um equipamento foi priorizado em determinado momento e comparar a recomendação com o resultado de inspeções e manutenções posteriores.

### 4.7 Rede de ativos como grafo: BFS, DFS, conectividade e validações

As tabelas de cadastro e de eventos mostram a condição de cada equipamento, mas não mostram como os equipamentos se relacionam. Na operação, vários ativos dependem de um mesmo caminho de comunicação até o Centro de Controle Operacional (CCO). Se um nó dessa rede falha, outros ativos podem ficar sem comunicação mesmo estando em bom estado. Para representar essa dependência, a rede é modelada como um **grafo**: cada **nó** é um ativo (ou o CCO) e cada **aresta** é um enlace de comunicação entre dois nós. A topologia usada abaixo é simulada, e a real dependerá da infraestrutura da Motiva.

#### 4.7.1 Representação

O grafo é guardado como uma **lista de adjacência**, um dicionário em que cada chave é o identificador de um ativo e o valor é a lista de seus vizinhos. A escolha mantém o acesso direto por identificador, como no cadastro. O grafo é não direcionado e sem pesos: o enlace vale nos dois sentidos, e a distância é medida em saltos. Os ativos ATV-0001, ATV-0002 e ATV-0003 são os mesmos dos exemplos das seções 3.3 e 3.6.2.

| Nó | Tipo | Km |
|---|---|---:|
| CCO | Centro de controle | — |
| ATV-0001 | CFTV | 42,5 |
| ATV-0006 | CFTV | 43,0 |
| ATV-0004 | Callbox | 44,0 |
| ATV-0007 | Callbox | 45,5 |
| ATV-0002 | PMV | 46,0 |
| ATV-0005 | SAT | 48,0 |
| ATV-0003 | SCA | 50,0 |

Enlaces simulados: CCO–ATV-0001, ATV-0001–ATV-0004, ATV-0004–ATV-0002, ATV-0002–ATV-0005, ATV-0005–ATV-0003, CCO–ATV-0006, ATV-0006–ATV-0007 e ATV-0007–ATV-0002. A rede forma um anel (CCO, ATV-0001, ATV-0004, ATV-0002, ATV-0007, ATV-0006 e de volta ao CCO) e uma cauda (ATV-0005 e ATV-0003 ligados apenas ao ATV-0002).

```mermaid
flowchart LR
    CCO --- A1["ATV-0001 CFTV"]
    A1 --- A4["ATV-0004 Callbox"]
    A4 --- A2["ATV-0002 PMV"]
    A2 --- A5["ATV-0005 SAT"]
    A5 --- A3["ATV-0003 SCA"]
    CCO --- A6["ATV-0006 CFTV"]
    A6 --- A7["ATV-0007 Callbox"]
    A7 --- A2
```

#### 4.7.2 Busca em largura (BFS)

A BFS visita primeiro todos os vizinhos diretos do nó de origem, depois os vizinhos dos vizinhos, e assim por diante. Ela usa uma **fila** (primeiro a entrar, primeiro a sair): o nó que entra primeiro na fila é o primeiro a ter os vizinhos visitados. Por isso o nível de cada nó é o menor número de saltos até a origem.

Considerando os enlaces na ordem em que foram listados, a ordem de visita a partir do CCO é CCO, ATV-0001, ATV-0006, ATV-0004, ATV-0007, ATV-0002, ATV-0005, ATV-0003, com estes níveis:

| Nível (saltos) | Nós |
|---:|---|
| 0 | CCO |
| 1 | ATV-0001, ATV-0006 |
| 2 | ATV-0004, ATV-0007 |
| 3 | ATV-0002 |
| 4 | ATV-0005 |
| 5 | ATV-0003 |

Uso no CMA: encontrar o equipamento de um certo tipo mais próximo de um ponto. O Callbox mais próximo do SCA (ATV-0003) é o ATV-0004, a 3 saltos, e o mais próximo do CFTV ATV-0001 é o mesmo ATV-0004, a 1 salto. Como a medida é em saltos de rede e não em quilômetros, uma versão futura poderia ponderar as arestas pela distância.

#### 4.7.3 Busca em profundidade (DFS)

A DFS segue um caminho até o fim antes de voltar e tentar outro. Ela usa uma **pilha** (último a entrar, primeiro a sair). Considerando a mesma ordem dos enlaces, a ordem a partir do CCO é CCO, ATV-0001, ATV-0004, ATV-0002, ATV-0005, ATV-0003, ATV-0007, ATV-0006. A DFS percorre toda a cadeia a jusante de um ativo antes de passar às ramificações vizinhas, o que é útil para listar tudo que depende de um nó (propagação de uma falha). A BFS e a DFS têm custo proporcional ao número de nós mais arestas, e neste exemplo isso significa 8 nós e 8 enlaces.

#### 4.7.4 Conectividade e pontos únicos de falha

Um **componente conexo** é um conjunto de nós que se alcançam entre si por algum caminho. A rede saudável tem um único componente, ou seja, todo ativo alcança o CCO. Para simular uma falha, o nó defeituoso é removido e os componentes são recalculados.

| Falha simulada | Componentes após a falha | Ativos sem comunicação com o CCO |
|---|---|---|
| ATV-0004 (Callbox) | 1 | nenhum, pois o anel oferece caminho alternativo |
| ATV-0002 (PMV) | 2: {CCO, ATV-0001, ATV-0006, ATV-0004, ATV-0007} e {ATV-0005, ATV-0003} | ATV-0005 e ATV-0003 |

O ATV-0002 é um ponto único de falha: sua indisponibilidade isola dois outros ativos. Isso reforça a regra da seção 4.3, em que o impacto operacional (I) de um ativo não depende só da sua função, mas também de **quantos ativos dependem dele para se comunicar**. A análise de conectividade fornece esse número de forma objetiva.

#### 4.7.5 Validações

Antes de calcular qualquer indicador, o CMA valida os dados da rede. As regras são:

| Regra | Mensagem |
|---|---|
| Enlace aponta para ativo que não existe no cadastro | `enlace A-B: ativo inexistente` |
| Enlace liga um ativo a ele mesmo | `enlace A-A: laço em si mesmo` |
| Mesmo enlace cadastrado duas vezes | `enlace A-B: repetido` |
| Ativo sem nenhum enlace | `ATV-xxxx: ativo sem nenhum enlace` |
| Ativo que não alcança o CCO (BFS a partir do CCO) | `ATV-xxxx: não alcança o CCO` |

Aplicadas aos dados simulados acima, as regras devem devolver uma lista de erros vazia. Se forem inseridos erros de propósito (um ATV-0008 sem enlaces, um enlace para ATV-0009, que não existe, um laço em ATV-0001 e um enlace repetido), a validação deve apontar exatamente quatro mensagens, uma para cada erro. Dois ativos ligados entre si, mas não ao CCO, devem ser apontados como "não alcança o CCO".

#### 4.7.6 Limitações

A topologia é simulada e o grafo não representa a rede real da Motiva. O modelo trata os enlaces como todos iguais, sem capacidade ou latência. A falha de um nó é binária (funciona ou não funciona), enquanto na prática existem degradações parciais. Na Sprint 2, o grafo será implementado em Python com dicionários e listas, como as demais estruturas previstas.

**Conclusão da Frente 3:** a arquitetura deve transformar dados em recomendações explicáveis. O painel não deve apresentar somente uma classificação final; deve permitir consultar os indicadores, os eventos e as regras que contribuíram para aquele resultado.

---

## 5. Proposta de funcionalidades do painel

O painel operacional deverá oferecer uma visão geral da condição dos ativos e permitir que o gestor aprofunde a análise de cada equipamento.

### 5.1 Visão geral

Indicadores sugeridos:

- Total de ativos cadastrados.
- Quantidade e percentual de ativos normais, em atenção e críticos.
- Ativos indisponíveis no momento.
- Ativos com maior risco operacional.
- Recomendações pendentes de avaliação.
- Quantidade de alarmes por período e severidade.

### 5.2 Gráficos e consultas

| Visualização | Objetivo |
|---|---|
| Gráfico de distribuição por condição | Mostrar quantos ativos estão normais, em atenção ou críticos |
| Ranking por índice de saúde | Identificar ativos com menores índices |
| Série temporal do índice de saúde | Acompanhar a evolução da condição de um equipamento |
| Alarmes por categoria e severidade | Identificar tipos de ocorrência recorrentes |
| Comparação por tipo de equipamento | Observar diferenças entre categorias de ativos |
| Mapa geográfico | Visualizar a localização dos ativos e destacar aqueles que precisam de atenção |

### 5.3 Detalhe do equipamento

Ao selecionar um ativo, o gestor deverá visualizar seu cadastro, localização, estado operacional, índice de saúde, componentes do cálculo, histórico de alarmes, inspeções, manutenções e recomendações.

A interface deverá apresentar a data da última atualização e sinalizar quando os dados estiverem desatualizados ou incompletos. Essa informação é importante para evitar que um indicador antigo seja interpretado como a condição atual do equipamento.

---

## 6. Papel da análise computacional e da inteligência artificial

A análise computacional será responsável por transformar os registros recebidos em indicadores e classificações. Inicialmente, o CMA poderá utilizar regras determinísticas e cálculos matemáticos transparentes, permitindo que a equipe compreenda e valide os resultados.

A inteligência artificial poderá ser incorporada gradualmente como apoio, especialmente em atividades como:

- Identificação de padrões incomuns em séries históricas.
- Detecção de alterações no comportamento de equipamentos.
- Apoio à análise de tendências de degradação.
- Agrupamento de ocorrências semelhantes.
- Geração de resumos explicativos a partir de indicadores e históricos.

A utilização de inteligência artificial não deverá substituir a validação técnica nem tomar decisões operacionais críticas de forma autônoma. As recomendações precisam apresentar as evidências utilizadas e permanecer sujeitas à avaliação dos responsáveis.

Para a primeira versão, a prioridade será construir uma base confiável de dados, indicadores e regras explicáveis. Modelos mais avançados dependem de quantidade e qualidade adequadas de dados históricos, além de validação de desempenho.

---

## 7. Plano da Sprint 2

A Sprint 2 terá como objetivo transformar a proposta documental do CMA em um protótipo funcional, utilizando dados simulados coerentes com a operação de ativos rodoviários.

### Funcionalidades previstas

- Cadastro e consulta de equipamentos, incluindo tipo, localização, criticidade e estado operacional.
- Registro de alarmes, inspeções e ocorrências simuladas.
- Cálculo do índice de saúde do ativo.
- Classificação em condição normal, atenção ou crítica.
- Priorização de manutenção conforme condição, risco e criticidade operacional.
- Exibição de um painel inicial com indicadores, ranking de ativos e histórico de ocorrências.
- Visualização da evolução do índice de saúde para identificar tendência de degradação.

### Sequência de implementação

1. Definir a estrutura dos dados simulados e o cadastro dos ativos.
2. Implementar regras de validação e atualização dos registros.
3. Implementar o cálculo do índice de saúde e a classificação da condição.
4. Implementar as regras de risco e recomendação de manutenção.
5. Criar a visualização inicial dos indicadores e dos ativos prioritários.
6. Testar cenários normal, atenção e crítico e registrar os resultados.

### Tecnologias previstas

- Python para regras, cálculos e processamento dos dados.
- Estruturas de dados nativas, como listas e dicionários, na primeira versão.
- CSV ou JSON para os dados simulados.
- Interface web ou aplicativo como evolução posterior, após validar as regras e os indicadores.

---

## 8. Limitações e premissas da Sprint 1

Esta documentação apresenta uma proposta conceitual elaborada a partir do enunciado do Challenge Motiva 2026.2. Não foram utilizados dados operacionais reais da Motiva.

Os registros, exemplos numéricos e cenários apresentados são simulados e têm finalidade demonstrativa. Os pesos do índice de saúde, os limites de classificação e as faixas de risco são hipóteses de modelagem propostas para esta pesquisa, não parâmetros oficiais da operação.

A disponibilidade efetiva de cada variável depende dos equipamentos, sensores, sistemas de origem e integrações existentes. Da mesma forma, os critérios propostos precisam ser interpretados como referências conceituais, pois sua aplicação operacional depende de validação técnica.

Assim, o CMA descrito neste documento representa uma proposta de organização, monitoramento e apoio à decisão, e não um diagnóstico real dos ativos rodoviários.

## 9. Referências

- **FIAP / Challenge Motiva 2026.2.** Enunciado do desafio e orientações da Sprint 1, material disponibilizado à equipe.
- **Python Software Foundation.** Python Tutorial — Control Flow Tools. https://docs.python.org/3/tutorial/controlflow.html
- **PostgreSQL Global Development Group.** PostgreSQL Documentation. https://www.postgresql.org/docs/
- **Mermaid.** Flowcharts — Mermaid Documentation. https://mermaid.js.org/syntax/flowchart.html
- **Prisma.** Prisma ORM Documentation. https://www.prisma.io/docs
- **Next.js.** Next.js Documentation. https://nextjs.org/docs
- **NestJS.** NestJS Documentation. https://docs.nestjs.com/

### Fontes técnicas (seções 2.5 e 4.7)

1. ARTESP/SUROD. *Metodologia de Fiscalização das Câmeras do Circuito Fechado de Televisão* (ET-SUROD-GEFOR-S-EQP-CFTV, Rev. 0). https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/10398f1e-965c-41a9-9034-4ac47798c2ab/download/et-surod-gefor-s-eqp-cftv.pdf. Acesso em: 1 dez. 2026.
2. ARTESP/SUROD. *Metodologia de Fiscalização dos Painéis de Mensagem Variável* (ET-SUROD-GEFOR-S-EQP-PMV, Rev. 00, vigência a partir de 16/02/2026). https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/568bd409-e7aa-4092-83d8-03acd7c8bb90/download/et-surod-gefor-s-eqp-pmv.pdf. Acesso em: 1 dez. 2026.
3. ARTESP/SUROD. *Metodologia de Vistoria do Sistema de Comunicação com o Usuário via Call Box* (ET-SUROD-GEFOR-S-OPE-EQP-CALLBOX, Rev. 0, vigência a partir de 16/02/2026). https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/b59e842a-cf00-4446-8071-6ae626c5c721/download/et-surod-gefor-s-ope-eqp-callbox.pdf. Acesso em: 1 dez. 2026.
4. ARTESP/SUROD. *Metodologia para Fiscalização dos Parâmetros de Tráfego* (ET-SUROD-GEFOR-S-TRA-SAT, Rev. 0, vigência a partir de 16/02/2026). https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/01bc6044-0365-4f77-aa79-028a9f4fecb8/download/et-surod-gefor-s-tra-sat.pdf. Acesso em: 1 dez. 2026.
5. ANTT. *Centro Nacional de Supervisão Operacional (CNSO)*. https://www.gov.br/antt/pt-br/assuntos/centro-nacional-de-supervisao-operacional-cnso. Acesso em: 1 dez. 2026.
6. FHWA. *Road Weather Management Program: Road Weather Information System (RWIS)*, informativo técnico. https://ops.fhwa.dot.gov/Weather/resources/publications/tech_briefs/rwis.htm. s.d. Acesso em: 1 dez. 2026.
7. FHWA. *Road Weather Management Program: Environmental Sensor Stations*. https://ops.fhwa.dot.gov/weather/mitigating_impacts/interactive_ess.htm. s.d. Acesso em: 1 dez. 2026.
8. AZEVEDO, T. C. et al. *Engenharia de Manutenção: uma revisão de indicadores de manutenção e suas inter-relações*. https://repositorio.usp.br/bitstreams/d55dd33b-4a74-494d-b1cd-3963507e059c. Acesso em: 1 dez. 2026.
9. ISO. *ISO 55000:2024 — Asset management — Vocabulary, overview and principles*. https://committee.iso.org/sites/tc251/home/projects/published/iso-55000.html. Acesso em: 1 dez. 2026.
