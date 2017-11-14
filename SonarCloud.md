#### 1.    Esse projeto possui quantas linhas de código?  
    65729 linhas de código  
  
#### 2.    Quantos “bugs” conhecidos?  
    218   
#### 3.    Há “code smells”?  
    Sim, atualmente 184 code smells ainda se mostram presente no projeto   
#### 4.    Quantos testes fazem parte do projeto?  
    2322 testes de unidade   
#### 5.    Há muito código duplicado? Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.   
    1433, 1.4%, de linhas duplicadas no projeto
    As classes WhileStatementTreeImpl, IfStatementTreeImpl,  DoWhileStatementTreeImpl 
    possuem o mesmo bloco de código duplicado.  
  
    Uma possível solução é a refatoração dos nomes dos métodos que estão duplicados 
    nos blocos. 
#### 6.    Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?  
    BaseTreeVisitor.java 