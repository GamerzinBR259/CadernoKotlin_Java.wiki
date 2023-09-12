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