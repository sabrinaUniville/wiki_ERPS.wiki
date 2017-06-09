### NOME
Cadastro de turmas

### DESCRIÇÃO
Efetuar cadastro de turmas no sistema

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES

### FLUXO PRINCIPAL
1. Usuário acessa a tela de cadastro de turmas após a validação de suas informações no sistema previamente cadastrados conforme RN1
2. O sistema mostra as turmas cadastradas
3. O usuário seleciona a opção incluir nova turma
4. O sistema exibe a tela de cadastro de turmas com os seguintes campos (nome da turma, turno, curso, ano disciplina, professor regente)
5. O usuário preenche os campos e confirma a inscrição no botão de salvar
6. O sistema valida as informações enviadas de acordo com as regras: RN2, RN3 e RN4
7. O sistema envia a mensagem de sucesso (Turma cadastrada com sucesso) ou fracasso (As informações preenchidas não são válidas, tente novamente)

### ESTRUTURA DE DADOS
** TURMA **
1. Nome
2. Turno
3. Curso
4. Disciplina
5. Professor regente

### REGRAS DE NEGÓCIO
***(RN1)*** Validar o nome da turma
- O sistema não deve permitir o cadastro de turma com nomes iguais

***(RN2)*** Validar a duplicidade de curso/ano/disciplina
- O sistema deve permitir o cadastro de uma única turma por ano para disciplina e curso

***(RN3)*** Validar as matérias de acordo com o ano do curso da turma
- O sistema deve permitir o cadastro de disciplinas de acordo com o curso e ano deste, com base nas normativas do MEC.

***(RN4)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador. 

