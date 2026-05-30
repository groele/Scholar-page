<div align="center">

# Scholar Page

**个人学术主页与科研成果展示页面原型**  
*Personal academic homepage prototype for publications, projects, software, and research identity.*

![Type](https://img.shields.io/badge/type-Academic%20Homepage-blue?style=flat-square)
![Domain](https://img.shields.io/badge/domain-scholar%20profile-green?style=flat-square)
![Status](https://img.shields.io/badge/status-prototype-orange?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-static%20site-purple?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

Part of **ResearchFlow Lab** — a local-first research productivity ecosystem for literature, manuscripts, data, and scientific visualization.

</div>

---

## 01. Overview

**Scholar Page** is a prototype repository for building a personal academic homepage. It is intended to present research directions, selected publications, software projects, academic profiles, figures, and external links in a coherent personal style.

**Scholar Page** 是一个个人学术主页原型项目，目标是展示研究方向、代表性论文、科研软件、个人简介、图件作品和外部学术链接。

Current status: **empty/prototype repository**. This README defines the intended direction before implementation.

---

## 02. Why this project exists

A researcher's online identity is often fragmented across GitHub, Google Scholar, ORCID, institutional pages, personal CVs, and publication lists. Scholar Page is intended to provide one controlled homepage that presents academic work and software projects with a consistent ResearchFlow Lab visual identity.

核心目标：

- Present a clean personal academic profile.
- Organize publications and research directions.
- Link research software projects and tools.
- Provide reusable content for CV, GitHub profile, and project READMEs.
- Keep the homepage visually consistent with the ResearchFlow Lab ecosystem.

---

## 03. Planned sections

| Section | What it does | 中文说明 |
|---|---|---|
| Hero Profile | Shows name, title, affiliation, research focus, and links | 展示姓名、身份、单位、研究方向和链接 |
| Research Directions | Groups scientific interests into clear topic areas | 按主题展示研究方向 |
| Selected Publications | Highlights representative papers and manuscripts | 展示代表性论文和手稿 |
| Software Projects | Links GitHub projects from the ResearchFlow Lab ecosystem | 关联 ResearchFlow Lab 科研软件项目 |
| Figures and Demos | Displays selected visual assets, screenshots, or mechanism diagrams | 展示图件、截图和机制示意图 |
| Academic Links | Connects ORCID, Google Scholar, GitHub, institutional pages, and email | 连接 ORCID、Google Scholar、GitHub、机构主页和邮箱 |
| CV Export Direction | Provides reusable profile fragments for CV and biosketches | 提供可复用简历和个人简介片段 |

---

## 04. Product philosophy

Scholar Page follows four design principles:

1. **Academic credibility** — the homepage should emphasize research output and scientific identity.
2. **Visual restraint** — the design should be clean, precise, and not visually overloaded.
3. **Reusable profile data** — publication and project content should be reusable across CVs and READMEs.
4. **Software-aware scholarship** — research software should be presented as part of academic output.

---

## 05. Architecture direction

```text
Scholar Page
├── Profile Layer
│   ├── biography
│   ├── affiliation
│   ├── research interests
│   └── academic links
├── Research Output Layer
│   ├── selected publications
│   ├── manuscripts
│   ├── awards
│   └── software projects
├── Visual Layer
│   ├── figures
│   ├── project screenshots
│   ├── diagrams
│   └── demo assets
└── Export / Reuse Layer
    ├── CV fragments
    ├── README snippets
    └── profile summaries
```

---

## 06. Quick start

Implementation has not yet been scaffolded.

Expected future workflow:

```bash
git clone https://github.com/groele/Scholar-page.git
cd Scholar-page
npm install
npm run dev
```

---

## 07. Recommended workflow

```text
Define profile → Add research directions
               → Add selected publications
               → Link ResearchFlow Lab projects
               → Add figures and demos
               → Publish personal homepage
```

---

## 08. Roadmap

- [ ] Choose static-site or Next.js scaffold
- [ ] Add academic profile schema
- [ ] Add publication-list component
- [ ] Add ResearchFlow Lab software-project cards
- [ ] Add responsive homepage layout
- [ ] Add CV / profile text export
- [ ] Add deployment workflow

---

## 09. Privacy and data ownership

Only public academic information should be published through Scholar Page. Private manuscripts, unpublished data, internal figures, and personal information should remain excluded unless explicitly approved for public display.

---

## 10. Related projects

- **ScholarFlow** — academic portfolio workflow prototype
- **ResearchFlow Companion** — research workflow operating system
- **Scientific Color Lab** — scientific color and visualization workspace
- **PaperPilot Pro** — academic search and publisher-page enhancement
- **Witec-Matlab** — spectroscopy data analysis workflow

---

## 11. License

MIT License.

Developed by **Shikun Hou / groele**.
