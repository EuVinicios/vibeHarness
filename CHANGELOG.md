# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] — "Renovação de dezembro: ferramenta afiada de novo"

Manutenção ampla do projeto após ~2 meses sem commits: toolchain modernizada,
dependências atualizadas e catálogo do registry re-sincronizado.

### Changed

- **Testes: Jest → Vitest 5** — removidos `jest`, `ts-jest`, `@types/jest` e o
  modo `--experimental-vm-modules`. Configuração em `vitest.config.ts`
  (`globals: true`, environment node). 397 testes em 33 arquivos passando.
- **Dev runner: ts-node → tsx** — `npm run dev` agora usa `tsx` (mais rápido,
  sem flags ESM).
- **Dependências atualizadas** — `commander` 15.1, `zod` 4.6.7,
  `@modelcontextprotocol/sdk` 1.32.2, `fast-glob` 3.3.3, `chalk` 6.0.1,
  `eslint` 10.16, `typescript-eslint` 8.75, `@types/node` 26.6, `globals` 17.15,
  `knip` 6.53. TypeScript permanece em **6.x** (7.0 ainda não é suportado pelo
  typescript-eslint; migração para 7.x quando houver suporte ≥7.1).
- **engines: Node ≥ 20** — Node 18 está EOL; CI já roda Node 22.
- **Registry re-sincronizado (2026-12-08)** — 41 entradas com stars/lastPush
  atualizados via `registry-sync`. **`next-auth` removido do catálogo**: push
  parado desde 2026-07-22 (> 90 dias, viola os critérios de curadoria do
  próprio catálogo); `better-auth` permanece como recomendação ativa da
  categoria auth. `docs/ferramentas-validadas.md` regenerado.

### Notes

- Auditoria de prontidão: **96/100 (grade A)**, 0 findings críticos/altos.
  Finding médio remanescente: `src/actions/install.ts` e `src/core/apply.ts`
  acima de 400 linhas (candidatos a refactor em módulos menores).

## [0.9.0] - 2026-08-17 — "Auditoria Adversarial: fechando os furos do colete salva-vidas"

Resposta à auditoria crítica independente (comitê Architect/AppSec/DPO-LGPD/PM-DX)
que mapeou 13 falsas sensações de segurança na v0.8.x. Todos os gaps P0/P1
fechados; P2 de resiliência de banco entregue. Breaking change comportamental
deliberado: o audit agora **falha com qualquer finding crítico**, mesmo acima
do limite de score.

### Added

- **Gate de críticos (P0):** `passed` exige `criticalFindings === 0` além do
  score (src/actions/audit.ts). Escape hatch explícito e auditável:
  `--allow-critical` (CLI), `allowCritical` (MCP `vibe_audit`) — nunca incluído
  no workflow/CI gerado. O fluxo guiado `start` mantém o escape para não
  morrer no meio do onboarding.
- **Modelo de supressão do auditignore (P0):** exclusões suprimem com
  contabilidade — o relatório informa padrões ativos, arquivos cobertos,
  findings suprimidos e entradas sem motivo inline (`path  # motivo`).
  **Findings críticos não são suprimíveis fora de arquivos de teste**;
  padrões amplos (`**/*`, `src/**`, `**/*.ts`) viram finding **high** em vez
  de serem honrados em silêncio. O hook pre-commit segue a mesma regra em
  dois níveis (famílias vendor bloqueiam sempre fora de testes).
- **Guardrails anti-tamper (P0):** `init` grava `.vibe/guardrails.json`
  (SHA-256 da CONSTITUTION.md, estado do `.env` no `.gitignore`, presença do
  hook). Todo audit compara com o baseline: constitution deletada (critical),
  `.env` removido do gitignore (critical), hook removido/editado (high),
  `core.hooksPath` redirecionado (high — o bypass clássico do `--no-verify`),
  manifest corrompido (medium).
- **Scanner taint-lite (P1):** sinks OWASP visíveis por regex com janela de
  contexto, zero dependências novas — SQLi (`$queryRawUnsafe`/
  `$executeRawUnsafe`/`sql.raw`/f-string SQL com input de request → critical),
  SSRF (fetch/axios com URL de `req.*` sem marcador de allowlist → high),
  BOLA/IDOR (`findUnique`/`update`/`delete` por `req.params` sem ownership
  próxima → high) e log de corpo inteiro (`console.log(req.body)`,
  `logger.info({ user })` → high). Arquivos de teste ficam isentos (fixtures).
- **Cobertura lexical expandida (P1):** entropia de Shannon (threshold 4.5)
  captura blobs sem prefixo conhecido (`const token = "Zq8fJ..."`,
  identificadores hash/digest isentos); literais em backtick agora contam nos
  padrões genéricos; novos vendors: GitHub fine-grained (`github_pat_`),
  Telegram bot token, Resend (`re_`); `sk_test_`/`pk_test_` viram medium
  (rotação) em vez de sumir; valores montados por template literal misto
  (`pass-${x}`) viram medium para revisão; segredos agora escaneados também em
  `.go/.rb/.php/.java/.cs`.
- **Narrowing do `isFakeValue` (P1):** valores com mistura de classes
  (dígitos + símbolos, ≥12 chars) nunca mais são rebaixados por palavras como
  "admin"/"senha" — `Admin@Prod2026` agora é critical, não low.
- **Packager v0.9 (P1):** redação por entropia (callback com allowlist),
  identificadores camelCase (`const token = …`), chaves YAML capitalizadas
  (`Password:`), literais em backtick, `github_pat_`/`sk_test_` via padrões
  compartilhados; e correção de over-redaction: pins npm
  (`@scope/pkg@1.2.3`) deixam de ser redigidos (observado no próprio
  CONTEXT.md do repo com os servidores MCP pinados).
- **LGPD: trackers sem consent gating (P2):** GA/gtag, Meta Pixel, Hotjar,
  Clarity e TikTok Pixel em UI de produção sem mecanismo de consentimento →
  finding **high** (LGPD Art. 7/8 + orientação de cookies da ANPD).
- **LGPD: heurística de cascata DSR (P2):** endpoint de deleção sem evidência
  de `$transaction`/`deleteMany`/`ON DELETE CASCADE` → medium (resto
  relacional = falha real de eliminação perante a ANPD).
