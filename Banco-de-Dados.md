# Definição do banco de dados utilizado para o projeto

## Considerações iniciais
O banco de dados do sistema será utilizado para concentrar e armazenar os dados em cada vez que o sistema for compilado. Ou seja, para cada compilação os dados antigos serão deletados e novos ocuparão seu lugar. Caso em algum momento queira salvar o resultado de alguma simulação basta fazer o .bak do banco que ficará salvo e as informações poderão ser usadas futuramente sem a necessidade de compilar o código novamente.


## Configurações para funcionar

### Liberação de porta no firewall
https://www.secullum.com.br/pt/canal-cliente/perguntas/572#:~:text=Para%20abrir%20a%20configura%C3%A7%C3%B5es%20do,acima%20e%20configure%20a%20libera%C3%A7%C3%A3o.

### Acesso SQL
Configurar o usuário SA e permitir o acesso por ele

## Fonte para utilização do sqlalchemy
https://docs.sqlalchemy.org/en/14/core/tutorial.html


# Implementação
