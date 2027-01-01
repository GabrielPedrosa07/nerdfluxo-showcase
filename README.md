# NerdFluxo 2.0 + Hub Vértice — Vitrine Visual & Notas Técnicas

Diário visual de telas, interfaces e aprendizados técnicos do **NerdFluxo** — projeto pessoal desenvolvido em **Laravel 13**, **PHP 8.5**, **Tailwind CSS v4**, **Vite 8** e **SQLite (WAL)**, unindo portal editorial geek/tech com comunidades ao vivo, chat e chamadas WebRTC.

*(O código-fonte completo segue em repositório privado; este espaço reúne os prints das interfaces e notas de evolução técnica.)*

---

## 2027-01-01 — Newsletter no Rodapé: Inscrição Idempotente, Validação em PT-BR & Feedback Visual (`/#newsletter-box`)

![Rodapé do NerdFluxo em dark mode exibindo o formulário de newsletter com campo normalizado, botão Assinar e feedback visual inline de confirmação](screenshots/2027-01-01-newsletter-hardening.png)

### Visual e experiência na prática
A área **Fique por dentro** no rodapé do NerdFluxo recebeu um refinamento visual e funcional mantendo o dark mode do portal: o campo de e-mail ganhou botão **Assinar** mais legível, indicação discreta de curadoria sem spam e feedback inline dedicado logo abaixo do formulário — diferenciando claramente confirmação de nova inscrição (verde), aviso informativo quando o e-mail já estava cadastrado (azul) e mensagens de validação (vermelho), além de envio progressivo sem recarregar a página.

### Detalhe técnico
- **Normalização e idempotência em `Subscriber`:** adicionados `normalizeEmail()` (`trim` + `mb_strtolower` UTF-8), mutator de atributo em `email` e `subscribeIdempotently()`, com lookup case-insensitive (`LOWER(email)`) e guarda contra `QueryException` concorrente para impedir duplicidades sem quebrar re-inscrições.
- **FormRequest em PT-BR (`StoreNewsletterRequest`) & `NewsletterController`:** pré-normalização em `prepareForValidation()`, regras `email:rfc` com mensagens em português e resposta idempotente (`already_subscribed`, HTTP `200` em JSON / flash `info` em HTML) em vez de tratar e-mail repetido como erro de formulário.
- **Isolamento de erros e suíte Feature:** guarda em `footer.blade.php` impede que erros de `email` vindos de outros formulários (`/contato`, `/login`) vazem para o rodapé, com cobertura completa na nova suíte `NewsletterSubscriptionTest` (`php artisan test`: **21 testes / 193 asserções** passando).

---

## 2026-12-31 — CRUD Completo de Categorias no Painel Admin (`/admin/categories`)

![Gerenciar Categorias no Painel Admin do NerdFluxo — interface em dark mode com criação rápida por ícone e cor editorial, pré-visualização em tempo real e tabela com edição e proteção de exclusão](screenshots/2026-12-31-admin-categorias-crud.png)

### Visual e experiência na prática
A tela **Gerenciar Categorias (`/admin/categories`)** passou a reunir o ciclo completo de gerenciamento em uma interface alinhada ao dark mode do NerdFluxo: formulário de criação com **seletor de cor editorial (`#RRGGBB`)**, atalhos rápidos de **ícone em emoji**, **pré-visualização ao vivo** do badge, listagem com slug automático, contagem de postagens vinculadas e modal dedicado para editar categorias existentes sem sair da página.

### Detalhe técnico
- **Validação em PT-BR com FormRequests compartilhados:** criação da base abstrata `CategoryRequest` estendida por `StoreCategoryRequest` e `UpdateCategoryRequest`, normalizando espaços/hexadecimal e retornando mensagens claras em português para nome obrigatório, unicidade (ignorando o registro atual na edição), limite de caracteres e formato `#RRGGBB`.
- **Deduplicação segura de slugs (`Category::generateUniqueSlug()`):** ao criar ou renomear categorias (por exemplo `"Sci-Fi"` vs. `"Sci Fi"` ou strings apenas com pontuação), o helper gera slugs únicos com sufixo incremental (`-2`, `-3`) e preserva o próprio slug quando o registro atual é atualizado sem colisão.
- **Integridade referencial & suíte PHPUnit:** bloqueio explícito de exclusão quando `posts()->exists()` retorna verdadeiro (`Admin\CategoryController@destroy`) e cobertura completa na nova suíte `AdminCategoryCrudTest` (`php artisan test`: **20 testes / 210 asserções** passando).

