```Java
import java.util.Scanner;

public class Leer3_Mayor {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        int n1, n2, n3;

        System.out.println("Introduce el primer número");
        n1 = tec.nextInt();

        System.out.println("Introduce el segundo número");
        n2 = tec.nextInt();

        System.out.println("Introduce el tercer valor");
        n3 = tec.nextInt();

        if (n1 > n2 && n1 > n3) {
            System.out.println("El mayor es " + n1);
        } else if (n2 > n1 && n2 > n3) {
            System.out.println("El mayor número es: " + n2);
        } else {
            System.out.println("El mayor es " + n3);
        }

    tec.close();
    }
}
```