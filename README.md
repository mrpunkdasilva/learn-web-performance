# Learn Web Performance

A study repository about web performance: why speed matters, how it affects business metrics, and how to build faster applications.

## Structure

- `Writerside/` - documentation source written with JetBrains Writerside.
- `Writerside/resources/` - source PDFs for the case studies and the Deloitte report.
- `projects/domus-1/` - a React and TypeScript application used as a practice project for performance experiments.

## Documentation index

The documentation follows the Writerside table of contents defined in `Writerside/lwp.tree`, with `starter-topic.md` as the start page:

- [Starter topic](Writerside/topics/starter-topic.md)
- Domu 1
  - [Intro](Writerside/topics/Intro.md)
  - [Why performance matters](Writerside/topics/Why-performance-matters.md)
- Estudos de caso
  - [Estudos de caso](Writerside/topics/case-studies/Case-Studies.md)
    - [Vodafone](Writerside/topics/case-studies/Vodafone.md)
    - [QuintoAndar](Writerside/topics/case-studies/QuintoAndar.md)
    - [Disney+ Hotstar](Writerside/topics/case-studies/DisneyPlus-Hotstar.md)
- Appendix
  - [Deloitte article](Writerside/topics/Deloitte-Article.md)

## Requirements

- Node.js
- npm
- Git

## Getting started

Install the dependencies of the practice project:

```bash
npm install --prefix projects/domus-1
```

Useful scripts from `projects/domus-1`:

```bash
npm run ts --prefix projects/domus-1
npm run lint --prefix projects/domus-1
npm run lint:fix --prefix projects/domus-1
```
