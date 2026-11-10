# Casos de uso

Um caso de uso descreve uma tarefa que alguém faz no sistema, do começo ao fim: quem faz, o que precisa existir antes, o passo a passo normal, o que pode dar diferente e como as coisas ficam no final.

---

## Atores

| Ator | Quem é |
|---|---|
| **Paciente** | Pessoa atendida pela clínica, com conta no portal |
| **Recepção** | Equipe de atendimento da clínica |
| **Médico** | Profissional de saúde do corpo clínico |
| **Administrador** | Gestão da clínica |
| **Sistema** | As rotinas automáticas da API, que rodam de minuto em minuto |
| **Stripe** | Serviço externo que processa os pagamentos |
| **Serviço de e-mail** | Brevo ou SMTP, que entrega os e-mails |

O administrador pode fazer tudo o que a recepção faz com consultas, pacientes, médicos e horários, além das tarefas exclusivas dele.

## Visão geral

```mermaid
flowchart LR
    P((Paciente))
    R((Recepção))
    M((Médico))
    A((Administrador))
    S((Sistema))
    ST((Stripe))

    UC01([UC01 Cadastrar-se])
    UC02([UC02 Entrar e recuperar a senha])
    UC03([UC03 Agendar consulta])
    UC04([UC04 Pedir confirmação])
    UC05([UC05 Confirmar presença])
    UC06([UC06 Remarcar consulta])
    UC07([UC07 Cancelar consulta])
    UC08([UC08 Registrar resultado])
    UC09([UC09 Encerrar consulta automaticamente])
    UC10([UC10 Entrar na lista de espera])
    UC11([UC11 Responder à oferta da lista])
    UC12([UC12 Pagar consulta particular])
    UC13([UC13 Lembrar pagamento])
    UC14([UC14 Enviar documento médico])
    UC15([UC15 Cadastrar ou editar paciente])
    UC16([UC16 Excluir cadastro])
    UC17([UC17 Configurar a clínica])
    UC18([UC18 Gerenciar médicos, expediente e bloqueios])
    UC19([UC19 Acompanhar indicadores e exportar])

    P --- UC01 & UC02 & UC03 & UC05 & UC06 & UC07 & UC10 & UC11 & UC12
    R --- UC02 & UC03 & UC04 & UC06 & UC07 & UC08 & UC10 & UC13 & UC15 & UC16 & UC18 & UC19
    M --- UC02 & UC08 & UC14
    A --- UC02 & UC16 & UC17 & UC18 & UC19
    S --- UC09 & UC11
    ST --- UC12
```

| Código | Caso de uso | Atores principais |
|---|---|---|
| UC01 | Cadastrar-se | Paciente |
| UC02 | Entrar e recuperar a senha | Todos |
| UC03 | Agendar consulta | Paciente, Recepção |
| UC04 | Pedir confirmação | Recepção |
| UC05 | Confirmar presença | Paciente |
| UC06 | Remarcar consulta | Paciente, Recepção |
| UC07 | Cancelar consulta | Paciente, Recepção |
| UC08 | Registrar resultado | Recepção, Médico |
| UC09 | Encerrar consulta automaticamente | Sistema |
| UC10 | Entrar na lista de espera | Paciente, Recepção |
| UC11 | Responder à oferta da lista | Paciente, Sistema |
| UC12 | Pagar consulta particular | Paciente, Stripe |
| UC13 | Lembrar pagamento | Recepção |
| UC14 | Enviar documento médico | Médico |
| UC15 | Cadastrar ou editar paciente | Recepção |
| UC16 | Excluir cadastro | Recepção, Administrador |
| UC17 | Configurar a clínica | Administrador (antecedência também pela Recepção) |
| UC18 | Gerenciar médicos, expediente e bloqueios | Administrador, Recepção |
| UC19 | Acompanhar indicadores e exportar | Administrador, Recepção |

---

## UC01: Cadastrar-se

**Ator:** paciente.

**Pré-condições:** a pessoa ainda não tem conta com o mesmo e-mail nem cadastro com o mesmo CPF.

**Fluxo principal:**

