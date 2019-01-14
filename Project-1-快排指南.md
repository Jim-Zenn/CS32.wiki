[Specifications | 项目要求](http://web.cs.ucla.edu/classes/winter19/cs32/Projects/1/spec.html)

References:
- [Nachenberg LEC1 Slides](https://drive.google.com/file/d/1-6wSaBL9mJYiymUN3X6SFMRx3oTaOJkM/view?usp=sharing)
- [Nachenberg LEC2 Slides](https://drive.google.com/file/d/1Zmnj7FQI8kzSGONOUtBFQyYRmftkRDak/view?usp=sharing)

## 前言

没写过 CS31 Assignment 7 的同学：耐心**读完** [Appendix](http://web.cs.ucla.edu/classes/winter19/cs32/Projects/1/cs31p7spec.html)，仔细玩一下提供的游戏程序，完整**读完**阅读游戏代码。不然不建议开始作业。

## 第一部分：Organize the code

1. 理清什么时候需要 `include`，不要多也不要少，不必要的额外 include 会造成编译效率下降。更重要的是，在此 Project 的 spec 中，有提到多余的 include 可能**导致零分**。尤其注意 `main.cpp` 的 include。
2. 永远不会出现 `#include '*.cpp'`。如果你写了这一句，请再读一次 LEC2 slides P78。
3. 每个头文件 (header file) **必须** 要有 "include guard" 来避免重复 include。如 
   ```C++
   #ifndef ARENA_H
   #define ARENA_H
   // Some definition
   #endif /* ! ARENA_H */
   ```
   关于 "include guard" 是什么，请看 LEC2 slides P81-86。
5. 不应该存在两个头文件互相引用的情况。为什么以及怎么办，请看 LEC2 slides P94-99。
6. main 函数所在的文件为 `main.cpp`，而非 `zombies.cpp`。
7. 修改后必须可以在 VC++ 2017 / XCode (Apple Clang) 和 G32 上编译通过和运行。关于 G32，请参考 [g++ with Linux](http://web.cs.ucla.edu/classes/winter19/cs32/linux.html) ，在此不多赘述。到此，我建议先在两个编译器上跑过再继续。

## 第二部分：Add a feature

1. History 记录在 Arena 的每一格有多少 Zombie 死亡。
   - 字符 `.` 对应 0
   - 字符 `A`-`Y` 对应 1-25
   - 字符 `Z` 对应 25+
2. 注意游戏中最左上角的 index 是 (1, 1)，而非 (0, 0)。
3. 不要有任何多余的 cout；不要多 newline，不要少 newline。（许多人在 CS31 因为这类问题作业零分）
4. 如果 `History` class 有 dynamic memory allocation （你用了 `new` 吗？），不要忘记为 `History` class 写 destructor。
5. `History` class 不能有 default constructor。
6. 弄懂什么是 reference；它不是 pointer。
7. 按 `h` 键查看 History 不能影响游戏进程（不影响 age，僵尸不移动）。要达到这个效果只需要增加一行代码（还记得 `continue` 吗？）。
8. 别忘了 'Press enter to continue. '
9. 程序要用 SEASnet server 的 `g32` build 通过。
10. 我的所有 `*.h` 文件一共只使用了 3 个 `#include`；我觉得应该不需要更多。
11. C++ 编译使用的标准至少为 c++11，否则会导致 `nullptr` 识别为错误。
12. 跑一遍 spec 后面提到的所有测试，提供的测试覆盖率很高。

最后祝大家一切顺利！
