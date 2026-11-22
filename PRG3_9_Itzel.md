```java
package Itzel;

public class Consumo {
   private double km;
   private double litros;
   private double vMed;
   private double pgas;
   public double getKm() {
    return km;
   }
   public Consumo(double km,double litros, double vMed, double pgas ){
    this.km =km;
    this.litros = litros;
    this.vMed = vMed;
    this.pgas =pgas;
   }
   public double getTiempo(){
    return km /vMed;
   }
   public double consumoMed(){
    return (litros/km)*100;
    
   }
   public double consumoEuros(){
    return consumoMed()*pgas;
   }
   public void setKm(double km) {
    this.km = km;
   }
   public double getLitros() {
    return litros;
   }
   public void setLitros(double litros) {
    this.litros = litros;
   }
   public double getvMed() {
    return vMed;
   }
   public void setvMed(double vMed) {
    this.vMed = vMed;
   }
   public double getPgas() {
    return pgas;
   }
   public void setPgas(double pgas) {
    this.pgas = pgas;
   }  
   
}
class TestConsumo{
    public static void main(String[] args) {
        Consumo c = new Consumo(300, 21, 100, 1.60);
        c.setPgas(2);
System.out.printf("Con la gasolina a 2 €: %.2f €/100 km%n", c.consumoEuros());
      
    }
   }
