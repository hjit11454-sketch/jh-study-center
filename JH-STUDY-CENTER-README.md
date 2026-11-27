# JH Study Center

A responsive HTML, CSS and JavaScript starter website for **JH Study Center**, an educational and competitive-exam preparation platform.

## Included now

- Responsive home page with Royal Blue, White and Orange visual system
- Courses, study materials, current affairs, announcements and student dashboard sections
- Mobile navigation
- Accessible demo MCQ practice test with timer, answer feedback and score calculation
- SEO basics: page title, description, semantic sections and responsive layout
- Clear notices where a real backend is required

## Important functional boundary

The included quiz uses a clearly labelled demo question bank stored in `app.js`. It calculates the result locally in the browser. It is not a substitute for a secure production question database.

These features require a backend, database, authentication or file storage before being used with real student data:

1. Student registration, login, password recovery and session management
2. Saving progress, test history and performance reports
3. Secure admin dashboard and role-based permissions
4. Uploading and serving PDF study materials
5. Live current-affairs publishing and announcements
6. A larger question bank, exam-wise mock tests and server-side result storage

A practical production architecture would use a secure authentication service, a relational database for users, courses, questions and results, and private or access-controlled file storage for PDFs. Do not store passwords in front-end JavaScript.

## Run locally

Open `index.html` in a browser. For best results, use a local development server such as VS Code Live Server.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `jh-study-center`.
2. Upload `index.html`, `styles.css`, `app.js` and this README file to the repository root.
3. Open the repository's **Settings**, then **Pages**.
4. Under the publishing source, choose **Deploy from a branch**, select the default branch and the root folder, then save.
5. GitHub will provide the published Pages address after the deployment completes.
6. For a custom domain, add it in the Pages settings and follow the DNS values GitHub displays. Keep the domain's security setting enabled.

GitHub Pages is suitable for this front-end version. It does not run a database, private admin area, secure login system or server-side API. Add a backend before collecting personal student information.

## Suggested next build

- Add a real authentication and database layer
- Create separate exam landing pages and an admin content workflow
- Replace demo material links with controlled file storage
- Add analytics and consent-aware privacy pages
- Add Bengali translations and structured exam metadata
