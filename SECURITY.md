# Security Policy

## Supported Versions

We release security patches for the following versions:

| Version | Supported          |
| ------- | ------------------ |
| 0.3.x   | :white_check_mark: |
| < 0.3   | :x:                |

## Reporting a Vulnerability

We take security seriously, especially since Cordon processes log files that may contain sensitive information.

### How to Report

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to the maintainer (see the repository maintainer's profile for contact information).

When reporting, please include:

1. **Description**: A clear description of the vulnerability
2. **Impact**: What could an attacker do with this vulnerability?
3. **Reproduction**: Step-by-step instructions to reproduce the issue
4. **Affected versions**: Which versions are affected?
5. **Suggested fix**: If you have one (optional)

### What to Expect

- **Acknowledgment**: We will acknowledge receipt within 48 hours
- **Assessment**: We will investigate and assess the severity within 7 days
- **Updates**: We will keep you informed of our progress
- **Resolution**: We aim to resolve critical issues within 30 days
- **Credit**: We will credit you in the release notes (unless you prefer anonymity)

### Security Considerations for Cordon Users

Since Cordon processes log files, please be aware:

1. **Log Content**: Cordon reads log file content into memory for processing. Ensure you have appropriate access controls on sensitive log files.

2. **API Keys**: When using the remote backend, API keys are passed to external services. Use environment variables rather than command-line arguments when possible to avoid exposing keys in shell history.

3. **Output Files**: Cordon's output may contain excerpts from your log files. Handle output files with the same sensitivity as the source logs.

4. **Container Usage**: When running in containers, be mindful of volume mounts and ensure logs are not inadvertently exposed.

## Security Best Practices

When using Cordon:

```bash
# Preferred: Use environment variables for API keys
export OPENAI_API_KEY="your-key"
cordon --backend remote --model-name openai/text-embedding-3-small system.log

# Avoid: Passing keys on command line (visible in process list/history)
cordon --backend remote --api-key "your-key" system.log
```

## Scope

This security policy covers:

- The Cordon Python package (`cordon`)
- The official container images (`ghcr.io/calebevans/cordon`)
- The GitHub repository and associated infrastructure

Third-party dependencies are subject to their own security policies.

## Acknowledgments

We appreciate the security research community's efforts in responsibly disclosing vulnerabilities.

