## 类与对象

```c++
#include <iostream>
using namespace std;
class Clock{
public:
	void setTime(int newH = 0,int newW = 0,int newS = 0);
	void showTime();
private:
	int hour,minute,second;
};

void Clock::showTime(){
	cout<<hour<<":"<<minute<<second<<endl;
}
int main()
{
	Clock myClock;
	cout<<"First time set and output:"<<endl;
	myClock.setTime();
	myClock.showTime();
	cout<<"Second time set and output:"<<endl;
	myClock.setTime(8,30,30);
	myClock.showTime();
	return 0;
}
```
## 数组与指针
```C++
#include <iostream>
#include <cassert>
using namespace std;
class Point{
public:
	Point():x(0),y(0){
		cout<<"Defult Constructor called."<<endl;
	}
	Point(int x,int y):x(x),y(y){
		cout<<"Constructor called."<<endl;
	}
	~Point(){cout<<"Destructor called."<<endl;}
	int getX()const{return x;}
	int getY()const{return y;}
	void move(int newX,int newY){
	x=newX;
	y=newY;
        }
private:
	int x,y;
};

class ArrayOfPoints{
public:
	ArrayOfPoints(int size):size(size){
		points=new Point[size];
	}
	~ArrayOfPoints(){
		cout<<"Deleting..."<<endl;
		delete [] points;
	}
	Point &element(int index){
		assert(index>=0&&index<size);
		return points[index];
	}
private:
	Point* points;
	int size;
};

int main()
{
	int count;
	cout<<"Please enter the count of points:";
	cin>>count;
	ArrayOfPoints points(count);
	points.element(0).move(5,0);
	points.element(1).move(15,20);
	return 0;
}
```

## 继承与派生
```C++
#include <iostream>
using namespace std;

class Base1{
public:
	Base1(int i){cout<<"Constructing Base1 "<<i<<endl;}
	~Base1(){cout<<"Destructing Base1"<<endl;}
};

class Base2{
public:
	Base2(int j){cout<<"Constructing Base2 "<<j<<endl;}
	~Base2(){cout<<"Destructing Base2"<<endl;}
};

class Base3{
public:
	Base3(){cout<<"Constructing Base3 *"<<endl;}
	~Base3(){cout<<"Destructing Base3"<<endl;}
};

class Derived:public Base2,public Base1,public Base3{
public:
	Derived(int a,int b,int c,int d):Base1(a),member2(d),member1(c),Base2(b){}
private:
	Base1 member1;
	Base2 member2;
	Base3 member3;
};

int main()
{
	Derived obj(1,2,3,4);
	return 0;
}
```

## 多态性

### main.cpp
```C++
#include "Trapzint.h"
#include <iostream>
#include <iomanip>
using namespace std;
int main()
{
	MyFunction f;
	Trapz trapz(f);
	cout<<"TRAPZ INT:"<<setprecision(7)<<trapz(0,2,1e-7)<<endl;
	return 0;
}
```

### Trapzint.cpp
```C++
#include "Trapzint.h"
#include <camth>
double MyFunction::operator ()(double x)const {
	return log(1.0+x)/(1.0+x*x);
}
double Trapz::operator (){double a,double b,double eps}const{
	bool done = false;
	int n = 1;
	double h = b-a;
	double tn = h*(f(a)+f(b))/2;
	double t2n;
	do{
		double sum = 0;
		for(int k = 0;k<n;k++)
		{
			double x = a+(k+0.5)*h;
			sum+=f(x);
		}
		t2n = (tn+h*sum)/2.0;
		if(fabs(t2n-tn)<eps)
		done = true;
		else
		{
			tn = t2n;
			n*=2;
			h/=2;
		}
	}while(!done);
	return t2n;
}
```

###  Trapzint.h
```C++
class Function{
public:
	virtual double operator ()(double x)const = 0;
	virtual ~Function(){}
};

class MyFunction:public Function{
public:
	virtual double operator ()(double x)const;
};

class Integration{
public:
	virtual double operator ()(double a,double b,double eps)const = 0;
	virtual ~Integration(){}
};

class Trapz:public Integration{
public:
	Trapz(const Function &f):f(f){}
	virtual double operator ()(double a,double b,double eps)const;
private:
	const Function &f;
};
```
