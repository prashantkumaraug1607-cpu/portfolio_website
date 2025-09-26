# 🚀 Dynamic Developer Portfolio Website

<p align="center"><img src="./assests/images/hero.gif" alt="Developer Portfolio Website Banner" width="700"></p>

## Short Description
This repository hosts a cutting-edge, dynamic personal portfolio website designed to showcase a developer's skills, projects, and professional experience with elegance and interactive flair. Built with modern web technologies, it provides a compelling digital resume that captivates prospective employers and collaborators.

## ✨ Key Features
*   **Interactive Project Showcase:** A dedicated section (`projects/`) to dynamically list and detail development projects, leveraging `projects.json` for easy content management.
*   **Detailed Experience Timeline:** Presents professional journey and roles in an organized, engaging format (`experience/`).
*   **Comprehensive Skill Matrix:** Structured presentation of technical proficiencies, likely powered by `skills.json`.
*   **Integrated Resume:** Direct access to a downloadable `resume.pdf`, ensuring instant availability for recruiters.
*   **Modern & Responsive Design:** Utilizes `assests/css/style.css` and various image assets for a sleek, adaptive user interface.
*   **Smooth User Experience:** Enhanced with JavaScript (`assests/js/app.js`, `assests/js/script.js`, `assests/js/particles.min.js`) for interactive elements and visual effects.
*   **Custom 404 Page:** A branded error page (`404.html`, `assests/css/404.css`, `assests/js/404.js`) for a consistent user experience.
*   **Automated CI/CD Workflow:** Ensures seamless deployment and continuous integration through GitHub Actions (`.github/workflows/ci-cd.yml`).

## Who is this for?
This portfolio is ideal for:
*   **Job Seekers:** Developers looking to present their work, skills, and experience to potential employers.
*   **Freelancers:** Individuals seeking to attract clients by showcasing their capabilities and past projects.
*   **Tech Enthusiasts:** Anyone interested in modern web development practices and clean, maintainable code for personal branding.
*   **Recruiters & Hiring Managers:** A clear, concise, and interactive overview of a candidate's technical prowess and accomplishments.

## Technology Stack & Architecture
This project is engineered with a robust and widely adopted set of web technologies, ensuring high performance, maintainability, and broad browser compatibility.

*   **Frontend:**
    *   **HTML5:** For semantic structure and content organization.
    *   **CSS3:** Styling using `assests/css/style.css` and `assests/css/404.css` for a visually appealing and responsive layout.
    *   **JavaScript:** Core interactivity and dynamic content loading, powered by `assests/js/app.js`, `assests/js/script.js`, and `assests/js/particles.min.js` for engaging visual effects.
*   **Content Management:** JSON files (`projects/projects.json`, `skills.json`) are used for structured data, making content updates straightforward.
*   **Deployment:** Utilizes GitHub Actions for Continuous Integration and Continuous Deployment (CI/CD), automating the build and deployment process.

## 📊 Architecture & Database Schema
This project is a static, client-side rendered application, therefore it does not utilize a database. The architecture focuses on delivering a responsive and interactive user experience directly within the browser.

```mermaid
graph TD
    A["User (Browser)"] --> B["Loads index.html"];
    B --> C{"Navigates Website"};
    C -- "View Projects" --> D["projects/index.html"];
    D --> D_DATA["projects/projects.json"];
    C -- "View Experience" --> E["experience/index.html"];
    C -- "View Skills" --> F["skills.json"];
    C -- "Download Resume" --> G["assests/resume.pdf"];
    B & C --> H["assests/css/*.css"];
    B & C --> I["assests/js/*.js"];
    J["Developer Pushes Code"] --> K["GitHub Actions (ci-cd.yml)"];
    K --> L["Automated Deployment"];
    L --> M["Live Portfolio Website"];
```

## ⚡ Quick Start Guide
Getting this portfolio up and running is straightforward.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/prashantkumaraug1607-cpu/portfolio_website.git
    cd portfolio_website
    ```
2.  **Open in your browser:**
    Simply open the `index.html` file in your preferred web browser:
    ```bash
    # On macOS
    open index.html
    # On Windows
    start index.html
    # Or navigate directly via your file explorer
    ```
3.  **Customize (Optional):**
    *   Edit `projects/projects.json` to update your project details.
    *   Modify `skills.json` to reflect your skill set.
    *   Replace `assests/resume.pdf` with your own resume.
    *   Update image assets in `assests/images/` and content in HTML files.

## 📜 License
This project is licensed under the terms of the LICENSE file, which can be found in the root of this repository.