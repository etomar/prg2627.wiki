```Java
import java.util.Scanner;
public class Ejercicio48 {
    public static void main(String[] args) {
    
        Scanner sc = new Scanner(System.in);
        String phrase;
        int i, counter = 0;
        char c;

        System.out.print("Introduce una frase: ");
        phrase = sc.nextLine();

        for (i = 0 ; i < phrase.length() ; i++) {

            c = Character.toLowerCase(phrase.charAt(i));

            if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
                counter++;
            }
        }

        System.out.println("Número de vocales " + counter);

        sc.close();

    }   
}
```