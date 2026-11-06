import java.util.Scanner;

public class Ej_38{
    public static void main(String [] args){
Scanner tec=new Scanner(System.in);

int num=1;
int numax=0;
while (num!=0){
    System.out.println("Introduce un número, introduce 0 para terminar el programa: ");
num= tec.nextInt();
if(num>numax)
    numax=num;
else if(num<0)
    System.out.println("El numero introduco es negativo, incorrecto");

}
System.out.println("El número más alto fue: "+numax);
    }
}