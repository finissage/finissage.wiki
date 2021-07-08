# JUC

##  什么是JUC

> JUC 就是 java.util 下的工具包，包，分类。

* java.util.concurrent
* java.util.concurrent.atomic
* java.util.concurrent.locks

## 多线程实现方式

* 继承 Thread 类
* 实现 Runnable 接口
* 实现 Callbale 接口：Runnable  和 Callable 不同于 callbale 有返回值且能抛出异常



## 线程和进程

* **进程：** 计算机运行的一个程序，如 QQ 迅雷
* **线程：** 计算机运动的最小单元，如迅雷同时开启多个下载。就是多个线程

**Java能不能开启线程？** 答案是：不能 ```private native void start0();```

```java
public synchronized void start() {
    if (threadStatus != 0)
        throw new IllegalThreadStateException();
    	group.add(this);
        boolean started = false;
        try {
            start0();
            started = true;
        } finally {
            try {
                if (!started) {
                    group.threadStartFailed(this);
                }
            } catch (Throwable ignore) {
            }
        }
}

private native void start0();

```

## 什么是并发，什么是并行？

* **并发：** 高速公路多个车道同时行驶多个车道
* **并行：** 多辆车交汇处如收费站

```java
// 获取CPU核心数
System.out.println(Runtime.getRuntime().availableProcessors());
```

## 线程的状态？

```java
public enum State {
        // 新生
        NEW,
        // 运行
        RUNNABLE,
	   // 阻塞
        BLOCKED,
        // 等待
        WAITING,
        // 超时等待(等待一定时间)
        TIMED_WAITING,
        // 结束
        TERMINATED;
    }
```

## 锁

> 

### Java 锁实现方式

#### Synchronized

>  Java 关键字，C++ 实现，锁表头，开启和释放 JVM 自动完成，1.6版本进行了优化，类似于自动挡

* 普通同步方法，谁调用锁谁（锁对象）
* 静态同步方法，锁当前类的Class对象（锁类）
* 静态代码块，锁括号里的对象（对象就是对象锁，类就是类锁）

#### Lock

> Java 1.5,  JUC 包下，Java实现，开启和关闭全手动触发，锁力度更细，类似于手动挡

##### ReentrantLock: 

> Java 1.5 重入锁、互斥锁，类似于 Synchronized，但是有所扩展

```java
// 两个构造函数，无参构造非公平锁，线程可以插队
public ReentrantLock() {
    sync = new NonfairSync();
}
public ReentrantLock(boolean fair) {
    sync = fair ? new FairSync() : new NonfairSync();
}
```

##### ReadWirteLock:

> Java 1.5, ReadWriteLock 维护一堆管理啊你的 Locks,一个用于读， 一个用于写入  
> 读锁（共享锁）：多个线程同时占有  
> 写锁（排它锁）：一次只能被一个线程占有

* ReentrantReadWriteLock.ReadlLock（读锁 -> 也称之为 共享锁）

* ReentrantReadWriteLock.WriteLock（写锁 -> 也称之为 排它锁）

  

### 锁类型

