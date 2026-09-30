```Java
import java.util.Scanner;
public class EjercicioSeis {
    public static void main(String[] args) {
        double radio, area, volumen;

        try (Scanner sc = new Scanner(System.in)) {
            System.out.print("Introduce el radio de la esfera: ");
            radio = sc.nextDouble();
            
            area = 4.0 * Math.PI * Math.pow(radio, 2);

            volumen = (4.0 / 3.0) * Math.PI * Math.pow(radio, 3);

            System.out.println("Área de la esfera: " + area);
            System.out.println("Volumen de la esfera: " + volumen);
        }
    }
}
```