```Java
import java.util.Scanner;
public class EjercicioOcho {
    public static void main(String[] args) {
        int numero, unidades, decenas, centenas, millares, numeroInvertido;
        try (Scanner sc = new Scanner(System.in)) {
            System.out.print("Introduce un número entero de 4 cifras: ");
            numero = sc.nextInt();

            unidades = numero % 10;
            decenas = (numero / 10) % 10;
            centenas = (numero / 100) % 10;
            millares = (numero / 1000) % 10;

            numeroInvertido = (unidades * 1000) + (decenas * 100) + (centenas * 10) + millares;

            System.out.println("El número invertido es: " + numeroInvertido);
        }
    }
}
```