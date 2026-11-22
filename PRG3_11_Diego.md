```java
public class Ejercicio11 {
    private double cantidad_papas;
    private double kg_chocos;

    //Setters (Comentados ya que los use para probar, el constructor ya hace el trabajo de estos 2)
   /* public void setCantidadPapas(double c_p){
        cantidad_papas = c_p;
    }
    public void setKgChocos(double kg_c){
        kg_chocos = kg_c;
    } */

    public int atenderPersonas(){
        int personas;

        cantidad_papas *= 3;
        kg_chocos = (kg_chocos * 0.5) / 3;

        if (cantidad_papas < kg_chocos){ //Las papas no se pueden servir sin chocos y viceversa
            personas = (int)cantidad_papas;
        }
        else{
            personas = (int)kg_chocos;
        }
        return personas;
    }

    //Constructores
    Ejercicio11(){
        cantidad_papas = 1;
        kg_chocos = 1;
    } 
    Ejercicio11(double c_p, double kg_c){
        cantidad_papas = c_p;
        kg_chocos = kg_c;
    }
}

import java.util.Scanner;
public class Test_Ejercicio11 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        Ejercicio11 Restaurante;
        double papas, chocos;
    
        System.out.println("Cuantas papas tienes en el almacen?");
        papas = dato.nextDouble();
        System.out.println("Cuantos chocos tienes en el almacen?");
        chocos = dato.nextDouble();
        Restaurante = new Ejercicio11(papas, chocos);

        System.out.println("Puedes a tender a " + Restaurante.atenderPersonas() + " clientes");
    }
}
```