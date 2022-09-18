<p>Nessa seção, temos o detalhamento da construção do Diagrama de Caso de Uso.</p>

<hr>

<h2>Construção do Diagrama de Caso de Uso</h2>

<hr>

<h3>Atores</h3>
<p>Para a elaboração do Diagrama de Caso de Uso, temos os seguintes atores:</p>
<ul>
    <li>Pesquisador</li>
    <li>Sistema</li>
    <li>Apurador</li>
    <li>Usuário</li>
</ul>

<hr>

<h3>Processos dos Atores</h3>
<ul>
    <li>Pesquisador</li>
    <ul>
        <li>Solicitar análise de conteúdo</li>
        <li>Visualizar solicitações</li>
        <li>Visualizar avaliações</li>
        <li>Responder avaliação</li>
    </ul>
    <li>Sistema</li>
    <ul>
        <li>Encaminhar solicitação</li>
        <li>Encaminhar resposta da solicitação</li>
        <li>Encaminhar avaliação de conteúdo</li>
        <li>Encaminhar resposta de avaliação</li>
    </ul>
    <li>Apurador</li>
    <ul>
        <li>Visualizar solicitações</li>
        <li>Aprovar solicitação</li>
        <li>Reprovar solicitação</li>
    </ul>
    <li>Usuário</li>
    <ul>
        <li>Avaliar conteúdo</li>
    </ul>
</ul>

<hr>

<h3>Dicionário de Dados</h3>
<p>No Dicionário de Dados abaixo, temos uma descrição resumida dos Atores e de seus Casos de Uso.</p>

<h4>Atores</h4>
<table role="table">
    <thead>
        <tr>
            <th co>Ator</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Pesquisador</td>
            <td>Responsável por enviar conteúdos para análise, mantê-los atualizados e responder avaliações dos Usuários.</td>
        </tr>
        <tr>
            <td>Sistema</td>
            <td>Responsável por intermediar todos os processos entre os Atores.</td>
        </tr>
        <tr>
            <td>Apurador</td>
            <td>Responsável por analisar o conteúdo recebido e aprová-lo ou recusá-lo. Além disso, atualiza o status das solicitações de análise.</td>
        </tr>
        <tr>
            <td>Usuário</td>
            <td>Consumirá todo o conteúdo aprovado na plataforma e é capaz de avaliar os conteúdos.</td>
        </tr>
    </tbody>
</table>

<h4>Casos de Uso</h4>
<table>
    <thead>
        <tr>
            <th>Caso de Uso</th>
            <th>Ator</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Solicitar análise de conteúdo</td>
            <td>Pesquisador</td>
            <td>O pesquisador irá enviar um conteúdo para análise. Ele irá preencher uma solicitação, que será enviada para o Sistema e, posteriormente, encaminhada para um Apurador realizar a análise.</td>
        </tr>
        <tr>
            <td>Visualizar solicitações</td>
            <td>Pesquisador</td>
            <td>O pesquisador poderá visualizar todas as solicitações que ele já realizou, bem como status de cada uma. O status pode ser 'aprovado', 'recusado', ou 'em análise'.</td>
        </tr>
        <tr>
            <td>Visualizar avaliações</td>
            <td>Pesquisador</td>
            <td>O pesquisador poderá visualizar todas as avaliações que os usuários fizeram em relação ao conteúdo dele.</td>
        </tr>
        <tr>
            <td>Responder avaliação</td>
            <td>Pesquisador</td>
            <td>O pesquisador poderá responder a qualquer avaliação feita por algum usuário.</td>
        </tr>
        <tr>
            <td>Encaminhar solicitação</td>
            <td>Sistema</td>
            <td>O Sistema recebe a solicitação do Pesquisador e encaminha para o Apurador.</td>
        </tr>
        <tr>
            <td>Encaminhar resposta da solicitação</td>
            <td>Sistema</td>
            <td>O Sistema recebe a resposta da avaliação do Apurador e encaminha para o Pesquisador.</td>
        </tr>
        <tr>
            <td>Encaminhar avaliação de conteúdo</td>
            <td>Sistema</td>
            <td>O Sistema recebe a avaliação do Usuário e encaminha para o Pesquisador.</td>
        </tr>
        <tr>
            <td>Encaminhar resposta de avaliação</td>
            <td>Sistema</td>
            <td>O Sistema recebe a resposta do Pesquisador e encaminha para o Usuário.</td>
        </tr>
        <tr>
            <td>Visualizar solicitações</td>
            <td>Apurador</td>
            <td>O Apurador visualiza todas as solicitações que recebeu do Sistema.</td>
        </tr>
        <tr>
            <td>Aprovar solicitação</td>
            <td>Apurador</td>
            <td>Após analisar o conteúdo da solicitação, o Apurador aprova a solicitação.</td>
        </tr>
        <tr>
            <td>Reprovar solicitação</td>
            <td>Apurador</td>
            <td>Após analisar o conteúdo da solicitação, o Apurador reprova a solicitação.</td>
        </tr>
        <tr>
            <td>Avaliar conteúdo</td>
            <td>Usuário</td>
            <td>O usuário lê um conteúdo disponibilizado na plataforma e pode avaliá-lo, dando uma nota de 0 a 5 estrelas e adicionando um comentário. A avaliação será enviada ao Sistema e, posteriormente, encaminhada para o Pesquisador.</td>
        </tr>
    </tbody>
</table>

<hr>

<h3>Diagrama de Caso de Uso</h3>
<img src="https://github.com/paulohenriquesc28/RNWN/blob/main/img/diagramaCasoDeUso.jpg?raw=true" title="Diagrama de Caso de Uso" alt="O Diagrama de Caso de Uso do projeto.">

<hr>