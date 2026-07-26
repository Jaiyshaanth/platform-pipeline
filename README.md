# platform-pipeline

The orchestrator. Builds all five microservices and verifies the platform is up.

- `Jenkinsfile.baseline` — sequential fan-out. Measures **X**.
- `Jenkinsfile` — parallel fan-out with failFast. Measures **Y**.

The mean duration of this job is the headline number for the whole project.
