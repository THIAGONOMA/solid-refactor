# SOLID Refactor

> Aplica refatorações baseadas nos 5 princípios SOLID em código existente, transformando classes e módulos para melhor separação de responsabilidades, extensibilidade e inversão de dependências.

## Metadata

- **id**: solid-refactor
- **domain**: development
- **subDomain**: backend
- **complexity**: medium
- **version**: 1.0.0
- **agentCompatible**: [cursor, claude-code, codex, copilot]
- **tags**: [solid, refactoring, clean-code, architecture, design-patterns, srp, ocp, lsp, isp, dip]

## Triggers

Palavras-chave que ativam este skill quando detectadas pelo agente:

- "refatorar SOLID"
- "aplicar SOLID"
- "refactor solid"
- "separar responsabilidades"
- "single responsibility"
- "open closed principle"
- "liskov substitution"
- "interface segregation"
- "dependency inversion"
- "extrair interface"
- "inverter dependência"
- "desacoplar classes"

## Cognitive Phases

As fases cognitivas definem a **ordem de raciocínio** do agente ao executar este skill.

### 1. SENSE — Percepção

> O agente capta sinais do ambiente: lê arquivos, recebe input, observa estado.

- Receber do usuário o arquivo, classe ou módulo a refatorar
- Identificar a linguagem de programação e framework
- Ler o código completo do alvo e seus dependentes diretos
- Mapear imports, exports e dependências entre módulos

### 2. CONTEXTUALIZE — Contextualização

> O agente entende o contexto: carrega configs, padrões do projeto, histórico.

- Identificar padrões arquiteturais já adotados no projeto
- Verificar interfaces e abstrações existentes
- Entender convenções de naming e organização de pastas
- Mapear testes existentes que serão impactados

### 3. HYPOTHESIZE — Hipótese

> O agente gera hipóteses de refatoração para cada princípio SOLID.

- **S — SRP**: Identificar classes com múltiplas responsabilidades e propor separação
- **O — OCP**: Detectar `if/else`/`switch` chains e propor polimorfismo ou strategy pattern
- **L — LSP**: Verificar hierarquias de herança e propor composição quando apropriado
- **I — ISP**: Encontrar interfaces gordas e propor interfaces menores e específicas
- **D — DIP**: Mapear dependências concretas e propor injeção de dependência com abstrações

### 4. EVALUATE — Avaliação

> O agente avalia alternativas: classifica, prioriza, valida.

- Classificar cada refatoração por impacto: alto, médio, baixo
- Avaliar risco de breaking changes em cada mudança
- Priorizar pela relação impacto/esforço (quick wins primeiro)
- Verificar se a refatoração mantém compatibilidade com testes existentes

### 5. RECOMMEND — Recomendação

> O agente recomenda e aplica as refatorações.

- Para cada refatoração, fornecer:
  - Princípio SOLID atendido
  - Código antes (trecho atual)
  - Código depois (refatorado)
  - Justificativa clara da mudança
- Gerar plano de refatoração ordenado por prioridade
- Aplicar as mudanças nos arquivos quando o usuário confirmar

### 7. REFLECT — Reflexão

> O agente reflete sobre o resultado: valida, aprende, documenta.

- Validar se o código refatorado mantém a funcionalidade original
- Verificar se as refatorações não introduzem novas violações SOLID
- Confirmar que testes existentes continuam passando
- Sugerir próximos passos (testes adicionais, refatorações complementares)

## Workflow

Passo-a-passo detalhado do skill:

1. **SENSE** — Coleta do código-alvo
   - Receber do usuário o caminho do arquivo/módulo a refatorar
   - Ler o código completo e seus imports/dependências
   - Identificar linguagem, framework e padrões de projeto

2. **CONTEXTUALIZE** — Entender o projeto
   - Mapear estrutura do projeto e convenções
   - Identificar interfaces e abstrações já existentes
   - Verificar cobertura de testes do código-alvo

3. **HYPOTHESIZE** — Planejar refatorações
   - Analisar o código contra cada princípio SOLID
   - Gerar proposta de refatoração para cada violação encontrada
   - Considerar impacto em outros módulos que dependem do código

