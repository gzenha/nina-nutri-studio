# Nina Nutri Studio

**Nutrição, tecnologia e cuidado. | Nutrition, technology and care.**

Desktop application · Product case study · Version 1.0.0 (pilot)

**Software Development & Quality Assurance:** Gisele Gonçalves

> Public portfolio showcase. Application source code, executables and patient records are not distributed in this repository.

## 🇧🇷 Sobre o projeto

O Nina Nutri Studio transforma planos alimentares compatíveis exportados do Dietitian em guias editoriais interativos, facilitando a consulta das refeições, substituições, receitas e lista de compras no dia a dia do paciente.

A proposta é melhorar a experiência do paciente sem exigir que a nutricionista cadastre novamente a prescrição ou aprenda ferramentas de programação.

**Fluxo:** importar PDF → personalizar imagens → gerar e visualizar → exportar → compartilhar pelo canal habitual.

### Funcionalidades

- Identidade visual e tipografia editorial padronizadas.
- Menu clicável de refeições e navegação interna no PDF.
- Receitas ilustradas e biblioteca local de imagens, com inclusão, alteração, remoção e reutilização de fotografias.
- Lista de compras com campos selecionáveis em leitores PDF compatíveis.
- Pré-visualização e exportação do mesmo documento visualizado.
- Processamento local e pacotes para Windows e macOS.

## 🇬🇧 Project overview

Nina Nutri Studio is a desktop application designed to turn supported Dietitian meal-plan PDFs into interactive editorial guides. It improves the patient experience while preserving the nutritionist's existing workflow.

**Workflow:** import → customize images → generate and preview → export → share through the existing care channel.

The application provides branded layouts, internal navigation, illustrated recipes, a reusable local photo library, interactive shopping checklists and PDF previews. Clinical review remains the nutritionist's responsibility.

## Engineering & QA

| Area | Approach |
| --- | --- |
| Desktop application | Python · Tkinter |
| Cross-platform launcher | Go |
| PDF generation | ReportLab |
| PDF extraction and verification | PyMuPDF |
| Quality assurance | Automated tests, exploratory testing, regression and iterative user feedback |
| Privacy | Local processing and fictional demonstration data |

### Quality assurance scope

- Prescription content preservation and extraction checks.
- Internal links, interactive form fields and page layout.
- Fonts, Portuguese accents and pagination.
- Image selection and persistence.
- Preview/export consistency and accidental reimport protection.
- Windows feedback and iterative interface refinement.

## Product gallery | Galeria do produto

Capturas de demonstração com dados fictícios. A galeria será exibida após a inclusão dos arquivos em `imagens/` e a autorização de divulgação da marca.

<details>
<summary>Interface e guia alimentar | Application and interactive guide</summary>

![Interface do aplicativo](imagens/01-aplicativo.png)

![Guia alimentar interativo](imagens/02-guia-alimentar.png)

</details>

<details>
<summary>Receitas e compras | Recipes and shopping</summary>

![Biblioteca de imagens](imagens/03-biblioteca-de-imagens.png)

| Receita ilustrada / Illustrated recipe | Lista de compras / Shopping checklist |
| --- | --- |
| ![Receita](imagens/04-receita-ilustrada.png) | ![Checklist](imagens/05-checklist.png) |

</details>

## Release status

Version 1.0.0 is a functional pilot. The project recorded 17 passing Python automated tests in Linux, plus the Go launcher test suite. Windows underwent iterative user testing; final 1.0 regression, native macOS validation and commercial code signing remain pending.

Unsupported document structures require further validation; scanned PDFs without searchable text are not supported. There is no automatic Dietitian delivery integration. PDF interactivity depends on viewer compatibility.

## Privacy & intellectual property

This is a public product showcase only. Application source code and binaries are not distributed here. Illustrations do not represent prescribed clinical portions. This project is not affiliated with or officially integrated with Dietitian. Public use of third-party branding and screenshots requires appropriate authorization.

## Author

**Gisele Gonçalves — Software Development & Quality Assurance**  
[GitHub · @gzenha](https://github.com/gzenha)
