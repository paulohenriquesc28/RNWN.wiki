## Avaliar solicitação de conteúdo
Nome: Paulo Henrique Sousa Camargo <br>
TIA: 32138121

### Caso de Uso Avaliar solicitação de conteúdo - Visão Apurador:

| **Identificador **| **UC002 **|
| ------------- | ------------- |
| **Nome ** | Avaliar solicitação |
| **Atores ** | Apurador (Principal) |
| **Sumário** | Permitir aprovação da solicitação feita pelo pesquisador no RNWN |
| **Complexidade** | Alta |
| **Pré condições**  | Ter credencial para visualizar a solicitção |
| **Pós condições**  | Enviar veredito da aprovação para o sistema |
| **Pontos de inclusão** | Não há  |
| **Pontos de extensão** | Não há |


### Fluxo principal
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 1. Apurador acessa o RNWN | |
| 2. Apurador busca no RNWN as solicitações pendentes | |
| | 3. Sistema mostra que existem solicitações pendentes |
| 4. Apurador acessa uma solicitação | |
| | 5. Sistema exibe os dados da solicitação escolhida |
| 6. Apurador seleciona a solicitação | |
| 7. Apurador faz a análise da solicitação | |
| 8. Apurador aprova a solicitação | |
| 9. Apurador envia a aprovação do conteúdo para o sistema | |
| | 10. Sistema disponibiliza o conteúdo para o usuário visualizar no RNWN |
| | 11. Sistema notifica que o conteúdo foi disponibilizado com sucesso |
| | 12. Sistema encerra fluxo |

### Fluxo alternativo - Passo 2: Não há solicitações.
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 2. Apurador busca no RNWN as solicitações pendentes | |
| | 3. Sistema mostra que não existem solicitações pendentes |
| | 4. Sistema encerra fluxo |

### Fluxo alternativo - Passo 5: Conteúdo não é aprovado.
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 5. Apurador reprova a solicitação | |
| 6. Apurador envia a reprovação do conteúdo para o sistema | |
| | 7. Sistema não disponibiliza o conteúdo no RNWN |
| | 8. Sistema encerra fluxo |