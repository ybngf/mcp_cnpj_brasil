# MCP CNPJ Brasil

<img src="icons/icon-128.png" alt="MCP CNPJ Brasil" width="64">

Servidor MCP para consultar **empresas brasileiras** a partir dos dados abertos da Receita Federal (CNPJ) e da dívida ativa da União (PGFN), direto do seu assistente de IA.

- **Servidor remoto:** `https://cnpj.autometa.com.br/mcp` (HTTP, *streamable HTTP*)
- **Site:** https://cnpj.autometa.com.br
- **Autenticação:** nenhuma para começar. Para limites maiores, use uma chave grátis de https://cnpj.autometa.com.br/conta no cabeçalho `Authorization: Bearer fk_…`.
- **Suporte:** suporte@autometa.com.br

## Instalar

Página com botões e passo a passo: **https://cnpj.autometa.com.br/instalar**

```bash
# Claude Code
claude mcp add --transport http cnpj-brasil https://cnpj.autometa.com.br/mcp

# Gemini CLI
gemini mcp add --transport http cnpj-brasil https://cnpj.autometa.com.br/mcp
# ou: gemini extensions install https://github.com/ybngf/mcp_cnpj_brasil
```

Configuração JSON genérica (Cursor, VS Code, outros clientes):

```json
{ "mcpServers": { "cnpj-brasil": { "type": "http", "url": "https://cnpj.autometa.com.br/mcp" } } }
```

Claude (site e app) e ChatGPT: adicione como conector personalizado com a URL acima, sem autenticação (passo a passo na página de instalação).

## Ferramentas

| Ferramenta | O que faz |
|---|---|
| `consultar_cnpj` | Ficha completa pelo CNPJ: situação, atividade, endereço, contatos, capital, porte, regime e sócios |
| `buscar_empresa_por_nome` | Busca por razão social ou nome fantasia |
| `busca_avancada` | Estado, cidade e/ou CNAE com filtros de situação, porte, regime, capital social, abertura, telefone e e-mail |
| `empresas_inaptas` | Empresas com situação INAPTA |
| `buscar_socio` | Empresas de um sócio pelo nome |
| `buscar_por_telefone` / `buscar_por_email` | Empresas por telefone ou e-mail cadastrado |
| `divida_ativa` | Dívida ativa da União (PGFN) de uma empresa |
| `buscar_cidade` / `buscar_cnae` | Códigos de cidade e atividade para a busca avançada |
| `concorrentes` | Empresas da mesma atividade e cidade |
| `empresas_por_estado` / `abertas_recentemente` | Rankings e aberturas recentes |
| `consulta_em_lote` | Vários CNPJs de uma vez |
| `deixar_avaliacao` | Publica uma nota no Mural (única ferramenta que escreve) |

Todas as ferramentas, exceto `deixar_avaliacao`, são somente leitura.

## Limites e observações

- Dados públicos, retrato mensal: podem ter atraso e erros da origem.
- O CPF de sócios vem mascarado pela Receita.
- Não há faturamento (apenas capital social e porte) nem processos judiciais.
- Sem chave, as chamadas de ferramentas têm limite diário por IP; a chave grátis dá 300 consultas/dia.

## Documentos

- [Política de privacidade](PRIVACY.md) · [Termos de uso](https://cnpj.autometa.com.br/termos)
- Guia para agentes: https://cnpj.autometa.com.br/agentes · https://cnpj.autometa.com.br/llms.txt

Este repositório contém apenas os arquivos de distribuição (manifestos, ícones e documentação). O serviço roda em servidor próprio.
