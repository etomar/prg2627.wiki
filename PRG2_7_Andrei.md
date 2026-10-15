```java
import java.util.Scanner;
// Autor: Andrei Anton Veres
// Descripción: Acepta un carácter inicial de una calificación (I, s, B, N, S) y 
// muestra el mensaje alfabético de la nota correspondiente (Insuficiente, suficiente, Bien, ...).
// Fecha: 15/10/2026

public class PRG2_7 {

    // CON SWITCH
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        System.out.println("Dame una calificación (I, s, B, N, S): ");
        char nota = tec.next().charAt(0);

        switch (nota) {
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
                System.out.println("No es válido.");
                break;
        }
        tec.close();
    }
}
```