# simple_portfolio

A simple, clean one-page personal portfolio website made for my final project in **CC1** at the **University of the Cordilleras**.

**Live Site:** https://easiestnobody.github.io/simple_portfolio/

---

## Overview

This portfolio is built using **pure HTML and CSS only**—with no JavaScript, no CSS frameworks, and no external libraries. It uses a centered card-based layout to present my background, academic achievements, projects, technical skills, goals, and contact information.

---

## Sections & Features

1. **Sticky Navigation Bar**
   - Fixed at the top of the page as you scroll, with CSS smooth scrolling (`scroll-behavior: smooth`) to **About**, **Experience**, **Projects**, **Tech Stack**, and **Contact**.
2. **Header Card**
   - Profile photo, name, location (Baguio City, Philippines), and role (*ICT–Programming Student / Aspiring Software Dev*).
   - **View Resume** button linking directly to `assets/resume.pdf`.
   - **Send Email** button that opens a CSS-only (`:target`) popup email form connected to FormSubmit (`clarkderick99@gmail.com`).
3. **About Me & Experience**
   - **About Me:** Academic background at Baguio College of Technology (BCT) and University of the Cordilleras, programming foundation, and capstone experience.
   - **Experience:** Summary of education, awards (Top 10 Schoolwide, Best in Programming, Best in Work Immersion, Best in TVL, 1st Honor Grade 11), and capstone work.
4. **Projects**
   - [Good Pizza, Great Pizza](https://easiestnobody.github.io/goodpizzagreatpizza/) — Fan-made web project built with HTML and CSS.
   - [Personal Portfolio](https://easiestnobody.github.io/portfolio/) — Earlier portfolio website practice.
   - [BCT Promotion Web](https://easiestnobody.github.io/bctpromotionweb/) — Promotional website for Baguio College of Technology.
   - **BCT Sleep Wellness Hub (Capstone Project)** — Web app for taking the PSQI questionnaire, tracking sleep quality, and reading sleep tips (built with HTML, CSS, JavaScript, PHP, and XAMPP; runs locally on XAMPP).
5. **Tech Stack**
   - **Can Manage:** C#, Java, JavaScript
   - **Entry Level:** HTML, CSS, Python
   - **Tools & Frameworks:** VS Code, GitHub, XAMPP
   - **Currently Learning:** Python, Java, HTML, CSS, JavaScript
6. **Goals, Social Links & Contact**
   - Career and learning goals, links to LinkedIn, Facebook, and GitHub, and a **Get in touch →** link opening the email popup.
7. **Footer**
   - `Clark Derick Tablac · Baguio City, Philippines`

---

## Built With

- **HTML5**
- **CSS3** (floats, card layout, `position: sticky`, `:target` modal, `scroll-behavior: smooth`)
- **FormSubmit** (for sending form submissions directly to email without JavaScript or a backend)

---

## Project Structure

```text
simple_portfolio/
├── index.html          # Main one-page portfolio
├── style.css           # Stylesheet for layout, cards, nav, and email popup
├── README.md           # Project documentation
└── assets/
    ├── profile.jpg     # Profile photo
    ├── resume.pdf      # Resume PDF
    ├── facebook.svg    # Facebook icon
    ├── github.svg      # GitHub icon
    └── linkedin.svg    # LinkedIn icon
```

---

## Running Locally

1. Clone or download the repository.
2. Open `index.html` directly in your browser, **or** place the folder in `htdocs/` (XAMPP) and visit `http://localhost/simple_portfolio/`.

---

## Author

**Clark Derick Tablac**  
Computer Science Student — University of the Cordilleras  
Baguio City, Philippines

- **Email:** clarkderick99@gmail.com
- **GitHub:** [github.com/EasiestNobody](https://github.com/EasiestNobody)
- **LinkedIn:** [Clark Derick Tablac](https://www.linkedin.com/in/clark-derick-tablac-96ba3a375/)
- **Facebook:** [Profile](https://www.facebook.com/profile.php?id=61585786963254)
