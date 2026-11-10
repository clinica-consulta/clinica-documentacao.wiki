# Comunicação com o paciente

O sistema conversa com o paciente por dois caminhos:

- **Notificações no portal:** aparecem no sino e na tela **Notificações**, com contador de não lidas. Algumas têm botões de ação.
- **E-mails:** chegam na caixa de entrada do paciente, com o visual da clínica.

O objetivo é simples: lembrar o paciente, evitar faltas e levá-lo direto para a ação certa (confirmar, pagar, remarcar).

---

## Linha do tempo das mensagens

```mermaid
flowchart TD
    A[Consulta marcada] -->|e-mail| A1["Consulta marcada"]
    A --> B[Recepção pede a confirmação]
    B -->|portal + e-mail| B1["Confirme sua consulta"]
    B1 --> C[Paciente confirma]
    C -->|portal + e-mail| C1["Consulta confirmada / Presença confirmada"]
    C1 --> D[Chega a antecedência configurada]
    D -->|portal + e-mail| D1["Sua consulta está chegando<br/>ou Sua consulta é hoje"]
    D1 --> E{Resultado}
    E -->|Realizada + particular| F["Pagamento da consulta disponível"]
    F -->|se a recepção lembrar| F1["Lembrete de pagamento"]
    F --> F2["Pagamento confirmado"]
    E -->|Não compareceu| G["Sentimos sua falta<br/>Vamos agendar um novo horário?"]
```

---

## Mensagens enviadas ao paciente

| Quando | Notificação no portal | E-mail (assunto) | Botão do e-mail |
|---|---|---|---|
| A consulta é marcada | "Informações da consulta" | "Consulta marcada" | Abrir o portal do paciente |
| A recepção pede a confirmação | "Confirme sua consulta" | "Confirme sua consulta" | Confirmar presença |
| O paciente confirma | "Consulta confirmada" | "Presença confirmada" | Abrir o portal do paciente |
| Faltam as horas da antecedência | "Sua consulta está chegando" ou "Sua consulta é hoje" | O mesmo título | Ver minha consulta |
| A consulta é remarcada | "Consulta remarcada" | "Consulta remarcada" | Abrir o portal do paciente |
| A consulta é cancelada | — | "Consulta cancelada" | Agendar novo horário |
| O paciente faltou | "Sentimos sua falta" (botão **Agendar novo horário**) | "Vamos agendar um novo horário?" | Agendar novo horário |
| Consulta particular realizada | "Pagamento da consulta disponível" (botão **Pagar**) | "Pagamento da consulta disponível" | Pagar consulta |
| A recepção lembra o pagamento | "Lembrete de pagamento" (botão **Pagar**) | "Lembrete de pagamento" | Pagar consulta |
| O pagamento é confirmado | "Pagamento confirmado" (com o comprovante) | — | — |
| O horário da lista de espera vagou | "O horário que você esperava vagou" (botão **Ficar com este horário**) | "O horário que você esperava vagou" | Ficar com este horário |
| O paciente aceita a vaga da lista | — | "Você ficou com o horário da lista de espera" | Ver minha consulta |
| O prazo da oferta acabou | "Prazo do horário da lista de espera terminou" | — | — |
| O médico envia um documento | Atestado, receita ou pedido de exame (botão **Imprimir**) | — | — |
| O paciente pede para redefinir a senha | — | "Código para redefinir sua senha" | (o código aparece em destaque) |

O assunto dos e-mails da consulta termina com o número da consulta, por exemplo: "Consulta marcada · consulta #125".

---

## O aviso perto da consulta ("aviso do dia")

É o lembrete automático que chega pouco antes da consulta.