---

## 2026-12-30 — Refatoração de Tipagem, Casos Nulos e Testes nos Models do Vértice (`/comunidade/jogos` & `/privado`)

![Comunidade Jogos no Hub Vértice do NerdFluxo — interface em dark mode com canais de texto/voz, feed de mensagens em tempo real e roster de presença Online/Offline](screenshots/2026-12-30-vertice-models-tipagem.png)

### Visual e experiência na prática
Nos bastidores das salas de comunidade e das conversas privadas do **Vértice** (`/comunidade/{slug}` e `/privado`), a camada de presença e mensagens sustenta em tempo real o **roster de membros** (*Em Chamada*, *Online* e *Offline* com status customizado), o histórico dos canais de texto e os previews de DMs e respostas citadas. A refatoração garantiu contratos mais previsíveis entre os models PDO e os controllers sem alterar o fluxo visual da interface.

### Detalhe técnico
- **Tipagem e casos nulos em `Presence`, `Message` e `PrivateMessage`:** guardas explícitos para IDs não positivos (`<= 0`), normalização de status (`normalizeStatus`, `normalizeCustomStatus`, `resolveStoredStatus`, `buildStatusPayload`), clamp seguro de limites e retorno `?array` consistente em `PrivateMessage::sendMessage()` (com checagem defensiva em `ApiController` e `PrivateChatController`).
- **Remoção de duplicação com `MessageReactionHelper`:** extração de `decode()`, `toggle()`, `encode()` e `nullableTrim()` para unificar o tratamento de `reactions_json` (incluindo JSON inválido ou vazio) e campos opcionais nulos entre `Message` e `PrivateMessage`, além de helpers puros em `PrivateMessage` (`formatPreviewText()` e `compareConversations()`).
- **Correção de drift de schema + suítes PHPUnit:** nova migration idempotente `2026_12_30_000001_sync_vertice_presence_and_message_columns` sincronizando `reactions_json`/`is_pinned` e `typing_in_channel_id` para bancos novos, somada às suítes `VerticeModelsHelpersTest` (unitária pura) e `VerticeModelsNullSafetyTest` (feature) — `php artisan test`: **23 testes (275 asserções)** passando.

---

## 2026-12-29 — Vitrine da Loja NerdFluxo: Filtros por Faixa de Preço & Ordenação Rápida (`/loja`)

![Vitrine da Loja NerdFluxo — interface em dark mode com cabeçalho de curadoria, resumo do catálogo, filtros rápidos por faixa de preço com contadores e atalhos de ordenação](screenshots/2026-12-29-loja-vitrine-filtros.png)

### Visual e experiência na prática
A vitrine da **Loja NerdFluxo (`/loja`)** ganhou um novo cabeçalho editorial com resumo do catálogo (total de itens ativos e menor valor disponível), filtros rápidos em pílulas por **faixa de preço** (*Todas*, *Até R$ 200*, *R$ 200 – R$ 350* e *Acima de R$ 350*) já exibindo a contagem de itens de cada faixa, atalhos diretos de ordenação (*Mais recentes*, *Menor preço*, *Maior preço* e *A–Z*) e cards com altura alinhada, selo de faixa e estado vazio amigável com botão de reset.

### Detalhe técnico
- Em `App\Models\Product`, as faixas e opções de ordenação foram centralizadas em `PRICE_RANGES` e `SORT_OPTIONS` com os scopes `inPriceRange()` e `sortedBy()` (incluindo desempate determinístico por `id`) e o helper `priceTierLabel()`.
- No `ProductController@index`, o resumo do catálogo e as contagens de todas as faixas de preço são calculados em uma **única query SQL agregada** (`COUNT`, `MIN`, `MAX` e `SUM(CASE WHEN ...)`), com validação de parâmetros inválidos (`faixa`/`sort`), paginação preservando os filtros ativos via `partials.pagination` e `appends()` enxuto.
- Cobertura na nova suíte Feature `ShopShowcaseTest` (`php artisan test`: **19 testes / 186 asserções** passando).

