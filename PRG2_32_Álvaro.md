```java
import java.util.Scanner;
public class Ejercicio32{
    public static void main(String[]args){
        Scanner tec = new Scanner(System.in);

System.out.println("Primer número:");
int num1 = tec.nextInt();

System.out.println("Segundo número:");
int num2 = tec.nextInt();

System.out.println("Tercer número:");
int num3 = tec.nextInt();

if (num1 != num2 && num1 != num3 && num3 != num2){

    if (num1 < num2 && num1 < num3){

        System.out.println("El número " + num1 + " es el menor");

    }
    else if (num2 < num1 && num2 < num3){

        System.out.println("El número " + num2 + " es el menor");

    }
    else{

        System.out.println("El número " + num3 + " es el menor");

    }

}
else{

System.out.println("Uno de los números coincide con otro, repite");

}

    }
}
```