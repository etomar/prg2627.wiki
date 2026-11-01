```Java

import java.util.Scanner;

public class Ejercicio34 {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int a, b, c, d;

        System.out.print("Introduce A: ");
        a = sc.nextInt();

        System.out.print("Introduce B: ");
        b = sc.nextInt();

        System.out.print("Introduce C: ");
        c = sc.nextInt();

        System.out.print("Introduce D: ");
        d = sc.nextInt();

        if (a == b) {
            if (a == c) {
                if (a == d) {
                    System.out.println("Los cuatro números son iguales.");
                } else {
                    System.out.println("A, B y C son iguales.");
                }
            } else if (a == d) {
                System.out.println("A, B y D son iguales.");
            } else if (c == d) {
                System.out.println("A y B son iguales. C y D son iguales.");
            } else {
                System.out.println("A y B son iguales.");
            }
        } else if (a == c) {
            if (a == d) {
                System.out.println("A, C y D son iguales.");
            } else if (b == d) {
                System.out.println("A y C son iguales. B y D son iguales.");
            } else {
                System.out.println("A y C son iguales.");
            }
        } else if (a == d) {
            if (b == c) {
                System.out.println("A y D son iguales. B y C son iguales.");
            } else {
                System.out.println("A y D son iguales.");
            }
        } else {
            if (b == c) {
                if (b == d) {
                    System.out.println("B, C y D son iguales.");
                } else {
                    System.out.println("B y C son iguales.");
                }
            } else if (b == d) {
                System.out.println("B y D son iguales.");
            } else if (c == d) {
                System.out.println("C y D son iguales.");
            } else {
                System.out.println("Los cuatro números son diferentes.");
            }
        }

        sc.close();
    }
}
```