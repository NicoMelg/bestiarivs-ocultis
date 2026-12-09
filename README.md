# Bestiárivs Fantásticvs - Ocultis

Grimório interativo em HTML/CSS/JS com [StPageFlip](https://github.com/Nodlik/StPageFlip) (v2.0.7, incluída em `vendor/`), pronto para deploy estático na Vercel.

## Estrutura

```text
Bestiarivs-Ocultis/
├── index.html
├── vercel.json        # noindex + cache
├── README.md
├── vendor/page-flip.browser.js
└── img/               # capa, 8 capítulos (Awaen em página única) e contracapa, em WebP (00 a 17)
```

## Deploy na Vercel via Git

```bash
git init
git add .
git commit -m "feat: grimorio interativo Bestiarivs Fantasticvs Ocultis"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/bestiarivs-ocultis.git
git push -u origin main
```

Na Vercel: **Add New... -> Project**, importe o repositório e mantenha **Framework Preset** como `Other`.

## Privacidade

O `vercel.json` e a meta tag `robots` pedem aos buscadores que não indexem o site, mas isso não é proteção: quem tiver o link acessa. Para restringir o acesso, use a proteção de deploy da Vercel (verifique no seu plano) e deixe o repositório do GitHub como privado.

## Trocar uma página

Substitua o arquivo em `img/` mantendo o nome. Use WebP com cerca de 1000 px de largura. Se o navegador mostrar a imagem antiga, é cache (as imagens ficam em cache por 1 dia).
