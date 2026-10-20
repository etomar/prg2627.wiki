```Java
import java.util.Scanner;

public class Palíndromo {
    public static void main(String[] args) {
      
        Scanner tec = new Scanner(System.in);

        String palabra;

        System.out.println("Introduce una palabra de 5 caracteres: ");
        palabra = tec.nextLine();

        if (palabra.length() != 5) {
            System.out.println("La palabra debe tener exactamente 5 caracteres.");
        } else if (palabra.charAt(0) == palabra.charAt(4) &&
                   palabra.charAt(1) == palabra.charAt(3)) {
            System.out.println("Es palíndroma.");
        } else {
            System.out.println("No es palíndroma.");
        }

        tec.close();
    }
}

```