# Profit-Loss-Calculator
It calculates your Profit and Losses in Your Business or Your Life ;)
   
     import java.util.Scanner;
       public class Main{
        public static void main(String[]args){

        Scanner scanner = new Scanner(System.in);

        String companyName ;
        double sellingPrice ;
        double costPrice ;
        double finalPl ;

        System.out.print("Hello User , Please Enter Your Company or Your Product Name : ");
        companyName = scanner.nextLine();

        System.out.print("Ok So What is the Selling Price of " + companyName +" :$");
        sellingPrice = scanner.nextDouble();

        System.out.print("Ok and what is the cost price in making " + companyName + " :$");
        costPrice = scanner.nextDouble();

        finalPl = sellingPrice - costPrice ;

        if (finalPl > 0){
            System.out.print("You are in profit by :$" +finalPl);
        }
        else if (finalPl == 0){
            System.out.print("You are just Break Even");
        }
        else {
            System.out.printf("You are in loss by :$%(.2f" , finalPl);
        }


        scanner.close();
    }
}
