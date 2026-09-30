```Java
import java.util.Scanner;
public class EjercicioSiete {
    public static void main(String[] args) {
        double radio, circunferencia, area, volumen;
        try (Scanner sc = new Scanner(System.in)) {
            System.out.print("Introduce la longitud del radio: ");
            radio = sc.nextDouble();

            circunferencia = 2 * Math.PI * radio;

            area = Math.PI * Math.pow(radio, 2);

            volumen = (4.0/3.0) * Math.PI * Math.pow(radio, 3);

            System.out.println("Circunferencia: " + circunferencia);
            System.out.println("Área: " + area);
            System.out.println("Volumen: " + volumen);
        }
    }
}
```