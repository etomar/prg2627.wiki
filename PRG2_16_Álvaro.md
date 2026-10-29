```java
import java.util.Scanner;
public class Ejercicio16{
    public static void main(String[]args){
        Scanner tec = new Scanner(System.in);

int suma = 0;

for (int cont = 1 ; cont <= 10 ; cont++){

    System.out.println("Número:");
    int num1 = tec.nextInt();

    suma = suma + num1;

}

System.out.println("La suma de todos es " + suma);

    }
}
```