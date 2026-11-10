# Gestão do projeto

Esta página mostra como a equipe organizou o trabalho: quem participou, a metodologia, o quadro Kanban, o padrão de issues e labels, o Git Flow e a forma de numerar as versões. A base são os apêndices A e B dos READMEs da API e da interface.

---

## Equipe

| Integrante | GitHub |
|---|---|
| Marco Antônio | [@mocotoTonin](https://github.com/mocotoTonin) |
| João Alexandre | [@joaoalex4ndr3](https://github.com/joaoalex4ndr3) |
| Rafaela Silva da Paz | [@Blightpb](https://github.com/Blightpb) |
| Luis Felipe Correia | [@LuisFelipeCorreia](https://github.com/LuisFelipeCorreia) |
| Tuanny Thomazelli | [@TuannyThomazelli](https://github.com/TuannyThomazelli) |

**Natureza:** Projeto Integrador · **Instituição:** SENAI · **Organização no GitHub:** `clinica-consulta`

## Repositórios

| Repositório | Conteúdo |
|---|---|
| [`clinica-backend`](https://github.com/clinica-consulta/clinica-backend) | API REST (Node.js, Express e MongoDB) |
| [`clinica-frontend`](https://github.com/clinica-consulta/clinica-frontend) | Interface web (React, TypeScript e Tailwind CSS) |
| [`clinica-documentacao`](https://github.com/clinica-consulta/clinica-documentacao) | Documentação geral e esta wiki |

---

## Metodologia

O desenvolvimento seguiu uma abordagem **iterativa e incremental**: o sistema foi construído em pequenas entregas, cada uma publicada como uma versão.

| Prática | Como foi aplicada |
|---|---|
| **Prototipação** | Esboços e wireframes das telas principais antes da implementação (interface) |
| **Planejamento por issues** | Cada funcionalidade ou tarefa é uma issue com código padronizado, agrupada em épicos por módulo |
| **Quadro Kanban** | Acompanhamento das tarefas no GitHub Projects |
| **Controle de versão** | Git com o modelo Git Flow e revisão por pull request |
| **Versionamento semântico** | Entregas identificadas por `MAIOR.MENOR.CORREÇÃO` e publicadas como releases |
| **Padrão de commits** | Mensagens no formato `tipo: descrição` (`feat`, `fix`, `docs`, `test`, `chore`) |
| **Testes automatizados** | Testes de integração na API, executados a cada mudança relevante |

## Quadro Kanban

O quadro do projeto fica em https://github.com/orgs/clinica-consulta/projects/3 e reúne as issues dos repositórios.

```mermaid
flowchart LR
    B[Backlog] --> T[To do] --> P[In progress] --> R[In review] --> D[Done]
```

| Coluna | Significado |
|---|---|
| **Backlog** | Ideias e tarefas ainda sem previsão |
| **To do** | Tarefas planejadas para a próxima entrega |
| **In progress** | Em desenvolvimento |
| **In review** | Em revisão (pull request aberto) |
| **Done** | Concluídas |

---

## Padrão de issues

**Títulos:** `[MÓDULO-NN-SUFIXO] Descrição`

- `MÓDULO` é a área do sistema;
- `NN` é o número da tarefa dentro do módulo;
- o sufixo indica o repositório: **`BE`** para a API e **`FE`** para a interface.

Exemplos: `[CON-03-BE] Remarcação de consulta` (API) e `[PCT-02-FE] Agendamento de consulta` (interface).

Cada módulo tem um **épico**, `[EP-MÓDULO]`, que agrupa as tarefas como sub-issues.

### Módulos da API (`BE`)

| Módulo | Escopo |
|---|---|
| `AUTH` | Acesso e autenticação |
| `PAC` | Gestão de pacientes |
| `MED` | Corpo clínico, especialidades e convênios |
| `AGE` | Agenda e disponibilidade |
| `CON` | Agendamento e ciclo da consulta |
| `PAG` | Pagamento da consulta particular |
| `NOT` | Notificações, lembretes e e-mail |
| `FIL` | Fila de espera |
| `DOC` | Documentos médicos |
| `REL` | Relatórios e indicadores |
| `ADM` | Administração da clínica |
| `PLT` | Plataforma, qualidade e entrega |

### Módulos da interface (`FE`)

| Módulo | Escopo |
|---|---|
| `UI` | Identidade visual, navegação e acessibilidade |
| `AUTH` | Acesso e conta do usuário |
| `PLT` | Plataforma, integração e qualidade |
| `PCT` | Portal do paciente |
| `REC` | Área da recepção |
| `PRO` | Área do profissional de saúde |
| `ADM` | Área da administração |
| `REL` | Relatórios e planilhas |
| `DOC` | Documentos médicos |

## Labels

As mesmas labels são usadas nos dois repositórios:

| Label | Uso |
|---|---|
| `priority:P0`, `priority:P1`, `priority:P2` | Prioridade: crítica, alta e normal |
| `release:vX.Y.Z` | Versão em que a tarefa será entregue; `release:backlog` quando ainda não definida |
| `squad:*` | Área responsável: `backend`, `frontend`, `database`, `cloud`, `quality` ou `product` |
| `type:*` | Natureza: `epic`, `task`, `bug`, `hotfix` ou `docs` |
| `S0` a `S3` | Estimativa de tamanho, do menor ao maior |

## Milestones

Há **um milestone por versão**. O milestone **Backlog** reúne as ideias ainda sem versão.

---

## Fluxo de trabalho (Git Flow)

O Git Flow organiza o código em "ramos" (branches), cada um com uma função.

```mermaid
gitGraph
    commit id: "v1.12.0" tag: "v1.12.0"
    branch develop
    checkout develop
    branch feature/lista-de-espera
    commit id: "feat: lista por horário"
    checkout develop
    merge feature/lista-de-espera
    branch release/1.13.0
    commit id: "chore: versão 1.13.0"
    checkout main
    merge release/1.13.0 tag: "v1.13.0"
    checkout develop
    merge release/1.13.0
    checkout main
    branch hotfix/1.13.1
    commit id: "fix urgente"
    checkout main
    merge hotfix/1.13.1 tag: "v1.13.1"
    checkout develop
    merge hotfix/1.13.1
```

> O diagrama é um exemplo do fluxo. A versão v1.13.1 aparece só para ilustrar um hotfix.

| Branch | Para que serve | Sai de | Volta para |
|---|---|---|---|
| `main` | Versão publicada, com uma tag `vX.Y.Z` a cada entrega | | |
| `develop` | Junta as funcionalidades concluídas | `main` | |
| `feature/nome` | Nova funcionalidade | `develop` | `develop` |
| `bugfix/nome` | Correção não urgente | `develop` | `develop` |
| `release/X.Y.Z` | Preparação de uma versão | `develop` | `main` e `develop` |
| `hotfix/X.Y.Z` | Correção urgente no sistema publicado | `main` | `main` e `develop` |
| `docs/nome` | Documentação | `develop` | `develop` |

Todo código entra por **pull request**, com revisão antes de ser juntado.

## Versionamento semântico

Cada versão tem três números: **MAIOR.MENOR.CORREÇÃO**.

| Parte | Quando muda | Exemplo |
|---|---|---|
| **MAIOR** | Mudança grande, que quebra o funcionamento anterior | 1.0.0 → 2.0.0 |
| **MENOR** | Nova funcionalidade, sem quebrar o que já existe | 1.12.0 → 1.13.0 |
| **CORREÇÃO** | Correção de erro | 1.10.1 → 1.10.2 |

Cada versão é publicada como uma **release** no GitHub, com a lista de entregas. A API e a interface têm numerações independentes. Veja o [Histórico de versões](Historico-de-Versoes).

## Padrão de commits

| Tipo | Uso | Exemplo |
|---|---|---|
| `feat` | Nova funcionalidade | `feat: lista de espera por horário` |
| `fix` | Correção | `fix: horário ocupado para todos os perfis` |
| `docs` | Documentação | `docs: guia do paciente` |
| `test` | Testes | `test: fluxo de pagamento com Pix` |
| `chore` | Tarefas de manutenção | `chore: versão 1.13.0` |

## Qualidade e publicação

| Item | API | Interface |
|---|---|---|
| Testes | Testes de integração com `node:test` e Supertest, banco de teste separado e serviços externos simulados | Verificação de tipos (TypeScript), ESLint e Prettier |
| Publicação | Render | Vercel |
| Banco de dados | MongoDB Atlas | — |
| Guia técnico | `docs/desenvolvimento.md` e [wiki da API](https://github.com/clinica-consulta/clinica-backend/wiki) | `docs/desenvolvimento.md` e [wiki da interface](https://github.com/clinica-consulta/clinica-frontend/wiki) |

## Trabalhos futuros

Listados nos READMEs como próximos passos:

**API:** relatórios por profissional e por período; confirmação e lembrete automático por e-mail na véspera; prazo mínimo configurável para cancelamento; limite de tentativas de login e renovação de sessão; exportação e exclusão dos dados do paciente; logs estruturados, rota de saúde e backup; documentação interativa (OpenAPI).

**Interface:** ajuste do tamanho da letra pelo usuário; auditoria de acessibilidade (WCAG 2.1 AA); testes automatizados; sugestão de horários ao remarcar e impressão da agenda do dia; atestados e receitas em PDF; atualização automática da agenda e aviso de sessão expirada; integração contínua com lint e build.

> Parte desses itens já foi atendida em versões recentes: o aviso automático perto da consulta (API v1.13.0) e a exclusão dos dados do paciente (API v1.12.0).
