# Deploy and monitor Campus Eats on Kubernetes (AI316B Set B)

**Student** [Enter full name]

**University roll number** [Enter roll number]

**Fork** https://github.com/atindeRR/SSED-ESE-Set-B

The Angular client proxies menu and order requests to Spring Boot. Orders persist in MySQL on a Kubernetes volume. The local K3s cluster serves the app at http://127.0.0.1:18081 on the demonstration machine.

Prometheus scrapes Micrometer every 10 seconds. Grafana displays request rate, p95 latency, HTTP 5xx rate and backend scrape availability. A controlled slow-order test exercises the two-minute latency alert.

See [setup and results](README.md), [order confirmation](evidence/order.png), [persistence check](evidence/persistence.txt), [dashboard](evidence/dashboard.png) and [alert](evidence/alert.png).

Before submission, fill in the student details and published registry links. Include the resulting PR URL with the Moodle submission.
