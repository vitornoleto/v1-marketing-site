# Briefing para o Claude Code | Site V1 Marketing

Cole este texto no Claude Code, dentro de uma pasta que contenha o arquivo `index.html` do site.

---

Você vai continuar o desenvolvimento e publicar o site institucional da **V1 Marketing**, agência de gestão de tráfego pago (Meta Ads e Google Ads). Instagram oficial: https://www.instagram.com/conexao.v1/

## O que já existe

O arquivo `index.html` nesta pasta é o site completo, em um único arquivo (HTML + CSS + JS, sem dependências além das fontes Google: Unbounded e Inter). Já está pronto e testado em desktop e celular.

Seções, em ordem:
1. Hero com anúncio patrocinado em 3D, indicadores de campanha flutuando e rede de partículas no fundo
2. Faixa rolando com canais e termos de tráfego
3. Quem somos
4. Do anúncio ao cliente (funil em 4 etapas)
5. O que fazemos (5 serviços em cards)
6. Nosso diferencial (4 pilares + painel ilustrativo estilo gerenciador de anúncios)
7. Métricas que acompanhamos (CPM, CTR, CPC, Frequência, CPL, Conversão, CPA, ROAS)
8. Nosso processo (5 etapas em linha do tempo)
9. Para quem é a V1
10. Instagram (mockup de celular com link para o perfil)
11. Conversão (CTA para WhatsApp)
12. Rodapé

Identidade: preto profundo, azul elétrico #2f6bff, branco. SEO básico, Open Graph e JSON-LD já configurados.

## Regras que devem continuar valendo

- Não inventar números, resultados, clientes, depoimentos ou publicações do Instagram.
- Não colocar promessas de faturamento ou resultado garantido.
- Gráficos do site são ilustrativos e não mostram valores.
- Não usar emojis como elemento de design nem imagens de pessoas geradas por IA.
- Textos em português do Brasil, linguagem direta, sem travessão.

## Configuração pendente

No final do arquivo, dentro do `<script>`, existe o objeto `CONFIG`:

```js
const CONFIG = {
  whatsapp: "",        // número com DDI + DDD, só dígitos. Ex.: 55639XXXXXXXX
  mensagem: "...",     // mensagem pré-preenchida no WhatsApp
  fotoParaQuem: ""     // caminho de uma foto real para a seção "Para quem é a V1?"
};
```

Pendências (pergunte ao Vitor antes de preencher):
1. **Número do WhatsApp comercial** para `CONFIG.whatsapp`. Enquanto estiver vazio, os botões mostram um aviso.
2. **Logotipo oficial**: hoje o logo é um "V1" desenhado em SVG (símbolo `#v1` no topo do `<body>`). Substituir pelo arquivo oficial quando o Vitor enviar.
3. **Foto real** para a seção "Para quem é a V1?". Coloque em `img/` e aponte em `CONFIG.fotoParaQuem`. Hospedado na Vercel, a foto local funciona normalmente.
4. **Domínio** (se houver) para completar `og:url` e `canonical`.

## Tarefa: publicar na Vercel

1. Organizar o projeto: `index.html` na raiz, pasta `img/` para imagens, um `README.md` curto.
2. Adicionar um `favicon` baseado no símbolo V1 (SVG) e uma imagem `og-image.png` de 1200x630 para compartilhamento.
3. Inicializar git, criar um repositório no GitHub (ex.: `v1-marketing-site`) e fazer o primeiro commit.
4. Publicar na Vercel:
   - Opção A: `npx vercel` no terminal (login na conta do Vitor), depois `npx vercel --prod`.
   - Opção B: importar o repositório do GitHub em vercel.com/new (deploy automático a cada push).
   - Não precisa de build: é site estático. Framework preset: "Other".
5. Testar o link publicado no computador e no celular: menu, todos os botões, link do Instagram, botão do WhatsApp e animações.
6. Se o Vitor tiver domínio próprio, configurar em Vercel > Project > Settings > Domains e mostrar quais registros DNS ele precisa criar.

Antes de qualquer login, criação de conta ou ação que publique algo, confirme com o Vitor.