- **Quando chega:** quando faltam as horas escolhidas em **Antecedência do lembrete** (1, 2, 3, 6, 12, 24 ou 48 horas). O padrão é 24 horas. A recepção e o administrador podem mudar essa opção.
- **O que diz:** "Sua consulta de [especialidade] é [dia] às [hora]. Chegue com 15 minutos de antecedência." O e-mail lembra também de levar um documento com foto e, se o paciente ainda não confirmou, de confirmar a presença pelo portal.
- **Título:** "Sua consulta é hoje" (se for no mesmo dia) ou "Sua consulta está chegando".
- **Quantas vezes:** uma vez por data marcada. Se a consulta for remarcada, a nova data recebe outro aviso.
- **Quando não chega:** se a consulta for marcada quando o prazo do aviso já começou. Exemplo: com antecedência de 24 horas, uma consulta marcada hoje para amanhã cedo não recebe o aviso, porque o e-mail "Consulta marcada" acabou de chegar.

> O aviso perto da consulta é diferente do **pedido de confirmação**. O pedido é enviado pela recepção, uma vez, e libera o botão de confirmar. O aviso é automático e só lembra da consulta.

---

## Como são os e-mails

Todos os e-mails seguem o mesmo modelo, com o visual da clínica:

1. **Cabeçalho** com a logo da clínica.
2. **Saudação** com o nome do paciente e a mensagem principal.
3. **Quadro de detalhes** da consulta: código, especialidade, profissional, data (com o dia da semana), horário e local ("[nome da clínica] · presencial"). Nos e-mails de pagamento, também o valor.
4. **Botão** que leva para a página certa do portal (por exemplo, "Confirmar presença" ou "Pagar consulta").
5. **Observação** curta, por exemplo: "Se não puder ir, cancele pelo portal para liberar o horário para outro paciente."
6. **Rodapé** com o nome, o telefone e o e-mail da clínica (definidos em **Configurações**).

Cada e-mail vai também em versão de texto simples, para programas de e-mail que não mostram o visual.

### Sobre a foto do remetente

A **logo** aparece dentro do e-mail, no cabeçalho. Já a **foto redonda ao lado do nome do remetente**, na lista da caixa de entrada (Gmail, Outlook e outros), **não é controlada pelo sistema**. Ela depende da conta de e-mail usada como remetente: o programa de e-mail mostra a foto do perfil dessa conta, ou só a inicial do nome quando a conta não tem foto. Para mostrar a logo ali, a clínica precisa configurar a foto de perfil na própria conta de e-mail remetente.

---

## Quem envia os e-mails

A API envia os e-mails por um destes caminhos:

- **Brevo:** serviço de envio de e-mail usado na versão publicada (o plano gratuito do Render bloqueia o envio por SMTP).
- **SMTP:** um servidor de e-mail comum (por exemplo, uma conta Gmail), usado para rodar no computador.

Se nenhum dos dois estiver configurado, **nenhum e-mail é enviado**, mas as notificações do portal continuam funcionando. Na recuperação de senha, o código aparece na própria tela.

Um problema no envio de um e-mail não impede a ação. Exemplo: se o e-mail de "Consulta cancelada" falhar, a consulta é cancelada mesmo assim.

---

## Notificações da equipe

A equipe também recebe notificações no portal:

| Notificação | Recepção | Médico | Administrador |
|---|---|---|---|
| "Informações da consulta" (consulta nova) | Sim | Sim (as dele) | |
| "Consulta confirmada" | Sim | Sim (as dele) | |
| "Consulta remarcada" | Sim | Sim (as dele) | |
| "Horário liberado" (cancelamento) | Sim | | Sim |
| "Pedidos de confirmação enviados" | Sim | | |
| "Consultas encerradas" (encerramento automático) | Sim | | |
| "Entrada na lista de espera" | Sim | | |
| "Horário da lista de espera aceito" | Sim | | |
| "Pagamento recebido" | Sim | | Sim |
| "Solicitação de bloqueio" e "Ajuste de grade solicitado" (enviados pelo médico) | | | Sim |

Veja também: [Ciclo da consulta](Ciclo-da-Consulta) · [Lista de espera](Lista-de-Espera) · [Pagamentos](Pagamentos)
