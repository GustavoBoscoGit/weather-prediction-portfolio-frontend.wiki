## Objetivo

O principal objetivo é criar um sistema de previsão de tempo, utilizando tecnologias fornecer informações meteorológicas precisas e relevantes. Integrando React JS com PWA (Progressive Web App) e Python, oferecendo uma experiência de usuário excepcional em plataformas web, desktop e mobile.

O foco principal do sistema é apresentar aos usuários previsões meteorológicas baseadas em dados históricos confiáveis. Combinando esses dados, o sistema calculará previsões para elementos críticos como temperatura, umidade, velocidade do ar e a probabilidade de precipitação. A abordagem inclusiva de PWA garante que as previsões estejam disponíveis em qualquer lugar, a qualquer momento, proporcionando uma experiência de uso perfeita, independentemente do dispositivo escolhido.

A previsão do tempo será feita para a cidade de Florianópolis, com base em dados históricos retirados do INMET. Também será possível consultar a previsão do tempo de outras cidades do Brasil, com base em dados retornados pela API da OpenWeather.

## O Projeto

* Quem é o cliente?

Qualquer pessoa interessada em visualizar a previsão do tempo.

* Quais os problemas ou oportunidades temos para resolver?

Visualização da previsão do tempo de forma offline, simples e multiplataforma.

* Qual o benefício claro que o cliente pode ter?

Visualização da previsão do tempo de forma offline, também podendo acessar o sistema de qualquer dispositivo.

* Qual a necessidade e desejo do cliente?

O cliente precisa ver qual é a previsão do tempo e deseja ver qual é a previsão do tempo dos próximos cinco dias.

* Como será a experiência do cliente nesse novo serviço?

Será uma experiência simples, onde todas as informações referente a previsão do tempo serão apresentadas de forma simples e clara para o cliente.

## Metodologia

* Você aplicou FDD, Agile, Kanban?

A metodologia aplicada será a Agile, com o uso de sprints e kanban para organização e monitoramento das tasks.

* Como vc organizou o trabalho?

O trabalho será organizado em sprints de duas semanas, onde um novo pacote será entregue no final de cada sprint. Para organização dos épicos, histórias e tarefas será utilizado um backlog e o processo no kanban será separado em quatro etapas: To Do, In Progress, Review e Done.

## Casos de Uso

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/2f0713cb-3074-400d-9812-69307ec37f76">
</p>

## Requisitos

* Requisitos Funcionais
  * Realizar a previsão do tempo
  * Apresentar a previsão do tempo do dia
  * Apresentar a previsão do tempo da semana

* Requisitos não Funcionais 
  * Sistema disponível para Web, Mobile e Desktop
  * Uso offline

## Modelagem

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/70ece31e-5e95-478b-9ca5-2571c2738121">
</p>

## Pacotes do Feature Driven Development (FDD)

* Como vc organizou os requisitos do projeto? 

Os requisitos do projeto foram organizados em histórias de usuário e dentro dessas histórias foram criadas features.

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/eb3eda65-c0a4-4c63-97c5-e7d95ed54063">
</p>

* Quais foram os requisitos em cada um dos pacotes que vc organizou no trello (ou equivalente)?

As entregas dos pacotes serão feitas em sprints, onde dentro do backlog eu seleciono quais as tasks serão entregues e inicio a sprint.

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/f05716ec-92a8-4d13-837c-91e3d140c54c">
</p>

## Tecnologias Aplicadas

Liste todas as tecnologias que forma aplicadas no projeto:
* Linguagens
  * React JS
  * Python
* API
  * OpenWeather
  * Supabase
* Ferramentas
  * Jira
  * GitHub
  * Vercel
  * Datadog Synthetics
  * Jest
  * Google Colab

## Escopo

1. Coleta de Dados:
    * Coleta de dados meteorológicos históricos de fontes confiáveis.

2. Pré-processamento e Análise:
    * Desenvolvimento de algoritmos para pré-processar os dados coletados, incluindo limpeza e normalização.
    * Implementação de técnicas de análise estatística para identificar padrões e tendências nos dados.

3. Modelagem e Previsão:
    * Desenvolvimento de modelos de previsão baseados em aprendizado de máquina.
    * Treinamento dos modelos utilizando dados históricos para prever elementos meteorológicos como temperatura, umidade, velocidade do ar e probabilidade de precipitação.

4. Design de Interface:
    * Criação de um layout intuitivo e atraente para a interface do usuário, focado na apresentação clara das informações meteorológicas.

5. Desenvolvimento:
    * Desenvolvimento das telas criadas.
    * Desenvolvimento das APIs para o back-end.

6. Qualidade:
    * Implementação de testes unitários no back-end.
    * Implementação de testes E2E no front-end.
    * Realização de testes manuais em todas as plataformas para garantir o funcionamento correto do sistema.
    * Validação das previsões geradas comparando-as com dados reais e outras fontes confiáveis.
    * Analise de qualidade de código com SonarQube.

