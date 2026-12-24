# Meu método de Produto

> Use junto com o `profile.md` quando o trabalho for discovery, feature, refinamento ou revisão.

## 1. Discovery

Serve para reduzir incerteza antes de especificar, não para formalizar uma solução já decidida.

Investigar:
- **Problema:** o que acontece, o que motivou, quem percebe, qual o impacto.
- **Usuário:** quem é, em que fluxo e momento da jornada.
- **Hoje:** como funciona, o que há de parecido, que regras já valem.
- **Esperado:** o que muda e em quais condições.
- **Regras:** limites, exceções e dependências (permissão, status, configuração, integração).
- **Riscos:** técnicos, externos e em outras áreas.

Cruzar fontes: dados de negócio e de uso, tickets, usuários, suporte, stakeholders, time técnico, documentação e concorrentes. Separar achado de hipótese.

Termina quando há problema claro, objetivo, regras principais, riscos, dúvidas registradas e direção suficiente para escrever a feature.

## 2. Regras de negócio

É regra tudo que condiciona o comportamento: validação, permissão, cálculo, exibição, limite, dependência, exceção.

Uma boa regra diz a condição, quando se aplica, o comportamento esperado e o limite ou exceção.

- Ruim: "O campo deve validar o documento."
- Boa: "O campo deve aceitar apenas CPF ou CNPJ válidos, com ou sem máscara."

Limite ainda indefinido é pendência, não regra. Regra importante não fica escondida em observações.

## 3. Feature

Estrutura: título, história do usuário, contexto, regras de negócio, critérios de aceite e observações (fora de escopo, dependências, links).

Quebrar em features menores quando houver comportamentos independentes, responsabilidades misturadas ou cenários demais.

## 4. Critérios de aceite em BDD

- Cenários numerados e com título objetivo.
- **Dado**, **Quando**, **Então** e **E** sempre em negrito.
- Cada cenário deixa claro onde se aplica, a ação e um resultado verificável.
- Cobrir, quando fizer sentido: principal, validações, exceções, estados vazios e erros.
- Menos cenários, com mais qualidade. O BDD mostra a regra aplicada, não a substitui.

Exemplo:

Cenário 1 — Filtrar documentos por CNPJ válido

**Dado** que o usuário está na listagem de documentos
**E** que existem documentos de diferentes empresas
**Quando** informar um CNPJ válido no campo de busca
**Então** o sistema deve exibir apenas os documentos desse CNPJ
**E** deve manter os demais filtros aplicados

## 5. Refinamento

1. Contextualizar o problema.
2. Explicar o comportamento esperado, não só a interface.
3. Validar as regras de forma explícita.
4. Revisar os cenários.
5. Levantar dúvidas, riscos e dependências.

Dúvida que surgir é respondida, registrada ou levada a quem decide. Nunca fica invisível. Não é leitura de card nem repasse de tarefa.

## 6. Pronto para desenvolver (DoR)

- [ ] Título claro, problema e objetivo entendidos
- [ ] Impacto e pessoas afetadas identificados
- [ ] Regras principais, exceções e limites explícitos
- [ ] Critérios em BDD, aplicáveis e testáveis
- [ ] Dúvidas e dependências registradas
- [ ] Protótipo e referências anexados, quando existirem
- [ ] Escopo e fora de escopo definidos

Pronto não é perfeito: é claro o bastante para começar sem deduzir o básico.

## 7. Revisão de documentação

Revisar é testar mentalmente a execução, não corrigir ortografia. Perguntar:

- Engenharia conseguiria implementar e QA conseguiria testar sem perguntar o básico?
- O que alguém pode entender errado? Que regra estou tratando como óbvia?
- Está claro quando cada cenário se aplica e o que não deve acontecer?
- Há contradição com outra funcionalidade?
- Algo importante ficou só na conversa?

Se precisa de muita explicação verbal, ainda não está pronto.
