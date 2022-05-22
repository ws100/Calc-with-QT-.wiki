```


#include <iostream>
#include <fstream>
#include <cstring>
using namespace std;


struct SalaryInfo{
	unsigned id;
	double salary;
};

int main()
{
	SalaryInfo employee1 = {600001,8000};
	ofstream os("payroll",ios_base::out|ios_base::binary);
	os.write(reinterpret_cast<char *>(&employee1),sizeof(employee1));
	os.close();



}
```