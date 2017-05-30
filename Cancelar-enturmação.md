### NOME
Cancelamento de enturmação de alunos

### DESCRIÇÃO
Cancelar enturmação de alunos

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES

### FLUXO PRINCIPAL
1. Usuário acessa a tela de cadastro de turmas
2. O sistema mostra as turmas disponíveis para o ano letivo
3. O usuário seleciona a turma 
4. O sistema mostra as informações referente a turma (classe, ano letivo, quantidade de alunos cadastrados, capacidade máxima da classe e professor regente)
4. O usuário vai na opção alunos enturmados
5. Aparecerá a tela com todos os alunos enturmados e uma barra de busca respondendo as opções de nome completo ou cpf do aluno
6. O usuário após a busca seleciona o aluno e verifica seus dados
7. O usuário volta a busca, caso não seja o aluno buscado ou o seleciona e clica na opção mudar de turma
8. O sistema valida as informações enviadas de acordo com as regras: RN1 
9. Após o cancelamento da enturmação o usuário cancela os boletos antigos
10. Em seguida, é feita uma nova enturmação

### ESTRUTURA DE DADOS
** Turma **
1. Classe
2. Ano letivo
3. Quantidade de alunos cadastrados
4. Capacidade máxima da classe

### REGRAS DE NEGÓCIO
***(RN1)*** Validação de cancelamento de enturmação
- O aluno não poderá cancelar a enturmação em um curso mais de uma vez em um ano letivo.
