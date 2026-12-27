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

定义一个友元函数
友元可以访问私有成员，但是它不能改变类里面的函数值
class Student {
private:
    int score;

public:
    friend void show(Student s);
};

void show(Student s) {
    cout << s.score;
}


继承与派生
继承方式有三类
public,private,protected;
继承的基本写法:
class Dog :public Animal{
};

其中Dog是派生类（子类），Animal是基类（父类），public是继承方式
子类都不能访问父类中的私有成员。
派生类的同名覆盖:
class TShape {
public:
    void Draw() {
        cout << "This is TShape::Draw()" << endl;
    }
};

class TEllipse : public TShape {
public:
    void Draw() {
        cout << "Draw an ellipse" << endl;
    }
};
在下面这段代码里：
TEllipse e;
e.Draw();//输出的是"Draw an ellipse" 
e.Tshape::Draw();//输出的是"This is TShape::Draw()"

1. 派生类可以定义与基类同名的成员函数，这叫同名覆盖。
2. 派生类对象调用同名函数，默认调用派生类版本。
3. 使用 对象名.基类名::函数名() 可以明确调用基类版本。
4. 基类指针调用非虚函数时，根据指针的静态类型决定调用哪个函数。
5. virtual 虚函数将在第十章学习，不要和普通同名覆盖混淆。


1. 构造函数的执行顺序
基类 → 内嵌对象成员 → 派生类构造函数体。
2. 派生类构造函数的基本格式
派生类名(参数) : 基类名(参数), 成员名(初值) {
    // 函数体
}


3. 注意事项
- 未显式指定基类构造函数时，编译器尝试调用基类的默认构造函数。
- 如果基类没有默认构造函数，必须通过初始化列表指定合适的构造函数。
- 多个基类按照继承声明顺序构造。
- 多个成员对象按照成员声明顺序构造。
- 初始化列表的书写顺序不决定实际构造顺序。

- 析构顺序：派生类 → 内嵌对象成员（逆序）→ 基类（逆序）。
- 析构顺序与构造顺序相反。
- 基类的析构函数会被自动调用，无需手动调用。
- 派生类可以不显式定义析构函数。
- 若使用裸指针管理 new 申请的内存，需要正确释放。
- 同一作用域中的局部对象，先构造的后析构。
考试口诀：先父后子构造，先子后父析构，先建后拆

#include <iostream>
#include <string>
using namespace std;

class Person {
protected:
    string name;

public:
    Person(string n) : name(n) {}

    void show() {
        cout << name << endl;
    }
};

class Student : public Person {
private:
    int score;

public:
    Student(string n, int s) : Person(n) {
        score = s;
    }

    void show() {
        cout << name << " " << score << endl;
    }
};

int main() {
    Student s("Tom", 95);
    s.show();
    return 0;
}