1. O paciente abre o site e escolhe a aba **Cadastre-se**.
2. Preenche nome, CPF, telefone, e-mail, data de nascimento, convênio e senha (mínimo de 6 caracteres).
3. Se escolheu um convênio, preenche número, plano e validade da carteirinha.
4. Clica em **Criar conta**.
5. O sistema confere os dados, cria o cadastro e o acesso e mostra "Cadastro realizado! Agora você já pode entrar."

**Fluxos alternativos:**

- **A1. CPF inválido:** o sistema mostra "CPF inválido" e não cria a conta.
- **A2. E-mail já usado:** o sistema mostra "Já existe uma conta com este e-mail".
- **A3. Carteirinha incompleta:** o sistema pede o campo que falta (número, plano ou validade).

**Pós-condições:** o paciente tem conta ativa e pode entrar e agendar.

---

## UC02: Entrar e recuperar a senha

**Ator:** qualquer usuário.

**Pré-condições:** o usuário tem acesso ativo.

**Fluxo principal (entrar):**

1. O usuário informa e-mail e senha na aba **Login** e clica em **Entrar**.
2. O sistema confere e abre a área do perfil dele.

**Fluxo alternativo (recuperar a senha):**

1. O usuário clica em **Esqueci minha senha**, informa o e-mail (o paciente informa também o CPF do cadastro) e clica em **Validar e-mail e enviar código**.
2. O sistema envia um código de 6 dígitos por e-mail, válido por 15 minutos.
3. O usuário digita o código e a nova senha duas vezes e clica em **Salvar nova senha**.
4. O sistema grava a nova senha e mostra "Senha redefinida".

**Outros fluxos alternativos:**

- **A1. E-mail ou senha incorretos:** "E-mail ou senha incorretos".
- **A2. Acesso desativado:** "Seu acesso está desativado".
- **A3. CPF não confere:** "O CPF não confere com o cadastro deste e-mail".
- **A4. Código errado 5 vezes ou vencido:** o código é descartado e é preciso pedir outro.
- **A5. E-mail não configurado na clínica:** o código aparece na própria tela, como código de teste.

**Pós-condições:** o usuário está dentro do sistema, com uma sessão que vale 8 horas por padrão.

---

## UC03: Agendar consulta

**Atores:** paciente (pelo portal) ou recepção (em nome do paciente).

**Pré-condições:** o paciente está ativo e é elegível para a especialidade (RN03). Existe médico ativo com horário livre.

**Fluxo principal (paciente):**

1. O paciente clica em **Agendar consulta**.
2. Escolhe a **Especialidade** e o **Profissional**.
3. No calendário, escolhe um dia marcado como "Dias com horários disponíveis".
4. Escolhe um horário livre. Pode escrever observações (até 250 caracteres).
5. Clica em **Continuar para confirmação**, revisa os dados e clica em **Confirmar agendamento**.
6. O sistema cria a consulta com o status **Agendada**, um código sequencial e o canal "Paciente".
7. O paciente recebe a notificação e o e-mail "Consulta marcada".

**Fluxos alternativos:**

- **A1. Agendamento pela recepção:** a recepção clica em **Nova consulta**, informa o **CPF do paciente**, escolhe especialidade, profissional, data e horário e clica em **Confirmar agendamento**. O canal fica "Recepção". A recepção também pode clicar em um horário vago na agenda, que abre o formulário já preenchido.
- **A2. Paciente não elegível:** aparece "Elegibilidade não confirmada" com o motivo (por exemplo, convênio que não cobre a especialidade ou carteirinha vencida) e o botão fica bloqueado.
- **A3. Horário tomado no meio do caminho:** se outra pessoa marcou o mesmo horário antes, o sistema mostra "Esse horário não está mais disponível."
- **A4. Horário desejado está ocupado:** o paciente pode entrar na lista de espera (UC10).

**Pós-condições:** a consulta existe com status "Agendada", resposta "Sem resposta", e o horário deixa de aparecer como livre para todos.

---

## UC04: Pedir confirmação

**Ator:** recepção.

