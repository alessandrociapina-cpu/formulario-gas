# GAS Vistoria — Formulário de Vistoria de Campo

PWA (Progressive Web App) para preenchimento do Formulário GAS em campo, na mesma família dos apps FCT e FCR.

> **Nota (v1.0.0):** o app foi reconstruído a partir da base FCT v1.2.0. O checklist atual (grupos, subgrupos e itens) replica o do FCT — os itens específicos do GAS devem ser atualizados em `src/data/formSchema.js` assim que a planilha de referência estiver disponível. Toda a infraestrutura (PWA, offline, fotos, PDF, JSON, estatísticas) já é definitiva e pode ser testada em campo.

## Funcionalidades

- **Tela de Serviços**: seleção dos serviços a fiscalizar antes do preenchimento (subgrupos não relacionados aparecem colapsados)
- **Wizard completo**: Serviços → Cabeçalho → Fotos → Grupos de avaliação → Revisão
- **Extração automática de GPS e data** a partir dos metadados EXIF das fotos tiradas em campo
- **Botões touch-friendly** para avaliação: ATENDE / NÃO ATENDE / N/A
- **Cálculo de pontuação em tempo real** por grupo e para o formulário completo (ponderado por pesos)
- **Funcionamento offline** via Service Worker + IndexedDB (salva rascunhos automaticamente)
- **Exportação local**: gera PDF estruturado + JSON sem envio para servidor
- **Painel de Estatísticas**: importação de múltiplos JSONs, ranking por contratada e exportação PDF
- **Instalável** como app nativo em Android e iOS

## Fórmula de Pontuação

```
Conceito do Grupo = Σ(peso_i × nota_i) / Σ(peso_i)   [itens avaliados, excluindo N/A]
Conceito do Formulário = média ponderada dos grupos avaliados (grupos 100% N/A são ignorados)
```

## Desenvolvimento

```bash
npm install
npm run dev
```

## Build e Deploy

O build de produção é gerado em `docs/` e servido pelo GitHub Pages a partir de `main/docs` (mesmo esquema do FCT). O workflow do GitHub Actions reconstrói `docs/` automaticamente a cada push na `main`.

```bash
npm run build    # gera docs/
npm run preview  # preview local do build
```

Para ativar o GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `docs`**.

App publicado em: `https://alessandrociapina-cpu.github.io/formulario-gas/`
