package com.company;

import java.util.Scanner; import java.util.logging.Logger;

public class Main {

public static void main(String[] args) {
// write your code here
    final Logger log = Logger.getLogger(String.valueOf(Main.class));
    Scanner in = new Scanner(System.in);
    System.out.println("Input a number: ");
    int x = in.nextInt();
    switch (x) {
        case 0:
            System.out.println("Zero");
            break;
        case 1:
            System.out.println("One");
            break;
        case 2:
            System.out.println("Two");
            break;
        case 3:
            System.out.println("Three");
            break;
        case 4:
            System.out.println("Four");
            break;
        case 5:
            System.out.println("Five");
            break;
        case 6:
            System.out.println("Six");
            break;
        case 7:
            System.out.println("Seven");
            break;
        case 8:
            System.out.println("Eight");
            break;
        case 9:
            System.out.println("Nine");
            break;
        default :
            System.out.println("Error!");
    }
    log.info("successfull!");
    in.close();}
}
