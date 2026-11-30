# Disney+ Hotstar: redução de 61% no INP dobrou as visualizações de cards em TVs

## Contexto

Melhorar a Interaction to Next Paint (INP) em smart TVs e set-top boxes é mais difícil do que em navegadores de desktop. Esses dispositivos usam versões antigas do navegador (uma LG de 2020 roda Chrome 68, de 2018) e têm especificações modestas.

Em um perfil com CPU seis vezes mais lenta no DevTools, a página renderizava em 1,39 s. Em uma TV real, usando depuração remota, o mesmo fluxo levava 6,47 s. Os dados de campo mostravam INP de 675 ms no percentil 75, classificada como "ruim".

## Diagnóstico

O app foi instrumentado com o build de atribuição da biblioteca `web-vitals` (`onINP`). Como a biblioteca de navegação espacial de terceiros fazia todas as referências apontarem para o `body`, a equipe passou a capturar o atributo `focuskey` e o mapa de elementos focáveis da página.

As interações mais problemáticas foram:

1. Navegação horizontal do carrossel.
2. Navegação vertical da bandeja.
3. Interações durante o carregamento inicial da página.

A biblioteca de navegação espacial lia a posição de todos os elementos focáveis e reconstruía a árvore a cada interação, causando *layout thrashing*. Com 10 bandejas de 7 cards, havia 70 elementos focáveis. O carrossel de terceiros ainda lia as dimensões de cada card durante a navegação horizontal.

## Otimizações

- **Carrossel próprio:** animações compostas e leitura das dimensões uma vez por bandeja, em vez de uma vez por card. A remoção da biblioteca de terceiros economizou cerca de 35 KB compactados e reduziu a árvore de navegação espacial.
- **Bandejas verticais:** carregamento lento das bandejas (apenas as duas visíveis na viewport, mais uma acima e uma abaixo) e divisão da renderização em várias tarefas com `setTimeout()`, dando à thread principal oportunidades de responder a interações.
- **Carregamento inicial:** pré-carregamento de recursos apenas para a próxima página provável da jornada (login → seleção de perfil → home → detalhes), em vez de processar todos os scripts na inicialização. Isso também reduziu o uso de memória em dispositivos de baixo nível.
- **Gerador de tarefas canceláveis:** se o usuário mudar o foco para outro card, etapas pendentes, como buscar trailer e iniciar o player, são canceladas.

## Resultados

- INP caiu de **675 ms para 272 ms** (redução de 61%, ainda acima do limite "bom" de 200 ms).
- Latência de interação com as bandejas caiu de cerca de 400 ms para 100 ms.
- O handler de `keydown` passou de 148,61 ms para 24,75 ms.
- Tempo de renderização da página inicial caiu 31% em Tizen (3,24 s) e 25,2% em WebOS (4,39 s).
- Visualizações de cards por semana por usuário subiram de **111 para 226**, um aumento de 100%.

## Fontes

- [PDF do estudo em `resources/`](../../resources/case-study-disneyplus.pdf)
- [Estudo original no web.dev](https://web.dev/case-studies/hotstar-inp?hl=pt-br)
