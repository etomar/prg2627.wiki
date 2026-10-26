```Java
import java.util.Scanner;
public class Ejercicio29 {
    public static void main(String[] args) {
        Scanner dato = new Scanner (System.in);

        int dia, negativa;
        double temp, media;
        final int NUM_TEMP;
        media = 0;
        NUM_TEMP = 5;
        negativa = 0;

        for(dia = 1; dia <= 10; dia++){
            System.out.println("Temperaturas del dia " + dia);
            
            for(int i = 0; i <= NUM_TEMP; i++){
                System.out.println("Introduce las temperatura del dia, porfavor:");
                temp = dato.nextDouble();
                media += temp; //Significa "Media = Media + Temp"
            }

            media = media / NUM_TEMP;
            System.out.println("La media de temperatura es: " + media);

            if(media < 0){
                negativa++;
            }

        }
        System.out.println("El numero de dias con temperaturas negativas es: " + negativa);
    }
}
```