# Ferramentas

Conector MCP.AI para Conta Simples expõe 18 ferramentas.

### 1. `contasimples_list_accounts`
**Input**: `accounts` (opcional)

Lista conexões Conta Simples (empresas) vinculadas a este install — id, label e apelido de exibição.

### 2. `contasimples_summary`
**Input**: `start_date`, `end_date`, `top_n` (opcional), `include_canceled` (opcional), `keywords` (opcional), `movement_type` (opcional), `accounts` (opcional)

Resumo agregado do período (bancário + cartão) — uma chamada em vez de paginar centenas de transações.

### 3. `contasimples_balance`
**Input**: `accounts` (opcional)

Saldo disponível da Conta PJ AGORA (valor instantâneo em BRL, direto da API, sem cache nem último-valor).

### 4. `contasimples_bill`
**Input**: `status` (opcional), `due_date` (opcional), `accounts` (opcional)

Faturas do cartão de crédito (valores em BRL).

### 5. `contasimples_card`
**Input**: `status` (opcional), `type` (opcional), `email` (opcional), `product_name` (opcional), `last4` (opcional), `limit` (opcional), `next_page_start_key` (opcional), `accounts` (opcional)

Lista cartões corporativos (crédito).

### 6. `contasimples_card_write_block`
**Input**: `card_id`, `reason` (opcional), `accounts` (opcional), `card_ids` (opcional)

Mutações em cartão: block (body reason opcional), unblock.

### 7. `contasimples_card_write_unblock`
**Input**: `card_id`, `reason` (opcional), `accounts` (opcional), `card_ids` (opcional)

Mutações em cartão: block (body reason opcional), unblock.

### 8. `contasimples_category`
**Input**: `accounts` (opcional)

Lista categorias financeiras. Aceita `accounts` (agrupa por conta em `accounts[]`).

### 9. `contasimples_cost_center`
**Input**: `cost_center_id` (opcional), `accounts` (opcional), `cost_center_ids` (opcional)

Lista centros de custo da empresa (id, name).

### 10. `contasimples_supplier`
**Input**: `supplier_id` (opcional), `accounts` (opcional), `supplier_ids` (opcional)

Lista fornecedores da empresa (id, name, type CUSTOM|DEFAULT).

### 11. `contasimples_statement_card`
**Input**: `start_date` (opcional), `end_date` (opcional), `limit` (opcional), `types` (opcional), `next_page_start_key` (opcional), `keywords` (opcional), `accounts` (opcional)

Extrato de cartão de crédito. start_date e end_date (YYYY-MM-DD) emparelhados; janela ≤ 62 dias. types opcional (ex. PURCHASE). limit 5–100. Opcional: keywords — filtro textual client-side nesta página (_meta.keyword_…

### 12. `contasimples_statement_banking`
**Input**: `account_id` (opcional), `start_date` (opcional), `end_date` (opcional), `limit` (opcional), `sorting` (opcional), `has_attachments` (opcional), `was_conciled` (opcional), `category_ids` (opcional), `cost_center_ids` (opcional), `responsible_email` (opcional), `status` (opcional), `amount_eq` (opcional), `amount_gt` (opcional), `amount_lt` (opcional), `next_page_start_key` (opcional), `keywords` (opcional), `movement_type` (opcional), `accounts` (opcional)

Extrato bancário (transações).

### 13. `contasimples_attachment`
**Input**: `attachment_id`, `accounts` (opcional), `attachment_ids` (opcional)

Baixa anexo por ID (PNG/JPEG/PDF) — retorna content_base64, content_type, size_bytes.

### 14. `contasimples_user`
**Input**: `email` (opcional), `limit` (opcional), `next_page_start_key` (opcional), `accounts` (opcional)

Lista usuários da empresa (email, limit, next_page_start_key opcionais).

### 15. `contasimples_user_write_delete`
**Input**: `user_id`, `accounts` (opcional), `user_ids` (opcional)

Remove usuário da empresa (DELETE na API).

### 16. `contasimples_role`
**Input**: `accounts` (opcional)

Lista papéis (roles) para convites de usuário.

### 17. `contasimples_invite`
**Input**: `status` (opcional), `role_id` (opcional), `limit` (opcional), `next_page_start_key` (opcional), `accounts` (opcional), `role_ids` (opcional)

Lista convites pendentes ou histórico (status, role_id, limit, next_page_start_key).

### 18. `contasimples_invite_write_create`
**Input**: `role_id`, `email`, `accounts` (opcional), `role_ids` (opcional)

Cria convite: action create com role_id e email.

## Prompts de exemplo

```
Liste meus cartões corporativos ativos
Mostre o extrato bancário deste mês
Liste os convites pendentes da empresa
```
