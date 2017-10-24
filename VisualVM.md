VisualVM é uma ferramenta que permite visualizar, com detalhes, a performance de uma aplicação Java enquanto ela é executada na JVM. As aplicações visualizadas podem ser tanto locais como remotas.

A aplicação escolhida para o uso da ferramenta foi a IDE Eclipse

Ao iniciar a ferramenta a aba de aplicações é exibida  

![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm1.png)  

Em local todas as aplicações sendo executadas na JVM são exibidas onde o PID é o ID do processo da aplicação, expandindo uma aplicação é possivel ver o relatorio de Thread Dump, Heap Dump e Snapshot  

![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm2.png)


A conexão com aplicações remotas é selecionando Remote e preenchendo os dados na seguinte janela    

![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm3.png)  
  
---  

Overview da aplicação no VisualVM     
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm4.png)  

--- 


Todas as capturas de tela abaixo foram obtidas apos a execução do comando maven clean no eclipse  
    
---  
#### Monitor
Na aba Monitor 4 gráficos são exibidos  

Grafico de uso da CPU  

![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm5.png)  

Gráfico de Heap  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm6-1.png)  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm6-2.png)  
O gráfico de heap mostra o tamanho e quanto do mesmo esta em uso  
  
Gráfico de Classes  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm7.png)  
O gráfico de classes mostra o numero de classes utilizadas e quantas estão sendo compartilhadas  

Gráfico de Threads  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm8.png)  
O gráfico de Threads mostra a quantidade de threads vivas bem como a de daemon threads  
  
---  
  
#### Threads  

As threads são visualizadas em mais detalhes na aba threads  
![](https://github.com/LucasFerreiraRodrigue/ls2017/blob/master/Imagens/VisualVM/visualvm9.png)  
  

  
