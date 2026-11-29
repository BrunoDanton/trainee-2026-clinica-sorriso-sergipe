# Arquitetura e Stack Tecnológica — Clínica Sorriso Sergipe

Este documento define a arquitetura web e a stack tecnológica em **C# / .NET 8 LTS + PostgreSQL + Evolution API** para atender os **3 dentistas e 2 recepcionistas** da **Clínica Sorriso Sergipe**, cobrindo os 5 módulos dentro do escopo (`Apresentação`, `Autenticação`, `Agendamento`, `Avaliação` e `Avisos`) em **4 Sprints de 2 semanas (`01/12/2026` a `25/01/2027`)**.

---

## 1. Critérios de Decisão Arquitetural

1. **Padrão técnico da SofTeam:** uso de **C# / .NET 8 LTS**, aproveitando o domínio técnico da equipe e facilitando a manutenção durante os **6 meses de garantia** previstos na proposta.
2. **Aderência estrita ao escopo da ERS e do Orçamento:** suporta os três atores (**`AT01` Recepcionista**, **`AT02` Cliente** e **`AT03` Sistema de Lembrete**) e os 5 módulos dentro do escopo, mantendo fora do escopo o Módulo de Pacientes (acesso exclusivo para dentistas), PEP/odontograma, financeiro e apps nativos.
3. **Conformidade rigorosa com `RNF01`–`RNF06`:**
   - Hash criptográfico (`Bcrypt`/`Argon2`) e TLS 1.2+ (`RNF01 — CA10.1`);
   - Aceite de Termos/LGPD, **exportação estruturada de dados pessoais** e **exclusão/anonimização definitiva em até 24h** (`RNF02 — CA11.1` a `CA11.3`);
   - **Uptime mínimo de 99,9%/mês** fora de manutenções programadas (`RNF03 — CA12.1`);
   - Cadastro em no máximo **3 minutos** (`RNF04 — CA13.1`) e interface **multiplataforma** (`RNF05 — CA14.1`);
   - **Logs em JSON válido em < 1 min**, mensagem genérica amigável ao usuário, **armazenamento local de contingência** e **mascaramento de dados sensíveis** (`RNF06 — CA15.1` a `CA15.4`).
4. **Custo recorrente previsível para a clínica:** hospedagem unificada em VPS Linux com Docker Compose (**R$ 40,00 a R$ 65,00/mês** incluindo domínio `.com.br`), usando **Evolution API** (sem tarifa em USD por conversa da Meta; recomenda-se número dedicado) e **Resend** (free tier de até 3.000 e-mails/mês e 100/dia) como fallback automático.

---

## 2. Stack Recomendada e Justificativa

