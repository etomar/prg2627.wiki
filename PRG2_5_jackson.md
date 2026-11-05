```java
public static void eje5()
    {
        System.out.print("Introduce el primer número: ");
        double num1 = tec.nextDouble();

        System.out.print("Introduce el segundo número: ");
        double num2 = tec.nextDouble();

        System.out.print("Introduce el tercer número: ");
        double num3 = tec.nextDouble();
        
        if (num1 == num2 && num2 == num3)
        {
            System.out.println("Los tres números son iguales (" + num1 + " = " + num2 + " = " + num3 + ").");
        } 
        else if (num1 == num2)
        {
            System.out.println("El primer y el segundo número son iguales (" + num1 + " = " + num2 + ").");
            System.out.println("El tercer número (" + num3 + ") es diferente.");
        }
        else if (num1 == num3)
        {
            System.out.println("El primer y el tercer número son iguales (" + num1 + " = " + num3 + ").");
            System.out.println("El segundo número (" + num2 + ") es diferente.");
        }
        else if (num2 == num3)
        {
            System.out.println("El segundo y el tercer número son iguales (" + num2 + " = " + num3 + ").");
            System.out.println("El primer número (" + num1 + ") es diferente.");
        }
        else
        {
            System.out.println("Los tres números son diferentes entre sí.");
        }
    }
```