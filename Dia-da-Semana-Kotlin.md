# Dias da Semana em Kotlin
### Primeiro Passo

Primeiro, começamos com uma tag básica para mostrarmos o que se pode fazer:

`  fun main (){`

   `println ("Digite um número de 1 a 7:")`

A seguir criaremos uma variável:

### Criar Variável

Daremos o nome da variável de dia e colocaremos o comando `readLine()!!.toInt()` para tornar a variável para que nós possamos a preencher.

`val dia = readLine()!!.toInt()`

### Criar Variável When

Após fazer a parte anterior, utilizaremos a variável When para testar todos os códigos de uma vez que estão dentro dele

`  val result = when (dia) {`

    1 -> "Domingo"

    2 -> "Segunda"

    3 -> "Terça"

    4 -> "Quarta"

    5 -> "Quinta"

    6 -> "Sexta"

    7 -> "Sábado"`

### Utilizar o comando Else caso nenhum dos números forem válidos

 Caso nenhum dos números colocados sejam correspondentes aos pedidos anteriormente, o comando aparecerá e mdará uma resposta:

`  else -> "Número inválido. Digite um número de 1 a 7."}`

### O comando que mostrará o dia da semana

E por fim, utilizaremos o comando println para mostrar qual número representa qual dia

`println("O Número $dia que você escolheu, representa: $result")`

https://replit.com/@GamerzinBR259/ifelse#main.kt