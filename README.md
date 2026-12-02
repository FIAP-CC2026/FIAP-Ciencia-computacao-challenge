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
- **Repositório GitHub:** https://github.com/FIAP-CC2026/FIAP-Ciencia-computacao-challenge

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

Construímos a Frente 2 sobre um cenário fixo: um **trecho de serra fictício da Via Dutra (BR-116)** com três equipamentos monitorados. Para esse trecho, definimos o cadastro e o histórico dos ativos, o modelo de dados, as consultas e um **índice de saúde de 0 a 100**, testado em Python.

| Equipamento | Índice de saúde | Faixa |
|---|---:|:---:|
| 📷 `RSP-CFTV-0231` — câmera, km 228 | **82,80** | 🟢 Normal |
| 🪧 `RSP-PMV-0044` — painel de mensagens, km 221 | **68,25** | 🟡 Atenção |
| 📡 `RSP-SAT-0117` — sensor de tráfego, km 232 | **40,75** | 🔴 Crítico |

### 3.1 O trecho que usamos como referência

Para não trabalhar com dados soltos, escolhemos um cenário fixo e construímos toda a Frente 2 em cima dele. O cenário é um **trecho de serra fictício da BR-116 (Via Dutra)**, rodovia operada pela Motiva por meio da concessionária RioSP. A serra foi escolhida por reunir as condições que mais exigem dos equipamentos: curvas, neblina frequente, tráfego pesado de caminhões e poucas alternativas de rota quando algo dá errado.

> [!NOTE]
> Os equipamentos, quilômetros e medições deste capítulo são simulados pela equipe. A única coisa real é o contexto: o tipo de rodovia, o tipo de equipamento e as metas de disponibilidade, que tiramos de um contrato de concessão federal da ANTT.

No trecho simulado, trabalhamos com três equipamentos que aparecem ao longo de todo o capítulo:

| Código | Equipamento | Localização | Por que ele importa |
|---|---|---|---|
| RSP-CFTV-0231 | Câmera de monitoramento | km 228, sentido Rio, início da descida | É a primeira imagem que o CCO tem de um acidente na serra |
| RSP-PMV-0044 | Painel de mensagens variáveis | km 221, sentido Rio, antes da serra | Avisa sobre neblina e lentidão antes de o motorista entrar no trecho |
| RSP-SAT-0117 | Sensor de análise de tráfego | km 232, pista central | Mostra a formação de fila na subida, comum em horários de pico de caminhões |

O código segue um padrão que criamos: sigla da concessionária, tipo do equipamento e número sequencial. Bastam alguns caracteres para saber de onde o equipamento é e o que ele faz, sem consultar outra tabela.

---

### 3.2 O que guardar sobre cada equipamento

Separamos as informações em dois blocos. O primeiro é a "ficha" do equipamento, que quase não muda. O segundo é tudo o que acontece com ele ao longo do tempo. A ideia de manter um inventário bem estruturado como base da gestão aparece também no guia da FHWA sobre gestão de ativos de ITS (2020), que trata o inventário como o primeiro passo para definir metas e acompanhar o desempenho.

A ficha de cada equipamento tem:

- código, código patrimonial, tipo, fabricante, modelo e número de série;
- rodovia, km, sentido, latitude e longitude;
- data de instalação e vida útil esperada;
- identificador de rede, para ligar os dados recebidos ao equipamento certo;
- criticidade, de 1 a 4, com uma frase justificando o nível.
Já o histórico fica em tabelas próprias: medições, ocorrências (alarmes, com hora de início e de fim), vistorias de campo e intervenções de manutenção. Cada registro aponta para o código do equipamento e nunca é apagado. Quando a câmera do km 228 fica fora do ar das 2h14 às 2h51, isso vira uma linha nova; a ficha da câmera continua igual.

Sobre a criticidade, a regra que usamos é perguntar o que acontece se o equipamento parar. Se quase nada muda, é nível 1. Se o CCO perde visão ou informação, mas tem alternativa, é nível 2. Se a segurança do usuário ou uma meta do contrato é afetada, é nível 3. O nível 4 vale para equipamentos em trechos críticos como o da serra. Por isso a câmera e o painel do nosso cenário são nível 4, e o sensor de tráfego, que tem outro sensor 3 km adiante, ficou no nível 3.

