# MonitorIt: monitoring my web app on Azure

I monitor a live web app with Azure Monitor and Log Analytics: its logs and metrics are collected, queried with KQL, shown on a dashboard, and an alert emails me when it starts failing.

![My dashboard](docs/dashboard.png)

## What I built
- A small Node.js web app on Azure App Service (app/), deployed with az webapp create and az webapp deploy
- A Log Analytics workspace receiving the app's HTTP logs, console logs and metrics (infra/setup.sh)
- KQL queries: requests and errors over time, and the slowest pages (queries/)
- An alert that emails me when there are more than 5 server errors in 5 minutes (infra/alert.sh)
- A dashboard of the four golden signals (dashboards/app-health.json)

## The four golden signals
| Signal | How I measure it |
|--------|------------------|
| Latency | p95 of TimeTaken per page |
| Traffic | requests per 15 minutes |
| Errors | responses with status 400 or more, and the Http5xx metric |
| Saturation | CPU and memory of the App Service plan |

## How to reproduce
```bash
export APP=monitorit-yourname
bash infra/setup.sh
export EMAIL=you@example.com
bash infra/alert.sh
```

## What I learned
Replace this with three things you learned, for example: how long logs take to arrive, which query helped most, and what the alert email looked like.
EOFcat > README.md <<'EOF'
# MonitorIt: monitoring my web app on Azure

I monitor a live web app with Azure Monitor and Log Analytics: its logs and metrics are collected, queried with KQL, shown on a dashboard, and an alert emails me when it starts failing.

![My dashboard](docs/dashboard.png)

## What I built
- A small Node.js web app on Azure App Service (app/), deployed with az webapp create and az webapp deploy
- A Log Analytics workspace receiving the app's HTTP logs, console logs and metrics (infra/setup.sh)
- KQL queries: requests and errors over time, and the slowest pages (queries/)
- An alert that emails me when there are more than 5 server errors in 5 minutes (infra/alert.sh)
- A dashboard of the four golden signals (dashboards/app-health.json)

## The four golden signals
| Signal | How I measure it |
|--------|------------------|
| Latency | p95 of TimeTaken per page |
| Traffic | requests per 15 minutes |
| Errors | responses with status 400 or more, and the Http5xx metric |
| Saturation | CPU and memory of the App Service plan |

## How to reproduce
```bash
export APP=monitorit-yourname
bash infra/setup.sh
export EMAIL=you@example.com
bash infra/alert.sh
```

## What I learned

### 1. Azure Monitoring & Observability Architecture                                                               
                                                                                                                   
• Centralized Logging (Log Analytics): provisioned a Log Analytics workspace (law-monitorit) to act as a central re
pository for telemetry data.                                                                                       
• Diagnostic Routing: configured Azure Monitor Diagnostic Settings (to-law) on your App Service to stream HTTP logs
 (AppServiceHTTPLogs), console logs (AppServiceConsoleLogs), and performance metrics (AllMetrics) into your workspa
ce.og Analysis with KQL: Kusto Query Language (KQL) queries (requests-errors.kql and slowest-pages.kql) to track er
• Log Analysis with KQL: Kusto Query Language (KQL) queries (requests-errors.kql and slowest-pages.kql) to track er
ror rates over time and calculate 95th-percentile (p95) page latency.who gets notified (emailReceivers) and a Metri
• Automated Incident Alerting: Action Group (ag-monitorit) to define who gets notified (emailReceivers) and a Metri
c Alert rule (http-5xx) to automatically monitor for spikes in server errors (Http5xx > 5 within 5 minutes).       
                                                                                                                   
###2. Infrastructure as Code (IaC) & CLI Automation                                                                
                                                                                                                   
• Idempotent Scripting: used mkdir -p and repeatable Azure CLI scripts (infra/setup.sh, infra/alert.sh) so infrastr
ucture can be created or re-run safely without breaking existing resources.                                   
• Environment Variables & Subshells: passing dynamic resource IDs ($APP, $APP_ID, $WS_ID) between CLI commands usin
g command substitution $(...) and export.
• Resource Providers & Extensions: Azure lazily registers resource providers (Microsoft.Web, Microsoft.Insights) on
 first use and how to extend the Azure CLI with preview extensions (log-analytics).                                
                                                                                                                   
###3. Cross-Platform Debugging (WSL + Windows CLI)                                                                 
                                                                                                                   
• Line-Ending Pitfalls (\r\n vs \n): discovered how running Windows executables (az.exe) inside a Linux WSL environ
ment introduces hidden carriage returns (\r), causing API URLs and resource IDs to fail with 400 Bad Request or Pat
hNotFoundError.                                                                                                    
• Text Sanitization: learned how to sanitize CLI outputs in Bash pipelines using tr -d '\r' and batch-patch shell s
cripts with sed.  .
