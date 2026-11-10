# Pagamentos

O sistema cobra **apenas a consulta particular**, e **só depois** que ela é realizada. O paciente paga dentro do próprio site, sem ser levado para outra página. Quem processa o pagamento é o **Stripe**, uma empresa especializada em pagamentos on-line.

---

## Quem paga e quando

| Situação | Tem cobrança? |
|---|---|
| Paciente com convênio | **Não.** A consulta é coberta pelo convênio |
| Paciente particular, consulta ainda não realizada | **Ainda não.** A cobrança só nasce depois do atendimento |
| Paciente particular, consulta **Realizada** | **Sim.** A cobrança é gerada na hora |
| Paciente particular, consulta **Não compareceu** ou **Cancelada** | **Não** |

A cobrança é gerada quando a consulta vira "Realizada", seja pelo registro do médico ou da recepção, seja pelo [encerramento automático](Ciclo-da-Consulta#encerramento-automático) de uma consulta confirmada.

## Quanto custa

O valor é o **Valor da consulta particular (R$)**, definido pelo administrador em **Configurações**. Cada cobrança guarda o valor do momento em que foi gerada.

Por segurança, o valor é sempre definido pela API. O site do paciente não informa o valor, e um pagamento com valor menor que o cobrado não é aceito.

---

## Formas de pagamento

O formulário mostra as formas de pagamento ativas na conta da clínica no Stripe:

| Forma | Como funciona no site |
|---|---|
| **Pix** | Aparecem o QR Code e o código "copia e cola" (botão **Copiar código**) |
| **Cartão de crédito ou débito** | O paciente digita os dados no formulário do Stripe. Se o banco pedir autenticação, ela abre na própria página |
| **Boleto** | O boleto é gerado e mostrado na página |
| **Carteiras digitais** | Apple Pay, Google Pay e Link, quando disponíveis no aparelho |

---

## Passo a passo do paciente

1. Depois da consulta, chega a notificação e o e-mail **"Pagamento da consulta disponível"**, com o valor.
2. O paciente toca em **Pagar R$ ...** na notificação, ou abre **Detalhes** da consulta na tela Início.
3. Abre a janela de pagamento, com o formulário do Stripe ("Carregando o pagamento seguro...").
4. O paciente escolhe a forma de pagamento e conclui.
5. Aparece o **comprovante**, com consulta, profissional, data, valor e código.
6. O paciente recebe a notificação **"Pagamento confirmado"**. A recepção e o administrador recebem **"Pagamento recebido"**.

### Pix e boleto

Pix e boleto podem levar um tempo para compensar. Enquanto isso:

- a janela mostra **"Pagamento aguardando confirmação"**;
- a recepção vê "aguardando compensação" nos dados de pagamento da consulta;
- se o paciente tentar pagar de novo, o sistema avisa que o pagamento já foi enviado.

Quando o dinheiro cai, o Stripe avisa a API e o paciente recebe "Pagamento confirmado".

### Pagamento recusado

Se o pagamento não for aprovado, aparece "Pagamento não aprovado". Nada é cobrado e o paciente pode tentar outra forma de pagamento.

---

## Como funciona por dentro

```mermaid
sequenceDiagram
    autonumber
    actor E as Médico ou recepção
    actor P as Paciente
    participant W as Site
    participant A as API
    participant S as Stripe
    E->>A: Registra a consulta como "Realizada"
    A->>A: Gera a cobrança (só particular), com o valor das configurações
    A-->>P: Notificação e e-mail "Pagamento da consulta disponível"
    P->>W: Toca em "Pagar"
    W->>A: Pede a abertura do pagamento
    A->>S: Cria a sessão de pagamento com o valor da clínica
    S-->>W: Formulário de pagamento dentro do site
    P->>S: Paga (Pix, cartão, boleto...)
    S->>A: Aviso assinado de pagamento (webhook)
    A->>S: Confere a sessão de novo, direto no Stripe
    A-->>P: Notificação "Pagamento confirmado"
    A-->>W: Situação atualizada e comprovante
```

Decisões de segurança:

- **Os dados do cartão não passam pela clínica.** Eles são digitados em um componente do Stripe e vão direto para ele.
- **A confirmação não depende do navegador do paciente.** O Stripe avisa a API por um canal próprio (webhook), com assinatura conferida. Mesmo assim, a API sempre consulta o Stripe de novo antes de dar o pagamento como pago.
- **Sem pagamento duplicado.** Avisos repetidos do Stripe não geram dois pagamentos.

---

## O que a recepção pode fazer

- **Ver a situação** em **Gerenciar consulta** > **Dados da consulta** > **Pagamento**: "Pendente", "Pago", o valor, a forma de pagamento e se está aguardando compensação.
- **Lembrar o pagamento:** em consultas realizadas com cobrança pendente, o botão **Lembrar pagamento** envia a notificação e o e-mail "Lembrete de pagamento". Ele só pode ser usado **uma vez a cada 24 horas** por consulta.
- **Corrigir o resultado:** se a consulta deixar de ser realizada, a cobrança pendente é cancelada. Uma consulta **já paga** não pode deixar de ser realizada.

> A API também aceita o registro de um pagamento feito no balcão (Pix, cartão de crédito, cartão de débito ou dinheiro), com o comprovante gerado pelo sistema. Na interface, a recepção faz esse registro no **Gerenciar consulta**, com o botão **Registrar pagamento**.

---

## Modo de demonstração

Quando as chaves do Stripe não estão configuradas na API, o pagamento funciona em **modo simulado**:

- o paciente escolhe a forma de pagamento e o site simula a aprovação;
- nenhum valor é cobrado de verdade e os dados de cartão não são enviados nem guardados;
- a consulta fica como "Pago" e o comprovante é gerado normalmente.

Quando o Stripe está em modo de teste, os pagamentos usam os dados de teste do próprio Stripe e também não cobram valores reais.

---

## Dados guardados de cada pagamento

| Informação | Exemplo |
|---|---|
| Situação | Pendente ou Pago |
| Valor | R$ 150,00 |
| Forma de pagamento | Pix, cartão de crédito, boleto... |
| Onde foi pago | Stripe (on-line) ou Recepção (presencial ou simulado) |
| Comprovante e data | Código do comprovante e data do pagamento |
| Situação no Stripe | Por exemplo, "aguardando confirmação" para Pix ou boleto |
| Último lembrete | Data do último "Lembrete de pagamento" |

Veja também: [Regras de negócio](Regras-de-Negocio) (RN07, RN08 e RN13) · [Guia do paciente](Guia-do-Paciente#10-pagar-a-consulta-particular) · [Segurança e privacidade](Seguranca-e-Privacidade)