---

### 3.3 Como os dados se ligam

O modelo tem sete tabelas. O desenho abaixo mostra como elas se relacionam:

<details>
<summary><b>🗂️ Ver diagrama entidade-relacionamento</b></summary>

```mermaid
erDiagram
    EQUIPAMENTO ||--o{ MEDICAO : "gera"
    EQUIPAMENTO ||--o{ OCORRENCIA : "registra"
    EQUIPAMENTO ||--o{ VISTORIA : "passa por"
    EQUIPAMENTO ||--o{ INTERVENCAO : "recebe"
    EQUIPAMENTO ||--o{ DIAGNOSTICO : "tem"
    DIAGNOSTICO ||--o{ RECOMENDACAO : "produz"
    RECOMENDACAO |o--o| INTERVENCAO : "vira"

    EQUIPAMENTO {
        string codigo PK
        string tipo
        string rodovia
        float km
        string sentido
        float latitude
        float longitude
        date instalado_em
        int criticidade
        string situacao
    }
    MEDICAO {
        int id PK
        string codigo_equip FK
        datetime momento
        string grandeza
        float valor
        string unidade
    }
    OCORRENCIA {
        int id PK
        string codigo_equip FK
        datetime inicio
        datetime fim
        string descricao
        string gravidade
    }
    VISTORIA {
        int id PK
        string codigo_equip FK
        date data
        int conceito
        string anotacoes
    }
    INTERVENCAO {
        int id PK
        string codigo_equip FK
        date data
        string modalidade
        string servico
    }
    DIAGNOSTICO {
        int id PK
        string codigo_equip FK
        datetime calculado_em
        float nota_d
        float nota_a
        float nota_i
        float nota_t
        float indice
        string faixa
    }
    RECOMENDACAO {
        int id PK
        int diagnostico_id FK
        string acao
        string motivo
    }
```

</details>

Vale explicar duas escolhas. A primeira é a ligação entre recomendação e intervenção: com ela dá para conferir, depois, se o que o CMA sugeriu foi feito e se resolveu. A segunda é guardar no diagnóstico as quatro notas parciais, e não só o índice. Se o gestor quiser saber por que o painel do km 221 está em atenção, a tabela mostra qual nota puxou o resultado para baixo.

Usamos um banco relacional porque os dados têm uma estrutura fixa e muitas ligações de "um para muitos". As chaves estrangeiras impedem que uma ocorrência seja registrada para um código que não existe.

---

### 3.4 Um registro de exemplo

É assim que a câmera do km 228 apareceria numa consulta ao sistema (dados simulados):

<details>
<summary><b>🧾 Ver registro em JSON</b></summary>

```json
{
  "codigo": "RSP-CFTV-0231",
  "tipo": "CFTV",
  "local": {
    "rodovia": "BR-116",
    "km": 228.0,
    "sentido": "Rio de Janeiro",
    "latitude": -22.7012,
    "longitude": -43.8731
  },
  "criticidade": 4,
  "situacao": "operando",
  "ultimoContato": "2026-11-30T05:58:00-03:00",
  "ultimos30dias": {
    "disponibilidade": 98.62,
    "metaContrato": 99.0,
    "ocorrencias": { "leves": 3, "moderadas": 1, "graves": 1 }
  },
  "diagnostico": {
    "calculadoEm": "2026-11-30T06:00:00-03:00",
    "notas": { "D": 98.0, "A": 68.0, "I": 75.0, "T": 85.0 },
    "indice": 82.8,
    "faixa": "normal"
  }
}
```

</details>

---

### 3.5 Consultas e atualização

As perguntas que o gestor faz ao sistema definem as consultas. As mais comuns, na nossa avaliação, são: quais equipamentos do trecho estão piores, quais estão com a vistoria vencida e quantos de cada tipo estão em cada faixa. A segunda consulta, por exemplo, ficaria assim:

```sql
-- Equipamentos de criticidade 3 ou 4 sem vistoria nos últimos 90 dias
SELECT e.codigo, e.tipo, e.km, MAX(v.data) AS ultima_vistoria
FROM equipamento e
LEFT JOIN vistoria v ON v.codigo_equip = e.codigo
WHERE e.criticidade >= 3
GROUP BY e.codigo, e.tipo, e.km
HAVING MAX(v.data) IS NULL
    OR MAX(v.data) < CURRENT_DATE - INTERVAL '90 days'
ORDER BY ultima_vistoria NULLS FIRST;
```