* **公平锁：** 类似于一个FIFO队列，线程先来后到
* **非公平锁(默认）：** 随机抢占

### Synchronized 和 Lock 的区别

| Synchronized             | Lock                                 |
| :----------------------- | ------------------------------------ |
| Java关键字 C++实现       | Java类 Java实现                      |
| 无法判断锁状态           | 可以判断是否获取到锁                 |
| 全自动                   | 手动，如果忘记释放锁则会造成死锁     |
| 可重入，不可中断，非公平 | 可重入，可以判断锁，可设置是否公平   |
| 少量同步                 | 大量同步                             |
| 死等获取锁               | 可判断是否能获取锁，线程可间接性等待 |



## 生产者于消费者的问题

> 线程通信，等待唤醒，通知唤醒  
> 当两个或更多个线程共享同一资源，就必须考虑线程安全问题  
> synchronized：wait()、wait(time)、notify()、notifyAll()  
> lock.condition: await()、await(time,timeUnit)、signal()、signalAll()

### Synchronized

```java
public class SynchronizedDemo{
    public static void main(String[] args) {
        DateDemo demo = new DateDemo();
        // 生产者线程
        new Thread(() -> {
            for(int x = 0; x < 10; x ++) {
                demo.increment();
            }
        }, "Thread-A").start();
        
        // 消费者线程
        new Thread(() -> {
            for(int x = 0; x < 10; x++) {
                demo.decrement();
            }
        }, "Thread-B").start();
    }
}

// 资源类，用于解耦
class DateDemo{
    private int number = 0;
    // 生产者
    public synchronized void increment() {
        while(number != 0) {
            this.wait();
        }
        number++;
        System.out.println(Thread.currentThread().getName() + "： => " + number);
        this.notifyAll();
    }
    
    // 消费者
    public synchronized void decrement() {
        while(number == 0) {
            this.wait();
        }
        number--;
        System.out.println(Thread.currentThread().getName() + ": => " + number);
        this.notifyAll();
    }
}
```

### Lock、Condition

```java
public class LockConditionDemo{
    public static void main(String[] args) {
        DateDemo demo = new DateDemo();
        // 生产者线程
        new Thread(() -> {
            for(int x = 0; x < 10; x ++) {
                demo.increment();
            }
        }, "Thread-A").start();
         // 生产者线程
        new Thread(() -> {
         	for (int x = 0; x < 10; x ++) {
                demo.increment();
            }
        }, "Thread-B").start();
         // 消费者线程
        new Thread(() -> {
            for (int x = 0; x < 10; x++) {
                demo.decrement();
            }
        }, "Thread-C").start;
        // 消费者线程
        new Thread(() -> {
            for (int x = 0; x < 10; x++) {
                demo.decrement();
            }
        }, "Thread-D").start();
    }
}
// 线程资源类
class DateDemo{
    private int num = 0;
    private Lock lock = new ReentrantLock();
    private Condition condition = lock.newCondition();
    // 生产者
   	public void increment() {
        lock.lock();
        try {
            while(number != 0) {
                condition.await();
            }
            number++;
            System.out.println(Thread.currentThread().getName() + ": => " + number);
            condition.signalAll();
        } finally {
            lock.unlock();
        }
    }
    // 消费者
    public void decrement() {
        lock.lock();
        try {
            while(number == 0) {
                condition.await();
            }
            number--;
            Systrem.out.println(Thread.currentThread().getName() + ": => " + number);
            condition.signalAll();
        } finally {
            lock.unlock();
        }
    }
}
```



## 线程执行顺序

### JUC集合

> 常用的集合类并不是线程安全的，在多线程并发情况下会报错：ConcurrentModificationException
> 解决方案：
> 1. Collections.synchenized..()
> 2. JUC

### List 和 Set

> COW(CopyOnWrite) 写时复制
> 写时复制，在集合总添加数据的时候，先拷贝一份存储的数组，然后添加元素到这份副本中，然后用副本替换原先的数组
> 1. 无法保证实时一致性
> 2. 适用于读多写少的场合

* CopyOnWriteArrayList
* CopyOnWriteArraySet

### Map

* ConcurrentHashMap
* ConcurrentSkipListMap
* ConcurrentSkipListSet

### Queue

* ArrayBlockingQueue
* LinkedBlockingQueue
* LikedBlockingDequeue
* ConcurrentLinkedQueue
* ConcurrentLinkedDeque



## 常用的辅助类 

### CountDownLatch

> Java 1.5
> 程序计数器，类似于赛事中等待所有赛车冲过重点才宣布结果
> 一次性计数，无法重置，如果需要重置 参考 `CyclicBarrier`

```java
public static void main(String[] args) {
    CountDownLatch countDown = new CountDownLatch(6); // 6赛道
    for(int x = 0; x < 6; x ++) {
        // 初始化6个比赛队员
        new Thread(() -> {
            // .. 比赛
            System.out.println(Thread.currentThread().getName() + "：到达重点");
            countDown.countDown(); // 到达终点计数递减
        },String.valueOf(x+1)).start();
    }
    
    countDown.await(); // 等待所有比赛队员到达重点宣布结果；
    System.out.println(Thread.currentThread().getName() + "：比赛结束，公布结果");
}
```



### CyclicBarrier

> Java 1.5
> 与`CountDownLatch`类似，如果说`CountDownLatch`用于赛中，`CyclicBarrier`则用于赛前，必须所有选手就位后开始比赛
> 可重置后重复使用

```java
public static void main(String[] args) {
   	CyclicBarrier cyclicBarrier = new CyclicBarrier(6, () -> {
        // 初始化6个参赛队员,当6个参赛人员就位后开始比赛
        System.out.println(Thread.currentThread().getName() + "：名枪出发");
    }); 
    for(int x = 0; x < 6; x++) {
        new Thread(() -> {
            // .. 比赛队员进行赛前准备
            System.out.println(Thread.currentThread().getName() + ":准备就位");
            cylicBarrier.await(); // 就位后报数递增
        }, String.valueOf(x+1)).start();
    }
}
```



### Semaphore

> Java 1.5
> 信号量，通常用于限制线程数，限流
> acquire 获取，release 释放

```java
public static void main(String[] args) {
    Semaphore semphore = new Semaphore(2); // 初始化两个车道
    for(int x = 0; x < 50; x ++) {
        new Thread(() -> {
            try {
                semphore.acquire();
                // ... 进入收费站收费
                TimeUnit.SECONDS.sleep(2); // 模拟收费时间
                System.out.println(Thread.currentThread().getName() + "：终于轮到我了.");
                // ... 收完费出去
            } catch (InterruptedException e ) {
                
            } finally {
                System.out.println(Thread.currentThread().getName() + "拜拜了您内!!!")
            	semphore.release();
            }
        }, String.valueOf(x)).start();
    }
} 
```



















