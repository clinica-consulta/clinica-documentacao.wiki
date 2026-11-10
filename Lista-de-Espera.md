# Lista de espera

A lista de espera serve para quem quer um horário que **já está ocupado**. Se esse horário vagar, o sistema oferece a vaga automaticamente para o primeiro da lista.

Ela ajuda os dois lados:

- o **paciente** tem chance de conseguir o horário que prefere, sem ficar sem consulta;
- a **clínica** reaproveita os horários que vagam por cancelamento ou remarcação.

---

## Como funciona, em resumo

| Item | Regra |
|---|---|
| A lista é de quê? | De **um horário específico**: médico, data e hora |
| Quantas pessoas? | Até **5** por horário |
| O que o paciente precisa fazer? | Marcar um horário **livre** como **alternativa** |
| Quando o horário vaga? | O **primeiro** da lista recebe a oferta |
| Quanto tempo para decidir? | **2 horas**, ou até o horário começar (o que vier antes) |
| Se aceitar | A consulta alternativa **passa** para o horário desejado |
| Se recusar ou o prazo acabar | A vaga vai para o **próximo** da lista |

```mermaid
flowchart TD
    A[Horário desejado está ocupado] --> B[Paciente entra na lista<br/>e marca uma alternativa livre]
    B --> C{O horário vagou?<br/>cancelamento, remarcação ou troca}
    C -- não --> D[Paciente fica com a alternativa]
    C -- sim --> E[Primeiro da lista recebe a oferta<br/>portal e e-mail]
    E --> F{Resposta em até 2 horas}
    F -- Ficar com este horário --> G[Alternativa passa para o horário desejado<br/>o horário alternativo fica livre]
    F -- Não quero --> H[Sai da lista<br/>alternativa continua marcada]
    F -- prazo acabou --> I[Sai da lista<br/>alternativa continua marcada]
    H --> J[Vaga vai para o próximo]
    I --> J
    J --> E
    G --> K[Recepção pede a confirmação<br/>da nova data]
```

---

## Para o paciente

### Entrar na lista

1. Abra **Agendar consulta** e escolha especialidade, médico e dia.
2. Abaixo dos horários livres aparece o quadro **Horários ocupados · entre na lista de espera**.
3. Cada horário ocupado mostra a situação:
   - "Ocupado · lista vazia" ou "Ocupado · 2 na lista": dá para entrar;
   - "Lista cheia": já tem 5 pessoas;
   - "Você é o 2º": você já está nessa lista.
4. Toque no horário ocupado que você quer.
5. Escolha um horário **livre** como alternativa (pode ser em outro dia).
6. Toque em **Entrar na lista e marcar alternativa** e confirme.
7. A alternativa já fica marcada e aparece a mensagem "Você é o Nº da lista de espera".

Se mudar de ideia antes de confirmar, toque em **Não quero entrar na lista**.

### Acompanhar

Na tela **Início** aparece o quadro **Lista de espera**, com:

- o dia, a hora e o médico que você está esperando;
- a sua posição ("Você é o 2º da lista");
- a consulta alternativa marcada.

Para sair, toque em **Sair da lista**. A alternativa continua marcada.

### Quando chegar a sua vez

1. Você recebe a notificação e o e-mail **"O horário que você esperava vagou"**, com o horário-limite para responder.
2. Na tela **Início**, o quadro fica destacado: "O horário vagou e está reservado para você até as [hora]".
3. Toque em **Ficar com este horário** para trocar, ou em **Não quero** para manter a alternativa.

Se aceitar:

- a sua consulta alternativa passa para o horário que você queria;
- o horário alternativo fica livre para outras pessoas;
- você recebe o e-mail "Você ficou com o horário da lista de espera";
- a recepção vai pedir a confirmação da nova data.

Se não responder a tempo, você recebe "Prazo do horário da lista de espera terminou". Sua alternativa continua marcada.

### Quando não é possível entrar

- O horário já passou.
- O horário está livre (é só agendar direto).
- Você já tem consulta nesse horário.
- Você já está nessa lista.
- A lista já tem 5 pessoas.
- Você não pode agendar essa especialidade (por exemplo, o convênio não cobre ou a carteirinha venceu).

---

## Para a recepção

### Tela Fila de espera

A tela mostra as listas **agrupadas por horário**, na ordem do dia e da hora. No topo:

| Número | O que conta |
|---|---|
| **Esperando** | Pacientes nas listas |
| **Vagas oferecidas** | Ofertas aguardando resposta |
| **Horários com lista** | Horários que têm pelo menos uma pessoa esperando |

Em cada horário aparece "N/5 na lista" e, para cada paciente: a posição, a consulta alternativa, desde quando está na lista e, se for o caso, **Vaga oferecida até [hora]**.

### Colocar um paciente na lista

1. Clique em **Adicionar à fila**.
2. Escolha o **Paciente**, o **Médico** e a **Data**.
3. Em **Horário ocupado**, escolha o horário (cada opção mostra quantos já estão na lista).
4. Clique em **Adicionar à lista**.

Pela recepção, a alternativa **não é obrigatória**. Isso atende, por exemplo, o paciente que já combinou outro horário por telefone. Se ele aceitar a vaga e não tiver alternativa, o sistema marca uma consulta nova no horário desejado.

### Tirar da lista ou recusar a vaga

- **Remover:** tira o paciente da lista.
- **Recusar vaga:** aparece para quem está com a vaga oferecida. A vaga passa para o próximo.

### Avisos que a recepção recebe

- "Entrada na lista de espera" — com o nome, o horário e a posição.
- "Horário da lista de espera aceito" — com o horário novo e o horário que foi liberado.

---

## Detalhes do funcionamento

- **Quando a vaga aparece:** quando a consulta que ocupava o horário é **cancelada**, **remarcada** para outra data, ou quando alguém aceita a oferta de outra lista e libera o horário alternativo.
- **Reserva:** enquanto a oferta vale, o horário aparece como ocupado para os outros pacientes. Só quem recebeu a oferta consegue ficar com ele.
- **Prazo:** 2 horas a partir da oferta, mas nunca depois do início da consulta.
- **Corrente:** ao aceitar, o horário alternativo que vagou também pode ser oferecido à lista dele.
- **Limpeza automática:** entradas de horários que já passaram saem da lista sozinhas.
- **Ordem:** a lista segue a ordem de chegada. O sistema tem um campo de prioridade ("Alta" passa na frente), mas na versão atual não há como marcar essa prioridade.
- **Entradas antigas:** antes da versão 1.13.0 da API, a lista era por especialidade. Essas entradas antigas aparecem separadas em **Entradas antigas (por especialidade)** e só podem ser removidas.

Veja também: [Regras de negócio](Regras-de-Negocio) (RN16 e RN17) · [Guia do paciente](Guia-do-Paciente) · [Guia da recepção](Guia-da-Recepcao)
