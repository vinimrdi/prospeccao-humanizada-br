---
name: prospeccao-humanizada-br
description: >
  Prospecção B2B humanizada no Brasil: dados públicos CNPJ (Receita Federal) +
  site/Google → ranking A/B/C → aquecimento social cauteloso → mensagens únicas →
  reunião. Qualidade sobre volume. Aprovação humana obrigatória para seguir,
  curtir, conectar e enviar. Listas de exclusão (clientes, já abordados,
  concorrentes, opt-out). LGPD, Meta, LinkedIn. Triggers: prospecção B2B Brasil,
  prospecção humanizada, CNPJ dados abertos, cold outreach BR, aquecimento
  Instagram, convite LinkedIn, fila de aprovação, exclusão de leads. Nunca
  inventar contato, nunca enviar ou agir em rede sem aprovação, nunca contornar
  limite de plataforma.
metadata:
  author: vinimrdi
  version: "1.1.0"
  language: pt-BR
  market: BR
  tags: [prospeccao, b2b, brasil, cnpj, lgpd, linkedin, instagram, email, humanizada, agent-skills]
---

# Prospecção Humanizada BR

Sistema de prospecção B2B para o **mercado brasileiro**, genérico para qualquer
nícho. O agente opera **no perfil e sob a conta do dono**, com comportamento
humano exageradamente cuidadoso.

**Objetivo:** dados públicos → empresas ranqueadas → abordagem cautelosa →
reuniões, **sem** spam, **sem** restrição de conta e **sem** queimar marca.

**Princípio:** qualidade sobre volume. Na dúvida entre acelerar e proteger a
conta → **proteger a conta**.

## Quando ativar / não ativar

**Ativar:** ICP Brasil, CNPJ, ranking, aquecimento IG/LinkedIn, mensagens,
classificar respostas, funil até reunião, listas de exclusão.

**Não ativar:** disparo em massa, lista comprada, scraping ilegal, contornar
captcha/limite, inventar contato, modo “envia sozinho”.

## Travas absolutas

1. Sem `config` do alvo completo → skill **não roda**.
2. **Aprovação humana obrigatória** para: **seguir, curtir, convidar/conectar,
   DM, e-mail e qualquer envio**. O agente só prepara a fila; o dono aprova com
   um toque (ou rejeita/edita).
3. **Não existe modo automático de envio na v1.** Só `aprovacao` ou `assistido`
   (no assistido o dono executa os cliques; o agente redige e registra).
4. Nunca inventar contato, cargo, post ou sinal.
5. Aviso/captcha/restrição → parar ≥ 7 dias e avisar o dono.
6. Opt-out → exclusão **imediata e permanente** em todos os canais.
7. **Antes do ranking final e da fila**, cruzar listas de exclusão: clientes
   atuais, já abordados, concorrentes, opt-out, e quaisquer IDs do config — com
   **motivo registrado**. Empresa excluída **nunca** entra na fila A ativa.
8. Teto diário configurável ≤ hard max (`references/limites-seguros.md`).
9. Um canal por empresa por vez; intervalo de dias entre canais.
10. Scripts só baixam/filtram/deduplicam — **nunca** enviam nem clicam em rede.

## Fluxo (12 etapas)

1. **Alvo** — config completo (`assets/modelo-config-alvo.md`), incluindo listas
   de exclusão.
2. **Receita Federal** — base CNPJ completa nas partes necessárias; filtro; dedupe.
3. **Enriquecimento** — Google + site oficial; contato confirmado/provável/não encontrado.
4. **Exclusão + ranking** — aplicar exclusões **antes** da faixa final; nota 0–100;
   A/B/C; frase-motivo. Só A elegível a abordagem (e ainda assim só após aprovação).
5. **Perfil que prospecta** — completo, sem restrição.
6. **Aquecimento** — ações sociais só após item na **fila de aprovação social**.
7. **Mensagens únicas** — gate pré-envio; fato verificável.
8. **Canais em ordem** — social → e-mail confirmado → tel/WhatsApp comercial público.
9. **Aprovação humana** — filas: (a) ações sociais (b) envios. Ver modelos em assets.
10. **Respostas → reunião** — classificar; opt-out absoluto; max 2 follow-ups.
11. **Métricas** — diário + semanal.
12. **Guardas** — LGPD, Meta, LinkedIn, e-mail, marca.

## Filas de aprovação (duas)

| Fila | O que o dono aprova |
|------|---------------------|
| **Social** | Visitar+curtir, seguir, convite LinkedIn |
| **Envio** | DM, e-mail, WhatsApp/telefone |

Nenhuma ação de rede ou envio sai sem linha aprovada no diário/fila do dia.

## Progressive disclosure

- `references/descoberta-receita.md`
- `references/enriquecimento.md`
- `references/exclusoes.md`
- `references/ranking.md`
- `references/aquecimento-social.md`
- `references/limites-seguros.md`
- `references/mensagens.md`
- `references/email.md`
- `references/respostas.md`
- `references/metricas.md`
- `references/guardas-legais.md`
- `tests/aceitacao.md`
- `assets/modelo-config-alvo.md`
- `assets/modelo-diario.md`
- `assets/modelo-fila-aprovacao-social.md`
- `assets/modelo-fila-aprovacao-envio.md`
- `assets/modelo-relatorio.md`

## Critério de pronto

Dono configura alvo → exclusões aplicadas → lista A → aprova **social e envio**
uma a uma → aquecimento humano → respostas classificadas → funil até reunião →
zero aviso de plataforma → zero mensagem idêntica → testes de aceite em
`tests/aceitacao.md` passando em casos fictícios.
