---
name: github-actions-cicd
description: GitHub Actions workflow structure, security scanning integration (CodeQL, ZAP), Lighthouse audits, minification, and deployment automation
license: Apache-2.0
---

# GitHub Actions CI/CD Skill

## Purpose

Defines CI/CD pipeline best practices using GitHub Actions for automated testing, security scanning, and deployment.

## Rules

### Workflow Structure

**MUST INCLUDE:**
1. Code quality checks (linting, formatting)
2. Security scanning (CodeQL, Dependabot, ZAP)
3. Performance audits (Lighthouse)
4. Build and minification
5. Deployment (with approval for production)

**Example Workflow:**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Deny everything by default; each job requests only what it needs.
permissions: {}

# All actions are pinned by full commit SHA (tags are mutable and can be
# repointed to malicious code). Replace each <full-40-char-commit-sha> with the
# real SHA of the release in the trailing comment; Dependabot
# (package-ecosystem: github-actions) keeps the pins updated.
jobs:
  validate:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<full-40-char-commit-sha> # v4.x.x
        with:
          persist-credentials: false
      - name: Validate HTML
        run: npm run validate:html
      - name: Lint CSS
        run: npm run lint:css

  security-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write   # only this job uploads SARIF results
    steps:
      - uses: actions/checkout@<full-40-char-commit-sha> # v4.x.x
        with:
          persist-credentials: false
      - name: Initialize CodeQL
        uses: github/codeql-action/init@<full-40-char-commit-sha> # v3.x.x
      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@<full-40-char-commit-sha> # v3.x.x
      - name: ZAP Baseline Scan
        uses: zaproxy/action-baseline@<full-40-char-commit-sha> # v0.10.0
        with:
          target: 'https://www.hack23.com'

  lighthouse:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<full-40-char-commit-sha> # v4.x.x
        with:
          persist-credentials: false
      - name: Run Lighthouse
        uses: treosh/lighthouse-ci-action@<full-40-char-commit-sha> # v10.x.x
        with:
          urls: |
            https://www.hack23.com/
            https://www.hack23.com/services.html
          budgetPath: ./budget.json
          uploadArtifacts: true

  deploy:
    needs: [validate, security-scan, lighthouse]
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    # Environment protection rules: required reviewers approve before the job
    # starts, and the AWS role's OIDC trust policy only accepts
    # sub = repo:<owner>/<repo>:environment:production.
    environment: production
    permissions:
      contents: read
      id-token: write   # OIDC token for AWS — no long-lived keys
    steps:
      - uses: actions/checkout@<full-40-char-commit-sha> # v4.x.x
        with:
          persist-credentials: false
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@<full-40-char-commit-sha> # v4.x.x
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1
      # Publish ONLY public site files (allowlist). Never sync the repository
      # root as-is: it would expose .git/, .github/, docs, scripts and configs.
      # S3 bucket versioning MUST be enabled so a bad sync can be rolled back.
      - name: Sync to S3 (dry run)
        env:
          S3_BUCKET: ${{ secrets.S3_BUCKET }}
        run: |
          aws s3 sync . "s3://$S3_BUCKET" --delete --dryrun \
            --exclude "*" \
            --include "*.html" --include "*.css" --include "*.js" \
            --include "*.png" --include "*.webp" --include "*.jpg" --include "*.svg" --include "*.ico" \
            --include "*.xml" --include "robots.txt" --include ".well-known/*" \
            --exclude ".git/*" --exclude ".github/*" --exclude "node_modules/*" \
            --exclude ".lighthouseci/*" --exclude ".devcontainer/*" --exclude ".vscode/*"
      - name: Sync to S3
        env:
          S3_BUCKET: ${{ secrets.S3_BUCKET }}
        run: |
          aws s3 sync . "s3://$S3_BUCKET" --delete \
            --exclude "*" \
            --include "*.html" --include "*.css" --include "*.js" \
            --include "*.png" --include "*.webp" --include "*.jpg" --include "*.svg" --include "*.ico" \
            --include "*.xml" --include "robots.txt" --include ".well-known/*" \
            --exclude ".git/*" --exclude ".github/*" --exclude "node_modules/*" \
            --exclude ".lighthouseci/*" --exclude ".devcontainer/*" --exclude ".vscode/*"
      - name: Invalidate CloudFront
        run: aws cloudfront create-invalidation --distribution-id ${{ secrets.CF_DIST_ID }} --paths "/*"
```

### Security Best Practices

**MUST:**
- Use OIDC for AWS authentication (no long-lived keys)
- Store secrets in GitHub Secrets
- Use least-privilege IAM roles
- Pin action versions with full commit SHA
- Enable Dependabot for action updates
- Use `permissions` key to minimize token scope

**MUST NOT:**
- Commit secrets to repository
- Use personal access tokens in workflows
- Grant overly broad permissions

## Related Documentation

- [aws-s3-cloudfront SKILL.md](../aws-s3-cloudfront/SKILL.md)
- [secure-development SKILL.md](../../security/secure-development/SKILL.md)
