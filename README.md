# Victorino Lavida · Portfolio

Source code for [victorinolavida.com](https://victorinolavida.com), my personal portfolio. It is a static site covering my work experience, projects, and background as a backend engineer, with case study pages for the main projects.

Built with [Astro](https://astro.build), TypeScript, and plain CSS, and deployed on [Vercel](https://vercel.com).

## Getting started

You need Node.js 22.13 or later and [pnpm](https://pnpm.io) 11.

```sh
git clone https://github.com/Victorinolavida/portafolio.git
cd portafolio
pnpm install
cp .env.example .env
pnpm dev
```

The site runs at `http://localhost:4321`. The values in `.env` are optional.

## Commands

| Command        | Action                                             |
| :------------- | :------------------------------------------------- |
| `pnpm dev`     | Start the local dev server                         |
| `pnpm build`   | Type-check, then build the site to `./dist/`       |
| `pnpm preview` | Serve the production build locally                 |
| `pnpm lint`    | Check formatting with Prettier                     |
| `pnpm format`  | Format all files with Prettier                     |
| `pnpm astro`   | Run Astro CLI commands, such as `pnpm astro check` |

## Project structure

```text
├── public/               Static files: photos, icons, fonts
├── src/
│   ├── components/       Page sections and shared components
│   │   └── Project/      Technology icons and standalone project cards
│   ├── content/data.ts   Work experience entries
│   ├── layouts/          Shared page layout, including click tracking
│   ├── pages/            Home page and project case studies
│   ├── styles/           One stylesheet per section, loaded by global.css
│   ├── types/            Shared TypeScript types
│   └── consts.ts         Site title, description, and social links
├── .env.example          Environment variable template
└── astro.config.mjs      Site URL and Astro integrations
```

## Updating content

| To change                            | Edit                                |
| :----------------------------------- | :---------------------------------- |
| Work experience                      | `src/content/data.ts`               |
| Projects                             | `src/components/Projects.astro`     |
| Project case studies                 | `src/pages/projects/`               |
| Introduction                         | `src/components/Introduction.astro` |
| About                                | `src/components/AboutMe.astro`      |
| Sponsors                             | `src/components/Sponsors.astro`     |
| Site title, description, social URLs | `src/consts.ts`                     |

A project can include a demo video. Set `video` to its URL without a file extension and host both a `.webm` and an `.mp4` version, or use a full `.mp4` URL to offer only that file. To add a case study, create a page in `src/pages/projects/` with `CaseStudyLayout` and set `caseStudy` to its path. If the app is running somewhere, set `liveDemo` to its URL in both places to show a link to it.

## Environment variables

| Variable                  | Purpose                                                            | Default |
| :------------------------ | :----------------------------------------------------------------- | :------ |
| `CV_URL`                  | Public HTTP or HTTPS URL of the CV. The button is hidden if unset. | Unset   |
| `PUBLIC_ENABLE_ANALYTICS` | Set to `true` to load Google Analytics.                            | `false` |

Both values are read at build time and end up in the public page, so they must not contain secrets. Changing either one requires a new deployment.

For `CV_URL`, configure the file host to return `Content-Disposition: attachment`. Otherwise, the browser may open the CV instead of downloading it.

## Analytics

Vercel Analytics is always included. Google Analytics loads only when `PUBLIC_ENABLE_ANALYTICS` is `true`, so leave it off locally and in preview deployments.

When Google Analytics is enabled, the site sends these events:

| Event                      | Trigger                                  | Parameter      |
| :------------------------- | :--------------------------------------- | :------------- |
| `cv_download`              | Click on Download CV                     | None           |
| `contact_email_click`      | Click on the email address               | None           |
| `social_link_click`        | Click on a GitHub or LinkedIn link       | `platform`     |
| `project_link_click`       | Click on a project's GitHub link         | `project_name` |
| `case_study_click`         | Click on a project's case study link     | `project_name` |
| `live_demo_click`          | Click on a project's live demo link      | `project_name` |
| `section_navigation_click` | Click on a link to a section of the page | `section`      |

To see the parameters in reports, register `platform`, `project_name`, and `section` in Google Analytics under **Admin > Custom definitions**, as custom dimensions with the event scope. Without this, reports show how many clicks there were, but not which project, platform, or section they were for.

`cv_download` counts clicks, not completed downloads. Browser settings and extensions can block any of these events.

To track another link, add `data-analytics-event` and, optionally, `data-analytics-value` to it. A new event that sends a value also needs a parameter name in the click handler in `src/layouts/BaseLayout.astro`.

## Deployment

The site is hosted on Vercel. Set the environment variables in the project's **Settings > Environment Variables**, then redeploy for them to take effect.

## Credit

The project started from Astro's blog template, which is based on [Bear Blog](https://github.com/HermanMartinus/bearblog/).
