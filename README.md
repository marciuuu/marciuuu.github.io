# log.simples

[![Deploy Hugo site to Pages](https://github.com/marciuuu/marciuuu.github.io/actions/workflows/pages.yaml/badge.svg)](https://github.com/marciuuu/marciuuu.github.io/actions/workflows/pages.yaml)

**Registros sobre tecnologia, segurança e aprendizados.**

Este repositório hospeda o código-fonte do [**log.simples**](https://marciuuu.github.io/), um blog técnico e base de conhecimento pessoal voltado para **Blue Team, Security Operations, Cibersegurança, Redes de Computadores, Linux, Windows, Desenvolvimento** e estudos estruturados (incluindo séries aprofundadas como *Desvendando Tanenbaum*).

- **Site publicado:** [marciuuu.github.io](https://marciuuu.github.io/)
- **Idiomas:** Português do Brasil (`pt-br`, padrão na raiz) e Inglês (`en`, em `/en/`)

---

## Estrutura do Projeto

```text
.
├── .github/workflows/pages.yaml   # Pipeline de build e deploy automático no GitHub Pages
├── content/
│   ├── _index.md / _index.en.md   # Página inicial editorial (PT / EN)
│   ├── blog/                      # Artigos técnicos e séries de estudo
│   ├── about/                     # Apresentação do autor e propósito do site
│   ├── archive/                   # Arquivo cronológico das publicações
│   ├── off-topic/                 # Carreira, faculdade, produtividade e reflexões
│   └── knowledge/                 # Base de conhecimento hierárquica (em construção)
├── i18n/                          # Traduções de interface e menus (pt-br / en)
├── layouts/                       # Sobrescritas locais de templates (home editorial)
├── static/images/                 # Diagramas técnicos em SVG e mídia estática
└── hugo.yaml                      # Configuração global, idiomas, taxonomias e KaTeX
```

## Stack Técnica

- **Gerador estático:** [Hugo Extended](https://gohugo.io/) (`0.169.0`)
- **Tema:** [Hextra](https://github.com/imfing/hextra) via Hugo Modules (`go.mod`)
- **Recursos ativos:** multilíngue (PT/EN), busca local, alternância de tema claro/escuro, renderização de fórmulas matemáticas com KaTeX, taxonomia de `series` e links diretos de edição (`editURL`)
- **Hospedagem e CI/CD:** GitHub Pages com deploy automático a cada push na branch `main` via GitHub Actions

## Execução Local

Pré-requisitos: [Hugo Extended](https://gohugo.io/installation/), [Go](https://go.dev/dl/) e [Git](https://git-scm.com/).

```bash
# Clonar o repositório
git clone https://github.com/marciuuu/marciuuu.github.io.git
cd marciuuu.github.io

# Sincronizar módulos do tema
hugo mod tidy

# Iniciar servidor local (incluindo rascunhos)
hugo server -D --port 1313
```

O site ficará acessível em `http://localhost:1313/`.

### Build de Produção

```bash
hugo --gc --minify
```

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [`LICENSE`](./LICENSE) para mais detalhes.
