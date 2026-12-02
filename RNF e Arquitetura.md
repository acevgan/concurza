# Especificação de Requisitos Não Funcionais e Arquitetura

**Projeto:** Concurza  
**Disciplina:** Processos e Requisitos de Software  

**Integrantes do Grupo:**
- André Pontual
- Ester Laís
- Elisa Almeida
- Emília Gama
- Vinícius Gabriel

---

## 1. Requisitos Não Funcionais (RNFs)

### Desempenho

- **RNF01 — Latência de Busca e Filtragem:** A busca e a filtragem de concursos por estado e por área de interesse devem retornar e renderizar os resultados paginados (até 20 itens por página) em **menos de 2,0 segundos no percentil 95 (p95)** das requisições, considerando conexão móvel 4G (latência média de 50 ms).
  - *Critério de verificação:* Testes de carga na API e monitoramento de telemetria em ambiente de homologação.

- **RNF02 — Tempo de Início de Reprodução de Vídeo (TTFF):** Os vídeos curtos da aba *For-You* devem atingir o primeiro quadro renderizado (*Time to First Frame* — TTFF) em **até 1,0 segundo (p95)** após a conclusão do gesto de deslize (*swipe*), em resolução padrão (720p com *bitrate* adaptativo) sob conexão 4G estável.
  - *Critério de verificação:* Instrumentação de eventos do player de mídia registrando o intervalo entre o fim do gesto e o início da reprodução.

- **RNF03 — Tempo de Despacho de Notificações:** As notificações de concursos favoritados que tiverem o status alterado para "Aberto" devem ser processadas e despachadas aos serviços de push (FCM/APNs) em **até 3 minutos (180 segundos)** para **99% dos usuários inscritos** (em lotes de até 10.000 destinatários).
  - *Critério de verificação:* Auditoria dos *timestamps* entre a publicação do evento de abertura e o registro de envio nos *logs* dos *workers* de mensageria.

### Segurança

- **RNF04 — Armazenamento Seguro de Senhas:** As senhas dos usuários devem ser armazenadas exclusivamente por meio de função de derivação de chave/hash criptográfico unidirecional resistente a força bruta — **Argon2id** ou **bcrypt** (*cost factor* $\ge 12$) com *salt* único gerado aleatoriamente por usuário —, garantindo **0% de senhas em texto plano ou hashes legados** (MD5, SHA-1, SHA-256 simples).
  - *Critério de verificação:* Inspeção direta dos registros na tabela de usuários e revisão estática do módulo de autenticação.

- **RNF05 — Criptografia em Trânsito:** **100% da comunicação** entre o aplicativo cliente e os serviços de backend deve ocorrer exclusivamente sobre **HTTPS utilizando TLS 1.2 ou superior (preferencialmente TLS 1.3)**, com rejeição automática de conexões HTTP não criptografadas (porta 80) e de certificados inválidos ou autoassinados.
  - *Critério de verificação:* Análise de tráfego de rede via proxy interceptador e varredura automatizada de configuração TLS.

- **RNF06 — Validação de Links Externos de Bancas e Editais:** **100% das URLs externas** exibidas na aba de notícias ou associadas a bancas organizadoras devem ser validadas pelo backend antes da persistência e do redirecionamento, exigindo protocolo **HTTPS** e correspondência exata do domínio com uma *allowlist* (lista de permissão) de portais governamentais (`.gov.br`) e bancas oficiais homologadas, bloqueando **100% de tentativas de *Open Redirect* ou domínios não confiáveis**.
  - *Critério de verificação:* Testes automatizados de integração submetendo URLs maliciosas, redirecionamentos abertos e domínios não autorizados.

### Usabilidade

- **RNF07 — Eficiência na Filtragem de Concursos:** O usuário deve conseguir aplicar filtros de estado e área de interesse e visualizar os concursos correspondentes em **no máximo 3 toques** a partir da tela inicial (*Home*) do aplicativo.
  - *Critério de verificação:* Teste de fluxo de navegação (*walkthrough* de tarefa) contabilizando a quantidade de interações desde a abertura da tela principal.

