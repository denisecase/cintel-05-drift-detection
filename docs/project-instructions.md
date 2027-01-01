# Project Instructions

Use with the [EPIC Workflows](https://professional-analytics.github.io/epic/).
If your machine is not ready, complete [Setup](https://professional-analytics.github.io/setup/) first.

## Goal

Apply **baseline comparison and drift detection**
to investigate changes in system behavior.

## Explore the Example Project

Follow [E. Explore](https://professional-analytics.github.io/epic/explore/).

Explore how the example:

- Reads reference and current datasets.
- Calculates summary statistics for each period.
- Computes differences between corresponding means.
- Applies thresholds to produce drift flags.
- Saves the comparisons as artifacts.

Consider how the selected metrics and thresholds
affect the interpretation of system change.

## Perform a First Technical Modification

Follow [P. Perform](https://professional-analytics.github.io/epic/perform/).

IMPORTANT: New repository name:
**cintel-05-drift-detection-custom**.

VERIFY: You have completed git add-commit-push to GitHub at least twice.

### Your Project Works Like the Example

Ensure your new custom project runs like the example.

Verify that key files have been updated to use **your GitHub account** and
the **new custom repository name**.

### Make a Technical Modification

Change one drift threshold.

Run the pipeline again and observe whether
the corresponding drift flag changes.

Explain the effect of your modification.

## Implement a Custom Project (Using These Techniques)

Follow [I. Implement](https://professional-analytics.github.io/epic/implement/).

**Your problem:** Determine whether an increase
in errors reflects increased workload
or a change in service reliability.

You may use the example reference and current datasets
or choose two comparable datasets from another scenario.

Investigate changes in service reliability,
not just changes in raw activity counts.

- Calculate error rates for both periods.
- Compare reference and current error rates.
- Choose and explain a meaningful comparison threshold.
- Identify changes that may warrant investigation.
- Save the comparison results as artifacts.
- Interpret the findings.

Distinguish observed differences from evidence
of meaningful or persistent drift.

## Communicate Results Professionally

Follow [C. Communicate](https://professional-analytics.github.io/epic/communicate/).

Use `docs/index.md` to report:

- Reference and current datasets.
- Comparison metrics and thresholds.
- Technical modifications.
- Differences and drift indicators.
- A visual comparing the periods.
- Interpretation, limitations, and possible actions.

Include a clickable link to your repository and artifacts.

## Success

- [ ] README.md project-specific links use **your GitHub account**
- [ ] README.md project-specific links use **your custom repository name**.
- [ ] docs/index.md project-specific links use **your GitHub account**
- [ ] docs/index.md project-specific links use **your custom repository name**.
- [ ] pyproject.toml `name` has been changed to use **your custom repository name**.
- [ ] The `src/cintel` folder reflects your authorship and custom work.
- [ ] All necessary commands are provided and work successfully.
- [ ] Links to the EPIC Workflows remain unchanged.
- [ ] Commit history shows **at least** the git add-commit-push history required in the instructions.

---

[◄ Back to Home](index.md)
