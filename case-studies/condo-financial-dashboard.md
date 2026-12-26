# Case de produto: painel financeiro para um condomínio residencial

Dezembro de 2026

## Resumo

Transformei os balancetes mensais do meu condomínio num painel pensado para qualquer condômino entender. Ele mostra quanto entrou, quanto saiu, para onde foi o dinheiro e o que merece uma pergunta. Compartilhei o painel no grupo de moradores e, em cerca de 12 horas, duas dúvidas antigas tinham resposta e a conversa já era sobre prioridades do prédio.

- **Meu papel:** iniciativa própria, do começo ao fim: levantamento das dúvidas, organização dos dados, definição das regras e construção com apoio de IA
- **Período:** painel compartilhado em setembro de 2026 e atualizado em novembro, com dados de janeiro a setembro
- **Ferramentas:** Claude, HTML e Chart.js, a partir dos balancetes exportados do sistema da administradora

## Contexto

Eu tinha chegado ao prédio havia pouco tempo e queria entender as contas. É um prédio residencial dos anos 1980, com 24 unidades. Uma administradora cuida das contas e publica um balancete por mês. Além da taxa condominial, os moradores pagam uma taxa extra, cobrada há muitos anos e usada em reparos no prédio.

## Problema

A informação existia, mas não respondia às perguntas de quem paga a conta.

- **Um mês por vez:** cada balancete mostra só o seu mês. Para enxergar uma tendência, era preciso abrir vários arquivos e comparar à mão.
- **Linguagem contábil:** o documento lista lançamentos, mas não diz o que é normal e o que foge do padrão.
- **Contexto na memória das pessoas:** a origem da taxa extra, por exemplo, só era conhecida pelos moradores mais antigos.

**Pergunta de produto:** como fazer qualquer condômino entender as contas do prédio e saber o que perguntar, sem precisar ler balancete por balancete?

## Usuários

| Quem | O que precisa |
|---|---|
| Condôminos | Entender para onde vai o dinheiro e participar das decisões com informação |
| Conselho e síndico | Ter uma base comum para responder dúvidas e discutir prioridades com todos |

## Solução

O painel é uma página única, dividida em quatro partes:

1. **Resumo do período:** saldo, receitas, despesas e total da taxa extra.
2. **Receitas, despesas e saldo:** a evolução mês a mês e a composição dos gastos por categoria.
3. **Pontos de atenção:** cada dúvida em linguagem simples, com o contexto, os números quando existem e uma situação, como urgente, verificar, acompanhar ou resolvido.
4. **Detalhamento mensal:** a tabela completa, para quem quiser conferir.

A cada novo balancete, os dados são atualizados e os pontos de atenção, revistos.

## Decisões e trade-offs

| Decisão | Por quê | O que abri mão |
|---|---|---|
| Manter as categorias do balancete oficial | Qualquer pessoa consegue conferir o painel com o documento original | Uma classificação que talvez fosse mais clara |
| Escrever os pontos de atenção em texto, não só em gráfico | O gráfico mostra a variação; o texto explica por que ela importa | Mais trabalho a cada atualização |
| Dar uma situação a cada ponto | Separa o que é urgente do que só precisa de acompanhamento, e mostra o que já foi respondido | A classificação depende de julgamento |
| Mostrar atrasos só pelo total de unidades | O problema fica visível sem expor nenhum morador | Menos detalhe para quem cobra |
| Registrar o que ainda não tem explicação | Uma dúvida aberta é melhor do que uma conclusão sem prova | O painel nem sempre traz a resposta |

## Resultados

Compartilhei o painel no grupo de moradores em 10 de setembro de 2026, com um convite para acompanhar e apontar o que parecesse estranho. O que aconteceu em seguida:

- **Participação:** cinco moradores entraram na conversa em cerca de 12 horas, alguns deles do conselho.
- **Dúvidas com resposta:** quem mora há mais tempo explicou para que serve a taxa extra e por que a empresa dos elevadores mudou. As duas respostas entraram no painel e ficaram registradas para todos.
- **Conversa sobre prioridades:** o assunto passou dos números para o que o prédio precisa: planejar os reparos, separar o que é urgente e decidir juntos sobre o contrato da administradora.
- **Uma necessidade confirmada:** o conselho, que já confere as contas todo mês, reforçou que os moradores precisam de mais do que a prestação mensal.

Hoje o painel reúne nove meses numa página só e dez pontos de atenção. Ainda não medi quantas pessoas o consultam nem o efeito dele nas decisões do condomínio.

## Aprendizados e próximos passos

- **Transparência não é só publicar o documento.** Os balancetes já estavam disponíveis; faltava dar contexto e comparação.
- **Número sem história gera suspeita.** A explicação de quem mora há mais tempo mudou a leitura de pontos que pareciam problema.
- **Separar fato de hipótese protege a conversa.** Marcar o que falta verificar evita transformar dúvida em acusação.
- **O jeito de apresentar também é produto.** Um painel de contas pode soar como cobrança. Precisei deixar claro que a intenção era entender e participar.

**Próximos passos:**

1. **Levantar as melhorias** que os moradores já trazem e reunir tudo numa lista única.
2. **Priorizar por urgência, impacto e orçamento**, começando pelos *quick wins*: o que custa pouco, resolve rápido e todo mundo percebe.
3. **Levar a lista para a assembleia**, com o painel como apoio, para decidir em conjunto.
4. **Atualizar o painel** com os últimos meses de 2026 e perguntar aos condôminos o que ficou mais claro.

*O nome do prédio, os valores e as empresas envolvidas ficaram de fora para preservar os moradores.*
