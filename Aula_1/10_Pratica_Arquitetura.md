# Navegação
[< Anterior](09_Pratica_Site_Noticias.md) | [Índice](../Aula%201.md)

---

## Prática: Criando a arquitetura de um sistema

**Objetivo:** Criar a arquitetura de um sistema (projeto livre) para ser a base de implementação da próxima aula.

* **Defina:**
  * Funcionalidades principais
  * Tipos de usuários e suas permissões
  * Diagrama de arquitetura (camadas: frontend, backend, banco de dados)
  * Entidades principais e relacionamentos
  * Endpoints da API (principais rotas REST)
  * Tecnologias sugeridas (pode ser genérico: "banco relacional", "framework web", etc.)
  * Fluxos principais (diagrama ou descrição textual)
* **Entregável:**
  * Documento PDF ou Markdown com diagramas (pode usar draw.io, Excalidraw, Mermaid, etc.).
  * Prompts utilizados para criar a arquitetura, indicando a ferramenta utilizada (ex: ChatGPT para as classes + Mermaid para os diagramas, etc.).

---

## Entrega: arquitetura do Norte

O Norte é um aplicativo de organização financeira pessoal para quem usa várias instituições financeiras. Ele reúne contas, cartões e investimentos em um só lugar e mostra quanto do dinheiro dos próximos 30 dias já está comprometido com faturas, parcelas e assinaturas. O projeto vem da trilha Startup One do grupo, e esta arquitetura cobre o MVP web que será implementado na Aula 2.

Na Aula 2 o MVP roda localmente com dados mockados. Por isso a integração real com o Open Finance fica fora deste desenho: os dados das instituições vêm de uma carga fictícia, isolada em um módulo próprio do backend.

### Funcionalidades principais

| # | Funcionalidade | O que o usuário faz |
|---|---|---|
| F1 | Cadastro e login | Cria a conta com e-mail e senha e entra no sistema |
| F2 | Conexão de instituições | Escolhe uma instituição do catálogo, define escopos e prazo do consentimento (3, 6 ou 12 meses) e recebe as contas daquela instituição |
| F3 | Visão consolidada | Vê o saldo somado de todas as contas, separado por instituição e por tipo de conta |
| F4 | Extrato unificado | Consulta as transações de todas as contas em uma lista só, com filtros e busca, já categorizadas; pode reclassificar uma transação |
| F5 | Comprometido | Vê as faturas em formação, as parcelas futuras e as assinaturas recorrentes, com o total comprometido nos próximos 30 dias e o valor livre para gastar |
| F6 | Alertas | Recebe avisos na central do app antes de a fatura ou um envelope estourar |
| F7 | Orçamento por envelopes | Define um limite mensal por categoria e acompanha o consumo |
| F8 | Central de privacidade | Lista os consentimentos, revoga uma conexão, exporta os dados em CSV ou JSON, exclui a conta e consulta a trilha de auditoria |
| F9 | Espaço compartilhado | Convida um segundo titular, que passa a ver e gerenciar tudo junto com o titular |
| F10 | Administração | A equipe do Norte mantém o catálogo de instituições, as categorias e as regras de categorização, e acompanha métricas de uso |

### Tipos de usuários e permissões

Todo dado financeiro pertence a um espaço. Cada usuário participa de um único espaço, como titular ou como segundo titular. O plano (Free ou Norte+) é do espaço.

| Ação | Titular | Segundo titular | Administrador |
|---|---|---|---|
| Ver saldos, extrato, comprometido e alertas do espaço | Sim | Sim | Não |
| Conectar instituição e sincronizar | Sim | Sim | Não |
| Revogar conexão | Só as que ele consentiu | Só as que ele consentiu | Não |
| Reclassificar transação e gerenciar envelopes | Sim | Sim | Não |
| Convidar ou remover o segundo titular | Sim | Não | Não |
| Exportar os dados do espaço | Sim | Sim | Não |
| Excluir a própria conta | Sim | Sim | Não |
| Ver a trilha de auditoria do espaço | Sim | Sim | Não |
| Manter instituições, categorias padrão e regras | Não | Não | Sim |
| Bloquear usuário e alterar o plano de um espaço | Não | Não | Sim |
| Ver métricas agregadas de uso | Não | Não | Sim |

O administrador nunca acessa saldos nem transações de um espaço. As métricas dele são contagens: usuários, conexões por instituição, taxa de categorização automática.

Diferenças por plano:

