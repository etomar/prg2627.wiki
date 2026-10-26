```Java
import java.util.Scanner;

public class Ejercicio30 {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        int numero;
        boolean primo = true;

        System.out.print("Introduce un número entero: ");
        numero = tec.nextInt();

        if (numero < 2) {
            primo = false;
        } else {
            for (int i = 2; i < numero; i++) {

                if (numero % i == 0) {
                    primo = false;
                    break; //Este break juraría que no es necesario, pero haría la comprobación entera en vez de detenerse una vez llegue a este punto y lo supere
                }
            }
        }

        if (primo) {
            System.out.println("El número " + numero + " es primo.");
        } else {
            System.out.println("El número " + numero + " no es primo.");
        }

        tec.close();
    }
}
```