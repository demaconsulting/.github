# .github

Organization-wide files for [DEMA Consulting](https://github.com/demaconsulting).

## Contents

- [`profile/README.md`](profile/README.md) - the organization profile shown on the
  [organization page](https://github.com/demaconsulting). Edit it to update the landing page.
- `docs/images/` - the profile's hero and family cards. Each PNG is drawn from the SVG beside it with CanvasNet
  (`docs/images/render-hero.ps1` and `docs/images/render-groups.ps1`; `-Check` verifies the committed PNGs). A family
  card embeds one project card per project from `docs/images/projects/`; to add a project, copy
  `docs/images/projects/_card-template.svg`, add the card to its family SVG, and re-render.
- Default community health files (`CODE_OF_CONDUCT.md`, `SECURITY.md`, and `SUPPORT.md`) are
  inherited by any organization repository that does not define its own. `CONTRIBUTING.md` is project-specific and is
  maintained in each repository.
- `.github/dependabot.yml` - keeps this repository's tool manifest current (Dependabot configuration is not
  inherited).
