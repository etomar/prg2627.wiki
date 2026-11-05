```java


import java.util.Scanner;

public class PRG2_19_Ismael {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce el primer numero entero: ");
        int num1 = teclado.nextInt();

        System.out.print("Introduce el segundo numero entero: ");
        int num2 = teclado.nextInt();

        int resultado = 0;

        int a = Math.abs(num1);
        int b = Math.abs(num2);

        int menor = Math.min(a, b);
        int mayor = Math.max(a, b);

        for (int i = 0; i < menor; i++) {
            resultado += mayor;
        }

        if ((num1 < 0 && num2 > 0) || (num1 > 0 && num2 < 0)) {
            resultado = -resultado;
        }

        System.out.println("El resultado de la multiplicacion es: " + resultado);

        teclado.close();
    }
}

```