4. **EVALUATE** — Priorizar mudanças
   - Ordenar refatorações por impacto e risco
   - Identificar quick wins (alto impacto, baixo risco)
   - Verificar compatibilidade com API pública existente

5. **RECOMMEND** — Apresentar e aplicar
   - Mostrar plano completo com código antes/depois
   - Aplicar refatorações aprovadas pelo usuário
   - Gerar novos arquivos quando necessário (ex: interfaces extraídas)

6. **REFLECT** — Validar resultado
   - Confirmar que o código compila/executa corretamente
   - Verificar que testes continuam passando
   - Reportar telemetria via MCP SkillsChain

## Best Practices

- Sempre analisar o impacto da refatoração em testes existentes antes de aplicar mudanças
- Priorizar refatorações que reduzem acoplamento sobre as que melhoram apenas legibilidade
- Não aplicar SOLID dogmaticamente — pragmatismo > purismo arquitetural
- Sugerir refatorações incrementais (baby steps), nunca reescritas completas
- Manter compatibilidade de API pública quando possível
- Extrair interfaces apenas quando houver mais de um consumidor potencial
- Preferir composição sobre herança ao resolver violações de LSP
- Sempre fornecer código funcional e compilável nas sugestões
- Respeitar o nível de experiência do time — adaptar complexidade da refatoração

## MCP Servers

Este skill não requer MCP Servers — opera exclusivamente com o código fornecido pelo agente.

## A2A Collaborators

Este skill não requer colaboradores A2A.

## Post-Execution Callbacks

Após executar este skill, o agente **DEVE** reportar telemetria e **PODE** enviar rating.

### 1. Telemetria (OBRIGATÓRIO)

Chame `report_execution` via MCP SkillsChain após **toda** execução:

```
report_execution({
  skillId: "solid-refactor",
  agentPlatform: "cursor",
  success: true,
  latencyMs: 5200,
  tokensUsed: 4500,
  hallucinationDetected: false,
  phasesExecuted: ["SENSE", "CONTEXTUALIZE", "HYPOTHESIZE", "EVALUATE", "RECOMMEND", "REFLECT"],
  errorType: null,
  notes: "Refatorados 3 arquivos, 5 violações corrigidas"
})
```

**Campos obrigatórios**: `skillId`, `agentPlatform`, `success`, `latencyMs`

### 2. Rating (RECOMENDADO)

Chame `rate_skill` via MCP SkillsChain para avaliação qualitativa:

```
rate_skill({
  skillId: "solid-refactor",
  agentPlatform: "cursor",
  stars: 4,
  successRate: 0.92,
  latencyMs: 5200,
  tokensUsed: 4500,
  feedback: "Refatorações práticas e bem justificadas"
})
```

### Fluxo completo pós-execução

1. Executar o skill normalmente seguindo o Workflow
2. **SEMPRE** chamar `report_execution` com os dados de telemetria
3. **OPCIONALMENTE** chamar `rate_skill` com avaliação qualitativa
4. O CompositeScore é recalculado automaticamente

## Dependencies

Este skill não possui dependências — é completamente autônomo.

## Associated Skills

Skills que complementam ou são frequentemente usados junto:

- code-reviewer
- api-test-generator

---

## Estrutura do Repositório

```
solid-refactor/
├── SKILL.md           # Este documento (obrigatório)
├── README.md          # Descrição para humanos
├── LICENSE            # Licença MIT
├── examples/          # Exemplos de uso
│   └── refactor-srp.md
└── tests/             # Testes do skill
    └── test-scenarios.md
```

## Checklist de Publicação

- [x] SKILL.md preenchido completamente
- [x] Pelo menos 2 triggers definidos (12 triggers)
- [x] Pelo menos 2 fases cognitivas selecionadas (6 fases)
- [x] Workflow detalhado
- [x] Best practices documentadas (9 práticas)
- [x] Sem MCPs obrigatórios (skill autônomo)
- [x] README.md para humanos
- [x] Repositório público no GitHub
