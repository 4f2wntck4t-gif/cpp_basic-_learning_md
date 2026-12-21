来看一下这一段代码
#include <iostream>
#include <cstring>
using namespace std;

class Student
{
private:
    int m_id;
    char m_name[10];
public:
    Student(int id=0,const char *name="");
    ~Student();
    void print();
};


int main()
{
    Student stu_array[3]={Student(1,"Zhang"),Student(2,"Wang")};
    return 0;
}
//从这里开始是答案。
void Student::print(){
	cout << "Bye!" << m_id << " " << m_name << endl;
}
Student::Student(int id, const char *name)//构造函数,注意类外定义构造函数的写法，不需要写任何的返回值。
	:m_id(id){
			strcpy(m_name, name);//因为name是一个数组，不能简单地在构造函数时写m_name(name);记住这个strcpy，相当于就是复制后面的内容给前面的内容。
			cout << "Hi!" << m_id << " " << m_name << endl;
	}
Student::~Student(){
	cout << "Bye!" << m_id << " " << m_name << endl;//析构成员函数。
}
