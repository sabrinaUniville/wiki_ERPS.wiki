### NOME
Cadastro de responsáveis

### DESCRIÇÃO
Efetuar cadastro de responsáveis no sistema

### ATORES
Secretaria

### PRÉ-CONDIÇÕES
Cadastro de alunos

### FLUXO PRINCIPAL
1. Usuário acessa a tela de cadastro de responsáveis após a validação de suas informações no sistema previamente cadastrados conforme RN1
2. O sistema mostra os responsáveis de alunos cadastrados
3. O usuário seleciona a opção incluir responsável 
4. O sistema exibe a tela de cadastro de responsáveis com os seguintes campos (nome completo, CPF, RG, data de nascimento, nacionalidade, endereço, telefone, e-mail, tipo do responsável - acadêmico ou - financeiro.
5. O usuário preenche os campos e confirma a inscrição no botão de salvar
6. O sistema valida as informações enviadas de acordo com as regras: RN2 e RN3 
7. O sistema envia a mensagem de sucesso (Novo cadastro de responsável executado com sucesso) ou fracasso (As informações preenchidas não são válidas, tente novamente)

### ESTRUTURA DE DADOS
** TURMA **
1 Nome completo
2 CPF
3 RG
4 Data de nascimento
5 Nacionalidade
6 Endereço
7 Telefone 
8 E-mail
9 Tipo do responsável

### REGRAS DE NEGÓCIO
***(RN1)*** Validar o CPF do responsável
- O sistema não deve permitir o cadastro de pessoas com CPFs duplicados

***(RN2)*** Validar nome do aluno informado
- Todo responsável deve estar atrelado a um aluno previamente cadastrado no sistema.

***(RN3)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador. 
