# RELATÓRIO DE DESEMPENHO E QUALIDADE DO PROCESSO DE DESENVOLVIMENTO

# PROJETO: CONCURZA

---

# 1. OBJETIVO

Este relatório tem como objetivo analisar como foi o desempenho do processo de desenvolvimento do Concurza ao longo das Sprints, usando as métricas que acompanhamos para entender onde o ritmo travou, o que mudou na prática e como os ajustes ajudaram no desenvolvimento do trabalho.

# 2. IDENTIFICAÇÃO DA EQUIPE

## 2.1. INTEGRANTES

### 2.1. Integrantes

- André Pontual
- Elisa Almeida
- Emília Gama
- Ester Lais
- Vinícius Gabriel

## 2.2. INFORMAÇÕES DO PROJETO

- **Projeto:** Concurza
- **Quantidade de Sprints:** 20
- **Período de desenvolvimento:** agosto a novembro

# 3. MÉTRICAS UTILIZADAS

## 3.1. VELOCITY (VELOCIDADE)

A velocity mostra quantas User Stories tiveram as atividades combinadas para a Sprint concluídas na organização e validação do backlog.

Nessa Sprint, o grupo pegou 5 User Stories para trabalhar:

- US01 - Tela de login
- US02 - Autenticação por E-mail e senha
- US05 - Buscar Vagas automaticamente
- US07 - Interesses
- US09 - Cadastro do perfil profissional

## 3.2. BURNDOWN CHART

O burndown mostra como foi caindo o que faltava fazer durante a Sprint conforme íamos entregando as User Stories.

A Sprint começou com **5 User Stories pendentes**. Conforme fomos fechando cada história, o número do que sobrava foi caindo até chegar a zero:

| Andamento da Sprint | User Stories restantes |
|---|---:|
| Começo da Sprint | 5 |
| US01 pronta | 4 |
| US02 pronta | 3 |
| US05 pronta | 2 |
| US07 pronta | 1 |
| US09 pronta | 0 |

No fim, ficou assim:

**5 → 4 → 3 → 2 → 1 → 0**

Isso mostra que as cinco histórias escolhidas para essa Sprint andaram e foram concluídas dentro do prazo, acompanhando o avanço real do que estava previsto.

---,
## 3.3. ATIVIDADES PLANEJADAS E CONCLUÍDAS

### in progress
US15 - Aba de Notícias

US12 - Página "For You"
### done
US04 - Login Social (Google / Apple)

Bots de vagas

US06 - Alerta de vagas

US08 - Favoritos

## 3.4. IMPEDIMENTOS IDENTIFICADOS

W.I.P

## 3.5. ORGANIZAÇÃO E GERENCIAMENTO DO BACKLOG

O gerenciamento do backlog do projeto Concurza foi realizado por meio do GitHub, utilizando Issues para organizar e documentar as User Stories.

O projeto possui 15 histórias de usuário, todas acompanhadas de critérios de aceitação e definição de prioridade.

Para estabelecer a ordem de importância das funcionalidades, foi utilizada a técnica MoSCoW, dividindo os requisitos em quatro categorias:

- Must Have: funcionalidades essenciais para o funcionamento do produto.
- Should Have: funcionalidades importantes, mas que não impedem o funcionamento inicial do sistema.
- Could Have: funcionalidades desejáveis, que podem ser implementadas posteriormente.
- Won't Have: funcionalidades que não serão contempladas no escopo atual.

Também foram identificadas dependências entre as histórias, permitindo compreender quais funcionalidades necessitam de outras para funcionar adequadamente.

A organização do backlog contribuiu para estabelecer prioridades, visualizar a estrutura do produto e orientar o planejamento das atividades.

# 4. DADOS COLETADOS NAS SPRINTS

A coleta de dados do projeto Concurza apresentou limitações devido à ausência de registros completos e padronizados durante todas as Sprints. Dessa forma, foram mantidas apenas as informações disponíveis, enquanto os dados não registrados foram identificados como tal.

| Métrica | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 |
|---|---:|---:|---:|---:|
| Pontos planejados | 4 | Não registrado | Não registrado | Não registrado |
| Pontos concluídos | 4 | Não registrado | Não registrado | Não registrado |
| Tarefas planejadas | Não registrado | Não registrado | Não registrado | Não registrado |
| Tarefas concluídas | 4 | Não registrado | Não registrado | Não registrado |
| Tarefas pendentes | 0 | Não registrado | Não registrado | Não registrado |
| Impedimentos | 1 | Não registrado | Não registrado | Não registrado |

