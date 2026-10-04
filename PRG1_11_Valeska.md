```Java
import java.util.Scanner;

public class Ejercicio11 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        double c,r, intereses;
        int t;

        System.out.print("Introduce el capital: ");
        c = sc.nextDouble();

        System.out.print("Introduce el porcentaje de interés: ");
        r = sc.nextDouble();

        System.out.print("Introduce los años: ");
        t = sc.nextInt();

        intereses = c * (r/100) * t;

        System.out.print("Los intereses que se recibirán en " + t + " años son: " + intereses + "€");
    }
}
```