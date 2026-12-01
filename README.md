# Unread Email Summariser using n8n

This n8n workflow retrieves up to five unread Gmail messages, asks Google Gemini to summarise each email preview, and sends the combined summaries to an email address of your choice.

The workflow runs **manually** as provided. It does not archive emails or mark them as read.

## How it works

```text
Manual Trigger
    -> Get 5 Unread Emails (Gmail)
    -> Summarise Each Email (AI Agent + Google Gemini Chat Model)
    -> Combine 5 Summaries (Aggregate)
    -> Email Summaries to Me (Gmail)
```

1. **Manual Trigger** starts the workflow when you execute it in the editor.
2. **Get 5 Unread Emails** gets up to five messages using the Gmail unread filter.
3. **Summarise Each Email** passes the sender, subject and snippet fields to the AI Agent. Its prompt requests one line of at most 20 words for each message.
4. **Google Gemini Chat Model** supplies the `gemini-2.5-flash` model to the agent.
5. **Combine 5 Summaries** collects the agent's `output` values into a list.
6. **Email Summaries to Me** joins that list and sends it using Gmail.

The model sees the configured preview fields, not the complete email or attachments. Summaries are AI-generated: review them for accuracy. The 20-word limit is an instruction to the model, not a programmatically enforced limit.

## What you need

