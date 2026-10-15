```Java
import java.util.Scanner;

public class RelacionesIgualdad {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        int num1, num2, num3;

        System.out.println("Dame el primer número");
        num1 = tec.nextInt();

        System.out.println("Dame el segundo número");
        num2 = tec.nextInt();

        System.out.println("Dame el tercer número");
        num3 = tec.nextInt();

        if (num1 > num2) {
            System.out.println("El " + num1 + " es mayor que " + num2);
        }else if (num1 < num2) {
            System.out.println("El " + num1 + " es menor que " + num2);
        }else {
            System.out.println("El " + num1 + " es igual que " + num2);
        }

        if (num2 > num3) {
            System.out.println("El " + num2 + " es mayor que " + num3);
        }else if (num2 < num3) {
            System.out.println("El " + num2 + " es menor que " + num3);
        }else {
            System.out.println("El " + num2 + " es igual que " + num3);
        }
         if (num3 > num1) {
            System.out.println("El " + num3 + " es mayor que " + num1);
        }else if (num3 < num1) {
            System.out.println("El " + num3 + " es menor que " + num1);
        }else {
            System.out.println("El " + num3 + " es igual que " + num1);
        }

    tec.close();
    }
}
```