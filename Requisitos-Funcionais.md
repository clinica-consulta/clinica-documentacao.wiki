# Requisitos funcionais

Requisitos funcionais descrevem **o que o sistema faz**. Esta página junta os requisitos dos dois READMEs (API e interface) em uma lista única, sem repetições.

- A coluna **Origem** mostra de onde veio cada requisito: `API RFxx` (README do `clinica-backend`) e `INT RFxx` (README do `clinica-frontend`).
- A coluna **Status** foi conferida no código das versões API v1.13.0 e interface v1.10.2.

| Status | Significado |
|---|---|
| Implementado | Funciona na API e na interface, como descrito |
| Implementado com ajuste | Funciona, mas a regra mudou em relação ao texto original (explicado na observação) |
| Parcial | Parte do requisito existe; a observação diz o que falta |

---

## Acesso e conta

| ID | Requisito | Origem | Status |
|---|---|---|---|
| RF01 | Entrar no sistema com e-mail e senha, com sessão protegida por token. | API RF01, INT RF01 | Implementado |
| RF02 | Permitir que o próprio paciente crie a conta, com CPF válido, escolha do convênio e, se tiver convênio, os dados da carteirinha. | API RF02, INT RF01 | Implementado |
| RF03 | Levar cada usuário, depois do login, para a área do seu perfil. | INT RF02 | Implementado |
| RF04 | Permitir que cada usuário edite os próprios dados e troque a senha. | API RF03 | Implementado |
| RF05 | Redefinir a senha por um código de 6 dígitos enviado por e-mail, válido por 15 minutos, com limite de tentativas e, para pacientes, confirmação do CPF. | API RF04, INT RF01 | Implementado |

## Cadastros

| ID | Requisito | Origem | Status |
|---|---|---|---|
| RF06 | Manter o cadastro de pacientes. | API RF05 | Implementado com ajuste |
| RF07 | Manter o cadastro de médicos, com especialidade, CRM, contato, expediente semanal e acesso próprio. | API RF06, INT RF11 | Implementado |
| RF08 | Manter os catálogos de especialidades e de convênios, incluindo as especialidades cobertas por cada convênio. | API RF07, INT RF11 | Implementado |
| RF09 | Manter os usuários internos (recepção e administradores). | INT RF11 | Implementado |

