# Gestão de Consultas

**Projeto Integrador · SENAI**

Bem-vindo à wiki geral do **Gestão de Consultas**, um sistema web para clínicas médicas. Aqui você encontra a visão do sistema inteiro: como usar cada área, quais são as regras da clínica, os requisitos e os casos de uso.

Esta wiki foi escrita para dois públicos:

- **Quem usa o sistema:** pacientes, recepção, médicos e administração. Os guias explicam o passo a passo, sem termos técnicos.
- **Quem avalia o projeto:** professores e banca. As páginas de requisitos, regras, casos de uso e gestão mostram como o produto foi pensado e construído.

> As explicações técnicas (instalação, rotas da API, código da interface) ficam nas wikis técnicas de cada repositório. Veja os links abaixo.

---

## O que o sistema faz

O Gestão de Consultas reúne em um só lugar tudo o que acontece com uma consulta, do agendamento ao pagamento:

- O **paciente** cria a conta, vê os horários livres e agenda sozinho, pelo celular ou pelo computador.
- A **recepção** acompanha a agenda de todos os médicos, pede a confirmação de presença, remarca, cancela e cuida da lista de espera.
- O **médico** vê a agenda do dia, registra se a consulta aconteceu e envia atestados, receitas e pedidos de exame.
- A **administração** configura a clínica (médicos, especialidades, convênios, horários, valor da consulta) e acompanha os indicadores.

## O problema que ele resolve

Em muitas clínicas, a marcação ainda é feita por telefone, planilha ou agenda de papel. Isso causa:

1. **Faltas:** o paciente esquece a consulta, não avisa, e o horário fica vazio.
2. **Informação espalhada:** agenda, cadastro, avisos e cobrança ficam em ferramentas diferentes.
3. **Erros de agenda:** dois pacientes no mesmo horário, consulta marcada fora da cobertura do convênio, histórico perdido.

O sistema ataca esses pontos com:

- horários livres calculados automaticamente (sem marcação dupla);
- conferência do convênio e da carteirinha antes de agendar;
- pedido de confirmação, aviso perto da consulta e convite para remarcar depois de uma falta;
- lista de espera que reaproveita horários que vagam;
- pagamento on-line da consulta particular dentro do próprio site;
- histórico de todas as alterações de cada consulta.

---

## Links do projeto

| O quê | Link |
|---|---|
| Site (interface web) | https://gestao-consultas.vercel.app |
| API (servidor) | https://clinica-senai-api.onrender.com |
| Repositório da API | https://github.com/clinica-consulta/clinica-backend |
| Repositório da interface | https://github.com/clinica-consulta/clinica-frontend |
| Repositório desta documentação | https://github.com/clinica-consulta/clinica-documentacao |
| Wiki técnica da API | https://github.com/clinica-consulta/clinica-backend/wiki |
| Wiki técnica da interface | https://github.com/clinica-consulta/clinica-frontend/wiki |
| Quadro do projeto (Kanban) | https://github.com/orgs/clinica-consulta/projects/3 |

Versões documentadas nesta wiki: **API v1.14.0** e **interface v1.11.0**.

> A API está hospedada no plano gratuito do Render. Depois de um tempo sem uso, o primeiro acesso pode demorar alguns segundos enquanto o servidor "acorda".

---

## Mapa da wiki

### Conhecer o sistema

- [Visão geral do sistema](Visao-Geral-do-Sistema): módulos, perfis e arquitetura.
- [Ciclo da consulta](Ciclo-da-Consulta): os status e os momentos de uma consulta.
- [Lista de espera](Lista-de-Espera): como esperar um horário que já está ocupado.
- [Pagamentos](Pagamentos): como funciona a cobrança da consulta particular.
- [Comunicação com o paciente](Comunicacao-com-o-Paciente): notificações e e-mails.
- [Segurança e privacidade](Seguranca-e-Privacidade): senhas, perfis e LGPD.

### Guias de uso

- [Guia do paciente](Guia-do-Paciente)
- [Guia da recepção](Guia-da-Recepcao)
- [Guia do médico](Guia-do-Medico)
- [Guia do administrador](Guia-do-Administrador)

### Especificação

- [Requisitos funcionais](Requisitos-Funcionais)
- [Requisitos não funcionais](Requisitos-Nao-Funcionais)
- [Regras de negócio](Regras-de-Negocio)
- [Casos de uso](Casos-de-Uso)

### Projeto

- [Gestão do projeto](Gestao-do-Projeto): equipe, metodologia, Kanban e Git Flow.
- [Histórico de versões](Historico-de-Versoes)

### Ajuda

- [Glossário](Glossario)
- [Perguntas frequentes](Perguntas-Frequentes)

---

## Equipe

| Integrante | GitHub |
|---|---|
| Marco Antônio | [@mocotoTonin](https://github.com/mocotoTonin) |
| João Alexandre | [@joaoalex4ndr3](https://github.com/joaoalex4ndr3) |
| Rafaela Silva da Paz | [@Blightpb](https://github.com/Blightpb) |
| Luis Felipe Correia | [@LuisFelipeCorreia](https://github.com/LuisFelipeCorreia) |
| Tuanny Thomazelli | [@TuannyThomazelli](https://github.com/TuannyThomazelli) |
