# Repositório de Indicadores (Quarto + GitHub Pages)

Este repositório usa **Quarto** para gerar um site (HTML) com relatórios/indicadores.

## Estrutura
- `index.qmd` — página inicial
- `indicadores/` — páginas e notebooks dos indicadores
- `docs/` — saída renderizada (gerada pelo `quarto render`)

## Rodar localmente
1. Instale o Quarto: https://quarto.org
2. (Opcional) Crie um ambiente Python e instale dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Renderizar / pré-visualizar:
   ```bash
   quarto preview
   # ou
   quarto render
   ```

## Publicar no GitHub Pages (método simples: /docs)
1. Renderize:
   ```bash
   quarto render
   ```
2. Commit e push incluindo a pasta `docs/`:
   ```bash
   git add .
   git commit -m "Render site"
   git push
   ```
3. No GitHub: Settings → Pages → Build and deployment:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /docs

> O arquivo `.nojekyll` já está incluído para evitar processamento do Jekyll no Pages.

## Alternativa: GitHub Actions
Se preferir que o GitHub renderize automaticamente, use o workflow em `.github/workflows/publish.yml`.
