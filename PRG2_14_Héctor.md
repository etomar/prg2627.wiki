``` java
import java.util.Scanner;

public class Ejercicio14 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        System.out.println("Introduce una palabra de 5 carácteres para ver si es palíndroma");
        String palabra = lector.next(".{5}").toLowerCase().trim();
        String palabraReverse = new StringBuilder(palabra).reverse().toString().toLowerCase().trim();
        
        if (palabra.equals(palabraReverse)) {
            System.out.println(palabra + " es una palabra palíndroma");
        } else {
            System.out.println(palabra + " no es una palabra palíndroma");
        }

        lector.close();
    }
}

``