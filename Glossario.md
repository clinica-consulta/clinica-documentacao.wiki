# Glossário

Termos usados no sistema e nesta wiki, em ordem alfabética.

---

| Termo | Significado |
|---|---|
| **Agendada** | Status de uma consulta recém-marcada, ainda sem confirmação do paciente. |
| **Alternativa (consulta alternativa)** | Horário livre que o paciente marca ao entrar na [lista de espera](Lista-de-Espera), para não ficar sem consulta. Se ele ficar com o horário desejado, a alternativa passa para esse horário. |
| **Antecedência do lembrete** | Quantas horas antes da consulta o paciente recebe o aviso automático ("Sua consulta está chegando"). Opções: 1, 2, 3, 6, 12, 24 ou 48 horas. O padrão é 24. |
| **API** | A parte "invisível" do sistema, o servidor. Guarda os dados, aplica as regras e responde ao site. Fica em https://clinica-senai-api.onrender.com. |
| **Aviso do dia (aviso perto da consulta)** | Notificação e e-mail automáticos enviados quando chega a antecedência configurada. Título: "Sua consulta é hoje" ou "Sua consulta está chegando". |
| **Bloqueio** | Período em que um médico não atende (férias, congresso, folga). Nenhuma consulta pode ser marcada nesse intervalo. |
| **Canal** | Por onde a consulta foi marcada: "Paciente" (pelo portal) ou "Recepção". |
| **Cancelada** | Status de uma consulta cancelada. O horário volta a ficar livre e a consulta não pode mais ser alterada. |
| **Carteirinha** | Cartão do convênio do paciente. O sistema pede três dados: número, plano e validade. Com a carteirinha vencida no dia da consulta, não é possível agendar pelo convênio. |
| **Ciclo da consulta** | O caminho de uma consulta, da marcação ao encerramento. Ver [Ciclo da consulta](Ciclo-da-Consulta). |
| **Cobertura** | Lista de especialidades que um convênio paga. Se o convênio não cobre a especialidade, o agendamento é bloqueado. |
| **Código da consulta** | Número sequencial de cada consulta (por exemplo, #125). Aparece nos e-mails e na tela da recepção. |
| **Código de redefinição** | Código de 6 dígitos enviado por e-mail para criar uma nova senha. Vale 15 minutos. |
| **Confirmada** | Status da consulta depois que o paciente confirma a presença. |
| **Convênio** | Plano de saúde aceito pela clínica. Cada convênio cobre algumas especialidades (ou todas, se nenhuma for marcada). |
| **Dashboard** | Tela inicial da recepção, com o resumo do dia. |
| **Desativar** | "Pausar" um cadastro ou especialidade. O histórico continua, mas não é possível marcar novas consultas. |
| **Elegibilidade** | Conferência que o sistema faz antes de agendar: cadastro ativo, especialidade ativa, convênio aceito, carteirinha válida e cobertura da especialidade. "Elegibilidade confirmada" quer dizer que pode agendar. |
| **Em atendimento** | Momento da consulta que vai do horário marcado até 1 hora depois. É quando o médico registra o resultado. |
| **Encerramento automático** | Quando ninguém registra o resultado, 1 hora depois do horário o sistema encerra a consulta sozinho: confirmada vira "Realizada"; sem confirmação vira "Não compareceu". |
| **Especialidade** | Área médica atendida pela clínica (por exemplo, Cardiologia). Cada médico tem uma especialidade. |
| **Excluir** | Apagar de vez um cadastro de paciente ou médico, com login, consultas (inclusive as pagas), notificações e listas de espera. Não dá para desfazer. |
| **Expediente** | Dias e horários em que o médico atende, configurados para cada dia da semana. |
| **Fila de espera** | Nome da tela da recepção que mostra as [listas de espera](Lista-de-Espera). |
| **Gerenciar consulta** | Janela da recepção que mostra tudo sobre uma consulta e as ações possíveis naquele momento. |
| **Histórico de alterações** | Registro de cada mudança em uma consulta, com data e descrição. Aparece em "Alterações registradas". |
| **Interface (site)** | A parte do sistema que as pessoas veem e usam: https://gestao-consultas.vercel.app. |
| **Lembrete de pagamento** | Aviso que a recepção envia ao paciente particular com pagamento pendente, no máximo uma vez a cada 24 horas. |
| **LGPD** | Lei Geral de Proteção de Dados (Lei nº 13.709/2018), que regula o uso de dados pessoais no Brasil. |
| **Lista de espera** | Lista de até 5 pacientes esperando um horário que já está ocupado. Ver [Lista de espera](Lista-de-Espera). |
| **Modo simulado (demonstração)** | Funcionamento do pagamento quando o Stripe não está configurado: nada é cobrado de verdade. |
| **Não compareceu** | Status de uma consulta em que o paciente faltou. Na tela da recepção, o botão aparece como "Não aconteceu"; no celular do médico, como "Ausente". |
| **Notificação** | Aviso que aparece no sino do portal. Pode ter um botão de ação, como "Pagar" ou "Ficar com este horário". |
| **Oferta (vaga oferecida)** | Quando um horário da lista de espera vaga, o primeiro da lista recebe a oferta. O horário fica reservado para ele por 2 horas (ou até começar). |
| **Particular** | Paciente sem convênio, que paga a consulta. A cobrança só é gerada depois que a consulta é realizada. |
| **Pedido de confirmação** | Mensagem (portal e e-mail) que a recepção envia para o paciente confirmar a presença. Cada consulta recebe um único pedido. Só depois dele aparece o botão de confirmar. No código da API, é chamado de "lembrete". |
| **Perfil** | Tipo de acesso: paciente, recepção, médico (profissional) ou administrador. |
| **Portal do paciente** | A área do site usada pelo paciente. |
| **Prontuário** | Na área médica, o histórico de consultas de um paciente com aquele médico. |
| **Realizada** | Status de uma consulta que aconteceu. |
| **Release** | Uma versão publicada do sistema, identificada por um número (por exemplo, v1.13.0) e com a lista do que mudou. Ver [Histórico de versões](Historico-de-Versoes). |
| **Remarcada** | Status de uma consulta que mudou de data. Precisa de nova confirmação. |
| **Resposta do paciente** | Situação da confirmação: "Sem resposta", "Confirmou" ou "Cancelou". |
| **Senha padrão** | Senha inicial dada pela clínica a quem é cadastrado pela equipe. Deve ser trocada no primeiro acesso. |
| **Status** | Situação da consulta: Agendada, Confirmada, Remarcada, Realizada, Cancelada ou Não compareceu. |
| **Stripe** | Empresa que processa os pagamentos on-line (Pix, cartão e boleto). |
| **Token (sessão)** | "Passe" digital que o site recebe depois do login. Vale 8 horas por padrão. |
| **Versionamento semântico** | Forma de numerar as versões: MAIOR.MENOR.CORREÇÃO. Ver [Gestão do projeto](Gestao-do-Projeto). |
| **Webhook** | Aviso automático que o Stripe envia à API quando um pagamento muda de situação. |

Veja também: [Perguntas frequentes](Perguntas-Frequentes) · [Regras de negócio](Regras-de-Negocio)