| Recurso | Free | Norte+ |
|---|---|---|
| Conexões ativas | Até 2 | Ilimitadas |
| Visão consolidada, extrato, comprometido, alertas, envelopes | Sim | Sim |
| Central de privacidade | Sim | Sim |
| Espaço compartilhado com segundo titular | Não | Sim |

### Diagrama de arquitetura

O backend é um monólito em camadas: controllers recebem as requisições, serviços concentram as regras de negócio e repositórios falam com o banco. O agendador roda dentro do mesmo processo.

```mermaid
flowchart TB
    subgraph FE["Frontend (SPA web responsiva)"]
        UI["Telas: painel, extrato, comprometido,<br/>envelopes, alertas, privacidade, admin"]
        CLI["Cliente HTTP + guarda do token"]
        UI --> CLI
    end

    subgraph BE["Backend (monólito em camadas)"]
        CTRL["Controllers REST /api/v1<br/>autenticação JWT e checagem de papel"]
        SVC["Serviços: contas, transações, comprometido,<br/>envelopes, alertas, espaço, privacidade, admin"]
        REPO["Repositórios (ORM)"]
        JOB["Agendador<br/>sincronização 4x ao dia e cálculo de alertas"]
        FONTE["Fonte de dados financeiros<br/>(carga fictícia em JSON)"]
        CTRL --> SVC
        JOB --> SVC
        SVC --> REPO
        SVC --> FONTE
    end

    subgraph DB["Banco de dados relacional"]
        PG[("PostgreSQL")]
    end

    CLI -- "HTTPS + JSON" --> CTRL
    REPO --> PG
```

| Camada | Responsabilidade | Não faz |
|---|---|---|
| Frontend | Telas, navegação, formulários, gráficos, guarda do token | Regra de negócio e cálculo de comprometido |
| Controllers | Validação de entrada, autenticação, checagem de papel e de espaço | Acesso direto ao banco |
| Serviços | Regras de negócio, categorização, cálculo de comprometido e de alertas, limites de plano | Detalhes de HTTP ou de SQL |
| Repositórios | Consultas e gravação, sempre filtradas pelo espaço do usuário | Regra de negócio |
| Agendador | Dispara a sincronização e o recálculo de alertas | Lógica própria: chama os mesmos serviços da API |
| Fonte de dados | Entrega contas, transações e faturas de uma instituição | Persistência |

### Entidades principais e relacionamentos

```mermaid
erDiagram
    USUARIO ||--|| MEMBRO_ESPACO : participa
    ESPACO ||--|{ MEMBRO_ESPACO : tem
    ESPACO ||--o{ CONVITE : emite
    ESPACO ||--o{ CONEXAO : possui
    USUARIO ||--o{ CONEXAO : consente
    INSTITUICAO ||--o{ CONEXAO : origina
    CONEXAO ||--|{ CONTA : traz
    CONTA ||--o{ TRANSACAO : registra
    CONTA ||--o{ FATURA : fecha
    FATURA ||--o{ TRANSACAO : agrupa
    CATEGORIA ||--o{ TRANSACAO : classifica
    CATEGORIA ||--o{ REGRA_CATEGORIZACAO : aplica
    CATEGORIA ||--o{ ENVELOPE : limita
    ESPACO ||--o{ ENVELOPE : define
    ESPACO ||--o{ RECORRENCIA : detecta
    ESPACO ||--o{ ALERTA : recebe
    USUARIO ||--o{ REGISTRO_AUDITORIA : gera

    USUARIO {
        uuid id PK
        string nome
        string email UK
        string senha_hash
        string papel_sistema "USUARIO ou ADMIN"
        string status "ATIVO ou BLOQUEADO"
    }
    ESPACO {
        uuid id PK
        string nome
        string plano "FREE ou NORTE_PLUS"
    }
    MEMBRO_ESPACO {
        uuid espaco_id FK
        uuid usuario_id FK
        string papel "TITULAR ou SEGUNDO_TITULAR"
    }
    CONVITE {
        uuid id PK
        uuid espaco_id FK
        string email
        string token UK
        string status "PENDENTE, ACEITO ou EXPIRADO"
        datetime expira_em
    }
    INSTITUICAO {
        uuid id PK
        string nome
        string tipo "BANCO, CARTEIRA ou CORRETORA"
        boolean ativa
    }
    CONEXAO {
        uuid id PK
        uuid espaco_id FK
        uuid usuario_id FK
        uuid instituicao_id FK
        string escopos
        string status "ATIVA, REVOGADA ou EXPIRADA"
        datetime consentido_em
        datetime expira_em
        datetime ultima_sinc_em
    }
    CONTA {
        uuid id PK
        uuid conexao_id FK
        string tipo "CORRENTE, POUPANCA, CARTAO ou INVESTIMENTO"
        string apelido
        decimal saldo
        decimal limite
        int dia_fechamento
        int dia_vencimento
    }
    TRANSACAO {
        uuid id PK
        uuid conta_id FK
        uuid categoria_id FK
        uuid fatura_id FK
        date data
        string descricao
        decimal valor
        string tipo "ENTRADA ou SAIDA"
        int parcela_atual
        int parcelas_total
        boolean categoria_manual
    }
    FATURA {
        uuid id PK
        uuid conta_id FK
        date fechamento
        date vencimento
        decimal valor_parcial
        string status "ABERTA, FECHADA ou PAGA"
    }
    RECORRENCIA {
        uuid id PK
        uuid espaco_id FK
        uuid conta_id FK
        string descricao
        decimal valor_estimado
        int dia_previsto
    }
    CATEGORIA {
        uuid id PK
        string nome
    }
    REGRA_CATEGORIZACAO {
        uuid id PK
        uuid categoria_id FK
        string padrao_descricao
    }
    ENVELOPE {
        uuid id PK
        uuid espaco_id FK
        uuid categoria_id FK
        string mes "AAAA-MM"
        decimal limite
    }
    ALERTA {
        uuid id PK
        uuid espaco_id FK
        string tipo "FATURA, ENVELOPE ou VENCIMENTO"
        string mensagem
        boolean lido
        datetime criado_em
    }
    REGISTRO_AUDITORIA {
        uuid id PK
        uuid usuario_id FK
        string acao
        string detalhe
        datetime criado_em
    }
```

