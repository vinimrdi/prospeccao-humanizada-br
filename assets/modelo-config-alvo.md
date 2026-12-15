# Config do alvo

```yaml
versao: 1
oferta:
  o_que_vende: ""
  para_quem: ""
  oferta_inicial: ""
  prova_citavel: ""
  tom_de_voz: "profissional-humano"
icp:
  nichos: []
  cnaes_principais: []
  cnaes_secundarios: []
  ufs: []
  municipios: []
  portes: []
  sinais_de_compra: []
  sinais_de_exclusao: []
exclusoes:
  clientes_atuais: []    # CNPJ
  ja_abordados: []       # CNPJ ou handle
  concorrentes: []       # CNPJ ou nome
  opt_out: []            # permanente
  outros: []             # { id, motivo }
canais_permitidos: [instagram, linkedin, email]
perfil_prospectador:
  rede_principal: instagram
  conta_aquecida: false
limites:
  seguir_ig_por_dia: 1
  dm_ig_por_dia: 1
  convites_linkedin_por_semana: 5
  emails_por_dia: 5
modo_envio: aprovacao   # só aprovacao | assistido (v1 sem automatico)
lgpd:
  finalidade: "prospeccao_b2b"
  base_legal: "a_validar_com_juridico"
  canal_oposicao: ""
  retencao_dias: 365
ranking:
  faixa_a_min: 70
  faixa_b_min: 45
```
