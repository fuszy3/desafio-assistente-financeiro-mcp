# Assistente Financeiro via MCP (Pluggy & Plaid)

Web app em formato de chat financeiro que responde em português sobre contas, saldos, cartões de crédito e transações usando dados fictícios de sandbox e o fluxo do **Model Context Protocol (MCP)**.

> **Aviso de dados fictícios:** todos os valores, contas, cartões e transações exibidos neste projeto são **simulados / fictícios de laboratório (Sandbox)** e não representam dados financeiros reais nem o Open Finance brasileiro em produção.

---

## Onde o Cliente Está e o Que o Assistente Responde

O chat foi pensado para atender o cliente no momento da decisão financeira (seja no app do banco ou em um contexto de compra/serviço), respondendo em português de forma clara sobre:

- **Saldos bancários:** consulta de contas correntes e de reserva/poupança (dinheiro disponível).
- **Dívida de cartão de crédito:** separação explícita entre saldo em conta e saldo devedor/fatura do cartão, além de limite disponível.
- **Transações e padrões de gasto:** leitura de movimentações seguindo a regra da **Plaid** (valores positivos representam saída/gasto) e agrupamento em padrões de consumo.
- **Conversão de moeda (USD / BRL):** visualização em dólar ou real com a taxa de conversão declarada na interface.
- **Rastreio do fluxo MCP (`MCP Trace`):** exibição visual de cada etapa da consulta — intenção do usuário, ferramenta selecionada, payload de requisição/resposta e síntese final.

---

## Origem dos Dados e Servidores MCP

- **Pluggy MCP (`https://mcp.pluggy.ai/mcp`):** usado para consultar a documentação e explicar conceitos como o **Item** no ecossistema de Open Finance.
- **Plaid Sandbox (`mcp-server-plaid` via `uvx`):** fonte de dados fictícios de teste (`Client ID` e `Secret` de Sandbox configurados como variáveis de ambiente, nunca expostos no código ou em prints).

### Configuração resumida dos servidores

- **Pluggy (Streamable HTTP):** URL `https://mcp.pluggy.ai/mcp` (sem necessidade de chave para consulta de documentação).
- **Plaid (STDIO via `uvx`):** execução do pacote `mcp-server-plaid` passando `PLAID_CLIENT_ID`, `PLAID_SECRET` e `PLAID_ENV=sandbox` no ambiente local.

---

## Prompt / Especificação e Ajustes Feitos

- **Base do prompt:** especificação do assistente financeiro via MCP estruturada para rodar como chat em português, com separação clara entre saldo de conta e dívida de cartão, regra de sinal positivo como saída na Plaid e aviso de dados fictícios.
- **Ajustes durante a construção:**
  - Padronização das respostas em português com distinção visual entre saldo disponível e dívida de cartão.
  - Inclusão do painel de rastreio (`MCP Trace`) para tornar visível o caminho da pergunta até a ferramenta e o retorno.
  - Adição da alternância entre **USD** e **BRL** com taxa declarada de forma transparente.

---

## Melhoria Escolhida e Acesso ao Projeto

- **Melhoria escolhida:** conversão de valores entre **USD** e **BRL** com taxa declarada e painel interativo de rastreio do fluxo MCP (`MCP Trace`) lado a lado com o chat.
- **Execução:** abertura direta do arquivo `assistente_financeiro_via_mcp.html` no navegador a partir do repositório.
- **Repositório:** `https://github.com/fuszy3/desafio-assistente-financeiro-mcp`

---

## Evidências

- O fluxo de consulta, regras de saldo/cartão, conversão USD/BRL e rastreio MCP pode ser testado diretamente abrindo `assistente_financeiro_via_mcp.html` no navegador com os dados simulados de sandbox.

---

## Estrutura do Repositório

- `assistente_financeiro_via_mcp.html` — aplicação web completa em arquivo único (chat, regras de sandbox, conversão USD/BRL e painel MCP Trace).
- `README.md` — documentação do projeto, arquitetura, configuração MCP e evidências.
