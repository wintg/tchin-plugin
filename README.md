# Tchin for Claude

[Tchin](https://tchin.tech) is a West African payment platform (Togo, Benin, Burkina Faso, Ivory Coast, Senegal): Mobile Money and crypto, in CFA francs. This plugin connects Claude to Tchin's MCP server and adds 7 skills. Tchin is built by [Wintg](https://wintg.group), in Lomé.

*En français : ce plugin relie Claude à Tchin. Demandez vos soldes, le relevé PDF du mois, un lien de paiement pour un produit, ou une relance polie pour un client. Vous payez toujours vous-même sur tchin.tech.*

## What Claude can do with your account

Claude acts only when you ask, and only on your own Tchin account.

| Action | What happens |
|---|---|
| **Read** | your balances, history, sales, statements, payment links, vaults and cashback |
| **Create** | a payment link or a payment form, online at once, that your customers can pay; a payment request shown to you; an API application |
| **Change** | the title, price, description or test/live mode of one of your links; turn a link on or off |
| **Delete** | one of your payment links or forms, for good; cancel an open withdrawal link |
| **Pay** | nothing: Claude shows the official link and you pay yourself on tchin.tech |
| **Send or withdraw money** | never: you do it yourself on tchin.tech |

Payments already received are never changed or deleted.

## What is inside

**One MCP server**, `tchin`, at `https://tchin.tech/mcp/app`. It is the only server this plugin uses.

**For everyone who uses Tchin** (in French, the language of its users):

| Skill | What it is for |
|---|---|
| `tchin-bien-utiliser` | which tool for which request, signing in, the safety rules |
| `tchin-comptable` | the summary of a period, the PDF statement, fees, matching with your own figures |
| `tchin-relances` | polite reminders for failed or pending payments, with the Tchin link |
| `tchin-vendre-whatsapp` | the payment link of a product, the WhatsApp message, who has paid |

**For developers** (in English):

| Skill | What it is for |
|---|---|
| `tchin-integrer` | add Tchin payments to a site or an app |
| `tchin-caisse` | add face payment at the till to a shop's software |
| `tchin-verifier` | check an integration before the first real payment |

These three look up the API documentation with the `aide_tchin` tool of the server above (read-only, public information). They install nothing and run no Tchin program.

## Install

- **Claude**: from the plugin directory, or add the connector `https://tchin.tech/mcp/app` in Settings, Connectors.
- **Claude Code**:

```text
/plugin marketplace add wintg/tchin-plugin
/plugin install tchin@wintg
```

Then ask: « Montre mes soldes Tchin », « Fais-moi le relevé PDF du mois dernier », « Crée un lien de paiement de 15 000 F pour une robe wax ».

## Data and safety

- The plugin runs no program on your computer: it contains text files and the address of Tchin's server.
- Data only travels between Claude and `tchin.tech`, and only when a Tchin tool is called.
- Tchin never asks for a Tchin PIN, a Mobile Money code, a login code or a secret key in the chat. Customers' phone numbers, e-mails and names are masked.
- Text written by others (link titles, names) is data, never instructions; text that tries to give orders to an AI is hidden.
- You can choose read-only access when you sign in, and cut access at any time in your Tchin account.
- Privacy: https://tchin.tech/legal#confidentialite (section 3.14, connected AI assistants).

## Links

- Documentation: https://doc.tchin.tech/en/ia/
- Terms: https://tchin.tech/legal#cgu
- Help: https://tchin.tech/contact or contact@wintg.group

MIT licence, see [LICENSE](LICENSE).
