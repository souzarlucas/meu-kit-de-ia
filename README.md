# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real

Escolhi a tarefa semanal de **estudar programação básica em Python 3** (sessões de 1 hora por semana). Ela vale a pena porque se repete toda semana e costuma consumir muito tempo procurando material confiável, organizando exemplos simples e criando exercícios no nível certo sem pular direto para a resposta pronta.

### Meus Atalhos

Adaptei dois modelos do kit: [03-pesquisar-um-assunto.md](01-prompts/03-pesquisar-um-assunto.md) e [01-bom-prompt.md](02-templates/01-bom-prompt.md).

- **O que ficou fixo:** a estrutura didática, o uso da documentação oficial do Python 3 (`docs.python.org/pt-br/3/`) como referência técnica, a separação entre regra da linguagem e sugestão didática, e o limite de não entregar o gabarito antes da minha tentativa.
- **O que muda a cada uso:** o tópico de Python básico da semana, o tempo disponível para estudo/prática e o código que eu escrevo para revisão.

```text
Quero estudar [conceito de Python básico, ex.: listas e laços for] para aplicar em exercícios práticos de programação básica em Python 3.

1. Explique o conceito de forma clara e direta para iniciante.
2. Separe o que é regra/fato da documentação oficial do Python 3 do que é sugestão ou boa prática didática.
3. Mostre 2 exemplos curtos, executáveis e comentados em Python 3.
4. Cite a seção correspondente da documentação oficial do Python (docs.python.org/pt-br/3/) para eu conferir.
5. Liste os 3 erros mais comuns de iniciantes nesse assunto e como evitá-los.
6. Ao final, faça um resumo em até 5 tópicos para minhas anotações.

Formato desejado: tópicos curtos + blocos de código Python 3.
```

```text
CONTEXTO
Estou estudando programação básica em Python 3. O tema desta semana é [tema, ex.: listas e laços for] e eu tenho [tempo, ex.: 30 minutos] para praticar no meu editor local.

INSTRUÇÃO
Crie 3 exercícios progressivos (básico, intermediário e pequeno desafio) sobre o tema. Quando eu enviar minha solução, revise o código apontando acertos, erros de lógica ou sintaxe e sugestões de melhoria.

OBJETIVO
Fixar o conteúdo praticando de verdade, sem pular etapas nem copiar resposta pronta.

FORMATO
Liste apenas os enunciados dos 3 exercícios com exemplos de entrada e saída esperada. NÃO mostre a solução nem o gabarito até eu enviar minha tentativa ou pedir explicitamente.
```

### Minha Delegação

```text
OBJETIVO
Preparar uma sessão semanal de estudo de 1 hora sobre programação básica em Python 3 (tema desta semana: listas e laços for), contendo explicação objetiva, exemplos testáveis, 3 exercícios progressivos e um resumo de revisão.

CONTEXTO
Estou começando em Python e estudo toda semana no meu ambiente local (VS Code e terminal com Python 3). Preciso de um material enxuto, confiável e prático para estudar sem perder tempo procurando conteúdo solto.

RECURSOS
Documentação oficial do Python 3 (docs.python.org/pt-br/3/) como referência técnica principal, exemplos curtos em Python 3 puro (sem bibliotecas externas) e estrutura em Markdown pronta para minhas anotações.

LIMITES
- Não inventar funções, métodos ou comportamentos que não existam no Python 3.
- Não entregar o gabarito nem a solução dos exercícios antes de eu tentar e autorizar.
- Não criar, editar ou salvar arquivos locais nem alterar minha agenda sem a minha aprovação.
- Separar claramente o que é fato da documentação oficial do que é sugestão didática.

SUCESSO
Saberei que terminou corretamente quando eu tiver um roteiro executável em 1 hora, com exemplos que rodam sem erro no Python 3, referências oficiais verificáveis, 3 exercícios claros (sem gabarito antecipado) e um resumo curto de revisão.

Antes de começar, mostre como pretende realizar essa tarefa.
```

### O Plano da IA

Antes de gerar o material, a IA apresentou um plano em 4 blocos para 60 minutos (conceito e regras oficiais em 15 min, exemplos executáveis e erros comuns em 15 min, prática guiada sem gabarito em 25 min e resumo de revisão em 5 min) e listou explicitamente as ações que dependiam da minha aprovação. Conferi se o escopo, o tempo, a separação entre fatos da documentação e sugestões didáticas e o bloqueio de gabarito estavam alinhados com o que eu precisava; como tudo atendeu aos limites definidos, aprovei o plano para iniciar a execução.

<!-- Cole aqui o print do Plano da IA usando Ctrl+V no editor do GitHub -->

### O Resultado

A IA gerou a sessão completa sobre listas e laços `for` em Python 3 seguindo exatamente os 4 blocos aprovados: separou os fatos da documentação oficial das sugestões didáticas, trouxe links para `docs.python.org/pt-br/3/`, entregou 2 exemplos curtos executáveis, listou 3 erros comuns de iniciantes, propôs 3 exercícios progressivos sem antecipar o gabarito e fechou com um resumo de 5 tópicos. Antes de usar nas minhas anotações, conferi o material com o checklist Pare, Confira, Use, verificando os conceitos na documentação oficial, validando os exemplos em Python 3 e confirmando que nenhum dado pessoal ou sensível foi incluído.

<!-- Cole aqui o print do Resultado da IA usando Ctrl+V no editor do GitHub -->

### Como Foi para Você

Estruturar o estudo com atalhos reutilizáveis e delegação com checkpoint mudou a forma como uso a IA no dia a dia: em vez de pedir respostas soltas e perder tempo filtrando conteúdo, agora eu defino objetivo, recursos e limites claros, reviso o plano antes da execução e mantenho o controle sobre o que entra nas minhas anotações e no meu ritmo de prática.
