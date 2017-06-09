### NOME
Cadastro de professores

### DESCRIÇÃO
Efetuar cadastro de professores no sistema

### ATORES
Secretaria

### PRÉ-CONDIÇÕES

### FLUXO PRINCIPAL
1. Usuário acessa a tela de cadastro de professores após a validação de suas informações no sistema previamente cadastrados conforme RN1
2. O sistema mostra os professores cadastrados
3. O usuário seleciona a opção incluir professor
4. O sistema exibe a tela de cadastro de professor com os seguintes campos (nome completo, CPF, RG data de nascimento, nacionalidade, escolaridade, formação extra curricular, histórico profissional, endereço, telefone, e-mail e data de contratação.
5. O usuário preenche os campos e confirma a inscrição no botão de salvar
6. O sistema valida as informações enviadas de acordo com as regras: RN2, RN3 e RN4
7. O sistema envia a mensagem de sucesso (Novo cadastro de professor executado com sucesso) ou fracasso (As informações preenchidas não são válidas, tente novamente)

### ESTRUTURA DE DADOS
** Professores **
1. Nome completo
2. CPF
3. RG
4. Data de nascimento
5. Nacionalidade
6. Escolaridade
7. Formação extra curricular 
8. Histórico profissional
9. Endereço
10. Telefone
11. E-mail 
12. Data de contratação

### REGRAS DE NEGÓCIO
***(RN1)*** Validar o CPF do professor
- O sistema não deve permitir o cadastro de pessoas com CPFs duplicados

***(RN2)*** Validar a duplicidade de curso/ano/disciplina
- O sistema não deve permitir que o mesmo professor esteja cadastrado em aulas que conflitam os horários

***(RN3)*** Validar as matérias de acordo com a sua especialidade
- O sistema deve permitir somente o cadastro de professores para matérias no qual tenha formação

***(RN4)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador. 
