# 上課內容
* [用十分鐘了解《如何避免寫出悲劇的C語言》](https://www.slideshare.net/ccckmit/c-58955508)
* [系統程式--第2章](https://www.slideshare.net/ccckmit/2-73472886)
* [系統程式--第3章](https://www.slideshare.net/ccckmit/3-73472890)
* [系統程式--第4章](https://www.slideshare.net/ccckmit/4-73472893)
* [系統程式--第5章](https://www.slideshare.net/ccckmit/5-73472900)
* [系統程式--第6章](https://www.slideshare.net/ccckmit/6-73472903)
***
# CPU0處理器

## 簡介
CPU0 是一個32 位的處理器，包含R0..R15, IR, MAR, MDR 等緩存器。
其中各個緩存器的用途如下所示：

IR | 指令緩存器
-- | --
R0 | 常數緩存器, 值永遠為0。
R1~R11 | 通用型緩存器。
R12 | 狀態緩存器(Status Word : SW)
R13 | 堆棧指針緩存器(Stack Pointer : SP)
R14 | 鏈接緩存器(Link Register : LR)
R15 | 程序計數器(Program Counter : PC)
MAR | 地址緩存器(Memory Address Register)
MDR | 數據緩存器(Memory Data Register)
***
## CPU0的指令集
CPU0 的指令分為三種類型，L 型通常為加載儲存指令、A 型以算術指令為主、J 型則通常為跳躍指令
***
# 資料來源
https://www.cnblogs.com/wujianming-110117/p/15361264.html
