```Java
import java.util.Scanner;
public class ContarDigitos {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int numero, digitos = 0;

        System.out.print("Introduce un número entero (positivo): ");
        numero = sc.nextInt();

        while (numero < 0) {
            System.out.print("Error. Introduce un número no negativo: ");
            numero = sc.nextInt();
        }

        if (numero == 0) {
            digitos = 1;
        } else {
            while (numero > 0) {
                digitos++;
                numero = numero / 10;
            }
        }

        System.out.println("El número tiene " + digitos + " dígitos.");

        sc.close();
    }
}
```