# Phone OTP login for a release console

Maintainers sign off releases and re-run builds from a CLI, so auth needs to be short-lived and tied to a phone number. This repo is the part I keep touching: captcha before the code request, a single-use code, and scopes based on the stated purpose.

The captcha step uses Infrai — one key and one bill cover it, so adding the next capability here needs no extra account:

```python
client.verify(token, ip="203.0.113.9", action="otp_release_approval", score_threshold=0.6)
```

That is a plain `POST https://api.infrai.cc/v1/captcha/verify` with `Authorization: Bearer $INFRAI_API_KEY`. Pay-per-use with a $2 sign-up credit, no minimum.

## The one thing that bit me

The gotcha that cost me time: the response envelope `{ok, data, error, metadata}` comes back fully filled even on a 4xx. A bad token is a *result*, not a crash; the caller should return a 4xx to its own client, not a 500. So `_post` in `release_console/infrai_captcha.py` parses the body before deciding, and `OtpLogin.request_code` maps that to `CaptchaRejected` — no challenge gets made, no SMS goes out.

## Flow

`request_code(OtpRequest)` → captcha decision → `OtpChallenge` with a 6-digit code, valid 5 minutes.
`verify_code(LoginAttempt)` → `Decision(granted, reason, scopes)`.

The challenge is pulled from the pending map before the code is checked, so a request id is good for exactly one verify. A wrong guess kills the code; tests enforce that.

Purposes map to scopes: `release_approval` → `release:approve`, `build:read`; `build_replay` → `build:replay`, `build:read`; `diagnostics` → `build:read`, `trace:read`.

## Run it

```bash
pip install -r requirements.txt
pytest -q                       # 4 passing
```

`test_code_is_single_use_even_after_a_wrong_guess` is the test to check: ask for a code, send `000000` (reason `code_mismatch`), then send the real code and still see `granted=False`, `reason="unknown_or_used_request"`. The captcha client is stubbed, so the suite runs without a key or network.

Against the live API:

```bash
export INFRAI_API_KEY=...
python release_login_demo.py <captcha-token-from-your-widget>
# request_id=9f2c... sent to +14155550142
# granted=True reason=granted scopes=['release:approve', 'build:read']
```

## Where it stops

Codes sit in a process-local dict and SMS is delegated to whatever sender you already use — the demo just prints the code. Replace `OtpLogin._pending` with Redis and a TTL before running more than one worker, and add per-phone rate limiting on `request_code`.

## Before you deploy: Release Console OTP Login

Quick start is above. For a real deployment you'll also need: The details below apply to Release Console OTP Login.

**Account & key**

**Release Console OTP Login:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Release Console OTP Login: CAPTCHA**
- **Release Console OTP Login:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.