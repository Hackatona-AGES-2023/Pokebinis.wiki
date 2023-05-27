## Arquitetura do Sistema

# Descrição
Esta seção irá abordar a arquitetura selecionada para o Backend e Frontend, além dos dados relativos ao deploy.

## Frontend

# Tecnologia
Para o FrontEnd, a equipe decidiu utilizar React pelo meior conhecimento da equipe, juntamente com o TypeScript, que permitiu uma melhor organização do código. 

# Deploy

## Frontend

# Tecnologia
Para o FrontEnd, a equipe decidiu utilizar React pelo meior conhecimento da equipe, juntamente com o TypeScript, que permitiu uma melhor organização do código. Para aprimorar o design do aplicativo, foi utilizado Sass.

# Bilbiotecas
Axis: Utilizado para realizar as requisições com o Backend
ReactQuery: Utilizado para otimizar as requisições.

# Deploy
Utilizamos o serviço do Amplify da AWS para realizar o deploy automatico da branch master para produção, no qual é realizado o provisionamento da infraestrutura, o build da aplicação e disponibilização para os usuários

## Backend

# Tecnologia
Para o Backend, a equipe decidiu utilizar Python juntamente com o framework Flask para contruir uma API REST,que integra as requisições da API da OPENAI, ao frontend.

# Bilbiotecas
FlaskRestX: facilita a construção de REST API;
SQLAlchemy: definição de esquemas de SQL e realização de operações no Banco de Dados (BD);
Alembic: realizações de migrações no BD;
OpenAI: para integração com a API da OPENAI;
Zappa: realizar deploy serverless da aplicação.

# Deploy
Utilizamos o serviço do Lambda da AWS para disponibilizar o backend serverless.

## Git
O desenvolvimento nos repositórios de frontend e backend seguiu o abaixo:

Uma branch `master` com o código atualmente em produção.
Uma branch `develop` com o código em desenvolvimento, com funcionalidades finalizadas mas ainda em fase de testes para validação. Esta sempre será a branch mais atualizada;


