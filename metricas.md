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

O burndown mostra como foi caindo o que faltava fazer durante a Sprint conforme cada item combinado avançava na organização do backlog, e não a entrega de código ou incremento pronto do produto.

A Sprint começou com **5 User Stories pendentes**. Conforme cada história foi concluída nessa etapa de estruturação, o que sobrava caiu até chegar a zero:

| Andamento da Sprint | User Stories restantes |
|---|---:|
| Começo da Sprint | 5 |
| US01 pronta | 4 |
| US02 pronta | 3 |
| US05 pronta | 2 |
| US07 pronta | 1 |
| US09 pronta | 0 |

No fim, ficou assim:

5 -> 4 -> 3 -> 2 -> 1 -> 0

Isso mostra que as cinco histórias escolhidas para essa Sprint avançaram dentro do prazo nessa etapa de planejamento e organização do backlog, sem representar implementação concluída do sistema.

---,
## 3.3. ATIVIDADES PLANEJADAS E CONCLUÍDAS

### Em andamento
- US15 - Aba de Notícias
- US12 - Página "For You"

### Concluídas
- US04 - Login Social (Google / Apple)
- Bots de vagas
- US06 - Alerta de vagas
- US08 - Favoritos

## 3.4. IMPEDIMENTOS IDENTIFICADOS

Em andamento (W.I.P) — sem impedimentos extras registrados até o momento.

## 3.5. ORGANIZAÇÃO E GERENCIAMENTO DO BACKLOG

Organizamos o backlog do Concurza pelo GitHub usando Issues para registrar e acompanhar as User Stories.

Ao todo, o projeto conta com 15 histórias de usuário, todas com critérios de aceitação e prioridade definida. Para organizar o que vinha primeiro, usamos a classificação MoSCoW:

- **Must Have:** o que é essencial para o produto funcionar.
- **Should Have:** importante para ajudar bastante, mas não trava o início.
- **Could Have:** coisas extras ou desejáveis para depois.
- **Won't Have:** o que ficou fora do escopo atual.

Também mapeamos o que faltava entre as histórias para entender o que precisava sair antes de outra função rodar bem. Isso ajudou a deixar as prioridades mais claras e a guiar o planejamento do grupo.

# 4. DADOS COLETADOS NAS SPRINTS

Aqui entra o que a gente conseguiu juntar dos números de cada Sprint. A ideia da tabela é mostrar o que foi planejado e entregue (pontos e tarefas) e se houve algum bloqueio no meio do caminho (impedimentos).

| Métrica | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 |
|---|---:|---:|---:|---:|
| Pontos planejados | 4 | Não registrado | Não registrado | Não registrado |
| Pontos concluídos | 4 | Não registrado | Não registrado | Não registrado |
| Tarefas planejadas | Não registrado | Não registrado | Não registrado | Não registrado |
| Tarefas concluídas | 4 | Não registrado | Não registrado | Não registrado |
| Tarefas pendentes | 0 | Não registrado | Não registrado | Não registrado |
| Impedimentos | 1 | Não registrado | Não registrado | Não registrado |

Na Sprint 1 entrou registro de 4 pontos planejados, 4 concluídos, 4 tarefas concluídas, 0 pendentes e 1 impedimento. Nas Sprints 2, 3 e 4 não entrou dado anotado nessa tabela, então ficou marcado como "Não registrado".

## 5. ANÁLISE DA VELOCITY

### 5.1. RESULTADOS DAS SPRINTS

Na Sprint 1 tivemos 4 pontos planejados e 4 concluídos. Nessa fase a gente estava focando em organizar o backlog do projeto, em vez de já sair programando as funcionalidades.

Os números das Sprints seguintes não entraram fechados da mesma forma, então o que aparece aqui parte do que tivemos no começo.

### 5.2. ANÁLISE DOS RESULTADOS

Como não tivemos todos os pontos concluídos anotados em cada Sprint, não dá para fazer uma comparação fechada da velocidade entre elas.

A gente percebeu que faltou manter um jeito mais contínuo de anotar o andamento das atividades ao longo do tempo, o que ajuda a ver onde dá para deixar o acompanhamento mais organizado nas próximas etapas.

# 6. ANÁLISE DOS GRÁFICOS DE BURNDOWN

Os gráficos de Burndown serviram como referência para acompanhar o andamento das atividades de organização do backlog, e não a evolução da implementação do produto.

Sem registro diário das tarefas, não dá para comparar o ritmo real de execução com o ritmo ideal dia a dia.

Por isso, a leitura dos gráficos fica focada no que apareceu de registro mesmo, sem tratar organização de backlog como entrega de código ou funcionalidade pronta.

# 7. GARGALOS IDENTIFICADOS DURANTE O DESENVOLVIMENTO

## 7.1. DIFICULDADES NAS ESTIMATIVAS

Sem manter um acompanhamento contínuo das atividades ao longo das Sprints, ficou difícil comparar o esforço pensado no início com o que foi feito de fato. Na Sprint 1, os registros giraram em torno da organização do backlog e das 15 User Stories com priorização MoSCoW, mas sem registro constante nas etapas seguintes faltou base para estimar o ritmo real.

Sem um histórico completo e regular do que entrou em cada ciclo, qualquer conta de esforço ou produtividade fica bem mais limitada ao começo do trabalho, sem dar segurança para prever o resto com precisão.

## 7.2. DEPENDÊNCIA ENTRE FUNCIONALIDADES

