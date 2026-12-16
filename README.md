# AI Development Framework

**Framework de desenvolvimento de software orientado por agentes de IA, inicialmente integrado ao Abacus AI Desktop.**

Versão: 1.0 (Foundation)  
Status: Em desenvolvimento  
Plataforma inicial: Abacus AI Desktop

---

## 1. O que é o AI Development Framework?

O AI Development Framework é um conjunto de agentes especializados, instruções, workflows e mecanismos de controle de qualidade para auxiliar no desenvolvimento e manutenção de software.

Seu objetivo é receber uma tarefa de desenvolvimento, como um card de correção de bug ou implementação de funcionalidade, e conduzir o processo de ponta a ponta:

1. Analisar o card e seus critérios de aceite.
2. Investigar o código e reproduzir o problema.
3. Identificar a causa raiz.
4. Avaliar os impactos em outros módulos.
5. Projetar testes antes da implementação.
6. Delegar a implementação ao agente Developer.
7. Executar validações independentes de QA.
8. Executar o Quality Gate.
9. Gerar um relatório de entrega.
10. Aguardar aprovação humana antes de realizar o commit.

O framework foi projetado para trabalhar com diferentes linguagens, arquiteturas e tecnologias.

**Os agentes são reutilizáveis. Os manifestos são específicos de cada projeto.**

Isso significa que o mesmo framework pode trabalhar em um projeto Java/Spring Boot, C#/.NET, Python ou outra tecnologia, desde que existam ferramentas e instruções adequadas para o ambiente.

## 2. O que o usuário pode esperar?

Ao instalar o framework em um repositório, o usuário terá acesso a:

- Agentes especializados por responsabilidade.
- Descoberta automática das características técnicas do projeto.
- Proposta de configuração personalizada.
- Manifestos que definem arquitetura, padrões e qualidade.
- Execução coordenada de tarefas.
- Testes orientados a comportamento.
- Revisão independente por dois agentes de QA.
- Quality Gate baseado em ferramentas reais.
- Relatórios com evidências e pendências.
- Controle humano sobre operações sensíveis.

### O que o framework não promete

O framework não garante que todo problema será resolvido automaticamente.

A execução pode ser bloqueada quando:

- Faltarem informações no card.
- Não houver ambiente de testes disponível.
- Não existirem credenciais autorizadas.
- Uma ferramenta necessária não estiver disponível.
- Houver conflitos entre código e manifestos.
- Os critérios de qualidade não forem atendidos.

Nessas situações, o framework deve informar o impedimento, em vez de declarar sucesso sem evidências.

---

## 3. Arquitetura geral

O framework é dividido em duas partes.

### 3.1. Framework global

Contém as regras, agentes, workflows, skills e contratos utilizados em qualquer projeto.

O usuário normalmente não precisa alterar esses arquivos para trabalhar em um novo repositório.

### 3.2. Configuração específica do projeto

Contém as informações e regras particulares do repositório em que o framework está instalado.

É aqui que o usuário define:

- Linguagem e tecnologias.
- Arquitetura.
- Padrões de desenvolvimento.
- Bibliotecas permitidas.
- Estratégia de testes.
- Critérios de qualidade.
- Regras de segurança.
- Contexto e regras de negócio.

O framework utiliza essas informações para orientar todos os agentes.

---

## 4. Como instalar no Abacus AI Desktop

### Pré-requisitos

- Abacus AI Desktop.
- Acesso ao repositório do projeto.
- Permissão para ler e modificar os arquivos necessários.
- Ambiente de desenvolvimento configurado.
- Ferramentas de build e testes do projeto disponíveis.

### Passo 1 — Obter o framework

Clone ou copie o repositório do AI Development Framework.

```bash
git clone <FRAMEWORK_REPOSITORY_URL>
```

### Passo 2 — Instalar no projeto

Copie os arquivos e diretórios necessários do framework para a raiz do repositório de destino.

A instalação deve preservar a estrutura de diretórios e os arquivos existentes do projeto.

Estrutura esperada:

```text
meu-projeto/
│
├── AGENTS.md
├── README.md
│
├── .agents/
│   ├── agents/
│   └── skills/
│
├── .ai/
│   ├── core/
│   ├── discovery/
│   ├── manifest/
│   ├── templates/
│   ├── workflows/
│   ├── project/
│   ├── project-template/   (reservado)
│   └── schemas/            (reservado)
│
├── scripts/
│   ├── validate-manifests/ (reservado)
│   └── run-quality-gate/   (reservado)
│
├── src/
└── ...
```

