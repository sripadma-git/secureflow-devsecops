
# SecureFlow — Threat Model

## 1. Assets to Protect

- Application source code.
- GitHub repository.
- CI/CD credentials.
- Container images.
- Terraform configurations.
- Kubernetes deployment configurations.
- Signing keys.
- Deployment environment.

## 2. Potential Threats

| Threat | Impact | Mitigation |
|---|---|---|
| Hardcoded secrets | Credential compromise | Gitleaks |
| Vulnerable dependencies | Application compromise | Trivy |
| Malicious container image | Supply-chain compromise | Image scanning and Cosign |
| Insecure Terraform | Cloud infrastructure exposure | Checkov |
| Privileged Kubernetes workload | Container escape risk | OPA policies |
| Compromised CI/CD credentials | Unauthorized deployment | Least privilege and secret management |
| Unsigned image deployment | Artifact tampering risk | Cosign verification |

## 3. Trust Boundaries

1. Developer workstation to GitHub.
2. GitHub repository to CI/CD runner.
3. CI/CD runner to container registry.
4. Container registry to Kubernetes.
5. CI/CD runner to cloud infrastructure.

## 4. Security Assumptions

- GitHub account access is protected.
- CI/CD credentials are stored securely.
- Deployment permissions are restricted.
- Container images are immutable after release.
- Security policies are version-controlled.

## 5. Residual Risks

- Security scanners may produce false positives or miss vulnerabilities.
- A compromised authorized account may bypass intended controls.
- Vulnerability databases may not immediately contain newly discovered vulnerabilities.
- Runtime threats require additional runtime monitoring.

## 6. Future Improvements

- Runtime container security.
- Kubernetes admission control.
- Centralized audit logging.
- Advanced supply-chain attestations.
- Automated incident notifications.
