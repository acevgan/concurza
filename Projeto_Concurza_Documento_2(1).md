# PROJETO CONCURZA

**Integrantes:** André Pontual, Ester Laís, Elisa Almeida, Emília Gama e Vinícius Gabriel

# DOCUMENTO 2 - FAST SCRUM

## 1. Justificativa Técnica e Validação do Backlog

### 1.1 Viabilidade Técnica

A viabilidade técnica do projeto é considerada boa, uma vez que as principais informações necessárias para o funcionamento da plataforma são provenientes de fontes públicas, como bancas organizadoras, diários oficiais e demais fontes relacionadas a concursos públicos.

A implementação do sistema apresenta um nível de complexidade médio, principalmente devido à necessidade de organização, filtragem e atualização das informações coletadas. A elaboração de uma interface de usuário (UI/UX) detalhada também pode apresentar uma complexidade adicional, principalmente para garantir uma navegação simples e adequada ao público-alvo.

Apesar desses desafios, as funcionalidades propostas são tecnicamente viáveis dentro do escopo definido para o projeto.

---

## 2. Dependências entre as User Stories

As dependências foram analisadas considerando a relação funcional entre as histórias e a ordem necessária para que determinadas funcionalidades possam ser utilizadas.

### US01 - Tela de Login
Não depende de nenhuma outra User Story.

**Prioridade:** Must Have.

### US02 - Autenticação por E-mail e Senha
Depende da US01, pois a autenticação por e-mail e senha utiliza os campos disponibilizados na tela de login.

**Prioridade:** Must Have.

### US03 - Recuperação de Senha
Depende das US01 e US02, pois a funcionalidade de recuperação deve estar disponível na tela de login e utilizar os dados da conta cadastrada.

**Prioridade:** Should Have.

### US04 - Login Social
Depende da US01, pois a opção de login social será disponibilizada na tela de acesso.

A autenticação é realizada pelo próprio provedor externo, como Google ou Apple, não sendo necessário que a senha do usuário seja armazenada ou fornecida diretamente à plataforma.

**Prioridade:** Could Have.

### US05 - Buscar Vagas Automaticamente
Está relacionada à US07, pois a definição dos interesses do usuário permite que os resultados encontrados sejam posteriormente personalizados de acordo com sua área de interesse.

**Prioridade:** Must Have.

### US06 - Alerta de Vagas
Depende da US05, pois os alertas utilizam as vagas encontradas pelo sistema de busca.

**Prioridade:** Should Have.

### US07 - Interesses
Pode ser relacionada ao cadastro inicial e ao perfil profissional do usuário, permitindo que sejam selecionadas áreas de maior interesse e posteriormente alteradas.

**Prioridade:** Must Have.

### US08 - Favoritos
Está relacionada às funcionalidades de busca e personalização, permitindo que o usuário destaque vagas de seu interesse para facilitar seu acompanhamento.

**Prioridade:** Should Have.

### US09 - Cadastro do Perfil Profissional
Não depende de outra User Story específica, podendo funcionar como uma etapa complementar do cadastro do usuário.

**Prioridade:** Must Have.

### US10 - Concursos Abertos
Depende da funcionalidade de busca de concursos da US05, pois utiliza os dados encontrados para apresentar especificamente aqueles que estão com inscrições abertas.

**Prioridade:** Must Have.

### US11 - Concursos Inativos
Depende da funcionalidade de busca da US05, utilizando os dados disponíveis para apresentar concursos encerrados, previstos ou que ainda poderão abrir inscrições.

**Prioridade:** Must Have.

### US12 - Página "For You"
Está relacionada às US07 e US09, pois utiliza os interesses e o perfil profissional do usuário para priorizar conteúdos relevantes.

**Prioridade:** Could Have.

### US13 - Enquetes e Discussões
Está relacionada às US07, US09 e US12, utilizando os interesses, perfil profissional e conteúdos apresentados na plataforma para direcionar as discussões da comunidade.

**Prioridade:** Could Have.

### US14 - Ranking de Estudos
Está relacionada à US13, podendo utilizar a participação e atividade dos usuários na plataforma como base para o sistema de ranking.

