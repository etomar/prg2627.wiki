```java
import java.util.Scanner;
public class Ejercicio4 {
    public static void main (String Args []){
        Scanner dato = new Scanner(System.in);

        int nota;

        System.out.println("Escribe la nota de la asignatura: ");
        nota = dato.nextInt();

        switch (nota){
            case 0: case 1: case 2: case 3: case 4:
            System.out.println("Suspenso");
            break;

            case 5:
            System.out.println("Suficiente");
            break;

            case 6:
            System.out.println("Bien");
            break;

            case 7: case 8:
            System.out.println("Notable");
            break;

            case 9: case 10:
            System.out.println("Sobresaliente");
            break;

            default:
            System.out.println("Nota no validad, porfavor intentelo de nuevo");
            break;
        }
    }
}
```