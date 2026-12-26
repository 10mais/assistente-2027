# Dia 6: a conferência final

[Voltar ao início](README.md)

**Cole no Claude Code, na pasta `meu-assistente`:**

```text
Leia github.com/10mais/assistente-2027 e me guie no Dia 6, um passo por vez. Não sei programar.
```

O Claude guia você pelos passos abaixo. Esta página serve para consultar ou para fazer sozinho.

**Por que hoje:** uma parte que funciona sozinha pode falhar quando se junta às outras.

## 1. Peça a revisão ao Claude Code

**Pedido para o Claude.** Com a frase do início, o Claude já faz isto. Para fazer sozinho, copie, cole e envie.

```text
Leia PLANO.md e CLAUDE.md. Meu assistente está completo e eu quero começar 2027 usando todos os dias. Faça uma revisão geral, somente nos projetos "meu-assistente". Primeiro me mostre o resultado e só corrija depois que eu aprovar.

VERIFIQUE
1. Segurança: só a minha conta lê os dados, o cadastro está fechado, a porta do Muse recusa quem não tem a chave e nenhum segredo aparece nos arquivos, no navegador ou nos registros. Use também a verificação de segurança do Supabase.
2. Datas: um gasto de 31/12/2026 às 23h50 fica em dezembro. Um gasto de 01/01/2027 à 0h10 fica em janeiro.
3. Contas: o painel e a ferramenta consultar_resumo mostram os mesmos números.
4. Falhas: se o banco de dados não responder, a porta avisa e nada é gravado pela metade.
5. Limites: quanto dos planos gratuitos eu estou usando e o que acontece se o Supabase pausar por falta de uso.

ME ENTREGUE
Uma tabela com o item, a situação (certo, com problema ou não consegui verificar) e como você verificou. Depois, a lista do que eu preciso testar com as minhas mãos.

DEPOIS DA MINHA APROVAÇÃO
- Corrija os problemas, apague os dados de teste e publique.
- Crie no painel o botão "Baixar meus dados", que salva dinheiro, tarefas e hábitos em planilha.
- Crie o arquivo MANUAL.md, com uma página: como usar, como trocar cada chave, como desconectar o Muse e o que fazer se algo parar.
```

## 2. Confira do começo ao fim

- [ ] Com o computador desligado, conte um gasto ao Muse e veja no painel pelo celular.
- [ ] O resumo da manhã chegou, com os números certos.
- [ ] Você baixou os seus dados e guardou uma cópia da pasta `meu-assistente`.

## Extra: os primeiros 30 dias

**Pedido para o Claude.** Com a frase do início, o Claude já faz isto. Para fazer sozinho, copie, cole e envie.

```text
Leia PLANO.md. Meu assistente está pronto e eu quero usar em janeiro sem desistir em fevereiro. Não mude nenhum código agora.

O QUE ACONTECEU NOS DIAS DE TESTE
- O que eu usei de verdade: [descreva]
- O que eu ignorei: [descreva]
- O que me incomodou: [descreva]

Me ajude a começar pequeno:
1. Escolha no máximo 2 hábitos para a primeira semana e explique a escolha.
2. Escreva a menor versão de cada hábito, para os dias ruins.
3. Sugira o que acrescentar nas semanas 2, 3 e 4, só se a semana anterior tiver funcionado.
4. Escreva 4 perguntas para eu responder todo domingo, em 5 minutos.
5. Escreva uma mensagem para eu enviar ao Muse, ajustando o jeito como ele fala comigo com base no que me incomodou.

Use português simples e no máximo 300 palavras. Não dê conselho de investimento, dieta, treino nem orientação médica. Quando eu aprovar, salve em JANEIRO.md.
```

**Técnica do dia:** teste do começo ao fim, na ordem em que você usa no dia a dia.

## Roteiro para o Claude

Siga as regras do [README](README.md) e esta ordem:

1. Confira no `PLANO.md` o que ficou pronto. Se faltar uma parte, revise o que existe e diga o que falta, sem fingir que está completo.
2. Execute o "Pedido para o Claude" da parte 1. Mostre a tabela e espere o "aprovado" antes de corrigir.
3. Faça a parte 2 com a pessoa, um item por vez.
4. Ofereça uma vez a parte "Extra". Pergunte cada item entre colchetes, em vez de pedir que ela preencha.
