### NOME
Consultar avaliação agendada

### DESCRIÇÃO
Consultar as avaliações agendadas pelos professores

### ATORES
1. Professor
2. Aluno

### PRÉ-CONDIÇÕES
Cadastro de disciplinas
Cadastro de turmas
Cadastro de curso
Cadastro de alunos
Cadastro de professores

### FLUXO PRINCIPAL
1. O professor acessa a tela de avaliações após a validação de suas informações no sistema previamente cadastrados conforme RN3
2. O sistema mostra 2 abas, avaliações feitas e avaliações agendadas
3. O usuário seleciona um filtro para ultimas 10 avaliações, próximas 10 avaliações, verificar avaliações dentre 2 datas ou busca pelo nome da avaliação. O filtro deverá obedecer a regra de negócio RN1.
4. O sistema faz a busca e retorna os resultados, para ver maiores informações o professor pode clicar no nome da avaliação.
5. Na tela de mais detalhes são apresentadas todas as informações, com a opção de editar ou excluir (caso a avaliação ainda não tenha ocorrido, conforme regra RN2.)
6. Após a verificação, o professor pode voltar para tela principal das disciplinas em voltar ou se deslogar do sistema.

### FLUXO ALTERNATIVO
1. O aluno acessa a tela de avaliações após a validação de suas informações no sistema previamente cadastrados
2. O sistema mostra 2 abas, avaliações feitas e avaliações agendadas
3. O usuário seleciona um filtro para ultimas 10 avaliações, próximas 10 avaliações, verificar avaliações dentre 2 datas ou busca pelo nome da avaliação. O filtro deverá obedecer a regra de negócio RN1.
4. O sistema faz a busca e retorna os resultados, para ver maiores informações o professor pode clicar no nome da avaliação.
5. Na tela de mais detalhes são apresentadas todas as informações daquela avaliação.
6. Após a verificação, o professor pode voltar para tela principal das disciplinas em voltar ou se deslogar do sistema.

### ESTRUTURA DE DADOS
** CONSULTA DE AVALIAÇÃO **
1. Nome da avaliação
2. Data e hora de ocorrência da avaliação
3. Professor que agendou 
4. Matéria correspondente

### REGRAS DE NEGÓCIO
***(RN1)*** Filtragem de avaliações
- O filtro direcionado entre o período de duas datas, a data de início deve ser menor que a data fim.

***(RN2)*** Gerenciamento de ações perante ocorrência
- Os professores poderão excluir ou editar as informações de uma avaliação somente até 24 horas antes de sua data de agendamento. 

***(RN3)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador. 


