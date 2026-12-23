# MCP for Google Ads

### Your Google Ads accounts inside Claude, ChatGPT and AI agents, with Google sign-in

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by Google. Google Ads is a trademark of Google LLC, named only to identify the ad platform.

Manage your own Google Ads accounts from Claude, ChatGPT, Cursor or your own agent through the official Google Ads API. Sign in with Google: no developer token and no Google Cloud project. Your agent reads campaigns, ads, keywords, search terms and change history, reports cost, clicks, conversions and ROAS and, when you ask, pauses, enables, removes or creates campaigns, ad groups, ads and keywords and changes budgets and bids. Changes take effect right away, so keep tool approval on. Hosted: one URL, nothing to install.

- 🔑 **Google sign-in**: no developer token, no Google Cloud project
- 📊 **Performance**: cost, clicks, conversions and ROAS by campaign, for any period
- 🔎 **Keywords and search terms**: what you pay for and what people actually searched
- 🕓 **Change history**: what changed in the account
- ⏯️ **Pause, enable or remove**: campaigns, ad groups, ads and keywords
- 💰 **Budgets and bids**, in the account currency
- 🧱 **Create**: budgets, campaigns, ad groups, keywords, negatives, responsive search ads and sitelinks
- 🏢 **Many accounts**: the accounts under your MCC show up in the same connection
- 🌐 **Mirrored REST API** for your backend, on top of MCP

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for Google Ads` and **URL** `https://api.mcp.ai/p_google_ads`.

### Cursor

[➕ Install MCP for Google Ads in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=google_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9nb29nbGVfYWRzIn0=)

### VS Code (Copilot Chat)

[➕ Install MCP for Google Ads in VS Code](vscode:mcp/install?name=google_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_google_ads%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_google_ads
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
List my Google Ads accounts
How much did I spend today on Google Ads and what is the ROAS per campaign?
Top 10 keywords by cost in the last 7 days
```

---

## 29 tools available

| Tool | Description |
|---|---|
| `google_ads_list_accounts` | List all Google Ads MCCs and ALL customer accounts the OAuth token can access (via customers:listAccessibleCustomers — not just hierarchy of the MCC). |
| `google_ads_status` | Without account: overview of all Google Ads MCCs and customer_ids. |
| `google_ads_account` | Get Google Ads account info: name, currency, timezone for a customer (uses account + customer_id to resolve scope). |
| `google_ads_campaigns` | List Google Ads campaigns with status and budgets. |
| `google_ads_today` | Today Google Ads performance: cost, impressions, clicks, conversions, ROAS per campaign plus _summary. |
| `google_ads_roas` | ROAS for a date range (defaults to current month). |
| `google_ads_ads` | List enabled ads with type, status, campaign name and ad_group_ad.policy_summary (approval_status, review_status, policy_topic_entries) — answers "why is my ad not serving?" without opening the Google Ads UI. |
| `google_ads_keywords_keywords` | Keyword analytics, search terms, status/policy diagnostics, auction diagnostics, or custom GAQL SELECT. |
| `google_ads_keywords_search_terms` | Keyword analytics, search terms, status/policy diagnostics, auction diagnostics, or custom GAQL SELECT. |
| `google_ads_keywords_status` | Keyword analytics, search terms, status/policy diagnostics, auction diagnostics, or custom GAQL SELECT. |
| `google_ads_keywords_diagnostics` | Keyword analytics, search terms, status/policy diagnostics, auction diagnostics, or custom GAQL SELECT. |
| `google_ads_keywords_raw` | Keyword analytics, search terms, status/policy diagnostics, auction diagnostics, or custom GAQL SELECT. |
| `google_ads_performance` | Daily performance breakdown: cost, impressions, clicks, conversions, revenue per day. |
| `google_ads_changes` | Change history / audit log: who changed what in the account and when. |
| `google_ads_campaign_update_status` | Pause, enable or remove one or more Google Ads campaigns. |
| `google_ads_campaign_update_budget` | Update the daily budget of a campaign. |
| `google_ads_ad_group_update_status` | Pause, enable or remove ad groups. |
| `google_ads_ad_update_status` | Pause, enable or remove ads. Each entry needs ad_group_id + ad_id because the ad resource is keyed by both (customers/X/adGroupAds/{ad_group_id}~{ad_id}). |
| `google_ads_keyword_update_status` | Pause, enable or remove keywords. |
| `google_ads_keyword_update_bid` | Update max CPC for one or more keywords. |
| `google_ads_campaign_budget_create` | Create a campaign_budget. Required to create a campaign. Amount is daily, in account currency unit (50 = R$50/day). |
| `google_ads_campaign_create` | Create a Google Ads campaign. Defaults to channel_type=SEARCH, status=PAUSED (safe), bidding_strategy=MANUAL_CPC. Provide budget_id from google_ads_campaign_budget_create. Declares no EU political advertising by defau… |
| `google_ads_ad_group_create` | Create an ad group inside a campaign. |
| `google_ads_keyword_add` | Add positive keywords to an ad group. |
| `google_ads_negative_keyword_add` | Add negative keywords at campaign or ad group scope. |
| `google_ads_responsive_search_ad_create` | Create a Responsive Search Ad (RSA) inside an ad group. |
| `google_ads_sitelinks` | List sitelink assets in the account and where they are attached (campaign / account / ad group level), with each link's resource_name (pass it to google_ads_sitelink_remove) and status. |
| `google_ads_sitelink_create` | Create sitelink extensions and attach them to a campaign (default), the whole account (scope=customer) or an ad group. |
| `google_ads_sitelink_remove` | Detach sitelinks from a campaign / account / ad group. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Free.

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this a Google product?**
No. It's an independent MCP.AI connector that uses the official Google Ads API, with Google's own sign-in. Google Ads is a trademark of Google LLC, named only to identify the platform, with no affiliation, sponsorship or endorsement.

**Do I need a developer token?**
No. You sign in with your Google account and authorize access to Google Ads.

**Can I use my own credentials?**
Yes. On the connection screen, pick Your own credentials and enter your developer token, client ID, client secret, refresh token and MCC. Same tools.

**Google said the app isn't verified. Why?**
This notice can appear while Google hasn't finished verifying the Google Ads permission. Check that the app is named MCP.AI and continue only if you want to authorize it.

**Can the AI change my budget on its own?**
The assistant only changes the account when it uses a write tool, and the change takes effect right away. Keep tool approval on in your assistant and ask to see what will change first.

**How much does it cost?**
It's free. Your ad spend is still billed by Google.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [google_ads@mcp.ai](mailto:google_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/google_ads-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_google_ads` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
