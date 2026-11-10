# Ciclo da consulta

Toda consulta passa por um caminho: é marcada, espera a confirmação, acontece (ou não) e é encerrada. Esta página explica esse caminho em linguagem simples.

São duas ideias que andam juntas:

- **Status:** a situação da consulta (Agendada, Confirmada, Remarcada, Realizada, Cancelada, Não compareceu).
- **Momento:** em que ponto do tempo a consulta está em relação ao horário marcado (antes, em atendimento, encerrada).

---

## Os status

| Status | O que significa | É final? |
|---|---|---|
| **Agendada** | A consulta foi marcada e ainda não foi confirmada pelo paciente | Não |
| **Confirmada** | O paciente respondeu ao pedido de confirmação e disse que vem | Não |
| **Remarcada** | A data mudou; o paciente ainda precisa confirmar a nova data | Não |
| **Realizada** | O atendimento aconteceu | Sim (a recepção pode corrigir) |
| **Não compareceu** | O paciente faltou. Na tela da recepção, aparece como "Não aconteceu" | Sim (a recepção pode corrigir) |
| **Cancelada** | A consulta foi cancelada e o horário voltou a ficar livre | Sim (não muda mais) |

Agendada, Confirmada e Remarcada são os status **em aberto**.

Além do status, cada consulta guarda a **resposta do paciente**: "Sem resposta", "Confirmou" ou "Cancelou".

## Diagrama dos status

```mermaid
stateDiagram-v2
    [*] --> Agendada: consulta marcada
    Agendada --> Confirmada: paciente confirma (depois do pedido)
    Agendada --> Remarcada: nova data
    Confirmada --> Remarcada: nova data
    Remarcada --> Confirmada: paciente confirma (depois de novo pedido)
    Agendada --> Cancelada
    Confirmada --> Cancelada
    Remarcada --> Cancelada
    Confirmada --> Realizada: equipe registra ou 1 h depois do horário
    Agendada --> Realizada: equipe registra
    Remarcada --> Realizada: equipe registra
    Confirmada --> NaoCompareceu: equipe registra
    Agendada --> NaoCompareceu: equipe registra ou 1 h depois do horário
    Remarcada --> NaoCompareceu: equipe registra ou 1 h depois do horário
    Realizada --> NaoCompareceu: recepção corrige (se não foi paga)
    NaoCompareceu --> Realizada: recepção corrige
    Cancelada --> [*]
    Realizada --> [*]
    NaoCompareceu --> [*]
    NaoCompareceu: Não compareceu
```

---

## Os momentos

O sistema conta o tempo a partir do horário marcado.

```mermaid
flowchart LR
    A["<b>Antes</b><br/>até o horário marcado<br/><br/>pedir confirmação<br/>confirmar<br/>remarcar<br/>cancelar"] --> B["<b>Em atendimento</b><br/>do horário até 1 hora depois<br/><br/>registrar Realizada<br/>ou Não compareceu"]
    B --> C["<b>Encerrada</b><br/>resultado registrado<br/>ou 1 hora depois<br/><br/>correção pela recepção<br/>pagamento do particular"]
```

| Momento | Quando | Paciente | Recepção | Médico |
|---|---|---|---|---|
| **Antes** | Até o horário marcado | Confirma (depois do pedido), remarca, cancela | Pede confirmação, remarca, cancela, registra o resultado | Só acompanha |
| **Em atendimento** | Do horário até 1 hora depois | Só acompanha | Registra o resultado | Registra o resultado |
| **Encerrada** | Resultado registrado, ou 1 hora depois do horário | Paga, se for particular | Corrige o resultado, lembra o pagamento | Só acompanha |

Pontos importantes:

- Depois que o horário começa, **ninguém cancela nem remarca**.
- O médico só registra o resultado no período **em atendimento**.
- A recepção pode registrar ou corrigir o resultado **a qualquer momento**.

---

## Passo a passo de uma consulta típica

