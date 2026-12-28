# Pauta Pronta: inteligência editorial e notícias do Brasil no Claude

[Pauta Pronta](https://pautapronta.com/) é um conector do Claude: uma redação trabalhando dentro dele. Ela lê e analisa as notícias de mais de 100 veículos do Brasil, cruza as matérias entre si e com documentos públicos, recupera o histórico de pessoas, empresas e casos, compara como cada veículo contou e mostra o que não bate, com a fonte de cada informação.

Com ela você faz pauta, reportagem, roteiro, relatório, dossiê, newsletter e clipping. Ela mostra quem publicou, quando e com que palavras. Não diz o que é verdade.

*[English below](#english)*

## Ligar no Claude

1. Abra a Pauta Pronta na loja oficial do Claude: [claude.ai/directory/pauta-pronta](https://claude.ai/directory/pauta-pronta)
2. Toque em **Conectar**.
3. Faça a primeira pergunta. O Claude pede a sua conta da Pauta, e você entra ou cria na hora, com o Google ou com o e-mail.

São 5 perguntas grátis, sem cartão. Funciona na conta grátis do Claude, no site, no computador e no celular. Não é preciso adicionar conector à mão nem colar endereço.

## O que ela faz

- **Entende um caso do começo:** os dois lados, quem é quem, a linha do tempo, o que mudou e o que ninguém respondeu.
- **Cruza:** quem aparece em dois casos, o que liga dois nomes, o que saiu na imprensa e o que está no Diário Oficial.
- **Compara:** como cada veículo contou, quem deu primeiro, quem copiou e onde as versões não batem.
- **Recupera o histórico** de uma pessoa, uma empresa ou um caso, mês a mês, com as falas literais.
- **Descobre:** o que está subindo agora, o que quase ninguém deu e que história grande sumiu sem desfecho.
- **Desenha na conversa** o mapa do caso, as bolhas do dia e o quadro de quem é quem.

## O que dá para pedir

- "Quem aparece no caso Master e também na fraude do INSS? Me mostra num mapa."
- "Me explica [caso] desde o começo: o que foi provado, o que é alegação e o que cada lado respondeu."
- "O que falta responder sobre [cliente], e por onde eu começo?"
- "Vamos fechar parceria com [empresa]. Ela já apareceu em algum problema? Ela pode contratar com o governo?"
- "O que só um ou dois veículos deram hoje?"

## Conta e preço

| Grátis | Assinatura |
|---|---|
| 5 perguntas, sem cartão. Cada uma vale a resposta inteira | R$ 97,90 por 3 meses ou R$ 49,90 por mês. Até 60 perguntas por dia. Desistiu em 7 dias, o dinheiro volta |

Só leitura: a Pauta não altera nada na sua conta. O plano do Claude é à parte.

## Para quem programa

- Servidor MCP remoto (Streamable HTTP), com a conta da Pauta: `https://pautapronta.com/mcp`
- No Claude Code: `claude mcp add --transport http pauta-pronta https://pautapronta.com/mcp`
- Manchetes em texto, sem chave: `https://pautapronta.com/ia.md?q=Nubank`. Descrição em [openapi.json](https://pautapronta.com/openapi.json)
- Na lista oficial de conectores, o nome é `com.pautapronta/noticias-do-brasil`

## O que fica de fora

TV, rádio, impresso, rede social, futebol e o que saiu antes de 13/03/2026. A Pauta não avisa sozinha: responde quando você pergunta.

## Mais

- [Claude para jornalistas](https://pautapronta.com/guias/claude-para-jornalistas)
- [IA para assessoria de imprensa: como escolher](https://pautapronta.com/guias/ia-para-assessoria-de-imprensa)
- [Notícias do Brasil no Claude: três jeitos de ligar](https://pautapronta.com/guias/noticias-do-brasil-no-claude)
- [Manual](https://pautapronta.com/docs) · [Termos](https://pautapronta.com/lista/termos-de-uso) · [Privacidade](https://pautapronta.com/lista/politica-de-privacidade) · contato@pautapronta.com

## English

**Editorial intelligence on Brazil: a newsroom working inside your Claude.** Pauta Pronta reads and analyzes what more than 100 Brazilian news outlets publish, cross-checks the stories against each other and against public records, recovers the history of people, companies and cases, compares how each outlet told the story and shows what does not add up, with the source of every piece of information.

- Claude: open the [connector directory](https://claude.ai/directory/pauta-pronta), choose **Connect** and ask. The first question asks you to sign in with a Pauta Pronta account: 5 free questions, no card.
- Any MCP client (Streamable HTTP, with sign-in): `https://pautapronta.com/mcp`
- Brazil news headlines over plain HTTP, no key: `https://pautapronta.com/ia.md?q=Nubank`
- Official MCP Registry name: `com.pautapronta/noticias-do-brasil`

Whole cases with both sides, what links two names, who appears in two cases, who published first, literal quotes, Official Gazette and bills, dossiers, media monitoring and press clipping with tone. Read-only. Content is in Portuguese. It does not cover TV, radio, print, social media or soccer, and it does not say what is true: it shows who published what, and when. Full guide: [Brazil news API and MCP server](https://pautapronta.com/guias/brazil-news-api-mcp-server).

---

Feito pela REP Inteligência Artificial LTDA. A Pauta não faz parte da Anthropic, da OpenAI nem do Google.
