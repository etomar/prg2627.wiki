```java
import java.util.Scanner;
public class Ejercicio25 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int num1, contador, par_max, impar_min;
        num1 = 0;
        //contador = 0;
        par_max = -9999;
        impar_min = 9999;

        System.out.println("Dame 10 numeros: ");

    /*  // Primer intento
        while (contador < 10) {
            num1 = dato.nextInt();
            contador++;
            if (num1 % 2 == 0){
                System.out.println("Es par");
            }
            else{
                System.out.println("Es impar");
            }
        }
    */
    /* //Version completa con While
        while (contador < 10) {
                    num1 = dato.nextInt();
                    contador++;

                    if (num1 % 2 > 0){
                        System.out.println("Es impar");

                        if (num1 < impar_min){
                            impar_min = num1;
                        }
                    }
                      else{
                            System.out.println("Es par");
                            
                            if (num1 > par_max){
                            par_max = num1;
                            }
                        }
                }
        */
            for (contador = 0; contador < 10; contador++) {
                        num1 = dato.nextInt();

                        if (num1 % 2 > 0){
                            System.out.println("Es impar");

                            if (num1 < impar_min){
                                impar_min = num1;
                            }
                        }
                        else{
                                System.out.println("Es par");
                                
                                if (num1 > par_max){
                                par_max = num1;
                                }
                            }
                    }

        
        System.out.println("El numero mas mayor es " + par_max + " es el menor es " + impar_min);

    }
}
```