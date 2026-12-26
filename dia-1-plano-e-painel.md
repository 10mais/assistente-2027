# Dia 1: o plano e o primeiro painel

[Voltar ao início](README.md) | [Próximo: Dia 2](dia-2-memoria.md)

**Antes:** faça a [Preparação](README.md#preparação-antes-do-dia-1). O Dia 1 começa com o Claude instalado e a pasta `meu-assistente` aberta.

**Cole no Claude Code, na pasta `meu-assistente`:**

```text
Leia github.com/10mais/assistente-2027 e me guie no Dia 1, um passo por vez. Não sei programar.
```

O Claude guia você pelos passos abaixo. Esta página serve para consultar ou para fazer sozinho.

## 1. Conte a sua vida e receba o painel

**Pedido para o Claude.** Com a frase do início, o Claude já faz isto. Para fazer sozinho, copie, cole e envie.

Responda uma pergunta por vez, com exemplos reais.

```text
Quero construir meu assistente pessoal de IA para organizar meu dinheiro, minha rotina e meus hábitos em 2027. Não sei programar, então explique tudo em português simples, com o porquê de cada escolha.

O resultado final: eu mando texto ou áudio pelo WhatsApp, ele registra, organiza, me lembra do que prometi e envia um resumo toda manhã.

As peças já estão escolhidas: o Muse, da Meta, conversa comigo; o Supabase guarda os dados; a Vercel publica o painel; e você constrói. Considere isso no plano, mas não configure nenhuma delas hoje.

Hoje, faça só isto:

1. Me entreviste, uma pergunta por vez, no máximo 7. Descubra minhas metas, os hábitos que abandono, minha rotina, como controlo meu dinheiro e como quero ser cobrado.
2. Crie o arquivo PLANO.md com minhas metas, o que o assistente fará, o que não fará e as fases de construção até 31 de dezembro. Prefira planos gratuitos e avise quando algo for pago.
3. Crie o arquivo CLAUDE.md com as regras do projeto, para você lembrar delas nas próximas conversas.
4. Crie o arquivo painel.html, bonito e fácil de usar no celular, com três áreas: dinheiro, rotina e hábitos. Use dados de exemplo e deixe isso claro na tela.

Não crie contas, não instale nada e não peça senhas, chaves ou dados bancários hoje. No fim, me diga como abrir o painel e qual é o próximo passo.
```

## 2. Confira

- [ ] A pasta tem três arquivos: `PLANO.md`, `CLAUDE.md` e `painel.html`.
- [ ] O painel abre quando você clica no arquivo e avisa que os dados são de exemplo.
- [ ] O plano fala das suas metas. Se algo não parece com você, peça para corrigir.

**Técnica do dia:** deixe a IA entrevistar você antes de pedir qualquer coisa a ela.

## Roteiro para o Claude

Siga as regras do [README](README.md) e esta ordem:

1. Confira se a pasta aberta é a `meu-assistente` e se está vazia. A Preparação já está feita se a pessoa chegou até você.
2. Diga em até 4 linhas o que vai ficar pronto hoje: um plano e um painel com dados de exemplo. Já faça a primeira pergunta da entrevista na mesma mensagem.
3. Execute o "Pedido para o Claude" da parte 1. A entrevista tem no máximo 7 perguntas, uma por mensagem. Não crie arquivos antes de terminar.
4. No `CLAUDE.md`, inclua também: a pessoa não programa, um passo por vez, nunca pedir chaves, e o endereço deste guia, `github.com/10mais/assistente-2027`.
5. Faça a parte 2 com a pessoa e encerre o dia. Supabase, Vercel e Muse ficam para os próximos dias.