- **RNF08 — Fluidez na Navegação da Aba For-You:** A rolagem vertical entre vídeos na aba *For-You* deve manter taxa de quadros estável de **60 FPS** (tempo de renderização por quadro $\le 16,6\text{ ms}$), com latência de resposta ao toque (*touch-to-scroll*) **inferior a 100 ms** e índice de quadros perdidos (*dropped frames/jank*) **inferior a 2%** durante 60 segundos de navegação contínua.
  - *Critério de verificação:* Medição com *profiler* de interface (Android Studio Profiler / Xcode Instruments) em dispositivo intermediário de referência.

- **RNF09 — Legibilidade e Contraste Visual:** A interface do aplicativo deve atender às diretrizes **WCAG 2.1 Nível AA**, assegurando razão de contraste mínima de **4,5:1** para textos normais e **3:1** para textos grandes ($\ge 18\text{ pt}$ ou $\ge 14\text{ pt}$ em negrito), tamanho mínimo de **14 sp/pt** para o corpo de texto das informações de editais e suporte ao redimensionamento de fonte do sistema operacional em até **150%** sem sobreposição ou corte de elementos.
  - *Critério de verificação:* Auditoria automatizada de acessibilidade (Accessibility Scanner) e inspeção visual em diferentes escalas de fonte.

---

## 2. Matriz de Rastreabilidade

### 2.1 Histórias de Usuário (US) × Requisitos Não Funcionais (RNFs)

| Histórias de Usuário (US) | RNFs Relacionados | Justificativa do Vínculo |
| :--- | :--- | :--- |
| **US1 e US2** (Tela de login e Autenticação por e-mail e senha) | **RNF04, RNF05** | Exige proteção das credenciais em trânsito via TLS (RNF05) e armazenamento exclusivo com *hash* adaptativo seguro no banco (RNF04). |
| **US3 e US4** (Recuperação de senha e Login social com Google/Apple) | **RNF04, RNF05** | A troca de tokens OAuth e a redefinição de senha exigem canal criptografado (RNF05) e atualização segura do *hash* da nova senha (RNF04). |
| **US5, US10 e US11** (Buscar vagas, concursos abertos e concursos inativos) | **RNF01, RNF07, RNF09** | As consultas filtradas precisam responder em $< 2\text{ s}$ (RNF01), ser acionadas em até 3 toques (RNF07) e exibir dados dos editais com contraste e tipografia legíveis (RNF09). |
| **US6 e US8** (Alerta de vagas e Favoritos) | **RNF03** | O monitoramento de concursos favoritados demanda disparo assíncrono das notificações em até 3 minutos após a abertura do edital (RNF03). |
| **US7 e US9** (Interesses e Cadastro de perfil profissional) | **RNF05, RNF09** | Dados pessoais e preferências trafegam sob HTTPS (RNF05) em formulários acessíveis e de fácil leitura (RNF09). |
| **US12** (Página *For-You* de vídeos curtos) | **RNF02, RNF08** | Requer início de reprodução em até 1 segundo (RNF02) e rolagem fluida a 60 FPS sem engasgos (RNF08). |
| **US15** (Aba de notícias e links externos) | **RNF06, RNF09** | Os links de bancas e notícias devem passar por validação de domínio oficial antes do redirecionamento (RNF06), com leitura confortável dos resumos (RNF09). |

### 2.2 Requisitos Não Funcionais (RNFs) × Decisões Arquiteturais (ADRs)

| RNF | Categoria | Decisões Arquiteturais Associadas | Mecanismo Arquitetural de Atendimento |
| :--- | :--- | :--- | :--- |
| **RNF01** | Desempenho | **ADR-01** | API REST *stateless*, paginação, cache em memória e índices compostos no banco relacional. |
| **RNF02** | Desempenho | **ADR-02** | *Object Storage* + CDN com streaming adaptativo (HLS) e *pre-fetching* do próximo vídeo. |
| **RNF03** | Desempenho | **ADR-03** | Processamento assíncrono orientado a eventos com fila de mensagens e envio em lotes (*batching*). |
| **RNF04** | Segurança | **ADR-04** | Derivação de senha no backend via Argon2id/bcrypt com *salt* exclusivo por registro. |
| **RNF05** | Segurança | **ADR-01, ADR-04** | Gateway/servidor configurado com TLS 1.2+, HSTS e bloqueio de tráfego HTTP não seguro. |
| **RNF06** | Segurança | **ADR-04** | Serviço validador de URLs no backend baseado em *allowlist* de domínios oficiais e HTTPS obrigatório. |
| **RNF07** | Usabilidade | **ADR-01, ADR-05** | Endpoints de filtro unificados e filtros rápidos (*chips*) expostos diretamente na tela inicial. |
| **RNF08** | Usabilidade | **ADR-02** | Lista virtualizada no cliente com pool de players reutilizáveis e decodificação por hardware. |
| **RNF09** | Usabilidade | **ADR-05** | *Design System* centralizado com tokens de contraste WCAG 2.1 AA e tipografia escalável. |

