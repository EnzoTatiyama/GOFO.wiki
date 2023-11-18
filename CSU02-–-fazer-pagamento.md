|   |   |
|---|---|
|__Identificador__| CSU02 |
| __Nome__ |Fazer pagamento |
| __Atores__ | Jogador|
| __Sumário__ |O jogador realiza o pagamento do campo reservado |
| __Complexidade__ | Simples |
| __Regras de Negócio__ | N/D |
| __Pré-condição__ | O jogador deve ter realizado a reserva|
| __Pós-condição__ |O pagamento é realizado com sucesso  |
| __Pontos de Inclusão__ | N/D |
| __Pontos de Extensão__ | N/D |

### Fluxo Principal

1-Após ter realizado a reserva do campo, o jogador dá continuidade para a parte do pagamento.<br />
2-O sistema verifica se o jogador tem saldo disponível<br />
3-O sistema processa o pagamento, transferindo o valor da eWallet do jogador para a eWallet do proprietário do campo.<br />
4-Após o pagamento ter sido realizado com sucesso, o sistema atualiza o status da reserva.<br />
5-O sistema envia a confirmação de pagamento para o jogador.

