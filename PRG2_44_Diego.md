```java
import java.util.Scanner;
public class Ejercicio44 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        
        int num1, num2, div1, div2;
        div1 = 0;
        div2 = 0;

        System.out.println("Dame un numero:");
        num1 = dato.nextInt();
        System.out.println("Dame otro numero:");
        num2 = dato.nextInt();

        for(int i = 1; i < num1; i++){
            if (num1 % i == 0){ //obtiene la suma de todos los divisores del primer numero
                div1 += i;
            }
        }

        for (int i = 1; i < num2; i++){ //obtiene la suma de todos los divisores del segundo numero
            if (num2 % i == 0){
                div2 += i;
            }
        }

        if (div1 == num2 && div2 == num1){
            System.out.println("Estos numeros son amigos");
        }
        else{
            System.out.println("Estos numeros no son amigos");
        }

    }
}
```