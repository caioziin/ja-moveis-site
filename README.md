# J.A. Móveis Planejados — Site institucional

Landing page de página única da J.A. Móveis Planejados, marcenaria de móveis sob medida em Cabedelo/PB. O objetivo do site é qualificar quem procura orçamento antes de a conversa chegar ao WhatsApp, reduzindo o vai-e-vem de perguntas básicas e encurtando o caminho até o agendamento da visita de medição.

**Produção:** https://jamoveisplanejado.com.br

---

## Sumário

- [Visão geral](#visão-geral)
- [Stack](#stack)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como o formulário funciona](#como-o-formulário-funciona)
- [Executando localmente](#executando-localmente)
- [Deploy](#deploy)
- [Manutenção](#manutenção)
- [SEO](#seo)
- [Design system](#design-system)
- [Acessibilidade e performance](#acessibilidade-e-performance)
- [Roadmap](#roadmap)
- [Direitos autorais](#direitos-autorais)

---

## Visão geral

O site é composto por estas seções, em fluxo único:

| # | Seção | Função |
|---|-------|--------|
| 1 | Abertura 3D | Cozinha, quarto e home office que se montam conforme a rolagem, com a proposta de valor e as etapas do processo |
| 2 | Números | 10+ anos, 100% MDF, sob medida |
| 3 | Sobre | Credibilidade e desenho técnico animado |
| 4 | Serviços | Quatro ambientes; cada card alimenta o formulário |
| 5 | Processo | As cinco etapas, do contato à montagem |
| 6 | Portfólio | Fotos de projetos entregues, com visualização em tela cheia |
| 7 | Depoimentos | Prova social |
| 8 | Garantia e dúvidas | Cartão de garantia e perguntas frequentes |
| 9 | Orçamento | Formulário de qualificação em quatro perguntas |
| 10 | Rodapé | Contatos e navegação |

Elementos fixos: cabeçalho com a marca, botão flutuante do WhatsApp e barra de progresso em formato de trena, que aparece quando o formulário entra na tela.

---

## Stack

- **HTML, CSS e JavaScript puros.** Sem framework, sem build, sem dependências instaladas.
- **Um único `index.html`** com estilos e scripts inline. Imagens ficam em arquivos separados (`assets/` e `portfolio/`).
- **three.js r128**, carregado do cdnjs, para a abertura 3D. Toda a cena é desenhada em código, sem modelos 3D externos. Sem WebGL, a página mostra só o texto de abertura e segue normalmente.
- **Fontes:** Cormorant Garamond (títulos), Montserrat (marca), Inter (texto) e JetBrains Mono (rótulos técnicos), carregadas do Google Fonts.
- **Hospedagem:** Vercel, como site estático.

A escolha por zero build é deliberada: o site é institucional e muda pouco, então não há etapa de build para quebrar o deploy, e dá para editar direto pelo navegador do GitHub, inclusive pelo celular.

---

## Estrutura do repositório

```
.
├── index.html          # página completa (estilos e scripts inline)
├── assets/
│   ├── monograma.png         # logo do cabeçalho, favicon e ícone do iPhone
│   ├── monograma-grande.png  # logo do fim da abertura 3D
│   └── logo-rodape.png       # logo completa do rodapé
├── portfolio/          # fotos da seção Portfólio
├── favicon.ico
├── robots.txt
├── sitemap.xml
├── vercel.json         # redireciona o endereço .vercel.app para o domínio próprio
└── README.md
```

Referência das principais âncoras internas do `index.html`:

| ID | Seção |
|----|-------|
| `topo` | Início da página |
| `servicos` | Serviços |
| `processo` | Processo |
| `portfolio` | Portfólio |
| `depoimentos` | Depoimentos |
| `duvidas` | Garantia e dúvidas |
| `orcamento` | Formulário |

A navegação interna usa `<button data-goto="id">`, não links `<a href="#id">`. Isso evita que visualizadores embutidos e webviews interceptem o clique e tentem abrir o endereço em vez de rolar a página.

---

## Como o formulário funciona

O formulário não envia dados para nenhum servidor. Ele monta uma mensagem de texto e abre o WhatsApp já preenchido.

**Campos coletados**

| Campo | Tipo | Obrigatório |
|-------|------|-------------|
| Ambientes | múltipla escolha | sim |
| Situação do imóvel | escolha única | sim |
| Prazo de instalação | escolha única | sim |
| Nome | texto | sim |
| Bairro e cidade | texto | sim |
| Detalhes | texto livre | não |

**Mensagem gerada**

```
*Solicitação de orçamento — site J.A. Móveis*

Nome: Ana Paula
Local: Intermares, Cabedelo
Ambientes: Cozinha, Home office
Imóvel: Em obra / reforma
Prazo: 1 a 3 meses
Detalhes: cozinha em L, uns 3 metros de armário

Podemos agendar a visita de medição?
```

O texto é codificado com `encodeURIComponent` e anexado a `https://wa.me/<numero>?text=`. O botão de envio fica desabilitado até os cinco campos obrigatórios estarem preenchidos, e a barra inferior indica o que ainda falta.

**Detalhe de UX:** clicar em um card de serviço, ou em "Quero um projeto assim" numa foto do portfólio, marca o ambiente correspondente, exibe uma confirmação e rola direto para o formulário.

---

## Executando localmente

Abrir o `index.html` direto funciona, mas o ideal é usar um servidor local, para que as imagens e o three.js carreguem como no site publicado:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`. Para testar em outros aparelhos da mesma rede, use o IP do computador no lugar de `localhost`.

---

## Deploy

O projeto está conectado ao Vercel. Todo commit na branch `main` publica automaticamente em produção, em cerca de um minuto.

**Configuração no Vercel**

| Opção | Valor |
|-------|-------|
| Framework Preset | Other |
| Build Command | *(vazio)* |
| Output Directory | *(vazio)* |
| Install Command | *(vazio)* |

**Domínio:** `jamoveisplanejado.com.br` é o endereço principal; `www` e `http` já redirecionam para ele. O `vercel.json` faz o mesmo com `ja-moveis-planejados.vercel.app`, para o Google não indexar duas cópias do site.

**Editando pelo navegador ou celular**

1. Abra o `index.html` no GitHub
2. Toque no ícone de lápis
3. Faça a alteração
4. Commit changes

O Vercel detecta o commit e republica sozinho.

---

## Manutenção

### Trocar o número do WhatsApp

O número aparece **8 vezes** no `index.html`: na variável `FONE` do formulário e em sete links (cabeçalho, final da abertura 3D, "Começar pela etapa 1", "Pergunte no WhatsApp" do FAQ, "Fale direto no WhatsApp", rodapé e botão flutuante). Use "substituir tudo" do editor (no GitHub, aperte `.` no repositório para abrir o editor completo) trocando `5583988320978` pelo número novo, no formato 55 + DDD + número, só dígitos.

Depois, atualize também o `telephone` no bloco JSON-LD do `<head>` e o número exibido no rodapé, `(83) 98832-0978`.

### Alterar as cores

Todas as cores estão em variáveis no início do `<style>`:

```css
:root{
  --deep:#0A272E;      /* fundo principal (verde petróleo) */
  --deep-2:#0E343C;    /* fundo de blocos */
  --gold:#D9B45E;      /* dourado da marca */
  --paper:#F3EFE6;     /* texto claro */
  --muted:#93A9AE;     /* texto secundário */
  --wa:#25D366;        /* verde WhatsApp */
}
```

Trocar `--deep` e `--gold` muda a identidade da página inteira. A cena 3D tem as próprias cores no script (`BG` e `GOLD`).

### Adicionar ou remover ambientes do formulário

Cada opção é um `<button class="chip">` dentro de `<div class="chips" id="ambientes">`. O texto visível do botão é o que aparece na mensagem do WhatsApp — copie a estrutura de um item existente, incluindo o `<span class="tick">`.

Para que um card de serviço alimente o formulário, o atributo `data-ambiente` do card precisa ser idêntico ao texto do chip correspondente. O mesmo vale para o `data-amb` das fotos do portfólio.

### Adicionar fotos ao portfólio

1. Salve a foto em `portfolio/`, de preferência em JPG com até ~1200 px de largura.
2. Duplique um `<button class="pf-card">` dentro de `#pfGrid` e troque `data-full`, `src`, `width`/`height` (tamanho real da foto), `alt`, título, descrição e `data-amb`.

O visualizador em tela cheia e o contador se ajustam sozinhos.

### Atualizar depoimentos

Os depoimentos são avaliações reais do Perfil da Empresa no Google. Cada um é um `<article class="quote">` na seção `#depoimentos`: o texto fica no `<p>` e o nome no `<strong>`, com primeiro nome e iniciais. Ao trocar, copie o texto do Google sem mudar as palavras, só acertando acentos e espaços.

A nota geral (`<p class="g-score">`) está escrita à mão: **4,6 com 28 avaliações** em dezembro de 2026. Atualize quando o número mudar no Google. Se a nota mudar, ajuste também o preenchimento das estrelas em `.g-stars`: `92%` corresponde a 4,6 de 5 (nota ÷ 5).

O layout mostra 3 depoimentos lado a lado no desktop. Para 6, duplique os blocos e o layout se ajusta.

### Atualizar endereço, e-mail e CNPJ

Os dados da empresa aparecem em dois lugares do `index.html`:

1. **Rodapé** — e-mail e endereço na coluna "Contato", o mapa logo abaixo (`<div class="foot-map">`) e a razão social com o CNPJ na última linha.
2. **Bloco JSON-LD no `<head>`** — campos `legalName`, `taxID`, `email`, `address` e `hasMap`, que o Google lê.

Se o endereço mudar, troque também o endereço dentro do `src` do mapa e do link do Google Maps.

O botão "Ver avaliações no Google", abaixo dos depoimentos, aponta para o link de compartilhamento do Perfil da Empresa no Google.

### Editar a garantia e o FAQ

Ficam na seção `#duvidas`. O cartão de garantia é o `<div class="warranty">`: troque o número em `<strong>` e o texto logo abaixo. Se a garantia mudar, atualize também a resposta "Como funciona a garantia?".

Cada pergunta do FAQ é um bloco `<details>`: a pergunta fica no `<h3>` e a resposta no `<p class="ans">`. Duplique um bloco inteiro para adicionar uma pergunta, ou apague para remover.

Respostas atuais que dependem de informação da empresa: garantia de 1 ano, prazo de 15 a 30 dias após aprovar o projeto, pagamento por Pix, dinheiro, cartão parcelado ou entrada + parcelas, e atendimento em Cabedelo e João Pessoa.

### Trocar as imagens da marca

Substitua os arquivos em `assets/` mantendo os nomes. Se as proporções mudarem, atualize os atributos `width` e `height` das tags `<img>` correspondentes. O `favicon.ico` é uma cópia do `monograma.png` e também precisa ser regerado.

---

## SEO

- **Palavras-chave principais:** "móveis planejados" + "Cabedelo" e "João Pessoa". Estão no `<title>`, no `<h1>` (a linha pequena dourada acima do slogan, "Móveis planejados em Cabedelo e João Pessoa") e nos subtítulos de Serviços e Portfólio. O slogan "Móveis que contam a história do seu lar" é um `<p class="cap-title">`, só visual. Termos secundários: "marcenaria", "cozinha planejada", "guarda-roupa planejado", "sob medida".
- `<title>`, `description` e Open Graph completos. A imagem de compartilhamento (`og:image`) é `portfolio/cozinha.jpg`: é ela que aparece quando o link é enviado no WhatsApp ou no Instagram.
- `<link rel="canonical">` apontando para o domínio próprio.
- Dados estruturados `HomeAndConstructionBusiness` (JSON-LD) com nome, telefone, cidade, área atendida e Instagram.
- `robots.txt` e `sitemap.xml`. Ao mudar o conteúdo, atualize o `<lastmod>` do sitemap.

Para acompanhar a indexação, cadastre o domínio no [Google Search Console](https://search.google.com/search-console) e envie o sitemap. Vale também criar ou atualizar o Perfil da Empresa no Google com o link do site.

---

## Design system

**Cores** — verde petróleo `#0A272E` e dourado `#D9B45E`, extraídos da identidade visual da marca.

**Tipografia**

| Papel | Fonte | Uso |
|-------|-------|-----|
| Títulos | Cormorant Garamond | Chamadas e números de destaque |
| Marca | Montserrat | Nome no cabeçalho, em caixa alta com tracking largo |
| Corpo | Inter | Parágrafos, botões e formulário |
| Técnica | JetBrains Mono | Rótulos, numeração e legendas |

**Elemento de assinatura** — a trena. Aparece na barra de progresso do formulário, na linha do tempo da abertura 3D e nas marcas douradas acima dos números. É uma referência direta à medição sob medida, que é o núcleo do serviço.

**Motion** — na abertura, os móveis se montam peça por peça conforme a rolagem, com cotas de medição e luzes que acendem no fim; o desenho técnico da seção Sobre se traça ao carregar; a barra de progresso desliza a cada resposta. Com `prefers-reduced-motion`, as animações são desativadas.

---

## Acessibilidade e performance

- Estados de foco visíveis em todos os controles interativos
- Chips implementados como botões com `aria-pressed`, navegáveis por teclado
- `aria-live` nas confirmações de seleção
- Visualizador de fotos com foco preso, Esc para fechar e setas para navegar
- Áreas de toque com no mínimo 44 px de altura
- Contraste conferido para texto sobre o fundo escuro
- Preferência de movimento reduzido respeitada
- Fotos do portfólio com `loading="lazy"` e dimensões declaradas
- Logos em arquivos separados, que o navegador guarda em cache
- Chamadas externas: Google Fonts (com `preconnect`) e three.js no cdnjs

---

## Roadmap

- [x] Galeria com fotos reais dos projetos entregues
- [x] Domínio próprio
- [ ] Link de agendamento na etapa 2, para o cliente escolher o horário da visita
- [ ] Depoimentos com foto do ambiente
- [ ] Registro de eventos de conversão (envios do formulário)
- [ ] Nota de LGPD no rodapé sobre o uso dos dados do formulário
- [ ] Versões menores (WebP) das fotos do portfólio para as miniaturas

---

## Direitos autorais

© 2026 J.A. Móveis Planejados. Todos os direitos reservados.

Este repositório contém código, conteúdo e identidade visual proprietários da J.A. Móveis Planejados. É vedada a reprodução, distribuição ou uso, total ou parcial, do código, do layout, dos textos, da marca e da logotipo sem autorização expressa e por escrito do titular.

Não é software livre e não está licenciado para reutilização.

---

**J.A. Móveis Planejados** · Joseph A de Oliveira LTDA · CNPJ 24.361.298/0001-23
Rua Honório Patrício dos Santos, 56 – Recanto do Poço, Cabedelo/PB – CEP 58105-084
WhatsApp (83) 98832-0978 · japlanejadosmoveis@gmail.com · [@jamoveisplanejado10](https://www.instagram.com/jamoveisplanejado10/)
