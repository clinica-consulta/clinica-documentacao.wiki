# Visão geral do sistema

O Gestão de Consultas é formado por duas partes que trabalham juntas:

- **Interface web** (o site): é o que as pessoas veem e usam no navegador, no celular ou no computador.
- **API** (o servidor): guarda os dados, aplica as regras da clínica e decide o que cada perfil pode fazer.

O site nunca decide sozinho uma regra importante. Ele pergunta à API, e a API confere tudo de novo antes de gravar. Assim, mesmo que alguém tente "burlar" a tela, a regra continua valendo.

---

## Perfis de acesso

Existe uma única tela de acesso. Depois do login, cada pessoa vai direto para a área do seu perfil.

| Perfil | Quem é | O que faz no sistema |
|---|---|---|
| **Paciente** | Pessoa atendida pela clínica | Agenda, confirma, remarca e cancela as próprias consultas, entra na lista de espera, paga a consulta particular e recebe avisos e documentos |
| **Recepção** | Equipe de atendimento | Agenda pelos pacientes, pede confirmações, remarca, cancela, registra o resultado da consulta, cuida da lista de espera, dos pacientes, dos horários e dos bloqueios |
| **Médico** (profissional de saúde) | Corpo clínico | Vê a própria agenda e os próprios pacientes, registra se a consulta foi realizada ou se o paciente faltou e envia atestados, receitas e pedidos de exame |
| **Administrador** | Gestão da clínica | Tudo o que a recepção faz com médicos e horários, além de usuários internos, especialidades, convênios, configurações e relatórios |

```mermaid
flowchart TD
    L[Tela de acesso<br/>Login · Cadastre-se · Esqueci minha senha] --> P[Área do paciente]
    L --> R[Área da recepção]
    L --> M[Área médica]
    L --> A[Administração]
```

Os menus de cada área estão descritos nos guias: [Paciente](Guia-do-Paciente), [Recepção](Guia-da-Recepcao), [Médico](Guia-do-Medico) e [Administrador](Guia-do-Administrador).

---

## Módulos do sistema

| Módulo | Para que serve | Onde aparece |
|---|---|---|
| **Acesso e conta** | Login, cadastro do paciente, recuperação de senha por código, troca de senha e edição dos dados | Tela de acesso e botão "Minha conta" |
| **Pacientes** | Cadastro com CPF, contato, convênio e carteirinha; edição, reativação e exclusão | Recepção > Pacientes; Administrador > Usuários |
| **Corpo clínico** | Médicos, especialidade, CRM, contato e expediente semanal | Recepção > Médicos; Administrador > Médicos |
| **Especialidades e convênios** | Catálogo de especialidades e convênios, com as especialidades cobertas por cada convênio | Administrador > Especialidades e Configurações |
| **Agenda** | Horários livres de 30 em 30 minutos, conforme expediente, consultas e bloqueios | Agendamento, Agenda, Horários e bloqueios |
| **Consultas** | Agendar, pedir confirmação, confirmar, remarcar, cancelar e registrar o resultado, com histórico de alterações | Todas as áreas |
| **Lista de espera** | Até 5 pacientes esperando um horário já ocupado, com oferta automática quando ele vaga | Paciente > Agendar consulta; Recepção > Fila de espera |
| **Comunicação** | Notificações no portal e e-mails com o visual da clínica | Sino de notificações e caixa de e-mail |
| **Pagamentos** | Cobrança da consulta particular depois do atendimento, paga no próprio site (Pix, cartão ou boleto) | Paciente > Início e Notificações |
| **Documentos médicos** | Atestado, receita e pedido de exame enviados ao paciente, que pode imprimir | Médico > Meus pacientes; Paciente > Atestados e receitas |
| **Relatórios** | Indicadores de consultas, presença, faltas, cancelamentos e ocupação; planilhas para o Excel | Recepção > Dashboard; Administrador > Visão geral |
| **Configurações** | Dados da clínica, valor da consulta particular e antecedência do aviso | Administrador > Configurações; Recepção > Configurações |

---

## Arquitetura em alto nível

```mermaid
flowchart LR
    U[Pacientes e equipe<br/>navegador ou celular] --> F[Interface web<br/>hospedada na Vercel]
    F -- HTTPS + token de sessão --> A[API<br/>hospedada no Render]
    A --> D[(Banco de dados<br/>MongoDB Atlas)]
    A --> E[E-mail<br/>Brevo ou SMTP]
    F -- formulário de pagamento --> S[Stripe]
    A <-- cobrança e confirmação --> S
    E -. e-mails .-> U
```

| Peça | O que é | Papel no sistema |
|---|---|---|
| **Interface web** | Site feito em React e TypeScript, publicado na **Vercel** | Mostra as telas de cada perfil e conversa com a API |
| **API** | Servidor feito em Node.js com Express, publicado no **Render** | Aplica as regras, controla as permissões e roda as rotinas automáticas |
| **MongoDB Atlas** | Banco de dados na nuvem | Guarda pacientes, médicos, consultas, notificações, lista de espera e configurações |
| **Stripe** | Empresa de pagamentos | Recebe Pix, cartão e boleto. Os dados de pagamento vão direto para o Stripe, sem passar pela API da clínica |
| **Brevo ou SMTP** | Serviços de envio de e-mail | Enviam os e-mails da consulta e o código de redefinição de senha |

### Rotinas automáticas

Enquanto a API está no ar, ela executa, de minuto em minuto, três rotinas:

1. **Encerramento automático:** consultas que passaram 1 hora do horário sem resultado registrado são encerradas (ver [Ciclo da consulta](Ciclo-da-Consulta)).
2. **Aviso perto da consulta:** o paciente recebe um aviso quando faltam as horas definidas em "Antecedência do lembrete" (ver [Comunicação com o paciente](Comunicacao-com-o-Paciente)).
3. **Lista de espera:** ofertas vencidas passam para o próximo, entradas de horários que já passaram saem da lista e horários que vagaram recebem oferta (ver [Lista de espera](Lista-de-Espera)).

### Modos de demonstração

O sistema continua funcionando mesmo sem alguns serviços externos configurados:

- **Sem o Stripe:** o pagamento do paciente funciona em modo simulado, sem cobrar nada de verdade.
- **Sem serviço de e-mail:** nenhum e-mail é enviado; na recuperação de senha, o código aparece na própria tela.

---

## Veja também

- [Requisitos funcionais](Requisitos-Funcionais) e [não funcionais](Requisitos-Nao-Funcionais)
- [Regras de negócio](Regras-de-Negocio)
- [Casos de uso](Casos-de-Uso)