| Camada | Tecnologia Adotada | Justificativa Técnica e Aderência à ERS / Orçamento | Alternativas Descartadas |
| :--- | :--- | :--- | :--- |
| **Linguagem e Plataforma** | **C# / .NET 8 LTS** | Padrão técnico da SofTeam, tipagem forte, alta performance e suporte LTS. | Node.js/Next.js (fora do padrão principal da SofTeam); Java/Spring (mais verboso para 8 semanas). |
| **Frontend / Web App** | **ASP.NET Core (Razor Pages / Blazor Web App) + Tailwind CSS** | Entrega o **Módulo de Apresentação (`RF07`)** com identidade visual da SofTeam, SSR (ótimo SEO) e telas responsivas **multiplataforma (`RNF05`)** em um único monólito modular. | SPA React separada + API .NET (aumenta esforço de integração, CORS e deploy dentro de 8 semanas). |
| **Banco de Dados e ORM** | **PostgreSQL 16 + Entity Framework Core (Npgsql)** | Banco relacional ACID gratuito que garante unicidade de e-mail (`RF02`), disponibilidade em tempo real (`RF05`), prevenção de dupla reserva (`RF04`) e persistência de avaliações (`RF08`). | SQL Server (maior custo de hospedagem); MongoDB (menor adequação a concorrência transacional de slots). |
| **Autenticação e Permissões** | **ASP.NET Core Identity (`Bcrypt`/`Argon2`, Cookie Auth)** | Atende `RF01` (e-mail como identificador, **sessão de 1 hora**), `RF02` (e-mail único, senha ≥ 8 caracteres com letras/números/símbolos, hash `Bcrypt`/`Argon2` — `CA10.1`) e `RF03` (**permissões distintas** para `AT01`, `AT02`, `AT03`). | Autenticação artesanal ou provedor SaaS pago por MAU. |
| **Validação e Logging** | **FluentValidation + Serilog (JSON Sink + Fallback Local)** | Mensagens literais de validação da ERS (`CA01.1`, `CA02.2`, `CA04.2`, `CA05.2`) e **logs estruturados em JSON válido (< 1 min)** com mascaramento de PII e gravação local caso o servidor central de logs caia (`CA15.1`–`CA15.4`). | Logs em texto simples sem mascaramento ou sem persistência local. |
| **Avisos (`AT03` — WhatsApp + E-mail)** | **Evolution API (Docker Self-Hosted) + Resend (Fallback) + Hangfire** | Worker recorrente **Hangfire** (persistido no PostgreSQL) dispara lembretes D-1 (`RF09`) pelo WhatsApp da clínica sem tarifa em USD, acionando **Resend** automaticamente em caso de indisponibilidade (`RNF03`). | WhatsApp Cloud API (tarifada em USD pela Meta por conversa e burocracia de templates). |
| **Infraestrutura e Segurança** | **Docker + Docker Compose em VPS Linux + Caddy/Nginx (TLS) + Backup off-site** | Empacota App .NET + PostgreSQL + Evolution API com SSL Let's Encrypt automático (`RNF01`), healthcheck `/health` (meta **99,9% uptime** — `RNF03`) e dump diário criptografado. | PaaS fragmentado em dólar (custo mensal mais alto para a clínica). |
| **Testes e CI** | **GitHub Actions + xUnit + WebApplicationFactory + Playwright (.NET)** | Automatiza validação de todos os `CA` da ERS (`RF01`–`RF09` e `RNF01`–`RNF06`), incluindo tempo de cadastro < 3 min (`RNF04`) e testes multiplataforma (`RNF05`). | Validação exclusivamente manual. |

---

## 3. Arquitetura Lógica (Monólito Modular .NET 8 LTS + Evolution API)

```mermaid
flowchart TD
    AT02["AT02: Cliente - Web Mobile e Desktop"] -->|"HTTPS TLS 1.2+"| PROXY["Reverse Proxy + TLS - Caddy / Nginx"]
    AT01["AT01: Recepcionista - Web Desktop e Tablet"] -->|"HTTPS + Sessão 1h"| PROXY

    subgraph APP["Aplicação ASP.NET Core - .NET 8 LTS Monólito Modular"]
        M01["M01: Apresentação - RF07"]
        M02["M02: Autenticação e Permissões - RF01 a RF03"]
        M03["M03: Agendamento e Dados de Clientes - RF04 a RF06"]
        M04["M04: Avaliação de Serviços - RF08"]
        M05["M05: Avisos / AT03 Worker Hangfire - RF09"]
        CORE["Domínio + FluentValidation + Serilog JSON/Local"]
    end

    PROXY --> M01
    PROXY --> M02
    PROXY --> M03
    PROXY --> M04
    M02 --> CORE
    M03 --> CORE
    M04 --> CORE
    CORE --> M5

    CORE -->|"EF Core / Npgsql - Transações ACID"| DB[("PostgreSQL 16")]
    M05 -->|"Consulta D-1 + NotificationLog"| DB
    M05 -->|"REST API - HttpClient"| EVO["Evolution API - Container Docker WhatsApp"]
    M05 -->|"REST API / Fallback Automático"| EMAIL["Resend - E-mail Transacional"]
    CORE -.->|"JSON < 1 min + Fallback Local"| LOGS["Logs Estruturados - Sem PII"]
```

### Estratégia de Resiliência e Continuidade (`RF09`, `RNF03`, `RNF06`)

1. **Monitoramento da instância Evolution API (`GET /instance/connectionState`):** painel interno da recepção exibe status (`Conectada`/`Desconectada`) com reconexão via QR Code.
2. **Fallback automático para e-mail (Resend):** falha ou queda do WhatsApp aciona e-mail D-1 automaticamente sem bloquear agendamentos e gera log estruturado JSON.
3. **Resiliência de logs (`RNF06 — CA15.3`):** Serilog grava sempre em arquivo JSON rotativo local (volume persistente) além de eventual coletor central — falha no coletor externo nunca interrompe a aplicação.
4. **Exclusão/anonimização LGPD em até 24h (`RNF02 — CA11.3`):** solicitação de exclusão de conta revoga sessão imediatamente e aciona job Hangfire que exclui/anonimiza definitivamente os dados pessoais em menos de 24h.