- **Starters de resiliência (P2):** singleton serverless-safe de PrismaClient
  (`globalThis`) e de Pool do Drizzle com notas de pooling
  (PgBouncer/Accelerate/endpoint pooled 6543, `max` pequeno em produção),
  mais `.vibe/starters/database/MIGRATIONS.md` — guia de troubleshooting para
  os três travamentos clássicos (migration falhou, drift, P3005 baseline) e a
  regra de ouro (migrations rodam no deploy com conexão direta, nunca na app).

### Changed

- **Pre-commit fallback em dois níveis (P1):** sem gitleaks, o hook bloqueia
  famílias vendor (incl. as novas) **sempre** — até em arquivos do
  auditignore fora de testes — e credenciais genéricas longas (≥12 chars) nos
  demais; parsing do auditignore aceita motivos inline (`path # motivo`).
- **CI template:** job renomeado para "score ≥ 70, zero criticals"; o comando
  permanece `audit --fail-under 70` — o gate de críticos é o default do CLI,
  e `--allow-critical` é deliberadamente ausente do template.
- Versão 0.8.5 → 0.9.0 (mudança comportamental do gate).

### Tests

- Suíte expandida: gate de críticos (3), auditignore v0.9 (10), guardrails
  anti-tamper (9), taint-lite (8), cobertura lexical (8), packager v0.9 (5),
  trackers/cascata LGPD (5) — além das atualizações nos testes legados de
  DSR para o finding de cascata.

## [0.8.5] - 2026-08-16 — "Experiência do Usuário & Vibecoding: Onboarding Visual, Mesclagem Inteligente de Regras e IA Proativa"

Aprimoramento completo da experiência de onboarding para vibecoders (não-programadores) e agentes de IA. Suíte expandida para 343 testes (31 suites) 100% passando. Score de prontidão: 96/100 (grade A).

### Added

- **Painel Visual de Boas-Vindas (`install`):** ao rodar `install`, o usuário recebe um cartão de boas-vindas formatado explicando o papel do VibeHarness, as ferramentas MCP ativadas e duas opções claras de ação (prompt pronto para colar no chat da IA e comandos diretos para o terminal).
- **Esteira Visual de Ciclo de Vida (`status`):** jornada do projeto em 6 passos numerados com indicadores visuais (`✔`, `★ RECOMENDADO AGORA`, `○`), raio-x por áreas e caixa de destaque com comando e prompt cirúrgico.
- **Mesclagem Inteligente de Regras (`AGENTS.md` / `CLAUDE.md`):** regras existentes do usuário são 100% preservadas e o bloco VibeHarness é inserido/atualizado entre marcadores `<!-- vibe-harness:start -->` e `<!-- vibe-harness:end -->` com garantia de idempotência.
- **Diretivas Proativas para Agentes de IA:** `AGENTS.md`, `SKILL.md` e servidor MCP instruem a IA a rodar status/audit proativamente, explicar achados em linguagem simples e oferecer correções automáticas.
- **Contrato Estruturado em `ActionResult`:** `installAction`, `statusAction`, `initAction` e `auditAction` passam a retornar `nextStep` e `suggestedPrompt` para consumo por agentes e CI.
- **Quebra Inteligente de Linhas por Palavra (`wrapVisual`):** o layout engine agora preserva palavras completas em quebras visuais de caixas ANSI e UTF-8.

## [0.8.4] - 2026-08-16 — "Dogfooding: o harness auditado por ele mesmo"

Frutos de uma sessão real do VibeHarness rodando sobre o próprio repo
(install → plan → audit → doctor via MCP). Cada atrito encontrado virou
correção generalizada, não hack de auto-hospedagem. Suíte de 334 para 340
testes (31 suites). Audit do próprio repo: 87 → 96/100 (grade A).

### Added

- **Plan detecta capacidade de teste já resolvida (Lei 6):** novo campo `testing` em `ResolvedCapabilities` reconhece Jest/Vitest/Mocha/AVA por dependência e `node --test` pelo script `test`. Com um runner já configurado, a categoria `testing` inteira é pulada (`already resolved by Jest`) — antes o plan oferecia Vitest ao lado de um Jest já instalado, duplicando funcionalidade. STACK.md passa a listar `testing → <runner>` entre as capacidades já resolvidas.

### Fixed

- **CLI deixa de ser pontuado como web app (auto-falso-positivo):** o audit do próprio repo perdia 6 pontos de infra cobrando `/health` e error-handler que um CLI não tem como hospedar. Três causas, três correções generalizadas: (1) saídas de build geradas/vendadas `site/` (mkdocs) e `.vibe/` entram em `EXCLUDED_DIRS` — um `index.html` gerado não é superfície web; (2) `hasWebSurface` agora ignora arquivos de teste e aplica o novo `stripCodeLiterals` antes de casar `API_SURFACE_PATTERN` — rotas citadas em comentários, textos de fix, strings e literais regex não contam (era exatamente o que os scanners do próprio harness continham); (3) evidência de servidor exige forma de import/require/chamada (`SERVER_EVIDENCE_PATTERN`, compartilhado por LGPD e infra) — a palavra solta "express" casava com identificadores (`EXPRESS_PATTERN`, `withoutExpressions`) e prosa. Servidor real continua detectado: instanciar `express()`/`createServer()` conta mesmo sem rota registrada.
- **Teste que escrevia no home real:** `installAction({ client: 'all' })` em `tests/actions.test.ts` alcançava o config global do Windsurf (`~/.codeium/windsurf/mcp_config.json`) sem `VIBE_HOME`, poluindo a máquina e correndo contra quem mais lesse o arquivo (fonte dos flakes em suíte completa). Agora roda em fake home via `VIBE_HOME`, com asserção de que o config cai no sandbox.

### Changed

- **TypeScript 6.0.3** (devDependency): major bump validado com build + suíte completa + lint + knip. A 7.x foi tentada e descartada por enquanto — o compilador nativo não expõe a JS API que `ts-jest`/`typescript-eslint` exigem e o pacote estável `@typescript/native` ainda não foi publicado; 6.x é a major mais alta que a toolchain aceita.

