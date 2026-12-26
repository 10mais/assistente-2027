# Dia 5: a cobrança

[Voltar ao início](README.md) | [Próximo: Dia 6](dia-6-conferencia-final.md)

**Cole no Claude Code, na pasta `meu-assistente`:**

```text
Leia github.com/10mais/assistente-2027 e me guie no Dia 5, um passo por vez. Não sei programar.
```

O Claude guia você pelos passos abaixo. Esta página serve para consultar ou para fazer sozinho.

**Por que hoje:** anotar a meta é fácil. O que costuma faltar é alguém perguntando no dia seguinte.

## 1. Crie as duas mensagens automáticas

Troque os horários pelos seus. **Texto para o Muse:**

```text
Crie duas tarefas recorrentes, no horário de Brasília.

1. TODO DIA, ÀS 7H: RESUMO DA MANHÃ
Leia o conector "Meu painel" e a minha agenda. Envie os compromissos e as tarefas de hoje em ordem de horário, os hábitos de hoje e quanto falta para a minha meta do mês. Termine perguntando: "Qual é a prioridade de hoje?"

2. TODO DIA, ÀS 20H: COBRANÇA DA NOITE
Leia o conector "Meu painel". Fale só do que ficou em aberto hoje. Pergunte se eu fiz e esqueci de marcar, ou se quero passar para amanhã. Para um hábito em aberto, pergunte qual é a menor versão dele que ainda cabe hoje. Se tudo foi feito, comemore em uma frase e não cobre nada.

Nas duas, use apenas números lidos do painel. Se não conseguir ler, me avise e não invente. Confirme os dois horários.
```

## 2. Libere a leitura e teste

1. No Muse, abra **Configurações**, depois **Permissões**.
2. Em **Gerenciar permissões**, abra **Artefatos e tarefas programadas** e revise as duas tarefas.
3. Peça: "Daqui a 5 minutos, leia o meu painel e me mande um resumo".
4. Feche o aplicativo e espere.
5. Se o resumo não chegar sozinho, abra o Muse e veja se ele está esperando uma aprovação.

## 3. Use por um dia inteiro

Fale do jeito que você fala de verdade e confira cada mensagem no painel.

- [ ] "gastei 45 e 90 no mercado ontem"
- [ ] "recebi 300 e paguei 120 de internet"
- [ ] "não fui treinar, amanhã eu vou"
- [ ] "desfaz o último"
- [ ] "marca dentista dia 8 às 15h" e depois responda "não"
- [ ] Um áudio com barulho de fundo

Achou um erro no painel ou na gravação? Conte ao Claude. **Pedido para o Claude:**

```text
Usei o assistente por um dia inteiro. Corrija somente os problemas abaixo.

PROBLEMA 1
- O que eu disse ao Muse: [cole a mensagem]
- O que apareceu no painel: [descreva]
- O que deveria aparecer: [descreva]

Antes de mudar, olhe os registros, me diga a causa e como você confirmou. Se o problema for do Muse, e não do painel, escreva a regra que eu devo enviar a ele. Depois corrija sem alterar o restante, teste e publique.
```

**Técnica do dia:** use de verdade, por um dia inteiro, antes de confiar.

## Roteiro para o Claude

Siga as regras do [README](README.md) e esta ordem:

1. Confira no `PLANO.md` se o Muse já grava no painel. Se não, proponha voltar ao Dia 3. Sem a agenda do Dia 4, tire a agenda do texto da manhã.
2. Pergunte a que horas a pessoa quer o resumo e a cobrança. Mostre o "Texto para o Muse" da parte 1 com esses horários.
3. Guie a parte 2, um item por mensagem.
4. Mostre a lista da parte 3 e explique que ela usa ao longo do dia. Encerre por enquanto e diga para voltar a esta conversa com os erros que encontrar.
5. Quando ela voltar com erros, siga o último "Pedido para o Claude", um problema por vez.