**Prioridade:** Could Have.

### US15 - Aba de Notícias
Está relacionada às US10, US11, US12 e US13, utilizando informações sobre concursos e conteúdos relevantes para apresentar notícias de interesse dos usuários.

**Prioridade:** Could Have.

---

# 3. Produto e Problema

## 3.1 Problema

Atualmente, o universo dos concursos públicos no Brasil sofre com a pulverização extrema de informações. Editais, notícias e previsões ficam espalhados entre sites de bancas organizadoras, diários oficiais e blogs de curadoria.

Para jovens concurseiros, principalmente estudantes e recém-formados, essa falta de centralização gera três grandes problemas:

1. **Perda de prazos e editais previstos:** dificuldade para acompanhar inscrições e concursos que ainda estão inativos ou possuem previsão de abertura.
2. **Dificuldade de direcionamento nos estudos:** dificuldade para filtrar oportunidades de acordo com perfil, faixa salarial, área de atuação e disciplinas cobradas.
3. **Isolamento e falta de orientação prática:** ausência de um ambiente especializado onde os usuários possam encontrar experiências, métodos de estudo e dicas de pessoas já aprovadas.

## 3.2 Produto

O Concurza é uma plataforma mobile e web destinada à centralização de informações sobre concursos públicos.

A plataforma permite o mapeamento de concursos por estado, incluindo oportunidades ativas e inativas, além de possibilitar que o usuário favorite editais e receba alertas relacionados a oportunidades de interesse.

O sistema também oferece filtros de pesquisa, considerando características como faixa salarial, área de atuação e disciplinas frequentemente cobradas.

Além disso, o produto conta com um ambiente social voltado ao universo dos concursos públicos, permitindo que servidores aprovados compartilhem rotinas, métodos de estudo e dicas práticas com outros usuários.

---

# 4. Stakeholders

## 4.1 Stakeholders Internos

**Equipe de Desenvolvimento e Produto:** responsável pelo planejamento, design, arquitetura, desenvolvimento e manutenção da plataforma.

**Product Owner / Gestão do Projeto:** responsável pela visão do produto, priorização do backlog e alinhamento das entregas.

**Corpo Docente / Orientadores:** responsáveis pela avaliação do projeto acadêmico e orientação das atividades.

## 4.2 Stakeholders Externos

**Concurseiros:** usuários finais que utilizam a plataforma para encontrar concursos, acompanhar oportunidades e obter informações para seus estudos.

**Mentores / Aprovados:** usuários que compartilham experiências, métodos de estudo e informações relacionadas à preparação para concursos.

**Bancas Organizadoras e Diários Oficiais:** fontes primárias de informações sobre concursos, editais e processos seletivos.

---

# 5. Personas

## Persona 1 - Lucas, o Concurseiro Universitário

**Perfil:** 21 anos, estudante do 6º período de faculdade, buscando seu primeiro cargo público para alcançar independência financeira.

**Comportamento:** utiliza a internet principalmente pelo celular e prefere conteúdos rápidos e visuais. Sente dificuldade para definir por onde começar seus estudos.

**Principais dores:**
- Não sabe quais matérias costumam aparecer em concursos de sua área.
- Perde prazos de inscrição por descobrir os concursos quando as inscrições já terminaram.

**Necessidades no produto:**
- Filtros por área de atuação e faixa salarial.
- Favoritar concursos e receber lembretes.
- Acesso a conteúdos e dicas de pessoas aprovadas.

## Persona 2 - Mariana, a Concurseira Focada

**Perfil:** 26 anos, assistente administrativa, busca migrar para a área fiscal ou administrativa pública, procurando oportunidades com salário superior a R$ 6.000.

**Comportamento:** possui uma rotina corrida e pouco tempo livre. Precisa aproveitar ao máximo o período de preparação antes da publicação dos editais.

**Principais dores:**
- Perde tempo procurando editais antigos em diferentes sites.
- Tem dificuldade para acompanhar concursos inativos ou com previsão de edital.