---

## 2026-12-28 — Painel Admin: Segurança de Rotas, Moderação & Dashboard (`/admin`)

![Painel Admin do NerdFluxo — interface em dark mode com KPIs em linha única, gráfico de Posts por Categoria e fila de Moderação & Comentários Recentes](screenshots/2026-12-28-admin-security-moderation.png)

### Visual e experiência na prática
O **Painel Admin (`/admin`)** passou a exibir a fila de **Moderação & Comentários Recentes** lado a lado com o gráfico de **Posts por Categoria** (agora filtrando apenas categorias com publicações ativas para manter a leitura limpa), além de KPIs alinhados em linha única, atalhos rápidos com contador de pendentes e zero exposição de e-mails na visão geral.

### Detalhe técnico
- Criada a suíte Feature `AdminPanelSecurityAndModerationTest` (`php artisan test`: **22 testes / 334 asserções** passando), validando redirecionamento para login em rotas `/admin` para visitantes, bloqueio com `403` para usuários comuns e moderadores (`IsAdmin`), acesso completo para administradores, moderação de comentários, bloqueio/desbloqueio de usuários e CRUD completo de posts e produtos.
- Endurecimento nos controllers administrativos: normalização do filtro `?status=` em `Admin\CommentController`, aprovação idempotente evitando notificações `CommentReplied` duplicadas quando um comentário já aprovado é reconfirmado, fallback seguro ao bloquear usuário com motivo em branco e geração resiliente de *slug* quando o campo vem só com espaços ou caracteres especiais em `Admin\PostController` e `Admin\ProductController`.
- O `Admin\DashboardController` já consultava `$recentComments` sem renderizá-los; o painel foi conectado à view mantendo apenas nome de exibição, trecho, matéria vinculada e status.

---

## 2026-12-25 — Experiência de Leitura no Artigo: Tempo Estimado & Barra de Progresso (`/posts/{post}`)

![Página de artigo do NerdFluxo — interface em dark mode com pill de tempo de leitura, contagem de palavras, porcentagem lida e barra de progresso abaixo da navbar](screenshots/2026-12-25-artigo-progresso-leitura.png)

### Visual e experiência na prática
A tela de leitura de artigos (`/posts/{post}`) recebeu um cabeçalho editorial mais limpo no dark mode: ao lado da tag da categoria, uma pílula dedicada mostra o **tempo estimado de leitura**, a **contagem de palavras** e a **porcentagem já lida** em tempo real, acompanhada por um destaque sutil para o resumo (*lead*) da matéria e por uma **barra fina de progresso** fixa logo abaixo da navbar.

### Detalhe técnico
- No `Post` model, `getReadingTimeAttribute()` deixou de depender do `str_word_count()` padrão do PHP (que fragmenta palavras acentuadas em português e podia devolver `0 min` em textos curtos). Foi extraído `Post::wordCount()` com decodificação de entidades HTML e tokenização UTF-8 via regex Unicode (`[\p{L}\p{N}]`), garantindo retorno inteiro com mínimo de `1 min`.
- A barra de progresso (`public/js/reading-progress.js`) calcula a evolução especificamente sobre a área do texto (`[data-reading-article-body]`), usando `requestAnimationFrame` com listeners `passive: true`, `transform: scaleX(...)` para evitar *layout thrashing*, atributos `role="progressbar"` / `aria-valuenow` e respeito a `prefers-reduced-motion`.
- Cobertura na nova suíte Feature `PostShowReadingExperienceTest` (`php artisan test`: **19 testes / 179 asserções** passando).

---

## 2026-12-24 — Cache Inteligente na Home & Barra de Categorias Populares (`/`)

![Home do NerdFluxo — interface em dark mode com destaque editorial e barra de Categorias Populares logo abaixo do Hero](screenshots/2026-12-24-home-cache-categorias.png)

