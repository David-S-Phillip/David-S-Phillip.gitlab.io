# David Phillip — Developer Portfolio

A clean, dark-themed static portfolio built with HTML and CSS and hosted on **GitHub Pages**.

**Live site:** [david-s-phillip.github.io](https://david-s-phillip.github.io/David-S-Phillip.gitlab.io/)

## What I Learned
Even as someone focused on backend development (Java, Python, SQL, Docker), putting this site together gave me a much better appreciation for frontend fundamentals and how people actually experience your work:

* **Start simple and evolve over time:** Instead of over-engineering a complex site upfront, shipping a clean v1.0 that clearly shows my projects, stack, and contact details is much more useful—and easier to build on later.
* **Deploying on GitHub Pages (static vs. backend):** This was my first deployment on GitHub Pages, and it was surprisingly straightforward to set up. It also reinforced the difference between static hosting—which only serves HTML, CSS, JS, and images with no backend—and dynamic hosts like Render for running Java/Docker backends.
* **Handling images & sizing:** Working with different screenshot aspect ratios (wide terminal outputs vs. taller web UIs) taught me how `object-fit: contain`, fixed heights, and relative paths behave across browsers and case-sensitive environments like Linux and GitHub Pages.
* **How static contact forms work (Formspree):** I learned how a static HTML/CSS site without a backend server can use a service like Formspree as a middleman to handle `POST` submissions and forward them to email. I kept it out of v1.0 to keep things simple, and plan to wire it up in a future update.
* **Small details matter:** Things like proper relative paths, adding a `.gitignore` for `.idea/`, using `rel="noopener noreferrer"` on external links, and keeping layouts readable on different screen sizes all add up.

## How This Was Built

I built this portfolio collaboratively using **Gemini** as a guide for layout, CSS styling, and debugging paths. The project content, screenshots, architecture decisions, and final setup are my own—I just used AI to speed up the frontend parts while I keep my main focus on backend engineering.

## Planned Improvements (v1.2+)

* Implement the **Formspree** contact form properly (with in-page submission feedback).
* Crop/standardize project screenshots and refine the responsive layout.
* Add more projects and live demos as I build them.