**Pré-condições:** a consulta está no momento "antes", não está confirmada e ainda não recebeu pedido.

**Fluxo principal:**

1. A recepção abre a consulta (botão **Gerenciar**) ou o quadro **Aguardando confirmação** do Dashboard.
2. Clica em **Pedir confirmação**.
3. O sistema registra o envio no histórico e manda ao paciente a notificação e o e-mail "Confirme sua consulta".

**Fluxos alternativos:**

- **A1. Em lote:** no Dashboard, a recepção clica em **Pedir confirmações**. O sistema envia para todas as consultas futuras em aberto, sem resposta e ainda sem pedido. A recepção recebe o aviso "Pedidos de confirmação enviados".
- **A2. Pedido já enviado:** o botão não aparece. Cada consulta recebe um único pedido.

**Pós-condições:** o paciente passa a ver o botão para confirmar a presença.

---

## UC05: Confirmar presença

**Ator:** paciente.

**Pré-condições:** a recepção já enviou o pedido de confirmação (UC04) e o horário ainda não começou.

**Fluxo principal:**

1. O paciente abre a tela **Início** (ou a notificação "Confirme sua consulta").
2. Clica em **Confirmar** (no computador) ou **Confirmar presença** (no celular).
3. O sistema muda a consulta para **Confirmada**, com resposta "Confirmou".
4. Paciente, recepção e médico recebem a notificação "Consulta confirmada", e o paciente recebe o e-mail "Presença confirmada".

**Fluxos alternativos:**

- **A1. Sem pedido de confirmação:** o botão não aparece.
- **A2. Horário já começou:** a confirmação não é mais aceita.

**Pós-condições:** a consulta está confirmada. Se ninguém registrar o resultado, ela será encerrada como "Realizada" (RN12).

---

## UC06: Remarcar consulta

**Atores:** paciente ou recepção.

**Pré-condições:** a consulta está em aberto (Agendada, Confirmada ou Remarcada) e no momento "antes".

**Fluxo principal:**

1. O usuário clica em **Remarcar**.
2. Escolhe a **Nova data** e o **Novo horário** livre do mesmo médico.
3. Clica em **Salvar novo horário**.
4. O sistema muda a data, coloca o status **Remarcada**, volta a resposta para "Sem resposta" e apaga o pedido de confirmação anterior.
5. Paciente, recepção e médico recebem a notificação "Consulta remarcada"; o paciente recebe o e-mail.
6. O horário antigo fica livre e, se tiver lista de espera, o primeiro recebe a oferta.

**Fluxos alternativos:**

- **A1. Horário já começou:** "Só é possível remarcar antes do horário da consulta".
- **A2. Paciente deixou de ser elegível na nova data** (por exemplo, carteirinha vencida): a remarcação é recusada com o motivo.

**Pós-condições:** a consulta está na nova data e precisa de um novo pedido de confirmação.

---

## UC07: Cancelar consulta

**Atores:** paciente ou recepção.

**Pré-condições:** a consulta está em aberto e no momento "antes".

**Fluxo principal:**

1. O usuário clica em **Cancelar** (ou **Cancelar consulta**).
2. O sistema pede confirmação. O paciente escolhe **Cancelar consulta** ou **Manter consulta**; a recepção escolhe **Sim, cancelar** ou **Voltar**.
3. O sistema muda a consulta para **Cancelada** e libera o horário.
4. A recepção recebe "Horário liberado"; o paciente recebe o e-mail "Consulta cancelada" com o botão "Agendar novo horário".
5. Se o horário tiver lista de espera, o primeiro recebe a oferta (UC11).

**Fluxos alternativos:**

- **A1. Horário já começou:** o cancelamento não é permitido; é preciso registrar o resultado.

**Pós-condições:** a consulta está cancelada e não pode mais ser alterada.

---

## UC08: Registrar resultado

**Atores:** recepção ou médico.

**Pré-condições:** para o médico, a consulta precisa estar "Em atendimento" (do horário até 1 hora depois). Para a recepção, a consulta não pode estar cancelada.

**Fluxo principal (médico):**

