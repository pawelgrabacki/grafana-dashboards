# Grafana Dashboards
 
A practice repo for learning Grafana. Dashboards are stored as JSON files in `dashboards/` and imported
by hand into a local Grafana running in Docker (**Dashboards → New → Import**). No real data source is
needed: panels use static content or Grafana's built-in **TestData** data source.
 
> **Status:** currently tested only locally, on the Dockerised Grafana image (`grafana/grafana:latest`)
> running in Docker Desktop on Windows.
 
## [Devlog](DEVLOG.md)
 
## Useful links
 
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [TestData data source](https://grafana.com/docs/grafana/latest/datasources/testdata/)
- [Provisioning dashboards and data sources](https://grafana.com/docs/grafana/latest/administration/provisioning/)
- [Community dashboard library](https://grafana.com/grafana/dashboards/)
 