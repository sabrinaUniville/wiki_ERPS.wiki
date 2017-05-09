### NOME
Cadastro de alunos

### DESCRIÇÃO
Efetuar cadastro de alunos no sistema

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES
1. Cadastrar nome
2. Cadastrar idade
3. Cadastrar Sexo
4. Cadastrar nome do responsável
5. Cadastrar endereço
6. Cadastrar histórico escolar 
7. Cadastrar curso
8. Cadastrar turno

### FLUXO PRINCIPAL
1. Usuário acessa a tela de cadastro de alunos
2. O sistema mostra os alunos cadastrados
3. O usuário seleciona a opção incluir aluno
4. O sistema exibe a tela de cadastro de alunos com os seguintes campos (nome, idade, sexo, nome do responsável, endereço, histórico escolar, curso e turno)
5. O usuário preenche os campos e confirma a inscrição no botão de salvar
6. O sistema valida as informações enviadas de acordo com as regras: RN1, RN2 e RN3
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
