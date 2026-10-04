```Java
import java.util.Scanner;
public class EjercicioOnce {
    public static void main(String[] args) {
        double c, r, t, result;
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce el capital: ");
        c = sc.nextDouble();

        System.out.print("Introduce el interés (%): ");
        r = sc.nextDouble();

        System.out.print("Introduce el tiempo: ");
        t = sc.nextDouble();

        result  = c * r * t / 100;

        System.out.println("El interés generado es de: " + result);
        
        sc.close();

    }
}
```