### Visual e experiência na prática
A página inicial (`/`) ganhou uma barra de **Categorias Populares** logo abaixo do *bento grid* editorial, ordenando automaticamente os temas com mais matérias publicadas e maior volume de leituras (**Jogos**, **Cinema e TV**, **Artigos & Tech**, **Otaku**, **Quadrinhos** e **Curiosidades**) com ícone e contador direto ao ponto, antes mesmo da dobra seguinte.

### Detalhe técnico
- Criado `PortalCacheService` centralizando o cache curto da Home (`nerdfluxo.home.payload`, 120s), categorias populares (`nerdfluxo.categories.popular`, 300s), menu de navegação e barra de últimas notícias, eliminando também consultas soltas nos partials de layout (`navbar`, `footer` e `app`).
- No **Laravel 13**, `config/cache.php` vem com `serializable_classes => false` por padrão — o que faria `unserialize()` falhar no driver `file` caso coleções Eloquent fossem gravadas diretamente. Para manter a proteção intacta, o serviço persiste **apenas arrays primitivos** no cache (incluindo o tempo de leitura pré-calculado) e reidrata os models via `newFromBuilder()` e `setRelation()`, zerando consultas às tabelas da Home em *cache hit*.
- Invalidação automática via hooks de model no `AppServiceProvider` (`Post`, `Category`, `Product`, `EditorialBanner`, `Comment` e `Like`) e limpeza explícita após `syncHomeMain()` no `Admin\PostController` (onde também foi corrigido o fallback quando `slug` vem omitido no payload), coberta pela suíte `HomeCacheAndPopularCategoriesTest` (`php artisan test`: **19 testes / 198 asserções** passando).

---

## 2026-12-23 — Ferramentas Colaborativas: Live Code, SQL Playground & Lousa Digital (`/comunidade/{slug}?tab=sql-playground`)

![SQL Playground Interativo do NerdFluxo — interface em dark mode com explorador de tabelas didáticas, editor SQL, atalhos de consulta e execução automática](screenshots/2026-12-23-study-tools-colaborativas.png)

### Visual e experiência na prática
As três ferramentas colaborativas integradas às salas do **Vértice** (**Live Code Editor**, **SQL Playground Interativo** e **Lousa Digital**) ganharam suporte direto a *deep-link* por aba (`?tab=live-code`, `?tab=sql-playground` e `?tab=whiteboard`), barra de abas responsiva sem cortes em telas de notebook e execução automática da consulta inicial no **SQL Playground** para já exibir o esquema das tabelas e o resultado ao abrir a aba.

### Detalhe técnico
- **Endurecimento e validação em `StudyToolsController`, `LiveCode`, `SqlPlayground` e `Whiteboard`:** sanitização estrita de nomes de arquivo no Live Code (bloqueando *path traversal*), inferência automática da linguagem pela extensão, checagem de canal existente e validação estrutural das formas salvas na Lousa Digital (com suporte a *polling* incremental via `after_id`).
- **Segurança e isolamento no `SqlPlayground`:** bloqueio de múltiplas instruções encadeadas (`SELECT 1; DROP TABLE ...`) ignorando ponto e vírgula dentro de *strings* e comentários, bloqueio de diretivas perigosas (`ATTACH`, `DETACH`, `VACUUM`, `PRAGMA writable_schema`), suporte a CTEs (`WITH ... SELECT`), limite de 500 linhas por pré-visualização e banco `:memory:` automático durante a suíte PHPUnit para não sujar o arquivo local.
- **UX sem diálogos nativos:** substituição de `alert`/`confirm`/`prompt` em `sql_playground.js` e `whiteboard.js` pelos componentes do `VerticeCore`, guarda contra inicialização duplicada ao alternar abas e nova suíte Feature `StudyToolsTest` (`php artisan test`: **22 testes / 255 asserções** passando).

---

## 2026-12-22 — Diagnóstico de Saúde do Sistema (`php artisan nerdfluxo:health` & `/admin`)

![Painel Admin do NerdFluxo — interface em dark mode com Diagnóstico do Sistema mostrando SQLite WAL ativo, migrations, storage público e contagens](screenshots/2026-12-22-health-check-diagnostico.png)

