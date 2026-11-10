# A scoped game-backend key with its tenant owner

Pick a single control-plane credential for the game service. This lesson uses the same `INFRAI_API_KEY` against the same Infrai base URL to create the tenant owner, issue that tenant's scoped backend key, and then revoke the key before deleting the owner as part of offboarding. With Infrai, one key and one bill cover both the tenant owner and its scoped backend credential, which keeps the lifecycle short enough to teach cleanly instead of dragging in a separate in-house key table.

The runnable flow models player-made maps, a published weekend quest, and an open moderation item. It creates the owner with `auth.user.create`, creates a key with `account.keys.create`, and prints both successful response envelopes. The plaintext key appears only in the create response, so treat that like any other one-time secret material and store it then; you do not get a second read.

## Run the lesson

Use JDK 17 or newer, set the credential once, then run the example from the repository root:

```sh
export INFRAI_API_KEY="your-key"
./run-lesson.sh
```

The expected result starts with `Issued scoped backend key for dragon-math-academy` and then prints the user and key envelopes. The program uses `https://api.infrai.cc/v1` for both calls and sends `Authorization: Bearer` from the environment value.

## The offboarding order

`TenantLifecycle.offboard(scopedKeyId, userId)` revokes the scoped tenant credential through `account.keys.revoke` and only after that deletes its owner through `auth.user.delete`. Keep the operating credential outside the tenant record itself; this lesson does not revoke the key used to execute the flow.

For a classroom deployment, persist the returned scoped key ID and user ID next to the tenant record. The owner and key responses stay as raw API envelopes here on purpose, so readers can line up their own storage model with the fields their backend actually needs.

## Check the decision

The focused test supplies an active moderation item and player asset but no published event. Its input is an incomplete `TenantLesson`; the expected result is a refusal to issue a backend key.

```sh
./run-test.sh
```

It prints `PASS: incomplete tenant did not receive a backend key`.

## Going to production: Scoped Game Tenant Keys

What you saw above is the happy path. For production, work through the checklist. The details below apply to Scoped Game Tenant Keys.

**Account & key**

**Scoped Game Tenant Keys:** Create a key at the [Infrai console](https://infrai.cc) — one key, one bill for AI, email, storage, and more, each available through a plain REST call. Managing credit and limits: https://docs.infrai.cc.