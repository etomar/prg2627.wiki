```Java
import java.util.Scanner;
public class Ejercicio7{
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        char letter;

        System.out.print("Introduce la calificación: ");
        letter = sc.nextLine().charAt(0);

        if (letter == 'I') {
            System.out.println("Insuficiente.");
        } else if (letter == 's') {
            System.out.println("Suficiente.");
        } else if (letter == 'B') {
            System.out.println("Bien.");
        } else if (letter == 'N') {
            System.out.println("Notable.");
        } else if (letter == 'S') {
            System.out.println("Sobresaliente.");
        } else {
            System.out.println("La calificación introducida no es válida.");
        }

        /* switch (letter) {
            case 'I':
                System.out.println("Insuficiente.");
                break;
            case 's':
                System.out.println("Suficiente.");
                break;
            case 'B':
                System.out.println("Bien.");
                break;
            case 'N':
                System.out.println("Notable.");
                break;
            case 'S':
                System.out.println("Sobresaliente.");
                break;
            default:
                System.out.println("La calificación introducida no es válida.");
                break;
        } */

        sc.close();
    }
}
```