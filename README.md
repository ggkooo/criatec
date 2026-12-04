<div align="center">

# Criatec

**Workspace that groups every Criatec repository**

![Repositories](https://img.shields.io/badge/repositories-2-blue)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)

</div>

---

## Overview

Criatec is the technology business incubator of UNIJUÍ, in Ijuí and Santa Rosa (RS, Brazil). This repository doesn't hold any code of its own: it pins each project as a Git submodule, so the whole platform can be cloned, browsed and kept in sync from a single place.

## Repositories

| Repository | Description | Stack |
|---|---|---|
| [`b-criatec`](https://github.com/ggkooo/b-criatec) | API for the website content | Laravel 13, PHP 8.5, PostgreSQL |
| [`f-criatec`](https://github.com/ggkooo/f-criatec) | Institutional website | React 19, TypeScript, Vite, Tailwind CSS |

The prefix tells the role of each repository: `b-` backend, `f-` frontend. Both are private and in early development.

## Project structure

```
criatec/
├── b-criatec/   # API
└── f-criatec/   # Website
```

## Getting started

Requires Git with SSH access to the repositories above.

```bash
git clone --recurse-submodules git@github.com:ggkooo/criatec.git
cd criatec
```

Already cloned without the submodules:

```bash
git submodule update --init
```

Each repository has its own README.

## Updating the pinned versions

Each submodule is pinned to a specific commit. To move them all to the latest commit of their branch and record it here:

```bash
git submodule update --remote
git add b-criatec f-criatec
git commit -m "chore: update the repositories"
```

## License

Private and proprietary.
