```Java
//Autor MarcosH

import java.util.Scanner;

public class Esfera {
    public static void main(String[] args) {
       
        double r, volumen, area;

        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce el radio de la esfera: ");
        r = teclado.nextDouble();

        volumen = (4.0 / 3.0) * Math.PI * r * r * r;
        area = 4 * Math.PI * r * r;

        System.out.println("El volumen de la esfera es: " + volumen);
        System.out.println("El área de la esfera es: " + area);

        teclado.close();
    }
}
```