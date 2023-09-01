

import java.util.Scanner;
class Reverse
{
	public static void main(String[] args)
	{
		Scanner sc=new Scanner(System.in);
		int n,r,sum=0;
		System.out.println("Enter any digit number:");
		n=sc.nextInt();
		
		for(int x=1;x<4;x++)
		{
			r=n%10;
			sum=sum+r;
			n=n/10;
		}
		System.out.println("the sum of value is:"+sum);
		
	}
}