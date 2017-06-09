### NOME
Agendar avaliações

### DESCRIÇÃO
Efetuar o agendamento de avaliações

### ATORES
1. Professor

### PRÉ-CONDIÇÕES
Cadastro de disciplinas
Cadastro de turmas
Cadastro de curso
Cadastro de alunos
Cadastro de professores

### FLUXO PRINCIPAL
1. Usuário acessa a tela de avaliações após a validação de suas informações no sistema previamente cadastrados conforme RN1
2. O sistema mostra 2 abas, avaliações feitas e avaliações agendadas
3. O usuário seleciona a opção criar nova avaliação
4. O sistema exibe os campos do agendamento de avaliações para serem preenchidos: nome da avaliação, data e hora de lançamento (preenchido automaticamente), data e hora da avaliação, peso da nota, turma, tempo de início e fim da avaliação e questões da avaliação.
5. O usuário preenche os campos e confirma a criação da nova avaliação.
6. O sistema valida as informações enviadas de acordo com as regras: RN2, RN3, RN4, RN5, RN6 e RN7.
7. O sistema envia a mensagem de sucesso (avaliação cadastrada com sucesso) ou fracasso (As informações preenchidas não são válidas, tente novamente)

### ESTRUTURA DE DADOS
** AVALIAÇÃO **
1. Nome da avaliação
2. Data e hora da avaliação
3. Peso da nota
4. Turma
5. Tempo do inicio e fim da avaliação

### REGRAS DE NEGÓCIO
***(RN1)*** Validar data e hora 
- O sistema não deve permitir que a data e hora para a avaliação sejam anteriores ao dia de criação da avaliação. Também não deve haver avaliações em feriados nacionais, pontos facultativos e finais de semana, os horários das avaliações devem respeitar os horários das aulas.

***(RN2)*** Validar a duplicidade de questões
- O sistema não deve permitir a criação de questões duplicadas

***(RN3)*** Validar a turma que participará da avaliação
- O sistema não deve permitir cadastros de avaliação sem turmas ou com turmas não existentes.

***(RN4)*** Validar a quantidade de alunos na turma
- Não devem ser criadas avaliações para turmas com a quantidade 0 de alunos.

***(RN5)*** Validar tempo de início e fim da avaliação
- A avaliação não deve ter menos de 30 minutos de duração e no máximo 4 horas aula.

***(RN6)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador. 

***(RN7)*** Validar avaliações concorrentes
- Não deve ser cadastrados avaliações em mesmo horário para a mesma matéria.