### Visual e experiência na prática
O **Painel Admin (`/admin`)** passou a exibir um bloco dedicado de **Diagnóstico do Sistema** integrado às métricas do portal, reunindo status em tempo real de **Banco & SQLite WAL**, **Migrations**, **Storage Público**, **Conteúdo & Vértice** e **Runtime & Cache** — os mesmos dados que também podem ser consultados no terminal pelo novo comando `php artisan nerdfluxo:health` (com saída tabular ou `--json` / `--strict`).

### Detalhe técnico
- A lógica de inspeção foi centralizada no serviço `SystemHealthInspector`, evitando duplicação entre a camada CLI (`NerdfluxoHealthCommand`) e a camada web (`Admin\DashboardController`).
- No SQLite, o serviço consulta `PRAGMA journal_mode` para confirmar se o modo **WAL** está ativo (diferenciando bancos em arquivo de bancos `:memory:` usados na suíte de testes), compara os arquivos em `database/migrations` com o repositório do `Migrator` para detectar pendências e valida os links configurados em `filesystems.links` (`public/storage`).
- Cobertura completa na nova suíte Feature `NerdfluxoHealthCommandTest` (`php artisan test`: **21 testes / 191 asserções** passando).

---

## 2026-12-21 — Busca Global, Filtros por Tipo & Estados Vazios (`/busca` e `/comunidades/buscar`)

![Busca Global do NerdFluxo — interface em dark mode com filtros por tipo, sugestões de tags e estado vazio com categorias populares](screenshots/2026-12-21-busca-global-ux.png)

### Visual e experiência na prática
A tela de **Busca Global (`/busca`)** e a busca de comunidades do **Vértice (`/comunidades/buscar`)** foram redesenhadas para acabar com becos sem saída quando o termo não retorna resultados ou quando a pessoa entra direto na página sem digitar nada. Além do campo principal com botão dedicado de limpar busca e atalhos rápidos por `#tag`, os resultados agora podem ser filtrados por **Tudo**, **Artigos** ou **Produtos**, e o estado vazio exibe cards clicáveis de **Categorias Populares** com contagem de artigos e atalhos para Postagens, Loja e Hub.

### Detalhe técnico
- No `SearchController`, o termo passa por `trim()` e validação multi-byte (`mb_strlen($query) >= 2`), evitando consultas `LIKE` desnecessárias com espaços ou caracteres únicos, e a busca em artigos também considera categoria e tags associadas via `orWhereHas` (mantendo apenas posts publicados e produtos ativos).
- Melhorias de acessibilidade semântica em `search/index.blade.php`, `vertice/search.blade.php` e `partials/navbar.blade.php` com `role="search"`, `aria-label` descritivos, `<label class="sr-only">` e regiões `role="status"`/`aria-live="polite"`.
- Cobertura na nova suíte Feature `GlobalSearchAndAccessibilityTest` (`php artisan test`: **21 testes / 221 asserções** passando).

---

## 2026-12-19 — Fórum de Dúvidas, Quizzes & Ranking de Karma (`/comunidade/desenvolvimento-web?tab=forum`)

![Fórum de Dúvidas e sistema de Karma do NerdFluxo — interface em dark mode com status Resolvido, tags e insígnias](screenshots/2026-12-19-forum-quizzes-karma.png)

### Visual e experiência na prática
Dentro de cada comunidade do **Vértice**, o painel de **Fórum & Debates** reúne dúvidas com filtros por status (`Todas`, `Resolvidas`, `Em Aberto`), busca por título ou `#tag`, marcação de solução oficial, votos úteis e integração direta com o painel lateral de **Meu Karma** (insígnias por pontuação e acesso rápido ao ranking geral) e a aba de **Quizzes** cronometrados.

