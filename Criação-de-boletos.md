### NOME
Criação de boletos

### DESCRIÇÃO
Criar boletos mensais para alunos caso já não tenham sido criados no momento da enturmação do aluno

### ATORES
1. Funcionários do departamento financeiro

### PRÉ-CONDIÇÕES
Cadastro de curso
Cadastro de disciplina
Cadastro de turma
Cadastro de aluno

### FLUXO PRINCIPAL
1. Usuário acessa a tela de controle financeiro após a validação de suas informações no sistema previamente cadastrados conforme RN4
2. O sistema mostra 3 abas, uma de boletos em aberto, boletos baixados e boletos vencidos
3. O usuário seleciona a opção de lançar boleto
4. O exibe os campos para ser preenchidos: nome do responsável/aluno, valor, abatimentos, data de vencimento, a data de criação será colocada automaticamente, caso o aluno seja bolsista, deverá ser preenchido o valor da bolsa em abatimentos. O ultimo campo referente ao financeiro seria observações, no qual tem escrita livre limitada em 300 caracteres sem ter elementos especiais. Há também um campo no qual informa se quer enviar por e-mail para o responsável, se sim, deverá ser preenchido o campo de e-mail do responsável/aluno, que receberá como anexo o boleto a um corpo de e-mail.
5. O usuário preenche os campos e confirma o lançamento do boleto 
6. O sistema valida as informações enviadas de acordo com as regras: RN1, RN2, RH3 e RH4 
7. O sistema envia a mensagem de sucesso (Aluno cadastrado com sucesso) ou fracasso (As informações preenchidas não são válidas, tente novamente)

### ESTRUTURA DE DADOS
** ALUNO **
1. Nome do responsável
2. Valor
3. Abatimentos
4. Data de vencimento
5. Observações

### REGRAS DE NEGÓCIO
***(RN1)*** Validar o nome do responsável
- O responsável cadastrado no boleto deve ser o mesmo que o cadastrado como responsável financeiro do aluno, caso o aluno seja maior de idade, seu nome contará como responsável.

***(RN2)*** Validar o valor de abatimentos para bolsistas
- caso o aluno seja bolsista, o valor de abatimentos deverá ser igual ou digitado, sendo conferido com as informações do cadastro do aluno.

***(RN3)*** Validar número e tipo de caracteres no campo observação
- O campo observação do boleto deve ter no máximo 300 caracteres não especiais.

***(RN4)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador. 


