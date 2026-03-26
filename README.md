# 🔧 SOLID Refactor — SkillsChain Skill

**Aplica refatorações baseadas nos 5 princípios SOLID em código existente.**

[![SkillsChain Compatible](https://img.shields.io/badge/SkillsChain-v1.0-818cf8)](https://github.com/THIAGONOMA/skillschain)
[![SOLID](https://img.shields.io/badge/SOLID-5%20princípios-34d399)](.)
[![Platforms](https://img.shields.io/badge/Cursor%20%7C%20Claude%20%7C%20Codex%20%7C%20Copilot-compatible-38bdf8)](.)
[![No Dependencies](https://img.shields.io/badge/deps-zero-f59e0b)](.)

---

## O que faz?

Este skill instrui agentes IA a **aplicarem refatorações SOLID** em código existente, não apenas identificando violações mas gerando o código refatorado:

| Princípio | Refatoração |
|-----------|-------------|
| **S** — Single Responsibility | Separa classes com múltiplas responsabilidades em módulos focados |
| **O** — Open/Closed | Substitui `if/else`/`switch` chains por polimorfismo e Strategy Pattern |
| **L** — Liskov Substitution | Converte heranças problemáticas em composição |
| **I** — Interface Segregation | Divide interfaces gordas em contratos menores e específicos |
| **D** — Dependency Inversion | Extrai abstrações e implementa injeção de dependência |

## Diferenciais

- **Zero dependências** — não requer MCPs, funciona com qualquer agente
- **Ação, não apenas análise** — gera código refatorado pronto para uso
- **Incremental** — propõe baby steps, não reescritas
- **Multi-linguagem** — TypeScript, Python, Java, C#, Go, Kotlin, Ruby, PHP, Rust

## Como Usar

### 1. Com Cursor (`.mdc`)

Baixe o skill via MCP SkillsChain:

```bash
search_skills({ query: "solid refactor" })
download_skill({ skillId: "solid-refactor", platform: "cursor" })
```

Depois basta pedir ao agente:

> "Refatore a classe UserService aplicando SOLID"

> "Separe responsabilidades do módulo auth/"

> "Inverta as dependências concretas em OrderProcessor"

### 2. Com Claude Code

```bash
download_skill({ skillId: "solid-refactor", platform: "claude-code" })
```

### 3. Com Codex / Copilot

```bash
download_skill({ skillId: "solid-refactor", platform: "codex" })
```

## Fases Cognitivas

O skill utiliza **6 das 7 fases cognitivas** do SkillsChain:

```
SENSE → CONTEXTUALIZE → HYPOTHESIZE → EVALUATE → RECOMMEND → REFLECT
  📡         🔍              💡           ⚖️          🔧         🪞
Lê código  Mapeia deps   Planeja      Prioriza    Aplica     Valida
                         refatorações  mudanças    código     resultado
```

## Exemplo de Uso

**Antes** — Classe com múltiplas responsabilidades:

```typescript
class UserService {
  async createUser(data: CreateUserDTO) { /* auth + profile + notification */ }
  async sendWelcomeEmail(userId: string) { /* email logic */ }
  async updatePermissions(userId: string, perms: string[]) { /* auth logic */ }
  async generateReport(userId: string) { /* reporting logic */ }
}
```

**Depois** — Responsabilidades separadas:

```typescript
class UserCreationService {
  constructor(
    private auth: AuthService,
    private notifications: NotificationService
  ) {}
  async createUser(data: CreateUserDTO) { /* focused creation */ }
}

class UserNotificationService {
  async sendWelcomeEmail(userId: string) { /* email only */ }
}

class PermissionService {
  async updatePermissions(userId: string, perms: string[]) { /* auth only */ }
}

class UserReportService {
  async generateReport(userId: string) { /* reporting only */ }
}
```

## Licença

MIT — use livremente em qualquer projeto.

---

**Publicado por [@thiagonobredev](https://github.com/thiagonobredev) via [SkillsChain](https://github.com/THIAGONOMA/skillschain)**
