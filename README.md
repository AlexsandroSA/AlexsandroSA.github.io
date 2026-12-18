<div align="center">

# Alexsandro Silva Alves

**Tech Lead | Staff Front-End Engineer**

[![Live Site](https://img.shields.io/badge/🌐_Live_Site-alexsandro--sa.com.br-0366d6?style=for-the-badge)](https://alexsandro-sa.com.br/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE.txt)

Welcome to my personal website and blog! 👋🏽

</div>

---

## 📖 About

This is the source code for my personal site, built with [Jekyll](https://jekyllrb.com/) and powered by the [luma-jekyll](https://github.com/AlexsandroSA/luma-jekyll) theme. Here, I share articles, tutorials, and thoughts on **software development**, **technology**, and **career growth**.

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📝 **Blog** | Articles about programming, tech trends, and career advice |
| 🎨 **Custom Theme** | Built with [luma-jekyll](https://github.com/AlexsandroSA/luma-jekyll) |
| 📱 **Responsive** | Optimized for all screen sizes |
| 💬 **Comments** | [Giscus](https://giscus.app), backed by GitHub Discussions |
| 📊 **Analytics** | Google Analytics 4 (production builds only) |
| 🔍 **SEO** | Optimized with jekyll-seo-tag and sitemap |

## 📦 Running Locally

### Prerequisites

- Ruby 3.0+ (see `.ruby-version`)
- [Bundler](https://bundler.io/)

### Installation

```bash
# Clone the repository
git clone https://github.com/AlexsandroSA/AlexsandroSA.github.io.git
cd AlexsandroSA.github.io

# Install dependencies (into ./vendor/bundle, which is git-ignored)
bundle config set --local path vendor/bundle
bundle install

# Start the development server
bundle exec jekyll serve
```

Open [http://localhost:4000](http://localhost:4000) in your browser.

### Live Reload (optional)

```bash
bundle exec jekyll serve --livereload
```

## 🚀 Deployment

Every push to `main` is built and deployed by GitHub Actions (`.github/workflows/pages.yml`), using the Jekyll version from `Gemfile.lock`. Pull requests are built and link-checked with [HTML-Proofer](https://github.com/gjtorikian/html-proofer), but not deployed.

## ⚙️ Configuration

Set these in `_config.yml`. Leaving a value empty turns the feature off.

| Key | What it is |
|-----|------------|
| `google_analytics` | GA4 measurement ID (`G-XXXXXXXXXX`) |
| `giscus.repo_id`, `giscus.category_id` | Values generated at [giscus.app](https://giscus.app) |

## ✍️ Writing posts

- **Epigraph:** start the post with a blockquote and mark the author with `<cite>`:
  ```markdown
  > Quote text
  > <cite>Author</cite>
  ```
- **Image caption:** put an emphasised line right below the image:
  ```markdown
  ![alt text](/assets/img/posts/x.webp){: loading="lazy" width="1600" height="600"}
  *Caption text*
  ```
- **Preview image:** every page uses `assets/img/og-default.png`; override with `image:` in the front matter (use PNG or JPG, 1200×630).
- Headings (`##`–`####`) get a `#` permalink automatically; code fences are highlighted.

## 📂 Project Structure

```
├── .github/         # CI / deploy workflow
├── _data/           # UI strings (strings.yml)
├── _includes/       # Reusable HTML components
├── _layouts/        # Page templates
├── _posts/          # Blog posts (Markdown)
├── _sass/           # Sass partials: abstracts (breakpoints, mixins), base (incl. CSS-var tokens), layout,
│                    # components, pages, utilities
├── assets/
│   ├── css/         # style.scss entry point (imports only)
│   └── img/         # Images and icons
├── _config.yml      # Site configuration
└── index.md         # Homepage
```

## 🌐 Connect with Me

<p>
  <a href="https://www.linkedin.com/in/alexsandrosa">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/AlexsandroSA">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

## 📄 License

This project is licensed under the [MIT License](LICENSE.txt).

---

<div align="center">
  <sub>Built with ❤️ using Jekyll</sub>
</div>
