# Prepare and Submit Your Course Repository

## Goal
Make the public repository reviewable from a fresh clone: README index, all module tags, complete evidence files, no secrets, and submit the URL.

## Steps taken
1. Updated README.md with contents, prerequisites, the three check commands, an engagement-document index and a module folder/tag table.
2. Ran the tag check and evidence heading check; fixed any gaps.
3. Confirmed .gitignore covers .env files, dependencies and build output; ran gitleaks.
4. Ran `git pull` in the fresh clone and followed only the README on GitHub, checking every link, table and Mermaid diagram.
5. Fixed the hardest thing for a reviewer to follow (see Observations).
6. Tagged module-07, pushed, confirmed the repo is public in a private window and submitted the URL.

## Commands
```
$ git ls-remote --tags origin 'module-*'
<paste output>

$ for f in docs/[0-9][0-9]-*/*.md; do for h in "## Goal" "## Steps taken" "## Commands" "## Results" "## Observations"; do grep -q "^$h" "$f" || echo "$f is missing: $h"; done; done
<paste output — should be empty>

$ gitleaks git .
<paste output>
```

## Results
- Tag check: <module-01 … module-06 listed; module-07 pushed after this commit>
- Heading check: <printed nothing>
- gitleaks: <"no leaks found">
- Fresh-clone review: <all links work / list fixes>; all tables and Mermaid diagrams render on GitHub.
- Repository public: confirmed in a private browser window.
- Submitted URL: https://github.com/ChrisUno/forward-deployed-engineering-in-practice

## Observations
The hardest thing for a reviewer to follow was <e.g. which documents belong to which module, because the engagement docs sit flat in docs/>. I fixed it by <e.g. numbering the README document list in reading order and adding the module table with tag links>.