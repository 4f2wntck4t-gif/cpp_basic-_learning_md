重载运算符<< 

// 类内声明
friend ostream& operator<<(ostream& out, const 类名& obj);

// 类外定义
ostream& operator<<(ostream& out, const 类名& obj)
{
    out << obj.成员变量;
    return out;
}
输出学生类
ostream& operator<<(ostream& out, const Student& s)
{
    out << s.name << " " << s.score;
    return out;
}
输出复数类
ostream& operator<<(ostream& out, const Complex& c)
{
    out << c.real << "+" << c.imag << "i";
    return out;
}
