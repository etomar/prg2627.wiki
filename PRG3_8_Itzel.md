```java
package Itzel;

public class Coche {
    private String marca;
    private String modelo;

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    public String getModelo() {
        return modelo;
    }

    public void setModelo(String modelo) {
        this.modelo = modelo;
    }

    public Coche(String mar, String mod) {
       marca =mar;
       modelo = mod; 
    }

    public Coche() {
        marca = "Desconocido";
        modelo = "desconocido";
    }
    
    
}
class TestCoche{
public static void main(String[] args) {
    Coche c1 = new Coche("Ford", "X45");
    Coche c2 = new Coche();
    System.out.println("Coche 1 marca: "+c1.getMarca()+ "  Modelo: "+c1.getModelo());
     System.out.println("Coche 2 "+c2.getMarca()+ "  Modelo: "+c2.getModelo());
  
}
}