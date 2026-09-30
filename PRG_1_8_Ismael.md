```java

import java.util.Scanner;

public class InvertirNumero {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce un número entero de 4 cifras: ");
        int numero = sc.nextInt();

        int mil = numero / 1000;
        int centena = (numero / 100) % 10;
        int decena = (numero / 10) % 10;
        int unidad = numero % 10;

        int invertido = unidad * 1000 + decena * 100 + centena * 10 + mil;

        System.out.println("Número invertido: " + invertido);

        sc.close();
    }
}

```