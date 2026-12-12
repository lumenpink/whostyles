# ☭ Normas e Diretrizes Compiladas do Repositório

> **Aviso de Integridade:**
> Este documento foi montado automaticamente pelo CCCP (`cccp sync` / `assemble`).
> A precedência é estrita de baixo para cima: cada camada subsequente sobrepõe as definições anteriores.

### 🌳 Árvore de Herança e Precedência Resolvida:

---



<!-- ===================================================================== -->
<!-- ESPECIFICAÇÃO TÁTICA DA STACK: PHP -->
<!-- ===================================================================== -->

# GOST Language Specification: PHP
**Identificador da Stack:** `php`  
**Padrão Base:** GOST `1.0.0`

---

## 1. Visão Geral e Filosofia
Esta especificação define os requisitos de engenharia, ferramentas e padrões para desenvolvimento em **PHP** no ecossistema GOST.

O ecossistema adota **PHP 8.5+** como estado da arte canônico de runtime e compilação, mantendo **suporte reverso mandatório a partir do PHP 8.2** (`"php": "^8.2 || ^8.3 || ^8.4 || ^8.5"` ou `>=8.2` no `composer.json`). O código de bibliotecas e serviços deve ser validado para operar sem quebra no baseline 8.2, impondo `declare(strict_types=1);` em todos os arquivos de código-fonte.

---

## 2. Ferramental Mandatório de Testes & Qualidade

| Requisito GOST | Ferramenta Padrão | Comando de Validação no CI |
|---|---|---|
| **Test Runner** | **Pest** | `vendor/bin/pest` |
| **Cobertura (≥ 90%)** | **Pest Coverage** | `vendor/bin/pest --coverage --min=90` |
| **Testes de Mutação** | **Infection** | `vendor/bin/infection --min-msi=80 --min-covered-msi=85` |
| **Análise Estática** | **PHPStan** (Nível Máximo) | `vendor/bin/phpstan analyse --level=max` |
| **Formatação Determinística** | **Laravel Pint** | `vendor/bin/pint --test` |
| **Auditoria de Segurança** | **Composer Audit** | `composer audit` |

---

## 3. Gestão de Dependências (Twelve-Factor)
1. **Lockfile Obrigatório:** O arquivo `composer.lock` **DEVE** estar commitado na raiz.
2. **Build Hermético:** Instalação em CI e containers executada estritamente com:
   ```bash
   composer install --no-dev --no-interaction --prefer-dist --optimize-autoloader
   ```
3. **Anti-Bloat:** Bibliotecas externas devem ser justificadas no ticket. Proibido pacotes utilitários de função única solucionáveis em PHP nativo.

---

## 4. Arquitetura de Domínio & SOLID Pragmático
1. **Estrutura de Pastas Canônica:**
   ```text
   src/
   ├── Domain/             # Modelos puros, Backed Enums, Interfaces de Portas
   │   ├── Models/
   │   ├── Enums/          # Status, Roles (backed enums)
   │   └── Ports/          # Contratos e Interfaces de I/O
   ├── Application/        # Use cases / Handlers de orquestração
   │   └── UseCases/
   └── Infrastructure/     # Adaptadores concretos
       ├── Persistence/    # SQLite/Pdo e In-Memory Fakes
       ├── Http/           # Controllers e Middlewares
       └── Console/        # Comandos CLI
   tests/
   ├── Unit/               # Testes herméticos instantâneos com Fakes em memória
   └── Integration/        # Testes com fixtures de banco em SQLite temporário
   ```
2. **In-Memory Fakes:** Repositórios e portas de I/O em testes unitários utilizam fakes simples baseadas em arrays PHP (`private array $items = [];`) sem mocks dinâmicos.
3. **Parse, Don't Validate:** Validação de strings, inteiros e decodificação JSON ocorre na borda (Controllers/Request DTOs). O Core opera com primitivos confiáveis.
4. **Estados com Enums Nativos:**
   ```php
   enum ProcessStatus: string {
       case Pending = 'pending';
       case Active = 'active';
       case Completed = 'completed';
       case Failed = 'failed';
   }
   ```

---

## 5. Padrões de Sistema e Containers OCI
1. **Conformidade XDG:**
   Arquivos de configuração e dados respeitam `$XDG_*` com fallbacks:
   ```php
   $configHome = getenv('XDG_CONFIG_HOME') ?: (getenv('HOME') . '/.config');
   ```
