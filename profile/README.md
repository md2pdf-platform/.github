![md2pdf-platform](../assets/readme/hero.svg)

# md2pdf-platform

One Markdown dialect, rendered identically on the web and in the terminal.
The md2pdf platform turns Markdown into deterministic PDF and standalone
HTML — same syntax, same output, everywhere.

## Projects

- **[md2pdf-web](https://github.com/md2pdf-platform/md2pdf-web)** — offline
  Markdown-to-PDF workspace. Edit, preview and export in the browser;
  installable PWA with live paginated preview, GFM, KaTeX and Mermaid.
- **[md2pdf-core](https://github.com/md2pdf-platform/md2pdf-core)** — the
  isomorphic Markdown pipeline shared by the web app and the CLI:
  remark/rehype dialect plugins, standalone HTML documents, print-ready CSS
  and deterministic Mermaid.
- **[md2pdf-cli](https://github.com/md2pdf-platform/md2pdf-cli)** — offline
  Markdown to PDF and standalone HTML CLI. Deterministic output via
  WeasyPrint, with batch globs and script-friendly stdin/stdout.

## How it fits together

`md2pdf-web` and `md2pdf-cli` both consume `@overklassniy/md2pdf-core` as a
git-tag semver dependency
(`github:md2pdf-platform/md2pdf-core#semver:^X`), so the Markdown dialect and
the document pipeline stay identical across applications — enforced by
golden-parity tests recorded from the web preview.

## License

All projects are released under the MIT license.
