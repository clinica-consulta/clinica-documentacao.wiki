# Regras de negócio

Regras de negócio são as "regras da clínica" que o sistema segue sempre, não importa quem esteja usando. Elas ficam na API: mesmo que uma tela tente fazer algo proibido, a API recusa e explica o motivo.

Esta página explica as regras **RN01 a RN18** do README da API, em linguagem simples e com exemplos. No fim há outras regras menores conferidas no código.

Resumo rápido:

| Código | Assunto |
|---|---|
| [RN01](#rn01-horários-de-30-em-30-minutos) | Horários de 30 em 30 minutos |
| [RN02](#rn02-nada-de-horário-que-já-passou) | Nada de horário que já passou |
| [RN03](#rn03-quem-pode-agendar) | Quem pode agendar |
| [RN04](#rn04-cancelar-libera-o-horário) | Cancelar libera o horário |
| [RN05](#rn05-remarcar-pede-nova-confirmação) | Remarcar pede nova confirmação |
| [RN06](#rn06-pedido-de-confirmação) | Pedido de confirmação |
| [RN07](#rn07-quem-paga-na-clínica) | Quem paga na clínica |
| [RN08](#rn08-o-valor-é-definido-pela-clínica) | O valor é definido pela clínica |
| [RN09](#rn09-desativar-não-apaga) | Desativar não apaga |
| [RN10](#rn10-exclusão-definitiva) | Exclusão definitiva |
| [RN11](#rn11-o-que-pode-ser-feito-em-cada-momento) | O que pode ser feito em cada momento |
| [RN12](#rn12-encerramento-automático) | Encerramento automático |
| [RN13](#rn13-consulta-encerrada-e-correções) | Consulta encerrada e correções |
| [RN14](#rn14-convite-depois-de-uma-falta) | Convite depois de uma falta |
| [RN15](#rn15-carteirinha-do-convênio) | Carteirinha do convênio |
| [RN16](#rn16-entrar-na-lista-de-espera) | Entrar na lista de espera |
| [RN17](#rn17-quando-o-horário-da-lista-vaga) | Quando o horário da lista vaga |
| [RN18](#rn18-aviso-perto-da-consulta) | Aviso perto da consulta |

---

## Agenda

### RN01: horários de 30 em 30 minutos

**Regra:** os horários são oferecidos em intervalos de 30 minutos, dentro do expediente do médico, sem consultas ativas nem bloqueios.

**Em palavras simples:** o sistema monta a agenda sozinho. Ele pega o expediente do médico naquele dia da semana, divide em pedaços de 30 minutos e tira o que já está ocupado ou bloqueado.

- Uma consulta cancelada **não** ocupa o horário.
- Um horário que está sendo oferecido a alguém da [lista de espera](Lista-de-Espera) também fica reservado para essa pessoa enquanto a oferta vale.
- Médico desativado ou dia sem expediente não tem horários.

**Exemplo:** a Dra. Ana atende às terças das 08:00 às 12:00. O sistema oferece 08:00, 08:30, 09:00 ... 11:30. Se já há consulta às 09:00 e um bloqueio das 10:00 às 11:00, sobram 08:00, 08:30, 09:30, 11:00 e 11:30.

### RN02: nada de horário que já passou

**Regra:** no dia de hoje, só aparecem horários posteriores à hora atual.

**Em palavras simples:** ninguém consegue marcar para um horário que já passou. Datas passadas não têm horário nenhum.

**Exemplo:** são 14:10. Para hoje, o primeiro horário oferecido é 14:30.

### RN03: quem pode agendar

**Regra:** o agendamento exige paciente ativo, especialidade ativa e coberta pelo convênio e, para quem tem convênio, carteirinha válida no dia da consulta.

**Em palavras simples:** antes de marcar, o sistema confere a **elegibilidade** do paciente:

1. O cadastro do paciente está ativo?
2. A especialidade está ativa na clínica?
3. Se o paciente é particular, pode agendar qualquer especialidade.
4. Se tem convênio: o convênio ainda é aceito pela clínica? A carteirinha está cadastrada? A validade da carteirinha vai até o dia da consulta? O convênio cobre a especialidade?

Um convênio sem nenhuma especialidade marcada cobre todas.

**Exemplo:** a carteirinha do João vence em 10/03. Ele tenta marcar uma consulta para 15/03. O sistema recusa e mostra: "A carteirinha do convênio venceu em 10/03. Atualize a validade no cadastro."

### RN04: cancelar libera o horário

**Regra:** o cancelamento libera o horário imediatamente.

**Em palavras simples:** assim que a consulta é cancelada, o horário volta a aparecer como livre para todos. Se houver alguém na lista de espera desse horário, essa pessoa recebe a oferta na hora.

**Exemplo:** Maria cancela a consulta de quinta às 10:00. No mesmo instante, Pedro, que era o primeiro da lista de espera desse horário, recebe o aviso "O horário que você esperava vagou".

### RN05: remarcar pede nova confirmação

**Regra:** depois da remarcação, a confirmação volta para "Sem resposta" até o paciente confirmar a nova data.

**Em palavras simples:** se a data mudou, a confirmação antiga não vale mais. A consulta fica com o status **Remarcada** e precisa de um novo pedido de confirmação da recepção.

- A remarcação mantém o mesmo médico; muda só a data e o horário.
- Só é possível remarcar antes do horário da consulta.
- O horário antigo fica livre e pode ser oferecido à lista de espera dele.

**Exemplo:** Carla tinha confirmado a consulta de segunda. Ela remarca para quarta. A consulta passa a "Remarcada", com resposta "Sem resposta", até a recepção pedir a confirmação e Carla confirmar de novo.

### RN06: pedido de confirmação

**Regra:** toda consulta nasce aguardando confirmação. A recepção envia um único pedido de confirmação (portal e e-mail) e só depois dele o próprio paciente pode confirmar a presença. Ao remarcar, a nova data pede um novo pedido.

**Em palavras simples:**

1. A consulta é marcada com o status **Agendada**.
2. A recepção clica em **Pedir confirmação**. O paciente recebe uma notificação e um e-mail.
3. Só então aparece para o paciente o botão **Confirmar** (ou **Confirmar presença**, no celular).
4. Quando o paciente confirma, a consulta vira **Confirmada**.

Cada consulta recebe um único pedido. Só o paciente confirma; a recepção não confirma no lugar dele.

**Exemplo:** a recepção pede a confirmação da consulta do Lucas na segunda de manhã. À tarde, Lucas abre o portal e toca em "Confirmar presença".

---

## Pagamento

### RN07: quem paga na clínica

**Regra:** a cobrança é gerada somente para pacientes do convênio Particular e somente depois da consulta realizada.

**Em palavras simples:** quem tem convênio não recebe cobrança. O particular só recebe a cobrança depois que a consulta é registrada como **Realizada**, nunca antes.

**Exemplo:** Ana é particular. A consulta dela termina e é registrada como realizada. Na hora, aparece "Pagamento da consulta disponível" nas notificações dela.

### RN08: o valor é definido pela clínica

**Regra:** o valor cobrado é definido no servidor; pagamento com valor menor que o cobrado não é aceito.

**Em palavras simples:** o valor vem das configurações da clínica ("Valor da consulta particular"). O site do paciente não informa o valor; quem informa é a API. Se o pagamento chegar com valor menor, ele não é aceito.

**Exemplo:** o valor configurado é R$ 150,00. A cobrança da consulta já nasce com esse valor e o Stripe recebe exatamente esse valor.

---

## Cadastros

### RN09: desativar não apaga

**Regra:** pacientes, médicos e especialidades desativados mantêm o histórico e deixam de aceitar agendamentos.

**Em palavras simples:** desativar é como "pausar". O histórico continua visível, mas não dá para marcar consultas novas. O mesmo vale para convênios: se o convênio do paciente for desativado, ele precisa atualizar o cadastro para agendar.

**Exemplo:** a especialidade Dermatologia é desativada. Ela some do agendamento, mas as consultas antigas de Dermatologia continuam no histórico.

### RN10: exclusão definitiva

**Regra:** médicos e pacientes são excluídos de vez, junto com login, consultas (inclusive as pagas), notificações e listas de espera.

**Em palavras simples:** excluir é diferente de desativar. A exclusão apaga **tudo** ligado à pessoa e **não dá para desfazer**. Antes de excluir, a tela mostra quantas consultas serão apagadas e quantas delas já foram pagas.

- Paciente: pode ser excluído pela recepção ou pelo administrador. O CPF e o e-mail ficam livres para um novo cadastro.
- Médico: só o administrador exclui. Também são apagados os bloqueios de agenda dele.

**Exemplo:** a recepção exclui um paciente cadastrado por engano. O cadastro, o acesso ao portal, as consultas e as notificações dele somem do sistema.

---

## Ciclo da consulta

### RN11: o que pode ser feito em cada momento

**Regra:** antes do horário marcado, a consulta pode receber o pedido de confirmação, ser remarcada ou cancelada. A recepção registra o resultado (realizada ou não aconteceu) a qualquer momento e pode corrigi-lo depois; o médico registra só do horário até 1 hora depois.

**Em palavras simples:** a consulta passa por três momentos (ver [Ciclo da consulta](Ciclo-da-Consulta)):

| Momento | Quando | O que dá para fazer |
|---|---|---|
| **Antes** | Até o horário marcado | Pedir confirmação, confirmar, remarcar, cancelar |
| **Em atendimento** | Do horário até 1 hora depois | Registrar se foi realizada ou se não aconteceu |
| **Encerrada** | Depois do resultado ou depois de 1 hora | Só correção do resultado pela recepção e pagamento do particular |

A recepção pode registrar o resultado em qualquer momento. O médico só no período "Em atendimento". Depois que o horário começa, ninguém cancela nem remarca.

**Exemplo:** a consulta é às 15:00. Às 14:50 a recepção ainda pode cancelar. Às 15:10 o botão de cancelar some e o médico vê "Realizada" e "Não compareceu".

### RN12: encerramento automático

**Regra:** sem resultado registrado, a consulta é encerrada automaticamente 1 hora depois do horário: confirmada vira "Realizada" (com cobrança do particular); sem confirmação vira "Não compareceu".

**Em palavras simples:** se ninguém registrar o resultado, o sistema decide sozinho, com base na confirmação do paciente. A recepção recebe o aviso "Consultas encerradas".

**Exemplo:** a consulta das 09:00 estava **Confirmada** e ninguém registrou nada. Às 10:00 ela vira **Realizada**. Outra consulta das 09:00, que nunca foi confirmada, vira **Não compareceu**.

### RN13: consulta encerrada e correções

**Regra:** consulta encerrada não pode ser cancelada nem remarcada. A recepção pode corrigir o resultado; ao deixar de ser realizada, a cobrança pendente é cancelada, e consulta já paga não deixa de ser realizada. O pagamento pendente do particular pode ser lembrado no máximo uma vez a cada 24 horas.

**Em palavras simples:**

- A recepção pode trocar "Realizada" por "Não aconteceu" e vice-versa, pelo botão **Gerenciar** da consulta.
- Se a consulta deixa de ser realizada e tinha cobrança pendente, a cobrança é cancelada.
- Se a consulta já foi paga, ela não pode virar "Não aconteceu".
- O botão **Lembrar pagamento** só pode ser usado uma vez a cada 24 horas por consulta.

**Exemplo:** o sistema encerrou uma consulta como "Não compareceu", mas o paciente foi atendido. A recepção abre a consulta e clica em "Mudar para realizada". Se o paciente for particular, a cobrança é gerada.

### RN14: convite depois de uma falta

**Regra:** o paciente que não comparece recebe um aviso no portal e por e-mail convidando a agendar um novo horário.

**Em palavras simples:** em vez de só registrar a falta, o sistema convida o paciente a voltar. A notificação se chama **Sentimos sua falta** e tem o botão **Agendar novo horário**.

**Exemplo:** Paulo faltou na consulta de ontem. Hoje ele vê "Sentimos sua falta" no portal e recebe o e-mail "Vamos agendar um novo horário?".

---

## Convênio

### RN15: carteirinha do convênio

**Regra:** paciente com convênio precisa da carteirinha completa: número, plano e validade. Particular não tem carteirinha.

**Em palavras simples:** ao escolher um convênio no cadastro, aparecem os campos da carteirinha e todos são obrigatórios. Cadastros antigos sem carteirinha continuam válidos até alguém mexer no convênio, mas o agendamento pede a carteirinha (ver RN03).

**Exemplo:** Júlia muda de Particular para um convênio. O sistema só salva quando ela informa o número, o plano e a validade da carteirinha.

---

## Lista de espera

### RN16: entrar na lista de espera

**Regra:** um horário já marcado pode ter lista de espera de até 5 pacientes. Para entrar, o paciente marca um horário livre como alternativa.

**Em palavras simples:** se o horário que você queria está ocupado, você pode esperar por ele. Mas, para não ficar sem consulta, você já marca um horário livre como **alternativa**. A recepção pode colocar um paciente na lista sem marcar a alternativa pelo sistema (por exemplo, quando já combinou outro horário por telefone).

Não é possível entrar na lista: de um horário que já passou, de um horário livre (nesse caso é só agendar), de um horário em que você já tem consulta, de uma lista em que você já está ou de uma lista cheia. A elegibilidade (RN03) também é conferida.

**Exemplo:** a terça às 10:00 está ocupada e tem 2 pessoas na lista. Rita entra como 3ª e marca a quinta às 14:00 como alternativa.

### RN17: quando o horário da lista vaga

**Regra:** quando o horário vaga, o primeiro da lista recebe a oferta (portal e e-mail) e o horário fica reservado para ele por 2 horas (ou até o horário começar). Se aceitar, a consulta alternativa passa para o horário desejado; se recusar ou o prazo acabar, a vaga vai para o próximo.

**Em palavras simples:** ninguém precisa ficar olhando a agenda. O sistema avisa o primeiro da fila e segura a vaga para ele. Ele escolhe **Ficar com este horário** ou **Não quero**.

**Exemplo:** às 13:00 o horário de terça às 10:00 vaga. Rita, agora a primeira, recebe a oferta válida até as 15:00. Ela aceita: a consulta de quinta às 14:00 passa para terça às 10:00, e o horário de quinta fica livre.

Detalhes em [Lista de espera](Lista-de-Espera).

---

## Comunicação

### RN18: aviso perto da consulta

**Regra:** o paciente recebe um aviso (portal e e-mail) quando faltam as horas da "Antecedência do lembrete" para a consulta, uma única vez.

**Em palavras simples:** a clínica escolhe com quantas horas de antecedência avisar (1, 2, 3, 6, 12, 24 ou 48 horas; o padrão é 24). Quando chega esse momento, o paciente recebe "Sua consulta está chegando" ou, se for no mesmo dia, "Sua consulta é hoje".

- O aviso é enviado uma vez por data marcada. Se a consulta for remarcada, a nova data recebe um novo aviso.
- Se a consulta for marcada quando o prazo do aviso já começou, ele não é enviado, porque o e-mail de "Consulta marcada" acabou de chegar.

**Exemplo:** a antecedência é de 24 horas e a consulta é amanhã às 09:00. Hoje às 09:00 o paciente recebe "Sua consulta está chegando".

---

## Outras regras conferidas no código

| Assunto | Regra |
|---|---|
| Senha | Precisa ter pelo menos 6 caracteres. |
| Código de redefinição | Tem 6 dígitos, vale 15 minutos e é descartado depois de 5 tentativas erradas. O paciente precisa informar o CPF do cadastro. |
| Acesso desativado | Quem tem o acesso desativado não consegue entrar nem pedir código de redefinição. |
| Datas passadas | Não é possível agendar nem remarcar para uma data que já passou. |
| Pedido de confirmação | Só é enviado antes do horário e nunca para consulta já confirmada. |
| Confirmação | O paciente só confirma depois do pedido de confirmação. |
| Consulta cancelada | Não pode mais ser alterada. |
| Cadastro pela recepção | Quando a recepção cadastra um paciente (ou o administrador cadastra um médico), o sistema cria o acesso com a senha padrão da clínica, que a pessoa deve trocar em "Minha conta". |

Veja também: [Ciclo da consulta](Ciclo-da-Consulta) · [Casos de uso](Casos-de-Uso) · [Glossário](Glossario)