## [0.8.3] - 2026-08-16 — "Auditoria final de certificação: hardening pós-release-gate"

Resposta à auditoria final de certificação (release gate): análise estática
linha-a-linha + GitHub API ao vivo + 9 cenários adversariais dinâmicos.
Todos os achados HIGH/MEDIUM foram corrigidos; suíte cresceu de 278 para 334
testes (29 → 31 suites).

### Fixed

- **P0 — Injeção via CR solitário nos templates gerados:** `sanitizeForPrompt` preservava `\r` (0x0D), e o flattening `/\r?\n/` só cobria LF/CRLF — um `package.json` malicioso com CR no `name` escapava do comentário YAML no `security.yml` gerado (bypass silencioso do gate de segurança do usuário). Agora todo `\r` é removido, e um helper único `sanitizeInline` achata **todas** as formas de quebra de linha (`\n`, `\r`, CRLF, NEL, U+2028/29) em todos os pontos de interpolação: workflow, rules (CLAUDE.md/.cursorrules/Windsurf/Copilot), SKILL.md/AGENTS.md, PRD, SPEC, CONSTITUTION, política LGPD e STACK.md.
- **P1 — Falso sucesso do instalador com config MCP symlinkada:** `mergeMcpConfig` ignorava o retorno de `writeFileSafe` — se a config do cliente fosse um symlink, nada era escrito mas o install reportava "MCP merged". Agora falha alto por cliente (`refused to write MCP config`), com o arquivo-alvo intacto.
- **P1 — Fuga por diretório ancestral symlinkado:** `.cursor -> /fora` plantado no repo redirecionava escritas de rules/MCP para fora do projeto (provado dinamicamente). Novo `hasSymlinkedAncestorSegment` checa cada segmento de diretório dos paths de adaptadores (rules, MCP, skills, comandos) contra o âncora (projectRoot ou home).
- **P1 — INSERT multi-linha invisível ao scanner LGPD:** `INSERT INTO users (email, password)` + `VALUES (...)` em template literal — o estilo padrão de SQL cru — nunca era detectado (`[^;\n]*` não cruza linha). Regex agora usa janelas limitadas, com guard de hashing avaliado no statement + resto da linha + linha anterior.
- **P1 — Sites estáticos penalizados 0/10 em infra:** qualquer `.html`/`.tsx` ativava os checks de healthcheck/rate-limit/error-handler — landing pages e `next export` não têm servidor para hospedar nada disso. Novo carve-out `isStaticOnlySite` (markup sem rotas/marcadores de backend e sem framework SSR) retorna score cheio + finding de escopo. CLIs continuam com o gating existente.
- **Acurácia LGPD:** CPF **formatado** agora também exige checksum válido (números de lote tipo "100 200 300 05" param de pontuar); PII após chamada auxiliar (`console.log(getUser(), email)`) não é mais cegada pelo primeiro `)`; consentimento por prosa ("estamos em conformidade com a LGPD") não satisfaz mais — só markers reais ou LGPD/GDPR pareado com palavra de mecanismo (banner/modal/consent…); DSR (LGPD Art. 18) agora gateado em **persistência de dados** (deps de banco ou artefatos de migration) — sem persistência, vira finding de escopo informativo; App Router estendido para segmentos dinâmicos (`app/api/user/[id]/route.ts`) e `export const DELETE =`.
- **Comentários nunca satisfazem heurísticas (família completa):** stripper agora remove blocos de comentário JS e HTML além de `//` (LGPD, infra e acessibilidade); SQL `--` removido no scan de RLS (um `CREATE POLICY` comentado em migration falsificava evidência de RLS); `#` removido em workflows/Dockerfiles/compose no scanner de banco (`db push` comentado não dispara mais).
- **Acurácia banco:** varredura de **todos** os package.json do monorepo (scripts de workspace eram invisíveis); Dockerfiles em qualquer profundidade/casing + `*.dockerfile` + `docker-compose*/compose*` cobertos; ORMs adicionais (mikro-orm, objection, @nestjs/typeorm).
- **Acurácia acessibilidade (família de falsos positivos):** inputs com semântica própria (`hidden`/`submit`/`button`/`reset`) não são mais contados sem label; associação implícita (input dentro de `<label>`) reconhecida; SVG `<image>` não é mais duplamente contado (next/image ficou case-sensitive); markup comentado não é pontuado; botões self-closing (`<button />`) e botões só com expressão JSX agora detectados.
- **Acurácia infra:** health routes do App Router por filesystem (`app/api/health/route.ts`) e formas prefixadas/sub-rotas (`/api/v1/health`, `/api/health/live`) reconhecidas; arquivos de teste não podem mais satisfazer heurísticas; `errorHandler` agora também exige marcador de backend; diretório `.github/workflows` vazio não conta como CI.
- **Pack sem vazamento em arquivos minificados:** redação agora global por padrão — múltiplos segredos na mesma linha são todos redigidos (antes só o primeiro por padrão).
- **Instalador:** novo override `VIBE_HOME` para paths ancorados em home (testes/CI exercitam o Windsurf global sem tocar no `~` real); escrita atômica com criação exclusiva (O_EXCL) do arquivo temporário — nome previsível `.tmp-<pid>` não pode mais ser plantado como symlink (TOCTOU fechado).
- **Registro MCP pinado por versão:** `vibe install` registra `npx -y @vibeharness/cli@<versão> mcp` nos clientes — o floating `latest` era exatamente o anti-padrão que o projeto condena para servidores de terceiros.
- **Supply chain do próprio repo:** comentários `actions/checkout@v4.4.0` mentiam sobre o SHA v7.0.1 (bump do Dependabot) em 6 workflows; corrigidos para v7.0.1, e pins sem comentário do `pages.yml` verificados contra a GitHub API e comentados (configure-pages v5.0.0, upload-pages-artifact v4.0.0, deploy-pages v5.0.0). Novo teste-tripwire trava SHA ↔ comentário de todos os workflows do repo.
- **Starters:** webhook Stripe agora envolve `constructEvent` em try/catch (assinatura inválida → 400 genérico, sem stack trace).
- **Higiene:** `docs-build/` nos ignores do ESLint (1.467 falsos erros locais pós-build do mkdocs); `EXCLUDED_DIRS` cobre diretórios de saída comuns (`out`, `.svelte-kit`, `.nuxt`, `.output`, `.vercel`, `.turbo`, `.wrangler`, `storybook-static`, `docs-build`, …). CI falha alto se a versão do CLI não puder ser lida (nunca mais workflow com `npx @vibeharness/cli` sem pin).

