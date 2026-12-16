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

类里面的静态函数与静态成员
static 返回类型 函数名(参数列表)
{
    // 函数体
}
static int const;
int Student::count = 0;
eg.
static void print(){
    cout << "mode";
    }
main里调用：
Student::print();

类内声明或定义时写 static；类外定义时不写 static
静态变量： static int count;
int Studnet::count = 0;


对于下列函数：
class Circle
{
public:
    Circle(int r, int value)
        : radius(r), a(value)
    {
    }

private:
    int radius;
    const int a;
};

注意radius和a都是private的
但是a是常值，不能变，只能让a初始化。而不能写成a = value;

常对象与常函数
现在讲常成员函数，这里的关注点主要在于const。有了const那这个常成员函数不能修改这个类里面的所有数。
void printName() const
{
    cout << name << endl;
}
现在定义常函数。
const Student s("小明");
常对象不能被修改，因此只能调用常函数
eg: s.printName()可以调用。
但是不能调用这种函数：（因为会修改内容）
void changeName(const string& newName)
{
    name = newName;
}

现在讲友元函数和友元类。
有元函数就是一个普通的函数
在类中定义有元函数
friend float fDist(Point& a, Point& b);  // 声明友元函数

这样在定义fDist这个函数时就可以访问这个类里面的无论公有还是私有的。


现在来学习重载运算符
在class里面，当我们定义一个函数时，我们一般这样写
int add(Student s){
    return score + s.score;
    }
调用时 int sum = s1.add(s2);

但是当我们重构运算符之后：
int operator+(Student s){
    return score + s.score;
    }
调用时 int sum = s1 + s2;
其实这句话是对sum = s1.oprator + s2;的简写


我们自己定义的类，也是一种数据结构，它和int，double是一个意思

区分一下这两个：
1.Complex operator+(Complex c)
2.Complex operator+(Complex& c)
（甚至2.和这个Complex operator+(Complex&)是一个意思）
两者只差了一个&，表示引用
&a = b;表示引用
*p = &a;表示取地址