```mermaid
sequenceDiagram
    autonumber
    actor P as Paciente
    actor R as Recepção
    actor M as Médico
    participant S as Sistema
    P->>S: Agenda a consulta
    S-->>P: E-mail "Consulta marcada" (status Agendada)
    R->>S: Pedir confirmação
    S-->>P: Notificação e e-mail "Confirme sua consulta"
    P->>S: Confirmar presença
    S-->>P: E-mail "Presença confirmada" (status Confirmada)
    S-->>P: Aviso "Sua consulta está chegando" (antecedência configurada)
    M->>S: Registra "Realizada" (durante o atendimento)
    S-->>P: Se particular: "Pagamento da consulta disponível"
```

1. **Marcação.** O paciente (ou a recepção) agenda. A consulta nasce **Agendada**, com resposta "Sem resposta", e ganha um código sequencial.
2. **Pedido de confirmação.** A recepção envia um único pedido. A partir daí, o paciente vê o botão para confirmar.
3. **Confirmação.** O paciente confirma e a consulta vira **Confirmada**.
4. **Aviso perto da consulta.** Quando faltam as horas da "Antecedência do lembrete", o paciente recebe o aviso.
5. **Atendimento.** No horário, a consulta entra **em atendimento**. O médico ou a recepção registra **Realizada** ou **Não compareceu**.
6. **Depois.** Se for particular e realizada, a cobrança é liberada. Se o paciente faltou, ele recebe o convite para agendar outro horário.

---

## Encerramento automático

Se ninguém registrar o resultado, **1 hora depois do horário** o sistema encerra a consulta sozinho:

| Status antes | Vira | O que acontece junto |
|---|---|---|
| Confirmada | **Realizada** | Se o paciente for particular, a cobrança é gerada e ele é avisado |
| Agendada ou Remarcada (sem confirmação) | **Não compareceu** | O paciente recebe "Sentimos sua falta" e o convite para remarcar |

O histórico registra "Encerrada automaticamente" e a recepção recebe o aviso "Consultas encerradas". A recepção ainda pode corrigir o resultado depois.

**Exemplo:** consulta às 10:00, confirmada, sem registro. Às 11:00 o sistema muda para Realizada.

---

## Remarcação

- Só antes do horário e sempre com o mesmo médico.
- A consulta vira **Remarcada**, a resposta volta para "Sem resposta" e o pedido de confirmação anterior deixa de valer.
- O aviso perto da consulta é enviado de novo para a nova data.
- O horário antigo fica livre e pode ser oferecido a quem está na [lista de espera](Lista-de-Espera).

## Correção do resultado

- A recepção troca "Realizada" por "Não compareceu" e vice-versa em **Gerenciar consulta**.
- Se a consulta deixa de ser realizada, a cobrança pendente é cancelada.
- Consulta **paga** não pode deixar de ser realizada.

## Histórico de alterações

Cada mudança fica registrada na consulta, com a data e uma descrição. Exemplos de registros:

- "Consulta criada (paciente)"
- "Pedido de confirmação enviado ao paciente"
- "Paciente confirmou presença"
- "Remarcada de [data antiga] para [data nova]"
- "Encerrada automaticamente como "Realizada" 1 hora após o horário"
- "Pagamento de R$ 150,00 via Pix (Stripe)"

A recepção vê o histórico em **Gerenciar consulta** > **Alterações registradas**. O administrador pode baixar o registro de todas as alterações em uma planilha.

---

## Como cada perfil vê a consulta

- **Paciente:** a consulta fica em **Próximas consultas** até o horário. Depois, vai para o **Histórico**. Se ainda não tiver resultado, aparece como "Aguardando registro".
- **Recepção:** vê as consultas do momento no quadro **Em atendimento: registre o resultado** do Dashboard, com o horário em que serão encerradas.
- **Médico:** vê em **Atendimentos de hoje** as consultas que ainda não foram encerradas.

Veja também: [Regras de negócio](Regras-de-Negocio) (RN05, RN06, RN11 a RN14) · [Pagamentos](Pagamentos) · [Comunicação com o paciente](Comunicacao-com-o-Paciente)