- An [n8n Cloud account](https://n8n.io/) or a working [self-hosted n8n instance](https://docs.n8n.io/hosting/), with Gmail and AI nodes available.
- A Google account with Gmail and at least one unread message for testing.
- Access to [Google AI Studio](https://aistudio.google.com/) and a Gemini API key with access to the configured model.
- The [workflow JSON file](./Unread_Email_Summariser.json) from this repository.

### Credentials at a glance

| Credential | Used by | What you need |
| --- | --- | --- |
| Gmail OAuth2 | Both Gmail nodes | A Google account. For self-hosted n8n or custom OAuth, also create a Google Cloud OAuth client ID and client secret. |
| Google Gemini(PaLM) API | Google Gemini Chat Model | A Gemini API key from Google AI Studio. |

You can use the same Gmail credential for both nodes; that account is then used to read and send messages. The destination address is a separate setting in the send node. Google and n8n may apply usage limits or charges; check your account's quota and billing before use.

## Step 1: Import the workflow

1. Download `Unread_Email_Summariser.json` from this repository to your computer.
2. Sign in to your n8n instance and open a new workflow.
3. Open the workflow menu (**...**) in the editor and select **Import from File**.
4. Select `Unread_Email_Summariser.json`.
5. Save the imported workflow.

The imported workflow does not contain your credentials. You must create and select them in your own n8n instance.

## Step 2: Connect Gmail

Choose the option that matches your n8n installation. The same credential can be selected in both Gmail nodes after it has been created.

### Option A: n8n Cloud managed OAuth

1. Open **Get 5 Unread Emails**.
2. In **Credential to connect with**, choose to create a new Gmail OAuth2 credential.
3. Select **Sign in with Google**. If an authentication type selector is shown, choose managed OAuth.
4. Sign in with the Gmail account whose messages you want to summarise, review the requested permissions, and grant access.
5. Save the credential and select it in **Get 5 Unread Emails**.
6. Open **Email Summaries to Me** and select the same Gmail credential.

Managed OAuth does not require you to create your own Google Cloud OAuth client. If you choose custom OAuth instead, follow Option B.

### Option B: Custom OAuth for self-hosted n8n

Self-hosted n8n requires a custom Google OAuth client. Google Cloud's menu labels can change; see the [n8n Google OAuth guide](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/) for current details.

1. In n8n, open **Get 5 Unread Emails** and create a Gmail OAuth2 credential. Keep the credential window open so you can copy its **OAuth Redirect URL**.
2. Sign in to the [Google Cloud Console](https://console.cloud.google.com/). Create a project using the project selector, or select an existing project.
3. Go to **APIs & Services > Library**, find **Gmail API**, and select **Enable**.
4. Go to **APIs & Services > OAuth consent screen** (Google Auth Platform) and complete the setup:
   - Enter an app name, support email, and contact email.
   - Choose **External** for personal Google accounts, or **Internal** if available and appropriate for your Google Workspace organization.
   - For an external app in testing, go to **Audience > Test users** and add the Google account you will connect.
   - Configure authorized domains as required by Google for your n8n host.
5. Go to **APIs & Services > Credentials** and select **Create credentials > OAuth client ID**.
6. Choose **Web application**, name the client, and paste the exact **OAuth Redirect URL** from n8n into **Authorized redirect URIs**. For local development it may look like `http://localhost:5678/rest/oauth2-credential/callback`; use the value displayed by your own instance.
7. Create the client. Copy its **Client ID** and **Client Secret** into the n8n Gmail credential.
8. Select **Sign in with Google**, sign in as the Gmail user, review and grant the requested permissions, and save the credential.
9. Select this credential in both **Get 5 Unread Emails** and **Email Summaries to Me**.

An external OAuth app in testing may require you to reconnect after seven days. Publishing an app for wider use can require Google verification, especially for Gmail permissions; consult Google's requirements before sharing it.

## Step 3: Create and connect a Gemini API key

1. Sign in to [Google AI Studio's API key page](https://aistudio.google.com/apikey).
2. Select **Create API key** and choose an existing Google Cloud project or create a new one.
3. Copy the generated key. Treat it as a secret.
4. In n8n, open **Google Gemini Chat Model** and create a **Google Gemini(PaLM) API** credential.
5. Paste the key into the **API Key** field. Leave the host at the default `https://generativelanguage.googleapis.com` unless the n8n documentation says otherwise.
6. Save and select the credential. Confirm that the model is `gemini-2.5-flash` or choose a model available to your account if necessary.

The Gmail OAuth client and Gemini API key are different credentials. Do not paste the Gemini key into the Gmail credential or commit either secret to the repository.

## Step 4: Set the recipient and check the nodes

1. Open **Email Summaries to Me**.
2. Replace `YOUR_GMAIL_ADDRESS@gmail.com` in **To** with the address that should receive the digest. The connected Gmail account sends the message.
3. Check that the **Subject** is `Your 5 unread emails` or change it to your preference.
4. Keep the message expression as `{{ $json.output.join('\n\n') }}`. If the digest displays without separate lines, select **Text** as the email type in this node.
5. Open **Get 5 Unread Emails** and verify **Message > Get Many**, **Return All** off, **Limit** `5`, and the unread filter. Depending on your n8n version, the operation may be labelled **Get All** instead.
6. Open **Summarise Each Email** and confirm the prompt references `$json.from`, `$json.subject`, and `$json.snippet`. After a test run, inspect the Gmail node's output and adjust these expressions if your n8n version returns different field names or structure.
7. Save the workflow.

## Step 5: Test the workflow

1. Ensure the connected Gmail account has at least one suitable unread email. Avoid sensitive test data.
2. In the workflow editor, select **Execute workflow** or **Test workflow**.
3. Inspect **Get 5 Unread Emails**: it should return up to five unread messages. Check that sender, subject and snippet values are present for the agent.
4. Inspect **Summarise Each Email** and **Combine 5 Summaries** to check the generated summaries and aggregated `output` list.
5. Check **Email Summaries to Me** for a successful send, then check the recipient's inbox and spam folder.

If there are no matching unread messages, downstream nodes normally receive no items and no digest is sent. The email subject stays `Your 5 unread emails` even when fewer than five messages are returned.

## Optional: Run on a schedule

The supplied workflow contains only a Manual Trigger. To run it automatically:

1. Add a **Schedule Trigger** node and connect it to **Get 5 Unread Emails**. You can keep the Manual Trigger for testing.
2. Set the desired interval and time, for example daily at 9:00 AM.
3. Set the workflow timezone in its settings and ensure the n8n instance remains running.
4. Save and **publish/activate** the workflow, as required by your n8n version.

The workflow does not mark messages as read, archive them, or track processed IDs, so later runs can summarise the same messages again. A digest sent to the same mailbox may also be picked up as an unread message. Modify the Gmail filters or workflow if you need different behaviour.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| No messages or no digest | Confirm there are unread messages in the connected account, check the Gmail filter and inspect each node's execution output. |
| `redirect_uri_mismatch` | Copy the exact redirect URL from the n8n credential into the Google OAuth client's authorized redirect URIs, including protocol and port. |
| Google access denied or app not verified | For an external app in testing, add the connected account under **Audience > Test users**. Check any organization restrictions or verification requirements. |
| Gmail credential stops working | Reconnect it; external OAuth apps in testing can expire after seven days. |
| Gemini authentication, model, quota or rate-limit error | Check the API key, model availability, Google AI Studio project, quota and billing, then test again. |
| Empty or inaccurate summaries | Inspect the Gmail node's actual `from`, `subject` and `snippet` output and update the agent's expressions if needed. A preview may not contain the full context. |
| Digest not received | Verify the recipient, send-node credential and execution result; also check spam. |
| Repeated messages or unexpected digest in a later run | The workflow leaves messages unread and does not exclude its own digest. Adjust the filters or add processing logic if required. |

## Privacy and security

- The workflow sends email sender, subject and preview data to Google's Gemini service. Only use it with data you are permitted to process, and review the applicable service and organizational policies.
- Keep OAuth client secrets, API keys and tokens in n8n credentials, not in the workflow JSON, documentation or source control. Restrict who can access the n8n instance and its execution history.
- Review exported workflows before sharing: exports can include credential names and IDs or other sensitive configuration.
- Revoke or rotate compromised credentials and reconnect the affected nodes.

## References

- [n8n: Import and export workflows](https://docs.n8n.io/workflows/export-import/)
- [n8n: Google OAuth2 single-service credentials](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/)
- [n8n: Google Gemini credentials](https://docs.n8n.io/integrations/builtin/credentials/googleai/)
- [n8n: Gmail message operations](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/message-operations/)
- [n8n: Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)