O `LEFT JOIN` é proposital: um equipamento que nunca passou por vistoria também precisa aparecer na lista, e no topo dela.

Na atualização, seguimos uma regra: a ficha só é alterada quando o equipamento muda (foi trocado, mudou de situação, ganhou nova criticidade). Tudo o que é medição, ocorrência ou diagnóstico é inserido como registro novo. Assim o histórico fica completo, e conseguimos, por exemplo, refazer o cálculo de um mês passado para conferir uma decisão.

---

### 3.6 Onde entram os algoritmos

Escrevemos o cálculo do índice em Python para testar o modelo com os três equipamentos do trecho. Cada fator ganhou sua própria função, com as regras explicadas na seção 3.7. Usamos estruturas condicionais para as faixas e para os limites de cada nota, laços para percorrer os equipamentos e um dicionário indexado pelo código para guardar os dados.

O dicionário foi escolhido para a busca: encontrar um equipamento pelo código leva, em média, tempo constante (O(1)), independentemente de quantos equipamentos existam. Se os dados estivessem numa lista sem ordem, seria preciso olhar um por um (O(n)). Com a lista ordenada, a busca binária resolveria em O(log n), cerca de 13 comparações para 5.000 equipamentos. Para montar a fila de atenção, usamos `sorted`, que ordena em O(n log n).

<details>
<summary><b>🐍 Ver código em Python</b></summary>

```python
equipamentos = {
    "RSP-CFTV-0231": {"meta": 99, "disp": 98.62, "ocorr": (3, 1, 1), "conceito": 4, "inclinacao": -1.5, "crit": 4},
    "RSP-PMV-0044":  {"meta": 97, "disp": 96.15, "ocorr": (8, 4, 0), "conceito": 3, "inclinacao": -5.0, "crit": 4},
    "RSP-SAT-0117":  {"meta": 97, "disp": 88.50, "ocorr": (0, 5, 1), "conceito": 2, "inclinacao": -7.0, "crit": 3},
}

def limitar(valor):
    return max(0.0, min(100.0, valor))

def nota_disponibilidade(disp, meta, piso=80):
    return limitar(100 * (disp - piso) / (meta - piso))

def nota_ocorrencias(leves, moderadas, graves):
    pontos = leves * 1 + moderadas * 3 + graves * 10
    return limitar(100 - 2 * pontos)

def nota_vistoria(conceito):
    return (conceito - 1) * 25

def nota_tendencia(inclinacao):
    return 100.0 if inclinacao >= 0 else limitar(100 + 10 * inclinacao)

def faixa(indice):
    if indice >= 80:
        return "normal"
    if indice >= 50:
        return "atenção"
    return "crítico"

for codigo, e in equipamentos.items():
    d = nota_disponibilidade(e["disp"], e["meta"])
    a = nota_ocorrencias(*e["ocorr"])
    i = nota_vistoria(e["conceito"])
    t = nota_tendencia(e["inclinacao"])
    e["indice"] = round(0.35 * d + 0.25 * a + 0.25 * i + 0.15 * t, 2)

ordem = sorted(equipamentos, key=lambda c: (equipamentos[c]["indice"], -equipamentos[c]["crit"]))
for codigo in ordem:
    print(f"{codigo:15} {equipamentos[codigo]['indice']:6.2f}  {faixa(equipamentos[codigo]['indice'])}")
```

</details>

Resultado:

```text
RSP-SAT-0117     40.75  crítico
RSP-PMV-0044     68.25  atenção
RSP-CFTV-0231    82.80  normal
```

---

### 3.7 Aprofundamento escolhido — Opção C: o índice de saúde

#### Ideia geral

O índice de saúde resume num número de 0 a 100 a condição de cada equipamento. Ele é a média ponderada de quatro notas, todas na mesma escala:

```math
IH = 0{,}35\,D + 0{,}25\,A + 0{,}25\,I + 0{,}15\,T
```

