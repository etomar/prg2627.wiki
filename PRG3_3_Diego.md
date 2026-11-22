```Java
public class Ejercicio3 {
    private int num;

    public void setNum(int n){ //Numero sin nada
        num = n;
    }
    public int getNum(){
        return num;
    }

    public int getDoble(){ //Doble
        return num * 2;
    }

    public int getTriple(){ //Triple   
        return num * 3;
    }
    
    public int getCuatriple(){ //Cuatriple
        return num * 4;
    }

    //Prints
    public void printDoble(){ 
        System.out.println("El doble del numero introducido es: " + getDoble());
    }
    public void printTriple(){
        System.out.println("El triple del numero introducido es: " + getTriple());
    }
    public void printCuatriple(){
        System.out.println("El cuatriple del numero introducido es: " + getCuatriple());
    }

import java.util.Scanner;
public class Test_ejercicio3 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        Ejercicio3 miNumero = new Ejercicio3();

        int num;

        System.out.print("Dame un numero: ");
        num = dato.nextInt();
        miNumero.setNum(num);

        miNumero.printDoble();
        miNumero.printTriple();
        miNumero.printCuatriple();
    }
}
```