---

## 4. Modelo Conceitual de Entidades Principais (EF Core / PostgreSQL)

- **`ApplicationUser` (ASP.NET Identity):** contas de acesso (`Id`, `FullName`, `Email` [único — `CA01.3`, `CA02.1`], `PhoneE164`, `PasswordHash` [`Bcrypt`/`Argon2` — `CA10.1`], `ActorType` [`AT01_Receptionist`, `AT02_Client`], `ConsentLgpdAt` [`CA11.1`], `DeletionRequestedAt`, `AnonymizedAt` [`CA11.3`], `IsActive`, `CreatedAt`).
- **`Dentist`:** cadastro dos 3 dentistas da clínica (`Id`, `FullName`, `Cro`, `Specialties`, `Bio`, `PhotoUrl`, `IsActive`). *(Sem conta de login própria — Módulo de Pacientes fora do escopo.)*
- **`Treatment`:** procedimentos odontológicos (`Id`, `Name`, `Description`, `DurationMinutes`, `IsActive`).
- **`DentistAvailability` / `ScheduleBlock`:** dias e horários disponíveis por profissional (`RF05`) e bloqueios pontuais.
- **`Appointment`:** agendamentos (`Id`, `ProtocolCode`, `ClientUserId`, `DentistId`, `TreatmentId`, `StartsAt`, `EndsAt`, `Status` [`Scheduled`, `Confirmed`, `Completed`, `Cancelled`, `NoShow`], `CreatedByActor`, `CreatedAt`, `UpdatedAt`).
  - Trava anti-conflito via transação `Serializable` + constraint PostgreSQL `EXCLUDE USING gist` para status ativos.
- **`ServiceReview` (`RF08`):** avaliações pós-atendimento (`Id`, `AppointmentId` [único], `ClientUserId`, `Rating` [1..5], `Comment` [obrigatório — `CA08.2`], `IsNegativeFlag`, `AnalysisStatus` [`Pending`, `Reviewed`, `ActionTaken`], `AnalysisNotes` [`CA08.3`], `PublishedOnSite`, `CreatedAt`).
- **`NotificationLog` (`RF09`, `RNF06`):** auditoria de envios do `AT03` (`Id`, `AppointmentId`, `Channel` [`WhatsApp`, `Email`], `Status` [`Pending`, `Sent`, `Failed`], `ExternalMessageId`, `SentAt`, `ErrorMessage`).

---

## 5. Custos Recorrentes do Cliente (Proposta 001/2026)

Todos os serviços de terceiros são contratados diretamente em titularidade da **Clínica Sorriso Sergipe**, com custo mensal estimado entre **R$ 40,00 e R$ 65,00/mês**:

| Item de Infraestrutura / Serviço | Custo Mensal Estimado | Observação |
| :--- | :---: | :--- |
| **VPS Linux (Docker Compose: .NET + PostgreSQL + Evolution API)** | ~R$ 35,00 a R$ 60,00/mês | Custo fixo mensal sem tarifas variáveis por mensagem. |
| **Domínio `.com.br` (Registro.br)** | ~R$ 3,33/mês (~R$ 40,00/ano) | Registro anual em nome da clínica. |
| **Evolution API (WhatsApp Self-Hosted)** | **R$ 0,00/mês** | Utiliza o número da própria clínica (recomenda-se número dedicado; sujeito a desconexões/restrições de conta). |
| **Resend (E-mail Transacional / Fallback)** | **R$ 0,00/mês** | Faixa gratuita de até 3.000 e-mails/mês e 100/dia. |
| **Certificado SSL/HTTPS (Let's Encrypt)** | **R$ 0,00/mês** | Renovação automática via Caddy/Nginx. |
| **Backup off-site criptografado (R2 / B2)** | **R$ 0,00/mês** | Faixa gratuita até 10 GB para dumps diários do PostgreSQL. |

---

## 6. Itens Fora do Escopo

- Módulo exclusivo de acesso para os dentistas (*Módulo de Pacientes* na ERS);
- Prontuário Eletrônico do Paciente (PEP) e odontograma;
- Controle financeiro/caixa, emissão de notas fiscais, controle de estoque e pagamentos online;
- Aplicativos móveis nativos (iOS/Android), migração de sistemas legados e disparos promocionais em massa no WhatsApp.
