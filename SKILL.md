# Repository and Organization Cleanup

## Inventory and classify before touching anything

- Inventory every repository and organization in scope first and classify each one by exact name as keep separate, fold into a monorepo, rebuild with clean history, delete, or needs a decision. Do not sweep flagship or separately maintained projects into a monorepo or a deletion batch without the user naming them.

- Settle the history question before building anything. A history-preserving merge and a clean single-root rebuild are different deliverables, and discovering hundreds of carried-over commits after the push means rebuilding again, so confirm which one the user wants and state the resulting commit count in the plan.

- Confirm the keep list and the delete list by exact repository name before any deletion, and restate both lists when an instruction is ambiguous, abbreviated, or could point at the newly created replacement instead of the old repositories. Never delete on a pronoun or a category label alone.

- Present every approval the cleanup will need as one named bundle under the bundled-approval rule in [Project Redesign and Production Cutover](https://github.com/i-mabu/muse-skill-project-redesign-cutover), instead of asking repository by repository.

## Delete and switch deployments without losing the way back

- Mirror-backup repositories and organizations before deleting them, verify the backup by count and size, and confirm the deletion afterwards rather than assuming the request took effect.

- Map deployment connections and platform limits before deleting or switching source repositories, including how many projects a hosting plan allows to connect to one repository. Prove the new deployment route on one project, such as a CI-driven deploy, before disconnecting the rest, and verify each production site still serves after the switch.

## Finish the rebuild in the same pass

- When a repository is rebuilt, carry the whole expected finish in the same pass, such as detail improvements, comment and formatting unification, descriptions and topics, icons, and profile or pinned-repository updates, instead of leaving the user to ask for each piece separately.

- When the user sets a convention for one surface across repositories, inventory the adjacent surfaces and include them in the same rollout instead of waiting for each to be asked for separately. The usual set is the README in each language, changelog and version numbering, release notes format, issue and pull request templates and their comments, code comments, the About description and topics, branch protection, and dependency locking and update automation. Present the decision points for the whole set together, apply the agreed convention to every repository in the inventory, and report the count done against the total with the exceptions named, such as private repositories where a protection rule cannot be enforced on the current plan or repositories whose local and remote histories have diverged and cannot be pushed as they stand.

- After deletions, search the remaining repositories, profiles, and READMEs for references to what was removed and clean those up in the same job, because dangling references to a deleted organization outlive the deletion.

- Follow [Project Redesign and Production Cutover](https://github.com/i-mabu/muse-skill-project-redesign-cutover) for the redesign, parallel running, and cutover parts of the same job, and [Self-Hosted Service Operations](https://github.com/i-mabu/muse-skill-self-hosted-operations) once a rebuilt service is live.

## Verify batches before presenting them for approval

- Verify that each dependency-update pull request is actually actionable before presenting an inventory count as a batch the user can approve. For every pull request in the proposed batch, confirm it is still open, its CI result is visible to the connected account and passing, and the account may merge it. An archived repository is read-only, so closing its pull requests needs a temporary unarchive, which is a separate milestone to name in the choice rather than folding into a close instruction. State the verified mergeable count separately from the inventory count, name the signing consequence and get the user's go-ahead for that exception when a platform merge would produce a platform-signed commit instead of the user's own signature, and recheck state at execution time because pull requests close and permissions differ between accounts in the gap between inventory and approval.

## Available connectors

- The GitHub connector for searching and working with repositories, files, issues, and pull requests.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the custom-connector setup skill, or build a custom connector.

## Alternatives for better results

- Prove the whole cleanup pattern on one low-risk repository first when the classification or history choice is unproven, then apply it to the rest of the inventory.
