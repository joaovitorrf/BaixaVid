# ⬇️ BaixaVid — O Downloader Brasileiro

Site completo para download de vídeos do TikTok, Instagram, YouTube, Kwai e Facebook.  
Stack: HTML + CSS + JS puros. Deploy: GitHub + Vercel.

---

## 🚀 Deploy no Vercel (passo a passo)

### 1. Suba para o GitHub
```bash
git init
git add .
git commit -m "feat: BaixaVid initial commit"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/baixavid.git
git push -u origin main
```

### 2. Deploy na Vercel
1. Acesse [vercel.com](https://vercel.com) → "Add New Project"
2. Conecte sua conta GitHub e selecione o repositório `baixavid`
3. **Framework Preset:** Other (sem framework)
4. **Root Directory:** `.` (raiz do projeto)
5. **Build Command:** deixe vazio
6. **Output Directory:** `.` (raiz)
7. Clique **Deploy** ✅

### 3. Domínio personalizado
- No Vercel: Settings → Domains → Add `www.baixavid.com.br`
- Configure o DNS no seu registrador:
  - `CNAME www → cname.vercel-dns.com`
  - `A @ → 76.76.21.21`

---

## 🔌 Integração com API de Download (OBRIGATÓRIO para funcionar)

O site atual tem a **interface completa e funcional**, mas a lógica de download real precisa de uma API backend. Opções:

### Opção A — RapidAPI (mais fácil, pago)
Serviços recomendados no RapidAPI:
- **Social Media Video Downloader** (~$10/mês)
- **TikTok Scraper** (específico para TikTok)
- **YouTube MP3/MP4 Converter**

No arquivo `js/main.js`, substitua a função `simularPreview` pela chamada real:

```javascript
async function buscarVideoReal(url) {
  const response = await fetch('https://social-media-video-downloader.p.rapidapi.com/smvd/get/all', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-RapidAPI-Key': 'SUA_CHAVE_AQUI',
      'X-RapidAPI-Host': 'social-media-video-downloader.p.rapidapi.com'
    },
    body: JSON.stringify({ url })
  });
  return await response.json();
}
```

### Opção B — Backend próprio com yt-dlp (grátis, mais trabalho)
1. Crie uma VPS (DigitalOcean, Railway, Render)
2. Instale Python + yt-dlp:
```bash
pip install yt-dlp fastapi uvicorn
```
3. Crie uma API simples:
```python
from fastapi import FastAPI
import yt_dlp

app = FastAPI()

@app.post("/info")
async def get_info(url: str):
    opts = {'quiet': True}
    with yt_dlp.YoutubeDL(opts) as ydl:
        info = ydl.extract_info(url, download=False)
        return {
            "title": info.get("title"),
            "thumbnail": info.get("thumbnail"),
            "duration": info.get("duration"),
            "formats": [
                {"quality": f.get("height"), "url": f.get("url"), "ext": f.get("ext")}
                for f in info.get("formats", [])
                if f.get("url")
            ]
        }
```
4. Faça deploy no Railway (gratuito até certo ponto)
5. Atualize `js/main.js` para chamar sua API

---

## 📝 Blog — Como criar posts e fazer deploy automático

### Estrutura de um post
Cada post do blog fica em:
```
/blog/NOME-DO-POST/index.html
```

### Template de post novo
```bash
# Copie o post de exemplo:
cp -r blog/como-editar-videos-tiktok-celular blog/novo-post-aqui
# Edite o conteúdo em blog/novo-post-aqui/index.html
```

Atualize no novo post:
- `<title>` → título do artigo
- `<meta name="description">` → resumo de 155 caracteres
- `<link rel="canonical">` → URL do novo post
- `@type: Article` → dados do Schema.org
- Conteúdo dentro da `<div class="post-content">`

### Deploy automático via GitHub + Vercel
Cada `git push` dispara deploy automático. Fluxo:

```bash
# Escreva o post novo
# Adicione ao sitemap-blog.xml
# Depois:
git add .
git commit -m "blog: novo post - titulo-do-post"
git push
# Vercel detecta o push e faz deploy em ~30 segundos ✅
```

### Como adicionar um post ao sitemap
No arquivo `sitemap-blog.xml`, adicione:
```xml
<url>
  <loc>https://www.baixavid.com.br/blog/seu-novo-post/</loc>
  <lastmod>2025-06-01</lastmod>
  <changefreq>monthly</changefreq>
  <priority>0.6</priority>
</url>
```

---

## 🔍 Configurar no Google Search Console

1. Acesse [search.google.com/search-console](https://search.google.com/search-console)
2. Adicione a propriedade `https://www.baixavid.com.br`
3. Verifique via arquivo HTML ou DNS TXT
4. Envie os sitemaps:
   - `https://www.baixavid.com.br/sitemap.xml`
   - `https://www.baixavid.com.br/sitemap-blog.xml`
5. Solicite indexação das páginas principais clicando em "Inspecionar URL" → "Solicitar indexação"

### Páginas para indexar primeiro (prioridade):
1. `/` — Página principal
2. `/pages/mp3/` — YouTube MP3 (500k buscas/mês)
3. `/pages/tiktok/` — Baixar TikTok (100k/mês)
4. `/pages/instagram/` — Baixar Instagram (80k/mês)
5. `/pages/facebook/` — Baixar Facebook (50k/mês)
6. `/en/` — Versão em inglês

---

## 💰 Monetização com Google AdSense

1. Acesse [adsense.google.com](https://adsense.google.com) e crie conta
2. Adicione o domínio e aguarde aprovação (pode levar dias)
3. Após aprovação, substitua nos arquivos HTML:

```html
<!-- Substitua no <head> de todas as páginas: -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-SEU_ID_AQUI" crossorigin="anonymous"></script>
```

4. Nas `<div class="ad-banner">`, coloque o código do anúncio:
```html
<div class="ad-banner">
  <ins class="adsbygoogle"
       style="display:block;width:100%;height:90px"
       data-ad-client="ca-pub-SEU_ID"
       data-ad-slot="SEU_SLOT"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
</div>
```

**Onde o AdSense rende mais:** O bloco de anúncio durante o loading (tela de 3-5s) é o mais lucrativo — usuário aguarda naturalmente e o anúncio é 100% visível.

---

## 📦 Estrutura de Arquivos

```
baixavid/
├── index.html                    # Página principal
├── css/style.css                 # CSS completo
├── js/main.js                    # JS com toda a lógica
├── sw.js                         # Service Worker (PWA)
├── manifest.json                 # Manifest PWA
├── robots.txt                    # Instruções para crawlers
├── sitemap.xml                   # Sitemap principal
├── sitemap-blog.xml              # Sitemap do blog
├── vercel.json                   # Config Vercel (headers, redirects)
│
├── pages/
│   ├── tiktok/index.html         # Baixar TikTok
│   ├── instagram/index.html      # Baixar Instagram
│   ├── youtube/index.html        # Baixar YouTube
│   ├── mp3/index.html            # YouTube → MP3
│   ├── kwai/index.html           # Baixar Kwai
│   ├── facebook/index.html       # Baixar Facebook
│   ├── thumbnail/index.html      # Thumbnail YouTube
│   └── lote/index.html           # Download em Lote
│
├── blog/
│   ├── index.html                # Índice do blog
│   └── como-editar-videos-tiktok-celular/
│       └── index.html            # Post de exemplo completo
│
├── en/
│   └── index.html                # Versão em inglês
│
├── legal/
│   ├── termos/index.html         # Termos de Uso
│   ├── privacidade/index.html    # Política de Privacidade
│   └── dmca/index.html           # Política DMCA
│
└── icons/                        # ← CRIAR: ícones PWA
    ├── icon-192.png
    └── icon-512.png
```

---

## 🖼️ Criar os ícones PWA

Você precisa criar dois arquivos de ícone:
- `icons/icon-192.png` (192×192px)
- `icons/icon-512.png` (512×512px)

Sugestão: use [favicon.io](https://favicon.io) ou [realfavicongenerator.net](https://realfavicongenerator.net) para gerar os ícones a partir de um emoji (⬇️) ou logo.

---

## 📊 Keywords alvo por prioridade

| Keyword | Volume/mês BR | Dificuldade | Página |
|---------|--------------|-------------|--------|
| youtube mp3 | ~500k | Alta | /pages/mp3/ |
| baixar vídeo tiktok | ~100k | Média | /pages/tiktok/ |
| baixar reels instagram | ~80k | Média | /pages/instagram/ |
| baixar stories instagram | ~60k | Média | /pages/instagram/ |
| baixar video facebook | ~50k | Média | /pages/facebook/ |
| baixar vídeo kwai | ~40k | Baixa | /pages/kwai/ |
| download tiktok without watermark | ~200k EN | Alta | /en/tiktok/ |

---

## ✅ Checklist de lançamento

- [ ] Subir no GitHub
- [ ] Deploy na Vercel
- [ ] Configurar domínio próprio
- [ ] Criar e adicionar ícones PWA (icons/icon-192.png, icon-512.png)
- [ ] Adicionar ID do Google Analytics (substituir `G-XXXXXXXXXX`)
- [ ] Criar conta AdSense e adicionar código
- [ ] Integrar API de download (RapidAPI ou yt-dlp)
- [ ] Verificar no Google Search Console
- [ ] Enviar sitemaps no Search Console
- [ ] Solicitar indexação das páginas principais
- [ ] Testar em celular (Android + iPhone)
- [ ] Testar PWA install prompt
