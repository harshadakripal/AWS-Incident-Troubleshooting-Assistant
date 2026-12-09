# Example: S3 Access Failure

**Status:** Illustrative, safety-enhanced response; not a verbatim recording or a verified live incident.

## Input

My S3 bucket is not publicly accessible.

## AWS Service

Amazon S3.

## Issue Summary

An expected object cannot be retrieved publicly. It is not yet known whether the intended audience is public or authenticated, or which error is returned.

## Possible Causes

- Intended private access is working as configured.
- An access policy, Block Public Access setting, missing permission, or incorrect object URL prevents the request.
- An encryption key permission or distribution configuration may matter depending on the access path.

## Investigation Steps

1. Confirm the expected audience, exact error and access path.
2. Review the object key, bucket permissions, account and bucket public access controls.
3. Check the intended identity's permissions and relevant encryption or distribution settings.
4. Verify access using a narrowly scoped test identity without changing the bucket.

## Recommended Fix

For private objects, use appropriately scoped access, a short-lived presigned URL, or a private CloudFront origin as appropriate. If public distribution is a legitimate requirement, use an approved architecture and obtain security review before changing access controls. Do not expose the bucket merely to eliminate an error. Validate intended and unintended access after an approved change.

## Prevention

Document the access model, review least-privilege policies, monitor unexpected exposure, and test access controls when deployment settings change.
