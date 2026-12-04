# Validação da integração Gojo–Cyrus

Este teste controlado verifica o fluxo de encaminhamento de uma tarefa de
documentação pelo Linear até a abertura de um pull request no GitHub. A issue
THE-92 reúne as evidências da execução.

## Encaminhamento e execução

O Gojo registra na issue o escopo, o repositório de destino e os critérios de
aceite, e delega a execução ao Cyrus. Antes de editar, o Cyrus confirma os
destinos de leitura e push do Git, a revisão publicada da branch `main` e a
ausência do arquivo nessa base e no checkout. A confirmação na sessão nativa do
Linear identifica os destinos sem incluir credenciais.

O Cyrus prepara a alteração na branch da tarefa, verifica o diff e publica o
commit em um pull request vinculado à issue, com destino à `main`.

## Evidências e revisão

O Cyrus devolve na sessão nativa do Linear a branch, os SHAs da base e do commit
no topo do PR, o link do PR, o intervalo do diff e os resultados das verificações.
O retorno registra também o estado do check **Qualidade** no commit que o PR
apresenta para revisão. A issue guarda esses resultados e eventuais impedimentos.

O pull request fica aberto para revisão independente. O check de CI e a revisão
são etapas distintas. Com ambas concluídas, a decisão e a execução do merge
cabem a uma pessoa.