D vem da disponibilidade, A das ocorrências (alarmes), I da última vistoria de campo e T da tendência das últimas semanas. Os pesos são uma proposta nossa. A disponibilidade pesa mais porque é o que o usuário sente e o que a ANTT cobra. A tendência pesa menos, mas é a única nota que olha para a frente: as outras três descrevem como o equipamento está, e a tendência mostra para onde ele vai. Essa combinação de parâmetros de condição com uma referência de normalidade segue a linha da ISO 17359, que trata de programas de monitoramento de condição.

#### Como cada nota é calculada

**Disponibilidade.** Nossa primeira ideia foi usar o percentual direto, mas isso não funcionou. Uma câmera com 96% de disponibilidade tiraria 96, nota de equipamento saudável, embora esteja abaixo dos 99% que o contrato da BR-040/GO/MG exige para CFTV. Passamos então a medir a distância até a meta do contrato, com um piso de 80% abaixo do qual a nota é zero:

```math
D = 100 \times \frac{\text{disponibilidade} - 80}{\text{meta} - 80}
```

O resultado é limitado entre 0 e 100. As metas usadas foram as do PER daquele contrato: 99% para câmeras e 97% para painéis e sensores de tráfego. A disponibilidade é calculada como horas em funcionamento divididas pelas horas previstas, conceito da NBR 5462 e forma de apuração da ANTT.

**Ocorrências.** Cada alarme do mês soma pontos pela gravidade: 1 se é leve, 3 se é moderado e 10 se é grave. A nota é 100 menos o dobro dos pontos, sem passar de zero:

```math
A = 100 - 2 \times (\text{leves} + 3 \times \text{moderadas} + 10 \times \text{graves})
```

Com essa conta, um alarme grave pesa como dez leves. Avisos puramente informativos não contam, e repetições do mesmo problema em poucos minutos entram como uma única ocorrência.

**Vistoria.** O técnico dá um conceito de 1 (risco de falha) a 5 (ótimo), e a nota é (conceito − 1) × 25. Conceito 4 vale 75, conceito 2 vale 25.

**Tendência.** Aplicamos regressão linear simples sobre a nota de disponibilidade das últimas seis semanas. A inclinação da reta diz quantos pontos o equipamento perde (ou ganha) por semana. Se não está caindo, a nota é 100. Se está, cada ponto de queda semanal desconta 10:

```math
T = 100 + 10\,b \quad \text{se } b < 0, \qquad T = 100 \quad \text{se } b \geq 0
```

**Quando falta um dado.** Zerar a nota que falta seria injusto com o equipamento, já que o problema pode estar na coleta e não nele. Se faltar uma nota, recalculamos o índice com as outras três, mantendo a proporção entre os pesos, e marcamos o diagnóstico como incompleto. Se faltarem duas ou mais, o índice não é calculado e o sistema recomenda verificar a comunicação do equipamento.

#### Aplicando no trecho da serra

Os dados brutos dos três equipamentos, referentes aos últimos 30 dias:

| Código | Disponibilidade (meta) | Ocorrências leves / moderadas / graves | Vistoria | Inclinação |
|---|---|---|---|---:|
| RSP-CFTV-0231 | 98,62% (99%) | 3 / 1 / 1 | Conceito 4 | −1,5 |
| RSP-PMV-0044 | 96,15% (97%) | 8 / 4 / 0 | Conceito 3 | −5,0 |
| RSP-SAT-0117 | 88,50% (97%) | 0 / 5 / 1 | Conceito 2 | −7,0 |

E as notas resultantes:

| Código | D | A | I | T | Índice | Faixa |
|---|---:|---:|---:|---:|---:|---|
| RSP-CFTV-0231 | 98,0 | 68 | 75 | 85 | 82,80 | Normal |
| RSP-PMV-0044 | 95,0 | 60 | 50 | 50 | 68,25 | Atenção |
| RSP-SAT-0117 | 50,0 | 50 | 25 | 30 | 40,75 | Crítico |

A conta completa do painel, que é o caso mais interessante:

```math
D = 100 \times \frac{96{,}15 - 80}{97 - 80} = 95 \qquad A = 100 - 2 \times (8 + 12) = 60 \qquad I = 50 \qquad T = 100 - 50 = 50
```

```math
IH = 0{,}35 \times 95 + 0{,}25 \times 60 + 0{,}25 \times 50 + 0{,}15 \times 50 = 33{,}25 + 15 + 12{,}5 + 7{,}5 = 68{,}25
```

