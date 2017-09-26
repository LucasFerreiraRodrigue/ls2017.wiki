#### 1.    Techniques  
* 1.Pipelines as code  
Fontes:  [GoCD](https://docs.gocd.org/current/advanced_usage/pipelines_as_code.html)/[What does pipelines as code really mean ?](https://www.gocd.org/2017/05/02/what-does-pipelines-as-code-really-mean.html)
 
 A técnica "Pipelines as code" é a configuração da implementação em pipeline na forma de código fonte permitindo que a configuração possa ser tratada como um software qualquer, permitindo testes, bem como facilita a manutenção. A técnica faz parte do contexto de CD/CI onde a implementação em pipeline é usado, a ideia e que a configuração dessa implementação esteja em arquivos que possam ser lidos e/ou passar por um controle de versão.



* 2.APIs as a product  
Fonte:[API as a product](http://www.apiacademy.co/resources/api-strategy-lesson-301-api-as-a-product/)

 A ideia de tratar a API como um produto vem crescendo nos últimos tempos, existem empresas hoje que vendem API's para programadores consumirem. Tratar a API como um produto muda a motivação da construção, por exemplo empresas que adotam essa ideia tem programadores como clientes logo sua API busca solucionar problemas que os programadores possuem.


* 3.Decoupling secret management from source code  
Fonte:[Vault](https://github.com/hashicorp/vault)

 Por mais que existam ferramentas capazes de garantir segurança de segredos dentro do código fonte, vale a pena lembrar que existem ferramentas que os armazenam fora do código fonte. Vault é um exemplo de uma ferramenta que gerencia esses segredos fora do código fonte.

* 6.Lightweight Architecture Decision Records    
Fonte:[Dev9](https://dev9.com/blog-posts/2017/5/increasing-software-transparency-with-lightweight-architectural-decision-records)/[ADR Template](https://github.com/joelparkerhenderson/architecture_decision_record)

 É uma técnica em que consistem em documentar as decisões arquiteturais de um projeto de maneira objetiva e simples, focando o porquê da decisão, já que esse "porquê" se mostra difícil de expor em gráficos e diagramas, um esboço de um documento de ADR simplificado tem por exemplo um título, motivação, decisão e consequência.


* 7.Progressive Web Applications  
Fonte:[Progressive Web Apps](https://developers.google.com/web/progressive-web-apps/)/[Primeiro Progressive Web App](https://developers.google.com/web/fundamentals/getting-started/codelabs/your-first-pwapp/?hl=pt-br)  

 Progressive Web Applications é uma tendencia que vem crescendo devido a inferioridade de paginas web em dispositivos moveis, buscando equiparar a performace de aplicativos nativos o PWA nada mais é do que paginas web que se comportam como aplicativos nativos.


* 9.Serverless architecture  
Fonte:[What is Serverless](https://www.martinfowler.com/articles/serverless.html#WhatIsServerless)  

 Aplicações sem servidor são aquelas que depende totalmente ou significativamente de terceiros para gerenciar toda logica do lado do servidor. São consideradas também aplicações em que a logica do servidor esta contida em contêineres e dado um certo evento são executadas.


* 10.Client-directed query  
Fonte:[GraphQL vs REST](https://dev-blog.apollodata.com/graphql-vs-rest-5d425123e34b)/[GraphQL como ele pode te ajudar](https://www.treinaweb.com.br/blog/voce-conhece-o-graphql-e-como-ele-pode-te-ajudar/)  


 A maioria das aplicações hoje em dia se utilizam da arquitetura REST, porem com o uso da mesma buscar um dado pode exigir várias chamadas REST o que pode afetar a performance do aplicativo. Uma solução a esse problema é o uso do GraphQL em que o dado que seria necessário várias chamadas REST, é possível em uma query.


* 13.Differential privacy  
Fonte:[What is Dfferential Privacy](https://blog.cryptographyengineering.com/2016/06/15/what-is-differential-privacy/)  

 É uma técnica com o intuito de prevenir a exposição de dados privados do usuário e ao mesmo tempo tirar dados significativos do usuário, para que isso aconteça temos por exemplo um banco e a cada pesquisa feita no banco contendo usuários o DP torna o resultado da pesquisa menos preciso adicionando "barulhos" à saída porem prevenindo que dados pessoais entrem na pesquisa. Tendo isso em mente vale lembrar que um banco possui um limite de pesquisas seguras que podem ser feitas, tendo em vista que cada pesquisa feita resulta em mais dados privados


* 16.Social code analysis  
Fonte:[CodeScene](https://codescene.io/about)

 Social code analysis consiste na técnica que busca a qualidade do código e ate predizer a evolução do software, por meio do comportamento do desenvolvedor em relação ao código, por exemplo frequência em que o código é modificado ou quem o modificou. Uma ferramente que automatiza essa técnica é o codescene por meio de um repositório Git

* 19.Anemic REST  
Fonte:[Anemic Domain Model](https://www.martinfowler.com/bliki/AnemicDomainModel.html)  

 Semelhante ao anemic domain, aplicações que aparentemente implementam uma arquitetura REST mas que na verdade não a implementam como um todo, só uma parte da arquitetura.  


* 22.Enterprise-wide integration test environments  
Fonte:[System Integration TesT Environment](https://www.if4it.com/SYNTHESIZED/GLOSSARY/S/System_Integration_Test_Environment_SIT.html)  

 Deve-se tomar cuidado quando testar a integridade do sistema ao todo, alem de ser um processo lento e caro de se manter, devemos levar em conta que o resultado não é consistente, em alguns casos dividir os sub sistemas em partes isoladas pode ser mais eficiente, já que o principal motivo do teste em si é avaliar a integridade do dado.

#### 2.     Platforms  
* 27.Auth0  
Fonte:[Auth0](https://auth0.com/)

 Auth0 é uma plataforma que facilita o gerenciamento de usuários e suas permissões dentro de uma aplicação. Auth0 faz uma "ponte" entre o usuário e a aplicação facilitando a forma como o usuário autentica sua identidade para se conectar a aplicação. Autenticação que pode ser feita através de usuário e senha, login de redes sociais, por meio de outras plataformas(como Google Apps), pela digital do usuário, SMS, entre outros.  



* 33.Amazon API Gateway  
Fonte:[Amazon API Gateway](https://aws.amazon.com/pt/api-gateway/)  


 A amazon API gateway é uma plataforma onde desenvolvedores gerenciem API's de qualquer escala. O desenvolvedor deve somente publicar a API, depois disso toda a chamada à API é resolvido pela plataforma, então processo de autorização, controle de acesso, gerenciamento de trafego, são todos resolvido pela plataforma


* 37.DataStax Enterprise Graph  
Fonte:[DataStax Enterprise Graph](https://www.datastax.com/products/datastax-enterprise-graph)  

 O datastax enterprise graph é um banco de dados orientado a grafos,usando o apache cassandra o DSE graph consegue lidar com data de qualquer escala. O armazenamento em grafo parte do principio de que cada objeto armazenado é um vértice e o relacionamento entre os objetos são as bordas, esse principio busca simplificar relacionamentos complexos.  
 
* 39.Ethereum  
Fonte:[Etherum](https://www.ethereum.org/)      

 Ethereum é uma plataforma baseada em blockchain que visa permitir que desenvolvedores construam e implemente aplicações de forma decentralizada, por exemplo sem ter que depender de uma plataforma para gerenciar aplicação ou publica-la. Ethereum implementa o conceito de contratos inteligentes facilitando a troca de qualquer coisa entre dois indivíduos, esse contratos funcionam junto ao blockchain, quando as condições do contrato são cumpridas o contrato age como um programa que se auto opera, impedindo assim qualquer interferencia.
 
* 52.wit.ai  
Fonte:[wit.ai](https://wit.ai/)  

 Wit.ai é uma plataforma que facilita a implementação de progamas que usam NLP, que pode ser traduzido como processamento de linguagem natural. A plataforma lida com toda a parte de NLP para que o desenvolvedor foque somente nas funcionalidades do aplicativo

#### 3.     Tools
* 59.Galen  
Fonte:[Galen](http://galenframework.com/)

 Galen é um framework que automatiza testes no layout de paginas web, o framework realiza os testes pelos locais onde os objetos estão na pagina, o framework testa tambem layouts responsivos. Utiliza sintaxe própria e de regras para descrever a pagina a ser testada.


* 60.HashiCorp Vault   
Fonte:[Vault](https://github.com/hashicorp/vault)

 Vault é uma ferramenta que gerencia o acesso a "segredos", vault considera como "segredos" qualquer coisa que o usuário deseje que tenha um rigoroso controle de acesso como senhas, certificados, chaves de API e outros. A ferramenta encripta e decripta mensagens sem ser necessário armazená-las, alem de gerar um acesso de dinâmico em que a permissão é valida somente naquele momento especifico.
 
* 64.Talisman  
Fonte:[Talisman](https://github.com/thoughtworks/talisman)

 Talisman é uma ferramenta que valida mudanças no código, antes do push para o Git ser efetivado, como chaves SSH, chaves privadas, tokens de acesso entre outros. A validação é feita pelo nomes dos arquivos bem como seu conteúdo. O uso do talisman previne que erros de segurança graves passem despercebidos.



* 73.Spacemacs    
Fonte:[Spacemacs](https://github.com/syl20bnr/spacemacs)  
  
 Spacemacs é um editor baseado em Emacs e Vim, com o intuito de aproveitar as vantagens das duas ferramentas. Usuários de ambos editores podem usar o Spacemacs no estilo Emacs ou Vim. 


#### 4.     Languages and frameworks
* 81.Redux    
Fonte:[ReduX](http://redux.js.org/)  

 Redux é um container para aplicações em javaScript, faz com que as aplicações tenham o mesmo comportamento em diferentes ambientes.


* 93.ECMAScript 2017  
Fonte:[ES8](https://www.ecma-international.org/publications/standards/Ecma-262.htm)  
 
 ECMAScript é a linguagem na qual o JavaScript se baseia a ECMAScript 2017 ou ES8 é a oitava versão da linguagem. A ultima versão traz novas funções como String padding, que preenche o inicio ou final de uma string e Object.values que  retorna um array de valores das propriedades enumeráveis do objeto.

* 94.Instana  
Fonte:[Instana](https://www.instana.com/)

 Instana monitora perfomace de aplicações automatizadamente, previnindo erros fatais na infraestrutura do software. Traz suporte a nove linguagens, entre elas java, node.js, .net, bem como os principais navegadores de internet, suporta mais de 50 tecnologias.  


* 100.PostCSS  
Fonte:[PostCSS](https://github.com/postcss/postcss)

PostCSS é um framework de javascript baseado no  node.js, com o intuito de de manusear documentos css. O que torna o PostCSS atraente e a vasta quantidade de Plugins, mais de 200.   
  