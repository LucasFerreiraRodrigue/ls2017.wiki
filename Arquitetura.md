JArchitect é uma ferramenta que simplifica o gerenciamento de código Java. Arquitetos e desenvolvedores podem analisar o código pela sua estrutura, regras de design, revisões de código bem como comparar diferentes versões do código. A ferramenta faz integração com outras ferramentas de analise estática como PMD, Checkstyle e FindBugs,alem do uso da Tecnologia Code Query Linq, CQLinq, que detecta por padrão mais de 120 praticas ruins como dependência, implementações complexas, nomenclatura, problemas estruturais, entre outros, as regras podem ser editadas ou criadas. A ferramenta executa a analise por meio de código fonte ou bytecode, porem o código fonte é exigido em algumas métricas. Suporta atualmente Java e qualquer linguagem que faz uso da JVM e gera bytecode




O projeto escolhido para uso da ferramenta: https://github.com/LucasFerreiraRodrigue/travisci_exemplo


A analise do projeto foi feita atraves da opção   
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/Aula%20Arquitetura/arq1.png)  
que exige o arquivo .project  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/Aula%20Arquitetura/arq2.png)  

Apos analise do código, a ferramenta exibe um dashboard  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/Aula%20Arquitetura/arq4.png)  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/Aula%20Arquitetura/arq5.png)  
  
  

Diagrama de dependência do projeto o qual pode ser exibido no ponto de vista de pacotes e classes  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/Aula%20Arquitetura/DependencyGraphSnapshot.png)  

Matriz de dependência do projeto o qual pode ser exibido no ponto de vista de pacotes e classes  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/Aula%20Arquitetura/DependencyMatrixSnapshot.png)  

Visualização das métricas do projeto por meio de um treemap, onde os retângulos representam uma hierarquia, um projeto possui pacotes, pacotes possuem tipos, tipos possuem métodos e campos. As cores fazem referencias à mas praticas detectadas pelas regras do CQlinq  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/Aula%20Arquitetura/arq3.png)