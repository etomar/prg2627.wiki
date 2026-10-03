```java

import java.util.Scanner;

public class CirculoEsfera {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce el radio: ");
        double radio = sc.nextDouble();

        final double PI = Math.PI;

        double longitud = 2 * PI * radio;
        double area = PI * radio * radio;
        double volumen = (4.0 / 3.0) * PI * radio * radio * radio;

        System.out.println("Longitud de la circunferencia: " + longitud);
        System.out.println("Área del círculo: " + area);
        System.out.println("Volumen de la esfera: " + volumen);

        sc.close();
    }
}

```