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
| 1. Apurador busca no RNWN as solicitações pendentes | |
| | 2. Sistema mostra que existem solicitações pendentes |
| 3. Apurador escolhe e acessa uma solicitação | |
| | 4. Sistema exibe os dados da solicitação escolhida |
| 5. Apurador faz a análise da solicitação | |
| 6. Apurador aprova a solicitação | |
| 7. Apurador envia aprovação para o sistema | |
| | 8. Sistema registra que a solicitação foi aprovada pelo apurador|
| | 0. Sistema disponibiliza o conteúdo para o usuário visualizar no RNWN |
| | 10. Sistema notifica que o conteúdo foi disponibilizado com sucesso |
| | 11. Sistema encerra fluxo |

### Fluxo alternativo - Passo 1: Apurador busca no RNWN solicitações concluídas.
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 1. Apurador busca no RNWN solicitações concluídas| |
| 2. Apurador escolhe e acessa uma solicitação | |
| | 3. Sistema mostra solicitação concluída escolhida |
| | 4. Sistema encerra fluxo |

### Fluxo alternativo - Passo 2: Não há solicitações.
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| | 2. Sistema mostra que não existem solicitações pendentes |
| | 3. Sistema encerra fluxo |

### Fluxo alternativo - Passo 6: Conteúdo não é aprovado.
| **Ações do ator** | **Ações do sistema** |
| ------------- | ------------- |
| 6. Apurador reprova a solicitação | |
| 7. Apurador envia reprovação para o sistema | |
| | 8. Sistema registra que a solicitação foi reprovada pelo apurador|
| | 9. Sistema não disponibiliza o conteúdo no RNWN |
| | 10.Sistema notifica que o conteúdo não foi disponibilizado com sucesso |
| | 11. Sistema encerra fluxo |