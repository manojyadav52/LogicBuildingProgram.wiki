

import java.util.Scanner;
class Listen
{
	public static void main(String[] args)
	{
		Scanner sr=new Scanner(System.in);
		int n,r,rev=0;
		System.out.println("Enter any digit number:");
		n=sr.nextInt();
		
		while(n!=0)
		{
			r=n%10;
			rev=(rev*10)+r;
			n=n/10;
		}
		System.out.println("the reverse number is:"+rev);
	}
}