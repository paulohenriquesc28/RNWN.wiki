## Avaliar solicitação de conteúdo
Nome: Paulo Henrique Sousa Camargo <br>
TIA: 32138121

### Caso de Uso Avaliar solicitação de conteúdo - Visão Apurador:

| **Identificador** | **UC002** |
| ------------- | ------------- |
| Nome | Avaliar solicitação |
| Atores | Apurador (Principal) |
| Sumário | Validação da solicitação feita pelo pesquisador no RNWN |
| Complexidade | Alta |
| Pré condições | Ter uma solicitação pendente |
| Pós condições | Enviar veredito da solicitação para o sistema |
| Pontos de inclusão | Não há  |
| Pontos de extensão | Não há |


### Fluxo principal
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 1. Apurador acessa o RNWN | |
| 2. Apurador busca no RNWN as solicitações pendentes | |
| | 3. Sistema mostra que existem solicitações pendentes |
| 4. Apurador escolhe e acessa uma solicitação | |
| | 5. Sistema exibe os dados da solicitação escolhida |
| 6. Apurador faz a análise da solicitação | |
| 7. Apurador aprova a solicitação | |
| 8. Apurador envia aprovação para o sistema | |
| | 9. Sistema registra que a solicitação foi aprovada pelo apurador|
| | 10. Sistema disponibiliza o conteúdo para o usuário visualizar no RNWN |
| | 11. Sistema notifica que o conteúdo foi disponibilizado com sucesso |
| | 12. Sistema encerra fluxo |

### Fluxo alternativo - Passo 2: Apurador busca no RNWN solicitações concluídas.
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 2. Apurador busca no RNWN solicitações concluídas| |
| 3. Apurador escolhe e acessa uma solicitação | |
| | 4. Sistema mostra solicitação concluída escolhida |
| | 5. Sistema encerra fluxo |

### Fluxo alternativo - Passo 3: Não há solicitações.
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| | 3. Sistema mostra que não existem solicitações pendentes |
| | 4. Sistema encerra fluxo |

### Fluxo alternativo - Passo 7: Conteúdo não é aprovado.
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 7. Apurador reprova a solicitação | |
| 8. Apurador envia reprovação para o sistema | |
| | 9. Sistema registra que a solicitação foi reprovada pelo apurador|
| | 10. Sistema não disponibiliza o conteúdo no RNWN |
| | 11.Sistema notifica que o conteúdo não foi disponibilizado com sucesso |
| | 12. Sistema encerra fluxo |