**Necessidades no produto:**
- Mapeamento de concursos inativos por estado.
- Informações sobre assuntos e matérias cobrados.
- Notificações sobre movimentações em concursos acompanhados.

## Persona 3 - Gabriel, o Servidor Aprovado

**Perfil:** 28 anos, recém-empossado como Analista Técnico e interessado em ajudar outras pessoas durante a preparação.

**Comportamento:** ativo nas redes sociais e interessado em produzir conteúdos sobre cronogramas, estudos e rotina no serviço público.

**Principais dores:**
- Suas dicas acabam se perdendo em meio ao conteúdo de entretenimento das redes sociais.
- Não possui um ambiente especializado para concentrar seu conteúdo.

**Necessidades no produto:**
- Feed dedicado ao universo dos concursos.
- Perfil estruturado para compartilhar experiências.
- Possibilidade de construir autoridade como mentor.

---

# 6. Backlog de User Stories

O backlog inicial é composto por **15 User Stories**, distribuídas entre as funcionalidades de autenticação, busca de concursos, personalização e funcionalidades complementares.

Todas as histórias possuem critérios de aceitação definidos e foram priorizadas utilizando o método **MoSCoW**.

A classificação utilizada foi:

- **Must Have:** essencial para o funcionamento e valor principal do produto.
- **Should Have:** importante, mas não essencial para o funcionamento inicial.
- **Could Have:** funcionalidade desejável, porém de menor prioridade.

As User Stories estão registradas e organizadas no GitHub Projects.

---

# 7. Priorização MoSCoW

| User Story | Funcionalidade | Prioridade |
|---|---|---|
| US01 | Tela de Login | Must Have |
| US02 | Autenticação por E-mail e Senha | Must Have |
| US03 | Recuperação de Senha | Should Have |
| US04 | Login Social | Could Have |
| US05 | Buscar Vagas Automaticamente | Must Have |
| US06 | Alerta de Vagas | Should Have |
| US07 | Interesses | Must Have |
| US08 | Favoritos | Should Have |
| US09 | Cadastro do Perfil Profissional | Must Have |
| US10 | Concursos Abertos | Must Have |
| US11 | Concursos Inativos | Must Have |
| US12 | Página For You | Could Have |
| US13 | Enquetes e Discussões | Could Have |
| US14 | Ranking de Estudos | Could Have |
| US15 | Aba Notícias | Could Have |

## Justificativa da Priorização

As funcionalidades classificadas como **Must Have** representam o núcleo de valor do Concurza. Sem autenticação, cadastro de interesses, perfil profissional e mecanismos de busca e visualização dos concursos, a plataforma não conseguiria cumprir seu principal objetivo de centralizar e facilitar o acesso às oportunidades.

As funcionalidades classificadas como **Should Have** aumentam a utilidade da plataforma, principalmente por meio de alertas, recuperação de acesso e favoritos, mas podem ser desenvolvidas após as funcionalidades essenciais.

As funcionalidades classificadas como **Could Have** complementam a experiência do usuário, principalmente nas áreas social, de conteúdo e gamificação. Apesar de agregarem valor, não são necessárias para que a proposta principal do produto seja cumprida.

---

# 8. Critérios de Aceitação e Definition of Done

Todas as 15 User Stories possuem critérios de aceitação definidos no backlog.

Para uma User Story ser considerada concluída dentro da Sprint, deve:

- Possuir descrição clara.
- Possuir critérios de aceitação definidos.
- Possuir prioridade MoSCoW definida.
- Ter suas dependências identificadas.
- Estar registrada no GitHub Projects.
- Ter sido analisada e validada dentro do processo da equipe.
- Atender aos critérios de aceitação estabelecidos.
- Estar com seu status atualizado no GitHub Projects.
- Estar preparada para apresentação na Sprint Review.

---

# 9. Sprint Planning

A Sprint Planning teve como objetivo selecionar as User Stories prioritárias para a Sprint e organizar o trabalho a ser acompanhado durante o período.

Foram selecionadas as seguintes histórias:

- **US01 - Tela de Login**
- **US02 - Autenticação por E-mail e Senha**
- **US05 - Buscar Vagas Automaticamente**
- **US07 - Interesses**
- **US09 - Cadastro do Perfil Profissional**

A seleção priorizou funcionalidades fundamentais para estruturar o acesso, o perfil do usuário e a busca personalizada de oportunidades.

---

# 10. Sprint Backlog

O Sprint Backlog foi composto pelas cinco User Stories selecionadas durante o Sprint Planning.

| User Story | Prioridade | Objetivo |
|---|---|---|
| US01 | Must Have | Estruturar o acesso à plataforma |
| US02 | Must Have | Permitir autenticação por e-mail e senha |
| US05 | Must Have | Permitir a busca automática de oportunidades |
| US07 | Must Have | Registrar interesses do usuário |
| US09 | Must Have | Permitir o cadastro do perfil profissional |

O Sprint Backlog foi organizado e acompanhado através do GitHub Projects.

---

# 11. Execução da Sprint

Durante a execução da Sprint, as User Stories selecionadas foram organizadas e acompanhadas no GitHub Projects.

As atividades envolveram principalmente análise, detalhamento, organização, definição de critérios, prioridades e dependências das histórias.

Durante o processo, também foi necessário revisar algumas User Stories que apresentavam necessidade de maior detalhamento, especialmente as histórias finais do backlog.

## Distribuição das atividades

A divisão originalmente estabelecida para o trabalho foi:

| Integrante | Responsabilidade |
|---|---|
| Ester Laís | Base do Produto, Personas e Stakeholders |
| Emília Gama | User Stories 01 a 08 e seus critérios de aceitação |
| Elisa Almeida | User Stories 09 a 15 e seus critérios de aceitação |
| Vinícius Gabriel | Priorização MoSCoW e Justificativa Técnica Parte 1 |
| André Pontual | Justificativa Técnica Parte 2, Checklist, Consolidação e Envio |

Durante a organização da Sprint, as atividades do backlog também foram acompanhadas e atualizadas conforme a necessidade de revisão e detalhamento das histórias.

---

# 12. Sprint Review

## Objetivo

A Sprint Review teve como objetivo analisar o resultado das atividades realizadas durante a Sprint, verificar o estado das User Stories selecionadas e avaliar se o Sprint Backlog foi organizado de acordo com o objetivo estabelecido.

## Resultados

Durante a Sprint, foram analisadas as User Stories selecionadas, suas prioridades, dependências e critérios de aceitação.

O GitHub Projects foi utilizado para acompanhar a organização e o progresso das atividades.

Também foram identificadas necessidades de melhoria no detalhamento de algumas histórias, resultando em sua revisão e reformulação.

## Resultado da Review

A Sprint permitiu verificar a organização do backlog e identificar pontos que precisavam de ajustes antes da continuidade do projeto.

As alterações realizadas contribuíram para tornar as User Stories mais claras, verificáveis e alinhadas ao objetivo do produto.

---

# 13. Retrospectiva da Sprint

## O que funcionou bem?

- As User Stories foram analisadas e organizadas antes do início da Sprint.
- As prioridades MoSCoW foram definidas.
- O backlog foi organizado no GitHub Projects.
- As dependências entre as User Stories foram identificadas.

## O que poderia melhorar?

- Algumas User Stories precisaram ser refeitas por falta de detalhamento.
- A comunicação entre os integrantes poderia ser mais eficiente.
- Algumas atividades demoraram para ser definidas devido à falta de participação de todos os integrantes.

## O que será feito na próxima Sprint?

- Melhorar a comunicação entre os integrantes.
- Revisar as User Stories antes do início da Sprint.
- Manter o GitHub Projects atualizado.
- Definir as atividades da próxima Sprint com maior antecedência.

## Resultado da Retrospectiva

A equipe identificou pontos positivos na organização do backlog, mas também percebeu a necessidade de melhorar a comunicação e o detalhamento das User Stories para evitar retrabalho nas próximas Sprints.

---

# 14. Métricas da Sprint