---

## 3. Decisões Arquiteturais e Justificativas Técnicas

### ADR-01: Arquitetura Cliente-Servidor em Camadas com API RESTful Stateless e Cache
- **Requisitos relacionados:** RNF01, RNF05, RNF07
- **Contexto:** O aplicativo móvel precisa consultar e filtrar volumes crescentes de editais por estado, cargo e status sem expor o banco de dados diretamente à internet e mantendo respostas abaixo de 2 segundos.
- **Decisão:** Estruturar o sistema em três camadas desacopladas: **Cliente Móvel** (camada de apresentação), **Backend API RESTful *stateless*** (camada de regras de negócio e segurança) e **Banco de Dados Relacional** (persistência), apoiados por camada de cache em memória.
- **Detalhamento Técnico:**
  - Comunicação exclusiva via HTTPS (TLS 1.2+) com autenticação baseada em tokens JWT (*Access Token* de curta duração e *Refresh Token*).
  - Endpoints de listagem (`/concursos`) implementados com paginação e parâmetros de filtro combinados (`?estado=PE&interesse=TI&status=aberto`), permitindo que uma única requisição atenda aos filtros aplicados na tela inicial.
  - Criação de índices compostos no banco relacional nas colunas `(estado, area_interesse, status)` e uso de cache em memória (ex.: Redis) com TTL curto para consultas recorrentes de concursos abertos.
- **Justificativa e Trade-offs:** Isola credenciais e regras de acesso no servidor, reduz a latência de leitura por meio de indexação e cache, e facilita a escalabilidade horizontal da API. Como *trade-off*, adiciona um salto de rede em relação a soluções *Backend-as-a-Service* (BaaS) acessadas direto pelo app, o que é compensado pela segurança e pelo controle de performance.

### ADR-02: Armazenamento Desacoplado de Vídeos em Object Storage com CDN e Pre-fetching
- **Requisitos relacionados:** RNF02, RNF08
- **Contexto:** A aba *For-You* exige reprodução quase instantânea ($\le 1\text{ s}$) e rolagem contínua a 60 FPS, o que inviabiliza o armazenamento de arquivos binários de mídia dentro do banco de dados transacional.
- **Decisão:** Armazenar os arquivos de vídeo em serviço de **Object Storage** integrado a uma **CDN (Content Delivery Network)** utilizando streaming adaptativo, mantendo no banco relacional apenas os metadados e a URL do manifesto.
- **Detalhamento Técnico:**
  - Os vídeos enviados passam por transcodificação para o formato **HLS (HTTP Live Streaming)** em múltiplas taxas de bits (*adaptive bitrate*) e são distribuídos via CDN (ex.: Amazon S3 + CloudFront ou Cloudflare R2), reduzindo a latência geográfica.
  - No aplicativo móvel, a tela *For-You* utiliza lista virtualizada (reciclagem de componentes de visão) com **pool de instâncias de player** reutilizáveis e **pré-carregamento (*pre-fetching*)** dos primeiros 2 a 3 segundos do próximo vídeo (`N+1`) em *thread* secundária enquanto o vídeo atual (`N`) é reproduzido.
- **Justificativa e Trade-offs:** Evita gargalos de I/O e crescimento descontrolado de backups no banco relacional, garantindo tempo de início rápido e fluidez na troca de vídeos sem estourar o consumo de memória RAM do dispositivo. Exige gerenciamento cuidadoso do ciclo de vida dos buffers no cliente para não consumir dados móveis excessivos.

