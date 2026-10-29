```Java
import java.util.Scanner;

public class Ejercicio48 {
    public static void main(String[] args) {
        
        Scanner tec = new Scanner(System.in);

        String frase;

        int i, contador = 0;

        char letra;

        System.out.println("Introduce una oración");
        frase = tec.nextLine();

        for (i = 0; i < frase.length(); i++){
            letra = frase.charAt(i);

             if (letra == 'a' || letra == 'A' ||
                letra == 'e' || letra == 'E' ||
                letra == 'i' || letra == 'I' ||
                letra == 'o' || letra == 'O' ||
                letra == 'u' || letra == 'U')

                contador++;
        }

        System.out.println("El número de vocales es: " + contador);

        tec.close();
    }
}
```