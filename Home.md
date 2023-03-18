Welcome to the Rest_exemplo wiki!


Este código tem por objetivo simular requisições REST para entendimento do protocolo HTTP

**** Sugestão de Usabilidade ****
Recomendo o uso do Postman para realizar as requisições através da url:
http://localhost:5000/users

**** MÉTODO GET ****
http://localhost:5000/users com o programa em execução deverá retornar vazio []

**** MÉTODO POST ****
http://localhost:5000/users 
Incluir o Json no seguinte formato:
{
    "cpf": "789.654.321.00",
    "id": 1,
    "name": "Andre Queiroz",
    "phone": "(11) 987654321"
}

**** MÉTODO DELETE ****
O campo que contem todos os dados do registro é o "id" que por sua vez é o responsável pela exclusão de dados
http://localhost:5000/users/"id" - substituir o id pelo id correspondente ao que deve ser excluído 
ex.:http://localhost:5000/users/3

Com base nas requisições podemos notar  no terminal quais requisições estão sendo feitas 

Algumas dicas referente aos códigos apresentados:

https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Status





