# MCP.AI connector for Conta Simples (unofficial)

### Use your Conta Simples business account data in Claude, ChatGPT and AI agents

> ⚠️ MCP.AI is not affiliated with, sponsored or endorsed by Conta Simples. Conta Simples is a registered trademark of its owner and is mentioned only to indicate which service this connector works with. The connector uses the official Conta Simples API with the credentials (API Key and API Secret) the customer generates in their own account.

Unofficial MCP.AI connector that links your **Conta Simples** business account to Claude, ChatGPT and AI agents. It uses the official Conta Simples API with the credentials (API Key and API Secret) you generate yourself at https://ib.contasimples.com/integracoes/api/credenciais: bank and card statements, balance, bills, corporate cards (list/block/unblock), categories, cost centers, suppliers, users, roles and invites.

- 📊 **18 tools**
- ✏️ **Read and write**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Conector MCP.AI para Conta Simples` and **URL** `https://api.mcp.ai/p_contasimples`.

### Cursor

[➕ Install Conector MCP.AI para Conta Simples in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=contasimples&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jb250YXNpbXBsZXMifQ==)

### VS Code (Copilot Chat)

[➕ Install Conector MCP.AI para Conta Simples in VS Code](vscode:mcp/install?name=contasimples&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_contasimples%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_contasimples
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
List my active corporate cards
Show this month's banking statement
List pending company invites
```

---

## 18 tools available

| Tool | Description |
|---|---|
| `contasimples_list_accounts` | Lista conexões Conta Simples (empresas) vinculadas a este install — id, label e apelido de exibição. |
| `contasimples_summary` | Resumo agregado do período (bancário + cartão) — uma chamada em vez de paginar centenas de transações. |
| `contasimples_balance` | Saldo disponível da Conta PJ AGORA (valor instantâneo em BRL, direto da API, sem cache nem último-valor). |
| `contasimples_bill` | Faturas do cartão de crédito (valores em BRL). |
| `contasimples_card` | Lista cartões corporativos (crédito). |
| `contasimples_card_write_block` | Mutações em cartão: block (body reason opcional), unblock. |
| `contasimples_card_write_unblock` | Mutações em cartão: block (body reason opcional), unblock. |
| `contasimples_category` | Lista categorias financeiras. Aceita `accounts` (agrupa por conta em `accounts[]`). |
| `contasimples_cost_center` | Lista centros de custo da empresa (id, name). |
| `contasimples_supplier` | Lista fornecedores da empresa (id, name, type CUSTOM|DEFAULT). |
| `contasimples_statement_card` | Extrato de cartão de crédito. start_date e end_date (YYYY-MM-DD) emparelhados; janela ≤ 62 dias. types opcional (ex. PURCHASE). limit 5–100. Opcional: keywords — filtro textual client-side nesta página (_meta.keyword_… |
| `contasimples_statement_banking` | Extrato bancário (transações). |
| `contasimples_attachment` | Baixa anexo por ID (PNG/JPEG/PDF) — retorna content_base64, content_type, size_bytes. |
| `contasimples_user` | Lista usuários da empresa (email, limit, next_page_start_key opcionais). |
| `contasimples_user_write_delete` | Remove usuário da empresa (DELETE na API). |
| `contasimples_role` | Lista papéis (roles) para convites de usuário. |
| `contasimples_invite` | Lista convites pendentes ou histórico (status, role_id, limit, next_page_start_key). |
| `contasimples_invite_write_create` | Cria convite: action create com role_id e email. |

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

**Is MCP.AI affiliated with Conta Simples?**
MCP.AI is not affiliated with, sponsored or endorsed by Conta Simples. Conta Simples is a registered trademark of its owner and is mentioned only to indicate which service this connector works with. The connector uses the official Conta Simples API with the credentials (API Key and API Secret) the customer generates in their own account.

**How does it work?**
You generate an API Key and API Secret in your Conta Simples account (Integrations › API › Credentials) and paste them into the connector. MCP.AI calls the official Conta Simples API with those credentials; you can link several companies to the same connector.

**Can the AI move money?**
No. The connector reads statements, balance and bills; the only writes are blocking/unblocking a card, removing a user and creating an invite, always with confirmation.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [contasimples@mcp.ai](mailto:contasimples@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/contasimples-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_contasimples` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
