### 进程是资源分配的最小单位，线程是CPU调度的最小单位  
### 现在的电脑一般是双核四线程、四核八线程，是采用超线程技术将一个物理处理核心模拟成两个逻辑处理核心，对应两个内核线程，所以在操作系统中看到的CPU数量是实际物理CPU数量的两倍，如你的电脑是双核四线程，打开“任务管理器\性能”可以看到4个CPU的监视器，四核八线程可以看到8个CPU的监视器。   
### 自旋锁只有在内核可抢占或SMP的情况下才真正需要，在单CPU且不可抢占的内核下，自旋锁的所有操作都是空操作。单CPU且不可抢占内核下，可用local_irq_disable()和 local_irq_enable()函数禁止、使能中断

[浅谈多核CPU、多线程和并行计算](https://blog.csdn.net/delacroix_xu/article/details/5928121?utm_source=blogxgwz1)  
[多线程还是多进程的选择及区别](https://blog.csdn.net/lishenglong666/article/details/8557215)
[以操作系统的角度述说线程与进程，很不错](https://blog.csdn.net/luoweifu/article/details/46595285)