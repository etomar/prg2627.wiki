```java


import java.util.Scanner;

public class PRG2_20_Ismael {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce la base: ");
        int base = teclado.nextInt();

        System.out.print("Introduce el exponente: ");
        int exponente = teclado.nextInt();

        int resultado = 1;

        if (exponente < 0) {
            System.out.println("El exponente debe ser positivo o cero.");
        } else {
            for (int i = 0; i < exponente; i++) {
                resultado *= base;
            }

            System.out.println("El resultado de la potencia es: " + resultado);
        }

        teclado.close();
    }
}

```