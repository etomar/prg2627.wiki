```java
import java.util.Scanner;
public class Ejercicio1 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        
        double a, b, c, x, x1, x2;
        double discriminante;

        System.out.println("Dame los datos para la operacion de segundo grado: ");
        a = dato.nextDouble();
        b = dato.nextDouble();
        c = dato.nextDouble();

        if(a == 0){
            System.out.println("Error. A no puede dar 0");
        }
        else{
            discriminante = Math.pow(b, 2) - (4 * a * c);

            if (discriminante > 0){
                x1 = (-b + Math.sqrt(discriminante))/ (2 * a);
                x2 = (-b - Math.sqrt(discriminante))/ (2 * a);

                System.out.println("Solucion 1 = " + x1);
                System.out.println("Solucion 2 = " + x2);
            }
            else if (discriminante == 0){
                x = -b / (2 * a);

                System.out.println("Solucion unica = " + x);
            }
            else{
                System.out.println("No tiene solucion");
            }
        }
    }
}
```