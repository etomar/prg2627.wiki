```Java
import java.util.Scanner;
public class Ejercicio24 {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int n, digitos = 0;

        System.out.print("Introduce un número entero (positivo): ");
        n = sc.nextInt();

        while (n < 0) {
            System.out.print("Error. Introduce un número no negativo: ");
            n = sc.nextInt();
        }

        if (n == 0) {
            digitos = 1;
        } else {
            while (n > 0) {
                digitos++;
                n = n / 10;
            }
        }

        System.out.println("El número tiene " + digitos + " dígitos.");

        sc.close();
    }
}
```