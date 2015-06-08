A dashboard is a JSON document. When you alter and then save a dashboard in Grafana, the dashboard is saved as a JSON document.

A dashboard template is also a JSON document. It features much of the same JSON as the dashboard. It also features a few fields describing what kind of dashboard template it is. We have SingleEntity and MultiEntity dashboard template types. The key features of a dashboard template are the placeholders that describe what entities and what metrics to apply to the various panels of the dashboard.

It is possible to create a dashboard template by hand however, it is easier to create most of the dashboard in Grafana first, export the JSON, then alter the exported JSON as necessary to create the dashboard template.

Let's say we would like to create a dashboard for every entity that has the CPU idle_percent_metric.

**Step 1**
Create a grafana dashboard with a single row with a single graph panel that graphs a single metric.
Example [[exported JSON|Example Exported JSON]] featuring a single row, single panel, single entity graph with a single metric.




