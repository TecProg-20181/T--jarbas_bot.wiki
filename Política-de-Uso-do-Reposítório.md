
## Politica de uso do repositório

### Política de Branches  

#### *master*

A branch *master* é a branch de produção, onde fica a versão mais estável do projeto. Novas funcionalidades devem ser adicionadas a *master* por meio de *pull request*.

As branchs de desenvolvimento de tarefas serão criadas com a nomenclatura padrão `nome_da_tarefa/o_que_esta_sendo_feito`. Por exemplo, para criação da branch de tafera **Refatorar código do método verificar nome**, o nome será: `refatorar_código/verificar_nome`.


### Política de Merges e Pull Requests

#### Pull Requests
Após terminada a tarefa na branch de tarefa criada, pode-se efetuar *pull request* para a branch *master*.
No conteúdo do pull request deve haver uma descrição clara do que foi feito.

#### Merges para *master*
Os merges para *master* deverão ser feitos quando a tarefa estiverem de acordo com os seguintes aspectos:  
- Tarefa ou refatoração concluída;
- Revisão de código/tarefa por algum outro membro da equipe.

Para fazer um merge para *master* os passos a serem seguidos são:  

- `git checkout master`;
- `git pull origin master`;
- `git checkout branch_de_trabalho`;
- `git checkout branch_de_trabalho`;
- `git merge master`;
- `git push origin branch_de_trabalho`;
- Abrir pull request via interface GitHub;
- Aguardar Code Review


#### Code Review
O code review deve ser feito por um ou mais membros da equipe que não participaram das modificações.
Após pelo menos uma aprovação de Code Review poderá ser aceito;

Para aceitar o PullRequest, deve-se usar a opção *merge* no Github.

