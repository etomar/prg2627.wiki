```Java
import java.util.Scanner;

public class Ejercicio7 {
    public static void main (String[] args){

        Scanner sc = new Scanner(System.in);
        
        char letter;

        System.out.print("Introduce la inicial de la calificación: ");
        letter = sc.nextLine().charAt(0);

        if (letter == 'I'){
            System.out.print("Insuficiente.");
        } else if (letter == 's') {
            System.out.print("Suficiente.");    
        } else if (letter == 'B') {
            System.out.print("Bien.");
        } else if (letter == 'N') {
            System.out.print("Notable.");
        } else if (letter == 'S') {
            System.out.print("Sobresaliente.");
        } else {
            System.out.print("Calificación incorrecta.");
        }
    }
}
```