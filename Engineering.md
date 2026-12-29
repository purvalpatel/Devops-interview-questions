### 1. How Engineering Documentations stay updated?
"I believe engineering documentation should be maintained as part of the engineering lifecycle rather than treated as a separate activity."

I would follow these practices to ensure documentation remains accurate and up to date:

1. Documentation as Code
- Maintain documentation in Git alongside application source code.
- Require documentation updates through pull requests whenever application configurations, APIs, or infrastructure change.
- Use Markdown for version-controlled documentation.

2. Automate Documentation
- Generate API documentation automatically using tools such as **Swagger**/**OpenAPI**.
- Generate infrastructure documentation using **Terraform documentation tools**.
- Automate **Kubernetes architecture** and **configuration documentation** wherever possible.

3. Integrate Documentation into CI/CD
- Add documentation validation to **CI/CD pipelines**.
- Verify links, formatting, and code examples.
- Prevent merging when mandatory documentation updates are missing.

4. Assign Ownership
- Assign documentation ownership to specific engineering teams.
- Define owners for architecture documents, deployment guides, troubleshooting procedures, and runbooks.

5. Regular Reviews
- Review critical documentation quarterly or whenever significant architectural changes occur.
- Remove outdated instructions.
- Validate troubleshooting procedures against actual environments.

6. Maintain Operational Runbooks
- Document common production incidents and their resolution procedures.
- Include monitoring dashboards, troubleshooting commands, escalation procedures, and recovery steps.

My objective would be to make documentation part of the development workflow so that it evolves alongside the infrastructure and application."

| Documentation | Purpose | Owner |
|---|---|---|
| Architecture.md | Infrastructure architecture | Platform Engineering |
| Deployment.md | Application deployment | DevOps |
| Monitoring.md | Prometheus/Grafana configuration | SRE |
| Security.md | Security policies | Security Team |
| Troubleshooting.md | Common operational issues | SRE |
| Disaster-Recovery.md | Backup and recovery procedures | Infrastructure Team |
