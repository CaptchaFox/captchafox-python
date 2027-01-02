## 1.1.0

- `VerificationUnavailableError.http_status` is the HTTP status CaptchaFox answered with, such as 429 for a rate limit.

## 1.0.0

- Verify CaptchaFox tokens with siteverify: `CaptchaFoxClient.verify` returns `Passed` or `Rejected`, and raises
  `VerificationUnavailableError` when CaptchaFox cannot be reached in time or answers unexpectedly.
- Python 3.11 and later, no runtime dependencies.
