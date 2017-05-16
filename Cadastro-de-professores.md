NOME
Cadastro de professores

DESCRIÇÃO
Efetuar cadastro de professores no sistema

ATORES
Secretaria

PRÉ-CONDIÇÕES
FLUXO PRINCIPAL

    Usuário acessa a tela de cadastro de turmas
    O sistema mostra os professores cadastrados
    O usuário seleciona a opção incluir professor
    O sistema exibe a tela de cadastro de professor com os seguintes campos (nome completo, CPF, RG data de nascimento, nacionalidade, escolaridade, formação extra curricular, histórico profissional, endereço, telefone, e-mail e data de contratação.
    O usuário preenche os campos e confirma a inscrição no botão de salvar
    O sistema valida as informações enviadas de acordo com as regras: RN1 e RN2
    O sistema envia a mensagem de sucesso (Novo cadastro de professor executado com sucesso) ou fracasso (As informações preenchidas não são válidas, tente novamente)

ESTRUTURA DE DADOS

** TURMA **

    Nome completo
    CPF
    RG
    Data de nascimento
    Nacionalidade
    Escolaridade
    Formação extra curricular 
    Histórico profissional
    Endereço
    Telefone
    E-mail 
    Data de contratação

REGRAS DE NEGÓCIO

(RN1) Validar o CPF do professor

    O sistema não deve permitir o cadastro de pessoas com CPFs duplicados

(RN2) Validar a duplicidade de curso/ano/disciplina

    O sistema não deve permitir que o mesmo professor esteja cadastrado em aulas que conflitam os horários

(RN3) Validar as matérias de acordo com a sua especialidade

    O sistema deve permitir somente o cadastro de professores para matérias no qual tenha formação