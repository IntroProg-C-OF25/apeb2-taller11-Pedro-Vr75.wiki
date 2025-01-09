Welcome to the apeb2-taller11-Pedro-Vr75 wiki!
import java.util.Scanner;

/*
Generar una solución que implemente 3 procedimientos. 
Que permitan calcular el área de un cuadrado, área de un triángulo y área de un rectángulo. 
Cada procedimiento/función debe recibir los datos necesarios y generar el valor correspondiente. 
Se debe invocar a los procedimientos desde un método principal; 
Si el usuario ingresa 1 se llama al procedimiento obtenerAreaCuadrado; 
2 se llama al procedimiento obtenerAreaTriangulo; 
3 se llama al procedimiento obtenerAreaCuadrado.

    El área del cuadrado es igual a lado x lado x lado x lado
    El área del triángulo es igual a (base x altura)/2
    El área del rectángulo es igual a base x altura

 */
public class Ejercicio02_Areas {

    public static void main(String[] args) {
        int opcion;
        double lado, base, altura;
        Scanner tcl = new Scanner(System.in);
        System.out.println("1. Cuadrado");
        System.out.println("2. Triangulo");
        System.out.println("3. Rectangulo");
        System.out.print("Ingrese su opcion: ");
        opcion = tcl.nextInt();
        switch (opcion) {
            case 1:
                System.out.println("Ingrese el lado: ");
                lado = tcl.nextDouble();
                System.out.print("El area del cuadrado es: ");
                cuadrado (lado);
                break;
            case 2:
                System.out.println("Ingrese base y altura: ");
                base = tcl.nextDouble();
                altura = tcl.nextDouble();
                System.out.print("El area del triangulo es: ");
                triangulo(base, altura);
                break;
            case 3:
                System.out.println("Ingrese base y altura: ");
                base = tcl.nextDouble();
                altura = tcl.nextDouble();
                System.out.print("El area del rectangulo es: ");
                rectangulo(base, altura);
                
                break;
            default:
                throw new AssertionError();
        }
    }

    public static double cuadrado(double lado) {
        return lado * lado * lado * lado;

    }

    public static double triangulo(double base, double altura) {
        return (base*altura)/2;

    }

    public static double rectangulo(double base, double altura) {

        return base*altura;

    }
}
-------------------------------------------------------------------
import java.util.Random;
import java.util.Scanner;

public class Ejercicio01_ProcesoArreglos {

    public static void main(String[] args) {
        Random rd = new Random();
        Scanner tcl = new Scanner(System.in);
        int sumamatriz=0; 
        double promediomatriz=0;
        int filas, columnas;
        System.out.print("Ingrese el valor de filas y colunmas: ");
        filas = tcl.nextInt();
        columnas = tcl.nextInt();
        int Matriz[][] = new int[filas][columnas];
        generarMatriz(Matriz);
        presentarMatriz(Matriz);
        paresMatriz(Matriz);
        promedioMatriz(Matriz);
    }

    public static void generarMatriz(int matriz[][]) {
        for (int i = 0; i < matriz.length; i++) {
            for (int j = 0; j < matriz[0].length; j++) {
                matriz[i][j] = (int)(Math.random() * 10);
            }
        }
    }

    public static void presentarMatriz(int Matriz[][]) {
        for (int i = 0; i < Matriz.length; i++) {
            for (int j = 0; j < Matriz[0].length; j++) {
                System.out.print(Matriz[i][j]+" ");
            }
            System.out.println("");
        }
    }
    public static void paresMatriz(int Matriz[][]) {
        System.out.print("Los elementos pares son: \n");
        for (int i = 0; i < Matriz.length; i++) {
            for (int j = 0; j < Matriz[0].length; j++) {
                System.out.print((Matriz[i][j]%2) ==0 ? Matriz[i][j]+" ": " ");
            }
            System.out.println("");
        }
        System.out.print("Los elementos impares son: \n");
        for (int i = 0; i < Matriz.length; i++) {
            for (int j = 0; j < Matriz[0].length; j++) {
                System.out.print((Matriz[i][j]%2) !=0 ? Matriz[i][j]+" ": " ");
            }
            System.out.println("");
        }
    }
     public static void promedioMatriz(int Matriz[][]) {
         int sumamatriz=0;
         double promediomatriz=0;
        for (int i = 0; i < Matriz.length; i++) {
            for (int j = 0; j < Matriz[0].length; j++) {
                sumamatriz += Matriz[i][j]; 
            }
        }
        promediomatriz = sumamatriz / (Matriz.length*Matriz[0].length);
         System.out.println("El promedio es" + promediomatriz);
    }
   
}
