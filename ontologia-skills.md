# Ontologia das Skills — `.github/skills`

> 58 skills em 12 domínios. Levantado em 2026-12-25 a partir do frontmatter (`name`/`description`/`compliance_frameworks`) e do conteúdo de cada `SKILL.md`.

## 1. Modelo ontológico

| Classe | Definição | Exemplos |
|---|---|---|
| **Domínio** | Agrupamento temático das skills (a pasta de 1º nível) | `security`, `governance`, `integration` |
| **Skill** | Unidade de conhecimento que orienta um agente numa tarefa | `threat-modeling`, `disaster-recovery` |
| **Norma / framework** | Referência externa que a skill aplica | ISO 27001:2022, NIST CSF 2.0, CIS v8.1, GDPR, OWASP |
| **Artefato** | O que a skill ajuda a produzir | Template CloudFormation, workflow, política, diagrama |

| Relação | Domínio → Imagem | Significado |
|---|---|---|
| `pertence_a` | Skill → Domínio | Pasta em que a skill está |
| `aplica` | Skill → Norma | Controles ou requisitos que a skill implementa |
| `produz` | Skill → Artefato | Saída típica ao usar a skill |
| `referencia` | Skill → Skill | A skill cita a outra no texto (relação explícita) |
| `complementa` | Skill → Skill | Relação lógica de domínio, não citada no texto (em *itálico* na tabela) |

## 2. Hierarquia

```mermaid
mindmap
  root((Skills))
    Arquitetura
      c4-modeling
      documentation-portfolio
      security-architecture
    Negócio
      brand-voice-tone
      business-strategy
      content-marketing
    Conformidade
      cis-controls
      gdpr
      iso-27001
      nist-csf
    Deploy
      aws-s3-cloudfront
      github-actions-cicd
    Desenvolvimento
      code-review-practices
      secure-code-review
      testing-strategy
    Documentação
      api-documentation
      product-documentation
    Governança
      asset-management
      compliance-checklist
      information-security-strategy
      risk-assessment
      risk-register
      stakeholder-registry
      supplier-management
    Integração e IA
      agentic-workflow-development
      agentic-workflow-orchestration
      agentic-workflow-security
      continuous-ai-patterns
      copilot-agent-patterns
      github-agentic-workflows
      mcp-server-integration
    Inteligência
      ethical-information-ops
      osint-methods
    Operações
      backup-recovery
      business-continuity
      change-management
      disaster-recovery
    Qualidade
      accessibility-wcag
      html-css-best-practices
      seo-optimization
    Segurança
      acceptable-use
      access-control
      ai-governance
      cryptography
      data-classification
      incident-response
      input-validation
      mobile-device-management
      network-security
      open-source
      owasp-llm-security
      physical-security
      privacy-policy
      secrets-management
      secure-development
      segregation-of-duties
      threat-modeling
      vulnerability-management
```

## 3. Tabela ontológica

