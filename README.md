# Kanji Study App

A static Japanese kanji study app with Burmese meanings, example sentences, quizzes, favorites, answer history, and speech synthesis.

## Run locally

Open `index.html` in a modern browser. No build step or external dependencies are required.

The app also includes:

- `list.html` for lesson vocabulary and examples
- `study.html` for the large-screen study view
- `answer.html` for answer statistics and correct/wrong answer history
- `stroke-order.html` for stroke-order lookup

Quiz progress, favorites, wrong answers, and answer statistics are stored in the browser's local storage and are not synced between devices. Pronunciation uses the browser's Japanese speech voice, if available.

## Publish with GitHub Pages

GitHub Pages publishes the `main` branch automatically after each push.

The site is available at <https://ss-seinshwe.github.io/kanji-study-app/>.

The published site excludes PNG lesson-source images, whose rights are separate from the application license. They remain available when running the app locally; the optional source-photo section hides itself online when the images are unavailable.

## License

The MIT License in `LICENSE` applies to the original application code only. Lesson data and image assets are not covered by that license; their applicable rights remain with their respective owners.