Não sobrescreva configurações preexistentes sem verificar seu conteúdo.

### Passo 3 — Abrir o projeto no Abacus

Abra o repositório instalado no Abacus AI Desktop.

O ambiente deverá conseguir acessar:

- `AGENTS.md`, como ponto de entrada das instruções.
- `.agents/agents/`, para os agentes especializados.
- `.agents/skills/`, para as habilidades reutilizáveis.
- `.ai/`, para as regras globais, manifestos e workflows.

A descoberta e a delegação de agentes precisam ser verificadas no ambiente e na configuração de modelo escolhidos.

### Passo 4 — Executar o Project Discovery

Solicite ao framework:

```text
Execute o Project Discovery.

Analise a estrutura do projeto, identifique as tecnologias,
arquitetura, convenções, ferramentas de testes e qualidade.

Gere uma proposta de configuração dos manifestos.

Não altere o código-fonte.
Não modifique arquivos existentes.
Não aprove automaticamente nenhum manifesto.

Apresente as descobertas, evidências e decisões
que precisam de aprovação humana.
```

### Passo 5 — Aprovar os manifestos

Revise as propostas geradas.

Após a aprovação, os manifestos passam a ser a referência técnica para os agentes naquele projeto.

---

## 5. Estrutura de diretórios e responsabilidade de cada arquivo

Esta seção é especialmente importante: ela explica onde cada configuração deve ser feita e quais arquivos não devem ser alterados durante o uso normal.

### Estrutura global

```text
.
│
├── AGENTS.md
├── README.md
│
├── .agents/
│   ├── agents/
│   │   ├── orchestrator.md
│   │   ├── analyst.md
│   │   ├── debugger.md
│   │   ├── test-engineer.md
│   │   ├── developer.md
│   │   ├── qa-requirements.md
│   │   ├── qa-adversarial.md
│   │   └── quality-auditor.md
│   └── skills/
│
├── .ai/
│   ├── core/
│   │   ├── constitution.md
│   │   ├── foundation.md
│   │   ├── orchestration-protocol.md
│   │   ├── execution-protocol.md
│   │   ├── approval-policy.md
│   │   └── evidence-policy.md
│   │
│   ├── discovery/
│   │   ├── discovery-protocol.md
│   │   ├── discovery-checklist.md
│   │   └── confidence-rules.md
│   │
│   ├── manifest/
│   │   ├── manifest-contract.md
│   │   ├── project-manifest.schema.json
│   │   ├── architecture-manifest.schema.json
│   │   ├── coding-standards.schema.json
│   │   ├── testing-manifest.schema.json
│   │   ├── quality-manifest.schema.json
│   │   └── security-manifest.schema.json
│   │
│   ├── templates/
│   │   ├── project-manifest.yaml
│   │   ├── architecture-manifest.yaml
│   │   ├── coding-standards.yaml
│   │   ├── testing-manifest.yaml
│   │   ├── quality-manifest.yaml
│   │   ├── security-manifest.yaml
│   │   └── business-context.md
│   │
│   ├── workflows/
│   │   ├── card-intake.md
│   │   ├── investigation.md
│   │   ├── test-first.md
│   │   ├── implementation.md
│   │   ├── independent-qa.md
│   │   ├── quality-gate.md
│   │   └── delivery.md
│   │
│   ├── project/
│   │   └── ...
│   │
│   ├── project-template/   (reservado, vazio)
│   └── schemas/            (reservado, vazio)
│
└── scripts/
    ├── validate-manifests/ (reservado, vazio)
    └── run-quality-gate/   (reservado, vazio)
```

Os diretórios marcados como reservados existem para evolução futura e ainda não contêm arquivos. `.ai/project/` é preenchido por projeto, conforme a Seção 6.

### 5.1. `.ai/core/`

Contém as regras fundamentais do framework.

| Arquivo | Responsabilidade |
|---|---|
| `constitution.md` | Define princípios e regras obrigatórias para todos os agentes. |
| `foundation.md` | Explica a arquitetura e os componentes fundamentais. |
| `orchestration-protocol.md` | Define como o Orchestrator coordena os agentes. |
| `execution-protocol.md` | Define etapas, estados e regras de execução. |
| `approval-policy.md` | Define quais ações exigem autorização humana. |
| `evidence-policy.md` | Define quais evidências são necessárias para declarar resultados. |

