# Portfólio — Alex Luiz Rabelo

Site pessoal publicado no GitHub Pages em **[https://alexrabelo.github.io/](https://alexrabelo.github.io/)**.

---

## Design e Arquitetura (Bento Telemetry)

O layout segue uma estética técnica enxuta (**Bento Grid**), sem frameworks externos de CSS/JS:

* **Tema Claro/Escuro automático:** detecta a preferência do sistema operacional (`prefers-color-scheme`) na primeira visita e permite alternância manual (sol/lua) salva em `localStorage`.
* **Filtros por Stack:** os botões da barra de stack filtram dinamicamente a tabela de repositórios (`Linux`, `IA / LLMOps`, `AWS / Terraform`, `Bash / SRE`, `Python / ML`).
* **Busca Rápida (`Ctrl + K`):** modal nativo (`<dialog>`) para navegação instantânea entre seções, repositórios e contato.
* **SEO & Acessibilidade:** Open Graph, Twitter Card, `JSON-LD` (`Person`), `skip-link`, `favicon.svg`, `robots.txt` e `sitemap.xml`.

---

## Estrutura Real do Repositório

```text
AlexRabelo.github.io/
├── index.html                 # Página principal (Bento Telemetry + filtros + Ctrl+K + tema)
├── 404.html                   # Página de erro alinhada ao mesmo design system
├── assets/
│   ├── css/styles.css         # Tokens e layout responsivo (Dark #0b0d10 / Light #f4f6f8)
│   └── img/github.svg
├── content/
│   ├── linkedin.md            # Fonte de dados profissionais
│   └── projects.json          # Catálogo dos 8 repositórios em destaque
├── favicon.svg
├── robots.txt
├── sitemap.xml
└── README.md
```

---

## Projetos em Destaque

1. **[linux-ai-sysadmin-lab](https://github.com/AlexRabelo/linux-ai-sysadmin-lab)** — Ubuntu 26.04, OpenCode, `Plan/Build`, `AGENTS.md` e `SKILL.md` (`dez/2026`)
2. **[ShellScript](https://github.com/AlexRabelo/ShellScript)** — Bash, SRE, ShellCheck e Bats (`dez/2026`)
3. **[wsl2-enterprise-linux-lab](https://github.com/AlexRabelo/wsl2-enterprise-linux-lab)** — RHEL 10, CentOS 10, AL2023/2027 no WSL2 (`nov/2026`)
4. **[lab-al2023-virtualbox](https://github.com/AlexRabelo/lab-al2023-virtualbox)** — Amazon Linux 2023 no VirtualBox com Cloud-Init (`nov/2026`)
5. **[ProjetoAplicado_03](https://github.com/AlexRabelo/ProjetoAplicado_03)** — Recomendação de livros com Machine Learning (`set/2025`)
6. **[iac-aws-terraform-demo](https://github.com/AlexRabelo/iac-aws-terraform-demo)** — Terraform AWS modular (`set/2025`)
7. **[dio-lab-open-source](https://github.com/AlexRabelo/dio-lab-open-source)** — Jupyter Notebook / DIO Open Source (`jul/2024`)
8. **[python-week-2022](https://github.com/AlexRabelo/python-week-2022)** — Template Python Week (`abr/2022`)

---

## Transparência de IA

Este projeto foi estruturado e revisado com auxílio de ferramentas de IA e testado manualmente pelo autor.
