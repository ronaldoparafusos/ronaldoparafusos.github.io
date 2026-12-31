# Site Ronaldo Parafusos: regras para TODAS as conversas

Várias conversas do Claude mexem neste repositório ao mesmo tempo (cadastro de lotes, layout, termos etc.).
Entre 11/11/2026 08:40 e 13:16, os commits "Lote 21", "Lote 22" e "Lote 23" publicaram uma cópia antiga do `index.html`
e apagaram mudanças feitas por outras conversas (cabeçalho, menu Categorias, aviso legal, edição em massa, novidades).
O dono pediu que isso não aconteça mais.

## REGRA SEM EXCEÇÃO: preços e dados internos da loja nunca ficam públicos (pedido do dono, 13/11/2026)

- **Nunca grave preços da loja** (à vista, a prazo, custo, margem, tabela de preços) em nada que seja público:
  página do site, JSON do `index.html`, tabela `site` do Supabase (é lida com a chave pública, qualquer um consegue baixar),
  este repositório do GitHub (público), arquivos em `img/`, `tmp/`, sitemap ou qualquer arquivo publicado.
  **Esconder na tela não basta**: o dado não pode existir onde um concorrente consiga ler. O campo `p` dos produtos fica sempre vazio.
- O mesmo vale para **informações essenciais/internas da loja** (custos, fornecedores e condições de compra, estoque em quantidade,
  dados de clientes, faturamento, senhas e acessos).
- Preços só existem no computador da loja (buscador de preços, pasta `C:\BuscadorPrecos`) ou em lugar privado.
- Integração futura com o sistema da loja (NorteSys): para o site só podem ir nome, código, código de barras, produtos novos/saídos de linha
  e, se o dono pedir, "disponível/em falta" **sem quantidade**.
- Se algum pedido parecer exigir publicar preço ou dado interno, **pare e pergunte ao dono antes**.

## Antes de publicar qualquer coisa

1. **Baixe a versão mais recente logo antes de editar:** `git fetch origin main && git reset --hard origin/main`.
   Nunca reaproveite um `index.html` guardado antes (na conversa, em /tmp ou em outra pasta).
2. **Lotes de produtos (desde 27/11/2026):** a lista fica em **`dados.json`** (não mais dentro do `index.html`).
   Troque só os produtos/dados em `dados.json`. Mantenha nos produtos os campos `ts`, `up`, `et` e a lista `del`.
   Aumente o `ver` (Date.now()) e rode `python3 ferramentas/paginas_google.py` (atualiza `boot.js` com o novo `ver`, as páginas e o sitemap).
   Não reescreva `app.js`/`app.css` num lote.
3. **Antes do commit, confira** que o `app.js` (o JavaScript do site, desde 27/11/2026) ainda contém:
   `function tvH`, `function catBar`, `function kcContact`, `function waFab`, `function legalFoot`,
   `function massPage`, `function rpMerge`, `function galEdH`, `function shrinkImg`, `function srDesc`, `function hrsH`, `function featFill`, `function brAuto`, `function novFit`, `function novSet`, `function bnPick`, `function rpFetchSite`, `function bnPicksH`, `function bnSwipe`, `function bnTick`, `function repOpen`, `function avOpen`, `function topLock`, `function bibFoot`, `function bibTick`, `function rpLib` (carregando `/sb-2.119.2.js`), `function pHref`, `function pathRt`, `function qtok`, `function dLoad`, `function faqSec`, `function cEntH`, `function ppInfo`, `function homeLite`, `function qsyn`, `function sgH`, `function bsLog`, `function bsOpen`, `function qDym`, `function qnum`, `function acH`, `function qpop`, `function bsSynH`, `function ofiSec`, `function qws`, `function qctx`, `function qrel`, `function qdfo`, `function finGet`, `function finPut`; o `app.css` contém `/* Rodapé organizado:`, `/* === Cabeçalho: Televendas` e `/* === Ajustes 27/11/2026`; e o `index.html` carrega `/boot.js` e `/app.js`.
   Se algum sumiu, você partiu de uma cópia antiga: pare e refaça a partir do passo 1.
4. Rode `git diff --stat` e confira que só mudou o que você pretendia.
5. Se o `git push` for recusado porque o repositório mudou, baixe de novo e reaplique só a sua mudança.

## Toda mudança gera uma regra (pedido do dono, 12/11/2026)

- **Cada alteração no site (função nova, mudança de layout, comportamento, arquivo novo) deve virar uma regra curta**
  aqui neste CLAUDE.md e/ou no doc do Projeto ("claude/regras-do-site.md", "claude/desempenho-do-site.md", "claude/backups-do-site.md"):
  o que foi feito, nome da função/arquivo, e o que não pode ser desfeito. Função nova importante entra na lista de conferência do passo 3.
- **Faça tudo otimizado e funcional:** código enxuto, sem duplicar funções, imagens leves, sem baixar dados à toa
  (a lista de produtos só é baixada do Supabase quando muda: `rpFetchSite`, ver "claude/desempenho-do-site.md"), testar no site publicado antes de avisar o dono.
