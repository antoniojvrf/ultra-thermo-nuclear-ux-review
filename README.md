# ultra-thermo-nuclear-ux-review

Skill do Claude Code para **auditoria de usabilidade orientada a princípios** — não a gosto.

Avalia uma interface visual (site, app, dashboard, overlay) na pele de um **usuário de primeira vez**, usando métodos consagrados de inspeção de usabilidade. Quando a interface já tem um sistema visual, ela **detecta e preserva** fontes, cores, pesos e espaçamentos — recomendando *uniformizar e estruturar* em vez de *repaginar*.

## Filosofia

- **O motor é princípio, não gosto.** Todo achado cita um princípio estabelecido + a falha de usuário que ele prevê. Sem os dois, é palpite estético e é cortado.
- **A restrição é preservar o gosto do autor.** O sistema visual existente é tratado como restrição fixa a conservar. *O gosto é entrada; o princípio é o motor.*

## O que ela faz

Processo em 6 fases:

1. **Contexto + troca de pele** — público, situação de uso, dispositivo e a dor (job-to-be-done).
2. **Detectar o sistema visual + travar a postura** — extrai os tokens de fato e propõe "conservar & uniformizar" (default) vs. "repaginar" (opt-in).
3. **Enumerar estados** — vazio, carregando, erro, zero resultados… (não só o happy path).
4. **Cognitive walkthrough** — as 4 perguntas clássicas, passo a passo.
5. **Auditar pelas 5 lentes** — legibilidade · acessibilidade · descobribilidade · efetividade · convenção.
6. **Calibrar + relatório** — confiança por achado, freio anti-falso-positivo, teto de ~7 achados acionáveis.

Bases: cognitive walkthrough, 10 heurísticas de Nielsen, Leis de UX (Jakob, Fitts, Hick, Miller, Tesler, Doherty, Gestalt), princípios de Don Norman e WCAG 2.2 / POUR.

## Estrutura

```
ultra-thermo-nuclear-ux-review/
├── SKILL.md                       # processo, 5 lentes, template e taxonomias
└── references/
    ├── nielsen-heuristics.md      # 10 heurísticas + escala de severidade
    ├── laws-of-ux.md              # leis de UX + princípios de Gestalt
    └── wcag-checklist.md          # checks POUR/AA acionáveis
```

## Instalação

Copie a pasta para o diretório de skills do Claude Code:

```bash
git clone https://github.com/antoniojvrf/ultra-thermo-nuclear-ux-review.git \
  ~/.claude/skills/ultra-thermo-nuclear-ux-review
```

A skill dispara **explicitamente** — peça "avalie a UX desta tela", "auditar a usabilidade", "isso está legível/acessível/intuitivo?" etc.
