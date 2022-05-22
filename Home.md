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