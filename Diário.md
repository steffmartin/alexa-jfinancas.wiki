# 01/01/2024 - Antes do início do projeto
* Já existia uma instalação do jFinanças Pessoal 2015 e diversos anos de registros criados na aplicação
* O jFinanças é uma aplicação totalmente local e não recebe mais suporte ou atualizações

# 02/01/2024 - Ideia e desafios
* Desenvolver uma skill para Alexa que responda inicialmente questões como:
  * Alexa, qual o saldo da minha conta?
  * Alexa, tenho contas para pagar?
  * Alexa, tenho valores a receber?
* Desafios:
  * Como criar uma skill para a Alexa?
  * Como acessar o banco de dados do jFinanças e filtrar informações relevantes?
  * Como disponibilizar essas informações na AWS, para ser utilizada pela Alexa?

# 03/01/2024 - Acessando o banco de dados do jFinanças
* O jFinanças usa um banco de dados Firebird embarcado (embedded)
* Foi necessário instalar o servidor Firebird 2.5
* O arquivo do banco de dados se encontra na pasta `C:\Users\<username>\AppData\Local\Cenize\jFinanças Pessoal 2015`
* Utilizando o DBeaver foi possível conectar ao banco de dados
* Criação das consultas para saldos, contas a receber, contas a pagar, transferências programadas