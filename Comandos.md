#### 1.    Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numerada 
        cat -n <nome do arquivo>


#### 2.    Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.
        find *.java -type f | wc -l | sort -rn
        ou
        find /nome/do/diretório/*.java type f | wc -l {} + | sort -rn

#### 3.    Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.
        find *Teste.java -type f | wc-l
        ou
        find /nome/do/diretório/*Teste.java -type f | wc -l

#### 4.    Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.
         grep -e main *.java
         ou
         find /nome/do/diretório/ -type f | grep -e main *.java


