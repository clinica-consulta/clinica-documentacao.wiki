# Segurança e privacidade

Um sistema de clínica guarda dados pessoais e de saúde. Por isso, a segurança e a privacidade foram pensadas desde o início. Esta página explica, em linguagem simples, como o sistema protege os dados. A base é a seção 11 do README da API.

---

## Resumo

| Aspecto | O que o sistema faz |
|---|---|
| **Senhas** | São guardadas embaralhadas (hash bcrypt), nunca em texto puro. Ninguém da equipe consegue ver a sua senha |
| **Sessão** | Depois do login, o site recebe um "passe" digital (token JWT) assinado e com prazo de validade |
| **Permissões** | Cada ação da API confere o perfil de quem está pedindo |
| **Isolamento** | Paciente e médico só acessam os próprios registros |
| **Redefinição de senha** | Código de uso único, guardado embaralhado, válido por 15 minutos e com limite de tentativas |
| **Pagamentos** | Dados de cartão ficam só com o Stripe; avisos de pagamento têm a assinatura conferida |
| **Segredos** | Chaves e senhas dos serviços ficam em configurações do servidor, fora do código |
| **Acesso ao servidor** | A API só aceita chamadas de sites autorizados (CORS) |
| **LGPD** | Só são coletados os dados necessários ao atendimento |

---

## Senhas

- A senha precisa ter **pelo menos 6 caracteres**.
- Ela é guardada com **hash**: um embaralhamento que não pode ser desfeito. Na hora do login, o sistema embaralha a senha digitada e compara os resultados.
- A senha nunca aparece em respostas da API nem em telas.
- Quem é cadastrado pela clínica (paciente pela recepção, médico ou usuário interno pelo administrador) recebe a **senha padrão da clínica** e deve trocá-la no primeiro acesso, em **Minha conta** > **Trocar senha**. Para trocar, é preciso informar a senha atual.

### Esqueci minha senha

1. A pessoa informa o e-mail. **O paciente informa também o CPF do cadastro**, para confirmar que é ele mesmo.
2. O sistema gera um **código de 6 dígitos**, que vale **15 minutos**.
3. O código é enviado por e-mail e guardado embaralhado.
4. Depois de **5 tentativas erradas**, o código é descartado.
5. Um código novo invalida o anterior.

Se o acesso estiver desativado, não é possível pedir o código.

## Sessão

- O login gera um token que vale, por padrão, **8 horas**.
- Depois desse prazo, o sistema pede para entrar de novo ("Sessão expirada ou inválida. Faça login novamente").
- Se o acesso for desativado, a pessoa deixa de conseguir usar o sistema, mesmo com uma sessão aberta.
- O botão **Sair** encerra a sessão no aparelho.

## Perfis e permissões

Cada perfil só faz o que precisa. A API confere a permissão em **cada** pedido, não só na tela.

| Ação | Paciente | Recepção | Médico | Administrador |
|---|---|---|---|---|
| Ver consultas | Só as dele | Todas | Só as dele | Todas |
| Agendar | Para si | Para qualquer paciente | — | Para qualquer paciente |
| Confirmar presença | Sim | — | — | — |
| Pedir confirmação | — | Sim | — | Sim |
| Remarcar e cancelar | As dele | Sim | — | Sim |
| Registrar o resultado | — | A qualquer momento | Só durante o atendimento | A qualquer momento |
| Cadastrar e editar pacientes | Só o próprio cadastro | Sim | — | Sim |
| Excluir paciente | — | Sim | — | Sim |
| Cadastrar médicos e ajustar horários | — | Sim | — | Sim |
| Excluir médico | — | — | — | Sim |
| Especialidades e convênios | — | — | — | Sim |
| Usuários internos | — | — | — | Sim |
| Configurações da clínica | — | Sim (na interface, só a antecedência do lembrete) | — | Sim |
| Enviar documentos médicos | — | — | Só aos pacientes dele | — |
| Ver indicadores | — | Sim | — | Sim |

Outras proteções:

- A lista de horários ocupados, que todos os perfis usam para montar a agenda, mostra só médico, data e hora. **Nenhum dado do paciente** vai junto.
- O médico só envia documentos para quem tem consulta com ele.
- O paciente só vê e altera o próprio cadastro.

## Pagamentos

- Os dados de cartão são digitados em um componente do próprio **Stripe** e vão direto para ele. A clínica não recebe nem guarda esses dados.
- O valor é definido pela API, não pelo site.
- Os avisos de pagamento enviados pelo Stripe têm a **assinatura conferida**, e a API ainda consulta o Stripe de novo antes de confirmar.

Mais detalhes em [Pagamentos](Pagamentos).

---

## LGPD em linguagem simples

A **LGPD** (Lei Geral de Proteção de Dados, Lei nº 13.709/2018) é a lei brasileira que diz como empresas podem usar dados pessoais. Dados de saúde são considerados **dados sensíveis** e pedem cuidado extra.

Como o sistema segue essa ideia:

| Princípio | No sistema |
|---|---|
| **Finalidade** | Os dados (nome, CPF, contato, convênio e consultas) são usados só para organizar o atendimento na clínica. É o que diz o texto de **Privacidade** no rodapé do site |
| **Necessidade (dados mínimos)** | O cadastro pede só o necessário: nome, CPF, telefone, e-mail, data de nascimento, convênio e, para quem tem convênio, a carteirinha |
| **Acesso restrito** | Cada perfil vê apenas o que precisa (tabela acima) |
| **Segurança** | Senhas embaralhadas, sessão com prazo, permissão por perfil, dados de pagamento fora do servidor |
| **Transparência** | Os links **Privacidade**, **Termos de Uso** e **Suporte** ficam no rodapé |
| **Direitos do titular** | O próprio paciente corrige os dados em **Meu perfil**. Para apagar os dados, ele fala com o suporte da clínica, e a recepção ou a administração faz a **exclusão definitiva** |

### Desativar ou excluir?

- **Desativar** mantém o histórico e só bloqueia novos agendamentos (RN09). Serve, por exemplo, para especialidades que deixaram de ser atendidas.
- **Excluir** apaga de vez o cadastro, o acesso, as consultas (inclusive as pagas), as notificações e as listas de espera (RN10). Atende ao pedido de quem quer ter os dados apagados. **Não dá para desfazer.**

> O README da API ainda descreve a LGPD como "preservação do histórico em vez de exclusão". Desde a API v1.12.0, a exclusão definitiva de pacientes e médicos passou a existir. Os trabalhos futuros incluem a exportação dos dados do paciente.

---

## Boas práticas para quem usa

1. Não compartilhe sua senha. A equipe da clínica nunca vai pedi-la.
2. Troque a senha padrão no primeiro acesso.
3. Clique em **Sair** quando usar um computador compartilhado.
4. Mantenha seu e-mail atualizado: é por ele que chegam o código de redefinição e os avisos.
5. Se receber um e-mail de redefinição que você não pediu, ignore. Sua senha continua a mesma.

## Trabalhos futuros (segurança)

Itens listados nos READMEs como próximos passos:

- limite de tentativas de login e renovação de sessão;
- aviso de sessão expirada na interface;
- exportação dos dados do paciente;
- logs estruturados, verificação de saúde do banco e rotina de backup.

Veja também: [Requisitos não funcionais](Requisitos-Nao-Funcionais) · [Regras de negócio](Regras-de-Negocio) · [Perguntas frequentes](Perguntas-Frequentes)
