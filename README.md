# Construa o seu assistente pessoal de IA

Em 6 dias, você cria um assistente que anota o seu dinheiro, organiza a sua rotina e cobra os seus hábitos pelo WhatsApp. Você não precisa saber programar.

Todos os prompts estão aqui, de graça. Copie, cole e adapte para a sua vida.

## Comece por aqui

| Dia | O que você constrói |
| --- | --- |
| [Dia 1](dia-1-plano-e-painel.md) | O plano e o primeiro painel, com dados de exemplo |
| [Dia 2](dia-2-memoria.md) | A memória, que guarda os seus registros |
| [Dia 3](dia-3-primeira-conversa.md) | O painel na internet e a primeira conversa com o Muse |
| [Dia 4](dia-4-whatsapp-audio-agenda.md) | O WhatsApp, o áudio e a agenda |
| [Dia 5](dia-5-cobranca.md) | O resumo da manhã e a cobrança da noite |
| [Dia 6](dia-6-conferencia-final.md) | A conferência final |

Para copiar um prompt, passe o mouse sobre o bloco de texto e clique no botão de copiar, no canto direito.

Os prompts acompanham os vídeos e podem receber ajustes ao longo da semana.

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

## Precisa do GitHub para fazer o assistente?

Não. A Vercel [publica direto dos arquivos](https://vercel.com/changelog/vercel-mcp-can-now-deploy-code). O GitHub serve para guardar o histórico do projeto e voltar a uma versão anterior. Para começar, uma cópia da pasta resolve.

## Se algo travar

| O que aconteceu | O que fazer |
| --- | --- |
| O aplicativo do Claude pede upgrade | A conta que está aberta ainda não tem o plano Pro. |
| O Claude parou no meio | Escreva "continue de onde parou". |
| O Muse diz que não tem autorização | A chave está diferente. Confira a `CHAVE_MUSE` na Vercel, publique de novo e refaça o link seguro. |
| O Muse diz que anotou, mas nada aparece | Peça: "liste os últimos registros do Meu painel". Vale o que está no painel. |
| Tudo parou depois de dias sem uso | O Supabase pode [pausar projetos gratuitos com pouco uso](https://supabase.com/kb/faqs/platform/free-project-pausing). Entre no site e reative. |
| Você mostrou uma chave sem querer | Troque a chave na hora e publique de novo. |
