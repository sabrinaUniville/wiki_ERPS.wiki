### NOME
Cadastro de alunos

### DESCRIÇÃO
Efetuar cadastro de alunos no sistema

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES

### FLUXO PRINCIPAL
1. Usuário acessa a tela de cadastro de alunos após a validação de suas informações no sistema previamente cadastrados conforme RN5
2. O sistema mostra os alunos cadastrados
3. O usuário seleciona a opção incluir aluno
4. O sistema exibe a tela de cadastro de alunos com os seguintes campos (nome, idade, sexo, nome do responsável, endereço, histórico escolar, curso e turno)
5. O usuário preenche os campos e confirma a inscrição no botão de salvar
6. O sistema valida as informações enviadas de acordo com as regras: RN1, RN2, RN3 e RN4
7. O sistema envia a mensagem de sucesso (Aluno cadastrado com sucesso) ou fracasso (As informações preenchidas não são válidas, tente novamente)

### ESTRUTURA DE DADOS
** ALUNO **
1. Nome
2. Idade
3. Sexo
4. Nome do responsável
5. Endereço
6. Histórico escolar
7. Curso
8. Turno


### REGRAS DE NEGÓCIO
***(RN1)*** Validar o nome do aluno
- O sistema não deve permitir o cadastro de alunos com nomes iguais

***(RN2)*** Validar a duplicidade de alunos no mesmo ano
- O sistema deve permitir somente um cadastro de aluno por ano

***(RN3)*** Validar a turma do aluno de acordo com seu histórico escolar
- O sistema deve permitir o cadastro de alunos em cursos que tenham o requisito de formação na qual correspondem em seu histórico escolar.

***(RN4)*** Cada aluno teve ter pelo menos um responsável
- Ao cadastrar o aluno deve ter preenchido pelo menos um responsável (de tipo qualquer) para finalizar o cadastro.

***(RN5)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador.
