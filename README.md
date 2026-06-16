# cobreai — Landing Page

Landing page institucional/comercial da plataforma **cobreai** (gestão de escalas e plantões médicos), focada em **SEO**, **performance** e **conversão** (CTA → formulário de contato).

## Stack

HTML/CSS/JS **estático puro**, sem framework e **sem dependências externas via CDN** (CSS e JS embutidos no `index.html`). Resultado: zero request bloqueante, carregamento instantâneo e Lighthouse próximo de 100 em todas as categorias.

```
cobreailp/
├── index.html        # Página completa (HTML + CSS + JS inline)
├── robots.txt        # Liberado para indexação + aponta o sitemap
├── sitemap.xml       # Sitemap (1 URL)
├── site.webmanifest  # PWA / metadados
├── favicon.svg       # Ícone (marca cobreai)
└── README.md
```

## Como rodar localmente

```bash
cd cobreailp
python3 -m http.server 8000
# abra http://localhost:8000
```

## Formulário de contato (CTA principal)

O formulário envia por email usando **[FormSubmit.co](https://formsubmit.co)** — grátis, sem cadastro e sem backend.

- Destino atual: **cobreai@togu.dev** (definido no `action` do form e no endpoint AJAX do `<script>`).
- **Ativação obrigatória (1ª vez):** no primeiro envio, o FormSubmit manda um email de confirmação para `cobreai@togu.dev`. Clique no link para ativar; depois os leads chegam normalmente.
- Com JS, o envio é via `fetch` e o usuário **permanece na página** com mensagem de sucesso. Sem JS, faz POST normal e cai na página de obrigado do FormSubmit.
- Anti-spam: honeypot (`_honey`) já incluído.

### Trocar o email de destino
Substitua `cobreai@togu.dev` em **2 lugares** no `index.html`:
1. `action="https://formsubmit.co/cobreai@togu.dev"`
2. `fetch('https://formsubmit.co/ajax/cobreai@togu.dev', ...)` no `<script>`

> Dica: para **não expor o email** no HTML, gere um alias no painel do FormSubmit e use `formsubmit.co/SEU_ALIAS`.

### Alternativas ao FormSubmit
Se preferir outro serviço, é só trocar a URL do `action`/`fetch`: Web3Forms, Formspree, ou um endpoint próprio (ex.: uma function no togu.dev).

## ⚠️ Antes do deploy — ajustar para o domínio real

A página usa `https://cobreai.com.br/` como **placeholder**. Se o domínio final for outro, atualize:
- `index.html`: `<link rel="canonical">`, todas as tags `og:*` / `twitter:*`, e as URLs dentro do JSON-LD.
- `robots.txt`: linha `Sitemap:`.
- `sitemap.xml`: `<loc>` e `<lastmod>`.

## Imagens recomendadas (opcionais, melhoram o compartilhamento)

Adicione na raiz para completar SEO social e ícones:
- `og-image.jpg` — 1200×630px, usada no preview do WhatsApp/LinkedIn/Facebook.
- `apple-touch-icon.png` — 180×180px.

Sem esses arquivos a página funciona normalmente (apenas o preview social fica sem imagem).

## SEO já incluído

- `<title>` e `meta description` com palavras-chave (gestão de escalas médicas, plantão médico, etc.).
- Open Graph + Twitter Card.
- `canonical`, `robots`, `theme-color`, `lang="pt-BR"`.
- **Dados estruturados JSON-LD**: `Organization`, `SoftwareApplication` e `FAQPage` (elegível a rich results no Google).
- HTML semântico (`header/main/section/article/footer`, um único `<h1>`, hierarquia de headings).
- `sitemap.xml` + `robots.txt`.

## Deploy

Qualquer host estático: Cloudflare Pages, Vercel, Netlify, GitHub Pages, S3 + CloudFront. Basta publicar a pasta `cobreailp/`.

## Personalização rápida

- **Cores:** variáveis CSS em `:root` no topo do `<style>` (`--teal`, `--teal-dark`, `--red`...).
- **Textos/seções:** tudo legível no `index.html`, comentado por bloco.
- **Números/benefícios:** a seção de métricas usa estimativas marcadas — troque pelos dados reais quando tiver.
# cobreailp