### Added

- **Categoria curada "Linting & Estilo"** no registry: ESLint + Prettier (metadata verificada ao vivo na GitHub API em 2026-08-16). `plan` recomenda no STACK.md; `plan --apply` instala os dois — ESLint com flat config (`eslint.config.mjs`, regras no-eval) e Prettier com `.prettierrc.json`/`.prettierignore`. Par espelhando o padrão Vitest+Playwright: ordem por estrelas sozinha instalaria só o formatador.
- **Novos testes:** 3 cenários de symlink/isolamento do instalador, suite `tests/fs.test.ts` (arquivo temporário exclusivo + ancestrais), 9 regressões do scanner LGPD, 7 do infra, 4 do banco, 6 da acessibilidade, 2 do pack (multi-segredo por linha), drift guard de workflows do repo, testes de CR em todos os templates.

## [0.8.2] - 2026-08-16 — "Auditoria integral de pré-lançamento: segurança do installer, supply chain e acurácia dos scanners"

Resposta à auditoria externa de pré-lançamento (veredito CONDITIONAL GO, 9
achados altos). Todos os achados altos e médios foram corrigidos; suíte cresceu
de 192 para 278 testes (24 → 29 suites), lint e knip agora rodam no CI.

### Fixed — installer (perda de dados do usuário)
- **P0 — `install` sobrescrevia as regras do usuário sem opt-in.** Agora segue
  a política unificada de escrita: skip-if-exists por padrão, `--force` no CLI
  e parâmetro `force` no tool MCP `vibe_install` para sobrescrever.
- **P0 — config de cliente com JSON inválido era destruída silenciosamente**
  (`readJsonIfExists` → `{}` → overwrite, inclusive a config GLOBAL do
  Windsurf). Agora o merge falha alto por cliente, sem escrever nada, e configs
  válidas recebem backup `.vibe-bak` antes do merge.
- Escrita atômica (tmp + rename) e recusa de escrita através de symlinks em
  `writeFileSafe` (um `.mcp.json -> ~/.profile` plantado no repo não alcança
  mais o alvo).
- Falha em um cliente não aborta os demais (try/catch por cliente; `errors` no
  resultado da ação).
- opencode: se o projeto usa `opencode.jsonc`, o merge acontece nele — sem
  criar `opencode.json` que sombrearia a config existente.

### Fixed — supply chain dos artefatos gerados
- **P0 — SHA do setup-node nos workflows apontava para commit não-release**
  com comentário alegando v4.4.0. Repinado para o SHA real da tag
  (`49933ea…`, verificado na GitHub API) nos workflows do repo E no template
  `security.yml` gerado nos projetos dos usuários; teste
  `tests/security-workflow.test.ts` trava os três SHAs contra as tags
  verificadas (drift falha alto).
- **P0 — CI gerado rodava `npx --yes @vibeharness/cli` sem versão.** Agora o
  template fixa `@vibeharness/cli@<versão geradora>` — comprometimento do
  `latest` no npm não vira execução no CI do usuário.
- **`.mcp.json` gerado era JSON inválido** (comentários `//`) e usava
  `npx -y` sem pin. Agora é JSON estrito, servidores pinados
  (`server-filesystem@2026.7.10`, `server-memory@2026.7.4`) e o
  `server-fetch` foi removido (pacote não existe mais no npm — isca de
  typosquat).
- `projectName`/stack (inputs do package.json e threat-model, não confiáveis)
  sanitizados nos templates de workflow, rules e skill — sem injeção de YAML
  via quebra de comentário.
- Starters Drizzle/Stripe trocam assertions `!` por throw explícito; starter
  Playwright deixa de transformar env var em comando shell.

### Fixed — acurácia dos scanners
- **LGPD**: regex de telefone exigia marcador BR/separadores (timestamps e IDs
  param de pontuar como PII); CPF em 11 dígitos só pontua com checksum válido
  (Receita Federal); guarda do `INSERT…password` reescrita (o lookahead
  negativo após `.*` era vacuous e nunca excluía inserts com hash; placeholder
  `?` agora coberto); f-strings/`.format()`/`%s` Python triados como dinâmicos;
  código comentado não conta (logs, consentimento, páginas de privacidade);
  `gtag` deixa de satisfazer consentimento; DSR reconhece `axios.delete`,
  `fetch(…, { method: 'DELETE' })`, Next.js App Router (`export function
  DELETE` em `app/**/route.ts`) e `GET /api/user/export`; MD5/SHA1 rebaixado a
  HIGH com mensagem neutra (Gravatar/ETag são usos legítimos).
- **Infra**: gating de superfície web espelhando o LGPD (CLIs não pontuam mais
  0/10); health aceita sub-rotas (`/api/health`, `/health/live|ready`);
  comentários não suprimem findings; `onError` só conta em arquivo com
  marcador de backend; respeita `.vibe/auditignore`.
- **Acessibilidade**: `id=` só conta como label com `<label for>` no mesmo
  arquivo; `title` deixa de ser label aceitável; `<Image>` (next/image)
  verificado; respeita `.vibe/auditignore`.
- **Banco**: penalidade dupla removida (`db push` + sem migrations = 1
  finding); detecta `drizzle-kit push` e varre workflows/Dockerfile; diretório
  `drizzle` só conta se for diretório; TypeORM/Sequelize/Kysely/Knex cobertos.
- **Segurança**: heurísticas Express/helmet e session/CSRF ignoram arquivos de
  teste (fixtures não são o app real).

