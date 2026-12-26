# Dia 3: o endereço e a primeira conversa

[Voltar ao início](README.md) | [Próximo: Dia 4](dia-4-whatsapp-audio-agenda.md)

**Cole no Claude Code, na pasta `meu-assistente`:**

```text
Leia github.com/10mais/assistente-2027 e me guie no Dia 3, um passo por vez. Não sei programar.
```

O Claude guia você pelos passos abaixo. Esta página serve para consultar ou para fazer sozinho.

**Por que hoje:** o painel ainda mora no seu computador. Para o Muse gravar nele, o painel precisa de um endereço na internet e de uma porta com chave.

## 1. Crie a Vercel e conecte

1. Crie uma conta gratuita em [vercel.com](https://vercel.com), no plano **Hobby**.
2. No aplicativo do Claude, clique em **+** e abra os conectores, como você fez com o Supabase.
3. Procure **Vercel**, conecte e autorize no navegador.
4. Se a Vercel não aparecer na lista, abra **Settings**, **Connectors**, **Add custom connector**. Use o nome `Vercel` e o endereço `https://mcp.vercel.com`.

## 2. Crie a chave do Muse

No gerenciador de senhas, gere uma senha de 40 letras e números, sem símbolos. Salve com o nome `CHAVE_MUSE`. É ela que impede outra pessoa de mexer nos seus dados.

## 3. Publique o painel

**Pedido para o Claude.** Com a frase do início, o Claude já faz isto. Para fazer sozinho, copie, cole e envie.

```text
Leia PLANO.md, CLAUDE.md e painel.html. Hoje o painel vai para a internet e ganha uma porta para o Muse, o agente da Meta. O Muse conversa comigo e usa essa porta para gravar e ler os meus registros.

REGRAS DE SEGURANÇA
- Use os conectores da Vercel e do Supabase somente nos projetos chamados "meu-assistente". Não leia nem altere nenhum outro.
- Existem dois segredos: SUPABASE_SECRET_KEY e CHAVE_MUSE. Eu mesmo vou cadastrar os dois na Vercel. Não me peça os valores e não os escreva em arquivo, conversa ou registro.

PRIMEIRO, EXPLIQUE
Me diga em português simples o que vai ser publicado, o que fica visível para qualquer pessoa e o que fica protegido. Espere o meu "aprovado".

DEPOIS DA APROVAÇÃO, CONSTRUA
1. O painel na página inicial, com o mesmo visual e o mesmo login. O navegador continua usando só a chave pública do Supabase.
2. A porta do Muse em /api/mcp: um servidor MCP com o SDK oficial, transporte Streamable HTTP, sem sessão e com resposta em JSON.
3. Toda chamada à porta precisa trazer o cabeçalho "Authorization: Bearer" com a CHAVE_MUSE. Sem a chave, com a chave errada ou com a chave ainda não cadastrada, responda 401 e não faça nada.
4. Estas ferramentas, com nome, descrição em português e a marca de leitura ou escrita:
   - registrar (escrita): grava UM gasto, uma receita, uma tarefa ou um hábito feito.
   - concluir_tarefa (escrita): marca uma tarefa como feita.
   - desfazer_ultimo (escrita): apaga só o último registro feito pela porta.
   - consultar_resumo (leitura): entradas, saídas, quanto sobrou, quanto falta para a meta, tarefas e hábitos de um período.
   - listar_registros (leitura): os últimos registros.
5. Regras da porta:
   - Só acessa os dados do meu usuário.
   - Quem soma é o código, nunca a IA. O resultado é igual ao do painel.
   - Gasto e receita sem valor são recusados, com uma mensagem pedindo o valor.
   - Hábito que não existe na minha lista não é criado. A resposta mostra os hábitos disponíveis.
   - Um registro idêntico em menos de 2 minutos não é gravado de novo. A resposta avisa e aceita uma confirmação.
   - Sem data, vale hoje no horário de Brasília.
6. Mantenha o projeto pequeno, com poucos arquivos, para publicar direto pelo conector da Vercel, sem GitHub.

PUBLIQUE, ME GUIANDO UM PASSO POR VEZ E ESPERANDO O MEU "FEITO"
1. Publique em produção, no projeto "meu-assistente".
2. Me mostre onde copiar a chave secreta no Supabase e onde cadastrar SUPABASE_SECRET_KEY e CHAVE_MUSE na Vercel, como segredos.
3. Publique de novo, porque a Vercel só aplica os segredos em uma nova publicação.

ESTÁ PRONTO QUANDO
- Eu abro o endereço no celular, entro e vejo os meus dados.
- A porta recusa uma chamada sem chave e outra com a chave errada. Teste as duas e me mostre.
- Nenhum segredo aparece nos arquivos nem no código que o navegador recebe.

No fim, crie o arquivo MUSE.md com o pedido pronto para eu colar no Muse. Ele traz o nome "Meu painel", o endereço completo da porta, o transporte, o tipo de autenticação e a lista de ferramentas com leitura ou escrita, e avisa que a chave só entra pelo link seguro. Não coloque a chave no arquivo. Depois atualize CLAUDE.md e PLANO.md.
```

## 4. Cadastre os dois segredos

O Claude vai pedir isto no meio do caminho:

1. No Supabase, abra **Settings**, depois **API Keys**, e copie a chave secreta. Ela começa com `sb_secret_`.
2. Na Vercel, abra o projeto `meu-assistente` e clique em **Environment Variables**.
3. Crie `SUPABASE_SECRET_KEY`, cole a chave do Supabase e salve.
4. Crie `CHAVE_MUSE`, cole a senha de 40 caracteres e salve.
5. Volte ao Claude e escreva "feito".

## 5. Prepare o Muse no computador

1. Abra [muse.ai](https://muse.ai) e entre com a sua Conta Meta. O Muse é [para maiores de 18 anos](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/).
2. Abra **Configurações**, depois **Controles de dados**.
3. Desative **Ajude a melhorar nossos modelos de IA**, se não quiser que as suas conversas sejam usadas para isso.

## 6. Ligue o Muse ao painel

Quem se conecta é o painel, dentro do Muse. Não existe um menu para isso: você [pede na conversa](https://www.meta.com/pt-br/help/superintelligence/1687253048996149/).

1. Em uma conversa nova, cole o **texto para o Muse** que está no arquivo `MUSE.md`, criado pelo Claude. Ele deve ficar parecido com este:

```text
Quero criar um conector personalizado para o meu painel.

Nome: Meu painel
URL: https://SEU-ENDERECO.vercel.app/api/mcp
Transporte: Streamable HTTP
Autenticação: Authorization: Bearer <token>
Ferramentas:
- registrar: escrita
- concluir_tarefa: escrita
- desfazer_ultimo: escrita
- consultar_resumo: leitura
- listar_registros: leitura

Gere o link seguro para eu informar o token. Depois conecte, liste as cinco ferramentas e salve o conector para usar em qualquer conversa.
```

2. Quando o Muse abrir o link seguro, cole nele a `CHAVE_MUSE`. Se ele pedir a chave na conversa, não envie.
3. Escreva: "Gastei 42 reais no almoço".
4. Quando ele pedir permissão para usar o painel, escolha **Permitir uma vez** no primeiro teste. Se deu certo, escolha **Sempre permitir** no próximo.
5. Abra o painel e veja se o almoço apareceu.

## 7. Ensine as regras ao Muse

**Texto para o Muse:**

```text
Guarde estas regras para todas as nossas conversas:

1. Quando eu contar um gasto, uma receita, um hábito feito ou uma tarefa, grave com o conector "Meu painel", uma vez para cada item. Depois confirme em uma frase curta.
2. Se faltar o valor ou houver dúvida, pergunte antes de gravar. Uma pergunta por vez.
3. Quando eu perguntar sobre dinheiro, tarefas ou hábitos, leia o painel antes de responder. Nunca some de cabeça e nunca invente números.
4. Só diga "anotado" depois que o painel confirmar. Se ele falhar, me avise que não foi gravado.
5. Não me humilhe quando eu falhar e não dê conselho de investimento, dieta, treino ou remédio.

Exemplo: "gastei 80 no almoço e não treinei" grava só o gasto de R$ 80,00 e pergunta a que horas eu vou treinar.

Repita as regras com as suas palavras para eu conferir.
```

## 8. Confira

- [ ] O gasto que você contou ao Muse aparece no painel.
- [ ] "Quanto eu gastei este mês?" traz o mesmo número do painel.
- [ ] "Gastei no mercado" faz o Muse perguntar o valor.

**Técnica do dia:** a IA interpreta e o sistema calcula.

## Roteiro para o Claude

Siga as regras do [README](README.md) e esta ordem:

1. Confira se o painel já guarda dados no Supabase. Se não, proponha voltar ao Dia 2.
2. Avise que este é o dia mais longo e que dá para parar e voltar depois.
3. Guie as partes 1 e 2, um item por mensagem. A pessoa guarda a `CHAVE_MUSE` com ela e não mostra a você.
4. Execute o "Pedido para o Claude" da parte 3. Quando ele pedir os segredos, guie a parte 4.
5. Guie as partes 5, 6 e 7. Mostre cada "Texto para o Muse" já com o endereço real do painel, nunca com a chave.
6. Faça a parte 8 com a pessoa e encerre o dia.
