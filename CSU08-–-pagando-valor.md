|   |   |
|---|---|
|__Identificador__| CSU08 |
| __Nome__ |Pagando valor |
| __Atores__ | Jogador|
| __Sumário__ |O jogador deve realizar o pagamento da reserva do campo|
| __Complexidade__ | Simples |
| __Regras de Negócio__ | N/D |
| __Pré-condição__ | O jogador deve ter realizado a reserva.|
| __Pós-condição__ |O pagamento foi realizado cum sucesso.  |
| __Pontos de Inclusão__ | N/D |
| __Pontos de Extensão__ | N/D |

### Fluxo Principal

1-O jogador é direcionado para a etapa decisiva do processo: a realização do pagamento da reserva.<br />
2-O sistema verifica se o jogador tem saldo disponível<br />
3-O sistema processa o pagamento, transferindo o valor da eWallet do jogador para a eWallet do proprietário do campo.<br />
4-O sistema imediatamente procede com a atualização do status da reserva do campo.<br />
5-O sistema envia a confirmação de pagamento para o jogador.

