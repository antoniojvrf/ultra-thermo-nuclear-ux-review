# Leis de UX (referência rápida)

Heurísticas psicológicas para prever comportamento. Uma linha de definição + como aplicar na auditoria. (Compiladas por Jon Yablonski, *Laws of UX*.)

## Leis de carga cognitiva e decisão

- **Lei de Jakob** — o usuário passa a maior parte do tempo em *outras* interfaces; espera que a sua funcione como as que já conhece. → *Aplique:* compare padrões incomuns com a convenção dominante; novidade precisa se pagar.
- **Lei de Hick** — o tempo de decisão cresce (logaritmicamente) com o número e a complexidade das opções. → *Aplique:* reduza/agrupe escolhas em pontos de decisão; revele o avançado progressivamente.
- **Lei de Miller** — a memória de trabalho segura ~7±2 itens. → *Aplique:* agrupe (chunk) informação; não exija lembrar dados de uma tela para outra.
- **Lei de Tesler (conservação da complexidade)** — todo sistema tem complexidade irredutível; a questão é quem a carrega. → *Aplique:* empurre a complexidade para o produto, não para o usuário (defaults inteligentes, automação).
- **Lei de Prägnanz (Gestalt)** — o olho interpreta formas ambíguas da maneira mais simples possível. → *Aplique:* formas e layouts simples são lidos mais rápido.

## Leis de interação e tempo

- **Lei de Fitts** — o tempo para atingir um alvo é função da distância até ele e do seu tamanho. → *Aplique:* alvos importantes maiores e mais próximos; alvos de toque generosos; cantos/bordas são "infinitos".
- **Limiar de Doherty** — produtividade dispara quando o sistema responde em menos de 400 ms. → *Aplique:* feedback imediato; use skeletons/otimismo para mascarar latência.
- **Lei de Postel (robustez)** — seja conservador no que faz, liberal no que aceita. → *Aplique:* tolere variação de entrada do usuário (formatos de data, espaços, maiúsculas).

## Leis de percepção e memória

- **Efeito Estética-Usabilidade** — o que parece bonito é percebido como mais usável (e perdoa pequenas falhas). → *Aplique:* não confunda "bonito" com "usável"; mas saiba que polish afeta a percepção.
- **Regra do Pico-Fim (Peak-End)** — as pessoas julgam uma experiência pelo seu ponto mais intenso e pelo fim. → *Aplique:* capriche nos momentos de pico e no encerramento (sucesso, erro, checkout).
- **Efeito Von Restorff (isolamento)** — o item visualmente distinto é o mais lembrado. → *Aplique:* destaque a ação primária; não destaque vários elementos ao mesmo tempo (anula o efeito).
- **Efeito Zeigarnik** — tarefas incompletas são lembradas melhor que as completas. → *Aplique:* barras de progresso e checklists incentivam conclusão.

## Princípios de Gestalt (como o olho agrupa)

- **Proximidade** — elementos próximos são percebidos como um grupo.
- **Similaridade** — elementos parecidos (cor, forma, tamanho) parecem relacionados.
- **Região comum** — elementos dentro de uma mesma borda/fundo formam um grupo.
- **Conexão uniforme** — elementos ligados por linhas/conectores são vistos como relacionados.

→ *Aplique:* use proximidade e região comum para agrupar o que é relacionado; use similaridade para sinalizar "mesma categoria"; quebras nesses princípios fazem o usuário ler errado a estrutura.
