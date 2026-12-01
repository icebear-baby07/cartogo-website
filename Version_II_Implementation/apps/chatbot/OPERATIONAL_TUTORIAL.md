# Version II chatbot operations

This guide covers the separate Python chatbot in
`Version_II_Implementation/apps/chatbot`. It does not describe the legacy
application or replace the website/API setup in [`../../RUNNING.md`](../../RUNNING.md).

## How the chatbot fits in

The website sends chat requests to the Version II API at
`/api/chatbot/chat`. The API forwards them to `http://127.0.0.1:8003` by
default; set `CHATBOT_URL` in `apps/api/.env` only when the chatbot is running
at a different URL. The chatbot uses Amazon Bedrock for language-model
responses and uses Supabase for its vehicle, company-reference, identity, and
chat-log data.

The standalone page at <http://127.0.0.1:8003/> is for local diagnostics and
direct access. It is not a health check for the database, AWS credentials, or
Bedrock. Chat requests use the service's `/api/chat` endpoint.

## Start the chatbot

1. Install Python 3.10 or later.
2. Configure `apps/chatbot/.env` as described below.
3. Open a terminal in `Version_II_Implementation` and use the launcher for
   your operating system.

   Windows PowerShell:
   ```powershell
   npm.cmd run dev:chatbot
   ```

   Or run `apps\chatbot\start_chat.cmd` from PowerShell.

   Linux/macOS:
   ```sh
   bash apps/chatbot/start_chat.sh
   ```

The Windows launcher creates or repairs `ctg-venv`; the Linux/macOS launcher
uses `.venv-chatbot`. Both install `apps/chatbot/requirements.txt` and start
the server on port `8003`. They may install packages on first run or when
requirements change. Keep the terminal open while using the chatbot. Press
**Ctrl+C** there to stop it. Set `CARTOGO_CHAT_PORT` before launching to use
another port; if you do, set `CHATBOT_URL` in `apps/api/.env` to the matching
chatbot URL.

The chatbot is optional for starting the website and API, but live chat needs
it. If it is stopped, API chat requests return an unavailable-service error.
The website's contact/agent view is a preview and is not connected to a
staffed support queue.

The server binds to all network interfaces. Use it only on a trusted local
network, allow the port through a private-network firewall only when needed,
and do not expose this unauthenticated service directly to the public internet.

## Configure Supabase

Use `apps/chatbot/.env.example` as the template:

```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-server-only-secret
```

Keep each environment assignment on its own line. Never put the service-role
key in the website environment, source control, or chat.

The following resources must already be provisioned:

- `chatbot_reference_documents` and `chatbot_chat_log_documents` tables, each
  with `id` and JSON `document` columns used by the chatbot.
- The `get_cartogo_chatbot_identity` and `list_cartogo_chatbot_fleet` RPC
  functions.

The repository does not include a Supabase schema or bootstrap script. Have
the project owner provide the approved schema and confirm that the
service-role key is for the intended project before using the service.

### Supabase project and ownership handover

Supabase projects belong to organizations. You do not need to recreate the
project or its database just to change who owns it. Choose the option that
matches the handover:

