# getline 与 cin.getline 使用解析

两种写法都能读取含空格的一行文本。默认以换行符为分隔符，成功读到它时会将它从输入流中取走，保存的文本不含该换行符。

## 1. getline

这是一个非成员函数，读入的字符保存到可按需增长的 `string` 中。

```cpp
#include <iostream>
#include <string>

using namespace std;

int main() {
    string line;
    if (!getline(cin, line)) {
        cerr << "Read failed\n";
        return 1;
    }
    cout << "Text: " << line << "\nBytes: " << line.size() << '\n';
}
```

运行时输入 `Hello world`，中间的空格也计入长度，共 11 字节。

**输入**

```text
Hello world
```

**实际输出**

```text
Text: Hello world
Bytes: 11
```

![示例 1 的运行截图](images/getline.png)

## 2. cin.getline

这是输入流的成员函数。第二个参数指定缓冲区容量。数组容量为 16 时，最多保存 15 个输入字符，末尾留一个位置存放空字符 `\0`。

```cpp
#include <iostream>
#include <cstring>

using namespace std;

int main() {
    char line[16];
    if (!cin.getline(line, sizeof line)) {
        cerr << "Read failed\n";
        return 1;
    }
    cout << "Text: " << line << "\nBytes: " << strlen(line) << '\n';
}
```

运行时输入 `Hello world`，中间的空格也计入长度，共 11 字节。

**输入**

```text
Hello world
```

**实际输出**

```text
Text: Hello world
Bytes: 11
```

![示例 2 的运行截图](images/cin-getline.png)

## 如何选择

如果事先不知道一行有多长，使用 `getline` 更方便，无须预设数组容量。如果已有接口要求传入字符数组，可以使用 `cin.getline`，并传入数组的实际容量。以上例为例，若输入 16 个英文字母再按回车，字符串版本能读完整行；数组版本保存前 15 个字母并设置失败状态，程序随后输出 `Read failed`。
