# MCP CNPJ Brasil

Consulta de empresas brasileiras a partir da base aberta da Receita Federal (CNPJ), com dívida ativa da PGFN.

Fluxo sugerido:
1. Com o CNPJ em mãos, use `consultar_cnpj`.
2. Para descobrir empresas, use `buscar_empresa_por_nome`, `buscar_socio`, `buscar_por_telefone`, `buscar_por_email` ou `busca_avancada`.
3. Para filtrar por cidade ou atividade, descubra os códigos com `buscar_cidade` e `buscar_cnae` antes de chamar `busca_avancada`.
4. Para risco, use `empresas_inaptas` e `divida_ativa`.

Dados públicos. O CPF de sócios vem mascarado pela própria Receita. A base não tem faturamento (apenas capital social e porte) nem processos judiciais.