7. CI/CD:
    * Implementação de Continuous Integration e Continous Delivery.
  
8. Obeservabilidade: 
    * Aplicação de softwares para monitoramento.

## Contexto

Desenvolver o sistema como um Progressive Web App, possibilitará que o usuário escolha em qual plataforma ele irá usar sistema, podendo ser web, desktop ou mobile, assim, podendo ter acesso a previsão do tempo de qualquer plataforma, onde o principal beneficio seria utilizar o sistema de forma offline, pois o PWA armazena o cache da aplicação, portanto, acessar o sistema pelo celular ou desktop conectado a internet fará com que o sistema armazene o cache, e quando estiver offline, o usuário terá a possibilidade de ver a previsão completa. Poderá ser utilizado por qualquer perfil de usuário, de forma simples e rápida, onde com poucos cliques poderá ver qual é a previsão do dia e da semana.

## Restrições
* Custo para manter o sistema em publicado.

## Trade-offs

* Portabilidade
A escolha de desenvolver o sistema como um Progressive Web App (PWA) pode resultar em maior portabilidade em comparação com aplicativos nativos.

* Funcionalidade
Buscar oferecer uma ampla gama de recursos de previsão meteorológica pode resultar em um sistema complexo. Isso pode afetar a experiência do usuário, tornando a interface mais densa e potencialmente confusa. Aplicar uma interface mais simples irá melhorar a experiência do usuário e também facilitará o uso.

* Usabilidade
Priorizar a usabilidade pode levar a uma interface de usuário mais limpa e intuitiva. No entanto, a simplificação excessiva pode levar à redução da profundidade das informações apresentadas. Como por exemplo: Não apresentar gráficos.

* Confiabilidade
Para garantir a confiabilidade das previsões, é necessário incorporar algoritmos sofisticados e dados de qualidade. Isso pode aumentar o tempo necessário para processar as previsões, impactando potencialmente a velocidade de resposta do sistema.

* Eficiência
Ao implementar algoritmos complexos para previsão meteorológica, pode haver um aumento no uso de recursos computacionais. Isso pode afetar o desempenho do sistema, causando lentidão.

* Manutenibilidade
Por ser um sistema simples, a manutenabilidade dele será mínima, investindo em testes tornará a manutenção no futuro mais facil, porém dificultará o desenvolvimento inicial.
## C4 - Contexto

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/f8a6e260-3a7c-4a18-b378-26a911d2d840">
</p>

## C4 - Containers

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/b23264ac-950d-4cb0-ae9b-d26c9175df38">
</p>

## Monitoramento

Para realizar o monitoramento da aplicação, foi utilizando o dashboard de estatísticas do supabase, para adquirir dados sobre a usabilidade da api e também foi utilizado o analytics do vercel.

Analytics Vercel:

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/c67341d5-5dad-4483-bf6e-8e585e58f8bf">
</p>

Dashboard Supabase:

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/31c31215-03aa-4f4b-9ed9-db652c1a12e3">
</p>

## Qualidade de código e testes

Para medir a qualidade do código foi utilizado o SonarCloud e para testes de integração de API e E2E, foi utilizado o Datadog Synthetics.

Analise SonarCloud:

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/9e6c031d-b26d-47ff-8230-7614faeac562">
</p>

Testes no Datadog Synthetics:

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/163f70f9-42a7-404b-9e53-36cdeaf52097">
</p>

## CI/CD

Todo o Continuous Integration/Continuous Delivery está sendo realizado no github actions e no vercel. Onde todo código mergeado na branch main o workflow do SonarCloud e do Datadog Synthetics é executado e o deploy é iniciado no vercel.

<p align="center">
  <img src="https://github.com/GustavoBoscoGit/weather-prediction-portfolio-frontend/assets/88805708/b387b2d0-3450-4c7f-b4d0-710ce1c67f9a">
</p>

## Algoritmo de previsão

Para realizar a previsão do tempo foram utilizados dados históricos que datam de 2003 até fevereiro de 2023. Utilizando o algoritmo de previsão não linear RandomForestRegressor, que pertence à categoria de métodos conhecidos como "ensemble learning", ou aprendizado por conjunto. Ele é utilizado para realizar previsões em problemas de regressão, ou seja, quando se deseja prever valores numéricos com base em um conjunto de variáveis de entrada.

Um dos principais motivos de utilizar esse modelo para realizar a previsão é que ele é um modelo que lida bem com grandes conjuntos de dados e oferece boas previsões devido à combinação de múltiplas árvores de decisão.

O algoritmo de previsão pode ser acessado no: https://colab.research.google.com/drive/1UNIeYQBKo1m8Vie6ZIN_SnZ819Eq63i8?usp=sharing
