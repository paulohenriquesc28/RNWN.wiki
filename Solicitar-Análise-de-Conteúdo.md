## Solicitar Análise de Conteúdo
Nome: Luiz Gabriel Profirio Mendes <br>
TIA: 42082293

### Caso de Uso Solicitar Análise de Conteúdo - Visão Pesquisador

| Identificador | UC001 |
| ------------- | ------------- |
| Nome | Solicitar análise de conteúdo |
| Atores | Pesquisador (principal) |
| Sumário | Permite que o pesquisador solicite uma análise de conteúdos através da plataforma RNWN |
| Complexidade | Alto |
| Pré condições  | O pesquisador deve estar logado e credenciado na plataforma |
| Pós condições  | Solicitação de análise gerada |
| Pontos de inclusão | Não há  |
| Pontos de extensão | Não há |

| Ações do ator | Ações do sistema |
| ------------- | ---------------- |
|  | 1. O sistema solicita que o pesquisador anexe os arquivos que deseja enviar. |
| 2. O pesquisador anexa os arquivos a serem enviados. |  |
|  | 3. O sistema valida o tipo dos arquivos anexados. |
| 4. O pesquisador envia os arquivos. |  |
|  | 5. O sistema recebe os arquivos. |
|  | 6. O sistema encaminha os arquivos para o apurador. |


### Fluxo alternativo - Passo 3: tipo dos arquivos inválido.
| Ações do ator | Ações do sistema |
| ------------- | ---------------- |
|  | 4. O sistema informa que o tipo de arquivo anexado é inválido. |
|  | 5. O sistema pede que o usuário anexe arquivos com tipos válidos e exibe os tipos possíveis. |
|  | 6. O fluxo retorna para o passo 2 do fluxo principal. |