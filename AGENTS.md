# Currency Hub

Mobile-first currency tracking PWA prototype built with React and Vite. See [README.md](README.md) for routes and setup.

Add a rule here only when an agent makes a mistake on clean code and a better name, type,
structure, lint rule, hook or test cannot prevent it. Don't repeat what the code, manifests
or `README.md` already say.

## Documentation

- Keep `README.md` short. Introduce the project, point to requirements and ADRs, and cover what
  the code and manifests don't show, such as external services, environment variables and deployment.
- Keep each fact in one place and link to it elsewhere. Update docs in the same commit as the behavior.
- Document the current state. Keep plans, history, TODOs on shipped features, model names and
  personal tools or workflows out of project docs.

## Code and dependencies

- Ask before adding fields, values or behavior outside the requirements or specs.
- Check built-ins and installed packages first. Pin versions exactly, container images by digest
  and GitHub Actions by commit SHA.
- Adopt releases at least 7 days old, including transitive dependencies. Use younger releases
  only to fix an actively exploited vulnerability or with explicit owner approval.

## Security and git

- Treat the repository, commits, issues and PRs as visible beyond you. Keep secrets, `.env`
  contents, credentials, personal data, private notes, dotfiles and agent config out of them.
  Use `~` or relative paths for home paths and placeholders or env config for real hosts,
  IP addresses and domains.
- Use English for code, docs and commits. Follow conventional commits (`feat:`, `fix:`,
  `docs:`, `refactor:`, `chore:`).
