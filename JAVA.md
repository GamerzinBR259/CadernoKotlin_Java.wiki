## Como criar um "Olá Mundo!" utilizando Java

### Primeiro Passo - Como começar?

Começamos entrando em algum site que possa utilizar o Java, em nosso caso, utilizaremos o dr. Java em nosso tutorial. Logo após termos instalado em nossa máquina, iremos até a barra de pesquisa e pesquisar "Windows PowerShell" e clicar na primeira opção que aparecer, logo após isso, veremos se a máquina tem tudo o que precisa para entrar em funcionamento. Depois de revisarmos com o comando `javac -version`, podemos começar a utilizá-lo.

***

### Segundo Passo - Criando a estrutura em Java

Após revisar tudo e entrar no app instalado, ele já terá como base o principal comando Java, o 'public-class', logo em seguida dessa base, vem o comando Main, e logo após o Main, vem uma chave, logo após ela, vem o seguinte comando  `public static void main(String[] args)`,daí em seguida abre-se mais uma chave, aonde será inserido os comandos, e por fim, o comando fechará com duas chaves, como no exemplo abaixo:

public class Main {

  public static void main(String[] args) {

    System.out.println("Olá Mundo!"); 

  }

}

`Dica Extra :` Para comentar nos comandos Java, se usa //comentário que queira fazer

***

### Terceiro Passo - Utilizando os comandos em Java

 **println**

Já vimos até então sobre onde podemos ter acesso a essa linguagem de programação, e como é a estrutura base do código, mas e os comandos? Veremos isso agora. O JAVA possui diversos comandos, mas veremos os mais simples de se utilizar, como por exemplo println.

* System.out.println()

O println serve como uma linha normal aonde se digita o que você quer que exiba em sua tela, agora vamos ver suas funções.

O println pode ser usada de duas formas, uma que entre os seus parênteses tenha aspas ("") e outra que entre seus parênteses não as tenha (), a diferença é que quando tenha as aspas, qualquer coisa que você escrever dentro delas, seja exibido da mesma forma, já quando não tem as aspas, você pode puxar uma String, como no exemplo abaixo:


public class Main {

  public static void main(String[] args) {

    System.out.println("Olá Mundo!"); 

  }

}

Exibirá "Olá Mundo!"

**String**

String é um tipo de variável para guardar informações sobre algo, entre outras coisas, a seguir teremos o exemplo.

public class Main {

  public static void main(String[] args) {

String nome da variável = informação da variável

}

}

`exemplo:`

public class Main {

  public static void main(String[] args) {

String ola = "Olá Mundo";

}

}