As faixas que usamos são: 80 ou mais é normal; de 50 a 79,99 é atenção; abaixo de 50 é crítico. Esses valores ainda precisam ser validados por tipo de equipamento.

#### O que os resultados mostram

Os três casos mostram coisas diferentes sobre o modelo.

A câmera teve um alarme grave no mês e mesmo assim ficou como normal. Olhando os dados, isso faz sentido: foi um evento isolado, a disponibilidade está quase na meta e a queda semanal é pequena. Mas, por estar em trecho de criticidade 4, ela não deve ser esquecida. Essa combinação de índice com criticidade é tratada na Frente 3.

> [!IMPORTANT]
> O painel é o exemplo que melhor justifica a manutenção preditiva. A disponibilidade está boa (nota 95) e, se olhássemos só para ela, nada seria feito. As outras notas mostram outra coisa: alarmes moderados frequentes, uma vistoria regular e uma queda de 5 pontos por semana. O índice de 68,25 coloca o painel em atenção antes de ele falhar, e um painel que falha na entrada da serra num dia de neblina é exatamente o que queremos evitar.

O sensor de tráfego está ruim em todos os fatores e cai bastante a cada semana. É o primeiro da fila.

#### Testando o modelo sem a tendência

Para entender o peso da tendência, recalculamos o painel como se ela estivesse faltando, usando a regra de dado faltante (pesos redistribuídos em 0,412 para D e 0,294 para A e I). O índice sobe de 68,25 para 71,47. O painel continua em atenção, mas mais perto da faixa normal, e com mais algumas semanas de dados razoáveis poderia passar despercebido. O teste confirma que a tendência, mesmo com peso pequeno, é o fator que antecipa o problema.

#### Conclusão da Frente 2

Montar o cenário da serra deixou claro para a equipe que o índice depende tanto da qualidade do histórico quanto da fórmula. Sem o horário de início e de fim das ocorrências, não haveria disponibilidade confiável. Sem as medições semanais, não haveria tendência. E sem guardar as notas parciais, ninguém conseguiria explicar por que o painel do km 221 ficou em atenção mesmo funcionando bem.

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

![Arquitetura do CMA](docs/arquitetura_cma.png)

*Figura 1. Arquitetura do CMA em três camadas: entrada de dados, inteligência e decisão.*

