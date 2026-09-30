```Java
import java.util.Scanner;
public class Sumaymedia {

    public static void main(String args[]) {
        Scanner tec = new Scanner(System.in);

        System.out.println("Dime 4 números.");
        int num1 = tec.nextInt();
        int num2 = tec.nextInt();
        int num3 = tec.nextInt();
        int num4 = tec.nextInt();

        int suma = num1 + num2 + num3 + num4;
        int media = suma / 4;

        System.out.println("La suma de los numeros es "+ suma + "\nLa media es " + media);

        tec.close();
    }
}
```