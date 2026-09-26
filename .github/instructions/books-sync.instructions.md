---
description: Ao concluir ou revisar capítulos de qualquer livro, sincronizar o leitor HTML
applyTo: '"**/chapters/**/*.md, site/js/**/chapters.js, site/books.json"'
---

# Biblioteca — sync capítulo → site

Quando um capítulo for **criado, finalizado ou revisado** em `{slug}/chapters/` (qualquer livro registrado em `site/books.json`):

1. Executar `node site/scripts/build-all.js` (ou `node site/scripts/build-all.js {slug}` para um livro só).
2. Manter ordem e IDs consistentes (`01`, `02`, …) e slugs em kebab-case nos arquivos markdown.
3. Se a sinopse ou metadados mudarem, atualizar `{slug}/sinopse-capa.md` (ou o path em `synopsisFile` no registry).
4. Validar com `story validate {slug}` quando aplicável.

Registry central: `site/books.json`

Campos obrigatórios no registry (scaffold preenche automaticamente):
- `coverImage` → `site/images/{slug}-cover.png`
- `defaultVersion` + `versions[]` com `model`, `summary`, `chaptersDir`
- `synopsisFile` → `{slug}/sinopse-capa.md` (sinopse completa nos exports)

Saídas por livro:
- `site/js/{slug}/chapters.js`
- `site/downloads/{slug}.pdf`, `.epub`, `.docx` (versão atual; enriquecidos via `export-enrich.js`)
- `site/downloads/{slug}-{version}.{pdf,epub,docx}` (versões congeladas)
- `site/js/library-data.js` (estante)

Novo livro: ver `docs/novo-livro.md` e `node site/scripts/scaffold-book.js {slug} --model "..."`.
