# Gestão de Mudança
**Projeto:** Concurza  
**Metodologia:** Scrum

**Integrantes:**
- André Pontual
- Ester Laís
- Elisa Almeida
- Emília Gama
- Vinícius Gabriel

## requisito original

**Identificador:** US10  
**Nome:** Visualizar concursos abertos.

**Descrição original:**

Como usuário do Concurza, desejo visualizar uma lista de concursos públicos abertos para encontrar oportunidades disponíveis e consultar suas principais informações.

**Critérios de aceitação originais:**

1. O sistema deve apresentar uma lista de concursos abertos.
2. Cada concurso deve apresentar suas informações principais.
3. O usuário deve conseguir acessar os detalhes de um concurso selecionado.

## Mudança solicitada

**Identificador da mudança:** GM-001  
**Requisito afetado:** US10.

**Descrição:**

Foi proposta uma ampliação da funcionalidade de concursos abertos, permitindo que os usuários filtrem os resultados por estado e área de atuação.

A funcionalidade original permitia apenas visualizar a lista de concursos disponíveis. Com a mudança, o usuário poderá refinar a pesquisa de acordo com suas preferências.

**Novos critérios de aceitação:**

- O usuário poderá selecionar um estado para filtrar os concursos.
- O usuário poderá selecionar uma área de atuação.
- O sistema deverá apresentar somente os concursos correspondentes aos filtros selecionados.
- O usuário poderá remover os filtros e retornar à listagem completa.

## 4. Motivo da mudança

A mudança foi proposta para melhorar a experiência de utilização da plataforma.

A listagem simples pode apresentar muitos concursos de diferentes regiões e áreas profissionais, dificultando a localização de oportunidades relevantes.

A inclusão dos filtros torna a pesquisa mais eficiente, facilita a navegação e aumenta a utilidade da plataforma para diferentes perfis de usuários.

## 5. Análise de impacto

A alteração afeta diferentes elementos do projeto:

| Elemento | Impacto |
|---|---|
| Interface | Inclusão de campos de filtragem. |
| Banco de dados | Necessidade de informações de estado e área de atuação associadas aos concursos. |
| Funcionalidade | Implementação da lógica de filtragem. |
| Testes | Criação de testes para diferentes combinações de filtros. |
| Cronograma | Aumento do esforço necessário para concluir a funcionalidade. |
| Backlog | Atualização dos critérios de aceitação e inclusão de novas tarefas. |

**Impacto no planejamento:**

A implementação exige atividades adicionais que não estavam previstas na versão original do requisito. Por isso, a equipe deverá considerar o esforço adicional durante o planejamento das Sprints.

## 6. Decisão tomada pelo grupo

**Decisão: Aprovar a mudança.**

A equipe considera que a inclusão dos filtros representa uma melhoria relevante para a experiência dos usuários e está alinhada ao objetivo principal do Concurza.

Apesar de exigir alterações na interface, na estrutura dos dados e na lógica de pesquisa, a mudança possui viabilidade técnica e pode ser implementada sem modificar o propósito central da funcionalidade original.

A implementação deverá respeitar as prioridades do backlog e a capacidade de desenvolvimento da equipe.

## 7. Atualização do backlog

Após a aprovação, o backlog deverá ser atualizado da seguinte maneira:

| Identificador | Descrição | Situação |
|---|---|---|
| US10 | Visualizar concursos abertos | Mantido e atualizado |
| US10.1 | Implementar filtro por estado | Nova tarefa |
| US10.2 | Implementar filtro por área de atuação | Nova tarefa |
| US10.3 | Permitir remoção dos filtros | Nova tarefa |
| US10.4 | Testar combinações de filtros | Nova tarefa |

Os novos itens permanecem vinculados à US10, preservando a relação entre o requisito original e as funcionalidades adicionadas.

## 8. Rastreabilidade da mudança

A rastreabilidade será mantida por meio do identificador original US10 e do registro GM-001.

A relação entre os elementos será:

```text
US10 (Requisito original)
        |
        v
GM-001 (Solicitação de mudança)
        |
        v
US10 revisada (Requisito atualizado)
        |
        v
US10.1, US10.2, US10.3 e US10.4
(Novas tarefas)
```

Dessa maneira, será possível identificar a origem da mudança, compreender sua justificativa e acompanhar as atividades necessárias para sua implementação.

O registro deverá ser mantido no GitHub, utilizando Issues vinculadas ao requisito original e à solicitação de mudança.

## 9. Considerações finais

A mudança proposta demonstra a importância do gerenciamento de requisitos durante o desenvolvimento de software.

A atualização da US10 permite melhorar a funcionalidade de consulta de concursos sem perder sua finalidade original.

Por meio da análise de impacto, da aprovação técnica e da atualização do backlog, o grupo mantém a organização do projeto e garante a rastreabilidade das alterações realizadas.
