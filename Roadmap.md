# Roadmap

## Background Thoughts

I'm thinking of organizing the various [TODO](https://github.com/metricfu/metric_fu/blob/master/TODO.md) items into a roadmap, to help sort out what needs to be done, from what could be done, and what should be done.

e.g. There was recently an issue created to add the turbulence gem.  Right now I'd prefer to continue to focus on cleaning up the metric_fu code, fixing it, and making it 'pluggable'.  

I think that what metrics to include and how is ultimately a bigger and important question than how to clean up the code.   Should we replace churn with turbulence? Should we replace cane with rubocop?  Should we add brakeman? What should be the 'core' metric tools and what should be options?  And how can we improve guidelines of how to understand the metrics we generate?

Thoughts? Interest in getting involved in putting together a roadmap?

## The pieces of metric fu

For each metric
* Configuration
* Runner
* Formatter
* Analyzer
* Grapher

Code parser / analyzer / s-expression processor to get metric location and line number

### (Desired) Execution flow:

1) Configure which metrics to run and their settings

2) Run each metric (hotspots always runs last. It requires the input of the other metrics)
  * normalize/format its output, and cache it.  e.g. MetricFu::bar vs. MetricFu#bar etc.
  * Analyze the output and cache the results

3) Prepare a report for each metric, including a graph if so configured. This uses historical runs of metric_fu

4) Optionally open a browser window