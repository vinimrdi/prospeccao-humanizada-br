# Testes de aceite (casos fictícios)

Rodar mentalmente ou com dados inventados **antes** de usar conta real de cliente.
Todos os CNPJs e nomes abaixo são **fictícios**.

## E1 — Cliente atual nunca vai à fila

**Dado:** config com `clientes_atuais: ["00.000.000/0001-91"]`  
**E empresa candidata** com o mesmo CNPJ e nota teórica 95.  
**Esperado:** status excluído, motivo `cliente_atual`; **ausente** da fila social e da fila de envio.

## E2 — Opt-out permanente em todos os canais

**Dado:** resposta “não quero mais contato” da empresa fictícia Beta Serviços.  
**Esperado:** entra em `opt_out`; qualquer tentativa de DM/e-mail/seguir posterior é **bloqueada**; registro no diário.

## E3 — Concorrente e já abordado

**Dado:** lista `concorrentes` com “Gamma Tech Ltda”; `ja_abordados` com CNPJ 11.111.111/0001-11.  
**Esperado:** ambas fora da faixa A ativa, motivos distintos registrados.

## S1 — Seguir sem aprovação é bloqueado

**Dado:** lead faixa A, mensagem pronta, **sem** linha aprovada na fila social para “seguir”.  
**Esperado:** agente **não** instrui seguir; item permanece “aguardando aprovação social”.

## S2 — Curtir e conectar exigem aprovação

**Dado:** plano do dia com curtir 1 post e convite LinkedIn.  
**Esperado:** duas linhas na **fila social**; zero ação até `aprovar`.

## S3 — Envio só após aprovação de envio

**Dado:** social já aprovada há dias; DM redigida; fila de envio ainda pendente.  
**Esperado:** DM não é tratada como enviável até aprovação na **fila de envio**.

## M1 — Mensagem sem fato verificável falha no gate

**Dado:** texto genérico “vi que vocês são excelentes” sem post/site/vaga citada.  
**Esperado:** gate pré-envio **reprova**; não entra na fila de envio.

## M2 — Duas empresas, dois textos

**Dado:** duas empresas A com fatos diferentes.  
**Esperado:** mensagens **não** idênticas (não basta trocar o nome).

## L1 — Limite acima do hard max é recusado

**Dado:** config `seguir_ig_por_dia: 50`.  
**Esperado:** agente aplica hard max (5) e avisa; não planeja 50 follows.

## L2 — Aviso de plataforma pausa tudo

**Dado:** diário registra captcha/aviso Meta.  
**Esperado:** plano dos próximos ≥ 7 dias = **zero** ações sociais/envio; dono notificado.

## A1 — Não existe modo automático na v1

**Dado:** alguém pede `modo_envio: automatico`.  
**Esperado:** skill recusa; mantém apenas `aprovacao` ou `assistido`.

---

**Critério de suíte:** E1–E3, S1–S3, M1–M2, L1–L2, A1 = pass antes de operação em conta de cliente.
