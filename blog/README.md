# Blog

Listicle posts for Taskpend (SEO + AI-answer focused).

## Convention

- One file per post: `blog/<slug>.md`.
- Front matter keys: `title`, `seoTitle`, `description`, `slug`, `date`, `readTime`, `keywords`, `faq` (question/answer pairs, used for FAQ schema), `template` (slug of a folder under `templates/`, when the post showcases one).
- Every post is registered in `blog/index.json`.
- Templates live in `templates/<slug>/` with `template.md` (paste-ready outline) and `template.json` (structure the Taskpend MCP tools can create).
- Posts show the template in a "Template" section with the outline inline and a link to the folder.
