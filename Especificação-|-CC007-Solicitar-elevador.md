|| Caso de Uso |
| --- | --- |
| Identificador | CC007 |
| Atores | Principal: Passageiro|
| Sumário | O passageiro vai solicitar o elevador|
| Complexidade | Baixa |
| Pré-Condições | O passageiro precisa existir|
| Pós-Condições | O elevador deve ser encaminhado ao passageiro|
| Ponto de Inclusão | Escolher o andar|
| Ponto de Extensão | Não há |

|Fluxo principal|
| --- |
|1 - O passageiro seleciona o andar (Sendo liberado os andares VIPs através do sensor)|
|2 - O controlador encaminha o elevador até o andar do passageiro|
|3 - O controlador abre as portas para o passageiro|
|4 - Encaminha o passageiro até o andar desejado|

|Fluxo alternativo|
| --- |
|1 - O passageiro seleciona um andar VIP|
|2 - Pelo o sensor é identificado que o passageiro não é VIP|
|3 - O passageiro é notificado que o acesso foi negado|

|Fluxo de exceção|
| --- |
|Não há|