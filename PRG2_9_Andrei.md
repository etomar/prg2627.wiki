```java
import java.util.Scanner;

// Autor: Andrei Anton Veres
// Descripción: Acepta un número entero por teclado, y muestra por pantalla su valor absoluto.
// Fecha: 15/10/2026
public class PRG2_9 {

    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un número: ");
        int num = tec.nextInt();

        // TEMA 2
        if (num < 0) {
            num = num * -1;
            /* num = -num | num *= -1 */
            System.out.println("El valor absoluto es: " + num);
        }

        // TEMA 1
        /*num = (num<0)? -num:num;
    System.out.print(num);*/
    }
}
```