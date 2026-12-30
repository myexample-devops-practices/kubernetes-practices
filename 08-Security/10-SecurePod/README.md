## What is a Secure Pod in Kubernetes?

A Secure Pod is a Kubernetes Pod configured with security controls to reduce security risks and prevent unauthorized activities inside its containers.

In simple words, a Secure Pod is a Pod configured to run applications with minimum required permissions and privileges.

Important: Secure Pod is not a separate Kubernetes resource or object. It is a normal Kubernetes Pod configured with security best practices.

## 1. Why do we need Secure Pods?
   
By default, an application container may have more permissions than it actually needs.

Security configurations help to:
- Prevent containers from running as root.
- Restrict privilege escalation.
- Restrict unnecessary Linux capabilities.
- Prevent unauthorized filesystem modifications.
- Restrict system calls.
- Reduce the impact of container compromise.

## 2. Secure Pod Architecture

## 3. Normal Pod vs Secure Pod

In Kubernetes, a **Normal Pod** may run with default security settings, whereas a **Secure Pod** is configured with additional security controls to reduce potential security risks.

A Secure Pod follows security best practices such as running containers as non-root users, restricting privileges, disabling privilege escalation, and limiting Linux capabilities.

## Comparison: Normal Pod vs Secure Pod

| Feature                  | Normal Pod                      | Secure Pod                           |
| ------------------------ | ------------------------------- | ------------------------------------ |
| **User**                 | May run as root                 | Runs as a non-root user              |
| **Privileges**           | May have elevated privileges    | Uses restricted privileges           |
| **Filesystem**           | May allow write access          | Can use a read-only filesystem       |
| **Linux Capabilities**   | May retain default capabilities | Unnecessary capabilities are dropped |
| **Privilege Escalation** | May be allowed                  | Disabled                             |
| **Seccomp**              | Runtime defaults or unspecified | Explicitly configured                |

## Key Security Concepts

### 1. Run as Non-Root
Run containers with a non-root user to reduce the impact of a container compromise.

### 2. Restrict Privileges
Avoid privileged containers and grant only the permissions required by the application.

### 3. Read-Only Filesystem
Use a read-only root filesystem wherever possible to prevent unauthorized filesystem modifications.

### 4. Drop Unnecessary Linux Capabilities
Remove Linux capabilities that the application does not require.

### 5. Disable Privilege Escalation
Set `allowPrivilegeEscalation: false` to prevent a process from gaining additional privileges.

### 6. Configure Seccomp
Use a seccomp profile such as `RuntimeDefault` to restrict potentially dangerous system calls.

## Important Kubernetes Security Best Practices

- Run containers as non-root users.
- Avoid privileged containers.
- Drop unnecessary Linux capabilities.
- Disable privilege escalation.
- Use read-only root filesystems when possible.
- Configure seccomp profiles.
- Apply Kubernetes Pod Security Standards (PSS).
- Use Role-Based Access Control (RBAC).
- Avoid storing sensitive information directly in container images.

## Conclusion

A Secure Pod is not a separate Kubernetes resource. It is a regular Kubernetes Pod configured with security controls to reduce the attack surface and improve workload security.

**Recommended approach:** Follow the Kubernetes Pod Security Standards, especially the `Restricted` profile, wherever application compatibility allows.

## References

- [Kubernetes Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)