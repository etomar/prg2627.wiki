```java
// Autor: Itzel
// Acepta un número entero y muestra por pantalla el número par (mayor) más próximo.

import java.util.Scanner;

public class PRG1_5 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int numero = tec.nextInt();

        int resultado = (numero % 2 == 0) ? numero + 2 : numero + 1;

        System.out.println("El número par mayor más próximo es: " + resultado);

        tec.close();
    }
}