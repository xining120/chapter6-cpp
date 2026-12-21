# chapter6-cpp
C++第六章自习室计费单作业[README(1)(1).md](https://github.com/user-attachments/files/36647112/README.1.1.md)

# 自习室计费单

姓名：王若曦
学号：202614870113

## 功能

本项目为「第十七届全国大学生市场调查与分析大赛」配套 C++17 课程作业，在第四章「自习室计费单」基础上完成第六章对象数组、函数与指针的扩展。核心功能如下：

- **复用第四章类结构**：保留 `Time`（时/分转换、不足 30 分钟按一段进位）与 `StudySession`（编号、姓名、座位类型、进入/离开时间、是否已结束）两个类。
- **计费规则**：标准座 2 元/段、安静座 3 元/段，时长不足 30 分钟按一段计，费用 = 段数 × 单价；未离开的记录不计费。
- **第六章成员增强**：为 `StudySession` 增加 `std::string` 类型姓名，提供 `getId` / `getName` / `setName` 访问接口。
- **对象数组与函数**：以 `StudySession records[3]` 对象数组存放演示数据，新增三个数组函数：
  - `findById(records, n, id)`：按编号查找，返回该对象的指针，找不到返回 `nullptr`；
  - `countFinished(records, n)`：统计已结束的会话条数；
  - `totalFee(records, n)`：累加全部已结算会话的总费用。
- **指针结算**：通过 `findById` 返回的指针定位对象，调用 `checkout` 结算；重复结算返回 `false`，保证状态一致。

## 编译与运行

```bash
# 必做主程序
g++ -std=c++17 main.cpp -o main
./main

# 拓展方案 A（vector 容器）
g++ -std=c++17 extension_vector.cpp -o extension_vector
./extension_vector
```

环境要求：支持 C++17 的 GCC / Clang / MSVC；无需第三方库。

## 测试结果摘要

主程序 `main.cpp` 运行结果（与任务书给定预期完全一致）：

| 编号 | 姓名 | 时长 | 状态 | 费用 |
| --- | --- | --- | --- | --- |
| 101 | 张三 | 55 分钟 | 已结束 | 4 元 |
| 202 | 李四 | 91 分钟 | 已结束 | 12 元 |
| 303 | 王五 | —— | 使用中 | 0 元 |

汇总：已结束 2 条，总费用 16 元。

程序逐条打印 11 项必做测试，覆盖默认 `Time` / 490 分钟换算、重复结算返回 `false`、缺失编号返回 `nullptr`、`backup` 独立对象、含空格姓名 `Chen Ming` 原样保留等，全部通过。

拓展程序 `extension_vector.cpp` 以 `vector<StudySession>` 替换数组，`push_back` 新增第 4 条记录后再查找取址、统计，总费用为 22 元。

## 拓展方向

- **方案 A（已实现）**：将容器由固定数组改为 `std::vector<StudySession>`，用 `push_back` 动态增删，函数按 `vector` 引用传参。见 `extension_vector.cpp`。
- **方案 B**：使用二维数组或「指针数组 / 对象指针数组」组织记录，体会数组退化为指针与 `new[]`/`delete[]` 的生命周期差异。
- **方案 C**：用动态内存或 `std::unique_ptr<StudySession>` 管理对象，避免裸指针悬空，结合智能指针理解所有权与自动释放。

## GitHub

仓库地址：https://github.com/xining120/chapter6-cpp
本次提交：完成第六章扩展任务——新增对象数组与 findById/countFinished/totalFee 三个数组函数，通过指针结算演示数据；附 vector 拓展方案 extension_vector.cpp 与单页设计说明 design.pdf。
