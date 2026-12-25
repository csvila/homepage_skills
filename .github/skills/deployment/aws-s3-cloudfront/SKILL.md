---
name: aws-s3-cloudfront
description: AWS S3 bucket configuration, CloudFront distribution setup, security headers (CSP, HSTS), cache policies, and SSL/TLS configuration
license: Apache-2.0
---

# AWS S3/CloudFront Deployment Skill

## Purpose

Defines secure configuration and deployment practices for static websites using AWS S3 for storage and CloudFront CDN for global distribution.

## Rules

### S3 Bucket Configuration

**MUST:**
- Block all public access (serve only through CloudFront Origin Access Control, OAC)
- Enable versioning
- Enable server-side encryption (AES-256)
- Enable access logging
- Set lifecycle policies for old versions
- Use least-privilege IAM policies

**Example Bucket Policy (OAC):**

Grant read access to the CloudFront service principal **only** for your own
distribution: the `AWS:SourceArn` condition is mandatory. Without it, any
CloudFront distribution in any AWS account could read the bucket.
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::111122223333:distribution/EDFDVBD6EXAMPLE"
        }
      }
    }
  ]
}
```

### CloudFront Distribution

**MUST:**
- Use HTTPS only (redirect HTTP → HTTPS)
- Use TLS 1.2 as minimum
- Enable HTTP/2 and HTTP/3
- Configure custom SSL certificate (ACM)
- Set appropriate cache TTLs
- Enable gzip/Brotli compression
- Use Origin Access Control (OAC, signing `sigv4`, behavior `always`) for S3; do not use the legacy Origin Access Identity (OAI)
- Configure custom error pages

**Security Headers (Lambda@Edge or CloudFront Functions):**
```javascript
function handler(event) {
  var response = event.response;
  var headers = response.headers;
  
  // Security Headers
  headers['strict-transport-security'] = {
    value: 'max-age=31536000; includeSubDomains; preload'
  };
  // NEVER allow 'unsafe-inline' in script-src: it disables CSP's XSS protection.
  // Move scripts to external .js files; for an inline script that must stay,
  // allow it by hash ('sha256-<base64-hash-of-script-body>', generated at build
  // time). Static S3 sites cannot use per-request nonces, so prefer hashes.
  headers['content-security-policy'] = {
    value: "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'self'"
  };
  headers['x-content-type-options'] = { value: 'nosniff' };
  headers['x-frame-options'] = { value: 'SAMEORIGIN' };
  // X-XSS-Protection is deprecated: the legacy XSS auditor it enabled could itself
  // be abused to leak data. Disable it explicitly and rely on the CSP above.
  headers['x-xss-protection'] = { value: '0' };
  headers['referrer-policy'] = { value: 'strict-origin-when-cross-origin' };
  headers['permissions-policy'] = { value: 'geolocation=(), microphone=(), camera=()' };
  
  return response;
}
```

### Cache Configuration

**Recommended TTLs:**
- HTML files: 0-3600s (1 hour max)
- CSS/JS: 31536000s (1 year, use cache busting)
- Images: 31536000s (1 year)
- Fonts: 31536000s (1 year)

**CloudFront Cache Policy:**
```json
{
  "CachePolicyConfig": {
    "Name": "StaticWebsite-CachePolicy",
    "MinTTL": 0,
    "MaxTTL": 31536000,
    "DefaultTTL": 86400,
    "ParametersInCacheKeyAndForwardedToOrigin": {
      "EnableAcceptEncodingGzip": true,
      "EnableAcceptEncodingBrotli": true,
      "QueryStringsConfig": {
        "QueryStringBehavior": "none"
      },
      "HeadersConfig": {
        "HeaderBehavior": "none"
      },
      "CookiesConfig": {
        "CookieBehavior": "none"
      }
    }
  }
}
```

## Related Documentation

- [github-actions-cicd SKILL.md](../github-actions-cicd/SKILL.md)
- [security-architecture SKILL.md](../../architecture/security-architecture/SKILL.md)
