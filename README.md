# prospeccao-humanizada-br

**Skill de prospecção B2B humanizada no Brasil (v1.1.0).**  
Repositório **privado** até validação e decisão de licença.

## Correções v1.1 (pós-auditoria)

- Listas de exclusão (clientes, já abordados, concorrentes, opt-out) antes do ranking final
- Fila de aprovação **social** (seguir, curtir, conectar) + fila de **envio**
- Testes de aceite fictícios em `tests/aceitacao.md`
- **Sem modo automático** na v1 (só `aprovacao` | `assistido`)
- Nome do repo com grafia ASCII correta: **prospeccao** (ç → cç)

## Install (clone privado)

```bash
git clone git@github.com:vinimrdi/prospeccao-humanizada-br.git ~/.claude/skills/prospeccao-humanizada-br
```

## Não usar em cliente até

1. Auditoria da suíte `tests/aceitacao.md`
2. Decisão de licença se for abrir
3. Config de exclusões preenchido no alvo real
