# Sharing & Demo Links
<!-- graph-summary: Shareable links for agents: ck agents demo-link (voice agent demo page, short ?t= link with prefilled variables, version pinning) and ck chat-agents test-link (WhatsApp/website chat test page, --reset to revoke). MCP get_agent_demo_link, get_chat_agent_test_link, reset_chat_agent_test_link. Anyone with a link can use the agent on your account. -->

Two kinds of link let someone try an agent without a login. **Anyone who has the link can use the agent, and it
runs on your account (credits).** Share them only with people you trust; treat them like a key.

## Voice agent demo link
`https://callkaro.ai/demo/<agentId>`: a browser page that starts a test call with the agent.

```bash
ck agents demo-link <agentId>                                   # plain link
ck agents demo-link <agentId> --versions <versionId>            # pinned to one version
ck agents demo-link <agentId> --versions <v> --var name=Asha --var city="New Delhi"   # prefilled variables
ck agents demo-link <agentId> --var name=Asha --long            # long form: every variable in the URL
```

- With variables the CLI makes a **short link** (`?t=<code>`); the same inputs give the same code again.
  `--long` skips the stored code and puts `meta_<name>=<value>` in the URL.
- The agent and version must be on your account. A voice demo link can't be revoked or expire; to stop one
  working, pause or change the agent.

## Chat agent test link
`https://callkaro.ai/chat-test/<id>`: a test chat page for **WhatsApp and website chat agents** in `ai`,
`advanced` or `workflow` mode (not Instagram).

```bash
ck chat-agents test-link <agentId>            # the existing link, or created the first time
ck chat-agents test-link <agentId> --reset    # new link; the old one stops working at once (asks first)
```

## MCP
`get_agent_demo_link` (`agentId`, optional `version`, `variables`), `get_chat_agent_test_link`, and
`reset_chat_agent_test_link` (asks for confirmation). They return the URL.

## Related, not covered here
Embed widgets (`ck widgets`) put an agent on a website; call recording links are separate.
