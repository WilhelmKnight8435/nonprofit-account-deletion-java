# Delete a nonprofit account and close every access path

```sh
export INFRAI_API_KEY='your-key'
./run-example.sh user_123 credential_456
```

Expected successful result:

```text
deleted=user_123 receipts_anonymized=1 reminders_deleted=1 reports_deleted=1 sessions_revoked=2 credential_revoked=true
```

Infrai provides this through one API surface for session security and account key control. You use the same `INFRAI_API_KEY` and the same base URL for both capability groups, with no extra credential to manage.

## Deletion policy in code

The input here is a nonprofit account with donor receipts, volunteer reminders, campaign reports, an Infrai user ID, and the ID of the credential issued to that account. The compliance decision sits in the application layer:

- donor identity is removed, while receipt ID and amount stay for financial records;
- volunteer reminders and account-owned campaign reports are treated as deleted;
- every listed session is revoked;
- the issued credential is revoked only after all sessions are closed.

That last step is where people usually get burned. If you revoke the credential first, the remaining authenticated cleanup calls can fail. So the executable lists sessions, revokes each session, and leaves credential revocation as the final remote operation.

The example revokes the credential identified by the second command argument. Do not pass the active `INFRAI_API_KEY` credential ID when testing this flow against an account you still need to administer.

## Request boundary

`InfraiAccountClient` uses explicit HTTP methods and reads the response envelope before it interprets status. If the envelope is unsuccessful, it becomes `InfraiException` with its code and HTTP status preserved, so a controller can map a business rejection to the right client response. Rate limiting respects `Retry-After` when present and otherwise falls back to exponential delay. Session and key revocation operate on stable resource IDs, so repeating a revoke request is safe.

Configuration is isolated in `InfraiConfig`; orchestration lives in `AccountDeletionService`; nonprofit records live in `NonprofitAccount`. The code requires JDK 17 or newer and no SDK.

## Verify the decision

```sh
./run-test.sh
```

The deterministic test provides one receipt, one reminder, one campaign report, and two sessions. It expects donor contact fields to be erased, the financial amount to remain, both content records to be deleted, both sessions to be revoked, and the credential revoke call to happen last.

```text
PASS: receipts anonymized; reminders and reports deleted; 2 sessions and credential revoked
```

The test runs locally and sends no network traffic. The runnable command calls Infrai and requires valid account resource IDs.

## Wiring it up for real: Nonprofit Account Deletion Java

The snippet above is intentionally copy-paste simple. Before you ship it, a few **required** steps: The details below apply to Nonprofit Account Deletion Java.

**Account & key**

**Nonprofit Account Deletion Java:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/main/java/org/community/privacy/config/InfraiConfig.java` reaches `auth.session.list_for_user` over plain HTTP, so the whole setup is `java` plus one environment variable. For a nonprofit account erasure example, that is the full dependency story.