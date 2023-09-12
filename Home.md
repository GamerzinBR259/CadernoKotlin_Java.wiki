# Caderno Kotlin
## Como criar um "Olá Mundo!" utilizando Kotlin

### Primeiro Passo - Como começar?

Começamos entrando em algum site que possa utilizar Kotlin, como o Replit, que utilizaremos hoje como referência em nosso tutorial. Logo após fazer o registro e entrado no site, você irá até a barra de pesquisa e pesquisar "Kotlin" e clicar na primeira opção que aparecer, logo após isso, você irá dar o nome ao arquivo e criá-lo após isso.

***

### Segundo Passo - Criando a estrutura em Kotlin

Após criar o arquivo e ter entrado nele pelo site, ele já terá como base o principal comando Kotlin, o 'Function', usado de forma abreviada como 'fun', logo em seguida da tag fun, vem o comando main, e logo após o main, vem dois parênteses, um abrindo e outro fechando, lembrando que a partir da versão 1.3, não precisa colocar algum comando dentro desses parênteses, logo após os parênteses, você irá abrir uma chave, aonde será inserido os comandos, como no exemplo abaixo:

> fun main () { } 

Essa é a base da estrutura do código, com ela poderemos fazer muitos comandos diferentes entre si, cada um com sua função.

`Dica Extra :` Para comentar nos comandos Kotlin, se usa //comentário que queira fazer

***

### Terceiro Passo - Utilizando os comandos em Kotlin

 **println e print**

Já vimos até então sobre onde podemos ter acesso a essa linguagem de programação, e como é a estrutura base do código, mas e os comandos? Veremos isso agora. O Kotlin possui diversos comandos, mas veremos os mais simples de se utilizar, como por exemplo o println e o print.

* println()
* print()

O println e o print servem como uma linha normal aonde se digita o que você quer que exiba em sua tela, mas, qual é a diferença entre os dois códigos? Simples, o println serve para quebrar a linha após ela ter se concluído, ou seja, o próximo comando de exibição será na linha abaixo, já o print, após ser concluído, o próximo comando de exibição aparecerá na mesma linha. Como você já sabe a diferença entre os dois, agora vamos ver suas funções.

O println e o print podem ser usadas de duas formas, uma que entre os seus parênteses tenha aspas ("") e outra que entre seus parênteses não as tenha (), a diferença é que quando tenha as aspas, qualquer coisa que você escrever dentro delas, seja exibido da mesma forma, já quando não tem as aspas, ela serve como uma calculadora por exemplo, aonde se você colocar uma conta por exemplo (2+4) apareça o resultado dessa soma. siga o exemplo:


`fun main ()` {

     println("6+4")

}

Exibirá 6+4

`fun main ()` {

   println(6+4)

}

exibirá 10

**var e val**

var e val são dois tipos de variavéis para guardar informações sobre algo, sendo var para mensagens e val para valores, a seguir teremos o exemplo.

`fun main ()` {

var nome da variável = informação da variável

}

exemplo:

`fun main ()` {

var opa = Eai galera

}

# Calculadora Kotlin

fun main() {

 println("Olá Mundo!");//Imprime Olá Mundo na tela

var nome:String;
  
nome = "Victor";
 
println(nome);
  
 **//Solicitar ao usuário que insira o valor de numero1**

    print("Digite o valor de numero1: ");


_Aqui deixaremos que o numero para soma seja mudado `var numero1 = readLine()?.toIntOrNull() ?: 0 println(numero1)`_

    var numero1 = readLine()?.toIntOrNull() ?: 0
    println(numero1)

 **// Solicitar ao usuário que insira o valor de numero2**

    print("Digite o valor de numero2: ");

_Aqui vamos deixar que o numero para soma seja mudado `var numero2 = readLine()?.toIntOrNull() ?: 0 println(numero2)`_

    var numero2 = readLine()?.toIntOrNull() ?: 0
    println(numero2);


**Após as duas caixas serem preenchidas, vamos somar o conteúdo da primeira com a segunda caixa.**

    var resultado: Int
    resultado = numero1 + numero2
    println(resultado)

**E por fim, teremos nossa resposta utilizando a linguagem Kotlin.**

  //println("A soma do n1 + n2 é: " + resultado);

}

https://replit.com/@GamerzinBR259/Kotlin3#main.kt