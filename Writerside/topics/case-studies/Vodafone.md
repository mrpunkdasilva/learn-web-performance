# Vodafone: melhora de 31% no LCP aumentou as vendas em 8%

## Contexto

A Vodafone atua em redes fixas e móveis em 21 países e faz parceria com redes móveis em outros 48. A empresa queria saber qual seria o retorno de investimento de otimizar as Web Vitals em uma página de destino de um e-commerce.

Foi realizado um teste A/B com tráfego de mídia paga (display, iOS/Android, busca e redes sociais), dividido igualmente entre:

- **Versão A:** página de destino otimizada para as Web Vitals.
- **Versão B:** página padrão, usada como baseline.

As duas versões eram visual e funcionalmente idênticas. Cada uma recebeu cerca de 100 mil cliques e 34 mil visitas por dia. O LCP foi medido em sessões de usuários reais com a API `PerformanceObserver`, e os dados de campo foram enviados ao provedor de analytics.

## Otimizações

A versão A recebeu as seguintes mudanças:

- A lógica de renderização de um widget foi movida do cliente para o servidor, reduzindo o JavaScript que bloqueia a renderização.
- HTML crítico renderizado no lado do servidor.
- Imagens otimizadas: redimensionamento da imagem principal, otimização de SVG, uso de consultas de mídia para evitar o carregamento de imagens fora da viewport e otimização de PNGs.

## Resultados

| Métrica | Página otimizada | Página padrão | Mudança |
|---|---|---|---|
| DCL | 4,05 s | 3,52 s | +15% |
| LCP | 5,7 s | 8,3 s | -31% |
| Taxa de lead por visita | - | - | +15% |
| Taxa de carrinho por visita | - | - | +11% |
| Vendas | - | - | +8% |

O aumento do DCL mostra que a melhora do LCP não veio de um carregamento inicial mais rápido de forma geral, mas da entrega anterior do conteúdo principal. Os valores absolutos das métricas de negócio foram censurados no estudo.

> Testamos novas soluções, medimos resultados, mantemos o que funcionou e questionamos o que não deu certo, aprendendo com os erros. Chamamos isso de "Experimentar, aprender rápido".
>
> Davide Grossi, Head de Marketing Digital, Business

## Fontes

- [PDF do estudo em `resources/`](../../resources/case-study-vodafone.pdf)
- [Estudo original no web.dev](https://web.dev/case-studies/vodafone?hl=pt-br)
