# Caderno-JS wiki

## 1 Tutorial - como exibir data em documento html. vale ressaltar que a duas formas de exibir data em documento html ,sendo uma criando uma função Javascript no próprio código html e a outra é criando um arquivo js (script.js) para fazer o código javascript por lá 

1. criar um arquivo index.html

2. adicionar as tgs iniciais do html ou escrever html:5 se preferir 

exemplo:





`<!DOCTYPE html>`





`<html lang="en">`





`<head>`





`<meta charset="UTF-8">`





`<meta http-equiv="X-UA-Compatible" content="IE=edge">`





`<meta name="viewport" content="width=device-width, initial-scale=1.0">`





`<title>Document</title>`





`</head>`





`<body>`





    
`</body>`





`</html> `


3.Criar um botão no html e uma paragrafo com Id especificado
exemplo:
`<body>`





`<button type="button" id="time">texto do botão</button> `
      



`<p id="demo">Texto do paragrafo</p>`




`</body>`

4.adicionar função onclick(Ao clicar) ao botão para assim que o usuário clique no botão exibir a data 
Exemplo:




`<body>`
    



`<button type="button"onclick="document.getElementById('demo').innerHTML = Date()">texto do botão</button>`
  
     



`<p id="demo">Texto do paragrafo</p> `




`</body>`

Nesse código o javascript esta sendo adicionado diretamente no código html, sendo que nele quando clicarmos no botão o texto do praragrafo com id igual a demo será alterado para a data e hora exata exibida no navegador.

### Outro método 
1. criar um arquivo index.html

2. adicionar as tgs iniciais do html ou escrever html:5 se preferir 

exemplo:
`<!DOCTYPE html>`





`<html lang="en">`





`<head>`





`<meta charset="UTF-8">`





`<meta http-equiv="X-UA-Compatible" content="IE=edge">`





`<meta name="viewport" content="width=device-width, initial-scale=1.0">`





`<title>Document</title>`





`</head>`





`<body>`





    
`</body>`





`</html> `

3.Criar um botão no html e uma paragrafo com Id especificado
exemplo:
`<body>`





`<button type="button" id="time" onclick="time()">texto do botão</button> `
      



`<p id="demo">Texto do paragrafo</p>`




`</body>`

4. Criar um arquivo script.js e likar o arquivo no código html
exemplo:



`<body>`



`<script src="java.js"></script>`



`</body>`

5.criar uma função javascript 
exemplo:



`function time() {`



`}`

Nesse exemplo criamos uma função vazia a qual deve ter seu conteúdo especificado entre as chaves no código

6.criar uma função que exiba a data ao clicar no botão
exemplo:



`function time() {`



`document.getElementById("new").innerHTML = Date();`




`}`

Essa função tem o mesmo efeito da anterior mudando o fato de o código ser menor e  ele estar presente em um arquivo separado. 

7.agora falta apenas linkara função com o botão no codigo html
exemplo:



`<body>`



`<button type="button" onclick="time()">clique para exibir data atual</button>`



     

`</body>`
