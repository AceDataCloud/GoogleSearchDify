<!-- Generated from README.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Google Search for Dify

Search Google from a workflow and return structured results such as titles, URLs and snippets.

[Simplified Chinese](README_zh_Hans.md) · [Service and pricing](https://platform.acedata.cloud/services/a9af5926-e8d8-4c5e-bdef-bbebf19cdbc3?utm_source=github&utm_medium=referral&utm_campaign=evergreen)

> **Run your first search.** Install the plugin and configure your Ace API key. [Import the example workflow](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/v0.1.2/docs/quickstart.dify.yml) in Studio, select your credential, and choose **Test Run**. Use the example query or enter your own. Open `data.organic` for titles and links.

## 1. Install

### Install from Dify Marketplace

Open [Google Search](https://marketplace.dify.ai/plugin/acedatacloud/serp) in Dify Marketplace, select **Install**, and choose your workspace.

### Install a local package

If your workspace allows local packages, download the `.difypkg` from [GitHub Releases](https://github.com/AceDataCloud/GoogleSearchDify/releases/latest). In Dify, choose **Plugins → Install Plugins → Local Package** and upload the file.

The plugin needs outbound HTTPS access to `api.acedata.cloud`.

![Installed plugin in Dify](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/90b3fc0436b8483f60eaf915f081f8320707b3d8/_assets/tutorial/01-installed.png)

## 2. Get an API key with the correct access

1. Sign in at [Ace Data Cloud → Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen).
2. Find **General Application**. If it is missing, choose **Initialize General Application**. Its API key can access multiple services your account is entitled to use. A service-specific key is limited to that service. Before the first run, check **Google Search** access and current pricing and balance.
3. If the **General Application** card shows no key, select **Create API Key** first. Then click the copy icon marked **1** below to reuse the selected key. To create a separate Dify key, click **Manage Keys** marked **2**, then **Create**.

![Copy an existing API key or open Manage Keys](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/90b3fc0436b8483f60eaf915f081f8320707b3d8/_assets/tutorial/get-api-key-en.png)

4. For a separate key created through **Manage Keys**, give it a name, such as `Dify`. Set expiration and usage/API restrictions only as needed, then click **Create**. Return to the key list or application card and copy the key. If **Allowed APIs** is enabled, include the synchronous API used here: `/serp/google`.

![Create an optional separate key](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/90b3fc0436b8483f60eaf915f081f8320707b3d8/_assets/tutorial/create-api-key-en.png)

Copy only the token string. Do not add `Bearer `, quotation marks, or the screenshot's redacted characters. A platform management token (for example, a `platform-...` token) is not the generation API key this plugin expects. Confirm service access and a sufficient balance before the first run.

## 3. Authorize Google Search in Dify

1. Open **Integrations → Tools → Tool Plugin → Google Search**.
2. Click **API Key Authorization Configuration**. If an authorization already exists, click **1 Authorization** first, then the configuration button.
3. Enter an **Authorization Name**, such as `Ace Data Cloud`, and paste the copied token into **Ace Data Cloud Bearer Token**.
4. Choose who may use the credential and click **Save**. Never put a key in a prompt or workflow export.

![Dify tool authorization dialog](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/90b3fc0436b8483f60eaf915f081f8320707b3d8/_assets/tutorial/02-authorize.png)

## 4. Build your first Workflow

Open **Studio → Create → Create from Blank → Workflow**, name it, and create this path by dragging from each node's right connector to the next node:

**Start → Google SERP → Output**.

Use the **+** button to add a **Tool**, select this plugin, and choose the exact action above. Rename the tool node **Google Search** to match the screenshots. Leave Start inputs empty for this fixed first example. Leave **Retry on Failure** off on the tool node.

![Workflow connections](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/90b3fc0436b8483f60eaf915f081f8320707b3d8/_assets/tutorial/03-workflow.png)

Select **Google SERP** and set these fields. Leave unmentioned optional fields empty.

| Dify field | First-run value |
|---|---|
| Number (`number`) | `3` |
| Type (`type`) | `search` |
| Page (`page`) | `1` |

**Query** (`query`):

```text
site:dify.ai plugin development
```

This tool is synchronous: it needs no task-query node. **Type** `search` returns web results; use `images`, `news`, `maps`, `places` or `videos` only when you want that result type.

![Fill the generation or search parameters](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/90b3fc0436b8483f60eaf915f081f8320707b3d8/_assets/tutorial/03-configure.png)

## 5. Return the synchronous result

Add an **Output** node and map `status` to **Google Search → status**, `success` to **Google Search → success**, and `data` to **Google Search → data**. No task-query or waiting node is required. Click **Test Run → Start Run**. Inspect `data.organic` for titles, links and snippets.

![Synchronous output mapping](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/90b3fc0436b8483f60eaf915f081f8320707b3d8/_assets/tutorial/05-output.png)

## 6. Check the expected output

A completed result has this shape (the URL below illustrates the field; use your own returned URL):

```json
{
  "status": "succeeded",
  "success": true,
  "data": {
    "organic": "search result list"
  }
}
```

![Actual completed Dify result](https://raw.githubusercontent.com/AceDataCloud/GoogleSearchDify/90b3fc0436b8483f60eaf915f081f8320707b3d8/_assets/tutorial/06-result.png)

Actual run example; your task ID and media URL will differ.

## Troubleshooting

| What you see | What to do |
|---|---|
| Authorization fails / 401 or 403 | Copy the full API token, remove `Bearer `, check service access, balance, expiration and Allowed APIs. |
| Invalid parameter / 400 | Enter a query, choose search, and set Page to 1 and Number to 3 for this example. |
| HTTP 429 | Wait, reduce concurrency and check service limits; do not enable automatic paid retries. |
| Timeout / 5xx | Check request history before trying again. Share the trace ID with support if available. |

## Privacy, cost and support

The free plugin sends your chosen inputs and token to `api.acedata.cloud`; API calls follow current service pricing. Keys stay in Dify credential storage. See [Privacy](https://github.com/AceDataCloud/GoogleSearchDify/blob/main/PRIVACY.md). Only submit content you have permission to process.

[Source](https://github.com/AceDataCloud/GoogleSearchDify) · [Report a problem](https://github.com/AceDataCloud/GoogleSearchDify/issues) · dev@acedata.cloud · [Advanced capabilities](https://github.com/AceDataCloud/GoogleSearchDify/blob/main/CAPABILITIES.md). Development and test evidence live in the source repository, separate from this first-run guide.