- **Não abuse da memória:** registre só o essencial, em poucas linhas; detalhes ficam nos docs do Projeto e neste arquivo, não repetidos em vários lugares.
- Toda gravação na tabela `site` do Supabase precisa atualizar `updated_at` (senão os aparelhos continuam com a lista antiga).
- O backup diário (repositório privado `ronaldoparafusos/backups`) copia este repositório inteiro automaticamente; não precisa fazer nada, mas não quebre o site com arquivos enormes (limite do GitHub Pages: 1 GB).

## Fotos e vídeos (plano grátis)

- O dono pediu: **toda foto ou vídeo que ele mandar para adicionar ao site deve ser reduzido antes**, para não gastar o plano grátis
  (Supabase: 1 GB de arquivos e 5 GB de tráfego por mês; GitHub Pages: site até 1 GB).
- Fotos: no máximo 1600 px no lado maior, em WebP (qualidade ~80), de preferência abaixo de 300 KB. O painel já faz isso sozinho (`shrinkImg()`).
- Vídeos: o ideal é o dono postar no YouTube ou Instagram e colar o link em "Vídeo e sobre" (só carrega quando o cliente toca).
  Se for preciso hospedar o arquivo, comprima (720p, H.264, sem som se for de fundo, poucos MB) e nunca use autoplay de vídeo pesado.

## Horário e avaliação no Google

- O horário detalhado do rodapé vem da variável `HRS` no index.html (conferido no perfil do Google em 11/11/2026: seg a sex 7h-18h, sáb 7h-12h, dom fechado).
  Se o horário mudar, atualize `HRS` e o JSON-LD do `<head>`.
- O botão "Avaliar no Google" usa `GREV_DEF` = link oficial `search.google.com/local/writereview?placeid=ChIJfRbYfmhZJ5MR5rC_iRDb6g8` (Place ID da loja; abre direto a avaliação no celular e no computador). Se o dono colar outro link no campo de avaliação do painel (`S.s.grev`), vale o dele.

## Rolagem ao recarregar (12/11/2026)

- `history.scrollRestoration="manual"` + `scrollTo(0,0)` no carregamento: ao recarregar (inclusive puxando a tela no celular) o site começa do topo.
  Antes, o navegador devolvia a rolagem antes de a lista carregar e os Destaques apareciam cortados. Ao voltar para a página inicial, `route()` devolve a rolagem salva em `HOMEY`. Não remover.
- `topLock()` (12/11/2026): o Chrome do iPhone ignora o "manual" e devolve a rolagem antiga depois de carregar; nos primeiros segundos (4 s do início, e mais 2,5 s depois do `load` e da lista carregar: `topLock.renew()`), se a página rolar sozinha sem o cliente tocar, volta ao topo. Não remover. Como o CSS tem `scroll-behavior:smooth`, as voltas ao topo usam `toY()` (rolagem "instant"); não trocar por `scrollTo(0,0)`, que fica animado e é interrompido.

## Avisos de erro (12/11/2026)

- Cliente: "Encontrou algum erro neste produto?" (`repLink`, na página do produto) e "Reportar problema no site" (rodapé, `legalFoot`) abrem `repOpen(pid)`.
  Envia pela RPC `aviso_enviar` para a tabela `avisos` do Supabase (só texto; 5 por aparelho/dia, 60/dia no banco; resolvidos somem em 90 dias). Só admin lê (RLS com `admins`).
- Dono: botão "Avisos de erro (n)" no modo edição abre `avOpen()` (ver produto, marcar resolvido, apagar); `avCount()` usa a RPC pública `avisos_novos` (só o número).
- Uma tarefa programada diária consulta `avisos_novos` e avisa o dono no celular; ele liga o computador e libera a correção. **Não corrigir avisos sem a liberação do dono.**
- Termos: cláusula 13.4.1. Não remover essas funções.

## Domínio próprio (12/11/2026, pedido do dono)

- Endereço oficial: **https://ronaldoparafusos.com.br** (registrado no Registro.br, no CNPJ da loja). O antigo `ronaldoparafusos.github.io` redireciona sozinho.
- Arquivo `CNAME` na raiz com `ronaldoparafusos.com.br`: **nunca apagar nem alterar** (sem ele o site volta para o endereço antigo).
- DNS no Registro.br (modo avançado): 4 registros A (185.199.108.153, .109, .110, .111) e CNAME `www` → `ronaldoparafusos.github.io`. Não mexer.
- Domínio extra **ronaldoparafusos.com** (Hostinger, conta do dono, vence ~12/11/2027, renovação R$ 94,99): só redireciona (301) para https://ronaldoparafusos.com.br, configurado em hPanel → DNS → Redirecionamentos. Não precisa de nada neste repositório; não adicionar ao CNAME.
- Google Search Console: propriedade de domínio `ronaldoparafusos.com.br` verificada (12/11/2026) por registro TXT `google-site-verification=...` no DNS do Registro.br; sitemap enviado (129 páginas). Não apagar esse TXT.
- Search Console (conta ronaldoparafusos@gmail.com): "Mudança de endereço" de ronaldoparafusos.github.io para ronaldoparafusos.com.br confirmada em 13/11/2026. Não cancelar e não remover a propriedade antiga por pelo menos 180 dias.
- `termos.html` tem `<meta name="robots" content="noindex, follow">` e fica fora do `sitemap.xml` (pedido do dono, 25/11/2026: quem vem do Google tem que cair nos produtos, não nos termos). A página continua no ar (link no rodapé). Não tirar o noindex nem bloquear no robots.txt (o Google precisa ler o noindex).
- Links absolutos (canonical, og:url, og:image, JSON-LD, sitemap.xml, robots.txt, termos.html) usam o domínio novo. Ao criar página ou link absoluto novo, use `https://ronaldoparafusos.com.br`.

