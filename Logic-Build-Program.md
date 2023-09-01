Welcome to the LogicBuildingProgram wiki!


import java.util.Scanner;
class Listen
{
	public static void main(String[] args)
	{
		Scanner mg=new Scanner(System.in);
		int n,r, sum=0;
		System.out.println("Enter the any digit number:");
		n=mg.nextInt();
		
		while(n!=0)
		{
			r=n%10;
			sum=sum+r;
			n=n/10;
		}
		System.out.println("the sum of value is:"+sum);
	}
}
