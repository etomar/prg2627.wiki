```java
//import java.util.Scanner;
public class Ejercicio45 {
    public static void main(String[] args) {
        //Scanner dato = new Scanner(System.in);

        int num, mult;

        /* 
        System.out.println("Dame el numero que quieras multiplicar");
        num = dato.nextInt();
        */

        /* // Version preguntandole al usuario que numero quiere tabla de multiplicar
        for (int i = 0; i <= 10; i++){
                mult = num * i;
                System.out.println(num + " x " + i + " = " + mult);
            }
        */
        
        for(num = 1; num <= 10; num++){
            System.out.println("-------------------------------------");
            for (int i = 0; i <= 10; i++){
                mult = num * i;
                System.out.println(num + " x " + i + " = " + mult);
            }
        }

         System.out.println("-------------------------------------");
    }
}
```