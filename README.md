# V1 Marketing | Site institucional

Site estático da V1 Marketing, agência de gestão de tráfego pago (Meta Ads e Google Ads).
Instagram: https://www.instagram.com/conexao.v1/

## Estrutura

- `index.html`: o site inteiro (HTML, CSS e JS em um arquivo). Fontes: Unbounded e Inter (Google Fonts).
- `img/`: imagens do site (foto da seção "Para quem é a V1?", logotipo oficial).
- `favicon.svg`: ícone baseado no símbolo V1.
- `og-image.png`: imagem de compartilhamento (1200x630).
- `design/`: fonte da og-image e briefing do projeto. Não é publicado (ver `.vercelignore`).

## Configuração

No fim do `index.html`, dentro do `<script>`, edite o objeto `CONFIG`:

- `whatsapp`: número comercial com DDI + DDD, só dígitos (ex.: 5563900000000).
- `mensagem`: mensagem pré-preenchida no WhatsApp.
- `fotoParaQuem`: caminho de uma foto real em `img/` (ex.: `img/empresas.jpg`).

Quando houver domínio próprio, adicione no `<head>`:
`<link rel="canonical" href="https://SEUDOMINIO/">` e `<meta property="og:url" content="https://SEUDOMINIO/">`,
e troque `/og-image.png` pelo endereço completo nas tags `og:image` e `twitter:image`.

## Publicação

Site estático, sem build. Na Vercel use o preset "Other".
Com o repositório conectado, cada push na branch principal publica automaticamente.

## Regras de conteúdo

- Não inventar números, resultados, clientes, depoimentos ou publicações.
- Sem promessas de faturamento ou resultado garantido.
- Gráficos são ilustrativos e não mostram valores.
- Sem emojis como elemento de design e sem imagens de pessoas geradas por IA.
- Português do Brasil, linguagem direta, sem travessão.
