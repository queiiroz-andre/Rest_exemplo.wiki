Welcome to the Rest_exemplo wiki!


Este código tem por objetivo simular requisições para entendimento das requisições do protocolo HTTP

**** Sugestão de Usabilidade ****
Recomendo o uso do Postman para realizar as requisições através da url:
http://localhost:5000/users

**** METODO GET ****
http://localhost:5000/users com o programa em execução deverá retornar vazio []

**** METODO POST ****
http://localhost:5000/users 
Incluir o Json no seguinte formato:
{
    "cpf": "789.654.321.00",
    "id": 1,
    "name": "Andre Queiroz",
    "phone": "(11) 987654321"
}

**** METODO DELETE ****
O campo que contem todos os dados do registro é o "id" que por sua vez é o responsável pela exclusão de dados
http://localhost:5000/users/"id" - substituir o id pelo id correspondente ao que deve ser excluído 
ex.:http://localhost:5000/users/3