Os dados disponíveis indicam que, na primeira Sprint, foram registrados quatro pontos planejados e quatro pontos concluídos. Entretanto, não existem informações suficientes para confirmar a evolução das métricas nas Sprints seguintes.

Também não houve um acompanhamento sistemático das tarefas ao longo de todo o período. Por esse motivo, a tabela apresenta as informações efetivamente disponíveis, sem estimar ou atribuir valores às atividades que não tiveram seus dados registrados.

## 5. ANÁLISE DA VELOCITY

### 5.1. RESULTADOS DAS SPRINTS

A análise da Velocity apresentou limitações devido à ausência de registros consistentes dos pontos concluídos em cada Sprint.

Os dados disponíveis no documento original indicam quatro pontos planejados e quatro pontos registrados como concluídos na primeira Sprint. Entretanto, esses valores precisam ser interpretados considerando que o projeto permaneceu concentrado nas atividades de planejamento e organização do backlog, sem implementação técnica das funcionalidades.

### 5.2. ANÁLISE DOS RESULTADOS

Não foi possível estabelecer uma comparação confiável da produtividade entre todas as Sprints, pois não houve acompanhamento contínuo dos pontos de história efetivamente concluídos.

A principal limitação identificada foi a ausência de um método padronizado para registrar a evolução das atividades. Isso dificultou a utilização da Velocity como indicador de desempenho e evidenciou a necessidade de melhorar o acompanhamento das próximas etapas do projeto.
## 6. ANÁLISE DOS GRÁFICOS DE BURNDOWN

Os gráficos de Burndown foram utilizados como referência para representar a evolução das atividades relacionadas à organização do backlog.

Entretanto, devido à ausência de registros diários das tarefas, não foi possível realizar uma comparação precisa entre o ritmo real de execução e o ritmo ideal de conclusão.

A análise dos gráficos deve, portanto, considerar as limitações dos registros disponíveis, sem atribuir ao desenvolvimento técnico resultados que não foram alcançados.
# 7. GARGALOS IDENTIFICADOS DURANTE O DESENVOLVIMENTO

## 7.1. DIFICULDADES NAS ESTIMATIVAS

A ausência de um acompanhamento sistemático das atividades dificultou a comparação entre o esforço inicialmente previsto e o trabalho efetivamente realizado. A falta de registros detalhados também limitou a precisão das estimativas de produtividade.

## 7.2. DEPENDÊNCIA ENTRE FUNCIONALIDADES

Durante a organização do backlog, foram identificadas dependências entre diferentes User Stories. Um exemplo é a recuperação de senha (US03), que depende da estrutura de login (US01) e autenticação (US02).

Também existem dependências entre funcionalidades de busca, interesses, alertas e favoritos.

Essas relações exigem uma sequência adequada de planejamento, pois alterações ou atrasos em funcionalidades essenciais podem afetar outras partes do produto.

## 7.3. DIFICULDADES TÉCNICAS

O projeto apresenta complexidade técnica moderada, principalmente devido à integração entre funcionalidades, organização das informações e desenvolvimento da interface UI/UX.

Entretanto, como não houve implementação técnica das funcionalidades, não foi possível avaliar problemas de programação ou desempenho durante a execução.

## 7.4. COMUNICAÇÃO E ORGANIZAÇÃO

A falta de acompanhamento sistemático das tarefas e de registros frequentes sobre seu andamento dificultou a visualização do progresso coletivo.

Além disso, a ausência de um controle estruturado das atividades limitou a identificação antecipada de atrasos e a distribuição de responsabilidades.

# 8. MELHORIAS PROPOSTAS AO PROCESSO

Durante a análise do projeto Concurza, foram identificadas algumas oportunidades de melhoria relacionadas à organização, comunicação e acompanhamento das atividades.

| Problema identificado | Melhoria proposta | Resultado esperado |
|---|---|---|
| Ausência de registros frequentes das atividades | Atualizar regularmente as GitHub Issues | Maior visibilidade do andamento das tarefas |
| Falta de estimativas padronizadas | Definir critérios de estimativa para as User Stories | Melhor previsão do esforço necessário |
| Acompanhamento limitado das atividades | Realizar reuniões periódicas de acompanhamento | Identificação antecipada de dificuldades |
| Falta de histórico detalhado das tarefas | Registrar atividades planejadas e concluídas por Sprint | Maior confiabilidade na análise de desempenho |

