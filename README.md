# Pauta Pronta: notícias do Brasil no Claude

[Pauta Pronta](https://pautapronta.com/) é um conector (MCP) que liga o Claude ao que mais de 100 veículos do Brasil publicaram desde 13/03/2026, já lido e ligado entre si, mais o Diário Oficial da União, a Câmara e o Senado. Cada resposta traz veículo, data e link.

Serve para entender um caso do começo, montar clipping e dossiê, achar quem disse o quê e ver onde os veículos divergem. Ela mostra quem publicou, quando e com que palavras. Não diz o que é verdade.

*[English below](#english)*

## Ligar no Claude

O caminho mais simples é a [loja oficial do Claude](https://claude.ai/directory/pauta-pronta): abra, toque em **Conectar** e pergunte. Funciona na conta grátis, no site, no computador e no celular.

No Claude Code:

```bash
claude mcp add --transport http pauta-pronta https://pautapronta.com/mcp
```

Em qualquer programa que aceite MCP remoto (Streamable HTTP): `https://pautapronta.com/mcp`

## O que dá para pedir

- "O que mais saiu na imprensa do Brasil nas últimas 24 horas?"
- "Me explica [caso] desde o começo: o que foi provado, o que é alegação e o que cada lado respondeu."
- "Quantas vezes [empresa] saiu na imprensa em três meses, e o que puxou cada pico?"
- "Monte o clipping de [cliente] desta semana, com o tom e o link de cada matéria."
- "[Empresa] tem contrato no Diário Oficial?"

## Com conta e sem conta

| | Sem conta | Com a conta da Pauta |
|---|---|---|
| Manchetes por assunto e o que mais saiu | Sim | Sim |
| Guia e manual | Sim | Sim |
| Caso inteiro, dossiê, clipping com tom, falas, contagem, Diário Oficial, mapa do caso | | 5 perguntas grátis, sem cartão; depois, R$ 97,90 por 3 meses ou R$ 49,90 por mês |

Só leitura: o conector não altera nada na sua conta.

## Para quem programa

Consulta em texto, sem chave: `https://pautapronta.com/ia.md?q=Nubank`. Descrição em [openapi.json](https://pautapronta.com/openapi.json). Na lista oficial de conectores, o nome é `com.pautapronta/noticias-do-brasil`.

## O que fica de fora

TV, rádio, impresso, rede social, futebol e o que saiu antes de 13/03/2026. A Pauta não avisa sozinha: responde quando você pergunta.

## Mais

- [Notícias do Brasil no Claude: três jeitos de ligar](https://pautapronta.com/guias/noticias-do-brasil-no-claude)
- [Claude para jornalistas](https://pautapronta.com/guias/claude-para-jornalistas)
- [Clipping de notícias com IA, com modelo de relatório](https://pautapronta.com/guias/clipping-de-noticias-com-ia)
- [Manual](https://pautapronta.com/docs) · [Termos](https://pautapronta.com/lista/termos-de-uso) · [Privacidade](https://pautapronta.com/lista/politica-de-privacidade) · contato@pautapronta.com

## English

**Brazil news and media monitoring for Claude and other AI agents.** Pauta Pronta is a remote MCP server that connects an AI assistant to what 100+ Brazilian news outlets have published since March 13, 2026, already read and linked together, plus Brazil's Official Gazette, the Chamber of Deputies and the Senate. Every result carries outlet, date and link. Read-only.

- Claude: [connector directory](https://claude.ai/directory/pauta-pronta), then **Connect**
- Any MCP client (Streamable HTTP): `https://pautapronta.com/mcp`
- Plain HTTP, no key: `https://pautapronta.com/ia.md?q=Petrobras`
- Official MCP Registry name: `com.pautapronta/noticias-do-brasil`

Headlines and the guide work without an account. Full cases, dossiers, press clipping with tone, literal quotes and the Official Gazette ask for a Pauta account (5 free questions, no card). Content is in Portuguese. It does not cover TV, radio, print, social media or soccer, and it does not say what is true: it shows who published what, and when. Full guide: [Brazil news API and MCP server](https://pautapronta.com/guias/brazil-news-api-mcp-server).

---

Feito pela REP Inteligência Artificial LTDA. A Pauta não faz parte da Anthropic, da OpenAI nem do Google.