Na hora de organizar o backlog, ficou claro que várias User Stories dependem umas das outras, então a ordem de fazer as coisas pesa bastante. A recuperação de senha (US03), por exemplo, depende direto da estrutura de login (US01) e de autenticação (US02) — não faz sentido tocar isso isolado sem essa base pronta.

Também apareceu ligação entre busca, interesses, alertas e favoritos, já que essas partes se conectam no jeito como o usuário encontra, acompanha e salva coisa no sistema.

Na prática, se uma funcionalidade base muda, leva ajuste ou atrasa, isso acaba puxando ou travando outras partes do sistema, o que exige cuidar bem da sequência do planejamento.

## 7.3. DIFICULDADES TÉCNICAS

O Concurza tem uma complexidade técnica moderada, principalmente na integração entre funcionalidades, na organização das informações e na parte de UI/UX. Mesmo antes de sair programando tudo, já dá para notar que juntar essas partes pede atenção para manter telas, regras e dados alinhados.

Como ainda não houve avanço para a implementação técnica das funcionalidades, não deu para testar nem ver na prática gargalos de código, falhas de integração real ou desempenho no uso. Então, boa parte dessa questão técnica ainda fica no campo do planejamento e da estruturação.

## 7.4. COMUNICAÇÃO E ORGANIZAÇÃO

Com poucos registros frequentes sobre o andamento das tarefas e sem um acompanhamento mais contínuo, ficou mais difícil ter uma visão clara de como o andamento estava acontecendo. Quando não se anota o progresso com regularidade, fica mais fácil perder o fio do que avançou e do que ficou parado.

Além disso, a falta de um controle mais organizado das atividades limitou pegar atrasos mais cedo e deixou a divisão de responsabilidades menos clara ao longo do processo.

# 8. MELHORIAS PROPOSTAS AO PROCESSO

Olhando para o que aconteceu no Concurza, dá para ajustar algumas coisas na organização, na comunicação e no jeito de acompanhar as tarefas.

| O que apareceu | O que dá para fazer | O que isso ajuda |
|---|---|---|
| Atualização irregular das tarefas | Manter as GitHub Issues atualizadas com frequência | Deixar claro o que está andando |
| Estimativas sem critério fixo | Combinar um jeito padrão de estimar as User Stories | Ter uma ideia mais realista do esforço |
| Acompanhamento meio solto | Fazer reuniões rápidas e periódicas de alinhamento | Pegar enroscos antes de virarem bola de neve |
| Falta de histórico por Sprint | Anotar o que entrou e o que saiu em cada Sprint | Ter base para olhar a evolução depois |

Essas ideias são caminhos para tocar as próximas etapas de forma mais organizada.

Por enquanto, ficam como sugestões para o processo, e não como mudanças já aplicadas ou medidas no que foi feito até aqui no Concurza.

# 9. ANÁLISE DO IMPACTO DAS MELHORIAS

## 9.1. COMPARAÇÃO DOS RESULTADOS

Não existe comparação de números antes e depois porque o projeto não passou por uma nova etapa de desenvolvimento medindo resultados após essas sugestões. Sem dados novos coletados na prática, não dá para mostrar ganho quantitativo.

## 9.2. ANÁLISE

O que ficou claro nessa etapa foi onde o processo pode ganhar mais organização e visibilidade, como atualizar o GitHub com frequência, padronizar estimativas e alinhar melhor o andamento.

Essas anotações servem como direcionamento para o que vier pela frente, e não como resultado comprovado por métricas no estágio atual.

# 10. RELATÓRIO DE QUALIDADE DO PROCESSO

## 10.1. CRITÉRIOS AVALIADOS

| Critério | O que foi olhado | Situação |
|---|---|---|
| Planejamento | Organização das tarefas e User Stories | Adequado |
| Produtividade | Entrega do que entrou no plano | Dados insuficientes |
| Acompanhamento | Registro de como as tarefas avançaram | Insuficiente |
| Comunicação | Alinhamento entre quem participou | Precisa melhorar |
| Qualidade | Critérios de aceitação e prioridades | Adequado |

## 10.2. AVALIAÇÃO GERAL

A parte de planejamento do Concurza funcionou bem para definir o produto, entender quem usa, levantar requisitos e organizar as User Stories.

Usar o GitHub e a priorização MoSCoW ajudou a montar o backlog e deixar as prioridades mais claras. Mapear as dependências entre as funções também ajudou a enxergar a ordem certa caso o código avance depois.

Por outro lado, sem acompanhamento contínuo das tarefas e sem registro regular de métricas, não dá para medir números de desempenho com firmeza.

No geral, ficou uma base boa de planejamento, mas ainda falta ajustar o acompanhamento, a comunicação e o controle das tarefas para as próximas etapas.

# 11. CONCLUSÃO

Com o Concurza, deu para organizar a proposta de uma plataforma para reunir informações de concursos públicos, olhando para diferentes tipos de usuário.

Nesse processo, foram montados o escopo, as personas, os stakeholders, as User Stories, os critérios de aceitação e as prioridades com MoSCoW.

O GitHub ajudou a deixar o backlog organizado e documentado, facilitando ver o que foi previsto e como as funções se conectam.

Mesmo assim, apareceram limites no acompanhamento das atividades, principalmente pela falta de registro contínuo de métricas e do andamento das tarefas nas Sprints.

O que fica é que a estrutura inicial saiu bem montada, mas ainda pede mais rotina para acompanhar o progresso e alinhar o trabalho.

Para seguir adiante, o principal aprendizado é juntar um planejamento bem feito com um jeito constante de acompanhar o andamento e revisar o que está sendo entregue.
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
