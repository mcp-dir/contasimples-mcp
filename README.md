# Conector MCP.AI para Conta Simples

### Use os dados da sua conta PJ na Conta Simples no Claude, ChatGPT e agentes de IA

> ⚠️ A MCP.AI não é afiliada, patrocinada nem endossada pela Conta Simples. Conta Simples é marca registrada de seu titular e é citada apenas para indicar com qual serviço este conector funciona. O conector usa a API oficial da Conta Simples com a credencial (API Key e API Secret) que o próprio cliente gera na conta dele.

Conector não oficial da MCP.AI que liga a sua conta PJ na **Conta Simples** ao Claude, ChatGPT e agentes de IA. Usa a API oficial da Conta Simples com a credencial (API Key e API Secret) que você mesmo gera em https://ib.contasimples.com/integracoes/api/credenciais: extratos bancário e de cartão, saldo, faturas, cartões corporativos (listar/bloquear/desbloquear), categorias, centros de custo, fornecedores, usuários, papéis e convites.

- 📊 **18 ferramentas**
- ✏️ **Leitura e escrita**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Conector MCP.AI para Conta Simples` e **URL** `https://api.mcp.ai/p_contasimples`.

### Cursor

[➕ Instalar Conector MCP.AI para Conta Simples no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=contasimples&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jb250YXNpbXBsZXMifQ==)

### VS Code (Copilot Chat)

[➕ Instalar Conector MCP.AI para Conta Simples no VS Code](vscode:mcp/install?name=contasimples&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_contasimples%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_contasimples
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Liste meus cartões corporativos ativos
Mostre o extrato bancário deste mês
Liste os convites pendentes da empresa
```

---

## 18 ferramentas disponíveis

| Tool | Descrição |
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

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Grátis.

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**A MCP.AI é afiliada à Conta Simples?**
A MCP.AI não é afiliada, patrocinada nem endossada pela Conta Simples. Conta Simples é marca registrada de seu titular e é citada apenas para indicar com qual serviço este conector funciona. O conector usa a API oficial da Conta Simples com a credencial (API Key e API Secret) que o próprio cliente gera na conta dele.

**Como funciona?**
Você gera uma API Key e um API Secret na sua conta da Conta Simples (Integrações › API › Credenciais) e cola no conector. A MCP.AI chama a API oficial da Conta Simples com essa credencial; dá para ligar várias empresas no mesmo conector.

**A IA pode movimentar dinheiro?**
Não. O conector lê extratos, saldo e faturas; as únicas escritas são bloquear/desbloquear cartão, remover usuário e criar convite, sempre com confirmação.

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [contasimples@mcp.ai](mailto:contasimples@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/contasimples-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_contasimples` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
