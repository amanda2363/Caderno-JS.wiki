## Tutorial Criando "Olá Mundo" Js
Cruie uma pasta nova no gerenciador de arquivos
Abra o VS Code e coloque sua pasta recem criada la
crie um novo arquivo dentro do VS com o nome "index.html"
digite htnl e escolha a opcao html 5
Aps isso cole o codigo do W3school:
<h2>Meu primeiro JavaScript Data e Hora!</h2>

`<button type="button" onclick="ola()"> Aperte meu botão.</button>`

<p id="ola">...</p>

# depois crie uma nova pasta "script.js" e adicione o seguinte codigo:
function ola(){ document.getElementById('ola').innerHTML = "Ola Mundo"; }

apos isso link o script.js ao index.html com o codigo:
` <script src="script.js"></script>`