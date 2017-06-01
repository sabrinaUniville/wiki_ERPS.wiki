### NOME
Criação de boletos

### DESCRIÇÃO
Criar boletos mensais para alunos caso já não tenham sido criados no momento da enturmação do aluno

### ATORES
1. Funcionários do departamento financeiro

### PRÉ-CONDIÇÕES

### FLUXO PRINCIPAL
1. Usuário acessa a tela de controle financeiro
2. O sistema mostra 3 abas, uma de boletos em aberto, boletos baixados e boletos vencidos
3. O usuário seleciona a opção de lançar boleto
4. O exibe os campos para ser preenchidos: nome do responsável, valor, abatimentos, data de vencimento e observações, também há um campo no qual informa se quer enviar por e-mail para o responsável, se sim, deverá ser preenchido o campo de e-mail do responsável
5. O usuário preenche os campos e confirma o lançamento do boleto 
6. O sistema valida as informações enviadas de acordo com as regras: RN1, RN2 e RN3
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
- O responsável cadastrado no boleto deve ser o mesmo que o cadastrado como responsável financeiro do aluno.