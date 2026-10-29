```java
import java.util.Scanner;
public class Ejercicio38 {
    public static void main(String[] args) {
        Scanner dato = new Scanner (System.in);
        
        int num, max, contador;
        max = 0;
        contador = 0;
        boolean negativo = false;

        System.out.println("Dame numeros (0 = terminar): ");
            num = dato.nextInt();
        
        if (num != 0) { 
            max = num;
            negativo = false;
        }

        while (num != 0){ //Mientras el numero no sea 0, el programa sigue pidiendo numeros

            if(num > max){ //Si num llega a ser mayor que el anterior numero introducido, el max sera el nuevo numero
                max = num; 
            }


            System.out.println("Dame otro numero (0 = terminar):");
            num = dato.nextInt();
        }

        if (!negativo){ //Si negativo sigue siendo falso, dara el resultado
            System.out.println("Fin del programa, el numero mayor es: " + max);
        }
        else{ //Si negativo es verdadero, da un mensaje de error
            System.out.println("Error, el numero es negativo");
        }
    }
}
```