**O usuário não deve alterar esses arquivos para personalizar um projeto.**

Alterações nessa pasta representam mudanças no próprio framework.

### 5.2. `.ai/discovery/`

Contém as regras de descoberta e classificação do projeto.

| Arquivo | Responsabilidade |
|---|---|
| `discovery-protocol.md` | Define como analisar um repositório. |
| `discovery-checklist.md` | Lista os elementos que precisam ser investigados. |
| `confidence-rules.md` | Define quando uma descoberta é confirmada, inferida ou desconhecida. |

Normalmente, esses arquivos também não precisam ser alterados pelo usuário.

### 5.3. `.ai/manifest/`

Contém os contratos e schemas que definem como os manifestos devem ser estruturados.

| Arquivo | Responsabilidade |
|---|---|
| `manifest-contract.md` | Define regras comuns a todos os manifestos. |
| `project-manifest.schema.json` | Valida o manifesto principal do projeto. |
| `architecture-manifest.schema.json` | Valida configurações arquiteturais. |
| `coding-standards.schema.json` | Valida padrões de código e nomenclatura. |
| `testing-manifest.schema.json` | Valida estratégia, execução e coleta de cobertura de testes. |
| `quality-manifest.schema.json` | Valida baseline, Quality Gate, cobertura e critérios de qualidade. |
| `security-manifest.schema.json` | Valida critérios de segurança. |

Os schemas são mantidos pelo framework. Não devem ser utilizados para guardar as regras específicas de um projeto.

### 5.4. `.ai/templates/`

Contém modelos iniciais dos arquivos de configuração.

| Arquivo | Responsabilidade |
|---|---|
| `project-manifest.yaml` | Modelo de identificação e tecnologias do projeto. |
| `architecture-manifest.yaml` | Modelo de arquitetura e dependências entre camadas. |
| `coding-standards.yaml` | Modelo de padrões de código e nomenclatura. |
| `testing-manifest.yaml` | Modelo de estratégia, níveis, ferramentas, execução, dados de teste e coleta de cobertura. |
| `quality-manifest.yaml` | Modelo de baseline, Quality Gate, cobertura, análise estática e dívida técnica. |
| `security-manifest.yaml` | Modelo de requisitos de segurança. |
| `business-context.md` | Modelo para descrever regras e contexto de negócio. |

Esses arquivos são referências para criação dos manifestos reais. Os seis templates YAML são válidos contra os schemas em estado `DRAFT` (`manifest.status: DRAFT`, `approval.status: PENDING`) e usam `UNSPECIFIED`/`UNKNOWN` para valores ainda não estabelecidos.

O usuário não deve editar os templates para personalizar apenas um projeto. Deve editar os arquivos correspondentes dentro de `.ai/project/`.

### 5.5. `.ai/workflows/`

Contém os processos executados pelo framework.

| Arquivo | Responsabilidade |
|---|---|
| `card-intake.md` | Processo de recebimento e classificação do card. |
| `investigation.md` | Processo de análise, reprodução e causa raiz. |
| `test-first.md` | Processo de projeto e validação de testes antes da implementação. |
| `implementation.md` | Processo de implementação e validação da implementação. |
| `independent-qa.md` | Processo de QA independente (QA Requirements e QA Adversarial). |
| `quality-gate.md` | Processo de auditoria e Quality Gate, incluindo a verificação do Sonar quando configurado. |
| `delivery.md` | Processo de relatório de entrega e aprovação humana. |

Esses arquivos determinam como o framework conduz seus processos, não quais tecnologias cada projeto utiliza.

---

## 6. Arquivos que o usuário deve alterar em cada projeto

Esta é a principal área de personalização.

Após a instalação, o usuário trabalhará principalmente com os arquivos de `.ai/project/`.

```text
.ai/
│
├── project/
│   ├── project-manifest.yaml
│   ├── architecture-manifest.yaml
│   ├── coding-standards.yaml
│   ├── testing-manifest.yaml
│   ├── quality-manifest.yaml
│   ├── security-manifest.yaml
│   └── business-context.md
│
└── ...
```

### 6.1. `project-manifest.yaml`

Identifica o projeto e suas tecnologias.

O que configurar:

