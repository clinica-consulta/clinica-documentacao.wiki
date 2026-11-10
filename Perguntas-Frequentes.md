# Perguntas frequentes

Respostas curtas para as dúvidas mais comuns. Os links levam para a explicação completa.

---

## Para pacientes

### Marquei a consulta. Ela já está confirmada?

Ainda não. Toda consulta nasce como **Agendada**. Perto da data, a recepção envia um **pedido de confirmação**, e aí aparece o botão **Confirmar** (ou **Confirmar presença**) para você. Veja [Guia do paciente](Guia-do-Paciente#6-confirmar-a-presença).

### Por que não aparece o botão de confirmar?

Porque a recepção ainda não enviou o pedido de confirmação. O botão só aparece depois desse pedido.

### O que acontece se eu não confirmar?

Se a consulta não for confirmada e ninguém registrar o atendimento, 1 hora depois do horário o sistema registra que você **não compareceu**. Você recebe um convite para agendar um novo horário.

### Por que não consigo agendar uma especialidade?

O quadro **Elegibilidade não confirmada** explica o motivo. Os mais comuns:

- o seu convênio não cobre essa especialidade;
- a carteirinha do convênio venceu antes do dia da consulta;
- a carteirinha não está cadastrada (falta número, plano ou validade);
- o convênio não é mais aceito pela clínica.

Atualize o convênio e a carteirinha em **Meu perfil** ou fale com a recepção.

### Por que não aparecem horários para hoje de manhã?

Para o dia de hoje, só aparecem horários que ainda não passaram. Os dias sem horários livres ficam apagados no calendário.

### Posso cancelar ou remarcar em cima da hora?

Sim, até o horário da consulta. Depois que o horário começa, não é mais possível cancelar nem remarcar.


### Posso trocar de médico ao remarcar?

Não. A remarcação muda só a data e o horário, com o mesmo médico. Para outro médico, cancele e agende de novo.

### O horário que eu queria está ocupado. E agora?

Entre na **lista de espera** desse horário e marque um horário livre como alternativa. Se o horário vagar e for a sua vez, você recebe o aviso e tem até 2 horas para escolher **Ficar com este horário**. Veja [Lista de espera](Lista-de-Espera).

### Quem precisa pagar pelo site?

Só pacientes **particulares**, e só depois que a consulta é realizada. Quem tem convênio não recebe cobrança. Veja [Pagamentos](Pagamentos).

### Paguei com Pix e ainda aparece "aguardando confirmação".

Pix e boleto podem levar alguns instantes para compensar. Quando o pagamento for confirmado, você recebe a notificação "Pagamento confirmado". Não é preciso pagar de novo.

### O pagamento é de verdade?

Depende de como a clínica configurou o sistema. Com o Stripe configurado, o pagamento é processado pelo Stripe. Sem o Stripe, o site usa um modo simulado e nada é cobrado.

### Esqueci minha senha.

Na tela de acesso, toque em **Esqueci minha senha**, informe o e-mail e o CPF e use o código de 6 números que chega por e-mail. Ele vale 15 minutos.

### Não recebi o código por e-mail.

Confira a caixa de spam e se o e-mail digitado é o mesmo do cadastro. Se a clínica não tiver o envio de e-mail configurado, o código aparece na própria tela.

### Como apago os meus dados?

Fale com o suporte da clínica (link **Suporte** no rodapé). A recepção ou a administração pode excluir o seu cadastro de vez, com todas as consultas e notificações. Veja [Segurança e privacidade](Seguranca-e-Privacidade).

### Onde estão meus atestados e receitas?

Na tela **Início**, em **Atestados e receitas**, e também nas **Notificações**. Use **Imprimir** para imprimir.

---

## Para a recepção

### Posso confirmar a consulta pelo paciente?

Não. Só o próprio paciente confirma. A recepção envia o **pedido de confirmação**, uma vez por consulta. Veja [Guia da recepção](Guia-da-Recepcao#4-pedir-a-confirmação).

### Enviei o pedido de confirmação e o botão sumiu. Posso enviar de novo?

Não. Cada consulta recebe um único pedido. Se a consulta for remarcada, a nova data pede um novo pedido.

### Registrei o resultado errado. Como corrijo?

Abra a consulta em **Gerenciar** e use **Mudar para realizada** ou **Mudar para não aconteceu**. Uma consulta já paga não pode virar "não aconteceu".

### Por que não consigo cancelar uma consulta?

Porque o horário dela já começou. A partir desse momento, registre se a consulta foi realizada ou se não aconteceu.

### O sistema mudou o status da consulta sozinho. Por quê?

É o encerramento automático: 1 hora depois do horário, sem resultado registrado, a consulta confirmada vira "Realizada" e a não confirmada vira "Não compareceu". Veja [Ciclo da consulta](Ciclo-da-Consulta#encerramento-automático).

### O botão "Lembrar pagamento" está desabilitado.

O lembrete de pagamento só pode ser enviado uma vez a cada 24 horas por consulta. O botão mostra a partir de quando dá para enviar de novo.

### Como registro um pagamento feito no balcão?

Abra a consulta em **Gerenciar consulta**, escolha a forma de pagamento (dinheiro, Pix, cartão de crédito ou débito) e toque em **Registrar pagamento**. O paciente recebe o aviso de pagamento confirmado. Veja [Pagamentos](Pagamentos#o-que-a-recepção-pode-fazer).

### Qual a diferença entre desativar e excluir um paciente?

Desativar mantém o histórico e só impede novos agendamentos. Excluir apaga tudo de vez (cadastro, acesso, consultas, inclusive as pagas, e notificações) e não dá para desfazer. Na versão atual, a ação disponível no cadastro é **Excluir paciente**; pacientes já inativos podem ser reativados.

### O paciente cadastrado pela recepção consegue entrar no portal?

Sim. O cadastro pela recepção cria o acesso com a senha padrão da clínica. Oriente o paciente a trocá-la em **Minha conta**.

### Posso pôr um paciente na lista de espera sem marcar a alternativa?

Sim, pela tela **Fila de espera** > **Adicionar à fila**. Pelo portal, o paciente sempre precisa marcar uma alternativa.

---

## Para médicos

### Por que os botões "Realizada" e "Não compareceu" não aparecem?

O médico só registra o resultado do horário da consulta até 1 hora depois. Antes do horário, os botões não aparecem; depois de 1 hora, a consulta é encerrada automaticamente.

### Como mudo meus horários de atendimento?

A tela **Meus horários** é só para consulta. Use **Solicitar Bloqueio** ou **Falar com Administração**; a recepção ou a administração faz a mudança.

### Posso enviar um atestado para qualquer paciente?

Não. Só para pacientes que têm consulta com você.

---

## Para a administração

### Excluí um médico por engano. Dá para recuperar?

Não. A exclusão apaga o cadastro, o acesso, os bloqueios e todas as consultas do médico, inclusive as pagas. Por isso a tela mostra quantas consultas serão apagadas antes de confirmar.

### Mudei o valor da consulta. As cobranças antigas mudam?

Não. Cada cobrança guarda o valor do momento em que foi gerada. O novo valor vale para as próximas.

### Um convênio sem especialidades marcadas cobre o quê?

Cobre todas as especialidades.

### Por que o e-mail da clínica aparece sem foto na caixa de entrada?

A foto ao lado do nome do remetente vem da conta de e-mail usada para enviar, não do sistema. A logo da clínica aparece dentro do e-mail. Veja [Comunicação com o paciente](Comunicacao-com-o-Paciente#sobre-a-foto-do-remetente).

---

## Gerais

### O site demorou para abrir. É normal?

A API está no plano gratuito do Render, que desliga o servidor depois de um tempo sem uso. O primeiro acesso depois disso pode demorar alguns segundos.

### Funciona no celular?

Sim. O site se adapta a celular, tablet e computador. No celular, o menu fica na parte de baixo da tela.

### Onde encontro a documentação técnica?

Nas wikis técnicas: [API](https://github.com/clinica-consulta/clinica-backend/wiki) e [interface](https://github.com/clinica-consulta/clinica-frontend/wiki).
