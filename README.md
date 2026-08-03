# Git and GitHub CLI Beginner Glossaries

Two beginner-friendly reference guides for learning Git and the GitHub CLI. Each guide is available as editable LaTeX source and as a compiled PDF.

## Guides

| Guide | PDF | LaTeX source |
| --- | --- | --- |
| Git Terms and Important Commands | [Read the PDF](git-terms-and-commands.pdf) | [View the source](git-terms-and-commands.tex) |
| GitHub CLI Terms and Command Glossary | [Read the PDF](github-cli-glossary.pdf) | [View the source](github-cli-glossary.tex) |

The Git guide explains the working tree, staging area, commits, branches, remotes, recovery, and important everyday commands. The GitHub CLI guide distinguishes Git from GitHub, defines collaboration and automation terminology, and maps the complete built-in command tree exposed by GitHub CLI 2.90.0.

## Build the PDFs

The documents use `pdflatex` and common TeX Live packages. Run each command twice so the table of contents and internal references are current:

```sh
pdflatex -interaction=nonstopmode -halt-on-error git-terms-and-commands.tex
pdflatex -interaction=nonstopmode -halt-on-error git-terms-and-commands.tex

pdflatex -interaction=nonstopmode -halt-on-error github-cli-glossary.tex
pdflatex -interaction=nonstopmode -halt-on-error github-cli-glossary.tex
```

Generated LaTeX intermediate files are ignored; the finished PDFs are intentionally versioned.

## Sources and scope

The guides were developed from the locally installed command help:

```sh
git --help
git help -a
git help -g

gh --help
gh help reference
```

The source documents also link to the official Git and GitHub CLI manuals. Command behavior can change between software versions, so use `git help COMMAND` or `gh COMMAND --help` for the exact behavior of an installed version.

Examples use fictional names, placeholder repositories, and non-secret sample values. Do not paste real credentials into commands, source files, issues, or documentation.
