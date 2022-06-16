# 作業系統
* [行程管理](http://www2.lssh.tp.edu.tw/~hlf/class-1/linux/process.htm)
```
作業系統核心中的行程管理主要目的就是管理這些正在執行或等待執行的行程們
```
* [記憶體管理](https://ithelp.ithome.com.tw/articles/10207187)
```
Program要執行的話，就必須要從硬碟中取出，帶到記憶體內才可以執行。
CPU能夠直接存取register跟memory的內容。Memory unit只能看到位置(address)跟要做什麼事的需求(read or data and write request)。
Register或指令的運作通常都在CPU clock(或是更少)內完成。Main memory可能會花費數個CPU時間週期，
造成stall(memory < register speed)，這時就需要cache的出現，他的速度介於兩者之間。
```


* [輸出入系統](https://sls.weco.net/node/21333)
```
設計不同的功能來控制設備，這些功能構成核心I/O子系統，將它部分與管理I/O裝置可能涉及的復雜度區分開來。
為了方便管理，將不同裝置的細節與相異之處隱藏起來，作業系統核心涉及成使用裝置驅動程式模組
（驅動驅動程式--代表一個與I/O子系統，相同之統一裝置存取界面）。
執行程式時可能會需要使用到I/O作業，像是檔案或I/O裝置。
```
* [檔案系統](https://ithelp.ithome.com.tw/articles/10209064)
```
需要使用到讀寫、新增、刪除、搜尋等功能。
```
* [使用者介面](https://ithelp.ithome.com.tw/articles/10202517)
```
大多數的OS都具有UI。如命令型態介面(Command-Line)、圖形化介面(Graphics User Interface，GUI)、批次系統介面(Batch)。
```