1. O médico abre **Início** ou **Minha agenda**.
2. Na consulta em atendimento, clica em **Realizada** ou em **Não compareceu** (no celular, **Ausente**).
3. O sistema grava o resultado no histórico.

**Fluxo principal (recepção):**

1. No Dashboard, o quadro **Em atendimento: registre o resultado** mostra as consultas do momento.
2. A recepção clica em **Realizada** ou **Não aconteceu**. Fora desse quadro, usa **Gerenciar** > **Registrar realizada** ou **Não aconteceu**.

**Fluxos alternativos:**

- **A1. Paciente particular e consulta realizada:** o sistema gera a cobrança e avisa o paciente (UC12).
- **A2. Não compareceu:** o paciente recebe "Sentimos sua falta" e o e-mail "Vamos agendar um novo horário?" (RN14).
- **A3. Correção pela recepção:** em **Gerenciar**, a recepção usa **Mudar para realizada** ou **Mudar para não aconteceu**. Se a consulta já foi paga, ela não pode virar "não aconteceu".

**Pós-condições:** a consulta está encerrada como "Realizada" ou "Não compareceu".

---

## UC09: Encerrar consulta automaticamente

**Ator:** sistema.

**Pré-condições:** passou 1 hora do horário e a consulta continua em aberto.

**Fluxo principal:**

1. A rotina automática encontra a consulta vencida.
2. Se estava **Confirmada**, vira **Realizada** (e gera a cobrança do particular). Se não estava confirmada, vira **Não compareceu** (e envia o convite para remarcar).
3. O histórico registra "Encerrada automaticamente".
4. A recepção recebe o aviso "Consultas encerradas".

**Pós-condições:** a consulta está encerrada; a recepção ainda pode corrigir o resultado.

---

## UC10: Entrar na lista de espera

**Atores:** paciente ou recepção.

**Pré-condições:** o horário desejado está ocupado, ainda não passou e a lista dele tem menos de 5 pessoas. O paciente é elegível e ainda não está nessa lista.

**Fluxo principal (paciente):**

1. Em **Agendar consulta**, o paciente vê o quadro **Horários ocupados · entre na lista de espera**.
2. Escolhe um horário ocupado (cada um mostra quantas pessoas estão na lista).
3. Escolhe, no mesmo dia ou em outro, um horário **livre** como alternativa.
4. Clica em **Entrar na lista e marcar alternativa** e confirma.
5. O sistema marca a consulta alternativa e coloca o paciente na lista. Aparece "Você é o Nº da lista de espera".

**Fluxos alternativos:**

- **A1. Pela recepção:** em **Fila de espera** > **Adicionar à fila**, a recepção escolhe paciente, médico, data e **Horário ocupado** e clica em **Adicionar à lista**. Não é obrigatório marcar uma alternativa.
- **A2. Lista cheia:** o horário aparece como "Lista cheia" e não pode ser escolhido.
- **A3. Desistir antes de confirmar:** o paciente clica em **Não quero entrar na lista**.

**Pós-condições:** o paciente está na lista, com a posição visível na tela **Início**, e a recepção recebe o aviso "Entrada na lista de espera".

---

## UC11: Responder à oferta da lista

**Atores:** paciente (responde) e sistema (oferece).

**Pré-condições:** o horário desejado vagou (cancelamento, remarcação ou troca) e o paciente é o primeiro da lista.

**Fluxo principal:**

1. O sistema reserva o horário por 2 horas (ou até o horário começar) e avisa o paciente pelo portal e por e-mail: "O horário que você esperava vagou".
2. O paciente clica em **Ficar com este horário** (na tela Início ou na notificação).
3. A consulta alternativa passa para o horário desejado, com status **Agendada** e sem resposta.
4. O horário alternativo fica livre (e pode ser oferecido à lista dele).
5. A recepção recebe "Horário da lista de espera aceito"; o paciente recebe o e-mail "Você ficou com o horário da lista de espera".

**Fluxos alternativos:**

