#include <iostream>
#include <windows.h>
#include <string>

int main()
{
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);



    int a = 10;
    int b = 20;

    int* ptr = &a;
    *ptr *= 2;
    ptr = &b;
    *ptr += 5;

    std::cout << a << std::endl;
    std::cout << b << std::endl;

    int numbers[3] = { 100, 200, 300 };
    int* p = numbers;

    std::cout << *(p + 1) +1 << std::endl;
    std::cout << *(p + 2) << std::endl;
    return 0;
}
