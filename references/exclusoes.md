# Listas de exclusão (obrigatório antes do ranking final)

Nenhuma empresa entra em **faixa A ativa** nem em **fila de aprovação** sem passar por este cruzamento.

## Listas mínimas (no config do alvo)

| Lista | Conteúdo | Efeito |
|-------|----------|--------|
| **clientes_atuais** | CNPJ (e nomes) de quem já é cliente | Excluir; motivo `cliente_atual` |
| **ja_abordados** | CNPJ/perfil já contactados nesta ou em campanhas anteriores | Excluir ou quarentena até data; motivo `ja_abordado` |
| **concorrentes** | CNPJ/nomes de concorrentes e parceiros proibidos | Excluir; motivo `concorrente` |
| **opt_out** | Quem pediu para não ser contactado | Excluir **permanente** todos os canais; motivo `opt_out` |
| **outros** | Bloqueios manuais do dono | Excluir; motivo livre registrado |

## Momento no fluxo

1. Após dedupe CNPJ e antes da **nota final / faixa A**.
2. De novo na montagem da **fila do dia** (pode ter entrado opt-out depois).

## Registro

Para cada exclusão gravar: CNPJ, lista de origem, **motivo**, data, quem/config originou.

## Regra de ouro

> Empresa excluída **nunca** aparece como pendente de seguir, curtir, conectar ou enviar.

Testes: `tests/aceitacao.md` casos E1–E3.
