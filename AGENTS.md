# Engineering Lab maintenance

Keep this repository a Markdown index of standalone public engineering projects. The repository contains only `README.md` and `AGENTS.md`. Keep implementation, experiments, and project documentation in their original repositories.

## Add or update an entry

1. Verify the canonical GitHub URL, public visibility, and fork and archive metadata. Exclude empty repositories, unrelated repositories, unmodified forks, and private repositories.
2. Read the default branch's README and documentation. Inspect the directory structure, entry points, source code, dependency manifests, schemas, and orchestration or deployment configuration where present. Cross-check what the software actually does against the documentation.
3. Record the languages, frameworks, databases or storage formats, and tools that the project uses. Show the main stack and include supporting technologies when they explain how the project runs, stores data, gets verified, or was demonstrated. Label verified deployment demos with their scope. Keep the profile README to the headline technologies and use the standalone READMEs for detailed stacks. Use flat-square Shields.io badges with recognizable technology colors and the technology name as alt text. Reuse the `tech-` reference definitions at the end of the README. Describe deployments in terms of the evidence available and omit capabilities that appear only in plans.
4. Choose one primary engineering discipline based on the project's main problem and learning goals. Use an existing section where it fits. Create a heading and add its contents link when a new discipline has a qualifying project.
5. Link the project name directly to the original repository. Write one concise sentence describing what it does and name the specific engineering concepts or practices exercised in Learning Focus.
6. Use the exact table header below. Preserve existing entries, links, and formatting when adding a project. Check the rendered table, its contents anchor, and the public repository link before handing off the change.

```markdown
| Project | Description | Tech Stack | Learning Focus | Status |
| --- | --- | --- | --- | --- |
```

## Choose a status

| Status | Evidence |
| --- | --- |
| 🟢 Completed | The intended functionality and learning objectives have been achieved. Optional future improvements are compatible with completion. |
| 🟡 In Progress | The maintainer or project documentation identifies ongoing work toward a current scope or milestone. |
| 🔵 Experimental | The project is documented as a prototype, feasibility test, or ongoing technical exploration. |
| ⚪ On Hold | The maintainer or project documentation explicitly records a pause. |
| ⚫ Archived | GitHub marks the repository archived or the maintainer explicitly records its archival. |

Use the exact label and emoji from the legend. Base the status on documentation and implementation, using GitHub archive metadata when applicable. Commit activity alone cannot establish a project's status. When the evidence is inconclusive, flag the project and missing evidence for owner confirmation. Keep any proposed status explicitly marked as provisional in local review, and resolve uncertainty before publishing the entry.

## Maintain the profile README

Keep the profile to three or four representative highlights and a link to this catalog. Review the highlights when a project adds a distinct, well-supported example of the owner's engineering work. List projects under Active Development only when ongoing work and its current focus are confirmed. Flag other candidates for the owner's review.
