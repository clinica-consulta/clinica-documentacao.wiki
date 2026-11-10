# Guia do administrador

Este guia mostra como a gestão da clínica configura e acompanha o sistema: usuários, médicos, especialidades, convênios, horários, valor da consulta e indicadores.

Na API, o administrador tem as mesmas permissões da recepção sobre consultas, pacientes e horários, e algumas tarefas exclusivas: **excluir médicos**, **cadastrar usuários internos**, **especialidades** e **convênios**. Na interface, a área da administração é voltada à configuração e aos indicadores; o dia a dia das consultas (agenda, confirmações, fila de espera) fica na [área da recepção](Guia-da-Recepcao).

---

## Sumário

1. [Menu da administração](#1-menu-da-administração)
2. [Visão geral e relatórios](#2-visão-geral-e-relatórios)
3. [Usuários e permissões](#3-usuários-e-permissões)
4. [Médicos](#4-médicos)
5. [Especialidades](#5-especialidades)
6. [Agendas e horários](#6-agendas-e-horários)
7. [Configurações da clínica](#7-configurações-da-clínica)
8. [Convênios e cobertura](#8-convênios-e-cobertura)
9. [Antecedência do lembrete](#9-antecedência-do-lembrete)
10. [Notificações](#10-notificações)
11. [Primeira configuração da clínica (roteiro)](#11-primeira-configuração-da-clínica-roteiro)

---

## 1. Menu da administração

| Menu | Para que serve |
|---|---|
| **Visão geral** | Indicadores da clínica, relatório e planilhas |
| **Usuários** | Acessos da equipe interna e lista geral de usuários |
| **Médicos** | Cadastro, edição, reativação e exclusão de médicos |
| **Especialidades** (só no computador) | Catálogo de especialidades |
| **Agendas e horários** (no celular, **Agendas**) | Expediente semanal dos médicos e bloqueios |
| **Configurações** (no celular, **Ajustes**) | Dados da clínica, valor da consulta, convênios e antecedência do lembrete |

O sino abre as **Notificações** da administração.

## 2. Visão geral e relatórios

A **Visão geral** mostra os indicadores da clínica, calculados pela API:

| Indicador | O que mostra |
|---|---|
| Consultas | Total de consultas registradas |
| Hoje | Consultas marcadas para o dia |
| Realizadas e faltas | Quantas consultas aconteceram e quantas tiveram falta |
| Canceladas | Quantas foram canceladas |
| Presença | Porcentagem de realizadas entre realizadas e faltas |
| Pendentes de confirmação | Consultas futuras ainda sem resposta do paciente |
| Pacientes ativos | Cadastros ativos |
| Últimos 7 dias | Movimento de consultas por dia |
| Ocupação | Para cada médico ativo, consultas marcadas nos próximos 7 dias em relação aos horários do expediente |

**Relatórios e planilhas:**

1. Clique em **Relatório completo** (ou **Ver relatório analítico completo**) para ver o relatório da clínica.
2. Clique em **Baixar planilha de consultas** para baixar todas as consultas.
3. Clique em **Baixar registro de alterações** (ou **Exportar Log**) para baixar o histórico de alterações.

As planilhas saem em formato CSV, prontas para abrir no Excel.

## 3. Usuários e permissões

A tela **Usuários** lista todas as contas: recepção, administradores, médicos e pacientes. Use a busca ("Buscar nome ou e-mail...") e o filtro de perfil (**Todos**, **Recepção**, **Médico**, **Administrador**, **Paciente**).

**Cadastrar alguém da equipe interna:**

1. Clique em **Novo usuário**.
2. Preencha **Nome completo**, **E-mail** e **Perfil de acesso** (Recepção ou Administrador).
3. Clique em **Cadastrar usuário**. O acesso é criado com a senha padrão da clínica; oriente a pessoa a trocá-la em **Minha conta**.

**Outras ações:**

- **Editar**: muda os dados de um usuário interno.
- **Desativar** / **Ativar**: bloqueia ou libera o acesso de um usuário interno. Quem está desativado não consegue entrar.
- Para pacientes ativos, a ação é **Excluir**, que apaga o paciente de vez (ver abaixo). Pacientes inativos podem ser reativados.

Médicos são cadastrados na tela **Médicos**, não em Usuários.

**Excluir um paciente:**

1. Clique em **Excluir** na linha do paciente.
2. Leia o aviso: serão apagados o cadastro, o login e as consultas, inclusive as já pagas. **Não dá para desfazer.**
3. Clique em **Sim, excluir de vez**.

## 4. Médicos

**Cadastrar:**

1. Abra **Médicos** e clique em **Novo médico**.
2. Preencha **Nome completo**, **Especialidade**, **CRM**, **Telefone** e **E-mail**.
3. Clique em **Cadastrar médico**. O sistema cria também o acesso do médico, com a senha padrão da clínica.
4. Depois, ajuste o expediente em **Agendas e horários**.

**Editar ou reativar:** use **Editar dados** e, para médicos inativos, **Reativar**.

**Excluir (só o administrador):**

1. Clique em **Excluir** no cartão do médico.
2. Leia o aviso: serão apagados o cadastro, o login, os bloqueios de agenda e todas as consultas dele, **inclusive as já pagas**. Não dá para desfazer.
3. Clique em **Excluir médico**.

> Antes de excluir, confira o número de "consultas registradas" no cartão do médico. A exclusão também apaga as notificações e as listas de espera ligadas a ele.

## 5. Especialidades

1. Abra **Especialidades**.
2. Clique em **Nova especialidade**, digite o **Nome da especialidade** e clique em **Cadastrar especialidade**.
3. Use **Editar** para mudar o nome.
4. Use **Desativar** para tirar a especialidade do agendamento. O histórico de consultas e os médicos vinculados continuam guardados. **Ativar** traz de volta.

## 6. Agendas e horários

**Expediente semanal:**

1. Abra **Agendas e horários** e escolha o **Médico**.
2. Em **Horários da semana**, ative os dias de atendimento e defina **Início** e **Fim**.
3. O sistema divide o expediente em horários de 30 minutos. O fim precisa ser depois do início.

**Bloqueios (férias, congressos, folgas):**

1. Clique em **Bloquear período**.
2. Informe o **Médico**, a **Data inicial**, a **Data final**, a **Hora inicial**, a **Hora final** e o **Motivo**.
3. Clique em **Bloquear**. Nenhuma consulta poderá ser agendada nesse intervalo.
4. Para desfazer, use **Remover** em **Bloqueios registrados**.

Em **Dia da agenda centralizada**, você vê as consultas de um dia escolhido.

> Os pedidos de bloqueio e de ajuste de grade feitos pelos médicos ("Solicitar Bloqueio" e "Falar com Administração") chegam nas notificações da administração.

## 7. Configurações da clínica

1. Abra **Configurações**.
2. Em **Dados da clínica**, preencha **Nome da clínica**, **CNPJ**, **Telefone** e **E-mail**. Esses dados aparecem no site (Suporte, Central de Ajuda) e no cabeçalho e no rodapé dos e-mails.
3. Em **Valor da consulta particular (R$)**, informe quanto o paciente particular paga.
4. Clique em **Salvar alterações**. Aparece "Configurações salvas".

> O valor vale para as **próximas cobranças**. Cada cobrança guarda o valor do momento em que foi gerada.

## 8. Convênios e cobertura

1. Em **Configurações** > **Convênios e cobertura**, clique em **+** (**Adicionar convênio**).
2. Digite o **Nome do convênio** (por exemplo, Unimed).
3. Marque as **Especialidades cobertas**. Sem nenhuma marcada, o convênio cobre todas.
4. Clique em **Cadastrar convênio** (ou **Salvar alterações** ao editar).

O convênio **Particular** é para quem paga a consulta. Pacientes com outros convênios precisam da carteirinha completa (número, plano e validade) para agendar.

> Se um convênio for desativado, os pacientes dele não conseguem agendar até atualizar o cadastro.

## 9. Antecedência do lembrete

Em **Configurações** > **Lembretes e equipe**, escolha a **Antecedência do lembrete**: 1, 2, 3, 6, 12, 24 ou 48 horas. O padrão é 24 horas.

É com essa antecedência que o paciente recebe o aviso "Sua consulta está chegando" (ou "Sua consulta é hoje"). Veja [Comunicação com o paciente](Comunicacao-com-o-Paciente).

O mesmo quadro mostra a **Equipe interna com acesso a preferências**. A recepção também pode mudar a antecedência, pela tela Configurações dela.

## 10. Notificações

A administração recebe, entre outros:

- "Horário liberado" (cancelamentos);
- "Pagamento recebido";
- "Solicitação de bloqueio" e "Ajuste de grade solicitado", enviados pelos médicos.

Clique para marcar como lida ou em **Marcar todas como lidas**.

## 11. Primeira configuração da clínica (roteiro)

Para deixar a clínica pronta para receber agendamentos:

1. **Configurações:** dados da clínica e valor da consulta particular.
2. **Especialidades:** cadastre as especialidades atendidas.
3. **Configurações > Convênios e cobertura:** cadastre os convênios e as especialidades que cada um cobre.
4. **Médicos:** cadastre os médicos com especialidade e CRM.
5. **Agendas e horários:** defina o expediente de cada médico.
6. **Usuários:** crie os acessos da recepção.
7. **Antecedência do lembrete:** escolha com quanto tempo avisar os pacientes.

Pronto: os pacientes já podem criar a conta e agendar.

---

Veja também: [Guia da recepção](Guia-da-Recepcao) · [Regras de negócio](Regras-de-Negocio) · [Segurança e privacidade](Seguranca-e-Privacidade)
