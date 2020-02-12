# Tutorial Ferramenta DataWareHouse para Sistemas de Apoio a Decisão

### Iremos usar a ferramenta SQL Power Architect, para modelagem do dw.

[Clique aqui para baixar a ferramenta!](http://www.bestofbi.com/page/architect_download_os)
### Baixe a versão Community Edition, comforme imagem abaixo.
![Figura 01: Download](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/01.png)
### A ferramenta pode ser instalada no Mac, Windows e Sistemas Unix, portanto escolha sua opção conforme seu sistema operacional, neste exemplo iremos usar o instalador para Windows.
![Figura 02](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/02.png)
### Após realização do download abra o arquivo.
Lembrando que é necessário ter o java instalado em sua máquina para seguir com a instalação, com isso escolha o abrir o arquivo com o Java.

![Figura 03](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/03.png)

### A instalação é bastante simples, basta dá next e aceitar o termo, continuando até finalizar.

![figura 04](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/04.png)

### Pronto! agora já podemos modelar nosso DW, a outra ferramenta que usaremos é o PgAdmin e banco de dados PostgreSql.
[Clique aqui para baixar o PgAdmin](https://www.pgadmin.org/download/)

### O PgAdmin também pode ser instalado em diversos sistemas operacionais, basta escolher e baixar.

![Figura 05](https://github.com/ivissonijs/Tutoria-Ferramenta-DataWarehouse/blob/master/05.png)

### O processo para instalação do pgAdmin no windows é bastante simples e semelhante ao SQL Power.

# Parte Prática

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
