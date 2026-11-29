# Clínica Sorriso Sergipe — SofTeam

Repositório oficial de **arquitetura, requisitos técnicos, Product Backlog e gestão no GitHub** do sistema web integrado da **Clínica Sorriso Sergipe**, desenvolvido pela **SofTeam** (Empresa Júnior de Computação — DCOMP/UFS).

> [!IMPORTANT]
> **Parâmetros do projeto:**
> - **Contexto da clínica:** 3 dentistas e 2 recepcionistas, agendamentos atuais por telefone/WhatsApp em agenda de papel, ~20% de faltas por esquecimento e ausência de site/identidade visual.
> - **Cronograma planejado:** **8 semanas (2 meses)** — 4 Sprints de 2 semanas de **`01/12/2026` a `25/01/2027`** (capacidade da equipe: 36 h/semana; 72 h/Sprint).
> - **Orçamento apurado (Proposta 001/2026 — 30/11/2026):** **R$ 9.090,00** (com custos recorrentes de infraestrutura pelo cliente estimados em **R$ 40,00 a R$ 65,00/mês**, garantia de 6 meses e testes/segurança/logs/documentação/deploy inclusos).

---

## Equipe do Projeto (Scrum)

| Integrante | Usuário GitHub | Papel Scrum | Função Técnica | Dedicação |
| :--- | :--- | :--- | :--- | :---: |
| **Fernando José** | `@fernandojosecarvalhocardoso` | Product Owner | Analista de Requisitos / QA | 8 h/sem |
| **Gabriel** | `@gabrielvalentimbastos` | Scrum Master | Gerente de Projeto / Dev | 8 h/sem |
| **Bruno** | `@BrunoDanton` | Developer | Arquiteto / Dev Backend .NET | 10 h/sem |
| **Wilson Júnior** | `@wilsonjunior-fc` | Developer | Dev Fullstack / UI-UX | 10 h/sem |

---

## Atores e Escopo do Sistema

### Atores

| ID | Ator | Papel e Permissões Principais |
| :--- | :--- | :--- |
| **AT01** | **Recepcionista** | Acessa o Módulo de Agendamento com a agenda completa do dia, a agenda de cada dentista (nome do paciente e horário) e os dados de todos os clientes (`RF01`, `RF03`, `RF05`, `RF06`, `RF07`). |
| **AT02** | **Cliente** | Cria sua própria conta (< 3 min), faz login (sessão de 1h), consulta disponibilidade dos dentistas, marca consultas (acessando/exportando/excluindo apenas seus próprios dados) e avalia o serviço após atendimento (`RF01`–`RF08`, recebe `RF09`). |
| **AT03** | **Sistema de Lembrete** | Emite alertas e lembretes automáticos aos pacientes 1 dia antes da consulta pelo Módulo de Avisos (`RF03`, `RF09`). |

### Módulos Dentro do Escopo + Fundação Técnica

| Código | Módulo | Requisitos ERS | Sprints | Escopo Resumido |
| :--- | :--- | :--- | :---: | :--- |
| **M01** | **Módulo de Apresentação** | `RF07`, `RNF02`, `RNF05` | Sprint 1 | Site institucional com identidade visual criada pela SofTeam: tratamentos, equipe, endereço, contatos funcionais e Política LGPD. |
| **M02** | **Módulo de Autenticação** | `RF01`–`RF03`, `RNF01`, `RNF02`, `RNF04` | Sprint 1 | Cadastro rápido para `AT02` (< 3 min, e-mail único, senha ≥ 8 chars com letras/números/símbolos, aceite de Termos/LGPD), login com sessão de 1h e permissões distintas por Ator. |
| **M03** | **Módulo de Agendamento** | `RF04`–`RF06`, `RNF01`, `RNF02`, `RNF05` | Sprints 1–3 | Disponibilidade real por dentista/dia, agendamento por `AT02` com trava anti-conflito, área do cliente (com exportação e exclusão LGPD em até 24h) e agenda completa + gestão de clientes para `AT01`. |
| **M04** | **Módulo de Avaliação** | `RF08`, `RNF02`, `RNF05` | Sprint 3 | Avaliação textual obrigatória + pontuação restrita a clientes já atendidos, exibição pública no site e painel de análise de avaliações negativas. |
| **M05** | **Módulo de Avisos** | `RF09`, `RNF03`, `RNF06` | Sprints 3–4 | Disparo automatizado D-1 pelo `AT03` (horário e profissional) via **Evolution API (WhatsApp)** com **fallback automático para e-mail (Resend)** e monitoramento da instância. |
| **M06** | **Fundação Técnica .NET, Segurança e Deploy** | `RNF01`–`RNF06` | Sprints 1–4 | C#/.NET 8 LTS, PostgreSQL/EF Core, Docker Compose, Bcrypt/Argon2, logs JSON estruturados (< 1 min, fallback local, mascaramento PII), backup diário, xUnit/Playwright, deploy HTTPS (uptime ≥ 99,9%) e homologação. |

