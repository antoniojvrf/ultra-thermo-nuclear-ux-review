---
name: ultra-thermo-nuclear-ux-review
description: >-
  Auditoria de usabilidade orientada a PRINCÍPIOS (não a gosto) de uma interface
  visual — site, app, dashboard ou overlay. Avalia uma tela/fluxo na pele de um
  usuário de primeira vez usando métodos consagrados de inspeção (cognitive
  walkthrough, 10 heurísticas de Nielsen, Leis de UX, princípios de Don Norman,
  WCAG/POUR) e, quando existe um sistema visual/design system, DETECTA e PRESERVA
  fontes, cores, pesos e espaçamentos, recomendando uniformizar e estruturar em
  vez de repaginar. Use SEMPRE que o usuário pedir para "avaliar a UX", "revisar a
  usabilidade/interface", "isso está legível/acessível/intuitivo?", "auditar a
  tela", "critique a UX", "a interface resolve a dor do usuário?", "essa tela faz
  sentido pra quem usa pela primeira vez?", "review my UI/UX", "usability review",
  ou ao pedir uma análise crítica de uma interface JÁ EXISTENTE. NÃO use para gerar
  UI nova do zero, escolher estilos/paletas, ou escrever front-end — esta skill
  INTERROGA e AVALIA, não constrói.
---

# Princípios de UI/UX — auditoria orientada a princípios

## O que esta skill é (e o que NÃO é)

Esta skill audita a **usabilidade de uma interface visual** na pele de um **usuário de primeira vez**, usando métodos de inspeção estabelecidos — não opinião estética. Duas ideias sustentam tudo:

- **O motor é princípio, não gosto.** Todo achado precisa citar **(a)** um princípio estabelecido e **(b)** a falha de usuário que ele prevê. "Eu acharia melhor azul" é proibido. "Esse cinza reprova contraste AA, então quem lê de relance no sol não enxerga" é válido.
- **A restrição é preservar o gosto do autor.** Quando a interface já tem um sistema visual (fontes, cores, pesos, espaçamentos), ele é uma **restrição fixa a conservar**. A skill organiza e uniformiza esse sistema — não o substitui. *O gosto é entrada; o princípio é o motor.*

Você **interroga e avalia**. Você **não** constrói telas novas, não escolhe paletas, não escreve front-end.

## A regra de ouro

> **Nenhum achado sem princípio citado + falha prevista + confiança.** Se você não consegue nomear o usuário que falharia e por quê, está dando palpite estético — e isso destrói a credibilidade da auditoria. Na dúvida, corte o achado.

## O processo (não pule etapas)

A força da skill é o *processo forçado*, que derruba a **maldição do conhecimento**: quem construiu a tela já sabe onde tudo está e por isso não enxerga o que confunde.

### Fase 0 — Contexto + troca de pele

Antes de olhar a tela:

1. **Briefing de contexto** (pergunte se não souber — isso muda *quais princípios dominam*):
   - **Público real**: quem usa? (ex.: jogadores de RPG, mestres, streamers, contadores)
   - **Situação de uso**: foco total ou relance? sob pressão de tempo? Um overlay olhado de canto de olho durante uma partida tem requisitos de legibilidade muito diferentes de um dashboard de trabalho focado.
   - **Dispositivo/viewport**: desktop, mobile, TV, overlay sobre vídeo?
2. **Troca de pele**: declare *explicitamente* quem é o usuário de primeira vez e **qual a dor** (job-to-be-done) que o trouxe à tela. A tela existe para resolver essa dor — não para exibir features.

### Fase 0.5 — Detectar o sistema visual + travar a postura

Procure um sistema visual, **explícito ou implícito**:
- **Explícito**: `tailwind.config`, CSS variables/tokens, arquivo de design system, tema.
- **Implícito**: padrão recorrente forte — mesma família de fontes, paleta apertada, escala consistente de pesos/tamanhos/espaçamento (px), raio de borda.

Extraia os **tokens de fato** (fontes · paleta · pesos · escala de tamanho · ritmo de espaçamento · raio/sombra) e marque a **confiança** (alta/média/baixa).

Então **pause e proponha a postura ao usuário** — este é o ponto de *tato*: pensar **junto**, não decidir sozinho.

> "Detectei um sistema visual de fato: [tokens]. Postura padrão: **conservar e uniformizar** — vou apontar desvios do seu próprio sistema e movimentos estruturais de baixo risco, não uma repaginação. Quer assim, ou está aberto a repensar o UX?"

O **default é conservar**. Repaginação só entra se o usuário optar, e sempre rotulada como alto risco/opcional. Uma escolha de gosto (uma cor, uma fonte) só é tocada quando **fere um princípio duro** (ex.: contraste, alvo de toque) — e aí a correção é a **mínima** que preserva a intenção (ex.: ajustar a luminância mantendo o tom).

