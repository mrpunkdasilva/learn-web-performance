# How to start measuring: CrUX

Com a ideia em mente de que já sabemos o porque precisamos de performance, o proximo questionamento de certo é: **qual é o próximo passo?**

O ponto de partida inicial é o CrUX (Chrome UX Report), ele é basicamente um conjunto de dados de toda a internet reunido pela Google, em outros termos, são os dados que refletem como os usuarios reais do Chrome utilizam todos os destinos da web


> Temos que ter noção de que todos eses dados são coletados via Chromme de todos os usuarios elegiveis que visita seu site público e é usado pelo Google Search para informar como o site é rankeado na pesquisa 
> {style="warning"}


> É possivel acessar esse conjunto de dados de diversas maneiras: 
> - Como uma visualização semanal: [](https://developer.chrome.com/docs/crux/vis)
>   - ![crux vis](crux vis)
> - Como uma dashboard: [](https://developer.chrome.com/docs/crux/dashboard)
>   - ![looker studio](looker studio)
> - Usand BigQuery: [https://developer.chrome.com/docs/crux/bigquery?hl=pt-br](https://developer.chrome.com/docs/crux/bigquery?hl=pt-br)
>   - ![bigquery](bigquery)
> - E até como uma API: [](https://developer.chrome.com/docs/crux/api)
>   - ![api crux](image.png)



Essa **ferramentas são inestimaveis**. Elas dão uma visão geral rapida de muitas métricas de performance importantes para o seu site e trends históricas para cada uma das métricas do Core Web Vitals. Com elas, podemos ver resultados da nossa melhora na performance com custos zero

> E ainda temos um adiciona: você consegue fazer **analise de mercado**, já que os dados são públicos pode olhar como está indo o seu site vs. o do seu competidor


Entretanto, como nem tudo são flores, temos que ter em mente que essas ferramentas não são perfeitas:
1. esse conjunto de dados apenas mensura o Core Web Vitals, que é um conjunto de métricas da própria Google, dependendo do seu domínio pode ser que dentro do CrUX não tenhas o que precisa
2. o segundo problema que nos deparamos é que os dados eles são extraidos **apenas** do Chrome e de usuários elegíveis
3. E por final, como eles só pega os dados de sites publicos o que tiver escondido com login ele não vai ter os dados 

