# Goal

Update the public organization profile after the GitHub organization rename to `berelevant-ai`.

# Approach

- Replace the previous organization URL in the Slopless link.
- Replace the previous brand references with `berelevant.ai`.
- Set the repository README description to the requested organization description.
- Update the GitHub repository description to match.
- Verify that tracked files contain no exact previous owner or brand references.

# Key decisions

- Keep the existing profile structure and product description.
- Change identity and links only; do not alter product claims or add new sections.

# Files to modify

- `README.md`
- `profile/README.md`
- `.worklogs/<timestamp>-berelevant-ai-migration.md`