### Fase 1 — Enumerar estados e obter os renders

Um screenshot mostra **um** estado — quase sempre o feliz. O usuário de primeira vez bate primeiro nos outros. Liste os estados relevantes e **obtenha o render de cada um** (ou marque que não avaliou):

- **Vazio** (lista vazia, primeiro acesso) — é onde "saber o que fazer sem explicação" mais falha; tela vazia sem orientação é um beco.
- **Carregando** (há feedback? cruza com o Doherty Threshold, <400 ms)
- **Erro** (é um beco ou tem saída clara?)
- **Zero resultados** · **Conteúdo longo / overflow** · **Sem permissão / offline**
- **Primeiro uso vs. retorno**

Prefira pixels reais, nesta ordem: preview já aberto → iniciar o preview do projeto → screenshot (Chrome / computer-use). **Só caia para o código quando não houver render** — e diga isso no relatório, porque muda a confiança do achado.

### Fase 2 — Cognitive walkthrough

Para cada passo do fluxo, na pele do primeiro uso, responda 4 perguntas:

1. O usuário vai **tentar** a ação certa? (o objetivo dele leva a essa ação?)
2. Ele vai **perceber** que a ação correta está disponível? (o controle é visível e se destaca?)
3. Ele vai **associar** essa ação ao efeito que quer? (rótulo/ícone mapeiam o resultado?)
4. Depois de agir, ele vê **progresso**? (há feedback claro?)

Um "não" em qualquer pergunta é um achado.

### Fase 3 — Auditar pelas 5 lentes

Cada lente fala a língua de uma das perguntas centrais. Os catálogos completos estão em `references/` — consulte quando precisar do detalhe.

**👁️ Legibilidade — "é legível?"**
- Ninguém lê, todos *escaneiam* (Krug): hierarquia visual clara, áreas bem definidas, ruído eliminado.
- **Gestalt** (proximidade, similaridade, região comum): o olho agrupa os elementos sem esforço consciente?
- **Miller** (~7±2 na memória de trabalho) e **Hick** (mais opções = decisão mais lenta): chunking, não sobrecarregar.
- **Primeiro instante** ("squint test"): onde o olho pousa primeiro? A ação primária é a mais proeminente? Peso visual corresponde à importância?
- Tipografia: tamanho mínimo legível; contraste (ver lente de acessibilidade).

**♿ Acessibilidade — "é acessível?"** → `references/wcag-checklist.md`
- **POUR**: Perceptível, Operável, Compreensível, Robusto.
- Checks rápidos: contraste AA (≥ 4.5:1 texto normal, 3:1 texto grande/UI), navegação por teclado + foco visível, alvos de toque adequados (cruza com **Fitts**), cor **nunca** como único sinal, respeito a `prefers-reduced-motion`, semântica para leitor de tela.

**🔍 Descobribilidade — "entendo o que fazer sem explicação?"**
- **Don Norman**: *Affordances* (o que o objeto permite) + *Signifiers* (sinais de onde/como agir) = o que torna algo "obviamente clicável"; mais *Mapping*, *Feedback*, *Constraints* e *Conceptual model* coerente.
- **Nielsen #6**: reconhecimento em vez de memória — opções visíveis, não decoradas.
- **Microcopy como cidadão de primeira classe**: rótulos de botão, mensagens de erro, textos de estado vazio, jargão. As *palavras* dizem o que fazer tanto quanto o layout — boa parte do "auto-explicativo" do Krug é texto. Avalie a clareza e a linguagem para *este* público.
- Krug: se não dá para ser auto-evidente, no mínimo seja auto-explicativo.

**🎯 Efetividade — "resolvo minha dor?"**
- **ISO 9241**: eficácia (consegue concluir) + eficiência (com pouco esforço) + satisfação (sem frustração).
- **Nielsen #5 / #9 / #3**: prevenir o erro, ajudar a reconhecer e se recuperar dele, e dar controle e liberdade (desfazer/sair). Cuidado redobrado com ações **destrutivas/irreversíveis** — confirmar, permitir desfazer.
- **Tesler** (conservação da complexidade): a complexidade irredutível vai para o *produto*, não para o *usuário*.
- **Doherty**: resposta < 400 ms mantém o usuário no fluxo.

**🧭 Convenção (Jakob, operacionalizada)** — lente transversal
- Para cada padrão incomum: *esse é o jeito dominante de fazer isso* nos apps que o usuário já usa? Se é novidade, ela **se paga** (resolve algo que a convenção não resolve)? Novidade sem ganho é só atrito.

### Fase 4 — Calibrar (o freio anti-ruído)

Avaliação heurística é famosa por **falso positivo** — apontar "problema" que o autor escolheu de propósito ou em que nenhum usuário real tropeça. Sem freio, a skill perde credibilidade na terceira auditoria.

