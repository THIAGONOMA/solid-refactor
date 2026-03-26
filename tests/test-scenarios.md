# Test Scenarios — SOLID Refactor

## Cenário 1: SRP — Classe com múltiplas responsabilidades

**Input**: Classe `UserService` com autenticação, perfil, notificação e permissões.
**Esperado**: Separação em `AuthService`, `ProfileService`, `NotificationService`, `PermissionService`.
**Validação**: Cada classe resultante tem no máximo 1 razão para mudar.

## Cenário 2: OCP — Switch chain para tipos de desconto

**Input**: Função com `switch(discountType)` que precisa ser editada para novo tipo.
**Esperado**: Strategy Pattern com interface `DiscountStrategy` e implementações por tipo.
**Validação**: Novo tipo de desconto pode ser adicionado sem modificar código existente.

## Cenário 3: DIP — Dependência concreta em repositório

**Input**: `OrderService` que instancia `new PostgresRepository()` internamente.
**Esperado**: Extração de interface `OrderRepository` e injeção via construtor.
**Validação**: `OrderService` depende apenas da abstração, não da implementação.

## Cenário 4: ISP — Interface gorda

**Input**: Interface `Animal` com `fly()`, `swim()`, `walk()` onde nem todos implementam tudo.
**Esperado**: Interfaces segregadas `Flyable`, `Swimmable`, `Walkable`.
**Validação**: Nenhuma classe implementa método que não usa.

## Cenário 5: Skill autônomo — sem MCPs

**Input**: Qualquer código em TypeScript, Python, Java.
**Esperado**: Refatoração funciona sem nenhum MCP Server configurado.
**Validação**: Todas as fases cognitivas executam corretamente sem dependências externas.