- **Move the existing project to another organization:** Create or identify
  the receiving organization and make sure the receiving account can access
  it. An Owner of the current organization can transfer the project from the
  Supabase Dashboard using the project's transfer action. Project transfer is
  Owner-only; see the [Supabase access-control documentation](https://supabase.com/docs/guides/platform/access-control).
- **Keep the same organization but change its owner:** Invite the receiving
  person as an organization Owner and have them accept. Once another Owner is
  in place, the outgoing Owner can leave the organization. Supabase requires
  each organization to retain at least one Owner.

Before transferring, have the receiving owner confirm the destination
organization, billing responsibility, and access. After the transfer, have
them verify the project appears in the destination organization and that its
database, Auth configuration, Storage, RPCs, and project settings are
available. Then verify the project URL/reference still matches
`apps/chatbot/.env`, `apps/api/.env`, and `apps/website/.env` as applicable.
Because this transfers the existing project, a database export/import should
not be needed. Do not delete the old organization or remove your access until
the new owner confirms the project works and the transfer is complete.

Project transfer and credential rotation are separate tasks. If the
service-role key is rotated, update every service that uses it (at least the
API and chatbot) and restart those processes. Keep the key server-side; never
put it in the website `.env`, source control, or browser code.

## Configure API email (SMTP)

The chatbot does not send email. SMTP is used by the website's API for guest
email verification, inquiry confirmation, rejection, and owner-approval
messages. Configure it in `apps/api/.env`, not in the chatbot or website
environment.

### Create a Gmail sender and connect it to the API

1. Get approval to use a dedicated, organization-controlled sender mailbox.
   If one does not exist, create a Google Account at
   [accounts.google.com/signup](https://accounts.google.com/signup), or ask
   the organization's Google Workspace administrator to create a mailbox.
   Avoid using an employee's personal account.
2. Sign in to that mailbox, add the organization's approved recovery options,
   and enable **2-Step Verification** in Google Account security settings.
   Use an approved authenticator or security key.
3. Open Google's [App Passwords page](https://myaccount.google.com/apppasswords)
   while signed in to the sender account. Create an app password and copy it
   immediately; Google only shows it when created. Use this generated password
   for SMTP, **not** the account's normal password. Google requires 2-Step
   Verification for App Passwords. The option may be unavailable for accounts
   using security-key-only 2-Step Verification, Advanced Protection, or
   Workspace policies; ask the Workspace administrator or use an approved
   SMTP provider supported by the project.
4. Open `apps/api/.env` locally. If it does not exist, copy
   `apps/api/.env.example` to that path first. Set the SMTP entries:

   ```env
   SMTP_USER=sender@example.com
   SMTP_APP_PASSWORD=your-generated-app-password
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_FROM=sender@example.com
   BOOKING_SMTP_FROM=sender@example.com
   ```

   Replace the examples with the sender account and generated app password.
   `SMTP_HOST=smtp.gmail.com` and `SMTP_PORT=587` are Gmail's usual settings;
   port `587` uses STARTTLS, while `465` uses TLS. `SMTP_FROM` is used for
   administrator mail. `BOOKING_SMTP_FROM` optionally overrides the sender
   for booking verification/confirmation; leave it unset to use `SMTP_FROM`.
   The From address must be the authenticated mailbox or an alias authorized
   by the provider.
5. Keep each assignment on its own line. Do not commit `apps/api/.env`, put
   SMTP credentials in the website/chatbot environment, or share them in
   chat/screenshots. The API removes spaces from the generated app password
   when authenticating. Store any production values only in the approved
   secret manager.
6. Restart the API so it loads the new settings. From the Version II
   directory, the combined development command is:

   ```powershell
   npm.cmd run dev
   ```

   Stop the existing process with **Ctrl+C** first. On Linux/macOS, use
   `npm run dev`.
7. In an approved test environment, trigger an email workflow and send only
   to a controlled mailbox. Confirm delivery and sender identity. Do not test
   by sending unsolicited messages to customers.
8. If the sender mailbox or app password is replaced, update the API settings,
   restart the API, verify delivery, and then revoke the old app password.

`GUEST_EMAIL_VERIFICATION_SECRET` is an optional API setting separate from
SMTP authentication. If configured, keep it stable across API restarts and
instances; do not use the Google account password for it.

## Configure identity and company knowledge

The chatbot requires a valid identity record before it can answer. The
identity returned by `get_cartogo_chatbot_identity` must include:

```json
{
  "record_id": "cartogo-bot-identity",
  "record_type": "bot_identity"
}
```

It may include a non-empty `instructions` string, or the structured
`name`, `role`, `organization`, `purpose`, `voice`, `capabilities`, and
`boundaries` fields. `voice` must include a `traits` array and may include a
`language` string.

Company-approved reference documents belong in
`chatbot_reference_documents`. Documents should contain useful text in
`content`; lookup also searches `title`, `topic`, `keywords`, and `tags`. The
chatbot uses keyword matching and provides up to four relevant records as
Bedrock context. Keep this table limited to approved, up-to-date company
information.

The chatbot does not invent company policies when its records do not support
an answer. Only store information approved for processing by the configured
Bedrock model.

## Fleet answers

Vehicle questions use the `list_cartogo_chatbot_fleet` RPC. Records marked
`Inactive` are excluded; availability and recommendation questions are
filtered to vehicles marked `Available`. Ensure fleet records include the
status, model, capacity, and rate fields needed for useful answers.

Try a direct inventory question such as:

> What vehicles are available? Include each vehicle's capacity and rates.

For a focused lookup, ask:

> What are the rates for the Toyota Fortuner?

## Configure Amazon Bedrock

The chatbot uses Boto3's standard AWS credential provider chain. Configure an
approved AWS profile or SSO session for the account running the server, and
grant it permission to invoke the selected Bedrock model. The default model is
`global.amazon.nova-2-lite-v1:0`. Set `BEDROCK_MODEL_ID` to use another
authorized model. Set `AWS_REGION` or `AWS_DEFAULT_REGION` to select a region;
the code falls back to the AWS profile's region and then
`ap-southeast-1`. These optional settings may be added to
`apps/chatbot/.env`; see `.env.example`. Do not put access keys or session
tokens in that file.

The AWS CLI is not required by the Python code itself, but it can be used to
configure or refresh the local AWS profile/SSO session. Keep credentials out
of `.env` and source files. Bedrock requests may incur AWS charges.

### AWS account handover

The chatbot does not store or select a fixed AWS account ID. Bedrock access
comes from the AWS identity resolved by the CLI/SDK credential provider chain.
An account handover therefore requires the receiving account to have its own
authorized identity, Bedrock model access, and billing enabled; it is not
accomplished by copying credentials from the outgoing account.

1. Have the receiving account administrator create or authorize the new
   operator identity/profile and grant least-privilege permission to invoke
   the configured Bedrock model or inference profile in the selected region.
   Confirm that the model is available to that account and that its usage and
   cost are approved.
2. Configure the receiving identity using the organization's approved AWS
   IAM Identity Center/SSO or other credential workflow. Never copy old
   account access keys, cached credentials, or login files to the new account.
3. If using a named profile, select it in the terminal that will start the
   chatbot so the AWS CLI and Boto3 use the same identity. If the chatbot is
   started in a separate terminal, set and verify the profile there too:

   PowerShell:
   ```powershell
   $env:AWS_PROFILE = "receiving-account-profile"
   aws sts get-caller-identity --query "{Account:Account,Arn:Arn}" --output table
   ```

   Linux/macOS:
   ```sh
   export AWS_PROFILE=receiving-account-profile
   aws sts get-caller-identity --query '{Account:Account,Arn:Arn}' --output table
   ```

   Complete the organization's login flow first if required. Verify that the
   displayed account and identity are the intended receiving account before
   starting the chatbot. For the default profile, omit the `AWS_PROFILE`
   assignment and run the same identity check. The all-in-one launcher
   inherits the environment of the terminal from which it is started.
4. Set `AWS_REGION` and `BEDROCK_MODEL_ID` in `apps/chatbot/.env` if the
   receiving account uses a different approved region or model. The values in
   `.env.example` are defaults/examples, not proof that the account has access.
5. Start the chatbot and send a non-sensitive test prompt that requires a
   Bedrock response. Confirm it succeeds, then check the receiving account's
   Bedrock usage/billing view. The chatbot's static page and Supabase-backed
   inventory answers alone do not verify Bedrock access.
6. After the receiving account is verified and the service is operating,
   have the outgoing account administrator revoke the departing identity's
   access. Do not remove any shared resources until their ownership and
   dependencies have been reviewed.

This handover changes the AWS identity used for Bedrock only. The chatbot's
Supabase URL, service-role key, tables, RPCs, and stored chat data are separate
configuration and are not moved or changed by switching AWS accounts. Keep
the Supabase settings only if the receiving operator remains authorized to use
that same project.

## Troubleshooting

- **API says the chatbot is unavailable:** confirm the chatbot terminal is
  running and that `CHATBOT_URL` in `apps/api/.env` matches its address.
- **Startup fails:** check the project URL, server-only key, and required
  tables/RPC functions.
- **The project is missing after transfer:** confirm it was transferred to the
  intended organization and that the receiving account has access there.
- **Identity error:** verify that the configured identity record exists and
  matches the required schema.
- **AWS credentials or Bedrock error:** refresh the approved AWS profile/SSO
  session, verify the selected identity with `aws sts get-caller-identity`,
  then check model access and region.
Chat logs can contain the customer's question, bot response, session/user IDs,
and client IP address. Handle the database and logs as sensitive operational
data; do not use real customer data for unapproved testing.