<details>
<summary>Código do diagrama (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph S1["1. Entrada de dados"]
        direction LR
        A["Equipamentos<br/>CFTV, PMV, SAT,<br/>SCA e Callbox"] --> B["Aquisição e<br/>integração"] --> C["Validação e<br/>padronização"] --> D[("Armazenamento<br/>histórico")]
    end
    subgraph S2["2. Inteligência"]
        direction LR
        E["Processamento<br/>dos indicadores"] --> F["Índice de saúde<br/>e tendência"] --> G["Risco e<br/>priorização"] --> H["Recomendação<br/>de manutenção"]
    end
    subgraph S3["3. Decisão"]
        direction LR
        I["Painel<br/>operacional"] --> J["Decisão<br/>do gestor"] --> K["Registro de inspeções<br/>e intervenções<br/>(volta para o histórico)"]
    end
    S1 --> S2
    S2 --> S3

    classDef dado fill:#e8f1fb,stroke:#2b6cb0,color:#1a202c
    classDef ia fill:#fff4e0,stroke:#c05621,color:#1a202c
    classDef gestao fill:#e9f7ef,stroke:#2f855a,color:#1a202c
    class A,B,C,D dado
    class E,F,G,H ia
    class I,J,K gestao
    style S1 fill:#f7fafc,stroke:#cbd5e0
    style S2 fill:#f7fafc,stroke:#cbd5e0
    style S3 fill:#f7fafc,stroke:#cbd5e0
```

</details>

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
- Criticidade operacional: 4.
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
AGÊNCIA DE TRANSPORTE DO ESTADO DE SÃO PAULO (ARTESP). *Especificação Técnica – Procedimentos de Fiscalização da Operacionalidade de Equipamentos*. São Paulo: ARTESP, [s.d.]. Disponível em: https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/0f3170bf-d238-4180-9166-c71410993b75/download/et-surod-gefor-fis-eqp.pdf. Acesso em: 30 nov. 2026.

AGÊNCIA DE TRANSPORTE DO ESTADO DE SÃO PAULO (ARTESP). *Especificação Técnica – Sistema de Comunicação com o Usuário*. São Paulo: ARTESP, [s.d.]. Disponível em: https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/de03f08f-a3f4-4363-bcef-7612c43a7b8b/download/et-surod-gefor-c-ope-rsc-sf.pdf. Acesso em: 30 nov. 2026.

AGÊNCIA NACIONAL DE TRANSPORTES TERRESTRES (ANTT). *Programa de Exploração da Rodovia (PER) – Volume I: Concessão BR-040/GO/MG – Rota dos Cristais*. Brasília: ANTT, [s.d.]. Seção 3.4.12 – Disponibilidade de Equipamentos e Sistemas. Disponível em: https://www.gov.br/antt/pt-br/assuntos/rodovias/novos-projetos-em-rodovias/br-040-go-mg-rota-dos-cristais/arquivos-para-download/edital-e-anexos/programa-de-exploracao-da-rodovia-volume-i. Acesso em: 30 nov. 2026.

ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS (ABNT). *NBR 5462: Confiabilidade e mantenabilidade*. Rio de Janeiro: ABNT, 1994.

CORMEN, Thomas H. et al. *Algoritmos: teoria e prática*. 3. ed. Rio de Janeiro: Elsevier, 2012.

ELMASRI, Ramez; NAVATHE, Shamkant B. *Sistemas de banco de dados*. 6. ed. São Paulo: Pearson Addison Wesley, 2011.

FEDERAL HIGHWAY ADMINISTRATION (FHWA). *Applying Transportation Asset Management to Intelligent Transportation Systems Assets: A Primer*. Report FHWA-HOP-20-047. Washington, DC: U.S. Department of Transportation, 2020. Disponível em: https://ops.fhwa.dot.gov/publications/fhwahop20047/chap3.htm. Acesso em: 30 nov. 2026.

FEDERAL HIGHWAY ADMINISTRATION (FHWA). *Guidelines for Transportation Management Systems Maintenance Concept and Plans – Appendix B: Maintenance Procedures for ITS Devices*. Washington, DC: U.S. Department of Transportation, [s.d.]. Disponível em: https://ops.fhwa.dot.gov/docs/tmsmaintcptandplans/appendix-b.htm. Acesso em: 30 nov. 2026.

FIAP; MOTIVA. *Challenge 2026.2 – Motiva: enunciado e orientações da Sprint 1*. São Paulo: FIAP, 2026. Material disponibilizado aos alunos.

INTERNATIONAL ORGANIZATION FOR STANDARDIZATION (ISO). *ISO 17359:2018: Condition monitoring and diagnostics of machines — General guidelines*. Genebra: ISO, 2018. Disponível em: https://www.iso.org/standard/71194.html. Acesso em: 30 nov. 2026.

KARDEC, Alan; NASCIF, Júlio. *Manutenção: função estratégica*. 3. ed. Rio de Janeiro: Qualitymark, 2009.

MERMAID. *Flowcharts: Mermaid documentation*. [S.l.], [s.d.]. Disponível em: https://mermaid.js.org/syntax/flowchart.html. Acesso em: 30 nov. 2026.

MONTGOMERY, Douglas C.; PECK, Elizabeth A.; VINING, G. Geoffrey. *Introduction to linear regression analysis*. 5. ed. Hoboken: Wiley, 2012.

POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL documentation*. [S.l.], [s.d.]. Disponível em: https://www.postgresql.org/docs/. Acesso em: 30 nov. 2026.

PRISMA. *Prisma ORM documentation*. [S.l.], [s.d.]. Disponível em: https://www.prisma.io/docs. Acesso em: 30 nov. 2026.

PYTHON SOFTWARE FOUNDATION. *Python tutorial: control flow tools*. Documentação do Python 3. Disponível em: https://docs.python.org/3/tutorial/controlflow.html. Acesso em: 30 nov. 2026.

PYTHON SOFTWARE FOUNDATION. *Sorting techniques*. Documentação do Python 3. Disponível em: https://docs.python.org/3/howto/sorting.html. Acesso em: 30 nov. 2026.
