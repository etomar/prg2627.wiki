```` java
// Autor: jackson
// Acepta un número entero y muestra por pantalla el número par (mayor) más próximo.

import java.util.Scanner;

public class Eje1_5 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int numero = tec.nextInt();

        String mensaje = (numero % 2 == 0) ? "es par" : "es impar";

        System.out.println( mensaje);

        tec.close();
    }
}
````