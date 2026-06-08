# Olamide Kamson — GRC Portfolio

> Information Security Governance, Risk & Compliance Analyst  
> Vancouver, BC | olamide.bababunmi@gmail.com | [LinkedIn](https://linkedin.com/in/olamidekamson)

---

## 🌐 Live Site

**[olamidekamson.github.io/GRC-Portfolio](https://olamidekamson.github.io/GRC-Portfolio/)**

---

## 📁 Repository Structure

```
GRC-Portfolio/
├── index.html              ← Main portfolio homepage
├── README.md               ← This file
├── _config.yml             ← GitHub Pages config
├── css/
│   ├── style.css           ← Global styles
│   └── project.css         ← Project page styles
├── js/                     ← (Optional JS files)
├── projects/
│   ├── PROJECT_TEMPLATE.html       ← 🔑 PLUG & PLAY template for new projects
│   ├── isms-gap-analysis.html
│   ├── pipeda-assessment.html
│   ├── vendor-risk-framework.html
│   ├── access-review-program.html
│   ├── data-inventory-ropa.html
│   └── awareness-program.html
├── assets/                 ← Images, diagrams, screenshots
└── resume/
    └── Olamide_Kamson_GRC_Resume.pdf   ← Drop your resume PDF here
```

---

## 🚀 How to Deploy to GitHub Pages

### First-time setup

1. Create a new repo on GitHub named exactly: `GRC-Portfolio`
2. Clone it locally or upload files via GitHub UI
3. Go to **Settings → Pages**
4. Under "Source" select **Deploy from a branch** → `main` → `/ (root)`
5. Click Save. Your site will be live at `https://[your-username].github.io/GRC-Portfolio/`

### Updating the site

```bash
git add .
git commit -m "Add new GRC project: [project name]"
git push origin main
```

GitHub Pages auto-deploys on every push to `main`. Changes go live in ~60 seconds.

---

## ➕ Adding a New Project (Plug & Play)

1. **Duplicate** `projects/PROJECT_TEMPLATE.html`
2. **Rename** the file: `projects/your-project-name.html`
3. **Fill in the placeholders** (search for `<!-- ` comments):
   - Page `<title>`
   - Project category, title, lead paragraph
   - Meta bar: frameworks, domain, deliverables, industry
   - Each section: overview, objectives, methodology, findings, outcomes, tools
   - Sidebar: quick facts, skills, related projects
4. **Add a card** in `index.html` under the `#projects` section (copy an existing `<article class="project-card">` block)
5. **Commit and push** — done!

### Minimum viable project page checklist
- [ ] Category tag filled
- [ ] Title and lead paragraph written
- [ ] At least 3 sections populated (Overview, Methodology, Outcomes)
- [ ] Outcome metrics updated with real numbers
- [ ] Tags filled in the tag cloud
- [ ] Sidebar quick facts completed
- [ ] Card added to index.html

---

## ✏️ Customisation Guide

### Changing colours
Edit `css/style.css` — look for `:root` at the top. Key variables:
- `--accent: #0057ff` → change the blue accent to any colour
- `--black: #0d0d0d` → hero and dark section background

### Adding your photo
In `index.html`, inside the `.about-grid` or hero, add:
```html
<img src="assets/olamide-headshot.jpg" alt="Olamide Kamson" style="border-radius: 50%; width: 120px; height: 120px; object-fit: cover;" />
```

### Fonts
Currently using IBM Plex Sans + IBM Plex Mono (Google Fonts).  
To change, swap the `<link>` in `<head>` and update `--font-sans` / `--font-mono` in CSS.

### Adding a resume PDF
Drop your PDF into the `resume/` folder as `Olamide_Kamson_GRC_Resume.pdf`.  
The "Download Resume" button in the hero already links to this path.

---

## 🔖 Frameworks Referenced

| Framework | Projects Using It |
|-----------|------------------|
| ISO 27001:2022 | ISMS Gap Analysis, Keff Tech Governance |
| NIST CSF | Vendor Risk Framework |
| GDPR / NDPR | Data Inventory & RoPA |
| PIPEDA / Bill C-27 | PIPEDA Assessment |
| ISO 27036 | Vendor Risk Framework |

---

## 📄 License

Portfolio content and design are personal intellectual property of Olamide Kamson.  
Not licensed for reuse without permission.
