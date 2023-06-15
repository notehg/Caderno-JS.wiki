##  Tutorial - Como utilizar javascript para alterar uma imagem no html. vale ressaltar que a duas formas de alterar uma imagem em documento html ,sendo uma criando uma função Javascript no próprio código html e a outra é criando um arquivo js (script.js) para fazer o código javascript por lá 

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




3. Adicionar uma imagem no código html 
Exemplo:




`<body>`




`<img id="myImage" src="img/led-of.png">`





`</body>`




4.Criar dois botão no html .Sendo que um servira para trocar a imagem e um para retorna-la ao formato original
exemplo:
`<body>`





`<button type="button" id="alter">texto do botão</button> `




      
`<button type="button" id="volt">texto do botão</button> `





`</body>`





5.Adicionar a função aos botões para alterar as imagens
Exemplo:





`<button type="button" id="alter" onclick="on()">Acenda a luz</button><br>`





`<button type="button" id="volt" onclick="of()">Apague a luz</button>`
 




**Outra forma de fazer isso:**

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




3. Adicionar uma imagem no código html 
Exemplo:




`<body>`




`<img id="myImage" src="img/led-of.png">`





`</body>`




4.Criar dois botão no html .Sendo que um servira para trocar a imagem e um para retorna-la ao formato original
exemplo:
`<body>`





`<button type="button" id="alter">texto do botão</button> `




      
`<button type="button" id="volt">texto do botão</button> `





`</body>`





5. Criar um arquivo script.js e likar o arquivo no código html
exemplo:



`<body>`



`<script src="java.js"></script>`



`</body>`

6.criar duas funções javascript uma para cada botão
exemplo:



`function on() {`



`}`



`function of() {`



`}`



7. criar uma função que mude a imagem e outra que volte ela ao normal
Exemplo:




`function on (){`




    `document.getElementById('myImage').src='img/led-on.png'`




`}`




`function of(){`



    `document.getElementById('myImage').src='img/led-of.png'`



`}`



8.agora falta apenas linkara as funções com o botão no codigo html
exemplo:




`<body>`





`<button type="button" id="m" onclick="on()">Acenda a luz</button>`




`<button type="button" id="b" onclick="of()">Apague a luz</button>`



`</body>`