**Observação sobre o RF06.** O texto original fala em "ativação e desativação que preservam o histórico". Desde a API v1.12.0 e a interface v1.10.0, a ação principal passou a ser **Excluir paciente**, que apaga o cadastro e tudo ligado a ele (ver [RN10](Regras-de-Negocio#rn10-exclusão-definitiva)). A reativação de cadastros que já estavam inativos continua disponível.

## Agenda e agendamento

| ID | Requisito | Origem | Status |
|---|---|---|---|
| RF10 | Registrar bloqueios de agenda por horário ou por período. | API RF08, INT RF09 | Implementado |
| RF11 | Calcular os horários livres de cada médico em intervalos de 30 minutos. | API RF09 | Implementado |
| RF12 | Conduzir o agendamento em etapas: especialidade, médico, data e horário livre. | INT RF03 | Implementado |
| RF13 | Mostrar apenas horários disponíveis e, no dia de hoje, apenas horários que ainda não passaram. | INT RF04 | Implementado |
| RF14 | Verificar se o paciente pode ser atendido (elegibilidade) antes de agendar e explicar o motivo quando não puder, por exemplo, quando o convênio não cobre a especialidade. | API RF10, INT RF05 | Implementado |
| RF15 | Mostrar à recepção a agenda de todos os médicos, com filtros. | INT RF08 | Implementado |

## Consultas

| ID | Requisito | Origem | Status |
|---|---|---|---|
| RF16 | Agendar, confirmar, remarcar e cancelar consultas, com código sequencial e canal de origem (paciente ou recepção). | API RF11, INT RF06 | Implementado |
| RF17 | Registrar a consulta como realizada ou como não comparecimento. | API RF12, INT RF10 | Implementado |
| RF18 | Guardar e mostrar o histórico de consultas do paciente e o histórico de alterações de cada consulta. | API RF13, INT RF07 | Implementado |
| RF19 | Enviar pedidos de confirmação (lembretes) individuais ou em lote. | API RF17, INT RF09 | Implementado |

## Lista de espera

| ID | Requisito | Origem | Status |
|---|---|---|---|
| RF20 | Manter a lista de espera, com convite ao paciente quando um horário for liberado. | API RF18, INT RF09 | Implementado com ajuste |

**Observação sobre o RF20.** O texto original da API fala em "fila de espera **por especialidade**, com prioridade". Na API v1.13.0 e na interface v1.10.0, a lista passou a ser **por horário** (médico, data e hora), com até 5 pacientes e oferta automática por 2 horas (ver [RN16 e RN17](Regras-de-Negocio)). O campo de prioridade ainda existe no banco, mas não há como escolhê-lo pela interface nem pela entrada na lista; na prática, vale a ordem de chegada. As entradas antigas por especialidade aparecem separadas na tela da recepção.

## Pagamentos

| ID | Requisito | Origem | Status |
|---|---|---|---|
| RF21 | Gerar a cobrança da consulta particular depois da consulta realizada e permitir o pagamento dentro do site, por Pix, cartão ou boleto. | API RF14, INT RF14 | Implementado |
| RF22 | Permitir que a recepção registre pagamentos feitos presencialmente. | API RF15 | Implementado |

**Observação sobre o RF22.** A API aceita o registro presencial (Pix, cartão de crédito, cartão de débito ou dinheiro). Na interface, a recepção usa **Registrar pagamento** no Gerenciar consulta, além de **Lembrar pagamento**. A mesma rota da API é usada pelo modo de pagamento simulado do paciente.

## Comunicação e documentos

| ID | Requisito | Origem | Status |
|---|---|---|---|
| RF23 | Enviar notificações por perfil, por paciente ou por médico, com controle de leitura e contador de não lidas. | API RF16, INT RF13 | Parcial |
| RF24 | Permitir que o médico envie atestados e receitas ao paciente. | API RF19, INT RF10 | Implementado |

**Observação sobre o RF23.** As notificações automáticas, o contador de não lidas e o "Marcar todas como lidas" funcionam em todas as áreas. A API também aceita avisos livres enviados pela equipe, mas a interface v1.10.2 não tem uma tela para escrever esses avisos (o README da interface cita "envio de avisos a pacientes e médicos"). Os únicos envios manuais na interface são os documentos do médico e o botão "Solicitar Bloqueio", que avisa a administração.

## Gestão da clínica

| ID | Requisito | Origem | Status |
|---|---|---|---|
| RF25 | Mostrar indicadores de consultas, presença, faltas, cancelamentos e ocupação da agenda. | API RF20, INT RF12 | Implementado |
| RF26 | Exportar planilhas e relatórios. | INT RF12 | Implementado |
| RF27 | Manter as configurações da clínica, como dados cadastrais, valor da consulta particular e antecedência do aviso. | API RF21, INT RF11 | Implementado |
| RF28 | Oferecer busca global por pacientes, médicos, usuários e especialidades. | INT RF15 | Implementado |

---

## Rastreabilidade

Para conferir com os READMEs originais:

| README da API | Nesta wiki | | README da interface | Nesta wiki |
|---|---|---|---|---|
| RF01 | RF01 | | RF01 | RF01, RF02, RF05 |
| RF02 | RF02 | | RF02 | RF03 |
| RF03 | RF04 | | RF03 | RF12 |
| RF04 | RF05 | | RF04 | RF13 |
| RF05 | RF06 | | RF05 | RF14 |
| RF06 | RF07 | | RF06 | RF16 |
| RF07 | RF08 | | RF07 | RF18 |
| RF08 | RF10 | | RF08 | RF15 |
| RF09 | RF11 | | RF09 | RF10, RF19, RF20 |
| RF10 | RF14 | | RF10 | RF17, RF24 |
| RF11 | RF16 | | RF11 | RF07, RF08, RF09, RF27 |
| RF12 | RF17 | | RF12 | RF25, RF26 |
| RF13 | RF18 | | RF13 | RF23 |
| RF14 | RF21 | | RF14 | RF21 |
| RF15 | RF22 | | RF15 | RF28 |
| RF16 | RF23 | | | |
| RF17 | RF19 | | | |
| RF18 | RF20 | | | |
| RF19 | RF24 | | | |
| RF20 | RF25 | | | |
| RF21 | RF27 | | | |

Veja também: [Requisitos não funcionais](Requisitos-Nao-Funcionais) · [Regras de negócio](Regras-de-Negocio) · [Casos de uso](Casos-de-Uso)