### Detalhe técnico
- Cobertura completa na nova suíte Feature `AcademicEngagementTest` (`php artisan test`: **21 testes / 256 asserções**), validando todo o ciclo de perguntas, respostas, marcação/troca de solução, votação útil, quizzes e ranking global.
- Correções de *edge cases* reais no `AcademicEngagementController`, `Forum`, `Quiz` e `Gamification`: idempotência ao remarcar a mesma solução oficial (evitando duplicar os `+30` pontos de Karma), ajuste de pontos (`Gamification::adjustKarma`) quando a solução é transferida para outra resposta, bloqueio de auto-voto útil, normalização de tags e validação de existência de categoria/pergunta/resposta/quiz antes de persistir.
- Melhorias de UX em `forum.js`, `quiz.js` e `community.blade.php`: substituição de `alert`/`confirm` por notificações e confirmações não bloqueantes (`VerticeCore`), exibição do ranking por quiz após o resultado e suporte a *deep-link* via `?tab=forum` e `?tab=quiz`.

---

## 2026-12-17 — Canal de Contato & Validação com FormRequests em PT-BR (`/contato`)

![Página de contato do NerdFluxo — layout em duas colunas em dark mode com formulário validado e contador de caracteres](screenshots/2026-12-17-formrequests-ptbr.png)

### Visual e experiência na prática
A tela de **Contato** ganhou um layout em duas colunas que combina com o restante do portal em dark mode: à esquerda, um resumo direto dos canais para pautas, comunidade e parcerias; à direita, o formulário com preservação do que já foi digitado (`old()`), destaque visual nos campos com erro, alertas acessíveis e contador de caracteres em tempo real.

### Detalhe técnico
- As regras de validação que ficavam espalhadas em `CommentController` e `ContactController` foram extraídas para classes `FormRequest` dedicadas (`StoreCommentRequest` e `StoreContactRequest`), aplicando `trim` automático em `prepareForValidation()` antes de validar tamanhos mínimos/máximos e exibindo mensagens claras em português.
- Nos comentários com resposta aninhada (`posts/show.blade.php`), o envio de uma resposta inválida mantém apenas a caixa `<details>` correspondente aberta via `parent_comment_id`, sem misturar erros com o formulário principal.
- Cobertura completa na nova suíte Feature `CommentAndContactValidationTest` (22 testes / 208 asserções passando na suíte total).

---

## 2026-12-16 (Noite) — Tela Inicial Editorial & Grade de Destaques (`/`)

![Tela inicial do NerdFluxo 2.0 — Hero principal, destaques laterais em dark mode e navegação com Hub & Calls](screenshots/2026-12-16-nerdfluxo-home.png)

### Visual e experiência na prática
A home do **NerdFluxo 2.0** foi pensada com cara de portal editorial cinematográfico em dark mode: destaque principal à esquerda com navegação em carrossel, dois cards secundários à direita, tags de categoria em contraste alto e acesso direto no topo para o **Hub & Calls** ao vivo.

### Detalhe técnico
- No `HomeController`, o destaque principal (`is_home_main`) e os cards secundários (`is_featured` ordenados por `highlight_order`) contam com *fallback* automático para os artigos publicados mais recentes — garantindo que a grade nunca quebre nem fique vazia mesmo quando ninguém fixa uma matéria manualmente.
- As consultas já usam *eager loading* (`with(['author', 'category'])`) e contagem filtrada só de comentários aprovados (`withCount`), evitando consultas extras na montagem da página.

---

## 2026-12-16 — Hub de Comunidades Vértice (`/hub`)

![Hub de Comunidades NerdFluxo — interface em dark mode com comunidades ativas e criação de servidor](screenshots/2026-12-16-vertice-hub.png)

### O recurso na prática
No **Hub Vértice**, cada usuário acompanha as comunidades em que já participa separadas das salas disponíveis para explorar, pode pesquisar servidores por assunto e criar sua própria comunidade com canais padrão já configurados para texto, lousa e chamadas ao vivo.

### Detalhe técnico
- Cobertura de testes Feature com **PHPUnit 12** (`19 testes / 179 asserções`) garantindo proteção de rotas para visitantes, separação de comunidades ativas vs. disponíveis na view do Hub, entrada/saída de salas e redirecionamento seguro quando um slug não existe.
- Na criação de novos servidores (`POST /api/communities/create`), o backend já semeia os canais padrão, vincula o criador como administrador e deduplica o slug automaticamente (`clube-retro-dev` -> `clube-retro-dev-1`) para evitar colisões.
