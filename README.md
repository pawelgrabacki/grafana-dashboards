# Grafana Dashboards 
 
A practice repo for learning Grafana. Dashboards are stored as JSON files in `dashboards/` and loaded
automatically into a local Grafana running in Docker. All panels use Grafana's built-in **TestData**
data source, so no real data is needed.
 
> **Status:** currently tested only locally, on the Dockerised Grafana image (`grafana/grafana:latest`)
> running in Docker Desktop on Windows.
 
## Add or change a dashboard
 
1. Build or edit the dashboard in Grafana.
2. Choose **Export → Export as JSON**. Keep **"Export the dashboard to use in another instance"** switched **off**.
3. Save the file in `dashboards/`, one file per dashboard.
4. Commit and push.
 
## [Devlog](devlog.md)
 
## Useful links
 
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [TestData data source](https://grafana.com/docs/grafana/latest/datasources/testdata/)
- [Provisioning dashboards and data sources](https://grafana.com/docs/grafana/latest/administration/provisioning/)
- [Community dashboard library](https://grafana.com/grafana/dashboards/)
 