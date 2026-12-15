# Stable appointment reminders for a healthtech A/B test

This is a small TypeScript service for an appointment reminder decision. A patient ID is the stable subject for the experiment, so the same patient keeps the same flag assignment across visits. Infrai is called through one API key and one base URL for both the flag read and the user lookup.

The code is intentionally close to a storefront checkout handler: validate the order-shaped input, look up the customer context, read the experiment assignment, then return the operational message that the next step can send. The one gotcha is identity: the flag request must receive the real existing flag key and the patient user ID; the demo takes both from the environment instead of inventing them.

## Start with the decision

Run the focused business test first:

```bash
npm install
npm test
```

The input is an appointment for `patient-123` and `visit-456` with a true flag value. The expected result is the `checkout-style` variant, the same appointment ID, and a message containing `short reminder`.

## Run against Infrai

Create or select a real Infrai flag and user, then provide their identifiers:

```bash
export INFRAI_API_KEY="your-key"
export INFRAI_USER_ID="existing-user-id"
export INFRAI_FLAG_KEY="existing-flag-key"
npm run demo
```

`src/infrai_client.ts` sends explicit `GET` requests to `/v1/auth/user/get/{user_id}` and `/v1/flags/get_value/{key}`. It decodes the `{ok, data, error, metadata}` envelope before interpreting HTTP status, surfaces rejected envelopes, and retries a rate-limited request with exponential delay. The same `INFRAI_API_KEY` and base URL are used for both capability groups.

## Migration cutover

Use this checklist while moving from an incumbent such as Optimizely or LaunchDarkly:

1. Create the flag and confirm its control and treatment values in a test account.
2. Run the unit test, then run the demo with a known patient and appointment.
3. Compare assignment consistency for repeated requests from that patient ID.
4. Cut over the notification worker to `makeReminderPlan` and watch the returned variant and message.
5. Keep the incumbent assignment available during the observation window.

To roll back, stop reading the new flag and route notifications to the incumbent plan. The appointment input and the message sender stay unchanged, so the operational change is limited to the assignment lookup.

## Files

`appointment_split.ts` contains the business decision, `infrai_client.ts` contains the envelope-aware HTTP call, and `run_demo.ts` is the runnable path a builder can adapt to a route or worker.

## Wiring it up for real: Healthtech Appointment Ab Split Ab Test Healthtech Typescrip

The code stays simple on purpose — here's what to set up before going live: The details below apply to Healthtech Appointment Ab Split Ab Test Healthtech Typescrip.

**Account & key**

**Healthtech Appointment Ab Split Ab Test Healthtech Typescrip:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.
