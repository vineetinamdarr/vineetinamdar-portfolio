# Vineet Inamdar — Personal Portfolio

The source code for my personal developer portfolio, live at [**vineetinamdar.xyz**](https://vineetinamdar.xyz).

Built as a zero-dependency, single-file Vanilla JS, HTML5, CSS3, and WebGL2 application designed for fast load times, smooth 60fps motion, and effortless deployment on GitHub Pages.

## ✨ Key Features

* **WebGL2 Galaxy Background:** Interactive procedural starfield rendered on a full-bleed WebGL2 canvas.

* **3D Point-Cloud Portrait:** Interactive HTML5 Canvas hero portrait featuring cursor-tracking parallax and click-ripple physics.

* **Custom Motion Effects (Vanilla JS):**

  * **Glyph Lottery:** Scroll-triggered slot-reel character-spinning reveal on section headings (`IntersectionObserver`).

  * **Elastic Lettering:** Interactive, grab-and-fling rubber-band spring physics on the contact headline (`requestAnimationFrame`).

* **Frosted-Glass Project Showcase:** Monochrome dark-glass cards (`#050505` with `backdrop-filter: blur`) highlighting deployed AI and full-stack applications.

* **Chroma Grid Credentials & Lightbox:** Grayscale-to-color hover reveal grid with accent border glows and a full-resolution frosted-glass lightbox modal for inspecting certificates.

* **Accessible & Performant:** Respects `prefers-reduced-motion`, pauses idle physics loops automatically, and requires zero build steps or external frameworks.

## 🚀 Featured Projects

| Project | Stack | Links | 
| ----- | ----- | ----- | 
| **BriefReady** | Python, FastAPI, Gemini API, Tailwind CSS, Render | [Live Demo](https://briefready-8lkv.onrender.com) · [GitHub](https://github.com/vineetinamdarr/briefready) | 
| **PullLint** | FastAPI, React, TypeScript, PostgreSQL, Docker | [Live Demo](https://pull-lint.vercel.app/) · [GitHub](https://github.com/vineetinamdarr/PullLint) | 
| **TokenTrim** | Next.js, TypeScript, Gemini API, Neon PostgreSQL, Vercel | [Live Demo](https://tokentrim-self.vercel.app) · [GitHub](https://github.com/vineetinamdarr/tokentrim) | 
| **Nestify** | Python, FastAPI, SQLAlchemy, Neon PostgreSQL, Render | [Live Demo](https://nestify-4935.onrender.com/) · [GitHub](https://github.com/vineetinamdarr/Nestify) | 
| **Neon Tether: Velocity Overdrive** | HTML5 Canvas, JavaScript, Web Audio API | [Play Now](https://vineetinamdarr.github.io/Neon-Tether/) · [GitHub](https://github.com/vineetinamdarr/Neon-Tether) | 
| **StudyForge** | HTML5, React, CSS3, GitHub Pages | [Live Demo](https://vineetinamdarr.github.io/StudyForge/) · [GitHub](https://github.com/vineetinamdarr/StudyForge) | 

## 📁 Project Structure

```
.
├── index.html          # Complete single-file application (HTML, CSS, WebGL2 & JS)
├── CNAME               # Custom domain configuration (vineetinamdar.xyz)
├── certs/              # Local certificate & badge assets for the Chroma Grid
│   ├── young-turks.png
│   ├── aws-genai.png
│   ├── langgraph.png
│   ├── ibm-ai.png
│   └── iitm-dsai.jpg
└── README.md

```

## 🛠️ Running Locally

Because browsers restrict certain local asset paths and WebGL features over `file://`, run a lightweight local server from the repository root:

### Using Python

```
python -m http.server 8000

```

Then open `http://localhost:8000` in your browser.

### Using VS Code

1. Install the **Live Server** extension.

2. Right-click `index.html` and select **Open with Live Server**.

## 🌐 Deployment

This site is deployed automatically via **GitHub Pages** from the `main` branch and served over the custom domain configured in `CNAME` (`vineetinamdar.xyz`).

## 📬 Contact

* **Website:** [vineetinamdar.xyz](https://vineetinamdar.xyz)

* **GitHub:** [@vineetinamdarr](https://github.com/vineetinamdarr)