As melhorias apresentadas têm como objetivo aprimorar a organização e o gerenciamento do projeto em futuras etapas.

É importante destacar que essas ações representam propostas de melhoria, não mudanças efetivamente aplicadas e mensuradas durante o desenvolvimento do Concurza.

# 9. ANÁLISE DO IMPACTO DAS MELHORIAS

## 9.1. COMPARAÇÃO DOS RESULTADOS

Como as melhorias identificadas não foram acompanhadas por uma nova etapa de desenvolvimento com coleta de métricas, não foi possível mensurar quantitativamente seus impactos.

## 9.2. ANÁLISE

A análise permitiu identificar oportunidades de melhoria na organização e no acompanhamento do projeto.

A adoção de registros frequentes no GitHub, estimativas padronizadas e reuniões periódicas poderia proporcionar maior controle sobre as atividades, facilitando a identificação de atrasos e a avaliação do desempenho da equipe.

As melhorias representam recomendações para futuras etapas do projeto, não resultados quantitativos já comprovados.
# 10. RELATÓRIO DE QUALIDADE DO PROCESSO

## 10.1. CRITÉRIOS AVALIADOS

| Critério | Aspecto avaliado | Avaliação |
|---|---|---|
| Planejamento | Organização das atividades e User Stories | Adequado |
| Produtividade | Conclusão de atividades planejadas | Dados insuficientes |
| Acompanhamento | Registro da evolução das tarefas | Insuficiente |
| Comunicação | Alinhamento entre integrantes | Necessita melhoria |
| Qualidade | Critérios de aceitação e priorização | Adequado |

## 10.2. AVALIAÇÃO GERAL

O processo de planejamento do Concurza apresentou resultados positivos na definição do produto, identificação dos usuários, levantamento de requisitos e organização das User Stories.

A utilização do GitHub e da técnica MoSCoW contribuiu para estruturar o backlog e estabelecer prioridades. Além disso, a identificação das dependências entre funcionalidades permitiu compreender melhor a organização necessária para uma futura implementação.

Por outro lado, a ausência de acompanhamento sistemático das tarefas e de registros consistentes das métricas prejudicou a avaliação quantitativa do desempenho da equipe.

Conclui-se que o projeto apresentou uma boa estruturação inicial, mas necessita aprimorar seus mecanismos de acompanhamento, comunicação e controle para futuras etapas de desenvolvimento.
# 11. CONCLUSÃO

O desenvolvimento do projeto Concurza permitiu estruturar uma proposta de plataforma voltada à centralização de informações sobre concursos públicos, considerando as necessidades de diferentes perfis de usuários.

Durante o processo, foram definidos o escopo do produto, as personas, os stakeholders, as User Stories, os critérios de aceitação e as prioridades por meio da técnica MoSCoW.

A utilização do GitHub contribuiu para a organização e documentação do backlog, permitindo visualizar as funcionalidades previstas e suas dependências.

Entretanto, foram identificadas limitações no acompanhamento das atividades, principalmente pela ausência de registros sistemáticos de métricas e da evolução das tarefas durante as Sprints.

A análise demonstra que, embora o planejamento inicial tenha sido estruturado, existem oportunidades de melhoria no controle do processo e na comunicação da equipe.

Dessa forma, o projeto deixa como aprendizado a importância de combinar um bom planejamento com mecanismos contínuos de acompanhamento e avaliação de qualidade.

# 12. CHECKLIST DE VALIDAÇÃO

- [ ] Métricas coletadas ao longo das Sprints.
- [ ] Dados registrados.
- [ ] Velocity apresentada.
- [ ] Gráficos de burndown apresentados.
- [ ] Resultados analisados.
- [ ] Gargalos identificados.
- [ ] Causas dos gargalos discutidas.
- [ ] Melhorias aplicadas registradas.
- [ ] Impacto das melhorias analisado.
- [ ] Relatório de qualidade elaborado.
- [ ] Conclusões fundamentadas nos dados.
- [ ] Material revisado.

---

**PROJETO:** CONCURZA

**DOCUMENTO:** RELATÓRIO DE DESEMPENHO E QUALIDADE DO PROCESSO DE DESENVOLVIMENTO

**VERSÃO:** 1.0
