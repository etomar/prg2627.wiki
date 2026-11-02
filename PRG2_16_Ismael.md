```java


import java.util.Scanner;

public class SumaNumeros {

    public static void main(String[] args) {

        Scanner teclado = new Scanner(System.in);

        int numero;
        int suma = 0;

       
        for (int i = 1; i <= 10; i++) {

            System.out.print("Introduce el numero " + i + ": ");
            numero = teclado.nextInt();

            suma = suma + numero;
        }

       
        System.out.println("La suma de los 10 numeros es: " + suma);

        teclado.close();
    }
}

```