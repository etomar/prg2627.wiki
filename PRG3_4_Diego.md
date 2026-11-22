```java
public class Ejercicio4 {
    private int valor;

    //Constructores
    public Ejercicio4(){
        valor = 0;
    }
    public Ejercicio4(int v){
        valor = v;
    }
    
    //Metodos
    public void Aniade(int a){
        valor += a; 
    }
    public void Resta(int a){
        valor -= a;
    }

    public int getValor(){
        return valor;
    }
    public int getDoble(){
        return valor * 2;
    }
    public int getTriple(){
        return valor * 3;
    }

    public void setNum(int n){
        valor = n;
    }
}

public class Test_Ejercicio4 {
    public static void main(String[] args) {
        Ejercicio4 Numero = new Ejercicio4(10);

        System.out.println("El valor original es: " + Numero.getValor());
        System.out.println("El doble es: " + Numero.getDoble());
        System.out.println("El triple es: " + Numero.getTriple());
        
        Numero.setNum(50);
        System.out.println("El valor a cambia a: " + Numero.getValor());
    }
}
```