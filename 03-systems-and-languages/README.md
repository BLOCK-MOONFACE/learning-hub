# 🔧 03 - 系統底層與語言 (Systems & Languages)

手機版底層與系統工程專區。涵蓋 C / C++ / Rust / 記憶體與並發 / 網路與 CTP 協定 / Debug / 編譯器 / 數位邏輯與嵌入式。

---

## 📚 免費中文教材與核心讀物

* **C / C++ / Rust**
  * [cppreference（中文）](https://zh.cppreference.com/) — C/C++ 最權威語法與 STL 速查手冊
  * [The Rust Programming Language（繁/簡中文版）](https://kaisery.github.io/trpl-zh-cn/) — 徹底搞懂所有權（Ownership）、借用（Borrowing）與生命週期
  * [Rust by Example（中文）](https://rustwiki.org/zh-CN/rust-by-example/) — 用短範例直接讀懂 Rust 寫法
* **作業系統與計算機網路**
  * [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) — Socket 網路程式設計經典免費書
  * [Computer Systems: A Programmer's Perspective (CSAPP)](https://csapp.cs.cmu.edu/) — 搭配中文筆記理解記憶體佈局、Cache、虛擬記憶體與系統呼叫
* **編譯器、硬體與嵌入式**
  * [Crafting Interpreters](https://craftinginterpreters.com/) — 排版極佳，用手機看編譯器、AST 與虛擬機原理超順
  * [HDLBits（Verilog 線上刷題）](https://hdlbits.01xz.net/) — 數位邏輯、組合/時序電路實戰題庫
* **Debug 與效能分析**
  * [GDB 官方手冊 / 速查表](https://sourceware.org/gdb/documentation/) — 斷點、Watchpoint、Backtrace 與 Core Dump 排查思路

---

## 💻 手機友善練習平台

* [Exercism（C / C++ / Rust 賽道）](https://exercism.org/) — 免費、瀏覽器好讀
* [HDLBits](https://hdlbits.01xz.net/) — 數位邏輯與 Verilog 刷題神器
* [Compiler Explorer (Godbolt)](https://godbolt.org/) — 手機瀏覽器可直接看 C/C++/Rust 對應的組語輸出

---

## 🎯 學習里程碑檢核表

- [ ] **記憶體與指標**：搞懂 Stack vs Heap、指標運算、記憶體對齊、Memory Leak 與 Undefined Behavior
- [ ] **並發與同步**：理解 Process / Thread / Coroutine、Mutex、Semaphore、Deadlock 與無鎖結構概念
- [ ] **網路與協定**：熟練 TCP 三次握手/四次揮手、滑動視窗、UDP、HTTP/2 & 3 與二進位通訊協定（如 CTP/SPI/I2C/UART）
- [ ] **Debug 能力**：熟練看懂 Core Dump、使用 GDB / Valgrind / Sanitizer 定位記憶體錯誤與效能瓶頸
- [ ] **數位邏輯基礎**：能讀懂基本邏輯閘、狀態機（FSM）與時序分析概念

# 🔧 03 - 系統底層與語言 (Systems & Languages)

手機版系統底層與硬體/語言專區。涵蓋 C / C++ / Rust / 記憶體與並發 / 網路與 CTP 協定 / Debug / 編譯器 / 數位邏輯。

---

## 📚 免費中文教材與核心讀物（至少 5 項）

* [cppreference 中文版](https://zh.cppreference.com/) — C/C++ 最權威語法、記憶體模型與 STL 速查手冊
* [菜鳥教程 Runoob（C / C++ / Linux / 設計模式）](https://www.runoob.com/) — 快速對照 C/C++ 語法與基礎概念
* [The Rust Programming Language 中文版](https://kaisery.github.io/trpl-zh-cn/) — 所有權、借用檢查器、生命週期與並發系統講解
* [Rust by Example 中文版](https://rustwiki.org/zh-CN/rust-by-example/) — 用精簡範例快速理解 Rust 特性
* [Crafting Interpreters](https://craftinginterpreters.com/) — 手機排版極佳，讀懂詞法分析、AST、Bytecode 與 VM
* [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) — Socket 網路程式設計經典免費指南
* [GDB 官方手冊](https://sourceware.org/gdb/documentation/) — 斷點、Watchpoint、Backtrace 與 Core Dump 排查手冊

---

## 💻 手機友善練習與實戰靶場（至少 5 項）

* [HDLBits](https://hdlbits.01xz.net/) — 數位邏輯與 Verilog 線上刷題靶場
* [Compiler Explorer (Godbolt)](https://godbolt.org/) — 瀏覽器直接看 C/C++/Rust 編譯後的組語輸出
* [Exercism（C / C++ / Rust）](https://exercism.org/) — 免費語言邏輯與語法練習
* [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) — 搭配手機 SSH 連線做系統/檔案/權限闖關靶場
* [Codewars（C / C++ / Rust）](https://www.codewars.com/) — 位元運算與演算法小題練習

---

## 🎯 學習里程碑檢核表（至少 5 項）

- [ ] 清楚區分 Stack / Heap / Data / BSS，掌握指標運算與記憶體對齊
- [ ] 能辨識並排查 Memory Leak、Use-After-Free、Buffer Overflow 與 UB
- [ ] 理解 Process / Thread / Coroutine、Mutex、死鎖與無鎖並發概念
- [ ] 熟練 TCP/UDP 協定細節、封包格式與二進位通訊協定（如 CTP/SPI/I2C/UART）
- [ ] 會看 Core Dump 與 Stack Trace，掌握 GDB / Sanitizer 除錯思路
- [ ] 掌握基本組合語言、數位邏輯閘、狀態機與時序觀念

---

## 📝 刷題與踩坑筆記區

> 記錄指標/並發/協定/Debug 心得：
> *
