# Despois de instalado o SQL Power e o PgAdmin, agora vamos para parte prática.
## Começamos com a modelagem dos dados no Sql Power
![figura 06](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/06.png)
### Agora temos as 5 tabelas principais de um DW, 4 dimensões e 1 tabela fato
### Os dados que povoam as tabelas dimensões vem de um banco relacional criado no PgAdmin chamado Venda, segue abaixo os dados do banco venda que irá alimentar o DW.

Tabela andamento_cobranca

![figura 07](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/07.png)

Tabela contrato

![figura 8](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/08.png)

Tabela devedores

![figura 09](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/09.png)

Tabela pagamento

![figura 10](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/10.png)

Tabela transacao

![figura 11](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/11.png)

### Logo após é somente criar as tabelas dimensões e fato da modelagem citada no inicio deste post, e alimenta-las com as informações vindas do banco relacional.
### Sendo as Ferramentas principais usadas o SQL Power e PgAdmin com Banco de Dados PostgreSQL.