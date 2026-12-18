# MonitorIt: monitoring my web app on Azure

I monitor a live web app with Azure Monitor and Log Analytics: its logs and metrics are collected, queried with KQL, shown on a dashboard, and an alert emails me when it starts failing.

![My dashboard][view](https://portal.azure.com/#@bcvicyahoo.onmicrosoft.com/dashboard/private/dbfdae5d-9a1e-4cd8-9a5a-7c7f6282c040)                                                                                          <img width="432" height="383" alt="image" src="https://github.com/user-attachments/assets/b3e29da4-ab80-4957-8c8c-bca14234bd85" />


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
| Errors | responses with status 400 or more, and the Http 4xx metric |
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
                                                                                                                   
• Centralized Logging (Log Analytics): provisioned a Log Analytics workspace (law-monitorit) to act as a central repository for telemetry data.                                                                                       

• Diagnostic Routing: configured Azure Monitor Diagnostic Settings (to-law) on your App Service to stream HTTP logs
 (AppServiceHTTPLogs), console logs (AppServiceConsoleLogs), and performance metrics (AllMetrics) into my workspace.

• Log Analysis with KQL: Kusto Query Language (KQL) queries (requests-errors.kql and slowest-pages.kql) to track er
ror rates over time and calculate 95th-percentile (p95) page latency.

• Automated Incident Alerting: Action Group (ag-monitorit) to define who gets notified (emailReceivers) and a Metric Alert rule (http-4xx) to automatically monitor for spikes in server errors (Http4xx > 5 within 5 minutes).       
                                                                                                                   
### 2. Infrastructure as Code (IaC) & CLI Automation                                                                
                                                                                                                   
• Idempotent Scripting: used mkdir -p and repeatable Azure CLI scripts (infra/setup.sh, infra/alert.sh) so infrastr
ucture can be created or re-run safely without breaking existing resources.  

• Environment Variables & Subshells: passing dynamic resource IDs ($APP, $APP_ID, $WS_ID) between CLI commands using command substitution $(...) and export.

• Resource Providers & Extensions: Azure lazily registers resource providers (Microsoft.Web, Microsoft.Insights) on
 first use and how to extend the Azure CLI with preview extensions (log-analytics).                                
                                                                                                                   
### 3. Cross-Platform Debugging (WSL + Windows CLI)                                                                 
                                                                                                                   
• Line-Ending Pitfalls (\r\n vs \n): discovered how running Windows executables (az.exe) inside a Linux WSL environ
ment introduces hidden carriage returns (\r), causing API URLs and resource IDs to fail with 400 Bad Request or Pat
hNotFoundError.    

• Text Sanitization: learned how to sanitize CLI outputs in Bash pipelines using ~~~~tr -d '\r' and batch-patch shell scripts with sed.
