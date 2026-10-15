```Java
import java.util.Scanner;

public class Notas {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        float nota;

        System.out.println("Introduzca una nota entre 0 y 10");
        nota = tec.nextFloat();

        if (nota < 0 || nota > 10) {
            System.out.println("Nota no válida, por favor introduzca una dentro del rango");
        }else if (nota < 5) {
            System.out.println("Insuficiente");
        }else if (nota < 6) {
            System.out.println("Suficiente");
        }else if (nota < 7 ) {
            System.out.println("Bien");
        }else if (nota < 9 ) {
            System.out.println("Notable");
        }else {
            System.out.println("Sobresaliente");
        }

    tec.close();
    }
}
```