As métricas da Sprint foram utilizadas para acompanhar a evolução das **User Stories dentro do backlog**, considerando as atividades de análise, organização, detalhamento, priorização e validação realizadas durante a Sprint.

Como o projeto consiste em uma atividade acadêmica de aplicação do Fast Scrum, as métricas representam a evolução das atividades do backlog, e não o desenvolvimento ou a implementação das funcionalidades em software.

## 14.1 Velocity

A Velocity representa a quantidade de User Stories que tiveram suas atividades previstas para a Sprint concluídas dentro do processo de organização e validação do backlog.

Para esta Sprint, foram selecionadas **5 User Stories**:

- US01 - Tela de Login
- US02 - Autenticação por E-mail e Senha
- US05 - Buscar Vagas Automaticamente
- US07 - Interesses
- US09 - Cadastro do Perfil Profissional

Considerando que as atividades previstas para essas cinco histórias foram realizadas dentro do escopo da Sprint, a Velocity obtida foi:

**Velocity da Sprint: 5 User Stories.**

Essa quantidade representa as histórias que tiveram seu trabalho de backlog concluído durante a Sprint, não significando que suas funcionalidades foram programadas ou disponibilizadas no produto.

## 14.2 Burndown Chart

O Burndown Chart representa a redução do trabalho restante ao longo da Sprint. Neste projeto, ele foi utilizado para acompanhar a evolução das User Stories no backlog conforme suas atividades de análise e organização foram concluídas.

A Sprint iniciou com **5 User Stories pendentes**. Conforme as atividades previstas para cada história foram concluídas, o número de histórias restantes foi reduzido.

| Evolução da Sprint | User Stories restantes |
|---|---:|
| Início da Sprint | 5 |
| Atividades da US01 concluídas | 4 |
| Atividades da US02 concluídas | 3 |
| Atividades da US05 concluídas | 2 |
| Atividades da US07 concluídas | 1 |
| Atividades da US09 concluídas | 0 |

Assim, a evolução do Burndown foi:

**5 → 4 → 3 → 2 → 1 → 0**

O resultado indica que as cinco User Stories selecionadas tiveram suas atividades de backlog concluídas dentro da Sprint. O gráfico, portanto, representa a evolução documental e organizacional do backlog, e não a implementação técnica das funcionalidades do Concurza.

---

# 15. Conclusão da Sprint

A Sprint permitiu organizar e detalhar as User Stories selecionadas, estabelecer suas prioridades e dependências e acompanhar seu desenvolvimento por meio do GitHub Projects.

Durante o processo, também foram identificados pontos de melhoria relacionados ao detalhamento das histórias e à organização das atividades, que poderão ser considerados nas próximas Sprints.

A utilização do Fast Scrum contribuiu para estruturar o backlog do Concurza, tornando mais clara a relação entre as necessidades dos usuários, as funcionalidades propostas e a prioridade de cada requisito.

---

# 16. Anexos e Evidências

Como evidências da realização das atividades, serão anexados:

1. **Documento contendo as User Stories e seus critérios de aceitação;**
2. **Documento referente à organização da Sprint e ao processo Fast Scrum;**
3. **Link para o repositório/projeto no GitHub;**
4. **Registros e imagens do GitHub Projects**, quando aplicável.

**Repositório/Projeto GitHub:** [Inserir link]

---

# 17. Checklist Final

| Item | Status |
|---|---|
| Produto e problema definidos | ✓ |
| Stakeholders identificados | ✓ |
| Personas criadas | ✓ |
| 15 User Stories definidas | ✓ |
| Critérios de aceitação definidos | ✓ |
| Priorização MoSCoW realizada | ✓ |
| Dependências identificadas | ✓ |
| Sprint Planning documentado | ✓ |
| Sprint Backlog definido | ✓ |
| Definition of Done definida | ✓ |
| Execução da Sprint documentada | ✓ |
| Sprint Review documentada | ✓ |
| Retrospectiva documentada | ✓ |
| Velocity | ✓ |
| Burndown Chart | ✓ |
| Evidências/Anexos | Pendente de inserção dos arquivos e link |