## Revisão de marcas, títulos e nomes populares (12/11/2026, Lotes 33-35)

- Marcas: "marcas" que eram nome de produto (Carburador, Retentor, Filtro Ar, Intercooler...) ficaram sem marca; Flach só fica em carregadores/eletrônicos (niples e válvulas de pé sem marca até o dono informar). Não voltar.
- Títulos: padrão "4,8 x 350 mm" (com espaço e unidade), polegadas "1.1/2"", acentos, sem marca repetida no fim. Abraçadeiras: nylon = "Abraçadeira de Nylon Preta 4,8 mm x 300 mm" (largura x comprimento) e a descrição explica em cm; rosca sem fim = "Abraçadeira Rosca Sem Fim 9 mm para 13 a 19 mm (1/2" a 3/4")".
- Descrição termina com "Também conhecido como: ..." (nomes do dia a dia para a busca achar, ex.: enforca-gato). Não repetir o que já está no nome/descrição.
- Lote que só corrige texto não pode virar "Novidade": usar `up` = up atual do Supabase + 1 nos itens alterados (o `rpMerge` só mantém o `up` do lote se for maior). Itens com `et` (editados no painel) não aceitam lote: corrigir direto na tabela `site` (SQL) e atualizar `updated_at`.

## Categoria "Caça e pesca" e itens retirados (12/11/2026)

- Categoria `cp` "Caça e pesca" (ícone `ICONS.peixe`): anzóis, linhas, molinetes, carretilhas, varas, iscas, viveiro e chapéu de pescador. Marcas conferidas (Albatroz = linha Kara/Sammy; Maruri; Taue; Pinnacle; Marine Sports). Categoria nova precisa ir também para `data->cats` da tabela `site` (o lote não leva categorias).
- O dono pediu para tirar do site: bebidas, higiene pessoal, combustíveis (diesel, gasolina, etanol, Arla), jet ski, camisetas, itens de escritório e informática, cadeiras, bicicletas, cooktop e fogão. Estão em `del` no Supabase; não recadastrar.

## Fotos das varas e linha Platinum (12/11/2026, Lotes 38-40)