2. **Dockerfile Canônico (Multi-stage com Alpine Non-Root):**
   ```dockerfile
   FROM composer:2 AS vendor
   WORKDIR /app
   COPY composer.json composer.lock ./
   RUN composer install --no-dev --no-interaction --prefer-dist --optimize-autoloader

   FROM php:8.5-cli-alpine
   RUN adduser -D -u 1000 appuser
   WORKDIR /app
   COPY --chown=appuser:appuser . /app
   COPY --chown=appuser:appuser --from=vendor /app/vendor /app/vendor
   USER 1000:1000
   ENTRYPOINT ["php", "/app/bin/console"]
   ```
3. **Streams:** Dados úteis em `STDOUT`, mensagens de log em `STDERR` (`error_log()` ou `fwrite(STDERR, ...)`).


<!-- ===================================================================== -->
<!-- ESPECIFICAÇÃO TÁTICA DA STACK: JAVASCRIPT -->
<!-- ===================================================================== -->

# GOST Language Specification: JavaScript & TypeScript
**Identificador da Stack:** `javascript`  
**Padrão Base:** GOST `1.0.0`

---

## 1. Visão Geral e Filosofia
Esta especificação define os requisitos de engenharia, ferramentas e padrões para desenvolvimento em **JavaScript** e **TypeScript** no ecossistema GOST.

O ecossistema adota **Node.js 24 LTS** (`>= 24.16.0`) como runtime canônico de servidor e build do estado da arte, impondo **ESM nativo obrigatório** (`"type": "module"` no `package.json`), **TypeScript 5.8+** em modo estrito (`"strict": true`) e Web Standards nativos para Cloudflare Workers e navegadores.

---

## 2. Ferramental Mandatório de Testes & Qualidade

| Requisito GOST | Ferramenta Padrão | Comando de Validação no CI |
|---|---|---|
| **Test Runner (E2E / Browser)** | **Playwright** | `npx playwright test` |
| **Test Runner (Unit)** | **Vitest** / **Node Test Runner** | `npx vitest run --coverage` (ou `node --test`) |
| **Cobertura (≥ 90%)** | **v8 / Vitest Coverage** | `npx vitest run --coverage --coverage.thresholds.lines 90` |
| **Testes de Mutação** | **Stryker Mutator** | `npx stryker run` |
| **Linter & Formatação** | **Biome** (Canônico) | `npx biome check .` |
| **Auditoria de Segurança** | **npm/pnpm audit** | `npm audit --audit-level=high` |

---

## 3. Gestão de Dependências (Twelve-Factor)
1. **Lockfile Estrito e Congelado:** O arquivo `package-lock.json` ou `pnpm-lock.yaml` **DEVE** estar commitado na raiz.
2. **Instalação Hermética em CI:**
   ```bash
   npm ci
   # ou
   pnpm install --frozen-lockfile
   ```
3. **Anti-Bloat:** Proibição de bibliotecas de terceiros para operações triviais (ex: `is-even`, `left-pad`). Preferência absoluta por APIs nativas modernas do JavaScript (ES2022+ / Web Standards: `fetch`, `FormData`, `URL`, `crypto.subtle`).

---

## 4. Arquitetura de Domínio & SOLID Pragmático
1. **Estrutura de Pastas Canônica:**
   ```text
   src/
   ├── domain/             # Regras de negócio, contratos de tipos e enums
   ├── application/        # Casos de uso e fluxos
   └── infrastructure/     # Adaptadores de I/O (HTTP clients, DB, fakes in-memory)
   ```
2. **In-Memory Fakes:** Testes unitários substituem I/O real por implementações em memória baseadas em `Map` ou arrays simples, sem frameworks pesados de mocking dinâmico.
3. **Parse, Don't Validate:** Validação de payloads na borda (usando tipos primitivos ou esquemas leves como `zod` na entrada). O Core opera com objetos e primitivos confiáveis.
4. **Estados Finitos:** Modelados com uniões de tipos literais estritos em TypeScript (`type Status = 'pending' | 'active' | 'completed'`) ou objetos imutáveis congelados (`Object.freeze()`) em JS puro.

---

## 5. Padrões de Sistema e Containers OCI
1. **Conformidade XDG (Node.js):**
   ```javascript
   import path from 'node:path';
   import os from 'node:os';

   export function getConfigDir(appName) {
       const base = process.env.XDG_CONFIG_HOME || path.join(os.homedir(), '.config');
       return path.join(base, appName);
   }
   ```
2. **Dockerfile Canônico (Multi-stage + Alpine Non-Root):**
   ```dockerfile
   FROM node:24-alpine AS builder
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci
   COPY . .
   RUN npm run build --if-present

   FROM node:24-alpine
   USER 1000:1000
   WORKDIR /app
   COPY --chown=node:node --from=builder /app ./
   ENTRYPOINT ["node", "dist/index.js"]
   ```
3. **Streams:** `console.log()` estritamente para dados de saída; `console.error()` / `console.warn()` para logs diagnósticos e progresso.
