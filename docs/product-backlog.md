# Product Backlog — Clínica Sorriso Sergipe

Índice do Product Backlog organizado por módulo, com todos os detalhamentos (histórias no formato *Como/Quero/Para*, critérios de aceite da ERS, dependências, Story Points, responsáveis e prazos) centralizados nas **Issues do GitHub** e no **[Quadro Kanban (Project #10)](https://github.com/users/BrunoDanton/projects/10)**.

---

## Resumo por Módulo e Sprint (`01/12/2026` – `25/01/2027`)

| Módulo | Requisitos ERS | Itens | Story Points |
| :--- | :--- | :---: | :---: |
| **M01 — Módulo de Apresentação** | `RF07`, `RNF02`, `RNF05` | 3 | 8 SP |
| **M02 — Módulo de Autenticação** | `RF01`–`RF03`, `RNF01`, `RNF02`, `RNF04` | 3 | 15 SP |
| **M03 — Módulo de Agendamento** | `RF04`–`RF06`, `RNF01`, `RNF02`, `RNF05` | 7 | 41 SP |
| **M04 — Módulo de Avaliação** | `RF08`, `RNF02`, `RNF05` | 3 | 11 SP |
| **M05 — Módulo de Avisos (Lembretes D-1)** | `RF09`, `RNF03`, `RNF06` | 2 | 8 SP |
| **M06 — Fundação Técnica .NET, Segurança e Deploy** | `RNF01`–`RNF06` | 10 | 38 SP |
| **Total** | **`RF01`–`RF09`, `RNF01`–`RNF06`** | **28** | **121 SP** |

- **Sprint 1 (`01/12/2026` – `14/12/2026` · 36 SP):** [Milestone Sprint 1](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/milestone/1)
- **Sprint 2 (`15/12/2026` – `28/12/2026` · 34 SP):** [Milestone Sprint 2](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/milestone/2)
- **Sprint 3 (`29/12/2026` – `11/01/2027` · 29 SP):** [Milestone Sprint 3](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/milestone/3)
- **Sprint 4 (`12/01/2027` – `25/01/2027` · 22 SP):** [Milestone Sprint 4](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/milestone/4)

---

## M01 — Módulo de Apresentação (`RF07`)

- `US-01` — Página principal institucional com tratamentos, equipe, endereço e contatos ([#1](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/1))
- `US-02` — Catálogo dinâmico de tratamentos e equipe odontológica ([#2](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/2))
- `US-03` — Política de Privacidade, Termos de Uso e transparência LGPD ([#3](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/3))

## M02 — Módulo de Autenticação (`RF01`, `RF02`, `RF03`)

- `US-04` — Criação de conta pelo Cliente (`AT02`) com cadastro rápido (< 3 min) e senha forte ([#4](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/4))
- `US-05` — Login do sistema (`AT01` e `AT02`) por e-mail e senha com sessão de 1 hora ([#5](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/5))
- `US-06` — Gerenciamento de permissões distintas por Ator (`AT01`, `AT02`, `AT03`) ([#6](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/6))

## M03 — Módulo de Agendamento (`RF04`, `RF05`, `RF06`)

- `US-07` — Gestão de dentistas, tratamentos e grade de disponibilidade pela clínica (`AT01`) ([#7](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/7))
- `US-08` — Transparência de disponibilidade dos dentistas por dia (`AT01` e `AT02`) ([#8](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/8))
- `US-09` — Agendamento de consulta pelo Cliente (`AT02`) com trava anti-conflito ([#9](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/9))
- `US-10` — Área do Cliente (`AT02`): próprias consultas, exportação e exclusão LGPD em 24h ([#10](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/10))
- `US-11` — Agenda completa do dia e agenda por dentista para a Recepcionista (`AT01`) ([#11](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/11))
- `US-12` — Acesso e consulta aos dados dos clientes pela Recepcionista (`AT01`) ([#12](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/12))
- `US-13` — Gestão manual de consultas e controle de status de atendimento (`AT01`) ([#13](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/13))

## M04 — Módulo de Avaliação (`RF08`)

- `US-14` — Avaliação do serviço prestado pelo Cliente (`AT02`) pós-atendimento ([#14](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/14))
- `US-15` — Exibição pública de avaliações da clínica no Módulo de Apresentação ([#15](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/15))
- `US-16` — Painel interno de análise de avaliações negativas (`AT01`) ([#16](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/16))

## M05 — Módulo de Avisos / Lembretes D-1 (`RF09`)

- `US-17` — Emissão automatizada de lembretes 1 dia antes via Evolution API + fallback e-mail ([#17](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/17))
- `US-18` — Monitoramento de envios de lembretes e conexão da Evolution API (`AT01`) ([#18](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/18))

## M06 — Fundação Técnica .NET 8 LTS, Segurança, Qualidade e Deploy

- `TT-01` — Setup da solução C#/.NET 8 LTS, Docker Compose e pipeline de CI ([#23](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/23))
- `TT-02` — Modelagem EF Core / PostgreSQL, migrations, seeds e trava anti-conflito ([#24](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/24))
- `TT-03` — Infraestrutura do Ator `AT03` (Evolution API + Resend + Hangfire) ([#25](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/25))
- `TT-04` — Criptografia, LGPD, rate limiting e logs JSON estruturados (Serilog) ([#26](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/26))
- `TT-05` — Rotina de backup automatizado diário off-site e teste de restauração ([#27](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/27))
- `TT-06` — Suíte de testes automatizados (xUnit + WebApplicationFactory) ([#28](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/28))
- `TT-07` — Testes E2E multiplataforma (Playwright .NET) e tempo de cadastro (< 3 min) ([#29](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/29))
- `TT-08` — Deploy em produção (Docker + domínio/HTTPS) e monitoramento de uptime (99,9%) ([#30](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/30))
- `TT-09` — Documentação técnica, manual operacional da clínica e handoff ([#31](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/31))
- `TT-10` — Homologação assistida com o cliente e conferência final da ERS ([#32](https://github.com/BrunoDanton/trainee-2026-clinica-sorriso-sergipe/issues/32))
