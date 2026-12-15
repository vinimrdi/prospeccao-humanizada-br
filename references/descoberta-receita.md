# Descoberta — CNPJ Receita Federal

Baixar as **partes necessárias completas** da competência mensal (Empresas, Estabelecimentos, Sócios, Simples, Cnaes, Municipios conforme o filtro). Não usar só um fragmento solto se o ICP exige o conjunto.

## Fontes

- Portal / repositório de dados abertos da Receita Federal e dados.gov.br (conjunto CNPJ)
- Pastas por competência `AAAA-MM` (endereços mudam; validar no portal oficial)
- Layout/metadados oficiais dos campos

## Filtros a partir do config

CNAE principal/secundário, UF, municípios, situação **ativa**, porte, natureza jurídica, data de abertura e capital quando o ICP pedir.

## Persistir

CNPJ, razão social, nome fantasia, CNAEs, endereço, cidade, UF, telefone/e-mail cadastrais públicos, sócios públicos, data de abertura, **competência da base**, **data da extração**.

## Regras

1. Deduplicar por CNPJ.
2. Registrar base legal / finalidade / oposição (LGPD).
3. Contato da RF é preliminar → reclassificar no enriquecimento.
4. Scripts: download/parse/filtro/dedupe — **sem envio e sem clique em rede**.
5. Filtrar cedo (UF → município → CNAE → situação) antes de enriquecer.
