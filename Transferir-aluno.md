### NOME
Transferir alunos

### DESCRIÇÃO
Transferir aluno que já foi enturmado

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES
Cadastrar aluno
Cadastrar disciplinas
Cadastrar turmas
Enturmação

### FLUXO PRINCIPAL
1. Usuário acessa a tela de cadastro de turmas após a validação de suas informações no sistema previamente cadastrados conforme RN2
2. O sistema mostra as turmas disponíveis para o ano letivo
3. O usuário seleciona a nova turma na qual o aluno será transferido
5. O sistema mostra as informações referente a nova turma (código da classe, quantidade máxima de alunos, quantidade de alunos enturmados e professor regente)
6. O usuário confirma as informações e caso a quantidade máxima de alunos não tenha sido atingida, o botão perde a classe disable e o usuário vai em incluir aluno 
7. Aparecerá a tela com todos os alunos enturmados e uma barra de busca respondendo as entradas referente ao nome completo ou cpf do aluno
8. O usuário após a busca seleciona o aluno, verifica seus dados e confirma a adição com uma confirmação num modal.
9. Caso não seja o aluno buscado, o usuário clica num x na barra de busca para limpar e digita novamente a informação de busca.
10. O sistema valida a adição do aluno na nova classe de acordo com as regras: RN2
11. Após a transferência o sistema cancela automaticamente os boletos lançados em aberto não vencidos
12. Abre uma janela questionando se o usuário deseja criar todos os boletos do ano para o aluno, caso não, informa a opção de poder fazer isso posteriormente. Se aceitar, irá para a tela do financeiro, se não, será retornado para a tela de cadastro de turmas. 

### ESTRUTURA DE DADOS
** Transferência **
1. Código da classe
2. Quantidade máxima de alunos
3. Quantidade de alunos enturmados
4. Professor regente

### REGRAS DE NEGÓCIO
***(RN1)*** Validação de duplicata de transferência
- O aluno não poderá ter aberto mais de um processo de transferência por vez.

***(RN2)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador. 

