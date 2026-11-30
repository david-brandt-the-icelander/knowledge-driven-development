# Agent instructions

This repository is the canonical statement of knowledge-driven development: [README.md](README.md), the numbered documents and [templates/](templates/). The convention is superseded and the repository stays as it was written, so do not change what the documents say unless the owner asks. It is exempt from its own greps: every mark in it is an example or a definition.

## The zspace: this repository's description of itself

This repository describes itself in its zspace, `.zazzcat-com/zspace.json`, in the directory form: one document per file at `.zazzcat-com/parts/<area>/<id>.json` (the root area's files are directly in `parts/`). The areas are the root (`.`) and `templates`. The format is [the zspace metadata standard](https://zazzcat.com/pearls/zspace-metadata-standard.md); its section 6 says which kind of document to write for what, and sections 7 and 8 say when to use each and what to use instead. The skills in `Meta/Agents/Skills/` say how to write each kind, and `populate-dev` decides what an area needs.

The repository holds documents, with no code, nothing deployed and no state machine, so the root has a component diagram of the documents, `templates/`, `Meta/Agents` and what they point at outside the repository. The root and `templates` each have an `area` document; the root also holds the convention's decisions, references, contracts, limitations, glossary and backlog. `Meta/` is a copy and has no documents of its own.

- Read an area's documents before changing it. Update them in the same commit as what they describe, and delete one that stops applying.
- What a folder does, offers and exposes goes in its views (`use-case`, `user-journey`, `capability`, `feature`, `operation`); what it intends, promises and needs goes in knowledge documents. Wanted work, including a defect found in the documents, is a `backlog` record in the area that will own it, and a question only the owner can answer is a `decisions` record with `status: open`.
- Actors are records of the root's `actor` document, and other documents refer to them (`.#actor/<id>`). None is named yet, so there is no `actor` document.
- Your own fields are `x-<id>-<name>` (this repository's id is `icelander`); nothing else outside the standard's names is allowed.

Before finishing, run the checker from the repository root, with the `jsonschema` package installed:

```bash
python3 Meta/Agents/Zspace/check.py .zazzcat-com/zspace.json
```

The skills, the knowledge rules and the checker with its schemas come from <https://github.com/david-brandt-the-icelander/human-assisted-software-development> (`Agents/Skills`, `Agents/Knowledge`, `Agents/Zspace`). Change them there and copy them here, unchanged, so there is one version.
