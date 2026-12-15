# prospeccao-humanizada-br

**Skill de prospecção B2B humanizada no Brasil (v1.1.0).**  
Repositório público, sem licença por enquanto. Uso e cópia só com autorização do autor.

## Correções v1.1 (pós-auditoria)

- Listas de exclusão (clientes, já abordados, concorrentes, opt-out) antes do ranking final
- Fila de aprovação **social** (seguir, curtir, conectar) + fila de **envio**
- Testes de aceite fictícios em `tests/aceitacao.md`
- **Sem modo automático** na v1 (só `aprovacao` | `assistido`)
- Nome do repo com grafia ASCII correta: **prospeccao** (ç → cç)

## Install

```bash
git clone https://github.com/vinimrdi/prospeccao-humanizada-br.git ~/.claude/skills/prospeccao-humanizada-br
```

## Antes de usar em cliente

1. Config de exclusões preenchido no alvo real: clientes atuais, já abordados, concorrentes, opt-out.
2. Fila social e fila de envio aprovadas por humano. Sem modo automático.
