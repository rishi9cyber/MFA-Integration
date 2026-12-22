# Authentication Challenges | Learning Lab

Node.js examples illustrating delivery of one-time codes through SMS and email. Delivery alone does not implement MFA or establish a verified second factor.

## Files
- `Sms-mfa.js`: SMS delivery example.
- `Email-mfa.js`: email delivery example.

## Security limitations
The legacy examples are not safe for production. Do not insert real credentials into source code or expose the endpoints publicly. A complete implementation needs cryptographically secure code generation, short expiration, attempt limits, session binding and single-use verification. Email and SMS are weaker than phishing-resistant authentication.

## Next milestone
Implement a local TOTP verification lab with replay protection and automated negative tests. Prefer WebAuthn for phishing-resistant production authentication.

No live delivery or verification tests have been performed.
