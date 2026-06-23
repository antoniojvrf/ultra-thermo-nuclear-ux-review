# Checklist de acessibilidade — WCAG 2.2 / POUR (nível AA acionável)

A WCAG organiza-se em 4 princípios (**POUR**), 13 diretrizes e 87 critérios de sucesso, em níveis A / AA / AAA. **AA é o padrão legal de fato.** Abaixo, os checks de maior retorno para uma auditoria visual — agrupados por princípio.

## P — Perceptível (a informação dá para ser percebida)

- **Contraste de texto** ≥ **4.5:1** (texto normal) e **3:1** (texto grande ≥ 24px ou 19px bold). [AA]
- **Contraste de componentes/estados** ≥ **3:1** para bordas de input, ícones essenciais, foco. [AA]
- **Cor não é o único sinal** — erro, seleção, link nunca dependem só de cor (some para daltônicos). [A]
- **Texto alternativo** em imagens informativas; imagens decorativas marcadas como tal. [A]
- **Texto redimensionável** até 200% sem perder conteúdo/função; conteúdo refluível sem rolagem horizontal em 320px. [AA]
- **Não dependa de orientação** (retrato/paisagem) para usar. [AA]

## O — Operável (dá para operar a interface)

- **Tudo acessível por teclado**, sem armadilhas (keyboard trap); ordem de tabulação lógica. [A]
- **Foco visível** e com contraste suficiente; nunca remover o outline sem substituir. [AA]
- **Alvos de toque** com tamanho adequado e espaçamento (mínimo 24×24px em 2.2; ideal ~44×44px). Cruza com a Lei de Fitts. [AA]
- **Sem conteúdo que pisca** mais de 3×/s (risco de convulsão). [A]
- **Respeite `prefers-reduced-motion`**: ofereça pausar/parar animações e desligar movimento não essencial. [A/AA]
- **Tempo suficiente**: permita estender/desativar limites de tempo. [A]
- **Foco não fica encoberto** por elementos fixos (sticky headers, cookie bars). [AA, novo em 2.2]

## C — Compreensível (a informação e a operação fazem sentido)

- **Idioma da página** declarado; linguagem clara, evitando jargão. [A]
- **Comportamento previsível**: foco e input não disparam mudanças de contexto inesperadas. [A]
- **Rótulos e instruções** em campos de formulário; não dependa só do placeholder. [A]
- **Erros**: identificados em texto, com sugestão de correção; prevenção em ações legais/financeiras/de dados (confirmar, revisar, desfazer). [A/AA]
- **Ajuda consistente** no mesmo lugar entre páginas. [A, novo em 2.2]
- **Não reexigir informação** que o usuário já forneceu no mesmo fluxo. [A, novo em 2.2]

## R — Robusto (funciona com tecnologias diversas, inclusive assistivas)

- **Semântica correta**: use elementos nativos (`button`, `a`, `label`, `nav`, headings em ordem) antes de recriar com `div`. [A]
- **Nome, função e valor** expostos para tecnologia assistiva (ARIA só quando o nativo não basta). [A]
- **Mensagens de status** anunciadas a leitores de tela sem roubar foco (`aria-live`). [AA]

---

## Como usar na auditoria

Não rode os 87 critérios. Comece pelos de maior frequência de violação: **contraste, foco visível, navegação por teclado, alvos de toque, cor-como-único-sinal e rótulos de formulário**. Cada violação vira um achado com severidade e, se a causa for uma escolha do design system (ex.: uma cor da paleta), marque `[CORRIGIR-PRINCÍPIO]` e proponha a **menor** mudança que mantém a intenção visual (ajustar luminância, não trocar o tom).