- **Confiança por achado** (alta/média/baixa). Autoteste obrigatório antes de registrar: *"um usuário real falharia aqui, ou eu só casei com uma regra?"* Se não couber a falha prevista, **corte**.
- **Honestidade intelectual**: isto é avaliação *preditiva*, não teste com gente real. Quando a resposta honesta depende do público (ex.: "esse rótulo é claro para ESTE usuário?", "esse fluxo confunde?"), marque **[precisa de teste real]** em vez de fingir veredito. Marcar a incerteza vale mais que inventar certeza.

### Fase 5 — Relatório

- **Teto de achados**: no máximo ~7 itens acionáveis, priorizados. Auditoria de 30 itens não é usada. **"Está bom, não mexa" é veredito válido.**
- **Declare o que NÃO avaliou**: estados sem render, e o que um print não mostra (hover/foco/disabled, transições, latência percebida). Silêncio aqui é lido como "tudo certo".

Use exatamente este template:

```markdown
# Auditoria de UX — [tela/fluxo]

## 0. Contexto + troca de pele
- Público / usuário de primeira vez: [quem]
- Dor / job-to-be-done: [o que veio resolver]
- Situação de uso e dispositivo: [relance/foco · desktop/mobile/overlay]
- Tarefa avaliada: [fluxo, do passo A ao Z]

## 0.5 Sistema visual detectado
- Origem: [explícito: arquivo X] ou [implícito: inferido de N componentes] · Confiança: [alta/média/baixa]
- Tokens de fato: fontes · paleta · pesos · escala de tamanho · ritmo de espaçamento (px) · raio/sombra
- Postura: ⟦CONSERVAR & UNIFORMIZAR⟧ (default) ou ⟦REPAGINAR⟧ (só se o usuário optou)

## 1. Estados avaliados
- [✓ vazio · ✓ feliz · ✗ erro (sem render) · …]  ← marque o que NÃO foi avaliado

## 2. Cognitive walkthrough
| Passo | Tenta a ação certa? | Percebe a ação? | Associa ação→efeito? | Vê progresso? | ❌/✅ |
| ----- | ------------------- | --------------- | -------------------- | ------------- | ---- |

## 3. Achados por lente
Cada achado: [Severidade 0–4] · [TIPO-DE-INTERVENÇÃO] · esforço/risco · confiança · princípio → FALHA PREVISTA → correção mínima
### 👁️ Legibilidade
### ♿ Acessibilidade
### 🔍 Descobribilidade
### 🎯 Efetividade
### 🧭 Convenção

## 4. Pilha priorizada (máx. ~7)
🟢 Conservar/uniformizar (quick wins): 1. … 2. …
🔴 Repaginar (opcional, alto risco): …

## 5. O que preservar (acertos — NÃO mexer)
- …

## 6. Não avaliei
- [estados/interações fora do alcance deste material]
- [itens que [precisam de teste real]]

## Veredito
Resolve a dor? [sim / parcial / não] — [1 linha]
```

## Escala de severidade (Nielsen) — prioriza o conserto

`0` não é problema · `1` cosmético (só se sobrar tempo) · `2` menor (baixa prioridade) · `3` maior (alta prioridade) · `4` catastrófico (corrigir antes de lançar).

## Taxonomia de intervenção — sempre prefira a de menor risco

| Tag | O que é | Exemplos |
| --- | --- | --- |
| `[CONFORMAR]` | Desvio do *próprio* sistema do usuário → uniformizar | botão com cor fora da paleta; espaçamento fora da escala |
| `[ESTRUTURAR]` | Reorganização conservadora (não toca a identidade) | trocar botões de lugar, mudar a ordem, melhorar listas |
| `[ADAPTAR]` | Componente ainda fora do padrão → trazer pro sistema | adaptar o que ainda não foi adaptado ao design system |
| `[CORRIGIR-PRINCÍPIO]` | Escolha de gosto que fere princípio duro → menor mudança que preserva a intenção | cor da paleta reprova contraste → ajuste mínimo de luminância mantendo o tom |
| `[REPAGINAR]` | Só se o usuário optou por redesign | repensar o fluxo inteiro |

Os três primeiros são **quick wins** (alto impacto, baixo risco) e sobem ao topo da pilha. `[CORRIGIR-PRINCÍPIO]` nunca é imposição: mostre a violação e proponha a correção mínima como **pergunta**.

## Referências (consulte quando precisar do detalhe)

- `references/nielsen-heuristics.md` — as 10 heurísticas, com como aplicar cada uma.
- `references/laws-of-ux.md` — Leis de UX (Jakob, Fitts, Hick, Miller, Tesler, Doherty, Peak-End, Gestalt…), uma linha cada + aplicação.
- `references/wcag-checklist.md` — checks POUR/AA acionáveis para a lente de acessibilidade.