O mesmo modelo está em DBML no arquivo [resources/norte.dbml](resources/norte.dbml), com tipos, enums, chaves e índices. O diagrama gerado a partir dele está [neste link do dbdiagram.io](https://dbdiagram.io/embed#c=UHJvamVjdCBub3J0ZSB7CiAgZGF0YWJhc2VfdHlwZTogJ1Bvc3RncmVTUUwnCiAgTm90ZTogJ05vcnRlIC0gTVZQIHdlYi4gTW9kZWxvIGRlIGRhZG9zIGRhIHByYXRpY2EgZGUgYXJxdWl0ZXR1cmEgKEF1bGEgMSkuJwp9CgpFbnVtIHBhcGVsX3Npc3RlbWEgewogIFVTVUFSSU8KICBBRE1JTgp9CgpFbnVtIHN0YXR1c191c3VhcmlvIHsKICBBVElWTwogIEJMT1FVRUFETwp9CgpFbnVtIHBsYW5vIHsKICBGUkVFCiAgTk9SVEVfUExVUwp9CgpFbnVtIHBhcGVsX2VzcGFjbyB7CiAgVElUVUxBUgogIFNFR1VORE9fVElUVUxBUgp9CgpFbnVtIHN0YXR1c19jb252aXRlIHsKICBQRU5ERU5URQogIEFDRUlUTwogIEVYUElSQURPCn0KCkVudW0gdGlwb19pbnN0aXR1aWNhbyB7CiAgQkFOQ08KICBDQVJURUlSQQogIENPUlJFVE9SQQp9CgpFbnVtIHN0YXR1c19jb25leGFvIHsKICBBVElWQQogIFJFVk9HQURBCiAgRVhQSVJBREEKfQoKRW51bSB0aXBvX2NvbnRhIHsKICBDT1JSRU5URQogIFBPVVBBTkNBCiAgQ0FSVEFPCiAgSU5WRVNUSU1FTlRPCn0KCkVudW0gdGlwb190cmFuc2FjYW8gewogIEVOVFJBREEKICBTQUlEQQp9CgpFbnVtIHN0YXR1c19mYXR1cmEgewogIEFCRVJUQQogIEZFQ0hBREEKICBQQUdBCn0KCkVudW0gdGlwb19hbGVydGEgewogIEZBVFVSQQogIEVOVkVMT1BFCiAgVkVOQ0lNRU5UTwp9CgpUYWJsZSB1c3VhcmlvIHsKICBpZCB1dWlkIFtwa10KICBub21lIHZhcmNoYXIgW25vdCBudWxsXQogIGVtYWlsIHZhcmNoYXIgW25vdCBudWxsLCB1bmlxdWVdCiAgc2VuaGFfaGFzaCB2YXJjaGFyIFtub3QgbnVsbF0KICBwYXBlbF9zaXN0ZW1hIHBhcGVsX3Npc3RlbWEgW25vdCBudWxsLCBkZWZhdWx0OiAnVVNVQVJJTyddCiAgc3RhdHVzIHN0YXR1c191c3VhcmlvIFtub3QgbnVsbCwgZGVmYXVsdDogJ0FUSVZPJ10KICBjcmlhZG9fZW0gdGltZXN0YW1wIFtub3QgbnVsbF0KfQoKVGFibGUgZXNwYWNvIHsKICBpZCB1dWlkIFtwa10KICBub21lIHZhcmNoYXIgW25vdCBudWxsXQogIHBsYW5vIHBsYW5vIFtub3QgbnVsbCwgZGVmYXVsdDogJ0ZSRUUnXQogIGNyaWFkb19lbSB0aW1lc3RhbXAgW25vdCBudWxsXQp9CgpUYWJsZSBtZW1icm9fZXNwYWNvIHsKICBlc3BhY29faWQgdXVpZCBbbm90IG51bGwsIHJlZjogPiBlc3BhY28uaWRdCiAgdXN1YXJpb19pZCB1dWlkIFtub3QgbnVsbCwgdW5pcXVlLCByZWY6IC0gdXN1YXJpby5pZCwgbm90ZTogJ2NhZGEgdXN1YXJpbyBwYXJ0aWNpcGEgZGUgdW0gdW5pY28gZXNwYWNvJ10KICBwYXBlbCBwYXBlbF9lc3BhY28gW25vdCBudWxsXQoKICBpbmRleGVzIHsKICAgIChlc3BhY29faWQsIHVzdWFyaW9faWQpIFtwa10KICB9Cn0KClRhYmxlIGNvbnZpdGUgewogIGlkIHV1aWQgW3BrXQogIGVzcGFjb19pZCB1dWlkIFtub3QgbnVsbCwgcmVmOiA%2BIGVzcGFjby5pZF0KICBlbWFpbCB2YXJjaGFyIFtub3QgbnVsbF0KICB0b2tlbiB2YXJjaGFyIFtub3QgbnVsbCwgdW5pcXVlXQogIHN0YXR1cyBzdGF0dXNfY29udml0ZSBbbm90IG51bGwsIGRlZmF1bHQ6ICdQRU5ERU5URSddCiAgZXhwaXJhX2VtIHRpbWVzdGFtcCBbbm90IG51bGxdCn0KClRhYmxlIGluc3RpdHVpY2FvIHsKICBpZCB1dWlkIFtwa10KICBub21lIHZhcmNoYXIgW25vdCBudWxsXQogIHRpcG8gdGlwb19pbnN0aXR1aWNhbyBbbm90IG51bGxdCiAgYXRpdmEgYm9vbGVhbiBbbm90IG51bGwsIGRlZmF1bHQ6IHRydWVdCn0KClRhYmxlIGNvbmV4YW8gewogIGlkIHV1aWQgW3BrXQogIGVzcGFjb19pZCB1dWlkIFtub3QgbnVsbCwgcmVmOiA%2BIGVzcGFjby5pZF0KICB1c3VhcmlvX2lkIHV1aWQgW25vdCBudWxsLCByZWY6ID4gdXN1YXJpby5pZCwgbm90ZTogJ3F1ZW0gZGV1IG8gY29uc2VudGltZW50byddCiAgaW5zdGl0dWljYW9faWQgdXVpZCBbbm90IG51bGwsIHJlZjogPiBpbnN0aXR1aWNhby5pZF0KICBlc2NvcG9zIHZhcmNoYXIgW25vdCBudWxsXQogIHN0YXR1cyBzdGF0dXNfY29uZXhhbyBbbm90IG51bGwsIGRlZmF1bHQ6ICdBVElWQSddCiAgY29uc2VudGlkb19lbSB0aW1lc3RhbXAgW25vdCBudWxsXQogIGV4cGlyYV9lbSB0aW1lc3RhbXAgW25vdCBudWxsXQogIHVsdGltYV9zaW5jX2VtIHRpbWVzdGFtcAp9CgpUYWJsZSBjb250YSB7CiAgaWQgdXVpZCBbcGtdCiAgY29uZXhhb19pZCB1dWlkIFtub3QgbnVsbCwgcmVmOiA%2BIGNvbmV4YW8uaWRdCiAgdGlwbyB0aXBvX2NvbnRhIFtub3QgbnVsbF0KICBhcGVsaWRvIHZhcmNoYXIgW25vdCBudWxsXQogIHNhbGRvIGRlY2ltYWwoMTQsMikgW25vdCBudWxsXQogIGxpbWl0ZSBkZWNpbWFsKDE0LDIpIFtub3RlOiAnc28gcGFyYSBDQVJUQU8nXQogIGRpYV9mZWNoYW1lbnRvIGludCBbbm90ZTogJ3NvIHBhcmEgQ0FSVEFPJ10KICBkaWFfdmVuY2ltZW50byBpbnQgW25vdGU6ICdzbyBwYXJhIENBUlRBTyddCn0KClRhYmxlIGZhdHVyYSB7CiAgaWQgdXVpZCBbcGtdCiAgY29udGFfaWQgdXVpZCBbbm90IG51bGwsIHJlZjogPiBjb250YS5pZF0KICBmZWNoYW1lbnRvIGRhdGUgW25vdCBudWxsXQogIHZlbmNpbWVudG8gZGF0ZSBbbm90IG51bGxdCiAgdmFsb3JfcGFyY2lhbCBkZWNpbWFsKDE0LDIpIFtub3QgbnVsbF0KICBzdGF0dXMgc3RhdHVzX2ZhdHVyYSBbbm90IG51bGwsIGRlZmF1bHQ6ICdBQkVSVEEnXQp9CgpUYWJsZSBjYXRlZ29yaWEgewogIGlkIHV1aWQgW3BrXQogIG5vbWUgdmFyY2hhciBbbm90IG51bGwsIHVuaXF1ZV0KfQoKVGFibGUgdHJhbnNhY2FvIHsKICBpZCB1dWlkIFtwa10KICBjb250YV9pZCB1dWlkIFtub3QgbnVsbCwgcmVmOiA%2BIGNvbnRhLmlkXQogIGNhdGVnb3JpYV9pZCB1dWlkIFtyZWY6ID4gY2F0ZWdvcmlhLmlkXQogIGZhdHVyYV9pZCB1dWlkIFtyZWY6ID4gZmF0dXJhLmlkXQogIGRhdGEgZGF0ZSBbbm90IG51bGxdCiAgZGVzY3JpY2FvIHZhcmNoYXIgW25vdCBudWxsXQogIHZhbG9yIGRlY2ltYWwoMTQsMikgW25vdCBudWxsXQogIHRpcG8gdGlwb190cmFuc2FjYW8gW25vdCBudWxsXQogIHBhcmNlbGFfYXR1YWwgaW50CiAgcGFyY2VsYXNfdG90YWwgaW50CiAgY2F0ZWdvcmlhX21hbnVhbCBib29sZWFuIFtub3QgbnVsbCwgZGVmYXVsdDogZmFsc2UsIG5vdGU6ICdjYXRlZ29yaWEgZGVmaW5pZGEgcGVsbyB1c3VhcmlvIG5hbyBlIHNvYnJlc2NyaXRhJ10KCiAgaW5kZXhlcyB7CiAgICAoY29udGFfaWQsIGRhdGEpCiAgfQp9CgpUYWJsZSByZWdyYV9jYXRlZ29yaXphY2FvIHsKICBpZCB1dWlkIFtwa10KICBjYXRlZ29yaWFfaWQgdXVpZCBbbm90IG51bGwsIHJlZjogPiBjYXRlZ29yaWEuaWRdCiAgcGFkcmFvX2Rlc2NyaWNhbyB2YXJjaGFyIFtub3QgbnVsbF0KfQoKVGFibGUgcmVjb3JyZW5jaWEgewogIGlkIHV1aWQgW3BrXQogIGVzcGFjb19pZCB1dWlkIFtub3QgbnVsbCwgcmVmOiA%2BIGVzcGFjby5pZF0KICBjb250YV9pZCB1dWlkIFtub3QgbnVsbCwgcmVmOiA%2BIGNvbnRhLmlkXQogIGRlc2NyaWNhbyB2YXJjaGFyIFtub3QgbnVsbF0KICB2YWxvcl9lc3RpbWFkbyBkZWNpbWFsKDE0LDIpIFtub3QgbnVsbF0KICBkaWFfcHJldmlzdG8gaW50IFtub3QgbnVsbF0KfQoKVGFibGUgZW52ZWxvcGUgewogIGlkIHV1aWQgW3BrXQogIGVzcGFjb19pZCB1dWlkIFtub3QgbnVsbCwgcmVmOiA%2BIGVzcGFjby5pZF0KICBjYXRlZ29yaWFfaWQgdXVpZCBbbm90IG51bGwsIHJlZjogPiBjYXRlZ29yaWEuaWRdCiAgbWVzIGNoYXIoNykgW25vdCBudWxsLCBub3RlOiAnQUFBQS1NTSddCiAgbGltaXRlIGRlY2ltYWwoMTQsMikgW25vdCBudWxsXQoKICBpbmRleGVzIHsKICAgIChlc3BhY29faWQsIGNhdGVnb3JpYV9pZCwgbWVzKSBbdW5pcXVlXQogIH0KfQoKVGFibGUgYWxlcnRhIHsKICBpZCB1dWlkIFtwa10KICBlc3BhY29faWQgdXVpZCBbbm90IG51bGwsIHJlZjogPiBlc3BhY28uaWRdCiAgdGlwbyB0aXBvX2FsZXJ0YSBbbm90IG51bGxdCiAgbWVuc2FnZW0gdmFyY2hhciBbbm90IG51bGxdCiAgbGlkbyBib29sZWFuIFtub3QgbnVsbCwgZGVmYXVsdDogZmFsc2VdCiAgY3JpYWRvX2VtIHRpbWVzdGFtcCBbbm90IG51bGxdCn0KClRhYmxlIHJlZ2lzdHJvX2F1ZGl0b3JpYSB7CiAgaWQgdXVpZCBbcGtdCiAgdXN1YXJpb19pZCB1dWlkIFtub3QgbnVsbCwgcmVmOiA%2BIHVzdWFyaW8uaWRdCiAgYWNhbyB2YXJjaGFyIFtub3QgbnVsbF0KICBkZXRhbGhlIHZhcmNoYXIKICBjcmlhZG9fZW0gdGltZXN0YW1wIFtub3QgbnVsbF0KfQ%3D%3D).

O comprometido não tem tabela própria. O serviço calcula o valor a cada consulta somando três partes: faturas abertas com vencimento na janela, parcelas futuras (transações em que `parcela_atual` é menor que `parcelas_total`) e recorrências com dia previsto na janela.

### Regras de negócio

| # | Regra |
|---|---|
| R1 | Toda consulta e toda gravação de dado financeiro é filtrada pelo espaço do usuário autenticado |
| R2 | Um espaço Free aceita no máximo 2 conexões ativas; a terceira é recusada com a indicação do plano Norte+ |
| R3 | Só um espaço Norte+ pode convidar um segundo titular, e cada espaço tem no máximo dois membros |
| R4 | No espaço compartilhado os dois titulares veem e gerenciam tudo; a única exceção é a revogação, que cabe a quem deu o consentimento |
| R5 | Revogar uma conexão interrompe a sincronização e apaga as contas, transações e faturas que vieram dela |
| R6 | Uma conexão expira no fim do prazo do consentimento e deixa de sincronizar até ser renovada |
| R7 | A categorização automática aplica as regras do administrador sobre a descrição da transação; uma categoria definida pelo usuário nunca é sobrescrita |
| R8 | Comprometido em 30 dias = faturas abertas + parcelas futuras + recorrências com data na janela |
| R9 | Livre para gastar = saldo das contas correntes menos o comprometido em 30 dias |
| R10 | Cada envelope gera um alerta ao atingir 70%, 90% e 100% do limite, uma vez por faixa em cada mês |
| R11 | Um alerta de fatura é criado quando a fatura em formação supera o valor livre para gastar |
| R12 | Conexão, revogação, exportação, convite e exclusão de conta gravam um registro na trilha de auditoria |
| R13 | O administrador não lê saldos nem transações; as métricas dele são agregadas |

### Endpoints da API

Prefixo `/api/v1`. Todas as rotas exigem o token, menos cadastro, login e aceite de convite.

| Método | Rota | Descrição | Quem |
|---|---|---|---|
| POST | `/auth/cadastro` | Cria usuário e espaço | Público |
| POST | `/auth/login` | Devolve o token JWT | Público |
| GET | `/me` | Dados do usuário, do espaço e do plano | Titulares |
| DELETE | `/me` | Exclui a conta | Titulares |
| GET | `/instituicoes` | Catálogo de instituições ativas | Titulares |
| GET | `/conexoes` | Conexões e consentimentos do espaço | Titulares |
| POST | `/conexoes` | Conecta uma instituição (instituição, escopos, prazo) | Titulares |
| POST | `/conexoes/{id}/sincronizar` | Sincroniza sob demanda | Titulares |
| DELETE | `/conexoes/{id}` | Revoga o consentimento | Quem consentiu |
| GET | `/resumo` | Saldo consolidado, comprometido em 30 dias e livre para gastar | Titulares |
| GET | `/contas` | Contas do espaço com saldo | Titulares |
| GET | `/transacoes` | Extrato unificado com filtros `conta`, `categoria`, `de`, `ate`, `q`, `pagina` | Titulares |
| PATCH | `/transacoes/{id}` | Reclassifica a categoria | Titulares |
| GET | `/comprometido` | Faturas, parcelas e recorrências na janela `dias` | Titulares |
| GET | `/categorias` | Categorias disponíveis | Titulares |
| GET | `/envelopes` | Envelopes do mês com o consumo | Titulares |
| POST | `/envelopes` | Cria envelope | Titulares |
| PATCH | `/envelopes/{id}` | Altera o limite | Titulares |
| DELETE | `/envelopes/{id}` | Remove envelope | Titulares |
| GET | `/alertas` | Central de alertas | Titulares |
| PATCH | `/alertas/{id}` | Marca como lido | Titulares |
| GET | `/espaco` | Membros e convites do espaço | Titulares |
| POST | `/espaco/convites` | Convida o segundo titular | Titular |
| POST | `/convites/{token}/aceitar` | Aceita o convite | Público, com token do convite |
| DELETE | `/espaco/membros/{usuarioId}` | Remove o segundo titular | Titular |
| GET | `/privacidade/auditoria` | Trilha de auditoria do espaço | Titulares |
| GET | `/privacidade/exportacao` | Exporta os dados, `formato` igual a `csv` ou `json` | Titulares |
| GET, POST, PATCH | `/admin/instituicoes` | Mantém o catálogo | Administrador |
| GET, POST, PATCH | `/admin/categorias` | Mantém as categorias padrão | Administrador |
| GET, POST, DELETE | `/admin/regras-categorizacao` | Mantém as regras | Administrador |
| GET | `/admin/usuarios` | Lista usuários, sem dados financeiros | Administrador |
| PATCH | `/admin/usuarios/{id}` | Bloqueia ou altera o plano do espaço | Administrador |
| GET | `/admin/metricas` | Métricas agregadas | Administrador |

### Tecnologias sugeridas

| Papel | Descrição genérica | Sugestão |
|---|---|---|
| Frontend | SPA web responsiva | React com TypeScript e Vite |
| Estilo e componentes | Biblioteca utilitária de CSS | Tailwind CSS |
| Gráficos | Biblioteca de gráficos | Recharts |
| Backend | Framework web em camadas com API REST | NestJS (Node.js com TypeScript) |
| Acesso a dados | ORM com migrações | Prisma |
| Banco de dados | Banco relacional | PostgreSQL |
| Agendamento | Agendador no próprio processo | `@nestjs/schedule` |
| Autenticação | Token JWT único e hash de senha | `@nestjs/jwt` e Argon2id |
| Validação | Validação dos DTOs na entrada | `class-validator` |
| Contrato da API | Documentação gerada do código | OpenAPI com Swagger |
| Testes | Unitários nos serviços | Jest |
| Ambiente local | Contêineres para banco e aplicação | Docker Compose |
| Fonte de dados | Carga fictícia versionada no repositório | Arquivos JSON por instituição |

React, NestJS e PostgreSQL já eram a recomendação do documento de idealização do Norte. Ficaram fora do MVP o aplicativo Flutter, o Redis e a fila de mensagens que aparecem lá.

### Fluxos principais

Conectar uma instituição:

```mermaid
sequenceDiagram
    actor T as Titular
    participant W as SPA
    participant A as API
    participant F as Fonte de dados
    participant B as Banco de dados

    T->>W: Escolhe instituição, escopos e prazo
    W->>A: POST /conexoes
    A->>B: Conta conexões ativas do espaço
    alt Espaço Free com 2 conexões
        A-->>W: 403 limite do plano
        W-->>T: Oferece o Norte+
    else Dentro do limite
        A->>B: Grava conexão ATIVA e auditoria
        A->>F: Pede contas, transações e faturas
        F-->>A: Carga fictícia da instituição
        A->>A: Categoriza pelas regras
        A->>B: Grava contas, transações e faturas
        A-->>W: 201 conexão criada
        W-->>T: Painel consolidado atualizado
    end
```

Sincronização agendada e alertas:

```mermaid
sequenceDiagram
    participant J as Agendador
    participant S as Serviços
    participant F as Fonte de dados
    participant B as Banco de dados
    actor T as Titular

    J->>S: Dispara 4x ao dia
    S->>B: Lista conexões ATIVAS e marca as vencidas como EXPIRADA
    loop Cada conexão ativa
        S->>F: Pede novidades desde a última sincronização
        F-->>S: Transações e faturas novas
        S->>S: Categoriza e detecta recorrências
        S->>B: Grava e atualiza ultima_sinc_em
    end
    S->>S: Recalcula comprometido e consumo dos envelopes
    S->>B: Cria alertas de fatura e de envelope (70, 90, 100%)
    T->>S: GET /alertas ao abrir o app
    S-->>T: Alertas não lidos
```

Convite do segundo titular:

```mermaid
sequenceDiagram
    actor T as Titular
    actor P as Parceiro
    participant A as API
    participant B as Banco de dados

    T->>A: POST /espaco/convites (e-mail)
    A->>B: Confere plano Norte+ e vaga no espaço
    A->>B: Grava convite PENDENTE e auditoria
    A-->>T: Link do convite
    T->>P: Envia o link
    P->>A: POST /convites/{token}/aceitar com cadastro ou login
    A->>B: Valida token e prazo
    A->>B: Cria MEMBRO_ESPACO como SEGUNDO_TITULAR
    A-->>P: Token JWT já no espaço compartilhado
```

No MVP o link do convite aparece na tela para o titular copiar, porque não há envio de e-mail.

Revogação e saída dos dados, em texto:

1. Na central de privacidade o titular vê cada conexão com instituição, escopos, data do consentimento e validade.
2. Ao revogar, a API confere se foi ele quem consentiu, marca a conexão como REVOGADA, apaga contas, transações e faturas daquela conexão e grava a auditoria.
3. A exportação monta um arquivo CSV ou JSON com contas, transações, envelopes e consentimentos do espaço.
4. A exclusão de conta remove o usuário. Se ele era o único membro, o espaço e todos os dados saem juntos; se havia segundo titular, as conexões consentidas por quem saiu são revogadas pela regra R5.

### Fora do escopo desta arquitetura

| Item | Motivo |
|---|---|
| Integração real com Open Finance (provedor certificado, FAPI, mTLS) | O MVP da Aula 2 usa dados mockados |
| MFA, refresh token e biometria | O MVP usa JWT simples; a idealização prevê os três para produção |
| Alertas por e-mail e push | Os alertas ficam na central do app |
| Aplicativo mobile | O MVP é web responsivo |
| Metas e reserva, investimentos detalhados, iniciação de pagamento | Previstos para V2 e V3 na idealização |
| Cobrança da assinatura Norte+ | O plano é alterado pelo administrador |

### Ferramentas utilizadas

| Ferramenta | Uso |
|---|---|
| Claude Code (aplicativo desktop, modo agêntico) | Leitura dos materiais da Aula 1 e da Aula 2, leitura da base de contexto do Norte, perguntas de definição e redação deste documento |
| Mermaid | Diagrama de arquitetura, diagrama de entidades e diagramas de sequência, escritos pelo próprio agente |
| DBML (dbdiagram.io) | Modelo de dados em `resources/norte.dbml`, gerado pelo agente a partir do diagrama de entidades |

As definições saíram de três rodadas de perguntas de múltipla escolha feitas pelo agente:

| Pergunta do agente | Resposta |
|---|---|
| Qual projeto vai ser a base da arquitetura? | Norte (Startup One) |
| Quais clientes o sistema terá no MVP? | Web responsivo |
| Como tratar as tecnologias no documento? | Genérico mais stack concreta, com sugestões do agente |
| Qual estilo de backend? | Monólito em camadas |
| Quais funcionalidades entram? | Conexão e visão consolidada, comprometido e alertas, orçamento por envelopes, central de privacidade |
| Quais tipos de usuário e permissões? | Titular, segundo titular, administrador, planos Free e Norte+ |
| Como representar a integração com Open Finance? | Só mock, sem integração |
| Qual stack concreta? | React, NestJS e PostgreSQL |
| O que o segundo titular enxerga? | Tudo compartilhado |
| Por quais canais chegam os alertas? | Central no app |
| Como rodam sincronização e cálculo de alertas? | Job agendado no monólito |
| Qual nível de autenticação? | JWT simples |

---

# Navegação
[< Anterior](09_Pratica_Site_Noticias.md) | [Índice](../Aula%201.md)
