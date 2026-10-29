```java

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String palabra;

        System.out.print("Introduce una palabra de 5 caracteres: ");
        palabra = sc.nextLine();

        if (palabra.length() == 5) {
            if (palabra.charAt(0) == palabra.charAt(4) &&
                palabra.charAt(1) == palabra.charAt(3)) {

                System.out.println("La palabra es palíndroma");

            } else {
                System.out.println("La palabra no es palíndroma");
            }
        } else {
            System.out.println("La palabra debe tener 5 caracteres");
        }

        sc.close();
    }
}

```