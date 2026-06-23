# 10 Heurísticas de Usabilidade de Jakob Nielsen

Regras de bolso (1994, NN/g) para inspecionar qualquer interface. Não são leis rígidas — são lentes para prever onde o usuário se perde, frustra ou se surpreende. Para cada uma: o princípio e o que procurar.

1. **Visibilidade do status do sistema**
   O sistema mantém o usuário informado por feedback apropriado e em tempo hábil. *Procure:* há resposta a cada ação? Carregamentos têm indicador? O usuário sabe onde está e o que está acontecendo?

2. **Correspondência entre o sistema e o mundo real**
   Fale a língua do usuário — palavras, conceitos e convenções familiares, não jargão de sistema. *Procure:* termos técnicos vazados, ícones ambíguos, ordem de informação que não bate com o modelo mental dele.

3. **Controle e liberdade do usuário**
   "Saídas de emergência" claras: desfazer, refazer, cancelar, voltar. *Procure:* ações sem volta, becos sem saída, modais que prendem.

4. **Consistência e padrões**
   Mesma coisa = mesma palavra/forma/lugar, dentro do produto (interna) e com convenções do mercado (externa). *Procure:* o sistema brigando consigo mesmo — esta é a maior fonte de inconsistência, e o conserto é **conformar**, não repaginar. Liga direto com a postura "conservar e uniformizar".

5. **Prevenção de erros**
   Melhor que boas mensagens de erro é um design que evita o erro acontecer. *Procure:* confirmação em ações destrutivas, restrições que impedem entrada inválida, defaults seguros.

6. **Reconhecimento em vez de memória**
   Torne objetos, ações e opções visíveis. O usuário não deveria precisar lembrar de uma tela para outra. *Procure:* informação que some quando é necessária, comandos que precisam ser decorados.

7. **Flexibilidade e eficiência de uso**
   Atalhos para experientes sem atrapalhar iniciantes; permitir personalizar ações frequentes. *Procure:* fluxos longos sem acelerador para quem já sabe.

8. **Design estético e minimalista**
   Conteúdo e elementos competem por atenção. Cada unidade extra de ruído enfraquece a informação relevante. *Procure:* excesso visual, informação que poderia ser progressiva (progressive disclosure).

9. **Ajudar a reconhecer, diagnosticar e recuperar de erros**
   Mensagens de erro em linguagem simples, que dizem o problema **e** o caminho de saída. *Procure:* erros em código, mensagens que culpam o usuário, ausência de próximo passo.

10. **Ajuda e documentação**
    O ideal é não precisar — mas quando precisa, deve ser fácil de achar, focada na tarefa e concreta. *Procure:* ajuda escondida, genérica ou ausente onde o atrito é alto.

---

## Escala de severidade (para priorizar cada achado)

- **0** — não é um problema de usabilidade
- **1** — cosmético: só corrigir se sobrar tempo
- **2** — menor: baixa prioridade
- **3** — maior: alta prioridade, corrigir logo
- **4** — catastrófico: corrigir antes de lançar

Severidade combina **frequência** (quantos usuários encontram), **impacto** (quão difícil é superar) e **persistência** (acontece toda vez ou é pontual).

## Método de inspeção (heuristic evaluation)

Percorra a interface julgando a conformidade com as heurísticas, registrando cada violação com a heurística citada e a severidade. O valor não está em encontrar "tudo", e sim em encontrar os poucos problemas de alta severidade — e em cada achado ser falseável (princípio + falha prevista).
