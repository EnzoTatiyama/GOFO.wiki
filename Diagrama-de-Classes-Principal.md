![image](https://github.com/EnzoTatiyama/GOFO/assets/77353347/e879e73b-41bc-4b54-aa35-6891ad39bb10)

---------

| Id da Classe | Nome da Classe | Descrição & Responsabilidade |
| ------------- | ------------- | ------------- |
| 1 | UserAccount | Uma classe abstrata (generalização) que mantém as propriedades comuns entre um Jogador e um Proprietário de Playground. | 
| 2 | Player | Uma classe que herda de UserAccount. Ela permite que o jogador reserve campos de jogo e execute funcionalidades específicas do jogador. |
| 3 | PlaygroundOwner | Uma classe que herda de UserAccount. Ela permite que um proprietário adicione (possua) campos de jogo, controle-os e execute mais funcionalidades. |
| 4 | Playground | Uma classe que contém os atributos e operações realizadas em um Playground e é de propriedade de um PlaygroundOwner. |
| 5 | PlayGroundSchedule | Cada classe deve ter a classe PlayGroundSchedule. Ela armazena todos os horários de reserva do campo de jogo a cada dia e exibirá todos os intervalos de tempo, sendo utilizada para outras funcionalidades, como definir agenda (setschedule) e exibir espaços livres (displayFreeSlots), e permite que o proprietário atualize os horários do campo de jogo, se desejar. |
| 6 | eWallet | Uma classe que tem a responsabilidade de controlar operações financeiras no sistema e pode ser conectada a um método externo como Fawry. Todo usuário deve ter uma eWallet. |
| 7 | Administrator | Uma classe que pode realizar operações especiais relacionadas a campos de jogo, como excluir ou suspender um campo de jogo, visualizar todas as reclamações e executar outras funcionalidades. |
| 8 | SystemUI | Uma classe de fronteira para permitir que os usuários se cadastrem e façam login no sistema. |
| 9 | PlayerUI | Uma classe de fronteira para permitir que os jogadores interajam com o sistema, reservem campos de jogo, etc. |
| 10 | PlaygroundOwnerUI | Uma classe de fronteira para permitir que proprietários interajam com o sistema, adicionem campos de jogo, revisem suas reservas atuais, etc. |
| 11 | AdminUI | Uma classe de fronteira para permitir que administradores controlem campos de jogo, como ativar, suspender ou excluir um campo de jogo. |

