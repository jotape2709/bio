# Ler antes de calcular · página de links

Página de links autoral do livro **Ler antes de calcular**, de João Pedro (jotape.exp).
O endereço desta página vai impresso no livro via QR code; os links internos podem mudar à vontade.

- Um único `index.html`, sem build: HTML + CSS + um pouco de JS.
- Identidade jotape.exp: fundo carvão, violeta e lilás, Latin Modern Roman e o quadrado de (a + b)².
- Motion design com [GSAP 3.15](https://gsap.com) (auto-hospedado), respeitando "reduzir movimento".

## Estrutura

```
index.html                 página completa (links e a promoção no topo do arquivo)
vercel.json                cache e cabeçalhos de segurança
assets/fonts/              Latin Modern Roman em WOFF2 (subconjuntos) + licença GUST
assets/vendor/             gsap-3.15.0.min.js
assets/img/                favicon.svg, apple-touch-icon.png, og.jpg, capa.webp
```

## Editar os links

Cada botão em `index.html` tem o endereço direto no `href` (sem depender de JavaScript,
para funcionar no navegador interno do Instagram). Para trocar um link, edite o `href`
do botão; o atributo `data-link` só identifica qual botão é qual:

| data-link   | Destino                                   |
|-------------|-------------------------------------------|
| whatsapp    | Comunidade no WhatsApp (onde fica o cupom). Sem utm: não altere o convite. |
| ebook       | Checkout do e-book na Hotmart             |
| fisico      | Livro físico na loja UICLAP               |
| capa, livro | Página do livro no site (capa e sumário)  |
| site        | Site jotape.exp (www.jotapeexp.com.br)    |
| materiais, materiais-todos | Página de materiais gratuitos do site |
| material-trigonometria, material-cinematica, material-formulas | PDFs gratuitos em destaque (link direto) |
| uiclap      | Perfil do autor na UICLAP                 |
| tiktok      | TikTok (@jotape.qed), seção "nas redes"   |
| youtube     | YouTube Shorts (@jotape-exp)              |
| instagram   | Instagram (@jotape.exp)                   |

Links com `data-track` (Hotmart, UICLAP e o site) ganham `utm_source`, `utm_medium`,
`utm_campaign=ler-antes`, `utm_content` (o data-link) e `ref`. A origem é `bio`,
salvo se a página foi aberta com `?ref=reddit` (ou `utm_source`) ou se o navegador
informar que a pessoa veio do Reddit, Instagram, X, TikTok, YouTube ou WhatsApp.
Para um post no Reddit em que o aplicativo não manda referrer, use
`https://ler-antes.vercel.app/?ref=reddit`.

## Promoção de fim de ano

O cupom do livro físico continua o mesmo de antes: de R$ 60 por R$ 40, e o código
só existe no grupo do WhatsApp. A faixa vale até 31/12/2026 e some sozinha depois
disso (o `<html>` recebe a classe `promo-ended` antes da pintura).

Edite só o objeto `JOTAPE_PROMO` no `<head>` de `index.html`:

- `endsAt` — instante final, com fuso `-03:00`
- `shelfPrice` — preço cheio na UICLAP
- `promoPrice` — preço com o cupom; `""` esconde o valor e mantém a faixa
- `ebookPrice` — PDF na Hotmart (fora da promoção)
- `couponCode` — deixe `""`. Não invente um código. Se um dia o código for público, escreva-o aqui.

O HTML repete esses textos para funcionar sem JavaScript. Se mudar um preço, mude o objeto e o texto marcado com `data-promo-*` / `data-price`.

A página do livro em `jotape-exp.vercel.app/livros` é outro repositório
(`jotape2709/jotape.exp`, em `lib/brand.ts`). O "até 29/10" de lá não se edita neste projeto.

## Publicar na Vercel

1. Em [vercel.com/new](https://vercel.com/new), importe este repositório.
2. **Project Name:** `ler-antes-de-calcular` (gera `https://ler-antes-de-calcular.vercel.app`).
3. **Framework Preset:** `Other`. Deixe Build Command e Output Directory vazios.
4. Deploy.

Se a Vercel não aceitar esse nome (ou você usar um domínio próprio), troque o endereço nas
**4 linhas marcadas** no `<head>` do `index.html` (`canonical`, `og:url`, `og:image`, `twitter:image`).
Sem isso, a prévia do link no WhatsApp fica sem imagem.

## QR code impresso: o endereço nunca pode mudar

- Gere o QR **depois** do primeiro deploy, a partir do endereço final, e teste-o em mais de um celular.
- O subdomínio `*.vercel.app` pertence ao projeto: não renomeie nem apague o projeto na Vercel.
  Um **domínio próprio** (ex.: `jotape.com.br`) é a opção mais segura a longo prazo, desde que renovado.
- Não use encurtadores de terceiros: se o serviço sair do ar, o QR impresso morre junto.
- Impressão: módulos escuros sobre fundo claro (QR invertido falha em alguns leitores),
  correção de erro M ou Q, pelo menos 2 cm de lado e margem branca de 4 módulos.

## Motion design

- **Entrada:** a figura se constrói como uma prova sem palavras (contorno → a² → 2ab → b²), com
  cada termo de (a + b)² = a² + 2ab + b² surgindo junto da peça. O título entra por linhas
  mascaradas, o lema é "escrito" da esquerda para a direita, a faixa, a capa, os botões e o sumário sobem em sequência.
- **Fundo:** um arco de círculo no canto e, no desktop, uma parábola baixa na página da esquerda. Some com "reduzir movimento".
- **Leitura da figura:** tocar no quadrado separa as peças e lê a identidade em voz alta, por escrito:
  cada trecho ("a ao quadrado", "dois a b"…) acende a peça e o termo correspondentes.
- Só `transform`, `opacity`, `clip-path` e `stroke-dashoffset` são animados (GPU, sem reflow).
- A entrada espera as fontes (até 0,9 s) para não trocar de fonte no meio da animação.
- **Robustez:** sem GSAP, a página aparece completa e o toque na figura continua funcionando.
  Com "reduzir movimento" ativo no sistema, tudo aparece sem animação.

## Desempenho e acessibilidade

Um único `index.html`, sem build e sem pedido a terceiros. A capa (`assets/img/capa.webp`) pesa cerca de 10 KB.

- Fontes e GSAP com cache de 1 ano (`immutable`).
  Se um dia trocar um arquivo em `assets/fonts` ou `assets/vendor`, **mude o nome do arquivo**
  (o cache longo manteria a versão antiga nos navegadores).
- Contraste dos textos acima de 4.5:1 sobre o carvão (o dourado da promoção fica em 9.6:1).
  Foco visível, botões com altura mínima de 66 px, link da promoção com 48 px,
  links externos com `rel="noopener"` e aviso "(abre em nova aba)" para leitores de tela.
- Há um link "Ir para os links" no topo, visível ao focar.

## Créditos e licenças

- Latin Modern Roman 2.005, GUST e-foundry, [GUST Font License](assets/fonts/GUST-FONT-LICENSE.txt).
  Os arquivos são subconjuntos sem alteração de desenho (veja `assets/fonts/README.txt`).
- GSAP 3.15.0, GreenSock, [licença padrão sem custo](https://gsap.com/standard-license).
- Conteúdo, textos e identidade visual: João Pedro, jotape.exp.
