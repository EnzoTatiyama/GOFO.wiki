|   |   |
|---|---|
|__Identificador__| CSU03 |
| __Nome__ |Exibir mensagem de erro |
| __Atores__ | Jogador|
| __Sumário__ |O jogador realiza o pagamento, no entanto, ocorre um erro no processo. |
| __Complexidade__ | médio |
| __Regras de Negócio__ | N/D |
| __Pré-condição__ | O jogador não ter saldo suficiente |
| __Pós-condição__ |Aparecerá  a mensagem de erro |
| __Pontos de Inclusão__ | N/D |
| __Pontos de Extensão__ | N/D |

### Fluxo Principal

1-Após ter realizado a reserva do campo, o jogador avança para a etapa de pagamento.<br />
2-O sistema verifica se o jogador tem saldo disponível<br />
3-Sistema identifica saldo insuficiente<br />
4-Mensagem de erro retorna para o jogador.<br />