``` java
import java.util.Scanner;

public class Ejercicio10 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);
        int contador = 0, num, numAnt, max = 0;

        while (contador < 4) {
            num = lector.nextInt();
            if (num > max) {
                max = num;
            }
            numAnt = num;
            contador++;
        }

        System.out.println("El número mayor es: " + max);

        lector.close();
    }
}

``