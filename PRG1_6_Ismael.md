```java

import java.util.Scanner;

public class Esfera {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce el radio de la esfera: ");
        double radio = sc.nextDouble();

        
        double volumen = (4.0 / 3.0) * Math.PI * Math.pow(radio, 3);

        
        double area = 4 * Math.PI * Math.pow(radio, 2);

        System.out.printf("Volumen de la esfera: %.4f%n", volumen);
        System.out.printf("Área de la superficie: %.4f%n", area);

        sc.close();
    }
}

```