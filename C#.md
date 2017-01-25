Fibonacci, From The Top

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;
    using System.Diagnostics;

    namespace FibonacciFromTheTop
    {
        class Program
        {
            static void Main(string[] args)
            {
                int number = 0;
                int value = 1;
                while (numDivisors(number) < 100)
                {
                    number += value;
                    value++;
                }

            
                Console.WriteLine(number); // 73920
                Console.ReadKey();
            }


            static int numDivisors(int number)
            {
                int count = 0;
                int sqrt = (int)Math.Sqrt(number);
                for (int i = 1; i<=sqrt; i++ )
                {
                    if (number%i == 0)
                    {
                        count+= 2;
                    }
                }
                if (sqrt * sqrt == number)
                {
                    count--;
                }
                return count;
            }
        }
    }