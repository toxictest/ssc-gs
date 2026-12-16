# Publish SSC Practice Studio with GitHub Pages

The GitHub Pages ZIP is the upload package. It contains the complete self-contained quiz hub and the standalone quizzes. The separate Studio ZIP also includes offline workbooks and original reference files. The upload package excludes original PDFs and research workbooks.

1. Extract the GitHub Pages ZIP. In your repository, upload the extracted contents at the root of the `main` branch. `index.html` must appear at the repository root, not inside a wrapper folder. Keep `.nojekyll` beside it.
2. Open the repository’s **Settings → Pages**. Select **Deploy from a branch**, then **main** and **/ (root)**. Save.
3. Open the Pages address shown by GitHub when deployment is successful. Click a subject, try a test, and confirm the topic and language controls work. If the old site used a different origin, its browser-local scores do not automatically migrate.

Use your own signed-in GitHub session to upload or authenticate locally using GitHub CLI’s browser sign-in. Do not paste credentials into a chat, a command saved in history, the repository URL, or any uploaded file. A leaked token should be revoked in GitHub’s **Settings → Developer settings → Personal access tokens**.
