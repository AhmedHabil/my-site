# Secure Static Website on AWS (S3 + CloudFront)

A static website hosted in a **private S3 bucket** and served worldwide over **HTTPS** through **CloudFront**.

**Live demo:** https://d1n3lgulpoi52j.cloudfront.net

## Architecture

```mermaid
flowchart LR
    V[Visitor] -->|HTTPS| CF[CloudFront]
    CF -->|OAC| S3[(Private S3 bucket)]
```

## Services

- **S3:** stores the website files (`index.html`, `error.html`, `style.css`).
- **CloudFront:** CDN that caches the site close to visitors and serves it over HTTPS.
- **Origin Access Control (OAC):** lets only my CloudFront distribution read the bucket.
- **IAM:** the user and bucket policy that control who can do what.

## Security choices

- Bucket is **private** (Block all public access is ON)
- Bucket policy allows only my CloudFront distribution
- HTTP redirects to **HTTPS**
- **Versioning** enabled on the bucket
- Direct S3 URLs return **Access Denied**

## Deploy

```bash
aws s3 sync . s3://<bucket-name> --exclude ".git/*" --exclude "README.md"
aws cloudfront create-invalidation --distribution-id <id> --paths "/*"
```

## Cost

A few cents per month. The CloudFront free tier covers this traffic.

## Problems I hit and how I solved them

| Problem | Cause | Fix |
|---|---|---|
| `aws configure sso` session name error | Profile had no SSO session name | Re-ran setup with a session name, then used an IAM user key |
| `'more' is not recognized` | The CLI pager program was missing in my terminal | Used `--no-cli-pager` |
| Uploaded files were 2 bytes | Files were saved empty | Saved real content and ran `sync` again |
| `NoSuchBucket` | Wrong bucket name in the command | Listed buckets with `aws s3 ls` and copied the exact name |
| Access Denied on the CloudFront URL | Default root object was empty | Set it to `index.html` |
| Old page after a deploy | CloudFront cache | Ran an invalidation |