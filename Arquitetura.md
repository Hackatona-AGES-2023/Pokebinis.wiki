## Arquitetura do Sistema

# Descrição
Esta seção irá abordar a arquitetura selecionada para o Backend e Frontend, além dos dados relativos ao deploy.

# Sumário


[Arquitetura do Sistema](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#arquitetura-do-sistema)

[Descrição](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#descri%C3%A7%C3%A3o)
[Sumário](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#sum%C3%A1rio)

[GitFlow](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#gitflow)

[Instalação do Git](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#instala%C3%A7%C3%A3o-do-git)
[Git Branching Model](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#git-branching-model)
[Padrões de Commit](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#padr%C3%B5es-de-commit)
[Code Review](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#code-review)
[Git Hands On](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#git-hands-on)


[Arquitetura Geral da Aplicação](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#arquitetura-geral-da-aplica%C3%A7%C3%A3o)

[Deploy](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#deploy)

[Recipes API](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#recipes-api)
[Diagrama de Deploy](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#diagrama-de-deploy)



[Backend](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#backend)

[Definições de Tecnologias](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#back-end-def-tec)
[Módulos do Sistema](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#back-end-mods-sis)
[Diagrama de Fluxo](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#diagrama-de-fluxo)



[Frontend](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#frontend)

[Definições de Tecnologias](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#front-end-def-tec)
[Módulos do Sistema](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#front-end-mods-sis)
[Diagramas de Componentes](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#diagramas-de-componentes)
[Diagrama do Sistema](https://github.com/Hackatona-AGES-2023/Pokebinis/wiki/_new#diagrama-do-sistema)






## GitFlow
Nas seções abaixo será ensinado a instalação do Git em sua máquina de acordo com seu sistema operacional. Também, iremos discorrer a respeito do Gitflow adotado para o projeto e seu fluxo de desenvolvimento.

## Instalação do Git

# Download
Faça o download e instale o Git a partir deste [link](https://git-scm.com/downloads), selecionando seu sistema operacional.
Ao final da instalação, abra o Git Bash (caso esteja usando Windows) ou um terminal, e digite git –version. Ao retornar a versão do Git, significa que a instalação foi bem sucedida.

Nota: Usuários de Linux e Mac já possuem o Git nativamente. Para verificar, abra um terminal e digite git –version. Caso retorne a versão do Git, significa que o mesmo está devidamente instalado em sua máquina.


## Configuração Git e GitLab
Abaixo será ensinado algumas configurações iniciais do Git.

# Configurações Iniciais
Caso esteja utilizando o Git pela primeira vez, rode os comandos abaixo para configurar, respectivamente, seu nome e seu email. Substitua os valores entre aspas pelos seus dados.

git config --global user.name "YOUR_FULL_NAME"



git config --global user.email "YOUR_EMAIL"




## Git Branching Model
Utilizaremos o [modelo de gestão de branches tradicional](https://nvie.com/posts/a-successful-git-branching-model/), realizando algumas adaptações baseadas no Trunked Based Development. As alterações que faremos são:

Não utilizaremos branches de hotfix/*, visto que na AGES não há situações onde um ajuste do produto entregue será integrado antes do final da sprint corrente;
Integração da branch de release/* com a branch de develop/*, com o propósito de unificar suas funcionalidades;
Substituição da branch de feature por um modelo voltado a tarefa, reduzindo seu ciclo de vida e seu número de commits. Esta branch será deletada após o merge.

O desenvolvimento nos repositórios frontend e backend deverá seguir o fluxo descrito abaixo:

Uma branch master com o código atualmente em produção;
Uma branch develop com o código em desenvolvimento, com funcionalidades finalizadas mas ainda em fase de testes para validação. Esta sempre será a branch mais atualizada;
*feature branches para tasks relacionadas às user stories a serem desenvolvidas. Uma branch de task deve ser nomeada com o número único da task, seguida da breve descrição da task (por exemplo, feature/t01-login ou feature/t05-dropdown-list-login);
Quando uma feature é finalizada, um PR da branch feature/ relacionada é aberto com destino à branch develop.

O código da develop é integrado com a master ao final da sprint, após validação dos stakeholders do que foi desenvolvido.
Dessa forma, o fluxo usual de trabalho é o seguinte:

Antes de iniciar o desenvolvimento de uma task, fazer checkout para a branch develop e pegar as últimas atualizações (pull);
Criar uma branch para a task com o ID da task (feature/tXX-YYYYY);
"Enviar" a branch para o remoto (git push -u origin feature/tXX-YYYYY);
Desenvolver, commitar mudanças e atualizar o remoto (push);
Voltar para o item 4 até finalizar a task;
Abrir um PR com destino à branch develop;
Mover o card da task no Trello para a lista Code Review e avisar no Discord (canal #code-review) que a task está pronta para review;


## Padrões de Commit
Quando realizar um commit, tente manter o seguinte padrão nas mensagens:

Título: número da task e breve descrição da mudança.;
Se preciso, adicione um descrição mais longa da mudança, do porquê ela se faz necessária ou do porquê foi feito dessa forma; essa descrição longa deve estar separada do título por uma linha em branco;
Se mais de uma pessoa participou das mudanças do commit: indique a co-autoria conforme exemplo abaixo, também separada por uma linha em branco da descrição longa (o Git precisa de um formato bem específico nessa parte, com uma pessoa por linha; não é preciso adicionar uma linha para a pessoa que está fazendo o commit, porque o Git já pega isso automaticamente).

Exemplo de mensagem de commit e descrição:

#01: Desenvolvimento da tela de login

Criada tela de login e definida rotas, a construção do componente de seleção do perfil não faz parte dessa task.

Co-authored-by: Marcos Silva <marcos.silva@example.com>



## Code Review
Após o desenvolvimento de uma task, um pull/merge request (PR) deve ser aberto com destino à branch develop do repositório relativo à task. Todos os PRs são revisados por pelo menos dois AGES III, que se responsabilizam por garantir a qualidade do que foi desenvolvido e que os artefatos e estruturas se adequem aos padrões definidos neste documento.
Os AGES III se comprometem a revisar os PRs o mais rápido possível, garantindo que PRs abertos até dois dias antes de uma entrega serão integrados (se cumprirem todas as regras do code review).

## Git Hands On
Esta seção é dedicada ao teste da configuração do seu ambiente, bem como a prática do Gitflow do projeto. O hands on consiste em atualizar o README do repositório da Wiki com o seu nome e seu nível AGES, além de, ao final, submeter seu primeiro Pull Request.

# Passo 1: Clonar o repositório da Wiki
Efetue o clone do repositorio da Wiki via HTTPS e abra o projeto com um editor de texto. Link: https://tools.ages.pucrs.br/ficai-4.0/ficai-4.0-wiki

# Passo 2: Criando uma branch nova
A partir da branch main, crie uma nova branch seguindo o comando abaixo:

git checkout -b seuPrimeiroNome-handson



# Passo 3: Editando o README.md
Abra o arquivo README.md e atualize a tabela de membros com seu nome e seu nível AGES.

# Passo 4: Commit em suas mudanças
Efetue o commit das suas mudanças rodando os comandos abaixo

git add .
git commit -m “Add my name to the table”



# Passo 5: Submetendo um pull request
Após efetuar o commit, rode o comando abaixo para enviar suas modificações para o repositório remoto:

git push origin seuPrimeiroNome-handson



Nota: Provavelmente, ao efetuar o push, o GitLab irá requisitar suas credenciais.

Após efetuar, vá no painel do GitLab, procure pelo repositório Ficai-4.0 Wiki e, no menu lateral procure por Merge Request. Na opção “Select source branch” selecione a branch que você criou e clique em “Compare branches and continue”.
Dentro do merge request, mantenha as informações padrão, porém, na opção Reviewer, marque um dos AGES III para fazer a revisão. Após isso, clique em “Create merge request” e aguarde a aprovação.
Com este fluxo completo e bem sucedido, significa que seu ambiente está devidamente configurado para utilizar os repositórios do FICAI 4.0.