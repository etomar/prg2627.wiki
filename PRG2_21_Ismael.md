```java


import java.util.Scanner;

public class PRG2_21_Ismael {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce el dividendo: ");
        int dividendo = teclado.nextInt();

        System.out.print("Introduce el divisor: ");
        int divisor = teclado.nextInt();

        if (divisor == 0) {
            System.out.println("Error: no se puede dividir entre cero.");
        } else {
            int a = Math.abs(dividendo);
            int b = Math.abs(divisor);
            int cociente = 0;

            while (a >= b) {
                a -= b;
                cociente++;
            }


            if ((dividendo < 0 && divisor > 0) ||
                (dividendo > 0 && divisor < 0)) {
                cociente = -cociente;
            }

            System.out.println("El cociente es: " + cociente);
            System.out.println("El resto es: " +
                (dividendo < 0 ? -a : a));
        }

        teclado.close();
    }
}

```