# Faixa Final

Site do ciclo "Faixa Final: Ciclo de apresentações de Música Digital" (CTeSP em Música Digital, ESECS). Sessões a 14, 15, 17 e 18 de dezembro de 2026.

## Publicar no GitHub Pages

1. Envia todos os ficheiros desta pasta para a raiz do repositório, incluindo o `.nojekyll`.
2. No repositório, vai a Settings > Pages, escolhe "Deploy from a branch", a branch `main` e a pasta `/ (root)`.
3. No `index.html`, troca `UTILIZADOR` e `REPOSITORIO` pelo teu utilizador e pelo nome do repositório. Aparecem em três linhas: `og:url`, `og:image` e `twitter:image`. Sem isto, a imagem de partilha não aparece nas redes sociais.

## Ficheiros

- `index.html`: o site inteiro. Os logótipos estão embutidos em SVG.
- `og-image.png`: a imagem que aparece quando se partilha o link (1200 × 630).
- `apple-touch-icon.png` e `favicon.svg`: ícones.

## Atualizar o programa

As sessões estão no array `T`, no fim do `index.html`. Cada sessão tem dia, tipo (`a` para apresentação, `p` para performance), unidade curricular, hora e sala. Uma hora ou sala vazia aparece no site como "a anunciar" ou "a definir".
