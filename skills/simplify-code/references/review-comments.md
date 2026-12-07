# Review comments

Review only the PRs in the scope. Do not suggest business logic changes. If a fix needs a change outside the scope, do not put it in the PR comment. Add it to the list for the user.

## Format

- Write one comment for each PR.
- Start each comment with: "Technical review only, no business logic change."
- Write in ASD-STE100 Simplified Technical English without jargon. You can use code names and short code examples.
- Put items in these groups, in order: Fix first, Use fewer tables, Remove unused or copied code, Small fixes. Omit empty groups.
- In each group, write the fix first. Under it, list every problem it solves, with the file and line.
- Write 1 to 3 sentences for each fix and each problem.
- For a PR stack, put the full stack plan in the first PR comment only. Refer to that plan in the other PR comments.

## Push removal and cut review items

- **Remove by default.** Recommend removal unless a current need exists. Do not suggest cleanup for code, tables, or layers that you can remove.
- **Write the fewest review items.** Join related problems across files under one fix. Omit any small fix in code that a larger fix removes. Omit style changes that do not remove parts or lines. Do not invent items for a PR with no problems.
- **Choose the smallest fix.** When two fixes work, recommend the fix with fewer parts. If they have the same parts, recommend the fix with fewer lines.
- **Use direct commands.** Write what is wrong. Then write what to do. Do not use soft words such as "consider", "maybe", or "you could".