- **A1. Recusar:** o paciente clica em **Não quero**. Ele sai da lista, a consulta alternativa continua marcada e a vaga vai para o próximo.
- **A2. Prazo acabou:** o paciente recebe "Prazo do horário da lista de espera terminou", sai da lista e a vaga vai para o próximo.
- **A3. Recepção recusa pelo paciente:** em **Fila de espera**, clica em **Recusar vaga**.

**Pós-condições:** o horário fica com o paciente que aceitou ou segue para o próximo da lista.

---

## UC12: Pagar consulta particular

**Atores:** paciente e Stripe.

**Pré-condições:** o paciente é particular, a consulta está "Realizada" e a cobrança está "Pendente".

**Fluxo principal:**

1. O paciente recebe "Pagamento da consulta disponível" (portal e e-mail).
2. Clica em **Pagar R$ ...** na notificação ou em **Detalhes** da consulta.
3. O formulário do Stripe abre dentro do site. O paciente escolhe Pix, cartão, boleto ou carteira digital e paga.
4. O Stripe avisa a API, que confere o pagamento diretamente no Stripe.
5. A consulta fica "Pago". O paciente recebe "Pagamento confirmado" com o comprovante; a recepção e o administrador recebem "Pagamento recebido".

**Fluxos alternativos:**

- **A1. Pix ou boleto ainda não compensados:** aparece "Pagamento aguardando confirmação". Quando o dinheiro cair, o paciente é avisado.
- **A2. Pagamento recusado:** "Pagamento não aprovado". Nada é cobrado e o paciente pode tentar outra forma.
- **A3. Stripe não configurado:** o pagamento funciona em modo simulado, sem cobrança real.

**Pós-condições:** a cobrança está paga e a consulta não pode mais deixar de ser "Realizada".

---

## UC13: Lembrar pagamento

**Ator:** recepção.

**Pré-condições:** a consulta está "Realizada", encerrada e com cobrança "Pendente". Passaram 24 horas desde o último lembrete (ou nunca houve lembrete).

**Fluxo principal:**

1. A recepção abre a consulta em **Gerenciar**.
2. Clica em **Lembrar pagamento**.
3. O paciente recebe a notificação e o e-mail "Lembrete de pagamento".

**Fluxo alternativo:**

- **A1. Lembrete recente:** o botão mostra "Novo lembrete a partir de [data e hora]" e fica desabilitado.

**Pós-condições:** o histórico registra o lembrete e conta um novo intervalo de 24 horas.

---

## UC14: Enviar documento médico

**Ator:** médico.

**Pré-condições:** o paciente tem ou teve consulta com esse médico.

**Fluxo principal:**

1. O médico clica em **Emitir atestado ou receita** (no Início ou em **Meus pacientes**).
2. Escolhe o paciente e o **Tipo**: Atestado, Receita ou Pedido de exame.
3. Ajusta o texto, que já vem com um modelo, e clica em **Enviar ao paciente**.
4. O documento chega às notificações do paciente, que pode abrir e **Imprimir**.

**Fluxo alternativo:**

- **A1. Paciente de outro médico:** a API recusa ("Você só pode enviar documentos para os seus pacientes").

**Pós-condições:** o documento aparece em **Atestados e receitas** na área do paciente.

---

## UC15: Cadastrar ou editar paciente

**Ator:** recepção.

**Pré-condições:** nenhuma para cadastrar; para editar, o paciente existe.

**Fluxo principal:**

1. Em **Pacientes**, a recepção clica em **Novo paciente** ou, no cartão de um paciente, em **Editar cadastro**.
2. Preenche nome, CPF, telefone, e-mail, data de nascimento, convênio e carteirinha.
3. Clica em **Cadastrar paciente** ou **Salvar alterações**.
4. No cadastro novo, o sistema cria também o acesso ao portal com a senha padrão da clínica.

**Fluxos alternativos:**

- **A1. Paciente inativo:** aparece **Reativar cadastro**.
- **A2. Conferir convênio:** o botão **Verificar** abre a janela **Elegibilidade e convênio**, que mostra, para cada especialidade, se o paciente é elegível e por quê.

**Pós-condições:** o cadastro está salvo e o login do paciente fica com os mesmos dados.

---

## UC16: Excluir cadastro

