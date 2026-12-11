关于类的学习
定义一个类：
Student 类
├── name
├── age
└── show()
（上述为这段代码呈现的内容）
//code1
class Student{
public:
    string name;
    int age;

    void show()//此处为成员函数
    {
        cout << name << " " << age << endl;
    }
};

int main()
{
    Student student1;
    Student student2;

    student1.name = "张三";
    student1.age = 18;

    student2.name = "李四";
    student2.age = 19;

    student1.show();
    student2.show();

    return 0;
}
//



理解public和private的区别：
看下面一段代码：
//code2
class Student{
private:
  name;
  age;
public:
  void Setname(string a){
    name = a;
  }
  void Setage(int b){
    age = b;
  }
  void show(){
    cout << name << " " << age;
  }
}

int main(){
  Student student1;
  student1.setname("haha");
  student1.setage(18);
  student1.show();
}
//
这段代码和上一段代码就不一样。因为这里的name，age是private的，但我们需要调用呀。
就使用成员函数将外部传进来的数据替换给name和age。
其实这里就是封装：
数据放在 private 中保护起来，
通过 public 成员函数控制数据的读取和修改。

成员函数的类内定义和类外定义：
注意类内定义：
class Student{
public:
    void show(){
        cout << "学生" << endl;
    }
};

这里是类外定义：
class Student{
public:
    void show();
};

void Student::show(){//这里的Student::show()表示show这个函数是Student的成员函数。对比一下原来的void show();void Student:show()//其中的::叫做域解析运算符。
    cout << "学生" << endl;
}

构造函数与析构函数。可以理解为函数这个类的初始化和结束。
注意，后创建的对象会先析构。创建对象 → 执行构造函数 → 才继续执行后面的语句。

复制构造函数：
两种写法：
1.Student s2(s1);
2.Student s2 = s1;
注意s1与s2是两个不同的变量。只是初始时他们的值相同，后续说不定。

注意区分
Student s2 = s1;(这是创建新对象)
s2 = s1;(这是在赋值)

自己定义复制构造函数。
Student(const Student& other)
这个复制构造函数额目的是读取原对象的数据，创建新对象。不应该把原对象改掉，因此加上 const.
