# Dia 2: a memória, com o Supabase

[Voltar ao início](README.md) | [Próximo: Dia 3](dia-3-primeira-conversa.md)

**Cole no Claude Code, na pasta `meu-assistente`:**

```text
Leia github.com/10mais/assistente-2027 e me guie no Dia 2, um passo por vez. Não sei programar.
```

O Claude guia você pelos passos abaixo. Esta página serve para consultar ou para fazer sozinho.

**Por que hoje:** sem uma gaveta, o assistente entende o que você diz e esquece em seguida.

## 1. Crie a gaveta

1. Crie uma conta gratuita em [supabase.com](https://supabase.com).
2. Crie um projeto chamado `meu-assistente`, na região de São Paulo.
3. Guarde a senha do banco de dados no gerenciador de senhas.
4. Abra **Authentication** e crie um usuário para você, com e-mail e senha, já confirmado.
5. Ainda em **Authentication**, desative o cadastro de novos usuários.

## 2. Conecte ao Claude

1. No aplicativo do Claude, na aba **Code**, clique em **+** ao lado da caixa de mensagem.
2. Escolha **Add connectors**. Se aparecer **Connectors**, abra e escolha **Browse connectors**.
3. Procure **Supabase** e conecte.
4. O navegador abre. Entre na sua conta, leia o que está sendo liberado e autorize.

## 3. Construa a memória

**Pedido para o Claude.** Com a frase do início, o Claude já faz isto. Para fazer sozinho, copie, cole e envie.

```text
Leia PLANO.md, CLAUDE.md e painel.html antes de começar. Hoje vamos dar memória ao assistente. Use o conector do Supabase.

REGRA DE SEGURANÇA
Trabalhe somente no projeto do Supabase chamado "meu-assistente". Se a minha conta tiver outros projetos, não leia, não altere e não apague nada neles. Confirme comigo o nome do projeto antes da primeira mudança.

PRIMEIRO, SÓ O DESENHO
Me mostre em português simples quais tabelas você vai criar, o que cada uma guarda e por quê. Espere o meu "aprovado". Precisamos guardar:
- Dinheiro: tipo (entrada ou saída), valor, data, categoria e descrição curta.
- Ajustes: meta de economia do mês.
- Tarefas: texto, data, horário opcional e se foi concluída.
- Hábitos: nome e dias da semana, no máximo 5 ativos.
- Marcações de hábito: qual hábito e em qual dia foi feito.

DEPOIS DA APROVAÇÃO
1. Crie as tabelas. Cada linha pertence a um usuário, e só ele pode ler e alterar. A regra precisa valer dentro do banco de dados.
2. Transforme o painel.html para usar os dados reais, mantendo o visual. Ele pede e-mail e senha para entrar. Não crie tela de cadastro, porque o meu usuário já existe.
3. O painel precisa cadastrar, editar, apagar com confirmação e marcar como feito. Mostre só os hábitos previstos para o dia da semana atual.
4. Preencha os hábitos e a meta com o que está no PLANO.md.
5. No painel use apenas a chave pública do Supabase. A chave secreta nunca entra em arquivo nem na conversa.

CONTAS, COM EXEMPLOS
Sobrou é Entrou menos Saiu. Falta para a meta é a meta menos Sobrou. Se der zero ou menos, mostre "Meta do mês alcançada".
- Entrou 5.000, saiu 4.200, meta 1.000: sobrou 800 e faltam 200.
- Entrou 1.000, saiu 1.500, meta 1.000: sobrou -500 e faltam 1.500.
Use valores como R$ 1.250,90 e o horário de Brasília.

NÃO FAÇA HOJE
Vercel, Muse, WhatsApp, agenda e conexão com banco ficam para os próximos dias.

ESTÁ PRONTO QUANDO
- Os números batem com os dois exemplos. Apague os dados de teste no fim.
- Eu saio, entro de novo e tudo continua lá.
- Sem entrar na conta, nenhum dado aparece. Teste isso e me mostre o resultado.

No fim, anote no CLAUDE.md as regras de segurança acima e o que foi construído. Marque a fase no PLANO.md.
```

## 4. Confira

- [ ] Você cadastra um gasto, fecha o painel, abre de novo e ele continua lá.
- [ ] Sem e-mail e senha, o painel não mostra nada.

## Extra: entenda o que você construiu

**Pedido para o Claude.** Com a frase do início, o Claude já faz isto. Para fazer sozinho, copie, cole e envie.

```text
Me explique o que foi construído até aqui como se eu nunca tivesse visto um banco de dados. Não mude nenhum arquivo.

1. Quais "gavetas" existem e o que cada uma guarda?
2. Quando eu cadastro um gasto, por onde essa informação passa até ser guardada?
3. O que impede outra pessoa de ver os meus dados?
4. O que continua funcionando com o meu computador desligado?
5. O que eu devo testar com mais cuidado, e como?

Use frases curtas e um exemplo do dia a dia em cada item.
```

**Técnica do dia:** peça o desenho antes da obra. Leia, corrija e só depois aprove a construção.

## Roteiro para o Claude

Siga as regras do [README](README.md) e esta ordem:

1. Confira se `PLANO.md`, `CLAUDE.md` e `painel.html` existem. Se faltarem, proponha voltar ao Dia 1.
2. Guie a parte 1, um item por mensagem. A senha do banco fica com a pessoa.
3. Guie a parte 2 e confirme que você enxerga o projeto `meu-assistente`.
4. Execute o "Pedido para o Claude" da parte 3. Mostre o desenho e espere o "aprovado".
5. Faça a parte 4 com a pessoa e encerre o dia. A parte "Extra" é opcional: ofereça uma vez.
