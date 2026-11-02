```java
import java.util.Scanner;
public class Ejercicio27 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);

        final char letra1, letra2;
        char respuesta1, respuesta2;
        int muertes, heridos;
        heridos = 0;
        
        letra1 = 'A';
        letra2 = 'E';
        
        System.out.println("Dame una letra: ");
        respuesta1 = dato.next().charAt(0);

        System.out.println("Dame otra letra: ");
        respuesta2 = dato.next().charAt(0);
        
        for(muertes = 0; letra1 != respuesta1 && letra2 != respuesta2;){
             
            if (respuesta1 == letra2 || respuesta2 == letra1){ //Si una de las letras esta en un lugar equivocado, se le suma solo a los heridos.
                System.out.println("Una de las letras esta en el lugar equivocado");
                heridos++;
                System.out.println("Heridos: " + heridos);
                respuesta1 = dato.next().charAt(0); 
                respuesta2 = dato.next().charAt(0);
            }
            else{ //Si se equivoca del todo, se le suma un punto a los muertos
                 System.out.println("Es incorrecto, vuelve a intentarlo");
                muertes++;
                System.out.println("Muertes: " + muertes);
                respuesta1 = dato.next().charAt(0); 
                respuesta2 = dato.next().charAt(0);
            }
        }

        if(letra1 == respuesta1 && letra2 == respuesta2){
            System.out.println("Enhorabuena, has acertado!");
        }
        

    }
}
```