| # | Domínio | Skill | O que faz | Produz | Aplica | Relaciona-se com |
|---|---|---|---|---|---|---|
| 1 | Arquitetura | `c4-modeling` | Modela arquitetura nos 4 níveis C4 (Contexto, Contêiner, Componente, Código) em Mermaid, com protocolo e criptografia de transporte em cada relação | Diagramas C4 em Mermaid | Modelo C4 | documentation-portfolio, security-architecture |
| 2 | Arquitetura | `documentation-portfolio` | Define o conjunto obrigatório de documentos de arquitetura: estado atual/futuro, modelo de dados, fluxos, estados, mindmap, SWOT | `ARCHITECTURE.md`, `DATA_MODEL.md`, `FLOWCHART.md` etc. | ISO 27001, GDPR (minimização) | c4-modeling, security-architecture, open-source |
| 3 | Arquitetura | `security-architecture` | Documenta a arquitetura de segurança: defesa em profundidade, controles, STRIDE e riscos aceitos com evidência | `SECURITY_ARCHITECTURE.md`, modelo de ameaças | STRIDE, ISO 27001, AWS Well-Architected | c4-modeling, cryptography, secure-development, network-security, physical-security |
| 4 | Negócio | `brand-voice-tone` | Padroniza voz, tom e mensagens da marca em todos os canais, sem selos de certificação não comprovados | Guias de estilo, textos de suporte | — | content-marketing, seo-optimization, open-source |
| 5 | Negócio | `business-strategy` | Orienta posicionamento, captação de clientes, parcerias e receita de consultoria em cibersegurança | Planos de negócio, cases autorizados | GDPR (CRM com DPA) | iso-27001, open-source, security-architecture |
| 6 | Negócio | `content-marketing` | Estratégia de conteúdo B2B, geração de demanda e liderança de pensamento | Calendário editorial, artigos | — | brand-voice-tone, seo-optimization |
| 7 | Conformidade | `cis-controls` | Aplica os 18 controles críticos do CIS v8.1 aos projetos | Mapeamento de controles, checklists | CIS Controls v8.1 | *compliance-checklist, nist-csf* |
| 8 | Conformidade | `gdpr` | Privacy by design, consentimento, direito ao esquecimento e resposta a vazamentos (Art. 33/34) | Registros de tratamento, fluxos de consentimento | GDPR | privacy-policy |
| 9 | Conformidade | `iso-27001` | Requisitos e controles da ISO 27001:2022, documentação e preparação de auditoria | SoA, evidências de auditoria | ISO 27001:2022 | acceptable-use |
| 10 | Conformidade | `nist-csf` | Mapeia controles às funções do NIST CSF 2.0 (Govern, Identify, Protect, Detect, Respond, Recover) | Perfil atual/alvo do CSF | NIST CSF 2.0 | *cis-controls, compliance-checklist* |
| 11 | Deploy | `aws-s3-cloudfront` | Configura S3 + CloudFront com OAC, headers de segurança (CSP, HSTS), cache e TLS | Políticas de bucket, distribuição, headers | AWS Well-Architected, OWASP A02 | github-actions-cicd, security-architecture |
| 12 | Deploy | `github-actions-cicd` | Estrutura pipelines com actions fixadas por SHA, CodeQL, ZAP, Lighthouse e deploy por OIDC | Workflows `.github/workflows/*.yml` | SLSA, OWASP A03 | aws-s3-cloudfront, secure-development |
| 13 | Desenvolvimento | `code-review-practices` | Boas práticas de revisão: quality gates, checagens de segurança e feedback construtivo | Checklists de PR, CodeQL | — | access-control, secure-development, testing-strategy |
| 14 | Desenvolvimento | `secure-code-review` | Revisão focada em vulnerabilidades antes do deploy | Achados de revisão | OWASP Top 10 | *code-review-practices, input-validation* |
| 15 | Desenvolvimento | `testing-strategy` | Estratégia de testes unitários, integração, E2E, segurança (XSS), acessibilidade e desempenho | Suítes de teste, metas de cobertura | — | accessibility-wcag, code-review-practices, secure-development |
| 16 | Documentação | `api-documentation` | Documenta APIs em OpenAPI com autenticação, schemas estritos, exemplos e erros | Especificação OpenAPI | OpenAPI 3 | documentation-portfolio, secure-development |
| 17 | Documentação | `product-documentation` | Guias de usuário, notas de versão e comunicação com usuário final, com screenshots sanitizados | Manuais, release notes | — | brand-voice-tone, documentation-portfolio |
| 18 | Governança | `asset-management` | Inventário, classificação e ciclo de vida de ativos, com ID `AST-<TIPO>-<16 hex>` | Registro de ativos, automações AWS | ISO 27001 A.5.9/A.5.12, NIST ID.AM, CIS 1.1/2.1 | acceptable-use, disaster-recovery |
| 19 | Governança | `compliance-checklist` | Checklist consolidado de ISO 27001, NIST CSF, CIS, GDPR e NIS2 por projeto | Checklist de conformidade | ISO 27001, NIST CSF, CIS, GDPR, NIS2 | privacy-policy |
| 20 | Governança | `information-security-strategy` | Estratégia de segurança da organização alinhada aos objetivos de negócio e ao ISMS | Estratégia e roadmap de segurança | ISO 27001 | open-source |
| 21 | Governança | `risk-assessment` | Avaliação quantificada de risco (probabilidade × impacto) e ingestão de achados da SecurityHub | Matriz de risco, decisões de tratamento | ISO 27001 A.5.7/A.8.8, NIST ID.RA, CIS 18.1 | *risk-register, threat-modeling* |
| 22 | Governança | `risk-register` | Registro de riscos com planos de tratamento, donos, monitoramento e revisão trimestral | Registro de riscos, API OpenAPI | ISO 27001 6.1.3, NIST ID.RM, CIS 18.2 | *risk-assessment* |
| 23 | Governança | `stakeholder-registry` | Gestão de partes interessadas externas: reguladores (IMY), clientes, parceiros e notificações | Registro de stakeholders, fluxos de notificação | ISO 27001 4.2/A.5.1, NIST GV.OC | privacy-policy |
| 24 | Governança | `supplier-management` | Due diligence, risco de terceiros, contratos/DPA e SLAs de fornecedores | Avaliações de fornecedor, scorecards | ISO 27001 A.5.19/A.5.20, NIST GV.SC, CIS 15.1 | network-security, physical-security, privacy-policy |
| 25 | Integração e IA | `agentic-workflow-development` | Uso da CLI `gh-aw`: compilação, testes, debug e CI de workflows agênticos, com versão fixada | Workflows gh-aw, scripts de setup | — | agentic-workflow-orchestration, agentic-workflow-security, github-actions-cicd, github-agentic-workflows, testing-strategy |
| 26 | Integração e IA | `agentic-workflow-orchestration` | Coordenação multiagente: orquestrador/worker, map-reduce, circuit breaker, decomposição `/plan` | Workflows orquestradores | — | agentic-workflow-development, agentic-workflow-security, copilot-agent-patterns, github-agentic-workflows |
| 27 | Integração e IA | `agentic-workflow-security` | Defesa em 5 camadas para workflows agênticos: safe outputs, threat detection, firewall AWF, zero trust | Configuração segura de gh-aw | OWASP Agentic (ASI01–ASI10) | access-control, cryptography, github-agentic-workflows, network-security, secure-development |
| 28 | Integração e IA | `continuous-ai-patterns` | Padrões de "IA contínua": triagem de issues, sync de docs, qualidade de código, varredura de segurança | Workflows prontos de automação | OWASP Agentic | agentic-workflow-orchestration, agentic-workflow-security, code-review-practices, github-agentic-workflows, testing-strategy |
| 29 | Integração e IA | `copilot-agent-patterns` | Design de agentes customizados do Copilot, colaboração e orquestração | Arquivos de agente (`.agent.md`) | — | access-control, accessibility-wcag, api-documentation, c4-modeling, code-review-practices, content-marketing, cryptography, html-css-best-practices, mcp-server-integration, product-documentation, secure-development, security-architecture, seo-optimization, testing-strategy |
| 30 | Integração e IA | `github-agentic-workflows` | Visão geral do gh-aw: automação em markdown, ferramentas com allowlist e safe outputs | Workflows `.md` do gh-aw | OWASP Agentic | agentic-workflow-development, agentic-workflow-orchestration, agentic-workflow-security, continuous-ai-patterns, copilot-agent-patterns, mcp-server-integration |
| 31 | Integração e IA | `mcp-server-integration` | Configura servidores MCP para agentes do Copilot com toolsets e ferramentas restritas | Configuração MCP, setup steps | OWASP Agentic (ASI02) | github-actions-cicd, secure-development |
| 32 | Inteligência | `ethical-information-ops` | Comunicação estratégica ética, combate à desinformação e transparência, sem perfis individuais ou contas falsas | Planos de comunicação, análises agregadas | GDPR | content-marketing, gdpr, osint-methods |
| 33 | Inteligência | `osint-methods` | Coleta, análise e verificação de fontes abertas, tratando todo conteúdo coletado como não confiável | Relatórios OSINT com evidência por ID | GDPR | data-classification, ethical-information-ops, gdpr |
| 34 | Operações | `backup-recovery` | Backup orientado a impacto de negócio: AWS Backup, PITR, KMS protegido, testes de restauração | Templates CloudFormation, Lambdas de teste | ISO 27001 A.8.13, NIST PR.IP-4/RC.RP-1, CIS 11.1 | *disaster-recovery, business-continuity* |
| 35 | Operações | `business-continuity` | Análise de impacto (BIA), MTD/RTO/RPO e recuperação de área de trabalho | Plano de continuidade, scripts de ativação/desativação | ISO 27001, NIST RC.RP, CIS 14.9 | *disaster-recovery, backup-recovery* |
| 36 | Operações | `change-management` | Mudanças controladas por risco: CAB, testes, rollback, emergência com aprovadores | Workflows de gate, Lambda de emergência | ISO 27001 A.8.32, NIST PR.IP-3, CIS 3.14 | *github-actions-cicd, risk-assessment* |
| 37 | Operações | `disaster-recovery` | DR nativo AWS: Resilience Hub, FIS (caos com stop conditions), failover multi-região, validação de restore | Templates FIS/Resilience Hub, executor Python | ISO 27001, NIST RC.RP, CIS 11.5, AWS Well-Architected | network-security |
| 38 | Qualidade | `accessibility-wcag` | Conformidade WCAG 2.1 AA: semântica, teclado, ARIA e contraste | Marcação acessível, checklists | WCAG 2.1 AA | html-css-best-practices |
| 39 | Qualidade | `html-css-best-practices` | HTML5 semântico, CSS moderno, responsividade, desempenho e markup compatível com CSP estrita | Páginas e estilos | — | accessibility-wcag, seo-optimization, privacy-policy |
| 40 | Qualidade | `seo-optimization` | Meta tags, dados estruturados (JSON-LD seguro), hreflang e desempenho | Metadados e Schema.org | Schema.org | accessibility-wcag, html-css-best-practices |
| 41 | Segurança | `acceptable-use` | Expectativas de comportamento e uso responsável de tecnologia | Política de uso aceitável | ISO 27001 A.5.10 | data-classification |
| 42 | Segurança | `access-control` | Menor privilégio, RBAC, autenticação (MFA com anti-replay), autorização e sessões | Middlewares de auth, políticas IAM | ISO 27001 A.5.15, NIST 800-63B | acceptable-use, secure-development |
| 43 | Segurança | `ai-governance` | Gestão de risco de IA, conformidade com o EU AI Act e governança de uso de LLMs | Política de IA, inventário de modelos | EU AI Act | data-classification, gdpr |
| 44 | Segurança | `cryptography` | Algoritmos aprovados, TLS obrigatório, gestão de chaves, AES-GCM correto | Código de cifragem, política de chaves | ISO 27001 A.8.24, NIST | data-classification, secure-development |
| 45 | Segurança | `data-classification` | Níveis Público/Interno/Confidencial/Restrito, manuseio e descarte (crypto-erase, NIST 800-88) | Rótulos, regras de manuseio | ISO 27001 A.5.12, NIST SP 800-88 | cryptography, privacy-policy, secure-development |
| 46 | Segurança | `incident-response` | Detecção, análise, contenção, erradicação, recuperação e lições aprendidas | Playbooks de incidente | NIST SP 800-61r2, ISO 27035 | *gdpr, stakeholder-registry* |
| 47 | Segurança | `input-validation` | Validação de entrada e codificação de saída contra injeções; CSP sem `unsafe-*`, SRI | Validadores, CSP | OWASP A05 | *secure-development, secure-code-review* |
| 48 | Segurança | `mobile-device-management` | BYOD, segurança de dispositivos pessoais e endpoints, MFA sem SMS | Política de dispositivos | ISO 27001 A.8.1 | access-control, cryptography |
| 49 | Segurança | `network-security` | Proteção de rede cloud-native, zero trust, VPC, acesso por SSM e egress por allowlist | Desenho de VPC, security groups | ISO 27001 A.8.20, zero trust | *aws-s3-cloudfront, disaster-recovery* |
| 50 | Segurança | `open-source` | Governança open source transparente: badges verificáveis, lockfiles, proveniência SLSA | `SECURITY.md`, badges, pipeline de release | SLSA, OpenSSF Scorecard | *github-actions-cicd, vulnerability-management* |
| 51 | Segurança | `owasp-llm-security` | Controles de segurança para LLMs: prevenção de prompt injection, rate limit, filtros best-effort | Wrappers de LLM, configurações | OWASP LLM Top 10, OWASP Agentic | data-classification, secure-development |
| 52 | Segurança | `physical-security` | Segurança de home office, proteção de equipamentos e mesa limpa | Política de segurança física | ISO 27001 A.7 | mobile-device-management, access-control, cryptography, data-classification |
| 53 | Segurança | `privacy-policy` | Framework de privacidade GDPR, privacy by design e direitos dos titulares | Política de privacidade | GDPR | access-control, cryptography, data-classification |
| 54 | Segurança | `secrets-management` | Nunca commitar segredos; uso de variáveis de ambiente, cofres e rotação | Configuração de cofre, regras de varredura | ISO 27001 A.5.17, OWASP A04 | *cryptography, github-actions-cicd* |
| 55 | Segurança | `secure-development` | Security by design no ciclo de desenvolvimento: XSS, logs sem dados sensíveis, erros genéricos | Padrões de código seguro | ISO 27001 A.8.25–A.8.28, OWASP Top 10 | cryptography |
| 56 | Segurança | `segregation-of-duties` | Separação de papéis, controle duplo e controles compensatórios para operação de uma pessoa | Matriz de papéis | ISO 27001 A.5.3 | access-control, secure-development |
| 57 | Segurança | `threat-modeling` | Análise sistemática de ameaças com STRIDE e MITRE ATT&CK | Modelos de ameaça | STRIDE, MITRE ATT&CK | *security-architecture, risk-assessment* |
| 58 | Segurança | `vulnerability-management` | Ciclo de vida de vulnerabilidades com SLAs por severidade | Processo e SLAs de correção | OWASP, NIST, CIS 7 | *secure-code-review, risk-register* |

## 4. Observações

- **Relações explícitas** (texto normal) foram extraídas automaticamente das menções de uma skill no corpo de outra. **Relações em *itálico*** são inferidas pelo domínio, para skills que não citam nenhuma outra.
- **Hubs:** `copilot-agent-patterns` referencia 14 skills, e `secure-development` é a mais referenciada (13 skills apontam para ela).
- **Frontmatter padronizado (2026-12-25):** todas as 58 skills têm `name` igual ao nome da pasta e um `description`. As 9 skills de `governance`/`operations` que usavam `skill_name` sem `description` ganharam os dois campos, e as 8 skills de `security` com nome de exibição (ex.: `Network Security`) passaram a usar o nome da pasta.
