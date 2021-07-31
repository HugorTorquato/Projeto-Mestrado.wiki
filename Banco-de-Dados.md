# Definição do banco de dados utilizado para o projeto

## Considerações iniciais
O banco de dados do sistema será utilizado para concentrar e armazenar os dados em cada vez que o sistema for compilado. Ou seja, para cada compilação os dados antigos serão deletados e novos ocuparão seu lugar. Caso em algum momento queira salvar o resultado de alguma simulação basta fazer o .bak do banco que ficará salvo e as informações poderão ser usadas futuramente sem a necessidade de compilar o código novamente.


## Configurações para funcionar

### Instalação do SQL + Tutorial
https://www.youtube.com/watch?v=rX2I7OjLqWE&ab_channel=DevAprender

### Liberação de porta no firewall
https://www.secullum.com.br/pt/canal-cliente/perguntas/572#:~:text=Para%20abrir%20a%20configura%C3%A7%C3%B5es%20do,acima%20e%20configure%20a%20libera%C3%A7%C3%A3o.

### Acesso SQL
Configurar o usuário SA e permitir o acesso por ele

## Fonte para utilização do sqlalchemy
https://docs.sqlalchemy.org/en/14/core/tutorial.html

## Chart do banco
https://lucid.app/lucidchart/2aa8dd99-5fb1-4d2c-bfd6-c8558ab9d506/edit?beaconFlowId=789AE337E0FE35AF&page=0_0#


# Implementação

## Engine de conexão
Essa engine é usada para todo tipo de comunicação entre o python e o DB. A definição é feito conforme o comando seguinte.

`engine = sql.create_engine( 'mssql+pyodbc://LAPTOP-5R3FI4O0\SQLEXPRESS/DB_Rede_3?driver=ODBC Driver 17 for SQL Server').connect()`

Importante mencionar que tem de ser feita a liberação da porta que será utilizada no firewall do computador, no caso para a porta 1433. Permitir o acesso pelo Pycharm, IDE utilizada. Configurar o usuário no SQL, no caso foi escolhido o SA.

##Procedimento Para criar tabela
