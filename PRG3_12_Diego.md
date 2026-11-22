```java
public class Ejercicio12 {
    private double cantidad_papas;
    private double kg_chocos;

    public void showChocos(){
        System.out.println("Tienes " + kg_chocos + " Kg de chocos" );
    }

    public void showPapas(){
        System.out.println("Tiene " + cantidad_papas + " Kg de papas");
    }

    public int getComensales(){
        int personas;

        cantidad_papas *= 3;
        kg_chocos = (kg_chocos * 3) / 0.5;

        if (cantidad_papas < kg_chocos){ //Las papas no se pueden servir sin chocos y viceversa
            personas = (int)cantidad_papas;
        }
        else{
            personas = (int)kg_chocos;
        }
        return personas;
    }

    public void addPapas(int x){
        cantidad_papas += x;
    }
    public void addChocos(int x){
        kg_chocos += x;
    }


    //Constructores
    Ejercicio12(){
        cantidad_papas = 1;
        kg_chocos = 1;
    } 
    Ejercicio12(double c_p, double kg_c){
        cantidad_papas = c_p;
        kg_chocos = kg_c;
    }
}

import java.util.Scanner;
public class Test_Ejercicio12 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        Ejercicio12 Restaurante;
        double papas, chocos;
    
        System.out.println("Cuantas papas tienes en el almacen?");
        papas = dato.nextDouble();
        System.out.println("Cuantos chocos tienes en el almacen?");
        chocos = dato.nextDouble();
        Restaurante = new Ejercicio12(papas, chocos);

        Restaurante.showPapas();
        Restaurante.showChocos();
        System.out.println("Puedes a tender a " + Restaurante.getComensales() + " clientes");

        System.out.println("Cuantas papas mas quieres añadirle?");
        papas = dato.nextDouble();
        Restaurante.addPapas((int)papas);

        System.out.println("Cuantos chocos mas quieres añadirle?");
        chocos = dato.nextDouble();
        Restaurante.addChocos((int)chocos);

        Restaurante.showPapas();
        Restaurante.showChocos();
        System.out.println("Ahora puedes atender a " + Restaurante.getComensales() + " clientes");
    }
}
```