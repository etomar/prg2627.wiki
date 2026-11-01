``` java
import java.util.Scanner;

public class Ejercicio39 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        System.out.println("Introduce un número");
        int num = lector.nextInt(), resultado = 1;

        for (int i = 1; i <= num; i++) {
            resultado = resultado * i;
            System.out.println(i + " * " + num + " = " + resultado);
        }

        System.out.println("El resultado es: " + resultado);

        lector.close();
    }
}
``