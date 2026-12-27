题目：大整数类。
#include <iostream>
#include <string>
using namespace std;

class HugeInteger{
	private:
		string num;
	public:
		HugeInteger(int n = 0){
			num = to_string(n);
		}
		HugeInteger(const char* s)
		    : num(s) {}
		//这里定义友元函数以输出这个大整数类
		friend ostream& operator<<(ostream& out,const HugeInteger& h);
		HugeInteger operator+(const HugeInteger& h) const;
};
//重载运算符<<
ostream& operator<<(ostream& out, const HugeInteger& h)
{
    out << h.num;
    return out;
}
//重载运算符+
HugeInteger HugeInteger::operator+(const HugeInteger& h) const
{
    HugeInteger result;
    result.num = "";

    int i = num.length() - 1;
    int j = h.num.length() - 1;
    int carry = 0;

    while (i >= 0 || j >= 0 || carry != 0){
        // 1. 取出当前位的数字
        int a = 0, b = 0;

        if (i >= 0)
        {
            a = this->num[i] - '0';
            i--;
        }

        if (j >= 0)
        {
            b = h.num[j] - '0';
            j--;
        }

        // 2. 计算当前位的和
        int sum = a + b + carry;

        // 3. 计算数字和进位
        int digit = sum % 10;
        carry = sum / 10;

        // 4. 将数字存入结果
        result.num = char(digit + '0') + result.num;
    }

    return result;
}

//牛逼牛逼有意思
/* 请在这里写出HugeInteger类的定义和实现 */


int main()
{
   HugeInteger n1( 7654321 );
   HugeInteger n2( 7891234 );
   HugeInteger n3( "99999999999999999999999999999" );
   HugeInteger n4( "1" );
   HugeInteger n5;
   cout << "n1 is " << n1 << "\nn2 is " << n2
      << "\nn3 is " << n3 << "\nn4 is " << n4
      << "\nn5 is " << n5 << "\n\n";
   n5 = n1 + n2;
   cout << n1 << " + " << n2 << " = " << n5 << "\n\n";
   cout << n3 << " + " << n4 << "\n= " << ( n3 + n4 ) << "\n\n";
   n5 = n1 + 9;
   cout << n1 << " + " << 9 << " = " << n5 << "\n\n";
   n5 = n2 + "10000";
   cout << n2 << " + " << "10000" << " = " << n5 << endl;
    
    return 0;
}
