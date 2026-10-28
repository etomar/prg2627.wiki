```java

import java.util.Scanner;

public class PRG2_101_Ismael {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce el primer número: ");
        double numero1 = teclado.nextDouble();
        System.out.print("Introduce el segundo número: ");
        double numero2 = teclado.nextDouble();
        System.out.print("Introduce el tercer número: ");
        double numero3 = teclado.nextDouble();
        System.out.print("Introduce el cuarto número: ");
        double numero4 = teclado.nextDouble();

        double mayor = Math.max(Math.max(numero1, numero2), Math.max(numero3, numero4));
        System.out.println("El mayor es: " + mayor);

        teclado.close();
    }
}

```