# farrago
C++ some tool

## 1. create a object
Create object and no need pass full params

```c++
#include "farrago.h"

struct Member{
    Member() = default;
    Member(const Member& m) {
        std::cout << "Member(const Member& m) " << std::endl;
    }

    int x = 10;
};

class Example1{
public:
    Example1(const Member& x) {
        assert(x.x == 10);
    }
};

int main() {
    Member m;
    auto t1 = farrago::ObjectCreator<Member>(m).template Create<Example1>(); // bind m
    auto t2 = farrago::ObjectCreator<>().template Create<Example1>(); // default Member object

    return 0;
}
```


## 2. create 2 singleton class

logger, Foo by order，so that Foo construct func and destruct func use log

```c++
#include <iostream>
#include <string_view>

#include "singleton_manager.h"

struct Logger;
struct Foo;
using SingletonManager = farrago::singleton_mgr::SingletonManager<Logger, Foo>;

struct Logger {
    Logger() {
        Info("Logger construct");
    }

    ~Logger() {
        Info("Logger destruct");
    }

    void Error(std::string_view v) {
        std::cout << "[ERROR]" << v << std::endl;
    }

    void Info(std::string_view v) {
        std::cout << "[INFO]" << v << std::endl;
    }
};

struct Foo{
    Foo() {
        SingletonManager::Get<Logger>().Info("Foo construct");
    }

    ~Foo() {
        SingletonManager::Get<Logger>().Info("Foo destruct");
    }

    void Method() const {
        SingletonManager::Get<Logger>().Error("Foo Method");
    }
};

int main() {
    SingletonManager::Get<Foo>().Method();
    return 0;
}