- Nome, descrição e ciclo de vida do projeto.
- Repositório (tipo, raiz, branch padrão).
- Linguagens e versões.
- Frameworks, ferramentas de build, bancos de dados, mensageria, nuvem, infraestrutura e observabilidade.
- Módulos existentes.
- Ambientes.
- Documentação relevante.
- Restrições críticas do projeto.

Todo manifesto começa pelo bloco `manifest` (metadados comuns), definido no `manifest-contract.md`. Nos exemplos seguintes, o bloco `manifest` é omitido por brevidade, alterando apenas o `manifest_type` correspondente.

Exemplo:

```yaml
project:
  name: "payment-api"
  description: "API de pagamentos"
  lifecycle: "EXISTING"

  repository:
    type: "GIT"
    root: "."
    default_branch: "main"
    confidence: "CONFIRMED"
    evidence_references: ["FIND-001"]

  technologies:
    languages:
      - name: "Java"
        version: "21"
        usage: "ACTIVE"
        confidence: "CONFIRMED"
        evidence_references: ["FIND-001"]
    frameworks:
      - name: "Spring Boot"
        version: "3.3"
        usage: "ACTIVE"
        confidence: "CONFIRMED"
        evidence_references: ["FIND-002"]
    build_tools: []
    databases: []
    messaging: []
    cloud: []
    infrastructure: []
    observability: []

  modules:
    - id: "payment"
      name: "Payment"
      path: "payment"
      purpose: "Processamento de pagamentos"
      type: "SERVICE"
      confidence: "CONFIRMED"
      evidence_references: ["FIND-003"]

  environments: []
```

### 6.2. `architecture-manifest.yaml`

Define como o software deve ser organizado.

O que configurar:

- Estilo arquitetural.
- Componentes e responsabilidades.
- Camadas.
- Direção das dependências (permitidas, proibidas, obrigatórias e condicionais).
- Padrões arquiteturais.
- Fronteiras.
- Mecanismos e fluxos de comunicação.
- Restrições arquiteturais.
- Decisões arquiteturais.

Exemplo:

```yaml
architecture:
  overview:
    description: "Arquitetura hexagonal"
    confidence: "CONFIRMED"
    evidence_references: ["FIND-010"]

  styles:
    - name: "HEXAGONAL"
      description: "Portas e adaptadores"
      classification: "OBSERVED"
      confidence: "CONFIRMED"
      evidence_references: ["FIND-010"]

  layers:
    - id: "domain"
      name: "Domain"
      responsibility: "Regras de negócio"
      path_patterns: ["src/main/java/**/domain/**"]
      forbidden_dependencies: ["infrastructure"]
      classification: "OBSERVED"
      confidence: "CONFIRMED"
      evidence_references: ["FIND-011"]

  dependency_rules:
    - id: "dep-001"
      source: "domain"
      target: "infrastructure"
      direction: "FORBIDDEN"
      description: "O domínio não deve depender da infraestrutura"
      classification: "PROHIBITED"
      confidence: "CONFIRMED"
      evidence_references: ["FIND-011"]
      rationale: "Isolamento do domínio"

  components: []
  patterns: []
  boundaries: []
  communication:
    mechanisms: []
    synchronous: []
    asynchronous: []
  constraints: []
```

### 6.3. `coding-standards.yaml`

Define como o código deve ser escrito.

O que configurar:

- Padrões por linguagem.
- Nomenclatura de classes, métodos e demais elementos.
- Formatação e ferramentas de formatação.
- Organização de diretórios e pacotes.
- Convenções de implementação (injeção de dependências, imutabilidade, abstração).
- Tratamento de erros e validação.
- Logging e dados sensíveis.
- Documentação e comentários.
- Convenções de API.
- Bibliotecas aprovadas e proibidas.
- Regras qualitativas de manutenibilidade.
- Práticas de segurança no código.

Os thresholds numéricos de complexidade, duplicação e cobertura ficam no `quality-manifest.yaml`.

### 6.4. `testing-manifest.yaml`

Define como o projeto deve ser testado.

O que configurar:

- Estratégia de testes.
- Níveis de teste e ferramentas por nível.
- Política de test-first e validação RED/GREEN.
- Coleta de cobertura (os thresholds de cobertura ficam no `quality-manifest.yaml`).
- Comandos de execução e política de falha.
- Dados de teste e política de dados sensíveis.
- Evidências de teste.
- Automação e execução em pipeline.
- Requisitos de ambiente.
- Testes especializados.
- Exceções aprovadas.

### 6.5. `quality-manifest.yaml`

