# Lab authoring guidance

This folder contains learner-facing Markdown lab instructions for the GitHub Copilot training repository. For changes about enabling Copilot in VS Code, use the existing [enablement lab](LAB_AK_00_enable_github_copilot_in_visual_studio_code.md) as the primary reference; consult [lab environment setup](LAB_AK_00_configure_lab_environment.md) for shared prerequisites and avoid duplicating its setup details.

## Editing lab instructions

- Preserve the YAML `lab` front matter and its `title`, `description`, `duration`, `level`, and `primarytopics` fields. Keep the page's main heading consistent with the title.
- Write steps for learners in sequential numbered lists using the repository's repeated `1.` convention. Match UI labels with bold text, and use fenced code blocks with an appropriate language identifier for commands or prompts.
- Keep screenshots in the sibling `Media` directory and use relative Markdown image links. Preserve existing assets unless the instructions no longer reference them.
- For Copilot enablement, keep prerequisites, sign-in/authorization, and a visible verification step distinct. Prefer observable checks in VS Code; do not imply that an account is enabled merely because an extension is installed.
- Treat plan names, feature availability, quotas, and VS Code UI labels as changeable. Preserve established course wording unless a requested update is supported by current authoritative product documentation; avoid adding precise limits without verification.
- Link to existing setup or product documentation instead of copying substantial instructions into another lab. Follow repository contribution guidance in [CONTRIBUTING.md](../../.github/CONTRIBUTING.md).

## Validation

- Review Markdown structure, front matter, relative image links, and links to related labs after editing.
- The repository's content pipeline is defined in [_build.yml](../../_build.yml): it installs Node dependencies and invokes `package.js` to build Markdown content. Use that pipeline when its build assets and dependencies are available; this repository does not define a lab-specific unit-test command here.
