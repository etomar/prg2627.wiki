```java
// Autor: Andrei Anton Veres
// Tomar como dato de entrada la longitud de un radio y calcular longitud de la
// circunferencia, el área del círculo y el volumen de la esfera correspondientes.

// l = 2 * PI * r
// a = PI * r^2
// v = 4/3 * PI * r^3

import java.util.Scanner;

public class PRG1_7 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.print("Introduce la longitud del radio: ");
        double r = tec.nextDouble();

        double longitud = 2 * Math.PI * r;
        double area = Math.PI * Math.pow(r, 2);
        double volumen = (4.0 / 3.0) * Math.PI * Math.pow(r, 3);

        System.out.println("Longitud de la circunferencia: " + longitud);
        System.out.println("Área del círculo: " + area);
        System.out.println("Volumen de la esfera: " + volumen);

        tec.close();
    }
}
tec.close();
    }
}
```