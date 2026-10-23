CON WHILE

```java
import java.util.Scanner;
public class Ejercicio25 {
    public static void main (String[] args){
    Scanner tec = new Scanner(System.in);

        int cuenta = 0;
        int num1 = 0;
        int maxPar = -2147483648;
        int minImpar = 2147483647;

        while(cuenta<10){

            System.out.println("Dame un número");
            num1 = tec.nextInt();
            cuenta++;

            if(num1 % 2 != 0){

                System.out.println("Es impar");
                
                if(num1 < minImpar){

                    minImpar = num1;

                }

            }
            else{

                System.out.println("Es par");

                if(num1 > maxPar){

                    maxPar = num1;

                }

            }
            
        }

        System.out.println("El número par mayor es " + maxPar + " y el impar mínimo es " + minImpar);


    }
}
```

CON FOR

```java
import java.util.Scanner;
public class Ejercicio25conFor {
    public static void main (String[] args){
    Scanner tec = new Scanner(System.in);

        int cuenta = 0;
        int num1 = 0;
        int maxPar = -2147483648;
        int minImpar = 2147483647;

        for(cuenta = 0; cuenta = 10; cuenta++){

            System.out.println("Dame un número");
            num1 = tec.nextInt();

            if(num1 % 2 != 0){

                System.out.println("Es impar");
                
                if(num1 < minImpar){

                    minImpar = num1;

                }

            }
            else{

                System.out.println("Es par");

                if(num1 > maxPar){

                    maxPar = num1;

                }

            }
            
        }

        System.out.println("El número par mayor es " + maxPar + " y el impar mínimo es " + minImpar);


    }
}
```