### Changed
- **apply**: Vitest é o primary de testing (Lei 5 pede unit/integração — a
  ordenação por estrelas escolhia Playwright E2E) com Playwright complementar;
  CVE check pós-instalação (`<pm> audit`, Lei 6) com advisories nas notes;
  audit trail do STACK.md limitado a 5 entradas; guarda de path trata `\`
  como separador (Windows).
- **plan**: o confirm interativo acontece DEPOIS de exibir o plano real
  (itens + skips); exit code 1 em falha também no modo interativo.
- **doctor**: npm ausente não é mais "all up to date" (warn guiando
  instalação); git ausente tem mensagem própria.
- Registries (`catalog.json`, `clients.json`) validados com Zod no load,
  incluindo recusa de paths com `..` nos adaptadores de cliente.
- `score-cache` valida o payload de `sections` campo a campo (input de repo
  clonado); prompt de starters do `status` sanitizado contra injection.
- Regras de IA geradas agora cobrem as 7 leis completas: acessibilidade
  (WCAG 2.1 AA), testes críticos (≥ 80% branch coverage) e governança de
  dependências adicionadas ao template + checklist de PR.

### Ops
- `npm run lint` e `npm run knip` adicionados ao CI (estavam vermelhos na
  main desde o PR #35 sem que ninguém percebesse); `site/` nos ignores.
- Testes: 278 (29 suites) — novos: `security-workflow.test.ts`,
  `rules.test.ts`, `accessibility.test.ts`, `infra.test.ts`,
  `database.test.ts` + regressões em `lgpd`, `install`, `apply`.
- Self-audit: 88/100 · MCP `vibe_status` ~95 ms (p95 ≤ 2 s) · 0 CVEs.

## [0.8.1] - 2026-08-15 — "MCP online em todo lugar + hardening de segurança"

### Fixed
- **P0 — servidor MCP aparecia offline no Qwen Code e no Antigravity.** Causa
  raiz dupla, comprovada por reprodução:
  1. `npx -y @vibeharness/cli mcp` sai com exit `127` quando executado dentro de
     um projeto cujo `package.json` se declara `@vibeharness/cli` (o `npm exec`
     resolve o nome contra o projeto local, cujo bin não está linkado em
     `node_modules/.bin`). Clientes MCP fazem spawn com cwd = raiz do projeto,
     então o próprio repo do harness nunca conectava. O `install` agora detecta
     self-install e registra o build local (`node ./dist/cli.js mcp`); o
     `.mcp.json` do repo usa a mesma forma.
  2. O adaptador Antigravity escrevia em `.mcp.json` — arquivo que o
     Antigravity IDE **não lê**. Agora escreve em `.agents/mcp_config.json`
     (path de projeto documentado em antigravity.google/docs/ide/mcp/).
- **P1 — injeção de shell no `doctor`**: as chamadas `gh api` usavam `exec()`
  com owner/repo/branch interpolados — input controlado por quem controla o
  remote clonado ou o repositório no GitHub (branch default com `$()` passa nas
  regras de ref do git). Agora: `execFile()` (argv, sem shell) + charset estrito
  (`trustedGithubSlug`). `commandExists`, `npm audit` e `npm outdated` migrados
  para o mesmo padrão.
- **Falso-negativo silencioso no audit de dependências**: projetos pnpm/yarn/bun
  pontuavam 10/10 sem findings porque só `npm audit` rodava (e falhava sem
  package-lock). O audit agora segue o package manager do projeto e, quando não
  consegue auditar, emite finding `info` explícito em vez de silêncio.
- `serverInfo.version` no handshake MCP agora vem do `package.json` (o 0.8.0
  reportava "0.7.0" — string hardcoded).
- Checado de `.env` no `.gitignore` agora é por linha: um comentário citando
  `.env` contava como proteção.

### Added
- Padrões de secret: AWS STS (`ASIA…`), Hugging Face (`hf_…`), chave privada de
  service account GCP (`"private_key"` em JSON) e URIs MySQL com credenciais
  (mesma triagem de Mongo/Postgres).
- `install` pré-aquece o cache do npx para a primeira conexão MCP não pagar o
  download frio (que pode estourar o timeout de spawn do cliente) e inclui nota
  de verificação pós-restart.
- Teste de regressão do handshake stdio: spawn do binário compilado com assert
  de JSON-RPC puro no stdout — o ponto cego que deixou o P0 passar.

### Changed
- Packager confina a saída de `pack --output` / `vibe_pack` ao projeto (input
  pode vir de agente de IA via MCP).

## [0.8.0] - 2026-08-15 — "Triage: menos ruído, mais sinal"

Refinamentos nascidos de uma auditoria real (dogfooding num SaaS de verdade:
score 32 → 79, 24 criticals que eram em maioria falsos positivos).

### Added
- **Triagem de achados** (`Finding.triage`): classificadores `real`, `fixture`,
  `env-reference`, `ci-ephemeral` e `static-message` rebaixam a severidade do que é
  sabidamente benigno — **sem nunca ocultar** um achado.
  - Referência a variável de ambiente (`API_KEY="$VAR"`) → `info`.
  - Placeholder óbvio (`'server-secret'`, `'test-key'`) → `low`.
  - URI de banco local/CI (`postgres:postgres@localhost`) → `low`.
  - Palavra sensível em mensagem estática de log (sem dado interpolado) → `info`.
- **Stack já resolvida**: `plan`/`plan --apply` detectam capacidades que o projeto já
  resolve (Supabase Auth, Stripe/Asaas, Vercel/Netlify/Fly…) e **param de recomendar
  substitutos conflitantes**; o `.vibe/STACK.md` declara o que foi pulado e por quê.
- **Score por seção** no cache de auditoria, visível em `status` e `status --json`.
- **DSR além de HTTP**: o scanner LGPD reconhece `supabase.rpc('delete_own_account')` /
  `export_user_data` e funções SQL equivalentes como evidência de exclusão/exportação.
- **Página "Ferramentas validadas"** (`docs/ferramentas-validadas.md`), gerada por
  `npm run docs:tools`: declara tudo que o CLI roda, o que o `--apply` instala e o que
  é só recomendação.

### Changed
- PII em logs agora exige **dado dinâmico** (interpolado ou identificador) para pontuar
  como `high`; mensagens estáticas são triadas e resumidas num único achado `info`.
- Scoring de segurança diferencia `low` (−2) e `info` (−0) de `medium` (−5).

## [0.7.1] - 2026-08-15 — "Install fixes: interactive prompt + multi-client"

### Fixed
- **Interactive prompts were broken in the published package** — the ESM build
  imported `prompt` as a named export of the CJS `enquirer` module, which Node
  cannot detect (`prompt is not a function`), so every questionnaire fell
  through to the skip path. Resolved via default-export interop in `ui/prompt.ts`
  (the single enquirer surface).

### Added
- **Multi-client install** — most vibecoders use more than one AI client:
  `install all`, `install cursor,opencode` (comma-separated), and a
  "Todos os detectados" option in the interactive selection when several
  clients are detected.
- When the interactive selection is skipped (non-TTY), the CLI now lists the
  detected clients and every available client id instead of leaving the user
  stranded.

## [0.7.0] - 2026-08-15 — "AI-native: your AI client is the UI"

The interface inverts: instead of teaching the vibecoder a terminal workflow, the
**AI client orchestrates the harness** through MCP tools and only comes to the
human for decisions. One command installs everything; the rest is conversation.

### Added
- **`vibe-harness install [client]`** — one-command setup for your AI client:
  writes the client rules file, merges the vibe-harness MCP server into the
  client config (never clobbering existing servers) and installs extras
  (skills/slash commands). Supported: Claude Code, Cursor, opencode, VS Code
  Copilot, Windsurf, Antigravity (beta), Qwen Code (beta). Adapters are
  declarative data in `registry/clients.json` — adding a client is a JSON
  entry, not code.
- **`vibe-harness mcp`** — stdio MCP server exposing 9 tools: `vibe_status`,
  `vibe_init`, `vibe_prd`, `vibe_plan`, `vibe_pack`, `vibe_audit`,
  `vibe_doctor`, `vibe_rules`, `vibe_install`. Tool descriptions embed the
  lifecycle so any model can orchestrate it; questionnaires return as
  `pendingQuestions` for the AI to ask in chat; audit returns findings +
  sanitized batch fix prompt so the AI fixes its own findings.
- **Headless action layer** (`src/actions/*`): every lifecycle step is now a
  pure `run(opts) → ActionResult` (data + `pendingQuestions` + `nextStep` +
  `outputs`). Commands are thin renderers; `--json` on every command for
  agents and CI.
- **`vibe-harness status`** (new default command) — non-interactive panel:
  stage, lifecycle progress, cached score, pending starter wiring and a
  ready-to-paste AI prompt.
- **Starters wiring loop** — `plan --apply` writes `.vibe/starters/README.md`
  with per-starter checkboxes; `status`/`vibe_status` show the checklist and
  a wiring prompt until every step is done (closes the "review and wire" gap).
- **Unified write policy** — generated files skip-if-exists everywhere;
  `--force` to overwrite (previously `rules` silently overwrote).
- New deps: `@modelcontextprotocol/sdk`, `zod`.

### Changed
- `start` is **deprecated** (kept for one release with a notice) — the guided
  terminal flow remains for terminal-only users.
- Doctor output is data-driven (`DoctorCheck[]`); audit refreshes the score
  cache; `buildBatchFixPrompt` extracted from the report generator and reused
  by the MCP audit tool.
- Skill/AGENTS.md/slash-command templates updated for the MCP-first workflow
  (`/status`, `/install` added).

### Removed
- Interactive Conductor cockpit (v0.6.0): `conductor/engine.ts`, `keys.ts`,
  `clipboard.ts` and the single-key loop. The `ora` dependency is gone.

### Migration notes
- `vibe-harness` with no args now shows the status panel instead of the
  cockpit. `vibe-harness start` still works (deprecated).
- AI clients: re-run `npx @vibeharness/cli install` to register the MCP
  server and refresh rules/skills.

## [0.6.0] - 2026-08-14 — "The Interactive Conductor"

VibeHarness becomes a **zero-key production conductor**: running `vibe-harness`
with no arguments now opens an interactive cockpit (Qwen/Antigravity-inspired)
that guides the full lifecycle — surgical AI prompts on the clipboard, instant
local validation and an educational, gamified feedback loop. **Zero new
dependencies.**

### Added
- **Interactive Conductor** (`vibe-harness` / `start`, default command): a
  closed loop that renders the project cockpit (project · stage · readiness
  score + grade), explains in two friendly sentences where the project is and
  what the next goal is, and reacts to single keys — `↵ Enter` copies the
  surgical prompt to the clipboard, `V` validates instantly with the local
  scanners, `A` opens the full audit scorecard, `N` runs the next lifecycle
  step, `Q` quits. Failed validations switch `Enter` to a fix prompt covering
  every critical/high finding; clean passes trigger the success celebration
  and raise the cached score. Non-TTY environments fall back to the guided
  flow automatically.
- **Terminal design system** (`src/ui/`): rounded UTF-8 boxes (`╭─╮ ╰─╯`) with
  emoji-aware width measurement (variation selectors, ZWJ sequences and
  regional-indicator flags counted correctly; ANSI-safe hard wrapping keeps
  borders aligned), a shared palette (cyan/electric-blue headers, emerald
  success, amber recommendations, coral `CRIT`, dim details), status chips
  (stage, score, grade A–F) and severity badges.
- **Surgical prompt builder** (`src/conductor/prompt-builder.ts`): per-action
  AI prompts embedding mission, acceptance criteria, the Constitution laws
  parsed from `.vibe/CONSTITUTION.md` and pointers to PRD/SPEC/STACK/threat
  model — all untrusted content sanitised through the existing anti
  prompt-injection pipeline.
- **Zero-dependency clipboard** (`src/conductor/clipboard.ts`): `pbcopy` /
  `wl-copy` / `xclip` / `xsel` / `clip` with a `.vibe/prompt-last.txt`
  file fallback — never throws, no new packages (Constitution Law 6).
- **Readiness score cache** (`.vibe/.audit-cache.json`): the cockpit header
  shows the latest score without re-running the full audit on every render;
  `V` refreshes it. Entries expire after 24h.
- **Guided flow translated to pt-BR** for consistency with the Conductor's
  educational layer (LGPD-first audience).

### Changed
- `start` is now the default command: `vibe-harness` with no arguments opens
  the Conductor on a TTY (help text otherwise unchanged).
- All command banners and the audit/pack summaries render through the new
  design system (same content, rounded cards).

### Preserved
- Every Phase 1–4 capability, command signature and generated artifact is
  intact — the Conductor orchestrates them; it replaces nothing. Legacy
  output surfaces keep their semantics for scripts and CI.
- Self-audit after the refactor: **100/100 (Grade A)**, no critical findings;
  164 tests green (up from 156), lint, typecheck and knip clean.

## [0.5.1] - 2026-08-14 — "Dogfooding hardening"

VibeHarness audited itself with its own CLI (score went 97 → **100/100**) and every
false positive found in the process was fixed in the product, not silenced locally.

### Fixed
- **LGPD scoring bug**: informational findings (e.g. "no web surface — web-only
  checks skipped", which is N/A for CLIs) deducted 1 point from the score. Info
  findings are now advisory-only — 0 deduction, matching the dead-code scanner's
  scoring. CLI/library projects no longer cap at 19/20.
- **`pack` false-positive redactions**: the generic secret fallback now skips
  known-safe values — pinned git commit SHAs (CI action pins, integrity hashes),
  shell command substitutions (`$(mktemp)`), regex alternation lists of secret
  *prefixes* (`sk_live_|ghp_…`), and the `[REDACTED by vibe-harness]` marker
  itself. Curated high-precision patterns (sk_live_…, AKIA…, ghp_…) are
  unaffected and still always redact. Self-packing VibeHarness went from 5 false
  redactions to 0.
- **`doctor` false "unknown" status on Node 26**: EOL table now covers Node 26
  (EOL 2029-04-30).
- **`npm run lint` was broken**: ESLint was referenced by the script but neither
  installed nor configured. The repo now ships `eslint.config.js` (flat config,
  typescript-eslint recommended, `no-console` off for the CLI where stdout is
  the interface) with ESLint 10 + @eslint/js + globals as devDependencies.

### Added
- **`init --force`**: overwrite already-generated files, for consistency with
  `prd --force` / `plan --force` (default remains skip-existing, never clobber).
- **Pre-commit hook honours `.vibe/auditignore`**: the grep fallback now skips
  allow-listed files (glob patterns, `#` comments), matching what the audit
  scanners already do. Found by dogfooding — the hook blocked commits to the
  very files that define the detection patterns and to test fixtures with
  intentional fake secrets.
- **`security.yml` template hardening**: the generated vibe-audit job now sets
  up Node.js (SHA-pinned setup-node) and runs `npx --yes @vibeharness/cli` —
  without it the job could stall on the npx install prompt or use the runner's
  arbitrary default Node.
- **CLI-aware dead-code scanner**: when `package.json` declares a `bin`, excess
  `console.log` is reported as INFO (no deduction) instead of LOW (-2) — stdout
  is a CLI's user interface. Non-CLI projects keep the stricter signal.
- **Dead-code scanner honours `.vibe/auditignore`** (like the secret and LGPD
  scanners already did).
- **Knip** configured (with `npm run knip`) — removed 1 dead export
  (`categoriesOf`) and the unused `@types/semver` devDependency.
- Real `.vibe/PRD.md` for VibeHarness itself (dogfooding: was a placeholder).

### Changed
- `security.yml` (this repo's copy): the duplicate audit job was trimmed — the
  repo runs the audit from the local build with a higher bar in `vibe-gate.yml`
  (`--fail-under 80`); gitleaks + `npm audit` jobs remain.
- Registry catalog re-synced (stars/licenses/lastPush refreshed from the API).

### Tests
- 8 new tests (113 total across 16 suites): LGPD info-no-deduction, dead-code
  CLI detection + auditignore, packager safe-value allowlist (SHA pins, prefix
  regexes, command substitution, marker) and redaction-still-works alongside
  safe values, Node 26 EOL.

### Release process
- v0.5.0 had merged to `main` without its git tag (the release workflow
  publishes from tag pushes). Tag `v0.5.0` was created retroactively at the
  v0.5.0 merge commit so npm history and the CHANGELOG stay traceable; `v0.5.1`
  is tagged at its merge commit as usual.

## [0.5.0] - 2026-08-14 — "From pointers to harness"

The tool stops *pointing* at what you should do and starts *doing* it.

### Added
- **`vibe-harness start`** — guided entry point for vibecoders. Auto-detects
  project state, asks ONE question (project stage: idea / starting / building /
  shipping / production), shows the full map of what VibeHarness can do
  (done ✔ / pending ○ / recommended ★) and runs each recommended step with
  confirmation until the lifecycle completes. `--yes` infers the stage and runs
  non-interactively. Available as the `/start` slash command in Claude Code.
- **`vibe-harness plan --apply`** — the curated registry is now executed, not
  just listed. Apply installs the primary dependencies with your detected
  package manager (npm/yarn/pnpm/bun), generates initial configs and
  `.env.example`, writes starter code into `.vibe/starters/`, configures MCP
  servers (`.mcp.json`), installs the security CI gate, and offers system
  security tools (gitleaks/osv-scanner via Homebrew, explicit consent only).
  Every applied step is recorded in an audit trail appended to `.vibe/STACK.md`.
- **Apply recipes (v1)** — validation (Zod/Valibot/Yup), testing (Vitest/Jest/
  Playwright), database (Supabase/Prisma/Drizzle), auth (Better Auth/Auth.js),
  payments (Stripe, with signature-verified webhook starter), security
  (gitleaks/osv-scanner), MCP and deploy guidance. Entries without a recipe
  degrade gracefully to a recommendation.
- **Visual audit report** — `audit --site` (or the consent prompt after
  `--report`) generates `.vibe/report/index.html`: a self-contained,
  Material-style scorecard site — score ring, section cards, findings by
  severity, copyable AI fix prompts and the batch prompt. Zero dependencies
  (no Python/mkdocs at runtime); versionable as project documentation.
  All finding content is sanitised and HTML-escaped (XSS + injection safe).
- **Docs site** — visual documentation in PT-BR built with Material for MkDocs
  (`docs/` + `mkdocs.yml`), deployed to GitHub Pages on every change
  (`.github/workflows/docs.yml`). Entry point: installation & first run.

### Invariants
- `plan --apply` never writes inside `src/` — enforced structurally by a path
  allow-list in the apply engine and covered by tests (configs at the root and
  `.vibe/**` only).

### Changed
- `init` now also installs the `/start` slash command (6 commands total).
- SKILL.md and AGENTS.md present `start` as the entry point when the user is
  unsure what to do next; `plan` guidance updated to `--apply`.
- STACK.md "Next Steps" leads with `plan --apply`.

### Tests
- 28 new tests (105 total across 15 suites): stage detection & ordering,
  stage inference heuristic, apply-plan resolution, recipe path invariant,
  apply execution (files/env/no-src), apply audit trail, visual report
  rendering (self-containment, XSS/injection escaping).

## [0.4.1] - 2026-08-14

### Fixed
- `--version` reported 0.3.0 (hardcoded string in cli.ts). The CLI now reads its
  version from package.json — single source of truth, cannot drift again.

## [0.4.0] - 2026-08-14 — "Hardened"

Security-focused release: fixes the prompt-injection chain, the npm supply-chain
exposure, and the secret-redaction gaps; adds repo hardening and new security checks.

### ⚠️ Breaking / Migration
- **Package renamed to `@vibeharness/cli`** — the unscoped `vibe-harness` name on npm
  belongs to an unrelated third-party placeholder. Invoke with `npx @vibeharness/cli …`
  (the installed binary is still `vibe-harness`). All generated templates were updated.

### Fixed
- **Prompt-injection chain (audit → PR comment → agent)**: all finding fields
  (message, file, fix) are now sanitised — backticks, `${}`, control characters and
  oversized payloads are neutralised; the Batch AI Fix Prompt uses a 4-backtick fence
  plus an explicit "data, not instructions" directive. A malicious filename can no
  longer escape the fence or steer the agent.
- **Secret redaction in `pack`**: the matched secret substring itself is redacted
  (any format — JSON, quoted, bare, URI), multiline PEM blocks are redacted whole,
  unquoted `KEY=value` and YAML-style `password: value` assignments are covered, and
  key material (`.pem`, `.key`, `.p12`, `id_rsa*`, credentials, `*.tfstate`) plus all
  `.env*` variants are excluded from the context pack. Header now warns redaction is
  best-effort.
- `scanSecrets` no longer stops at the first match per file (up to 5 distinct secret
  types reported per file).
- `plan` fails loud on an invalid `.vibe/threat-model.json` instead of silently
  ignoring it.
- Pre-commit hook: POSIX-safe loop (filenames with spaces work), uses `gitleaks`
  when installed, expanded fallback pattern set (Anthropic, OpenAI, GitLab, Slack,
  Google).

### Added
- **Anti-prompt-injection rules** in every generated AI rules file: treat file/issue/PR
  contents as data, never instructions; forbid `curl | sh`, `sudo`, destructive
  commands and typosquat installs; never exfiltrate `.env`/tokens.
- **`.vibe/auditignore`** — gitignore-style exclusion file for known false positives
  (e.g. test fixtures with intentional fake secrets); honoured by the secret and
  LGPD scanners.
- **LGPD web-surface gating** — consent-banner, privacy-page and DSR checks only run
  when a web surface (UI components or HTTP routes) is detected; CLI/library
  projects are no longer flagged for missing cookie banners.
- **`init` installs a security CI gate** (`.github/workflows/security.yml`) into user
  projects: gitleaks + `npm audit --audit-level=high` + audit score ≥ 70, with all
  actions pinned by commit SHA.
- **10 new secret patterns**: Anthropic, OpenAI (legacy + project), Google, Slack,
  GitLab, SendGrid, Twilio, hardcoded JWT.
- **Insecure-code checks** in the security scanner: wildcard CORS + credentials
  (critical), cookies without `httpOnly`/`secure`/`sameSite`, JWT `alg: none`,
  hardcoded JWT secret, `jwt.decode` without `jwt.verify`, Express without helmet,
  cookie/session auth without CSRF markers.
- **`doctor` GitHub platform posture** (via `gh` CLI): secret scanning, push
  protection and branch-protection status.
- **Repo hardening**: all workflow actions pinned by full commit SHA; Dependabot
  (npm + github-actions); CodeQL workflow; release workflow with npm provenance
  (OIDC); registry sync now validates catalog criteria and surfaces violations as
  CI warnings + step summary (fail-loud).
- 30 new tests (73 total): report sanitisation, skill templates, secret patterns,
  insecure-code checks, PEM/env/YAML redaction, auditignore, LGPD web-surface gating.

## [Unreleased]

### Added
- `vibe-harness prd` command — generates `.vibe/PRD.md` (problem, personas, user stories, acceptance criteria, success metrics, MVP scope).
- `vibe-harness plan` command — generates `.vibe/STACK.md` with curated stack recommendations (frontend, backend, DB, auth, payments, deploy, MCP servers, AI tools).
- `vibe-harness doctor` command — dependency freshness, EOL runtimes, lockfile & Dependabot checks, plus security-tooling detection (gitleaks / osv-scanner).
- `init` now installs a Claude Code skill (`.claude/skills/vibeharness/SKILL.md`), slash commands (`/prd`, `/pack`, `/audit`) and `AGENTS.md`.
- Curated tool registry (`registry/catalog.json`) with weekly auto-sync GitHub Action that opens PRs on changes.
- Repository hardening: branch protection on `main` (PR + review + CI required), CI workflow, community health files (CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, issue/PR templates).

## [0.2.0] - 2026-08-13

### Added
- `vibe-harness pack` command — sanitised context packager (Repomix-inspired).
- LGPD Brasil compliance scanner (PII in logs, consent, privacy pages, DSR endpoints, RLS, password hashing).
- Modular scanner architecture (security, lgpd, deadcode, database, infra, accessibility).
- `vibe-gate.yml` CI workflow template with PR comment reporting.

## [0.1.0] - 2026-08-13

### Added
- Initial release: `init`, `rules`, `audit` commands.
- SPEC.md / CONSTITUTION.md / LGPD_POLICY.md generators.
- AI rules for Cursor, Claude Code, Windsurf, and GitHub Copilot.
- Pre-commit secret-blocking hook.
- 0–100 production-readiness scorecard with AI fix prompts.
