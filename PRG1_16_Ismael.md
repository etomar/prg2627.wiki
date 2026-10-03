```java

import java.util.Scanner;

public class CosteLlamada {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce la duracion de la llamada en minutos: ");
        int minutos = sc.nextInt();

        int coste;

        if (minutos <= 3) {
            coste = 12;
        } else {
            coste = 12 + (minutos - 3) * 9;
        }

        System.out.println("El coste de la llamada es de " + coste + " centimos.");

        sc.close();
    }
}

```