# devops-cp-3

Учебное Flask-приложение для контрольной работы № 3 (на основе ПР № 10).

CI: Pylint → pytest → Docker build → smoke-test → GHCR → deploy на VM через Ansible.

Публикация образа выполняется только из `main`. В Pull Request выполняются проверки без push.

- health endpoint: `/health`;
- образ: `ghcr.io/asyncdargen/devops-cp-3`;
- основной workflow: `.github/workflows/ci.yml`.
