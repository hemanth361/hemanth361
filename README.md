## Hemanth Kumar Papineni

**Senior SDET** · Python · Pytest · Playwright · API & contract testing · CI/CD · Kubernetes
Noida, India · open to remote and relocation · [LinkedIn](https://www.linkedin.com/in/hemanth-kumar-papineni-07a1a4198)

I build test automation for distributed systems. At Landis+Gyr I test a smart-metering IoT platform (5M+ devices, 1,500+ utilities, 30+ countries):

- Built a Python + Pytest + Selenium framework from scratch: regression went from **3 days to under 4 hours** at 63% automated coverage
- API automation across **20+ microservices**, wired into Jenkins and GitLab CI as release quality gates
- JMeter load tests that exposed bottlenecks; **p95 response time down 21%** after fixes
- Kubernetes/Docker test environments on GCP; device-to-cloud validation over TCP/UDP, TLS, Wi-SUN, RF Mesh and LTE

Now going deeper into **AI/LLM evaluation**: testing systems whose outputs aren't deterministic.

### Featured

| Project | What it shows |
|---|---|
| [**QualityGate**](https://github.com/hemanth361/qualitygate) | Test platform for a 5-service shop: parallel Pytest API tests, Playwright UI on Chromium/Firefox/WebKit, Pact consumer-driven contracts, k6 SLO gate, automatic flaky-test quarantine. [Live Allure report](https://hemanth361.github.io/qualitygate/) |
| [**Job Agent**](https://github.com/hemanth361/job-agent) | LLM agent that finds and scores roles, then tailors a resume per job. Gemini → Claude → deterministic failover, and a fact guard that reverts any invented metric or skill |
| [**Selenium POM framework**](https://github.com/hemanth361/selenium_pom_framework) | Page Object Model framework with data-driven tests, Allure reporting and scheduled CI |

### In progress
`llm-eval-suite` (RAG regression tests: relevance, hallucination, prompt-injection) · `iot-fleet-loadtest` (MQTT smart-meter fleet simulator with fault injection) · `k8s-ephemeral-envs` (throwaway kind cluster per pull request)

### Toolbox
Python · Java · SQL · Pytest · Playwright · Selenium · REST Assured · Postman · Pact · JMeter · k6 · Docker · Kubernetes · GCP · Jenkins · GitLab CI · GitHub Actions · PostgreSQL

ISTQB CTFL · GitHub Actions (GH-200), CKAD and ISTQB CTAL-TAE in progress
