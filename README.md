# gkreindler.github.io

Source for Gabriel Kreindler's academic website, built with [Hugo](https://gohugo.io/) and a modified copy of the [Academimal](https://github.com/yangl1996/academimal) theme. GitHub rebuilds and publishes the site about a minute after every change to the `main` branch. Progress shows under the **Actions** tab.

All routine edits can be made on github.com: open a file, click the pencil icon, edit, and click **Commit changes**.

## Where things live

| What | File |
|---|---|
| Name, title, photo, email, CV and GitHub links, browser-tab tagline | `hugo.toml` (under `[params]`) |
| Bio | `content/sections/aboutme.md` |
| Working papers | `data/working_papers/list.yaml` |
| Work in progress | `data/work_in_progress/list.yaml` |
| Publications | `data/publications/list.yaml` |
| Non-refereed publications | `data/other_publications/list.yaml` |
| Permanent working papers | `data/permanent_working_papers/list.yaml` |
| Software | `data/software/list.yaml` |
| Photo | `static/headshot.jpg` |
| PDFs (CV and papers) | `static/pdf/` |

## Adding a paper

Paste a block like this into the right list file. Papers appear in the order of the file, so new papers usually go at the top, right under `works:`.

```yaml
- title: "Paper Title"
  pdf: "https://link-to-the-paper.pdf"
  coauthors: "Coauthor A and Coauthor B"
  status: "January 2027 (revise and resubmit, *Econometrica*)"
  links:
    - text: "NBER Working Paper"
      url: "https://www.nber.org/papers/w00000"
    - text: "Data and Code"
      url: "https://www.openicpsr.org/..."
  abstract: >
    Abstract text on one or more lines, indented by four spaces.
```

Only `title` is required. The other fields are optional:

| Field | Shown as |
|---|---|
| `pdf` | Link on the paper title |
| `coauthors` | "(with ...)" under the title |
| `authors` | Full author line, shown as written (for random-order lists) |
| `journal` | Journal line, in italics |
| `doi` | Link shown after the journal line (give the full address, e.g. `https://doi.org/10.3982/ECTA18422`) |
| `status` | Date or status line, e.g. "R&R, *Econometrica*" |
| `links` | Row of links (NBER, appendix, data and code, slides) |
| `press` | "Press coverage:" line |
| `abstract` | Click-to-expand abstract |

Text fields accept Markdown: `*italics*` and `[link text](https://...)`.

**Things to watch in these files**

- Indentation matters. Keep the spacing exactly as in the existing entries (2 spaces before field names, 4 spaces before `text:`/`url:` in links and before abstract text).
- Wrap titles and other single-line values in double quotes. If a title itself contains a double quote, use curly quotes (“ ”) instead.
- Keep the `>` after `abstract:`.

If a change breaks the build, the Actions tab shows a red ✗, and the live site keeps its previous version until the file is fixed.

## Common updates

- **A paper gets published:** cut its block from `working_papers/list.yaml`, paste it into `publications/list.yaml`, add `journal:` and `doi:` lines, and update `status` or delete it. Point `pdf:` at the journal page (the DOI address) and move the paper's own PDF to an "Ungated" item at the top of `links`. Publication links follow the order Ungated, Appendix, NBER Working Paper, NBER Digest, Data and Code. Press coverage goes in `press`.
- **New replication package:** add a "Data and Code" item under the paper's `links`.
- **New CV:** upload the new file to `static/pdf/` as `kreindler-cv.pdf` (Add file → Upload files). It replaces the old file, and the link stays the same.
- **New or revised paper PDF:** upload it to `static/pdf/` and set the paper's `pdf:` field to `/pdf/filename.pdf`. A file with the same name as an existing one replaces it, so a revised draft needs no other edit. Files uploaded through the browser must be under 25 MB each.
- **Rename, reorder, add or remove a section:** edit the `[[params.sections]]` blocks in `hugo.toml`. A new section also needs a folder under `data/` with a `list.yaml` file.

## Previewing locally (optional)

Install Hugo, then run `hugo server` in this folder and open http://localhost:1313.

## Credits

Theme: Academimal by Lei Yang, MIT License (see `themes/academimal/LICENSE`), based on the Minimal theme by orderedlist.
