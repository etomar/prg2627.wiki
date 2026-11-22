```Java
public class Ejercicio5 {
    private double meridiano;
    private double paralelo;
    private double distancia_tierra;

    //Constructores
    Ejercicio5(){
        meridiano = 1;
        paralelo = 1;
        distancia_tierra = 1;
    }
    Ejercicio5(double me, double pa, double dis){
        meridiano = me;
        paralelo = pa;
        distancia_tierra = dis;
    }

    //Metodos
    public void setPosition(double me, double pa, double dis){
        meridiano = me;
        paralelo = pa;
        distancia_tierra = dis;
    }
    public void variaAltura(double desplazamiento){
        distancia_tierra += desplazamiento;
    }
    public boolean enOrbita(){
        boolean orbita = (distancia_tierra > 0);
        return orbita;
    }
    public void variaPosicion(double variam, double variap){
        meridiano += variam;
        paralelo += variap;
    }
    public void printPosicion(){
        System.out.println("El satélite se encuentra en el paralelo " + paralelo
        + " Meridiano "+ meridiano +" a una distancia de la tierra de "+
        distancia_tierra +" Kilómetros");
    }
}

import java.util.Scanner;
public class Test_Ejercicio5 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        Ejercicio5 Satelite = new Ejercicio5();

        int opcion; 
        double paralelo, meridiano, distancia;
        
        do{
            System.out.println("1. Establecer posicion");
            System.out.println("2. Mostrar posicion");
            System.out.println("3. Cambiar posicion");
            System.out.println("4. Comprobar si el satelite esta en orbita");
            System.out.println("5. Cambiar distancia");
            System.out.println("0. Establecer posicion");
            System.out.println("----------------------------------------------");
            opcion = dato.nextInt();
            
            switch(opcion){
                case 1:
                    System.out.print("Meridiano: ");
                    meridiano = dato.nextDouble();
                    System.out.print("Paralelo: ");
                    paralelo = dato.nextDouble();
                    System.out.print("Distancia: ");
                    distancia = dato.nextDouble();
                    Satelite.setPosition(meridiano, paralelo, distancia);
                break;
                case 2:
                    Satelite.printPosicion();
                break;
                case 3:
                    System.out.print("Cuanto quieres mover el meridiano: ");
                    meridiano = dato.nextDouble();
                    System.out.print("Cuanto quieres mover el paralelo: ");
                    paralelo = dato.nextDouble();
                    Satelite.variaPosicion(meridiano, paralelo);
                break;
                case 4:
                    System.out.println("Esta en orbita?: " + Satelite.enOrbita());
                break;
                case 5:
                    System.out.print("Cuanto quieres mover la distancia: ");
                    distancia = dato.nextDouble();
                    Satelite.variaAltura(distancia); 
                break;
            }
        }while(opcion != 0);
    }
}
```