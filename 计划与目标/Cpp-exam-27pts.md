# C++ 期末 · 编程题 27 分考前背诵页

考试：2026-11-27（周五）18:45–20:45，东 1310（序号 1–59 号去东 1312），雨课堂手机答题，开卷，可带书和打印的 PPT，不能查手机。
来源：他 2026-11-26 深夜发的往年卷 .doc，三套卷，A、B 两套的编程题一字不差；第三套换成三角形/正方形/圆形 12 分，套路相同。

## 第 1 题 · 复数类 Complex（10 分）

```cpp
Complex::Complex() { real = 0; imag = 0; }
Complex::Complex(double r) { real = r; imag = 0; }
Complex::Complex(double r, double i) { real = r; imag = i; }

Complex operator+(Complex &c1, Complex &c2) {
    Complex c;
    c.real = c1.real + c2.real;
    c.imag = c1.imag + c2.imag;
    return c;
}

ostream& operator<<(ostream &output, Complex &c) {
    output << "(" << c.real << "+" << c.imag << "i)" << endl;
    return output;
}

istream& operator>>(istream &input, Complex &c) {
    cout << "input real and imaginary part of complex number:";
    input >> c.real >> c.imag;
    return input;
}
```

注意：标准答案里单参构造只写了 `real=r`，没给 `imag` 赋值；上面补了 `imag=0`，更稳妥，判卷不受影响。

## 第 2 题 · 抽象类 Shape 派生 Circle、Square（17 分）

```cpp
class Circle : public Shape {
public:
    Circle(double r) { radius = r; }
    void set() {
        cout << "Please input the value of the circle:" << endl;
        cin >> radius;
    }
    void show() {
        cout << "the radius of the circle=" << radius << endl;
    }
    double area() { return 3.14159 * radius * radius; }
private:
    double radius;
};

class Square : public Shape {
public:
    Square(double a) { this->a = a; }
    void set() {
        cout << "Please input the value of a:" << endl;
        cin >> a;
    }
    void show() {
        cout << "a=" << a << endl;
    }
    double area() { return a * a; }
private:
    double a;
};

int main() {
    Circle C(5.5);
    C.show();
    Square S(9.9);
    S.show();
    Shape *s[] = { &C, &S };
    cout << "total=" << total(s, 2) << endl;
    return 0;
}
```

验算：圆面积 3.14159×5.5² ≈ 95.03，正方形 9.9² = 98.01，合计 total ≈ 193.04。

## 三个易错点

- Square 构造函数的形参 `a` 和成员 `a` 同名，必须写 `this->a = a`，否则成员没被赋值。
- 继承必须是 `public Shape`，`area()` 签名要和基类纯虚函数一致；`total()` 题面已经给了，照抄调用就行，不用自己重写。
- 第三套卷的变体（三角形/正方形/圆形）是同一套路：抽象基类 + `virtual area()` + 派生类重写 + 基类指针数组调 `total`，会上面这道就会那道。
