```java
package Itzel;

public class Satelite {// Class mal escrito
    private double meridiano;
    private double paralelo;// sin punto y coma.
    private double distancia_tierra;

    public Satelite(double m, double p, double d) {// satelite es con mayuscula porque es un constructor
        meridiano = m;
        paralelo = p;
        distancia_tierra = d;
    }

    public Satelite() {
        meridiano = 0;
        paralelo = 0;
        distancia_tierra = 0;
    }

    public void setPosicion(double m, double p, double d) {
        meridiano = m;
        paralelo = p;
        distancia_tierra = d;
    }

    public void printPosicion() {
        System.out.println("El satélite se encuentra en el paralelo " + paralelo + " Meridiano " + meridiano
                + " a una distancia de la tierra de " + distancia_tierra + " Kilómetros");
    }
    public void variaAltura(double desplazamiento){
        distancia_tierra+=desplazamiento;
    }
    public boolean enOrbita(){
        return distancia_tierra>0;
    }
    public void variaPosicion(double variaP, double variaM){
        meridiano+=variaM;
        paralelo +=variaP;
    }

}
class testSatelite{
    public static void main(String[] args) {
        Satelite s = new Satelite(10,20,300);
        
        System.out.println("En orbita: "+s.enOrbita());
        s.variaAltura(-300);
        System.out.println("Tras variar altura(-300) En orbita: "+s.enOrbita());
        s.variaAltura(500);
        s.variaPosicion(5, -3);
        System.out.println("tras variaAltura(500) y variaPosicion(5, -3)");
        s.printPosicion();
        Satelite s2 = new Satelite();
         System.out.println("Satélite por defecto, en órbita: " + s2.enOrbita());
    }
}

