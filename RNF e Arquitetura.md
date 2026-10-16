Projeto: Concurza
Disciplina: Processos e Requisitos de Software

Integrantes do Grupo:
- André Pontual
- Ester Laís
- Elisa Almeida
- Emília Gama
- Vinícius Gabriel

 1. Requisitos Não Funcionais (RNFs)

  Desempenho
- RNF01: A busca e a filtragem de concursos por estado e por interesse devem carregar os resultados na tela em menos de 2 segundos.
- RNF02: Os vídeos da aba For-You devem começar a rodar em até 1 segundo depois que o usuário arrastar a tela.
- RNF03: As notificações de concursos favoritados que abriram devem ser enviadas para os usuários em até 3 minutos.

  Segurança
- RNF04: As senhas dos usuários devem ser salvas no banco de dados de forma criptografada (usando hash), nunca em texto comum.
- RNF05: Toda a comunicação entre o aplicativo e o servidor deve ser protegida usando HTTPS.
- RNF06: Os links externos que levam para o site da banca devem ser verificados pelo sistema para garantir que são páginas oficiais e seguras.

  Usabilidade
- RNF07: O usuário deve conseguir filtrar concursos com no máximo 3 toques a partir da tela inicial.
- RNF08: A navegação da página For-You deve responder ao deslize de tela para cima e para baixo de forma rápida e sem travar.
- RNF09: O aplicativo deve ter textos com fontes legíveis e bom contraste de cores para facilitar a leitura das informações do edital.



 2. Rastreabilidade (Histórias de Usuário x RNFs)

- US1 e US2 (Tela de login e Autenticação por e-mail e senha) -> RNF04 e RNF05: O login precisa de conexão segura HTTPS e a senha guardada com criptografia.
- US3 e US4 (Recuperação de senha e Login social com Google/Apple) -> RNF05: A troca de dados e recuperação de conta precisa de comunicação protegida.
- US5, US10 e US11 (Buscar vagas, concursos abertos e concursos inativos) -> RNF01 e RNF07: As listas de vagas devem carregar rápido e ser fáceis de filtrar em poucos toques.
- US6 e US8 (Alerta de vagas e Favoritos) -> RNF03: O aviso de concurso aberto precisa ser disparado de forma automática sem atrasar o sistema.
- US7 e US9 (Interesses e Cadastro de perfil profissional) -> RNF05 e RNF09: Dados de perfil protegidos e telas simples de preencher e ler.
- US12 (Página For-You de vídeos curtos) -> RNF02 e RNF08: Os vídeos precisam carregar rápido e obedecer aos gestos de rolar a tela.
- US15 (Aba de notícias e links externos) -> RNF06: Os links das bancas e notícias precisam ser checados antes de o app abrir no navegador.

 3. Decisões Arquiteturais e Justificativas Técnicas

1. Estrutura do Sistema em Camadas (App e Servidor separados)
- Requisitos relacionados: RNF01, RNF05 e RNF07
- Decisão: Fazer o sistema dividido em cliente (aplicativo no celular), servidor (backend) e banco de dados.
- Justificativa e Solução: O aplicativo móvel não deve falar direto com o banco de dados por segurança. O servidor backend recebe os pedidos do app, faz a busca filtrada no banco e devolve só o que o usuário pediu, deixando a busca mais rápida e protegida.

2. Armazenamento dos Vídeos da Aba For-You
- Requisitos relacionados: RNF02 e RNF08
- Decisão: Não salvar os arquivos de vídeo dentro do banco de dados relacional.
- Justificativa e Solução: Vídeos pesam muito e deixariam o banco lento. Os vídeos ficarão em um serviço de arquivos na nuvem (storage) e o banco guarda apenas o link do vídeo. O app já carrega o comecinho do próximo vídeo para quando o usuário rolar a tela não ficar esperando.

3. Envio das Notificações em Segundo Plano
- Requisito relacionado: RNF03
- Decisão: Separar o envio de avisos da navegação do app.
- Justificativa e Solução: Quando um concurso abrir, avisar muitas pessoas ao mesmo tempo travaria o app se fosse feito na hora. O servidor coloca os avisos em uma lista de tarefas em segundo plano para ir enviando aos poucos para os celulares.

4. Segurança de Senhas e Links
- Requisitos relacionados: RNF04 e RNF06
- Decisão: Criptografia no backend e lista de links permitidos.
- Justificativa e Solução: Quando o usuário cria a conta, o backend transforma a senha em hash antes de gravar no banco. Para os links das bancas, o backend confere se o endereço termina com domínios confiáveis (como .gov.br ou sites conhecidos de bancas) antes de redirecionar o usuário.
