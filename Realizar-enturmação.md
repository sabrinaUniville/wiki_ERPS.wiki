### NOME
Realizar enturmação de alunos

### DESCRIÇÃO
Efetuar enturmação de alunos

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES

### FLUXO PRINCIPAL
1. Usuário acessa a tela de cadastro de turmas após a validação de suas informações no sistema previamente cadastrados conforme RN1
2. O sistema mostra as turmas disponíveis para o ano letivo
3. O usuário seleciona a turma 
4. O sistema mostra as informações referente a turma (classe, ano letivo, quantidade de alunos cadastrados, capacidade máxima da classe e professor regente)
4. O usuário vai na opção adicionar aluno
5. Aparecerá a tela com todos os alunos cadastrados e uma barra de busca podendo informar o nome completo ou cpf do aluno
6. O usuário após a busca seleciona o aluno e clica no botão salvar
7. O sistema valida as informações enviadas de acordo com as regras: RN2, RN3, RN4, RN5, RN6 e RN7 
8. Após a enturmação, o usuário pode criar as mensalidades a serem pagas pelo responsável/aluno o ano todo (opcional), ou gera isso mensalmente.
8. O aluno/responsável informa se deseja imprimir o carnê ou se deseja receber por e-mail.

### ESTRUTURA DE DADOS
** Turma **
1. Classe
2. Ano letivo
3. Quantidade de alunos cadastrados
4. Capacidade máxima da classe

### REGRAS DE NEGÓCIO
***(RN1)*** Validação entre aluno e turma
- O sistema não deve permitir o cadastro de alunos com nomes iguais na mesma sala

***(RN2)*** Validação entre aluno e histórico escolar
- O sistema não deve permitir a enturmação de alunos em anos discrepantes com seu histórico escolar, não podendo frequentar anos já feitos ou anos muitos avançados, ou fazer o curso no qual já está formado.

***(RN3)*** Validação entre aluno e todas as classes
- O sistema não deve permitir a enturmação de alunos em mais de uma classe durante um ano letivo

***(RN4)*** Validação de alunos e capacidade máxima da sala
- O sistema não deve permitir o cadastro de alunos em turmas que já atingiram a sua capacidade máxima

***(RN5)*** Validação de alunos e pendências financeiras
- O sistema não deve permitir a enturmação de alunos com pendências financeiras com a instituição

***(RN6)*** Validação de cancelamento
- O aluno não poderá ser enturmado no mesmo ano letivo na classe na qual ele pediu cancelamento.

***(RN7)*** Validar dados digitados na tela de acesso
- O login e senha do usuário deve bater com dados pré cadastrados no sistema pelo administrador. 



