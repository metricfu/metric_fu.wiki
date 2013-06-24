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
* Reporter (uses a template)

Code parser / analyzer / s-expression processor to get metric location and line number

### (Desired) Execution flow:

1) Configure which metrics to run and their settings

2) Run each metric (hotspots always runs last. It requires the input of the other metrics)
  * normalize/format its output, and cache it.  e.g. MetricFu::bar vs. MetricFu#bar etc.
  * Analyze the output and cache the results

3) Prepare a report for each metric, including a graph if so configured. This uses historical runs of metric_fu

4) Optionally open a browser window

## Important classes in MetricFu

* MetricFu::Generator
  * :emit should take care of running the metric tool and gathering its output.
  * :analyze should take care of manipulating the output from :emit and making it possible to store it in a programmatic way.
  * :to_h should provide a hash representation of the output from analyze ready to be serialized into yaml at some point.
* MetricFu::Configuration
  * :add_metric(metric_name_as_symbol)
  * :add_graph(metric_name_as_symbol)
  * :configure_metric(metric_name_as_symbol, options_hash)
* MetricFu::Report
  * :generate_report
* MetricFu::Template
  * :report
* MetricFu::Grapher
* MetricFu::Graph
  * :add(graph_type, graph engine)
  * :generate
* MetricFu::Hotspot
  * :generate_records
* MetricFu::HotspotAnalyzer