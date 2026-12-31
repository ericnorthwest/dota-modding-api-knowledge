# Sources, versions and attribution

Checked on 2026-12-31. Commit hashes are pinned where available so the corpus can be audited.

## 1. Dota 2 Mod Manager

- Repository: https://github.com/dota2modmanager/dota2-mod-manager
- Default branch: main
- Checked commit: 3c93101107d71a48935e93840e97294a1e4f3288
- Primary AI skill: https://github.com/dota2modmanager/dota2-mod-manager/tree/main/skills/dota2-modding
- Setup: https://github.com/dota2modmanager/dota2-mod-manager/blob/main/skills/dota2-modding/SETUP.md
- Relevant references: references/how-mods-work.md, references/tools.md, references/testing.md, references/pitfalls.md, references/ui-pictures.md
- License: GPL-3.0 in the upstream repository.
- Vendored: the original AI skill, SETUP.md, all reference Markdown files and scripts/README.md are included under vendor/dota2-mod-manager/skills/dota2-modding/.
- The upstream LICENSE is included at vendor/dota2-mod-manager/LICENSE. These vendored files remain under GPL-3.0; the root knowledge-base documents use the root MIT license.
- No Dota 2 game assets or Mod Manager application source code are included.

## 2. Panorama TypeScript declarations

- Current repository: https://github.com/ModDota/TypeScriptDeclarations
- Package: https://github.com/ModDota/TypeScriptDeclarations/tree/master/packages/panorama-types
- Checked commit: df7722b560d5c616f7b2f6be42480aa5053baec8
- Vendored files: vendor/panorama-types/
- License: MIT. The original LICENSE file is copied into vendor/panorama-types/LICENSE.
- Previous repository ModDota/TypescriptPanoramaDeclarations is archived and its README redirects users to this repository. Do not use the archived repo as the current source of truth.

## 3. Legacy ModDota API repository

- Repository: https://github.com/ModDota/API
- Checked commit: 570fff43db9165e24a745cc511a9f3562d8f30a8
- Its README explains that Panorama declarations were moved to the TypeScriptDeclarations repository.
- Use this repository for legacy docs/context only, not as the current Panorama declaration package.

## 4. Source 2 Viewer / ValveResourceFormat

- Repository: https://github.com/ValveResourceFormat/ValveResourceFormat
- Documentation: https://s2v.app/ValveResourceFormat/
- Checked commit: f697be6fe0b9cdbf3add8985ddbcf910c89e7725
- License: MIT for repository contents, with exceptions for test files that may originate from Valve game assets.
- Used as source for VPK management, CLI options, game file layout and format-support limitations.
- No Valve game assets or test fixtures are included in this knowledge base.

## 5. Evidence and freshness

The upstream Dota 2 Mod Manager repository was updated on 2026-12-31 at the time checked. Panorama TypeScriptDeclarations commit is dated 2026-04-26. Source2Viewer was updated on 2026-12-30/31. Recheck upstream before coding against newer Dota clients.

A declaration does not prove runtime availability. A community reverse-engineering tool does not constitute official Valve documentation. This corpus must not describe any reverse-engineered behavior as officially supported by Valve.

## 6. Attributions

- Dota 2 Mod Manager: https://github.com/dota2modmanager/dota2-mod-manager
- ModDota: https://github.com/ModDota/TypeScriptDeclarations
- ValveResourceFormat / Source 2 Viewer: https://github.com/ValveResourceFormat/ValveResourceFormat
