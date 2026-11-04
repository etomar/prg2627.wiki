```java
import java.util.Scanner;
public class Ejercicio61 {
     public static void main(String [] Args){
        Scanner dato = new Scanner(System.in);

        int fila;

        System.out.println("Cuantos asteriscos quieres poner?: ");
        fila = dato.nextInt();

        for(int i = 0; i <= fila; i++){ //Bucle para las filas crecientes 
            for (int j = 0; j < (fila - i); j++){//Bucle para espacios (si "j" es menor que "(fila - i)" segura dando espacios y seguira la siguiente for)
                System.out.print(" ");
            }
            for(int j = 0; j < i; j++){ // Bucle para las columnas 
                System.out.print("*");
            }    
            System.out.println();
        }

        for(int i = fila - 1; i >= 0; i--){ //Bucle para las filas decrecientes
            for (int j = 0; j < (fila - i); j++){//Bucle para espacios
                System.out.print(" ");
            }
            for(int j = 0; j < i; j++){
                System.out.print("*");
            }
            System.out.println();   
        }    
    }
}
```