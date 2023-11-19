|   |   |
|---|---|
|__Identificador__| CSU016 |
| __Nome__ | Cancelar reserva|
| __Atores__ | Jogador|
| __Sumário__ | O jogador realiza o cancelamento da reserva do campo.|
| __Complexidade__ |Baixa  |
| __Regras de Negócio__ | N/D |
| __Pré-condição__ |O jogador precisa ter realizado o agendamento |
| __Pós-condição__ |O sistema efetua o cancelamento da reserva do campo solicitado pelo jogador.|
| __Pontos de Inclusão__ | N/D |
| __Pontos de Extensão__ | N/D |

### Fluxo Principal

1-O jogador realiza o login no aplicativo.<br />
2-O jogador acessa a interface da reserva realizada<br />
3-O jogador seleciona a reserva que deseja cancelar.<br />
4-O sistema exibe a opção de cancelamento da reserva<br />
5-O jogador solicita o cancelamento da reserva.<br />
6-O sistema verifica se o jogador está dentro do período permitido para o cancelamento.<br />
7-O sistema aceita o pedido de cancelamento<br />
8-O sistema registra o cancelamento da reserva e envia a notificação do cancelamento para o proprietário do campo.<br />