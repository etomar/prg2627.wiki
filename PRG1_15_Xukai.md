```Java
import java.util.Scanner;
public class EjercicioQuince {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        char character;
        int valDecimal;

        System.out.print("Introduce un carácter: ");
        character = sc.next().charAt(0);

        valDecimal = (int) character;

        System.out.println("Valor decimal: " + valDecimal);
        System.out.printf("Valor hexadecimal: %X\n", valDecimal);

        sc.close();
    }
}
```