**Atores:** recepção (paciente) e administrador (paciente ou médico).

**Pré-condições:** o cadastro existe.

**Fluxo principal:**

1. A recepção abre o paciente em **Pacientes** > **Editar cadastro** e clica em **Excluir paciente**. O administrador pode fazer o mesmo em **Usuários**, e excluir médicos em **Médicos** > **Excluir**.
2. O sistema mostra quantas consultas serão apagadas, inclusive as pagas, e avisa que não dá para desfazer.
3. O usuário clica em **Sim, excluir de vez** (ou **Excluir médico**).
4. O sistema apaga o cadastro, o login, as consultas, as notificações e as listas de espera. No caso do médico, também os bloqueios.

**Fluxo alternativo:**

- **A1. Desistir:** o usuário clica em **Cancelar** e nada muda.

**Pós-condições:** o cadastro não existe mais. No caso do paciente, o CPF e o e-mail ficam livres para um novo cadastro.

---

## UC17: Configurar a clínica

**Ator:** administrador. A antecedência do lembrete também pode ser mudada pela recepção.

**Pré-condições:** nenhuma.

**Fluxo principal:**

1. O administrador abre **Configurações**.
2. Atualiza os **Dados da clínica** (nome, CNPJ, telefone, e-mail) e o **Valor da consulta particular (R$)**.
3. Em **Convênios e cobertura**, cadastra ou edita convênios e marca as **Especialidades cobertas**.
4. Em **Lembretes e equipe**, escolhe a **Antecedência do lembrete**.
5. Salva. O sistema mostra "Configurações salvas".

**Fluxos alternativos:**

- **A1. Convênio repetido:** "Já existe um convênio com esse nome".
- **A2. Valor inválido:** "Valor da consulta inválido".
- **A3. Pela recepção:** em **Configurações** (menu da recepção) > **Confirmações**, a recepção muda só a **Antecedência do lembrete**.

**Pós-condições:** as novas configurações valem para as próximas cobranças, agendamentos e avisos.

---

## UC18: Gerenciar médicos, expediente e bloqueios

**Atores:** administrador e recepção.

**Pré-condições:** nenhuma.

**Fluxo principal:**

1. Em **Médicos**, o usuário clica em **Novo médico** ou **Editar dados** e informa nome, especialidade, CRM, telefone e e-mail. O cadastro novo cria também o acesso do médico com a senha padrão da clínica.
2. Em **Agendas e horários** (administrador) ou **Horários e bloqueios** (recepção), ajusta os **Horários da semana** de cada médico.
3. Para bloquear um período, clica em **Bloquear período**, informa médico, data inicial e final, hora inicial e final e motivo, e clica em **Bloquear**. Um bloqueio pode ser desfeito em **Bloqueios registrados** > **Remover**.

**Fluxos alternativos:**

- **A1. Fim antes do início:** "O fim do expediente deve ser depois do início".
- **A2. Pedido do médico:** o médico usa **Solicitar Bloqueio**, que avisa a administração; quem cria o bloqueio é a equipe.

**Pós-condições:** os horários livres passam a seguir o novo expediente e os bloqueios.

---

## UC19: Acompanhar indicadores e exportar

**Atores:** administrador e recepção.

**Pré-condições:** nenhuma.

**Fluxo principal:**

1. O administrador abre **Visão geral** e vê os indicadores: consultas, realizadas, faltas, canceladas, presença, pendentes de confirmação, pacientes ativos, movimento dos últimos 7 dias e ocupação de cada médico.
2. Clica em **Relatório completo**, **Baixar planilha de consultas** ou **Baixar registro de alterações**.
3. O sistema gera arquivos prontos para abrir no Excel.

**Fluxo alternativo:**

- **A1. Recepção:** acompanha os atendimentos do dia e as confirmações pendentes no **Dashboard**.

**Pós-condições:** os arquivos ficam salvos no computador do usuário.

---

Veja também: [Regras de negócio](Regras-de-Negocio) · [Ciclo da consulta](Ciclo-da-Consulta) · [Guias de uso](Guia-do-Paciente)