Define os critérios objetivos para aprovação.

O que configurar:

- Baseline de qualidade.
- Quality Gate: verificações, bloqueio e política de decisão.
- Cobertura mínima e alvo por métrica (linhas, branches, statements, funções etc.) e política de código novo.
- Dimensões de qualidade e métricas (complexidade, duplicação, confiabilidade etc.).
- Análise estática e análise de licenças.
- Referências para análise de segurança e de dependências.
- Política de dívida técnica.
- Exceções de qualidade.
- Evidências obrigatórias e requisitos de entrega.
- Políticas customizadas.

Exemplo:

```yaml
quality:
  baseline:
    strategy: "MAIN_BRANCH"
    reference: "main"
    commit_reference: "abc123"
    classification: "OBSERVED"
    confidence: "CONFIRMED"
    evidence_references: ["FIND-020"]

  quality_gate:
    enabled: true
    evaluation_scope: "NEW_CODE"
    blocking_policy: "ALL_REQUIRED_CHECKS"
    checks:
      - id: "coverage-line"
        name: "Cobertura de linhas"
        description: "Cobertura mínima de linhas para código novo"
        category: "COVERAGE"
        blocking: true
        enabled: true
        tool_reference: "JaCoCo"
        threshold_reference: "QUALITY:coverage.metrics[LINE]"
        scope: "NEW_CODE"
        failure_behavior: "FAIL"
        source_manifest: "TESTING"
        source_reference: "TESTING:coverage_collection"
        classification: "REQUIRED"
        confidence: "CONFIRMED"
        evidence_references: ["FIND-021"]
    decision_policy:
      pass_conditions: ["Todas as verificações obrigatórias aprovadas"]
      fail_conditions: ["Qualquer verificação obrigatória reprovada"]
      blocked_conditions: ["Evidência obrigatória ausente"]
    classification: "REQUIRED"
    confidence: "CONFIRMED"
    evidence_references: ["FIND-021"]

  coverage:
    enabled: true
    measurement_reference: "TESTING:coverage_collection"
    scope: "NEW_CODE"
    metrics:
      - name: "LINE"
        enabled: true
        minimum_percentage: 80
        target_percentage: 90
        blocking: true
        classification: "REQUIRED"
        confidence: "CONFIRMED"
        evidence_references: ["FIND-021"]
    new_code_policy:
      enabled: true
      minimum_percentage: 80
      baseline_reference: "main"
      classification: "REQUIRED"
      confidence: "CONFIRMED"
      evidence_references: ["FIND-021"]
    classification: "REQUIRED"
    confidence: "CONFIRMED"
    evidence_references: ["FIND-021"]

  dimensions:
    - name: "MAINTAINABILITY"
      enabled: true
      evaluation_scope: "NEW_CODE"
      metrics: []
      rules: []
      classification: "OBSERVED"
      confidence: "CONFIRMED"
      evidence_references: ["FIND-022"]

  analysis:
    static_analysis:
      enabled: false
      tools: []
      rules: []
      classification: "UNSPECIFIED"
      confidence: "UNKNOWN"
      evidence_references: []
    license_analysis:
      enabled: false
      tools: []
      rules: []
      classification: "UNSPECIFIED"
      confidence: "UNKNOWN"
      evidence_references: []
    security_analysis_reference: "SECURITY:dependency_security.vulnerability_scanning"
    dependency_analysis_reference: "SECURITY:dependency_security.vulnerability_scanning"

  technical_debt:
    policy: "NO_NEW_DEBT"
    new_debt_policy: "PROHIBITED"
    baseline_debt_policy: "MUST_NOT_INCREASE"
    approval_required: true
    classification: "REQUIRED"
    confidence: "CONFIRMED"
    evidence_references: ["FIND-023"]

  exceptions: []

  evidence:
    required_artifacts: []
    execution_provenance: true
    freshness_policy: "CURRENT_COMMIT_ONLY"
    missing_evidence_behavior: "BLOCKED"
    classification: "REQUIRED"
    confidence: "CONFIRMED"
    evidence_references: ["FIND-024"]
```

### 6.6. `security-manifest.yaml`

Define as regras de segurança.

O que configurar:

