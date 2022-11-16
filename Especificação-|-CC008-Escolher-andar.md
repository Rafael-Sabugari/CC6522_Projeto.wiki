|| Caso de Uso |
| --- | --- |
| Identificador | CC008 |
| Atores | Principal: Passageiro|
| Sumário | O passageiro vai escolher o andar|
| Complexidade | Baixa |
| Pré-Condições | O passageiro precisa existir|
| Pós-Condições | O controlador é notificado|
| Ponto de Inclusão | Não há|
| Ponto de Extensão | Não há |

|Fluxo principal|
| --- |
|1 - O passageiro escolhe o andar|
|2 - O controlador encaminha o elevador até o passageiro|
|3 - O controlador abre as portas para o passageiro|
|4 - Encaminha o passageiro até o andar desejado|

|Fluxo alternativo|
| --- |
|1 - O passageiro seleciona um andar VIP|
|2 - Pelo o sensor é identificado que o passageiro é VIP|
|3 - O controlador encaminha o elevador até o passageiro|
|4 - O controlador abre as portas para o passageiro|
|5 - Encaminha o passageiro até o andar desejado|

|Fluxo de exceção|
| --- |
|1 - O passageiro selecionar um andar VIP|
|1 - O sensor identificar que o passageiro não é VIP|
|3 - O passageiro é notificado que o acesso foi negado|