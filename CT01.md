|   |   |  |
|---|---|---|
|__Cenário 1__|__Fluxo Principal__|  |
|__Cenário 2__|__Fluxo Principal__|__Fluxo de Exceção__| |

|   |   |   |
|---|---|---|
|__Decisão__|__Cenário 1__|__Cenário 2__|
|__Input errado__|__N__|__S__|

|   |   |
|---|---|
|__Contador:__| 001 |
| __Criticidade:__ | Alta |
| __Localização:__ | Aplicativo, Sistema |
| __Objetos de Teste:__ | Perfil do Proprietário, Informações do Campo |
| __Casos de Teste:__ | Criação de Perfil, Solicitação de Registro, Análise de Informações, Aprovação, Registro do Campo |
| __Pré-Condição:__ | Proprietário logado, Informações do Campo preenchidas corretamente |
| __Procedimento:__ | 1. Criar perfil no aplicativo. 2. Solicitar registro do campo. 3. Administrador analisa as informações. 4. Administrador aprova. 5. Administrador registra o campo. |
| __Resultado Esperado:__ | Campo registrado com sucesso. |

|   |   |
|---|---|
|__Contador:__| 002 |
| __Criticidade:__ | Alta |
| __Localização:__ | Aplicativo, Sistema |
| __Objetos de Teste:__ | Perfil do Proprietário, Informações do Campo |
| __Casos de Teste:__ | Criação de Perfil, Solicitação de Registro, Análise de Informações, Aprovação, Registro do Campo |
| __Pré-Condição:__ | Proprietário logado, Informações do Campo com erro |
| __Procedimento:__ | 1. Criar perfil no aplicativo. 2. Solicitar registro do campo com informações incorretas. 3. Administrador analisa as informações. 4. Administrador aprova. 5. Administrador tenta registrar o campo. |
| __Resultado Esperado:__ | Falha no registro devido a informações incorretas. |


