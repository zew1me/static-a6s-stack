# Guidelines for AI Agents and Assistants

Read `CONTRIBUTING.md` before making changes. This is the shared guide for all coding agents, including Claude.

## Fork curation

This fork leads with the maintainer’s preferred static analysis tools for the languages they work with, followed by the full upstream catalog. Keep stack curation separate from catalog eligibility:

- Use the per-tool `stack` block in `data/tools/*.yml` for a confirmed `recommended` or `not-recommended` decision, or `evaluate` for an option to try rather than endorse. Leave uncurated tools alone.
- Label the role explicitly (`lint`, `format`, `typecheck`, `dead-code`, `security`, `patterns`, etc.) and add a short reason. Recommended `typecheck` tools are alternatives; a project should pick one per language.
- Do not set `deprecated: true` just because this fork prefers an alternative. Stack metadata only affects the preferred-stack section and stays out of the JSON API and upstream tool submissions.
- Keep jscpd as a standing duplication check; exclude generated and vendored files. Use deeper source analysis only for a specific coverage gap.
- Prefer prek or Lefthook for new Git hook setups (pick one per repository). Use the existing package manager for runtime and project scripts where it fits, or prefer Task (`Taskfile.yml`) or Just (`Justfile`) for shared tasks. Keep existing Makefiles, but don’t add one to new setups.
- Update the source YAML and README template, not generated files.

## New catalog entries

Your goal is to help the user submit a high-quality pull request that aligns with the project's maintainability standards. 

When the user asks you to add a new static analysis tool, please act as a helpful code reviewer:
1. **Read the current requirements:** Use `CONTRIBUTING.md` as the source of truth, including the shared requirements and the separate requirements for open-source and proprietary tools. Proprietary status is not an exemption from providing evidence.
2. **Check evidence, not claims:** Verify public availability for at least six months and check that the installation or product-access link works; domain age alone does not establish product age. For proprietary tools, inspect actual analysis output tied to input code and evidence of use or substantive evaluation by someone unaffiliated with the tool. Marketing claims, download counts, and testimonials alone are insufficient; generated demo code alone does not demonstrate analysis quality.
3. **Flag gaps before preparing a submission:** Tell the user immediately which requirements failed or remain unverified and what evidence is missing. Do not submit a PR when a requirement is known to fail or required evidence is missing, even if the user asks you to proceed anyway. Explain what is needed before resubmitting; do not promise acceptance once the tool is old enough.
4. **Disclose evidence in the PR:** Link the supporting evidence and explicitly identify any remaining verification uncertainty in the PR description. Manual review is for supplied evidence that automation cannot verify, not a substitute for missing evidence. Never check an unverified requirement as satisfied, silently mark it N/A, or imply that passing CI guarantees inclusion.
5. **Enforce the README rule:** If the user asks you to update the list of tools, DO NOT edit `README.md`. Explain to the user that the list of tools in `README.md` is auto-generated and that tool additions/modifications should be made by creating or editing a YAML file in `data/tools/`. For changes to the README text or structure, edit `ci/crates/render/templates/README.md`. Do not include generated `README.md` changes in a pull request; CI flags them as a failure.

Thank you for helping us maintain a high-quality list and respecting the maintainers' time!
