


import java.util.Scanner;
class Reverse
{
	public static void main(String[] args)
	{
		Scanner st=new Scanner(System.in);
		int n,r,rev=0;
		System.out.println("Enterr any digit number:");
		n=st.nextInt();
		int upto;
		System.out.println("Enter upto table:");
		upto=st.nextInt();
		
		for(int x=1;x<upto;x++)
		{
			r=n%10;
			rev=(rev*10)+r;
			n=n/10;
		}
		System.out.println("the reverse numbe is:"+rev);
		
	}
}