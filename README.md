# Notopia slides

A 30-slide Slidev presentation for **Đồ án 2 · SE122.R11**, covering the SE121
foundation, new technologies, workspace subscriptions, AI, and development deployment.
English slide text, brief Vietnamese presenter notes, screenshots, and six playable
demonstrations. The reference in `se121-slide/` is unchanged.

## Getting started

Use the Node.js version in `.tool-versions` and pnpm 10.33.4 (also pinned in
`package.json`). With mise installed, run `mise trust` and `mise install`.

```sh
pnpm install
pnpm dev
```

Open <http://localhost:3030>.

## Editing slides

- `slides.md`: deck settings, cover, roadmap, and page imports.
- `pages/da2-*.md`: the complete presentation and Vietnamese presenter notes.
- `components/CaptureFrame.vue`: screenshot placeholder / image component.
- `components/DemoFrame.vue`: recorded video / poster / placeholder component.
- `components/TechnologyOverview.vue`: selected existing technologies.
- `public/`: place your screenshots here, e.g. `public/screenshots/workspace.png`.
- `style.css`: deck styling.
- `slide-top.vue`: per-slide footer and page numbers, including PDF export.
- `slide-content.md`: detailed content draft and capture checklist.
- `screenshot-checklist.md`: exact pictures to capture, filenames, and slide numbers.
- `media-capture-plan.md`: existing recording placements and demo review steps.
- `presentation-content.md`: research evidence and claim boundaries.
- `.agents/`: the reference project's Slidev skill.

The older template and `progress-*.md` pages remain in `pages/` but are not imported.
Course, presenters, student IDs, and supervisor are filled in on the cover.

### Add your images

Find a `<CaptureFrame>` in a `pages/da2-*.md` file and add `src`:

```vue
<CaptureFrame
  label="Workspace & collaborative editor"
  src="/screenshots/workspace.png"
/>
```

Keep the file under `public/screenshots/`; omit `public` from the URL.
The component shows a labeled placeholder until `src` is provided. Screenshots
are contained without cropping. No screenshots or generated images are required
to run or build the deck. Redact credentials, private notes, and payment identifiers.

All five image slots are filled. The missing billing screenshot was extracted
from `ShowManageSubscription.mp4`; the workspace recap reuses the SE121 editor.
`LogTrace.png` shows a Tempo trace, so the slide labels it as a trace example.

### Add your recorded demonstrations

Put sanitized H.264 MP4 clips in `public/videos/`. Add `src` and a `poster` to the
matching `<DemoFrame>` in `pages/da2-billing.md` or `pages/da2-ai.md`:

```vue
<DemoFrame
  label="AIEditFile"
  src="/videos/ai-edit-file.mp4"
  poster="/screenshots/ai-edit-review.png"
/>
```

Set only `poster` for a still-image fallback. Video controls are manual; a poster
is provided for PDF export. The six finished clips are in `public/demos/`, with
matching posters in `public/screenshots/`. Browser bars are cropped, audio is
removed, and the inline clip skips its first five seconds of recorder setup.
Use the video fullscreen control for detailed demonstrations.

The original uploads are preserved. **Before publishing**, remove the original
root-level MP4s from the publishable `public/` directory: their browser bars show
session URLs, and Slidev copies all public files to `dist/`. Use the cropped
`demos/` copies for presentation; cropping does not sanitize the original files.
The videos also show a catalog “published notes” allowance; publishing remains
unimplemented and is not a demonstrated capability.

Use Slidev's presenter mode to see the Vietnamese bullet notes. All 30 slides
belong to the main talk; slide 30 is Thank You, with no Q&A appendices.

## Build and export

```sh
pnpm build
pnpm export
```

The static site is written to `dist/`; PDF export creates `notopia-slide.pdf`.
If Chromium is missing, run `pnpm exec playwright install chromium` first.

The copied GitHub Actions workflow builds and deploys GitHub Pages under
`/notopia-slide/` and attaches the PDF to tagged releases. Change its `--base`
path if your repository has a different name.

Learn more at <https://sli.dev/>.