### Fora do Escopo

- **Módulo de Pacientes (acesso exclusivo para dentistas)**, Prontuário Eletrônico do Paciente (PEP), odontograma, controle financeiro/caixa, emissão de notas fiscais, controle de estoque odontológico, pagamentos online, aplicativos móveis nativos (iOS/Android), migração de sistemas legados e disparos promocionais em massa no WhatsApp.

---

## Stack Tecnológica

Detalhes completos em [docs/arquitetura-e-stack.md](docs/arquitetura-e-stack.md).

- **Frontend:** **ASP.NET Core (Razor Pages / Blazor Web App) + Tailwind CSS**
- **Backend:** **C# / .NET 8 LTS + Entity Framework Core + ASP.NET Identity (`Bcrypt`/`Argon2`) + FluentValidation + Hangfire**
- **Banco de Dados:** **PostgreSQL 16 (Npgsql)** com transações ACID e backup diário automatizado off-site
- **Logging e Observabilidade:** **Serilog** (JSON estruturado em < 1 min, sink local de contingência e mascaramento de dados sensíveis — `RNF06`)
- **Integrações de Aviso (`AT03`):** **Evolution API** (WhatsApp self-hosted via Docker) + **Resend** (e-mail transacional e fallback automático)
- **Infraestrutura e Testes:** **Docker + Docker Compose** em VPS Linux com **Caddy/Nginx + HTTPS Let's Encrypt** + **xUnit + WebApplicationFactory + Playwright (.NET)**

---

## Links do Projeto

- **GitHub Project (Kanban):** [@Clínica Sorriso Sergipe | Tasks (Project #10)](https://github.com/users/BrunoDanton/projects/10) — colunas `Backlog`, `Pronto para Sprint`, `Em andamento`, `Em revisão/QA` e `Concluído`; campos `Story Points`, `Assignees` (Responsável), `Sprint` e `Prazo`.
- **Issues do Backlog:** [28 Issues ativas (`US-01`–`US-18` e `TT-01`–`TT-10`)](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues)
- **Milestones:** [Sprint 1 (`14/12/2026`), Sprint 2 (`28/12/2026`), Sprint 3 (`11/01/2027`) e Sprint 4 (`25/01/2027`)](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/milestones)
- **Especificação de Requisitos (ERS):** [Documento no Google Docs](https://docs.google.com/document/d/1ejZYuHy1sX_S2KZ6tPZ3hBdFlCfTw76NtVz4_m45VS8/edit?tab=t.0)

---

## Estrutura do Repositório

```text
.
├── docs/
│   ├── arquitetura-e-stack.md   # Arquitetura C#/.NET 8 LTS + Evolution API e custos operacionais
│   ├── rnf-tecnicos.md          # Detalhamento técnico de RNF01–RNF06 e Regras de Negócio
│   └── product-backlog.md       # Índice do Product Backlog vinculado às Issues reais
├── .gitignore                   # Arquivos ignorados para C#/.NET, Docker e documentação
└── README.md                    # Visão geral do projeto
```
