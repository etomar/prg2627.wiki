```java


import java.util.Scanner;

public class PRG2_18_Ismael {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        int num1, num2, resultado = 0;

        System.out.print("Introduce el primer número entero: ");
        num1 = teclado.nextInt();

        System.out.print("Introduce el segundo número entero: ");
        num2 = teclado.nextInt();

        for (int i = 0; i < Math.abs(num2); i++) {
            resultado += num1;
        }

        if (num2 < 0) {
            resultado = -resultado;
        }

        System.out.println("El resultado de la multiplicación es: " + resultado);

        teclado.close();
    }
}

```