- Governança de segurança e nível de segurança.
- Proteção de dados, criptografia e retenção.
- Gerenciamento de segredos e detecção de exposição.
- Autenticação, sessão, tokens e MFA.
- Autorização e política de acesso padrão.
- Validação de entrada e codificação de saída.
- Segurança de API.
- Segurança de dependências e cadeia de suprimentos.
- Segurança de infraestrutura e ambientes.
- Gerenciamento de vulnerabilidades e política de risco aceito.
- Exceções de segurança.
- Evidências de segurança.
- Políticas customizadas.

As verificações de segurança são registradas no Quality Gate do `quality-manifest.yaml`.

### 6.7. `business-context.md`

Explica o negócio e suas regras.

O que documentar:

- Objetivo do sistema.
- Principais funcionalidades.
- Conceitos do domínio.
- Regras de negócio.
- Fluxos importantes.
- Integrações externas.
- Restrições operacionais.
- Termos específicos do negócio.

Esse arquivo é importante porque os agentes não devem interpretar regras de negócio somente com base nos nomes das classes ou nos comentários do código.

---

## 7. O que cada pasta e arquivo significa no projeto

Além dos manifestos, existem arquivos que controlam o comportamento dos agentes no Abacus.

### `AGENTS.md`

Ponto de entrada das instruções do projeto.

Deve informar:

- Que o projeto utiliza o AI Development Framework.
- Onde estão as regras globais.
- Onde estão os manifestos.
- Qual agente coordena o trabalho.
- Qual workflow deve ser seguido.
- Quais restrições são obrigatórias.

Não deve duplicar toda a documentação do framework.

### `.agents/agents/`

Contém as definições dos agentes especializados.

| Agente | Responsabilidade |
|---|---|
| `orchestrator.md` | Coordena o ciclo completo. |
| `analyst.md` | Interpreta o card e os requisitos. |
| `debugger.md` | Investiga e identifica a causa raiz. |
| `test-engineer.md` | Projeta os testes antes da correção. |
| `developer.md` | Implementa a solução. |
| `qa-requirements.md` | Verifica os critérios de aceite. |
| `qa-adversarial.md` | Investiga falhas e regressões. |
| `quality-auditor.md` | Audita o resultado e o Quality Gate. |

Esses agentes são mantidos pelo framework.

### `.agents/skills/`

Contém habilidades reutilizáveis que os agentes podem carregar conforme a tarefa.

Skills previstas:

| Skill | Responsabilidade |
|---|---|
| `architecture` | Analisar e respeitar a arquitetura. |
| `debugging` | Investigar problemas. |
| `git` | Aplicar convenções e controles Git. |
| `security` | Avaliar requisitos de segurança. |

As pastas de skills existem como placeholders; o conteúdo será definido em etapa posterior. As skills devem consultar os manifestos do projeto em vez de assumir tecnologias específicas.

---

## 8. O que não deve ser alterado pelo usuário

| Arquivo ou pasta | Alteração normal |
|---|---|
| `.ai/core/` | Não alterar |
| `.ai/discovery/` | Não alterar |
| `.ai/manifest/` | Não alterar |
| `.ai/workflows/` | Não alterar |
| `.ai/templates/` | Não alterar |
| `.ai/project-template/` | Não alterar (reservado) |
| `.ai/schemas/` | Não alterar (reservado) |
| `scripts/` | Não alterar |
| `.agents/agents/` | Não alterar |
| `.agents/skills/` | Não alterar |
| `AGENTS.md` | Alterar somente para integração ou personalização de instruções do projeto |
| `.ai/project/` | Personalização normal do projeto |

Modificações no framework devem ser tratadas como evolução do próprio framework, e não como configuração de um repositório específico.

---

## 9. Como executar um card

Depois de instalar e aprovar os manifestos, o usuário poderá fornecer um card ao Orchestrator.

Exemplo:

```text
CARD: PAY-123

Título:
Erro ao processar pagamento com valor decimal.

Descrição:
O sistema apresenta comportamento incorreto
ao processar pagamentos com determinados valores.

Resultado esperado:
O valor deve ser calculado e persistido corretamente.

Como reproduzir:
1. Acessar o fluxo de pagamento.
2. Informar os dados de teste.
3. Executar a operação.
4. Verificar o resultado.

Critérios de aceite:
- O valor deve ser persistido corretamente.
- Não deve haver regressão nos pagamentos existentes.
- Os testes devem comprovar o comportamento.
```

O framework deverá:

1. Validar o contexto e os manifestos.
2. Analisar o card.
3. Investigar o problema.
4. Apresentar a causa raiz.
5. Criar testes que reproduzam o defeito.
6. Implementar a correção.
7. Executar os dois QAs.
8. Executar o Quality Gate.
9. Gerar o relatório.
10. Aguardar aprovação.

