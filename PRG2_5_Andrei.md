```java

import java.util.Scanner;

// Autor: Andrei Anton Veres
// Descripción: Aloritmo que lee tres números cualesquiera y nos indica todas sus relaciones de igualdad.
// Fecha: 14/10/2026
public class PRG2_5 {

    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.print("Dame el primer número: ");
        int num1 = tec.nextInt();

        System.out.print("Dame el segundo número: ");
        int num2 = tec.nextInt();

        System.out.print("Dame el tercer número: ");
        int num3 = tec.nextInt();

        if (num1 > num2) {
            System.out.println(num1 + " es mayor que " + num2);
        }
        if (num1 < num2) {
            System.out.println(num1 + " es menor que " + num2);
        }
        if (num1 == num2) {
            System.out.println(num1 + " es igual que " + num2);
        }

    }
}
```