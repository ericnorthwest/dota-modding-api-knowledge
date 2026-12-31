# RAG ingestion guide

Use this repository as a documentation corpus, not as a fine-tuning dataset. Preserve file paths and source metadata so the model can cite where an answer came from.

## Recommended ingestion order

1. AGENTS.md
2. docs/00-scope-and-terminology.md
3. docs/04-panorama-api-inventory.md
4. docs/05-inventory-hud-feasibility.md
5. docs/01-vpk-source2.md
6. docs/02-dota2-mod-manager-modkit.md
7. docs/03-panorama-ui.md
8. docs/06-validation-checklist.md
9. docs/07-known-pitfalls.md
10. vendor/dota2-mod-manager/skills/dota2-modding/SKILL.md and its references for cosmetic-mod workflows.
11. vendor/panorama-types/types/ declarations for code-level retrieval.

## Chunking

- Split Markdown by headings first.
- Aim for chunks around 500–900 tokens with 80–120 tokens overlap.
- Keep code signature blocks intact; do not split a method signature from its documentation comment.
- Attach metadata: relative path, heading, upstream source, upstream commit, checked date and evidence label.
- Avoid embedding the entire vendored declarations as one chunk.

## Retrieval policy for the agent

Before generating Panorama code, retrieve relevant method signatures, namespace/interface context, explicit API comments, the current project feasibility notes and the target context/runtime evidence.

For each generated API call, require the agent to provide the declaration source path and method signature in its work log.

## Suggested metadata fields

    {
      "project": "dota-modding-api-knowledge",
      "language": "en|ru|typescript",
      "source_path": "docs/04-panorama-api-inventory.md",
      "upstream_repo": "ModDota/TypeScriptDeclarations",
      "upstream_commit": "df7722b560d5c616f7b2f6be42480aa5053baec8",
      "checked_date": "2026-12-31",
      "evidence": "DOCUMENTED"
    }

RAG reduces API hallucinations only when the agent retrieves and follows the right source. It does not guarantee correctness, and it cannot create runtime capabilities absent from the game client. Keep runtime test results in the corpus as new evidence.
