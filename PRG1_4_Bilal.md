```Java
import java.util.Scanner;

public class PRG1_4 {
    public static void main (String args[]) {
        float num1, num2, suma, resta, multip, div;

        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un numero: ");
        num1 = tec.nextFloat();

        System.out.println("Dame otro numero: ");
        num2 = tec.nextFloat();

        suma = num1 + num2;
        resta = num1 - num2;
        multip = num1 * num2;
        div = num1 / num2;

        System.out.println("La suma de los numeros: " + suma);
        System.out.println("La resta de los numeros: " + resta);
        System.out.println("El resultado de multiplicar los numeros: " + multip);
        System.out.println("El resultado de dividir los numeros: " + div);

        tec.close();
    }

}
```