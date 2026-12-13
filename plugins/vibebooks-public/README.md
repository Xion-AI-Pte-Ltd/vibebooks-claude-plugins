# Vibebooks for Claude

Connect your Vibebooks account and choose the companies you want to use in Claude. Ask “Show my Vibebooks companies” to get started. Select a company before asking for a report, unpaid bills, sales invoices, or Vault document metadata. Generating a financial report can update balances or queue ledger repairs.

With your confirmation and the required Vibebooks permissions, Claude can create and edit bill drafts, submit bills for review, return eligible bills to Draft, and create or edit Sales Hub invoice drafts. Complete bill approval and payment, or invoice approval and sending, in Vibebooks.

Ask Jasmine a question about your selected company and continue the same saved conversation with a follow-up. Sending a message saves a turn and may consume Vibebooks credits.

In Claude Code, use `/mcp` to authenticate the Vibebooks connection. Start with `/vibebooks-public:vibebooks-context` for company workflows or `/vibebooks-public:ask-jasmine` for Jasmine.

[Vibebooks support](https://vibebooks.com/contact/) · [Privacy policy](https://vibebooks.com/privacy-policy/) · [Terms of service](https://vibebooks.com/terms/)

## License and service access

The plugin configuration, skills and documentation are free to use under the [MIT License](LICENSE). Xion.AI reserves rights to the Vibebooks logo and trademarks. Using the hosted service requires an authorized Vibebooks account. Your subscription and usage charges apply under the [Vibebooks terms of service](https://vibebooks.com/terms/).

## Claude Code installation

```text
/plugin install vibebooks-public --marketplace Xion-AI-Pte-Ltd/vibebooks-claude-plugins
```

If a company is missing, check your Vibebooks permissions and the companies you selected during sign-in. If you can read records but cannot save drafts, check write consent and your company permissions.