- Na página do produto a galeria é `gal` inteira (a 1ª foto é a grande); `img` é a capa da lista. Ao trocar a foto principal, coloque a nova também como 1ª de `gal` e não repita a mesma foto em tamanhos diferentes (-p e -1).
- Fotos novas das varas (vara inteira à mostra, sem marca d'água de outra loja): `img/rp-<código>-v.webp` (800 px). Não voltar para as fotos com zoom só no rótulo nem para fotos de outro modelo (ex.: Kara 1802 em vara de 1,35 m).
- Linhas "Platinum" = Ottoni Platinum XT (monofilamento, 100 m; nº 30 = 0,30 mm), marca Ottoni.

## Celular, títulos, Google e logos das marcas (12/11/2026, Lotes 41-42)

- Celular (até 760 px): o botão de categorias mostra só o ☰ (texto "Categorias" fica escondido por CSS, `.kcbl`), e no lugar dos atalhos da barra azul aparece a logo com o nome (`.kclg`, usa `S.s.lg.hm` em fundo branco). A barra fica fixa ao rolar (header sticky). Não voltar.
- Botões "Ver todas as marcas" e "Ver todas as novidades" não mostram número. Títulos dos cartões em até 4 linhas (`.sc h3`), destaques 3.
- Google: favicon da loja (`favicon.ico`, `favicon-48/192/512.png`, `apple-touch-icon.png`) no lugar do emoji 🔩; JSON-LD `logo` = `favicon-512.png` e `WebSite` com o nome. Não apagar esses arquivos.
- Páginas para o Google: `categoria/<nome>/` e `marca/<nome>/` (HTML simples com a lista de produtos e links para `/#p-<id>`), geradas por `python3 ferramentas/paginas_google.py`, que também refaz o `sitemap.xml`. **Rodar de novo depois de cada lote** (nomes, categorias ou marcas novas).
- Desde 25/11/2026 (pedido do dono) essas páginas mostram **cartões com foto** (miniatura `-p`, `loading="lazy"`), nome, marca e "Ver detalhes", com o botão "Abrir no catálogo completo". Não voltar para a lista só de texto. Desde 26/11/2026 (pedido do dono) essas páginas **não redirecionam** sozinhas (o redirecionamento para `/#...` fazia o Google tratar como desvio para a página inicial e não indexar); o botão "Abrir no catálogo completo" leva à categoria/marca no site. Não voltar o redirecionamento.
- Logos das marcas: `img/logos/<slug>.webp` no campo `img` de `brands` do JSON (o `rpFetchSite` copia para as marcas do Supabase que estão sem logo). Marcas de nome duvidoso ficaram sem logo de propósito.
- Nomes: sem abreviações (AC = aço carbono, MA = rosca métrica, MB = rosca métrica fina, ET = enegrecido temperado, cód. = código, SOQ = soquete etc.) e com acentos. Produtos com nome igual levam "(referência X)" e, se a referência também for igual, "código" interno.

## Gratidão a Deus no rodapé (12/11/2026, pedido do dono: família religiosa)

- `bibFoot()` mostra no rodapé, antes do aviso legal, "Gratidão a Deus" e um versículo da lista `BIB` (8 versículos curtos sobre confiança, trabalho honesto e gratidão), trocando um por dia. CSS `.bibf`. Não remover; para trocar ou acrescentar versículos, editar só a lista `BIB`.
- `bibTick()` (19/11/2026, pedido do dono): no celular, os versículos da mesma lista `BIB` passam devagar ao lado da logo na barra azul (CSS `.kcvs`/`.kcvt`, animação `kcvm`; para ao tocar; parado para quem pede menos movimento). O tamanho da logo não muda. Não remover.
- **Regra do dono (família religiosa):** em todo trabalho maior (página ou seção nova, aplicativo, recurso diferente, grande alteração do site) e em toda mensagem de agradecimento, colocar o nome de Deus em algum lugar como forma de agradecimento (passagem bíblica, "Graças a Deus" ou similar), com discrição. Não precisa em pequenas correções.

## Segurança e páginas de produto (26/11/2026, pedido do dono)

- **Biblioteca do Supabase servida pelo próprio site:** `sb-2.119.2.js` (versão fixa, copiada do pacote oficial do npm). `admin.html` e o `rpLib()` do `index.html` usam `/sb-2.119.2.js`. Não voltar para o CDN `supabase-js@2` sem versão. Para atualizar: trocar o arquivo e o nome nos dois lugares.
- **CSP** por `<meta http-equiv="Content-Security-Policy">` logo depois do `<meta charset>` no `index.html` e no `admin.html`. Ela libera: Supabase (`*.supabase.co`), Google Fonts, vídeos do YouTube (nocookie) e do Instagram, e o Google Maps. **Ao incluir um serviço externo novo (script, iframe, fetch), acrescente o domínio na CSP**, senão ele é bloqueado. Não usar `eval`.
- **Supabase (feito pelo SQL editor):**
  - `orc_contagem`: anon só lê as colunas `pid` e `n`;
  - `orc_registrar`: aceita só ids válidos, no máximo 60 por chamada, 120 por aparelho (hash do IP, tabela `orc_limite`, guardado 7 dias) e 5.000 por dia no total;
  - bucket `fotos`: até 5 MB e só `image/*`;
  - **cadastro público de usuários DESLIGADO** no Auth.
  
  Não desfazer.
- **Páginas de produto:** `produto/<nome>-<id>/index.html`, uma por produto, **sem preço**, com nome, marca, código, fotos, descrição, ficha, link do catálogo (`/#p-<id>`) e WhatsApp. O CSS fica compartilhado em `produto/p.css`.
  - **Sem redirecionamento automático, de propósito:** redirecionar para `/#...` faria o Google tratar como desvio para a página inicial e não indexar o produto.
  - As páginas de categoria e marca agora apontam para as páginas de produto.
  - Tudo é gerado por `python3 ferramentas/paginas_google.py`, que usa a lista do Supabase (cai para o `index.html` se não conseguir) e refaz o `sitemap.xml`. **Rodar de novo depois de cada lote.**
- Fonte do Google carregada sem travar a tela (`rel="preload"` + `onload`, com `<noscript>`) desde 26/11/2026 (PageSpeed). Não voltar para `rel="stylesheet"` direto.
- JSON-LD da loja: `sameAs` com Instagram, Facebook e Google Maps, e `hasMap`.
- Termos 13.12: cita o limite contra robôs (hash do IP, 7 dias). Termos 13.7 não cita mais o jsDelivr (a biblioteca é servida pelo próprio site).

## Páginas automáticas e contato (26/11/2026, pedido do dono)

- `.github/workflows/paginas-google.yml` roda `ferramentas/paginas_google.py` todo dia (6h17) e a cada push que muda o `index.html` ou o gerador, e publica sozinho as páginas de produto, categoria, marca e contato. Só faz commit se alguma página mudou. Não apagar.
  Rodar o script na mão depois de um lote continua permitido (o workflow não atrapalha), mas já não é obrigatório.
  13/12/2026: o workflow falhava desde 12/12 porque a pasta `produtos` (páginas por tipo) faltava no `git add`; corrigido (com `--autostash`). Pasta nova gerada pelo script tem que entrar no `git add` do workflow.
- Página `contato/` (gerada pelo mesmo script): WhatsApp (63) 98451-4163, telefone (63) 3476-1955, e-mail, endereço, horário e redes, com JSON-LD e `contactPoint`, para o Google e a IA do Google mostrarem as formas de contato. Está no sitemap. Se telefone, endereço ou horário mudarem, atualizar no script, no JSON-LD do `index.html` e em `HRS`.
- O rodapé das páginas geradas tem link para o WhatsApp e para `/contato/`.

## Desempenho (27/11/2026, PageSpeed celular 76)

- Logos do topo em versão leve: `img/<hash>.webp` (600 px de largura) para os hashes de `S.s.lg` (h, hm, i, im), com `EXT` apontando para `webp`. Os PNG originais continuam em `img/` porque são usados nas artes (não apagar). Se trocar a logo no painel, gerar o `.webp` leve também.
- Logos das marcas (`img/logos/`) com no máximo 100 px de altura.
- `config.js` vai inline no `index.html` (não bloqueia mais a tela). O arquivo `config.js` continua existindo para `admin.html`; se trocar a chave, trocar nos dois lugares.
- **Ajustes pendentes:** lista no doc do Projeto "claude/ajustes-pendentes-site.md". Nenhuma conversa começa esses ajustes sozinha; ajustes e ideias novas que o dono aprovar vão para esse doc.

## Site em arquivos separados, endereços próprios e busca inteligente (27/11/2026, pedido do dono)

- Arquivos: `index.html` (só o `<head>` com SEO + `<div id="root">`), `app.js` (JavaScript), `app.css` (CSS), `dados.json` (lista de produtos dos lotes),
  `boot.js` (configurações, categorias, marcas, perguntas e o `ver`; **gerado** pelo `paginas_google.py`, não editar à mão). Sem preço em nenhum deles.
- O site lê a lista do Supabase (como antes); `dados.json` só é baixado se o Supabase falhar ou se o `ver` do `boot.js` for maior (lote novo), e aí o `rpMerge` junta como antes.
- **Endereços próprios** (o Google ignora o que vem depois do `#`): produto `/produto/<nome>-<id>/` (`pHref`), categoria `/categoria/<nome>/`, marca `/marca/<nome>/`.
  Links antigos `/#p-<id>`, `#cat-`, `#marca-` continuam funcionando e trocam sozinhos para o endereço novo (`route`, `hPath`, `pathRt`). Não voltar para links `#p-`.
- **Páginas geradas = o próprio site:** cada página tem o conteúdo escrito (título, foto grande, descrição, ficha, JSON-LD BreadcrumbList + WebPage com `primaryImageOfPage`,
  `max-image-preview:large`) e carrega `boot.js` + `app.js`, que montam o visual completo no mesmo endereço, **sem redirecionar**. Produto/categoria/marca levam um `<script id="pre">` com os itens daquela página **sem preço** (`safe()` no gerador).
- `<base href="/">` em todas as páginas (as imagens `img/...` e links funcionam em qualquer endereço). `404.html` é o próprio site (abre produto novo antes da página dele existir).
- Também gerados: `/perguntas-frequentes/` (texto em `ferramentas/faq.json`, JSON-LD FAQPage; bloco na página inicial `faqSec`), `/contato/` (mapa só ao tocar, `data-map`), `llms.txt`, `sitemap.xml` (data = última alteração do produto).
- Marcas com 3 ou mais produtos ganham página (`MIN_MARCA`). Títulos repetidos ganham "(código X)".
- **Busca inteligente** (`qm`, `qtok`, `qph`, `qlev`, `qsc`): ignora acentos e palavras de ligação, aceita escrita parecida (Blumenal = Blumenau, parafuzo, filips), erro de digitação, plural, "10mm" = "10 mm";
  ordena pelo mais parecido; se nada tiver todas as palavras, mostra "itens parecidos". Já procura em `bc` (código de barras) e `ref` quando esses campos existirem.
- Produto: "Clientes também procuram" (`simOf`), "Entrega grátis em Colinas", "Respondemos no WhatsApp em 2 a 10 minutos" e "Aberto/Fechado agora" (`ppInfo`). Carrinho: "Quero entrega"/"Vou retirar na loja" + endereço, vai na mensagem (`cEntH`, `CENT`).
- Pagamento em todo o site: cartão de crédito, cartão de débito, Pix e dinheiro.
- Contato, perguntas frequentes e 404 mostram, embaixo das informações, "Conheça nossos produtos" com marcas, categorias, mais vendidos e novidades (`homeLite()`), e o botão "Ver todos os produtos" (pedido do dono: cliente leigo não pode achar que não há produtos). Não tirar.

## Busca 2, oficina e IndexNow (27/11/2026, pedido do dono: atrair clientes)

- Dicionário `QSY` (nomes do dia a dia → catálogo: lixadeira, enforca gato, fita métrica, bomba d'água, capinadeira...), usado por `qtoks`/`qsyn`. Para acrescentar nomes, editar só `QSY` (sem acento, minúsculo).
- Caixa de busca: sugestões de categoria/marca no topo (`sgH`), "Não achou? Pergunte no WhatsApp" com o texto digitado (`waAskH`), sem microfone (o dono pediu para tirar em 28/11/2026: não é usual e não funciona bem em todos os aparelhos; não colocar de volta).
- Buscas sem resultado: só a palavra vai para a tabela `buscas` do Supabase pela RPC `busca_registrar` (1 vez por palavra por aparelho/dia, limite por hash do IP 7 dias, apaga em 180 dias; termos 13.4.2). Dono vê no modo edição, botão "Buscas sem resultado" (`bsOpen`). Tabelas `buscas` e `buscas_limite` + RPC `busca_registrar` criadas em 28/11/2026 (anon só chama a RPC; não lê nem grava direto; testado).
- Oficina: páginas `/servicos/conserto-de-motosserra/`, `conserto-de-rocadeira`, `conserto-de-motobomba`, `conserto-de-motor-estacionario`, `pecas-para-motosserra-e-rocadeira` (geradas, JSON-LD Service, sem prazo e sem preço) e a seção "Oficina: conserto e peças" na inicial (`ofiSec`, ícones SVG).
- IndexNow: chave no arquivo `4a818b9ce70e0a09f7150d258830d7d6.txt` (raiz, não apagar) e `ferramentas/indexnow.py`, chamado pelo workflow a cada atualização das páginas (avisa Bing e outros buscadores).

## Busca 3 e descrições (28/11/2026, pedido do dono)

- Quando a busca acha poucos itens (menos de 4), a caixa mostra "Produtos relacionados" (basta 1 palavra bater, `QPT=2`). A página de busca também cai para "1 palavra" se nada aparecer.
- "Você quis dizer: …?" (`qDym`, vocabulário dos nomes do catálogo): troca palavra inexistente pela mais parecida; aparece na caixa e no topo da página de busca.
- Descrições: `ferramentas/descricoes.py` trocou as descrições genéricas (repetidas em 5+ produtos) por texto de "para que serve" (regras `TIPOS`) + dados da ficha (marca, medida, material...) + o "Também conhecido como" que já existia. Sem inventar especificação; produtos com `et` não são mexidos; `up` = up do Supabase + 1 (não vira Novidade). Produto novo com descrição genérica: rodar o script de novo antes do gerador.

## Busca 4 e páginas por tipo (28/11/2026, pedido do dono)

- Medidas (`qn`, `qnum`): "6mm" = "6 mm" = "M6" = "6,0"; 1/4" = 1/4'' = "1/4 pol" = "1/4 polegada"; "1 1/2" = "1.1/2"; "5/16 x 2" acha 5/16" x 2". Medida exata aparece primeiro; medidas que contêm o número ("1/4" → também 1.1/4"; "6 mm" → também 16 mm) aparecem depois (pedido do dono 28/11: "inteligente para tudo"). O cliente pode escrever 1 1/4, 1.1/4, 1,1,4, 1.1.4, 1-1/4 ou "1 e 1/4": tudo vira a mesma medida. Não desfazer.
- Sugestões enquanto digita (`acH`/`acList`): começo dos nomes do catálogo ("abra" → "Abraçadeira de nylon"); tocou, abre a busca.
- Mais procurados primeiro (`qpop`, pedidos de orçamento `ORC`) no desempate.
- Sinônimos pelo painel: "Buscas sem resultado" → "Criar sinônimo"/"Novo sinônimo" (`bsSynH`, `bsSynSave`), gravados em `S.s.syn` na tabela `site`; valem na hora.
- Páginas por tipo de produto `/produtos/<tipo>/` ("Porcas em Colinas do Tocantins", parafusos, brocas, abraçadeiras... 52 páginas, lista `TIPOS_PG` no gerador), ligadas em todas as páginas geradas, no sitemap e no llms.txt. Para criar outra: acrescentar em `TIPOS_PG`.
- Página inicial tem H1 escondido para leitores e Google (`.sro`).

## Busca 5: entender o que o cliente quis dizer (13/12/2026, pedido do dono)

- Exemplo do dono: "rodinha com parafuso" mostrava só parafusos; agora mostra primeiro os **rodízios com espiga** (pino), depois os outros rodízios e rodas.
- `qws`: palavra inteira vale mais que pedaço; pedaço no meio de outra palavra ("cadeira" em "abraçadeira", "pneu" em "pneumática") só conta se a palavra não existir inteira em nenhum produto (`qok`/`qdfo`). Erro de digitação e medidas continuam valendo como antes.
- Masculino/feminino (sextavado = sextavada, palavras de 6+ letras) e diminutivo (`qdim`: rodinha = roda, parafusinho = parafuso).
- `QFAM`: famílias (rodinha → rodízio, roda; cola = adesivo...). `QCTX` (`qctx`): palavra que muda de sentido conforme o produto (com roda/rodízio: parafuso/pino = espiga, chapa/base = placa, trava = freio; com broca: parede = vídea; com chave: boca = fixa/combinada...).
- Peso pela raridade (`qdf`): palavra rara ("rodinha") vale mais que palavra comum ("parafuso"); a 1ª palavra vale 1,5x.
- `QREL` (`qrel`): o que costuma ir junto (roda → pneu, rolamento; parafuso → porca, arruela, com a mesma medida primeiro). A página de busca mostra "Produtos relacionados" quando acha menos de 24; a caixa mostra quando acha menos de 6.
- Para acrescentar: famílias em `QFAM`, sentidos em `QCTX`, relacionados em `QREL` (sem acento, minúsculo). Não voltar a contar pedaço de palavra como palavra inteira.

## Novidades com entrada grande sem foto (13/12/2026)

- Em 12/12 o Conector mandou 574 produtos do sistema sem foto; eles ocuparam os 500 "mais novos" e a seção Novidades (só com foto, mínimo 4) sumiu. `novSet` agora soma também os 120 mais novos com foto (`NOV_FOTO`). Não tirar.
- Pedido do dono (13/12): Novidades (seção e página) mostra **só produtos com foto** (`novList` e o filtro `F.nw`); quando um produto novo ganhar foto, entra sozinho. Não mostrar os sem foto.
- `.contact .egr` com cor verde escura: o `.contact p` deixava "Entrega grátis em Colinas do Tocantins" claro no fundo verde-claro (não dava para ler).

## Marcas e categorias compactas (15/12/2026, pedido do dono)

- Sem o botão amarelo "Ver todas as marcas" (`brHome`); fica só o "Ver todas" pequeno, no canto do título, como nas categorias. Seção de categorias com classe `hcats`; CSS no fim do `app.css` (bloco "15/12/2026"): blocos menores para os produtos aparecerem quase na primeira tela. Não voltar o botão grande.

## Fotos e nomes dos produtos sem foto (15/12/2026, pedido do dono)

- Lotes feitos pela conversa do site: foto conferida do modelo exato (peças iguais que só mudam medida usam a mesma foto), nome por extenso, marca pelo nome, categoria, descrição curta e ficha (`s` = `cmp`, usada no Comparar). Fotos `img/rp-<código>-1/-2.webp` (900 px) e `-p.webp` (400 px). Publicado por `dados.json` (lote, `ver` novo, `up` = agora).
- Conferência de 15/12/2026: 56 produtos com descrição de outro produto corrigidos (ex.: botão Stihl com texto de calçado, martelete com texto de martelo, anéis de pistão com texto de anel trava) e 586 descrições genéricas ("Item para casa e manutenção.") trocadas por texto de "para que serve", com categoria certa. Produtos ainda sem foto e os que faltam conferir: doc do Projeto "claude/fotos-produtos-pendentes.md".
- O nome (`n`) **não termina com a marca**: o site já mostra a marca ao lado do título (`nmH`), senão aparece "Brasilux Brasilux". Marca no meio, junto do modelo, pode (ex.: "Bosch GSB 18V-EC").

## Abertura rápida do site (31/12/2026, pedido do dono)

- Antes: ao abrir ronaldoparafusos.com.br aparecia uma página pela metade (banner padrão, sem marcas e só "Todos os produtos") e, 1 a 3 s depois, a página certa.
- Agora: a lista final fica guardada no aparelho (`finGet`/`finPut`, CacheStorage `rp-final-v1`, chave = `updated_at` do Supabase + `ver` do `boot.js`). Da 2ª visita em diante a página certa aparece na hora; só baixa de novo quando algo mudou. Na 1ª visita aparece "Carregando produtos…" (`.ldgx`) em vez da página pela metade. Quem está logado (admin) não usa a lista guardada.
- `rpLoad` não mexe mais no `S` enquanto carrega (usa `BOOT` e `L`). Não desfazer.
- Dica: enquanto o `ver` dos lotes for maior que o do Supabase, cada 1ª visita baixa também o `dados.json` (~4,7 MB). Basta o dono entrar logado no site uma vez depois dos lotes (o `rpAdmin` grava a lista juntada no Supabase).

## Endereços antigos, velocidade e busca no endereço (31/12/2026, pedido do dono)

- **Endereços antigos de produto:** quando o nome muda, o endereço `/produto/<nome>-<id>/` muda e o antigo dava 404 no Google (Search Console, 13 páginas).
  `ferramentas/enderecos_antigos.json` guarda todos os endereços que já existiram; o gerador cria no antigo uma página curta que leva ao atual
  (canonical + meta refresh 0 + `location.replace`, fora do sitemap). Está no `git add` do workflow. Não apagar o arquivo.
- **1ª visita mais rápida:** o gerador grava no `boot.js` o `sbv` (ver do Supabase); se `ver` > `sbv`, o `rpLoad` baixa o `dados.json` junto (`rpDL`), e o `rpFetchSite` baixa a lista junto com a data quando o aparelho não tem nada guardado.
- **Busca mais leve:** texto de cada produto guardado (`QHX`), fonética por palavra (`QPW`) e frase da busca (`QSQ`). Resultados iguais aos de antes (testado).
- **Busca no endereço:** `#busca=palavra` (recarregar, voltar e compartilhar mantêm a busca). `RTH` aceita `busca=`.

## Estatísticas do site no painel do servidor (28/11/2026, pedido do dono)

- `app.js`: `stEv`/`stEnv`/`stVisita`/`stRoute`/`stBusca` + um ouvinte de cliques em links somam contagens anônimas por dia pela RPC `site_registrar`:
  visita (1 por aparelho/dia), origem, aparelho, produto/categoria/marca aberto (1 por dia), busca feita (só a palavra; nada com 7+ números),
  cliques no WhatsApp (orçamento lista, orçamento produto, botão flutuante, outro), telefone, mapa, Instagram, Facebook, e-mail, orçamentos e itens pedidos.
  Quem está logado (`canEdit`) não conta. Chamadas: `stRoute()` no fim do `route()`, `stBusca()` na caixa de busca e na página de busca. Não remover.
- Supabase (SQL do dono, arquivo `supabase-estatisticas-do-site.sql` do Conector 2.0.4): tabelas `site_dia` (só admin lê) e `site_limite` (hash do IP, 7 dias),
  RPC `site_registrar` (lista fixa de tipos, 30 por chamada, 400 por aparelho/dia, 100 mil/dia) e `site_resumo(dias)` (só admin; o painel do servidor usa).
  Nunca guarda preço, nome, telefone ou IP. Termos 13.4.3. Ao criar evento novo, acrescentar o tipo na lista da RPC (senão o banco ignora).

## Arrastar para voltar no celular (28/11/2026, pedido do dono)

- Nas telas internas (produto, categoria, busca...), arrastar o dedo da esquerda para a direita volta para a tela anterior (seta azul que fica amarela ao soltar). Se o cliente chegou direto (ex.: Google), vai para a página inicial.
- Não começa a menos de 28 px da beirada (o "voltar" do próprio iPhone/Android fica livre), nem em listas que rolam para o lado, banner, campo de texto ou janela aberta. Telas acima de 900 px não usam.
- `NAVI` (posição no histórico, guardada no `history.state` por `pushState`/`replaceState`) e `html,body{overscroll-behavior-x:none}` (evita voltar duas vezes). Testado com toque simulado. Não remover.

## Excluir produto e marca pelo painel (29/11/2026, pedido do dono)

- O botão "Publicar" dava erro desde 27/11 (a função antiga `build()` montava o index.html antigo). `build()` foi retirada; `pub()` grava direto no Supabase (`art.publish()`). Não voltar.
- Excluir marca (menu da marca → "Excluir marca", `delBrand`): tira da lista, deixa os produtos dela sem marca (`et`) e guarda o nome em `S.delB` para a marca não voltar pelo `boot.js` nem por lote (merges do `rpLoad` e o gerador respeitam `delB`). Depois tocar em Publicar.
- Removidos a pedido do dono (29/11): produtos r008260, r008261, r008262, r008263 (marca Lavor) e a marca Lavor (`del`/`delB` no Supabase e no `dados.json`).

## Nome da loja no masculino (27/11/2026, pedido do dono)

- Escrever sempre **"o Ronaldo Parafusos"**: do, no, pelo, ao Ronaldo Parafusos (nunca "a/da/na/pela Ronaldo Parafusos"), em site, termos, páginas geradas, artes, posts e mensagens. Só a razão social fica "Ronaldo Parafusos Ltda ME".
- No que é feito para o dono, usar ícones desenhados (SVG) no lugar de emojis (ex.: carrinho "Quero entrega"/"Vou retirar na loja"). Emojis só dentro do texto da mensagem do WhatsApp.

## Facebook com endereço novo (27/12/2026, pedido do dono)

- A página do Facebook agora é **https://www.facebook.com/ronaldoparafusos.com.br/** (a antiga `RONALDOPARAFUSOS2017` não abre mais; conferido no Meta Business Suite, página id 107960741071125).
- Trocado no JSON-LD (`sameAs`), `dados.json`, gerador e páginas geradas. `fbNovo()` no `app.js` e o gerador trocam o link antigo se ele ainda estiver salvo no Supabase (`f.fb`). Quando o dono corrigir no painel (Rodapé > Link do Facebook > Publicar), essas trocas continuam inofensivas. Não voltar o link antigo.

## Nunca apague nem altere sem pedido do dono

`google1c91dc630ad29760.html`, `CNAME`, `sitemap.xml`, `robots.txt`, `termos.html`, `CLAUDE.md`, as tags de SEO do `<head>`
e a imagem `img/og-ronaldo-parafusos-v5.jpg`.

## Avise o dono

Depois de publicar, diga em uma linha o que mudou. Os detalhes de cada recurso estão no documento
"claude/regras-do-site.md" do Projeto "site loja" no claude.ai.
