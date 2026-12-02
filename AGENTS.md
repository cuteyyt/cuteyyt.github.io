# Personal homepage maintenance

This website inherits [pages/AGENTS.md](../AGENTS.md). Maintain it locally
and publish through GitHub Pages, independently of the research server.

## Content maintenance

- Maintain the resume's source and final PDF in the
  [resume repository](../../latex/resume/AGENTS.md). Link to the resume,
  papers and supplements using official sources, arXiv or confirmed shared files.
- To publish a revised PDF on Google Drive, upload the verified PDF as a new
  version of the file linked from the site. Open the same link while signed
  out and verify that it displays the revised PDF.
- When changing shared EditVerse3D resource links or formal citation information,
  check consistency with `../editverse3d.github.io/`.

## Local preview

Run from the repository root:

```bash
bundle exec jekyll build
python -m http.server 0 --bind 127.0.0.1 --directory _site
```

After source changes, rebuild before refreshing the preview. Keep temporary
review files in `output/`.

## Publication

`main` holds the source and `gh-pages` holds the generated site. Obtain
explicit user authorization before pushing source changes or deploying.
To deploy, run `bash ./deploy.sh` in Git Bash from the repository root with
a clean `main` working tree. Verify the deployment result and the live site.
