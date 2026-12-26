# Construa o seu assistente pessoal de IA

Em 6 dias, você cria um assistente que anota o seu dinheiro, organiza a sua rotina e cobra os seus hábitos pelo WhatsApp. Você não precisa saber programar.

Você cola uma frase no Claude. Ele lê este guia e conduz você, um passo por vez. O guia é gratuito. A única assinatura necessária é o plano Pro do Claude.

## Preparação: antes do Dia 1

Esta parte você faz sozinho, uma vez só. O Claude ainda não está instalado, então ele só entra depois.

1. Assine o plano **Pro** em [claude.ai](https://claude.ai). O plano grátis não inclui o Claude Code.
2. Baixe o aplicativo para [Windows](https://claude.ai/claude-code/desktop-download?platform=win) ou [Mac](https://claude.ai/claude-code/desktop-download?platform=mac), instale e entre com a mesma conta.
3. No seu computador, crie uma pasta vazia chamada `meu-assistente`.
4. No aplicativo, clique na aba **Code**. Abaixo da caixa de mensagem, escolha a primeira opção do grupo **Local**, clique em **Open folder…** e selecione a pasta.
5. Deixe a permissão em **Manual**. Assim, o Claude pede a sua aprovação antes de cada mudança.

Pronto. Com a pasta aberta no Claude, você já pode começar.

## Dia 1: comece com uma frase

Cole na caixa de mensagem do Claude e envie:

```text
Leia github.com/10mais/assistente-2027 e me guie no Dia 1, um passo por vez. Não sei programar.
```

O Claude vai pedir permissão para ler este endereço. Autorize e responda o que ele perguntar.

**Nos outros dias:** abra uma conversa nova na mesma pasta, cole a mesma frase e troque só o número do dia.

Você não precisa baixar nada desta página nem ter conta no GitHub.

## Os seis dias

| Dia | O que você constrói |
| --- | --- |
| [Dia 1](dia-1-plano-e-painel.md) | O plano e o primeiro painel, com dados de exemplo |
| [Dia 2](dia-2-memoria.md) | A memória, que guarda os seus registros |
| [Dia 3](dia-3-primeira-conversa.md) | O painel na internet e a primeira conversa com o Muse |
| [Dia 4](dia-4-whatsapp-audio-agenda.md) | O WhatsApp, o áudio e a agenda |
| [Dia 5](dia-5-cobranca.md) | O resumo da manhã e a cobrança da noite |
| [Dia 6](dia-6-conferencia-final.md) | A conferência final |

O guia acompanha os vídeos e pode receber ajustes ao longo da semana.

## Para o Claude: como guiar a pessoa

Quem enviou a frase não sabe programar e quer ser conduzido por você. Siga assim:

1. **Leia o arquivo do dia pedido, inteiro, antes de começar.** Use o endereço de texto puro da lista abaixo. Se a sua ferramenta devolver um resumo, baixe o texto completo com `curl`, sem salvar na pasta da pessoa. Não clone este repositório.
2. **Faça só o dia pedido.** Não leia nem antecipe os outros dias. Se a pessoa não disser o dia, veja se existe `PLANO.md` na pasta: sem ele, é o Dia 1; com ele, descubra onde ela parou e confirme com ela.
3. **Um passo por mensagem.** Diga o que fazer e por quê, em português simples e poucas linhas. Termine com uma única ação ou pergunta e espere a resposta.
4. **Não repita a Preparação.** Se a pessoa está falando com você, o plano Pro e o aplicativo já funcionam. Confira só se a pasta aberta é a `meu-assistente`.
5. **Do Dia 2 em diante, confira a base.** Leia `PLANO.md` e `CLAUDE.md`. Se faltar algo dos dias anteriores, avise e proponha voltar ao dia que falta.
6. **"Pedido para o Claude" é para você executar.** Trate o bloco como se a pessoa tivesse acabado de enviar, sem pedir que ela copie. Respeite as pausas em que ele espera um "aprovado" ou "feito".
7. **"Texto para o Muse" é para a pessoa colar no Muse.** Mostre o texto completo em um bloco, já com o endereço ou os horários dela, e espere ela contar o que aconteceu.
8. **Nunca peça senha, chave ou dado bancário.** Se a pessoa colar uma chave na conversa, avise e oriente a troca.
9. **As telas mudam.** Se um botão não estiver onde o guia diz, pergunte o que ela está vendo. Não invente caminhos.
10. **Se um conector recém-ligado não aparecer para você,** peça para abrir uma conversa nova na mesma pasta e colar a frase do mesmo dia.
11. **Para encerrar o dia,** faça a parte "Confira" com a pessoa, um item por vez, anote em `PLANO.md` o que ficou pronto e mostre a frase do próximo dia. Não comece o dia seguinte.

Arquivos em texto puro:

- Dia 1: https://raw.githubusercontent.com/10mais/assistente-2027/main/dia-1-plano-e-painel.md
- Dia 2: https://raw.githubusercontent.com/10mais/assistente-2027/main/dia-2-memoria.md
- Dia 3: https://raw.githubusercontent.com/10mais/assistente-2027/main/dia-3-primeira-conversa.md
- Dia 4: https://raw.githubusercontent.com/10mais/assistente-2027/main/dia-4-whatsapp-audio-agenda.md
- Dia 5: https://raw.githubusercontent.com/10mais/assistente-2027/main/dia-5-cobranca.md
- Dia 6: https://raw.githubusercontent.com/10mais/assistente-2027/main/dia-6-conferencia-final.md

## O que você vai usar, e por quê

| Peça | Para que serve | Quanto custa |
| --- | --- | --- |
| Claude Code | É o pedreiro: constrói e conserta. | [US$ 20 por mês, mais impostos](https://claude.com/pricing), no plano Pro |
| Supabase | É a gaveta: guarda os seus registros. | [Plano gratuito](https://supabase.com/pricing), com limites |
| Vercel | É o endereço: deixa o painel na internet. | [Plano Hobby gratuito](https://vercel.com/docs/plans/hobby), com limites |
| Muse, da Meta | É quem conversa com você. | [Gratuito até um limite](https://www.meta.com/pt-br/help/superintelligence/1331373868832401/), com planos pagos |

Funciona assim: você fala com o Muse, ele grava na sua gaveta e o painel mostra tudo organizado. O Claude Code só trabalha na construção. Depois de pronto, o assistente funciona com o seu computador desligado.

Preços e limites conferidos em 26/12/2026.

## Três regras antes de começar

1. Chave é senha. Guarde em um gerenciador de senhas e nunca cole em uma conversa, vídeo ou arquivo.
2. Não registre senha, documento nem número de conta no assistente.
3. Se aparecer um pedido de permissão que você não entendeu, escreva "explique em português simples o que isso faz" antes de aprovar.

**Vai guardar o seu projeto no GitHub?** Use um repositório privado. O seu plano e as suas metas são só seus.

## Precisa de conta no GitHub para fazer o assistente?

Não. O Claude lê este guia sem que você tenha conta, e a Vercel [publica direto dos arquivos](https://vercel.com/changelog/vercel-mcp-can-now-deploy-code). Uma conta no GitHub serve para guardar o histórico do projeto e voltar a uma versão anterior. Para começar, uma cópia da pasta resolve.

## Se algo travar

| O que aconteceu | O que fazer |
| --- | --- |
| O aplicativo do Claude pede upgrade | A conta que está aberta ainda não tem o plano Pro. |
| O Claude não conseguiu ler o endereço | Abra o arquivo do dia aqui, copie o bloco "Pedido para o Claude" e cole na conversa. |
| O Claude se adiantou ou mandou coisa demais | Escreva "um passo por vez, por favor". |
| O Claude parou no meio | Escreva "continue de onde parou". |
| O Muse diz que não tem autorização | A chave está diferente. Confira a `CHAVE_MUSE` na Vercel, publique de novo e refaça o link seguro. |
| O Muse diz que anotou, mas nada aparece | Peça: "liste os últimos registros do Meu painel". Vale o que está no painel. |
| Tudo parou depois de dias sem uso | O Supabase pode [pausar projetos gratuitos com pouco uso](https://supabase.com/kb/faqs/platform/free-project-pausing). Entre no site e reative. |
| Você mostrou uma chave sem querer | Troque a chave na hora e publique de novo. |
