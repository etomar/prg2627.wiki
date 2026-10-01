```java
import java.util.Scanner;

public class Grados {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un valor en grados centígrados: ");
        int cent = tec.nextInt();

        double rea = cent * 0.8;
        System.out.println("Esa cantidad de grados en reamir es " + rea);

        double faren = (cent * 9 / 5) + 32;
        System.out.println("Esa cantidad en grados farenheit es " + faren);

        double kev = cent + 273.15;
        System.out.println("Esa cantidad de grados en kelvin es " + kev);
    }
}
´´´