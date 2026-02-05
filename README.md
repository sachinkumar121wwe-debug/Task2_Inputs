import java.util.Scanner;

public class InputDemo {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter an integer number: ");
        int number = sc.nextInt();

        System.out.print("Enter a decimal number: ");
        double decimal = sc.nextDouble();

        System.out.print("Enter a character: ");
        char ch = sc.next().charAt(0);

        System.out.print("Enter your name: ");
        String name = sc.next();

        System.out.println("\nYou entered valuse:");
        System.out.println("Integer: " + number);
        System.out.println("Decimal: " + decimal);
        System.out.println("Character: " + ch);
        System.out.println("Name: " + name);
    }
}
