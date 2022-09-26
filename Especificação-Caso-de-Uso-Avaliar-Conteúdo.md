## Avaliar Conteúdo
Nome: Ana Clara Melo Senne <br>
TIA: 32145101

### Caso de Uso Avaliar Conteúdo - Visão Usuário

| Identificador | UC003 |
| ------------- | ------------- |
| Nome | Avaliar Conteúdo |
| Atores | Usuário (principal) |
| Sumário | Permite que o usuário vote sobre a qualidade do conteúdo e comente sobre ele. |
| Complexidade | Baixa |
| Pré condições  | O usuário deve estar logado na plataforma e é necessário existir conteúdo dispovível |
| Pós condições  | Avaliação gerada |
| Pontos de inclusão | Não há  |
| Pontos de extensão | Não há |

| Ações do ator | Ações do sistema |
| ------------- | ------------- |
| - | 1. O Sistema disponibiliza o conteúdo. |
| 2. O Usuário lê o conteúdo. | - |
| 3. O Usuário vota, na seção de votação da página, sobre a qualidade do conteúdo e descreve um comentário sobre a avaliação.  | - |
| - | 4. O sistema valida se houve inserção de dados. |
| 5. O Usuário submete a avaliação no Sistema. | - |
| - | 6. O Sistema recebe a avaliação do Usuário. |
| - | 7. O Sistema encaminha a avaliação para o Pesquisador. |

### Fluxo alternativo - Passo 4: não preencheu a votação e/ou o comentário.
| Ações do ator | Ações do sistema |
| ------------- | ------------- |
| - | 5. O Sistema informa que é necessário preencher os dois campos para que a avaliação seja enviada. |
| - | 6. O Sistema pede para o Usuário preencher todos os campos. |
| - | 7. O fluxo retorna para o passo 3 do fluxo principal.  |