# QuintoAndar: redução de 80% no INP e aumento de 36% nas conversões

## Contexto

O QuintoAndar é a maior plataforma de moradia do Brasil, com anúncios ativos em outros países da América Latina. A busca é o maior canal online do setor imobiliário, então adquirir tráfego orgânico é vital para o negócio.

No início de 2024, a equipe percebeu que, apesar da boa plataforma, a experiência do usuário poderia melhorar. Com a chegada da Interaction to Next Paint (INP) como Core Web Vital, ficou claro que o QuintoAndar tinha a pior INP entre os concorrentes.

Para priorizar o tema em todas as equipes, a empresa instituiu um **Código Amarelo**: um sistema de alerta interno que mobiliza pessoas de diferentes times, independentemente dos projetos em andamento, para resolver problemas de performance.

## Diagnóstico

A investigação começou com Real User Monitoring (RUM) e com a divisão da INP em suas partes: atraso de entrada, tempo de processamento e atraso de apresentação. Também foram analisados frames longos de animação (LoAF).

Assim foi possível descobrir, por exemplo, que certos elementos da busca de imóveis causavam 4 segundos de tempo de interação no percentil 75, afetando 25% dos usuários.

## Otimizações

Para devolver o controle da thread principal mais rapidamente e permitir feedback visual antes do término do trabalho pesado, foi criado um ponto de rendimento:

```js
function yieldToMain() {
  return new Promise((resolve) => {
    setTimeout(resolve, 0);
  });
}

async function handleFilterClick() {
  showLoadingSpinner();
  await yieldToMain();
  await loadFilterData();
  showModal();
}
```

Além disso:

- Transições do React com `useTransition` para atualizar o estado sem bloquear a interface.
- Memoização, debouncing, `AbortController` e `Suspense`.
- Remoção de pixels de terceiros no cliente.
- Eliminação de CSS-in-JS e otimizações de renderização.
- Uso de Total Blocking Time (TBT) como proxy da INP para estimar o impacto de mudanças estruturais.

O atraso de entrada era uma das principais influências na INP, por causa da grande quantidade de tarefas rodando na thread principal durante o carregamento inicial.

## Governança contra regressões

- Alertas fixos e variáveis por tipo de aplicativo ou experiência, com comitê quinzenal para ajustar os limites.
- Runbooks com procedimentos de incidente que qualquer pessoa da engenharia pode seguir.
- Lançamento canário com validação de performance em 1%, 10%, 65% e 100% do tráfego, com reversão automática quando a versão nova piora a experiência.

## Resultados

- Redução de **80% na INP** medida pelo RUM.
- Queda da INP mobile no percentil 75 de cerca de 1006 ms para 418 ms ao longo do ano.
- Percentual de páginas com INP "boa" (abaixo de 200 ms) subiu de 42% para 78%; apenas 6,9% permaneceram na faixa "ruim".
- Aumento de **36% ano a ano no volume de conversões**, entendidas como novos clientes em potencial que agendaram uma visita ao imóvel.

## Fontes

- [PDF do estudo em `resources/`](../../resources/case-study-quintoandarpdf.pdf)
- [Estudo original no web.dev](https://web.dev/case-studies/quintoandar-inp?hl=pt-br)
