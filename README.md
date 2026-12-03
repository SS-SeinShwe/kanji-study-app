# Kanji Study App

A static Japanese kanji study app with Burmese meanings, example sentences, quizzes, favorites, answer history, and speech synthesis.

## Run locally

Open `index.html` in a modern browser. No build step or external dependencies are required.

The app also includes:

- `list.html` for lesson vocabulary and examples
- `study.html` for the large-screen study view
- `wrong-answers.html` for answer statistics and wrong-answer history
- `stroke-order.html` for stroke-order lookup

Quiz progress, favorites, wrong answers, and answer statistics are stored in the browser's local storage and are not synced between devices. Pronunciation uses the browser's Japanese speech voice, if available.

## Publish with GitHub Pages

The site is configured to deploy on every push to `main`. Before the first deployment, open the repository's **Settings → Pages** and set **Source** to **GitHub Actions**. If the first workflow run failed before Pages was enabled, rerun it from the **Actions** tab.

Once enabled, the site will be available at <https://ss-seinshwe.github.io/kanji-study-app/>.

The deployment includes the HTML and JavaScript app files but excludes the PNG lesson-source images, whose rights are separate from the application license. The optional source-photo section hides itself if its images are unavailable.

## License

The MIT License in `LICENSE` applies to the original application code only. Lesson data and image assets are not covered by that license; their applicable rights remain with their respective owners.
