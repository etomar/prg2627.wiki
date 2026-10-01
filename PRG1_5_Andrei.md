```java
// Autor: Andrei Anton Veres
// Aceptar número entero y mostrar por pantalla número par (mayor) más próximo.

import java.util.Scanner;

public class PRG1_5 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int numero = tec.nextInt();

        int res = (numero % 2 == 0) ? numero + 2 : numero + 1;

        System.out.println("El número par mayor más próximo es: " + res);

        tec.close();
    }
}
```