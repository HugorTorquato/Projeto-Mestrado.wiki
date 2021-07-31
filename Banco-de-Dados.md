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

## Procedimento Para criar tabela

### Definição da Tabela

Em cada simulação as tabelas anteriores vão ser deletadas e criadas novamente. Essa lógica foi feita para não causar problemas de memoria já que a aplicação funciona em ambiente local.

O processo de definição da tabela ocorre no arquivo DB_Rede.py, na função Refresh_Or_Create_Tables. Em um primero momento é definido o nome da tabela, nesse caso (GD), depois é feita uma consulta no banco de dados para saber se a mesma já existe ou não. Caso não, uma nova tabela com o nome escolhido será criada e a definição das colunas segue o modelo apresentado. Caso exista, o código irá apenas limpar os dados que estão contidos na tabela e iniciar a próxima simulação. 

**Importante lembrar que este procedimento acontece apeas quando a simulação é iniciada**

`    DB = 'GD'
    if len(pd.read_sql(
            'SELECT TABLE_NAME '
            'FROM INFORMATION_SCHEMA.TABLES '
            'WHERE TABLE_NAME = \'' + DB + '\'', engine)) == 0:
        print('Create')
        GD = sql.Table(str(DB), metadata,
                       sql.Column('Nome_ID', sql.Integer, primary_key=True),
                       sql.Column('Simulation', None, sql.ForeignKey('General.Simulation')),
                       sql.Column('Name', sql.String),
                       sql.Column('Bus', sql.String),
                       sql.Column('kW', sql.Float),#sql.DECIMAL(12, 6)
                       sql.Column('kva``r', sql.Float),
                       sql.Column('Phases', sql.String),
                       sql.Column('LoadShape', sql.String) #sql.ForeignKey('LoadShape.Name')
                        )
    else:
        engine.execute('DBCC CHECKIDENT(\'' + DB + '\', RESEED, 0)') # Redefine a PK para começar do zero novamente
        engine.execute('DELETE FROM ' + str(DB))`

### Estrutura para definição, coleta e transferência dos dados

Fazer ap rimeira definição do dataframe local para armazenar os dados. Criar no arquivo Definitions.py e adicionar as colunas que vão ser utilizadas na tabela do sql. A observação é que não necessita adicionar a coluna da primary key, ela é adicionada automaticamente pelo SQL.

De preferência no arquivo DB_Rede, Criar uma função com nome "Save_\<TABLE\>_Data" e adicionar a lógica armazenamento dos dados no DF_\<TABLE\>, que é armazenado local.

Para mandar os dados para o SQL, basta acrescentar o comando .to_sql no dataframe e adiconar as devidas configurações como pode ser observado na função Save_Data no arquivo DB_Rede.py

### Diagrama do Banco de Dados 
https://app.diagrams.net/#G1YkNXAov_OSIrA1XemrWqc4aEcvHIn4R6

