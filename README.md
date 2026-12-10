# Bestiárivs Fantásticvs - Ocultis

Grimório interativo em HTML/CSS/JS com [StPageFlip](https://github.com/Nodlik/StPageFlip) (v2.0.7, incluída em `vendor/`), pronto para deploy estático na Vercel.

## Estrutura

```text
Bestiarivs-Ocultis/
├── index.html
├── vercel.json        # noindex + cache
├── README.md
├── vendor/page-flip.browser.js
└── img/               # capa, 10 capítulos e contracapa, em WebP (00 a 21)
    └── hd/            # versões maiores (1500 px), carregadas só na lupa e no modo leitura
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

## Lupa e modo leitura

- **Lupa (desktop, com mouse):** um círculo que segue o cursor sobre as páginas. A **roda do mouse** muda a ampliação (1,5x a 3x, padrão 2,2x) e **Shift + roda** muda o tamanho do círculo (120 a 320 px); os dois valores ficam salvos no navegador. Some ao arrastar o canto, durante a virada e fora do livro. Botão no canto superior direito ou tecla `L` liga e desliga (a escolha fica salva no navegador).
- **Modo leitura (todos):** botão no canto superior direito ou tecla `R` abre a página em tela cheia. Com o mouse sobre uma página, abre aquela página. Zoom com a roda do mouse, pinça ou duplo clique/toque; arraste para mover; setas, botões ou deslizar o dedo trocam de página; `Esc` fecha.
- Para uma página ter mais detalhe na lupa e na leitura, coloque uma versão maior em `img/hd/` e aponte para ela com `data-hires="img/hd/NOME.webp"` na tag `<img>` da página (hoje os capítulos VIII, IX e X).

## Prévia do link e carregamento

- `img/og.jpg` (1200x630) é a imagem de prévia do link (WhatsApp, Telegram etc.). As metas `og:` ficam no `<head>` do `index.html` e apontam para o domínio publicado; se o domínio mudar, atualize `og:image`. Aplicativos guardam a prévia em cache, então uma troca pode demorar a aparecer.
- Só a capa carrega na abertura. As outras páginas entram numa fila de 2 downloads, começando pelas mais próximas da página em que o leitor está. Para a imagem de uma página nova entrar na fila, use `src` com o GIF transparente e `data-src` com o caminho real, como nas páginas existentes.

## Privacidade

O `vercel.json` e a meta tag `robots` pedem aos buscadores que não indexem o site, mas isso não é proteção: quem tiver o link acessa. Para restringir o acesso, use a proteção de deploy da Vercel (verifique no seu plano) e deixe o repositório do GitHub como privado.

## Trocar uma página

Substitua o arquivo em `img/` mantendo o nome. Use WebP com cerca de 1000 px de largura. Se o navegador mostrar a imagem antiga, é cache (as imagens ficam em cache por 1 dia).