---

## 10. Quality Gate

O Quality Gate deve ser baseado em resultados objetivos.

Exemplos de verificações:

| Verificação | Critério |
|---|---|
| Build | Deve passar |
| Testes | Todos os obrigatórios aprovados |
| Cobertura de linhas | Conforme `quality-manifest.yaml` |
| Cobertura de branches | Conforme `quality-manifest.yaml` |
| Dimensões e métricas de qualidade | Conforme `quality-manifest.yaml` |
| Duplicação e complexidade | Conforme `quality-manifest.yaml` |
| Análise estática | Conforme `quality-manifest.yaml` |
| Sonar (quando configurado) | Resultado obrigatório conforme `quality-manifest.yaml`; ausência ou relatório desatualizado = `BLOCKED` |
| Segurança | Conforme `security-manifest.yaml` e verificações registradas no Quality Gate |
| Arquitetura | Compatibilidade com o `architecture-manifest.yaml` |
| QA independente | Dois resultados aprovados |
| Revisão do diff | Obrigatória |

Uma ferramenta indisponível não significa aprovação.

Quando o `quality-manifest.yaml` declarar o Sonar como ferramenta obrigatória, a ausência, a não execução ou o relatório desatualizado do Sonar resulta em `BLOCKED`.

Quando não for possível comprovar um critério, o resultado deve ser `BLOCKED` ou `NOT_APPLICABLE`, conforme o caso.

---

## 11. Relatório de entrega

Ao finalizar um card, o framework deverá apresentar:

- Identificação do card.
- Descrição do problema.
- Comportamento esperado.
- Causa raiz.
- Solução implementada.
- Arquivos modificados.
- Testes criados e executados.
- Resultado do QA Requirements.
- Resultado do QA Adversarial.
- Cobertura de linhas e branches.
- Dimensões e métricas de qualidade.
- Duplicação e complexidade.
- Resultado da análise estática.
- Resultado do Quality Gate.
- Pendências e limitações.
- Sugestão de mensagem de commit.

O relatório também deve informar se o trabalho está aprovado ou se existem impedimentos.

**O framework não executa commit ou push automaticamente.**

Após apresentar o relatório, aguarda autorização humana.

---

## 12. Configuração de novos projetos

O framework foi projetado para ser reutilizado em vários repositórios.

Ao instalar em um novo projeto:

1. Copie os arquivos globais do framework.
2. Execute o Project Discovery.
3. Revise as descobertas.
4. Aprove os manifestos.
5. Valide a configuração.
6. Execute um card de teste.

Não é necessário reconstruir os agentes para cada linguagem ou arquitetura.

É necessário apenas fornecer a configuração correta e garantir que as ferramentas exigidas estejam disponíveis.

---

## 13. Limitações conhecidas

A primeira versão será desenvolvida e validada no Abacus AI Desktop.

A disponibilidade de subagentes, execução paralela, ferramentas, browser e permissões depende do modelo e do ambiente utilizado.

O framework deverá oferecer um modo de execução sequencial quando a delegação paralela não estiver disponível.

A integração com outras plataformas, como GitHub Copilot, será tratada em uma etapa futura.

---

## 14. Roadmap

| Fase | Entrega | Status |
|---|---|---|
| 1 | Foundation | Em revisão |
| 2 | Project Discovery e manifestos | Em revisão (templates criados) |
| 3 | Agentes especializados | Em revisão |
| 4 | Workflows de desenvolvimento | Em especificação (arquivos criados, conteúdo pendente) |
| 5 | Quality Gate determinístico | Planejado |
| 6 | Validação no Abacus Desktop | Planejado |
| 7 | Adaptador GitHub Copilot | Futuro |

---

## 15. Princípios do projeto

1. Um único framework para diferentes projetos.
2. Agentes especializados com responsabilidades bem definidas.
3. Manifestos específicos por projeto.
4. Descoberta baseada em evidências.
5. Aprovação humana para decisões importantes.
6. Testes antes da implementação.
7. QA independente.
8. Quality Gate determinístico.
9. Nenhum sucesso declarado sem evidências.
10. Preservação da integridade do código e do repositório.

---

**AI Development Framework**

*Desenvolvimento de software orientado por agentes, com governança, qualidade e autonomia controlada.*# template-ia-agents
