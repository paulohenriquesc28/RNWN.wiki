<h1>Diagrama de Classe de Domínio</h1>
<h2>Identificando as Classes a partir dos Casos de Uso</h2>
<p>A partir dos Casos de Uso, identificamos os seguintes substantivos que representarão as nossas classes:</p>
<ul>
    <li>Pesquisador</li>
    <li>Solicitação</li>
    <li>Conteúdo</li>
    <li>Apurador</li>
    <li>Usuário</li>
    <li>Avaliação</li>
</ul>
<hr>

<h2>Dicionário</h2>

<h3>Pesquisador</h3>
<p>A classe 'Pesquisador' representa o ator 'pesquisador' do caso de uso.</p>
<table>
    <tr>
        <th>Atributo</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td>nome</td>
        <td>O nome do pesquisador</td>
    </tr>
</table>

<h3>Solicitação</h3>
<p>A classe 'Solicitação' representa a solicitação de análise de conteúdo que é enviada pelo pesquisador para o apurador.</p>
<table>
    <tr>
        <th>Atributo</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td>status</td>
        <td>O status de uma solicitação representa as fases do processo de apuração de um conteúdo. O status pode ser 'aprovado', 'recusado', ou 'em análise'.</td>
    </tr>
</table>

<h3>Conteúdo</h3>
<p>A classe 'Conteúdo'</p>
<table>
    <tr>
        <th>Atributo</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td>titulo</td>
        <td>O titulo de um conteúdo</td>
    </tr>
    <tr>
        <td>descricao</td>
        <td>A descrição de um conteúdo</td>
    </tr>
    <tr>
        <td>arquivos</td>
        <td>Os arquivos que estão anexados ao conteúdo</td>
    </tr>
</table>

<h3>Apurador</h3>
<p>A classe 'Apurador' representa o ator 'apurador' do caso de uso.</p>
<table>
    <tr>
        <th>Atributo</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td>nome</td>
        <td>O nome do apurador</td>
    </tr>
</table>

<h3>Usuário</h3>
<p>A classe 'Usuário' representa o ator 'usuário' do caso de uso.</p>
<table>
    <tr>
        <th>Atributo</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td>nome</td>
        <td>O nome do usuário</td>
    </tr>
</table>

<h3>Avaliação</h3>
<p>A classe 'Avaliação' representa as avaliações dos usuários em relação aos conteúdos disponíveis na plataforma.</p>
<table>
    <tr>
        <th>Atributo</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td>nota</td>
        <td>A nota dada por um usuário</td>
    </tr>
    <tr>
        <td>comentario</td>
        <td>Os comentários feitos por um usuário em relação a uma avaliação</td>
    </tr>
</table>