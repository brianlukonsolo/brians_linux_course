<p align="center"><img src="docs/site/logo.svg" width="90" alt="Brian’s Linux Course project mark"></p>

<p align="center">🌐 <strong><a href="https://brianlukonsolo.github.io/brians_linux_course/">Open the live project page →</a></strong></p>

<p align="center"><img src="docs/site/preview.gif" width="800" alt="Recorded browser companion preview for Brian’s Linux Course; no backend execution is implied"></p>

# Brian’s Linux Course

A five-lesson Linux learning collection with Alpine Docker environments. Explore directories, commands, users, permissions, pipelines and processes in a controlled workspace.

## 🚀 Run locally

```text
git clone https://github.com/brianlukonsolo/brians_linux_course.git
cd brians_linux_course/lesson1-filesystem
docker compose up -d
docker compose exec lesson ash
# Stop from the host: docker compose down
```

Run commands in the intended lesson workspace. Some account-management commands differ between Alpine BusyBox and other distributions. The browser calculator is a small model, not a terminal.

## 🌐 GitHub Pages

The [live project page](https://brianlukonsolo.github.io/brians_linux_course/) publishes from **`main` → `/docs`**. Its browser companion is static; use the original application instructions for backend, model, database or compiler execution. Edit `docs/index.html` and `docs/site/` to update the site. The project logo and GIF above preview the browser page.
