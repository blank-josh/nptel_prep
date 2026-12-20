# NPTEL Practice & Study Hub: Sustainable Transportation Systems

> An interactive browser-based study companion for the NPTEL Sustainable Transportation Systems course.

This repository contains a static web application for studying course material and practising assignment questions. It organizes learning content by week and lecture, then provides quizzes and flashcards for revision.

## Learning features

### Study material

- Course notes organized across 12 weeks and 60 lectures
- Search across lecture topics, key terms, and case studies
- Week-based filtering and expandable study sections
- Glossary of acronyms and important terms
- 80 interactive 3D flashcards with flip, navigation, and shuffle controls

### Practice and assessment

- 120 multiple-choice questions organized by week
- Practice mode with immediate answer feedback
- Quiz mode with review at the end
- Timed mock-test mode
- Mistake tracking using browser local storage
- Keyboard controls for answering and navigating questions

The project documentation describes material organized from the NPTEL course book and assignment content. Check source references against the original course material before reusing excerpts outside the application.

## Tech stack

- HTML
- CSS
- Vanilla JavaScript
- JSON data files
- Browser localStorage

No Node.js build step is required.

## Run locally

```bash
git clone https://github.com/blank-josh/nptel_prep.git
cd nptel_prep
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser. You can also open `index.html` directly.

## Deploy with GitHub Pages

1. Open the repository **Settings**.
2. Navigate to **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and repository root (`/ `).
5. Save to publish the site.

The published URL follows:

```text
https://blank-josh.github.io/nptel_prep/
```

## Repository structure

```text
.
├── index.html
├── style.css
├── app.js
├── data/
│   ├── questions.json
│   ├── questions.js
│   ├── study_material.json
│   └── study_material.js
└── assets/
```

## Data and privacy

Mistake tracking is stored in the browser's local storage. Clearing browser site data may remove that progress. The current project documentation does not describe account-based or server-side progress synchronization.

## License

No license file is currently listed. Add an explicit license before inviting external reuse or contributions.
