# Case de produto: automação de contratos e vouchers para uma locadora de veículos

Dezembro de 2026

## Resumo

Transformei a emissão de vouchers e contratos de uma locadora de veículos, antes feita à mão em planilhas e documentos, num sistema web com formulários e uma base de dados única. Com isso, a dona da locadora passou a emitir os documentos pelo celular, de onde estiver. Pelas estimativas, o voucher caiu de cerca de 30 para 5 minutos, e o contrato, de cerca de 30 para até 10 minutos.

- **Meu papel:** PM voluntária: discovery, desenho do fluxo, priorização e construção
- **Período:** abril de 2025 até hoje
- **Ferramentas:** Google Apps Script e Supabase hoje; Google Sheets, n8n e Telegram nas versões anteriores; protótipos no Google AI Studio

## Contexto

O negócio é uma locadora de veículos pequena que atende muitos clientes de fora, com retirada e devolução em aeroporto e parte das reservas vinda de parceiros comissionados. A dona cuida sozinha da operação, inclusive de emitir vouchers e contratos. A frota tem cerca de 12 carros.

De 2020 a 2022, a operação vivia em planilhas anuais de controle de locações, com abas de locações, despesas, gráficos por carro e cadastro de clientes. Contratos e vouchers eram montados um a um a partir de modelos.

Entre 2023 e 2025 testei caminhos diferentes: planilhas de administração, um app de controle financeiro e, em abril de 2025, um bot no Telegram que coletava os dados do voucher por conversa.

## Problema

Cada locação pedia digitar os mesmos cerca de 20 dados duas vezes: no voucher que confirma a reserva e no contrato.

- **Retrabalho:** os mesmos dados do locatário, do carro, das datas e dos valores eram digitados mais de uma vez.
- **Erro em documento oficial:** um CPF, uma data ou um valor restante errado vai direto para o contrato que o cliente assina.
- **Dependência do computador:** só a dona emitia os documentos, e os modelos e planilhas ficavam no computador. A cada reserva, ela precisava parar o que estava fazendo e ligar o computador.
- **Dados espalhados:** sem uma base única, era difícil saber quantas locações houve, por qual parceiro e com qual comissão.

**Pergunta de produto:** como emitir voucher e contrato a partir do celular, digitando cada dado uma vez só, sem perder o controle do negócio?

Antes, cada documento levava cerca de 30 minutos: ligar o computador, abrir a planilha e gerar o PDF. O voucher vinha primeiro e, perto da locação, o contrato pedia quase os mesmos dados digitados de novo.

## Usuários

| Quem | O que precisa | Onde trabalha |
|---|---|---|
| Dona da locadora, que opera e gere o negócio sozinha | Emitir voucher e contrato rápido e sem erro, e acompanhar locações e comissões | Celular, muitas vezes fora de casa |
| Parceiros que indicam clientes | Ter a indicação registrada e a comissão certa | Fora do sistema |
| Cliente que aluga | Receber voucher e contrato claros e corretos | Recebe o documento |

## Solução

Hoje o sistema é um site com login e formulários. A dona preenche o voucher pelo celular e, quando a locação se aproxima, o contrato reaproveita os mesmos dados.

1. Ela entra no sistema e escolhe Vouchers ou Contratos.
2. Preenche o voucher com os dados do locatário, do carro, das datas e dos valores.
3. Perto da locação, abre o contrato a partir do voucher, com os dados já preenchidos.
4. O Google Apps Script gera o PDF e salva no Google Drive da empresa, de onde ela baixa o documento e envia ao cliente.

**Como chegou aqui:** a primeira versão, em abril de 2025, foi um bot no Telegram que fazia uma pergunta por vez. As versões seguintes usaram o n8n. Para economizar, levei tudo para Google Apps Script, com os dados no Supabase desde cerca de janeiro de 2026.

**A base de dados** guarda vouchers, contratos, carros, aeroportos, clientes e usuários com nível de acesso. Cada registro guarda quem registrou, o carro previsto e a comissão do parceiro, o que abre espaço para relatórios.

**Em construção:** o Planner, para ver a disponibilidade dos carros, e a Gestão Financeira, para controlar entradas e saídas. Os dois começaram como protótipos feitos com IA e já aparecem no sistema como "em breve".

## Decisões e trade-offs

| Decisão | Por quê | O que abri mão |
|---|---|---|
| Testar primeiro com um bot no Telegram | Validar o fluxo rápido, no celular, sem construir telas | Uma pergunta por vez deixava o fluxo longo e difícil de corrigir |
| Trocar o bot por formulários web | O formulário mostra tudo de uma vez, fica fácil revisar e corrigir, e o contrato reaproveita o voucher | Precisa de login e de telas pensadas para o celular |
| Sair do n8n para Google Apps Script e Supabase | Cortar o custo mensal, algo importante para um negócio pequeno | Mais código para manter por conta própria |
| Começar pelo voucher | É o documento mais frequente e o primeiro contato com o cliente | Contrato veio depois; Planner e Gestão Financeira ainda estão em construção |
| Protótipos com IA antes de construir | Testar ideias de painel e calendário em horas, não semanas | Protótipo não é produto: cada ideia ainda precisa ser construída de verdade |

## Resultados

A base reúne 32 contratos e 119 vouchers de locações com início entre julho de 2025 e março de 2027. A conta inclui o histórico migrado da planilha e 6 reservas futuras.

Em 2026, parte das locações deixou de ser registrada no sistema. Por isso, a queda no gráfico não mede o movimento da locadora.

![Vouchers por mês de início da locação: 119 no total, de julho de 2025 a março de 2027, com pico de 16 em dezembro de 2025](images/vouchers-by-month.svg)

*Contagem de vouchers no Supabase pelo mês de início da locação. Consulta de 26/12/2026.*

| Indicador | Antes | Depois |
|---|---|---|
| Onde dá para emitir | Só no computador | No celular, de qualquer lugar |
| Tempo para emitir um voucher | Cerca de 30 min | Cerca de 5 min |
| Tempo para emitir um contrato | Cerca de 30 min, redigitando os dados do voucher | Até 10 min (estimativa conservadora) |
| Lugares onde o mesmo dado era digitado | 2 (voucher e contrato) | 1 |

## Aprendizados e próximos passos

- **Testar barato e trocar sem apego:** o bot validou o fluxo, mas os formulários se mostraram mais fáceis de revisar e corrigir.
- **Lançar pequeno e completar depois:** comecei só pelo voucher; o contrato que reaproveita os dados veio em seguida.
- **Custo também é requisito:** sair do n8n para Apps Script e Supabase manteve o sistema barato o bastante para um negócio pequeno.
- **Dados únicos viram produto:** com tudo numa base só, surgiram perguntas novas, como ocupação por carro e comissão por parceiro, que levaram ao Planner e à Gestão Financeira.
- **Medir desde o começo:** os tempos de antes e de depois são estimativas; registrar desde o início deixaria o impacto mais fácil de provar.

**Próximos passos:** lançar o Planner de disponibilidade e a Gestão Financeira, que já aparecem no sistema como "em breve".