### ADR-03: Processamento Assíncrono de Notificações via Fila de Mensagens
- **Requisitos relacionados:** RNF03
- **Contexto:** Quando um concurso relevante é publicado, milhares de usuários que favoritaram o certame ou a área de interesse precisam ser notificados em até 3 minutos, sem degradar o tempo de resposta das demais operações da API.
- **Decisão:** Desacoplar o disparo de notificações push do fluxo síncrono da API por meio de uma arquitetura orientada a eventos com **fila de mensageria (Message Broker)** e *workers* dedicados.
- **Detalhamento Técnico:**
  - Ao detectar ou cadastrar a abertura de um edital, o serviço principal publica um evento (`ConcursoAbertoEvent`) em uma fila de mensagens (ex.: RabbitMQ, Redis Queue ou AWS SQS).
  - *Workers* assíncronos consomem o evento, consultam os tokens de dispositivo dos usuários inscritos no concurso, agrupam os envios em lotes (*batching* de até 500 tokens por chamada) e despacham as notificações para o **Firebase Cloud Messaging (FCM)** e **Apple Push Notification Service (APNs)** com política de retentativa exponencial (*exponential backoff*) para falhas transitórias.
- **Justificativa e Trade-offs:** Impede o bloqueio de *threads* da API durante picos de envio e garante tolerância a falhas caso o serviço externo de push apresente instabilidade momentânea. Aumenta ligeiramente a complexidade operacional pela necessidade de monitorar a fila, mas assegura previsibilidade no cumprimento do SLA de 3 minutos.

### ADR-04: Derivação Adaptativa de Senhas e Validação de Links por Allowlist no Backend
- **Requisitos relacionados:** RNF04, RNF05, RNF06
- **Contexto:** O sistema manipula credenciais de acesso e redireciona candidatos para páginas externas de inscrição e editais, tornando o aplicativo alvo potencial de vazamento de senhas e ataques de *phishing*/*Open Redirect*.
- **Decisão:** Centralizar no backend o processamento criptográfico das senhas com algoritmo adaptativo e impor validação estrita de URLs externas baseada em *allowlist* de domínios oficiais.
- **Detalhamento Técnico:**
  - No cadastro e na redefinição de senha, o backend aplica **Argon2id** (ou **bcrypt** com *cost factor* 12) combinado a um *salt* criptográfico exclusivo por usuário antes de persistir no banco, transmitindo dados apenas sob TLS 1.2+ com cabeçalho HSTS ativo.
  - Para links externos (US15), um serviço validador analisa a estrutura da URL (RFC 3986), exige esquema `https://`, bloqueia endereços IP literais ou parâmetros de redirecionamento encadeado e verifica se o *hostname* pertence à *allowlist* versionada de domínios oficiais (ex.: `.gov.br`, `cebraspe.org.br`, `fgv.br`, `fcc.org.br`, `vunesp.com.br`). Links reprovados são bloqueados antes de serem exibidos ao usuário.
- **Justificativa e Trade-offs:** Protege as credenciais mesmo em caso de comprometimento de leitura do banco de dados e neutraliza o risco de redirecionamento para páginas falsas de cobrança de inscrição. Como *trade-off*, exige manutenção periódica da *allowlist* sempre que novas bancas organizadoras forem homologadas no sistema.

### ADR-05: Padronização de Interface com Design System Acessível e Navegação Rasa
- **Requisitos relacionados:** RNF07, RNF09
- **Contexto:** Candidatos consultam informações densas de editais em telas móveis sob diferentes condições de iluminação e precisam filtrar oportunidades rapidamente sem navegar por menus complexos.
- **Decisão:** Adotar um **Design System** componentizado com tokens visuais auditados para acessibilidade e arquitetura de navegação rasa (*shallow navigation*) na tela inicial.
- **Detalhamento Técnico:**
  - Definição centralizada de tokens de cores com razão de contraste validada $\ge 4,5:1$ (WCAG 2.1 Nível AA), escala tipográfica mínima de `14 sp/pt` e contêineres flexíveis que suportam ampliação de fonte do sistema operacional até 150% sem truncamento crítico.
  - Exposição dos seletores de filtro rápido (*chips* de Estado e Área de Interesse) diretamente no topo da tela inicial (*Home*), permitindo que o fluxo `Abrir App (0) -> Selecionar Filtro (1) -> Confirmar/Aplicar (2)` seja concluído em no máximo 2 a 3 toques.
- **Justificativa e Trade-offs:** Garante consistência visual entre todas as telas, reduz a fadiga visual na leitura de editais e elimina passos intermediários na busca principal. Exige disciplina na criação de novos componentes para que nenhum desenvolvedor utilize cores ou tamanhos de fonte fora dos tokens definidos.
