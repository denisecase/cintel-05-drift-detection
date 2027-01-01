# Detecting Changes in System Behavior

Continuous Intelligence | Project 05 | Example Report

## Example Project

### Overview

This project examines whether recent system behavior
differs meaningfully from an earlier reference period.

The objective is to detect changes in operational metrics
that may indicate a need for investigation.

### Data

Two datasets represent different observation periods:

- Reference data representing earlier behavior.
- Current data representing more recent behavior.

Each contains measurements of requests,
errors, and total latency.

[View Reference Data](https://github.com/denisecase/cintel-05-drift-detection/blob/main/data/reference_metrics.csv)

[View Current Data](https://github.com/denisecase/cintel-05-drift-detection/blob/main/data/current_metrics.csv)

### Methods

The pipeline calculates the mean of each metric
for both observation periods.

It then calculates:

    difference = current_mean - reference_mean

Drift is flagged when the absolute difference
exceeds the configured threshold.

The example thresholds are:

- Requests: 20.
- Errors: 2.
- Total latency: 1,000 milliseconds.

These thresholds are illustrative and should
be justified for a production monitoring system.

### Results

| Metric             | Reference Mean | Current Mean | Difference |
| ------------------ | -------------: | -----------: | ---------: |
| Requests           |          128.3 |        164.5 |      +36.2 |
| Errors             |            2.3 |          6.3 |       +4.0 |
| Total latency (ms) |          3,835 |        5,670 |     +1,835 |

**All three metrics exceeded their configured thresholds.**

[View Drift Results](https://github.com/denisecase/cintel-05-drift-detection/blob/main/artifacts/drift_summary.csv)

[View Detailed Summary](https://github.com/denisecase/cintel-05-drift-detection/blob/main/artifacts/drift_summary_long.csv)

### Interpretation

The current period shows higher average request volume,
higher average errors, and greater total latency.

These changes suggest that the system is operating
differently from its reference behavior.

An analyst could investigate whether the changes
reflect increased workload, changing demand,
or a potential performance problem.

### Limitations

The approach compares means using fixed thresholds.

It does not account for variability,
statistical significance, or seasonal patterns.

Higher request volume may also explain part
of the increase in errors and total latency.

Additional normalized signals, such as error rate
and average latency per request, would help
distinguish workload changes from degraded performance.

### Conclusion

Baseline comparisons provide a practical starting point
for detecting changes in operational behavior.

Drift indicators are evidence for investigation,
not proof that a system is malfunctioning.

## Perform Initial Technical Modification

Be specific.
Plan an experiment and use the sections below to communicate it.
This is a small change to see if we can change something
mostly safe and still keep the application running:

### Changed

Replace this with a description of what you changed.

### Why

Replace this with a description of why you chose that.

### Predicted

Replace this with a description of what you expected would happen.

### What Happened

Replace this with a description of what you observed after making the change.
Did it match your prediction?
Briefly explain.

## Custom Project

Complete the sections that fit this project.
Leave the others for later.

### System and Question

Replace this with the system you are monitoring and your question.

### Data

Replace this with a description of your observations.

### Signals

Replace this with the signals you calculated and why they are useful.

### Detection Rules

Replace this with your thresholds and why they are reasonable.

### Change Over Time

Replace this with your rolling windows or baseline comparison.

### Assessment

Replace this with what the evidence says about the system.

### Limitations

Replace this with what your approach could miss.

## Documentation Index

- **Home** - this landing page
- [**Project Instructions**](project-instructions.md)
- [**Glossary**](glossary.md)
- [**API**](api.md)
- [**Reactive App**](./app/index.html)

## Project Links

- [GitHub Repository](https://github.com/denisecase/cintel-05-drift-detection)
- [Example Pipeline](https://github.com/denisecase/cintel-05-drift-detection/blob/main/src/cintel/drift_detector.py)
- [Results and Artifacts](https://github.com/denisecase/cintel-05-drift-detection/tree/main/artifacts)

## Project Resources

- [Project Instructions](project-instructions.md)
- [EPIC Workflows](https://professional-analytics.github.io/epic/)
- [Professional Python Project Explainer](https://pup-pack.github.io/professional-python-project-explainer/).
- [Suggested Datasets](https://denisecase.github.io/pro-analytics-02/reference/datasets/cintel/)
