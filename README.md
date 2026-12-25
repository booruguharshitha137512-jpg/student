# Student Career & Internship Hub

A responsive static website that brings student career guidance, internship pathways, learning resources and job-search links together.

## Live website

https://booruguharshitha137512-jpg.github.io/student/

## Features

- Responsive navigation for desktop and mobile
- Internship pathway cards with a client-side search filter
- Career preparation checklist
- Learning links for web development, Python and career skills
- Job and internship resource links
- Student interest and contact form demonstrations
- GitHub Actions workflow that publishes the site to GitHub Pages

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- GitHub Actions
- GitHub Pages

No build tool or package installation is required.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.

The site uses relative paths to `style.css` and `script.js`.

## Deployment

The workflow is stored at `.github/workflows/pages.yml`.

- Pushes to the `main` branch trigger deployment.
- The workflow prepares the static files, uploads a Pages artifact and deploys it.
- The repository's Pages source should be configured as **GitHub Actions**.

To check deployment status, open the repository's **Actions** tab.

## Forms and data handling

The student interest and contact forms are demonstration interfaces only. They do not submit, transmit or store form entries. Do not enter real personal information.

To accept real submissions, the project owner or school should first select an approved backend, review its privacy and security terms, obtain any required school/guardian approval, publish a privacy notice, and implement appropriate access controls and data-retention rules. Do not collect unnecessary student information.

## Internship information

The internship pathway cards are examples for learning and portfolio planning; they are not vacancy announcements. For current opportunities, visit the [AICTE National Internship Portal](https://internship.aicte-india.org/) and verify eligibility, deadlines and employer details directly. Never pay a recruiter to apply.

## Suggested future improvements

- Connect a school-approved form backend with a privacy notice
- Add an administrator-managed internship listing process
- Add accessibility and cross-browser testing
- Add screenshots of the finished site to this README

## License

No license has been specified. Add a license before allowing reuse of this project.
