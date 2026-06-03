# otp-nexus

> Vendor-agnostic OTP orchestration for Node.js. Bring your own Redis, bring your own SMS provider.

[![npm version](https://img.shields.io/npm/v/otp-nexus.svg)](https://www.npmjs.com/package/otp-nexus)
[![license](https://img.shields.io/npm/l/otp-nexus.svg)](LICENSE)
[![typescript](https://img.shields.io/badge/TypeScript-first-blue.svg)](https://www.typescriptlang.org/)

---

`otp-nexus` handles OTP generation, hashed storage, rate limiting, and attempt tracking — without owning your billing or locking you into a single SMS provider. Wire it up in minutes, swap providers via config.

```ts
import { OTPService } from 'otp-nexus';
import { MSG91Adapter } from 'otp-nexus/adapters/msg91';

const otp = new OTPService({
  redis: redisClient,
  provider: new MSG91Adapter({ authKey: process.env.MSG91_KEY }),
});

await otp.send('+919876543210');
const result = await otp.verify('+919876543210', '483920');
// { valid: true }
```

---

## Why otp-nexus?

Every Node.js app doing phone verification ends up writing the same boilerplate: generate a code, store it with a TTL, call an SMS API, count wrong guesses, rate-limit sends. `otp-nexus` packages that logic once, correctly, so you never write it again.

| What you get | What you keep control of |
|---|---|
| Secure code generation (`crypto.randomInt`) | Your Redis instance |
| HMAC-hashed storage (never plaintext) | Your SMS provider credentials |
| TTL, attempt counting, rate limiting | Your billing relationship with providers |
| A clean typed interface | Which provider you use and when |
| Pluggable adapter pattern | The ability to swap providers without changing app code |

**Not a hosted service.** `otp-nexus` is a library. It calls provider APIs using your credentials. All charges go to your account. There is no `otp-nexus` server in the middle.

---

## Installation

```bash
npm install otp-nexus ioredis
```

Peer dependencies: `ioredis` (v5+) or `redis` (v4+). Pick one — both are supported.

---

## Quick start

### 1. Initialize the service

```ts
import Redis from 'ioredis';
import { OTPService } from 'otp-nexus';
import { MSG91Adapter } from 'otp-nexus/adapters/msg91';

const redis = new Redis(process.env.REDIS_URL);

const otpService = new OTPService({
  redis,
  provider: new MSG91Adapter({
    authKey: process.env.MSG91_AUTH_KEY!,
    templateId: process.env.MSG91_TEMPLATE_ID,  // optional, for DLT-registered templates
    senderId: 'MYAPP',
  }),
  ttl: 300,              // OTP expires in 5 minutes (default)
  maxAttempts: 5,        // block after 5 wrong guesses (default)
  maxSendsPerWindow: 3,  // max 3 sends per hour per number (default)
  rateLimitWindow: 3600, // 1 hour window in seconds (default)
  codeLength: 6,         // 6-digit OTP (default)
});
```

### 2. Send an OTP

```ts
// In your Express/Fastify route handler:
app.post('/auth/send-otp', async (req, res) => {
  const { phone } = req.body;

  try {
    await otpService.send(phone);
    res.json({ success: true, message: 'OTP sent' });
  } catch (err) {
    if (err.code === 'RATE_LIMIT_EXCEEDED') {
      return res.status(429).json({ error: 'Too many requests. Try again later.' });
    }
    throw err;
  }
});
```

### 3. Verify an OTP

```ts
app.post('/auth/verify-otp', async (req, res) => {
  const { phone, code } = req.body;

  const result = await otpService.verify(phone, code);

  if (result.valid) {
    // Issue session / JWT here
    res.json({ success: true });
  } else {
    res.status(400).json({
      error: result.reason,
      // reason: 'invalid_code' | 'expired' | 'max_attempts_exceeded'
    });
  }
});
```

---

## API reference

### `new OTPService(options)`

| Option | Type | Default | Description |
|---|---|---|---|
| `redis` | `Redis \| RedisClientType` | required | Your ioredis or node-redis client |
| `provider` | `IAdapter` | required | SMS provider adapter |
| `ttl` | `number` | `300` | Code expiry in seconds |
| `maxAttempts` | `number` | `5` | Max wrong guesses before lockout |
| `maxSendsPerWindow` | `number` | `3` | Max sends per number per window |
| `rateLimitWindow` | `number` | `3600` | Rate-limit window in seconds |
| `codeLength` | `number` | `6` | OTP digit length (4–8) |
| `keyPrefix` | `string` | `'otp'` | Redis key namespace |

### `otpService.send(phone, options?)`

Generates a cryptographically random code, stores its HMAC hash in Redis, and dispatches it via the configured provider.

```ts
await otpService.send('+919876543210');

// With context (multiple OTPs per phone for different actions):
await otpService.send('+919876543210', { context: 'login' });
await otpService.send('+919876543210', { context: 'payment' });
```

Throws `OTPNexusError` with codes:
- `RATE_LIMIT_EXCEEDED` — too many sends in the current window
- `PROVIDER_ERROR` — the SMS provider returned an error

### `otpService.verify(phone, code, options?)`

Checks the code against the stored hash. Increments the attempt counter. Deletes the key on success.

```ts
const result = await otpService.verify('+919876543210', '483920');
// result.valid: boolean
// result.reason?: 'invalid_code' | 'expired' | 'max_attempts_exceeded'
// result.attemptsRemaining?: number
```

### `otpService.invalidate(phone, options?)`

Explicitly deletes an OTP (e.g. after the user logs in via a different flow).

```ts
await otpService.invalidate('+919876543210', { context: 'login' });
```

---

## Adapters

### MSG91 (recommended for India)

```ts
import { MSG91Adapter } from 'otp-nexus/adapters/msg91';

new MSG91Adapter({
  authKey: 'your-msg91-auth-key',   // required
  templateId: 'your-template-id',  // required for DLT-compliant sends in India
  senderId: 'MYAPP',               // 6-char DLT sender ID
  retryOn429: true,                // auto-retry once on rate limit (default: true)
})
```

### Twilio SMS

```ts
import { TwilioSmsAdapter } from 'otp-nexus/adapters/twilio-sms';

new TwilioSmsAdapter({
  accountSid: process.env.TWILIO_ACCOUNT_SID!,
  authToken: process.env.TWILIO_AUTH_TOKEN!,
  from: '+15017122661',            // your Twilio number
  messageTemplate: 'Your {{code}} is your verification code. Valid for 5 minutes.',
})
```

Note: this uses Twilio's raw SMS API, not Twilio Verify. OTP state lives in your Redis, not Twilio's servers. Use this adapter if you want full control and lower per-message cost.

### Custom adapter

Implement the `IAdapter` interface to add any provider:

```ts
import type { IAdapter } from 'otp-nexus';

export class MyProviderAdapter implements IAdapter {
  async send(to: string, code: string): Promise<void> {
    // call your provider's API here
    await myProvider.sendSMS(to, `Your code is ${code}`);
  }
}
```

If your provider handles verification server-side (like Twilio Verify or Exotel ExoVerify), also implement `verify`:

```ts
async verify(to: string, code: string): Promise<boolean> {
  return await myProvider.checkCode(to, code);
}
```

When `verify` is present on the adapter, `OTPService` delegates to it instead of checking Redis.

---

## Redis key schema

All keys are namespaced under `otp:` (or your custom `keyPrefix`).

| Key | Stores | TTL |
|---|---|---|
| `otp:{phone}:{context}` | `salt\|hmac(code+salt)` — never plaintext | `options.ttl` |
| `otp:tries:{phone}:{context}` | Attempt counter (integer) | Same as above |
| `otp:rate:send:{phone}` | Send counter (integer) | `options.rateLimitWindow` |

Phone numbers and context values are SHA-256-hashed before use as key segments, so no plaintext PII is written to Redis.

---

## Security notes

- **No plaintext codes.** Codes are stored as `HMAC-SHA256(code + salt)` where `salt` is a fresh random value per OTP. A Redis breach reveals nothing.
- **Cryptographic RNG.** Codes are generated with `crypto.randomInt`, not `Math.random`.
- **Brute-force protection.** `maxAttempts` locks out a number after N consecutive wrong guesses within the OTP's lifetime.
- **Send rate limiting.** `maxSendsPerWindow` prevents OTP bombing. Limits apply per phone number.
- **No PII in keys.** Phone numbers are hashed before use as Redis key segments.
- **Short-lived codes.** Default TTL is 5 minutes. Reduce for higher-security flows.

---

## Supported providers (Phase 1 roadmap)

| Adapter | Status | Notes |
|---|---|---|
| MSG91 | ✅ available | India DLT-compliant |
| Twilio SMS | ✅ available | Raw SMS, BYOC |
| AWS SNS | 🔜 v0.2 | Raw SMS |
| Exotel | 🔜 v0.2 | India, voice fallback |
| Vonage | 🔜 v0.2 | Global |
| Fast2SMS | 🔜 community | India, low-cost |

Want to add a provider? See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## TypeScript

`otp-nexus` is written in TypeScript and ships full type definitions. No `@types/` package needed.

```ts
import type { OTPOptions, OTPResult, IAdapter } from 'otp-nexus';
```

---

## License

MIT © 2025
