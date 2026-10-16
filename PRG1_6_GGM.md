/*Por: Gabriel Guillem Martínez */

import java.util.Scanner;
public class EJ6{
public static void main(String[] args){
    Scanner tec = new Scanner(System.in);
    
System.out.println("Introduce el radio de la esfera: ");
double radio= tec.nextDouble ();

double volumen = (4.0/3.0)*Math.PI*Math.pow(radio,3);
double area= 4.0*Math.PI*Math.pow(radio, 2);

System.out.println("el volumen de la esfera es: "+volumen);
System.out.println("el área de la esfera es: "+area);
tec.close();
    }
}
