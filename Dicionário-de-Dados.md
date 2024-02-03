> O dicionário de dados é utilizado para sistemas que utilizam armazenamento permanente. Como este não é o caso deste projeto, abaixo segue um exemplo de como ele poderia ser desenvolvido.

# Base de dados

A base de dados do sistema deve possuir o nome DBExemplo. Ela deve estar contida no SQL Server 2022 Express Edition, podendo ser executada tanto nativamente quanto em um container no Docker. A conexão com o banco de dados deve ser feita utilizando o usuário `admin` e a senha `S3nH@£0®t3`, conectando sempre na porta `1433`.

# Tabelas

A seguir são descritas as tabelas a serem modeladas no banco de dados.

## Usuário

Tabela referente a um usuário do sistema. 

|Nome|Tipo|Anulável|Mapeada|Atributos Especiais|Restrições|Descrição|
|--|--|--|--|--|--|--|
|Id|Int|Não|Sim|PK, Identity(1,1)|-|Chave identificadora do usuário|
|Nome|Varchar(40)|Não|Sim|-|Mínimo 5 caracteres, máximo 40 caracteres|Nome do usuário|
|Login|Varchar(20)|Não|Sim|-|Mínimo 8 caracteres, máximo 20 caracteres|Nome do login do usuário, utilizado para entrar no sistema|
|Senha|Char(64)|Não|Sim|-|-|*Hash* da senha do usuário|
|Situação|Char(1)|Não|Sim|-|A - Ativo, I - Inativo|Indica a situação do usuário|
