---
title: "ThreadLocal，阻塞队列，线程池"
date: 2018-08-10T11:23:48+08:00
tags:
  - "多线程"
  - "java基础"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/08/10/8-10技术笔记/
---

# ThreadLocal

ThreadLocal用于保存某个线程共享变量：对于同一个static ThreadLocal，不同线程只能从中get，set，remove自己的变量，而不会影响其他线程的变量。  

```plain
public T get() { } // 用来获取ThreadLocal在当前线程中保存的变量副本
public void set(T value) { } //set()用来设置当前线程中变量的副本
public void remove() { } //remove()用来移除当前线程中变量的副本
protected T initialValue() { } //initialValue()是一个protected方法，一般是用来在使用时进行重写的
```

最常见的ThreadLocal使用场景为用来解决 数据库连接、Session管理等。  
为什么要用ThreadLocal?比如数据库连接，有一个数据库连接类，里面有数据库连接和关闭的方法，它们没有同步，在多线程时会有问题，第一，这里面的2个方法都没有进行同步，很可能在openConnection方法中会多次创建connect；第二，由于connect是共享变量，那么必然在调用connect的地方需要使用到同步来保障线程安全，因为很可能一个线程在使用connect进行数据库操作，而另外一个线程调用closeConnection关闭链接。  
如果同步的话，也有问题，当一个线程在使用connect进行数据库操作时，同步加了锁，其他线程只能等待。  
实际上，从概念上，这里不需要同步，各个线程的数据库连接关闭互不依赖互相无关，那么如果不把connect设置成共享变量呢？技术上是可行的，当我在方法里要连接数据库再连接，用完了就关了即可。但这样会反复连接关闭数据库，性能上有问题。  
这时便是ThreadLocal的使用场景。即逻辑上不用共享变量，但性能/功能/使用上需要共享变量。  
ThreadLocal能达到在每个线程中创建变量副本。  

```plain
//数据库连接
Class A implements Runnable{
    private static ThreadLocal<Connection> connectionHolder = new ThreadLocal<Connection>() {
        public Connection initialValue() {
                return DriverManager.getConnection(DB_URL);
        }
    };

    public static Connection getConnection() {
           return connectionHolder.get();
    }
}
```

```plain
//Session管理
private static final ThreadLocal threadSession = new ThreadLocal();
public static Session getSession() throws InfrastructureException {
    Session s = (Session) threadSession.get();
    try {
        if (s == null) {
            s = getSessionFactory().openSession();
            threadSession.set(s);
        }
    } catch (HibernateException ex) {
        throw new InfrastructureException(ex);
    }
    return s;
}
```

# BlockingQueue

BlockingQueue在队列的基础上添加了多线程协作的功能：  
除了传统的queue功能之外，还提供了阻塞接口put和take，带超时功能的阻塞接口offer和poll。put会在队列满的时候阻塞，直到有空间时被唤醒；take在队列空的时候阻塞，直到有东西拿的时候才被唤醒。主要用于生产者-消费者模型。  

```plain
public static void main(String[] args)
{
    final BlockingQueue<String> bq = new ArrayBlockingQueue<String>(5);
    Runnable producerRunnable = new Runnable()
    {
        int i = 0;
        public void run()
        {
            while (true)
            {
                try
                {
                    System.out.println("我生产了一个" + i++);
                    bq.put(i + "");
                    Thread.sleep(1000);
                }
                catch (InterruptedException e)
                {
                    e.printStackTrace();
                }
            }
        }
    };
    Runnable customerRunnable = new Runnable()
    {
        public void run()
        {
            while (true)
            {
                try
                {
                    System.out.println("我消费了一个" + bq.take());
                    Thread.sleep(3000);
                }
                catch (InterruptedException e)
                {
                    e.printStackTrace();
                }
            }
        }
    };
    Thread producerThread = new Thread(producerRunnable);
    Thread customerThread = new Thread(customerRunnable);
    producerThread.start();
    customerThread.start();
}
```

```plain
我生产了一个0
我消费了一个1
我生产了一个1
我生产了一个2
我生产了一个3
我消费了一个2
我生产了一个4
我生产了一个5
我生产了一个6
我消费了一个3
我生产了一个7
我生产了一个8
我消费了一个4
我生产了一个9
我消费了一个5
我生产了一个10
我消费了一个6
我生产了一个11
我消费了一个7
```

可以观测到，由于设定的效率生产是消费的三倍，刚开始是每生产3个消费一个，后来“仓库”满了后，就只能生产等待消费，产生一个消费一个了。

# 线程池

## 线程池概述

线程池是对于手动new Thread()的优化：  
合理利用线程池能够带来三个好处。第一：降低资源消耗。通过重复利用已创建的线程降低线程创建和销毁造成的消耗。第二：提高响应速度。当任务到达时，任务可以不需要的等到线程创建就能立即执行。第三：提高线程的可管理性。线程是稀缺资源，如果无限制的创建，不仅会消耗系统资源，还会降低系统的稳定性，使用线程池可以进行统一的分配，调优和监控。但是要做到合理的利用线程池，必须对其原理了如指掌。  
使用实例  

```plain
public static void main(String[] args) {
        ExecutorService cachedThreadPool = Executors.newCachedThreadPool();
        for (int i = 0; i < 10; i++) {
            final int index = i;
            try {
                Thread.sleep(index * 1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            cachedThreadPool.execute(()-> {
                    System.out.println(index);
            });
        }
        cachedThreadPool.shutdown();
    }
```

## 新建线程池

### Executor

线程池Executor,构造函数如下  

```plain
public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue,
                              ThreadFactory threadFactory,
                              RejectedExecutionHandler handler)
```

corePoolSize - 线程池核心池的大小。  
maximumPoolSize - 线程池的最大线程数。  
keepAliveTime - 当线程数大于核心时，此为终止前多余的空闲线程等待新任务的最长时间。  
unit - keepAliveTime 的时间单位。  
workQueue - 用来储存等待执行任务的队列。  
threadFactory - 线程工厂。  
handler - 拒绝策略。

#### 关注点1 线程池大小

线程池有两个线程数的设置，一个为核心池线程数，一个为最大线程数。  
在创建了线程池后，默认情况下，线程池中并没有任何线程，等到有任务来才创建线程去执行任务，除非调用了prestartAllCoreThreads()或者prestartCoreThread()方法  
当创建的线程数等于 corePoolSize 时，会加入设置的阻塞队列。当队列满时，会创建线程执行任务直到线程池中的数量等于maximumPoolSize。

#### 关注点2 适当的阻塞队列

java.lang.IllegalStateException: Queue full

| 方法 | 抛出异常 | 返回特殊值 | 一直阻塞 | 超时退出 |
| --- | --- | --- | --- | --- |
| 插入方法 | add(e) | offer(e) | put(e) | offer(e,time,unit) |
| 移除方法 | remove() | poll() | take() | poll(time,unit) |
| 检查方法 | element() | peek() | 不可用 | 不可用 |

ArrayBlockingQueue ：一个由数组结构组成的有界阻塞队列。  
LinkedBlockingQueue ：一个由链表结构组成的有界阻塞队列。  
PriorityBlockingQueue ：一个支持优先级排序的无界阻塞队列。  
DelayQueue： 一个使用优先级队列实现的无界阻塞队列。  
SynchronousQueue： 一个不存储元素的阻塞队列。  
LinkedTransferQueue： 一个由链表结构组成的无界阻塞队列。  
LinkedBlockingDeque： 一个由链表结构组成的双向阻塞队列。

#### 关注点3 明确拒绝策略

- ThreadPoolExecutor.AbortPolicy: 丢弃任务并抛出RejectedExecutionException异常。 (默认)
- ThreadPoolExecutor.DiscardPolicy：也是丢弃任务，但是不抛出异常。
- ThreadPoolExecutor.DiscardOldestPolicy：丢弃队列最前面的任务，然后重新尝试执行任务（重复此过程）
- ThreadPoolExecutor.CallerRunsPolicy：由调用线程处理该任务

### Executors

java.util.concurrent.Executors 提供了 java.util.concurrent.Executor 接口实现来创建 Java 里的线程池。  
Java通过Executors提供四种线程池

1. newCachedThreadPool，创建一个可缓存线程池，如果线程池长度超过处理需要，可灵活回收空闲线程，若无可回收，则新建线程。
2. newFixedThreadPool，创建一个指定工作线程数量的线程池。每当提交一个任务就创建一个工作线程，如果工作线程数量达到线程池初始的最大数，则将提交的任务存入到池队列中。FixedThreadPool是一个典型且优秀的线程池，它具有线程池提高程序效率和节省创建线程时所耗的开销的优点。但是，在线程池空闲时，即线程池中没有可运行任务时，它不会释放工作线程，还会占用一定的系统资源。
3. newSingleThreadExecutor，创建一个单线程化的Executor，即只创建唯一的工作者线程来执行任务，它只会用唯一的工作线程来执行任务，保证所有任务按照指定顺序(FIFO, LIFO, 优先级)执行。如果这个线程异常结束，会有另一个取代它，保证顺序执行。单工作线程最大的特点是可保证顺序地执行各个任务，并且在任意给定的时间不会有多个线程是活动的。
4. newScheduleThreadPool，创建一个定长的线程池，而且支持定时的以及周期性的任务执行，支持定时及周期性任务执行。

## 关闭线程池

我们可以通过调用线程池的shutdown或shutdownNow方法来关闭线程池，但是它们的实现原理不同，shutdown的原理是只是将线程池的状态设置成SHUTDOWN状态，然后中断所有没有正在执行任务的线程。shutdownNow的原理是遍历线程池中的工作线程，然后逐个调用线程的interrupt方法来中断线程，所以无法响应中断的任务可能永远无法终止。shutdownNow会首先将线程池的状态设置成STOP，然后尝试停止所有的正在执行或暂停任务的线程，并返回等待执行任务的列表。

只要调用了这两个关闭方法的其中一个，isShutdown方法就会返回true。当所有的任务都已关闭后,才表示线程池关闭成功，这时调用isTerminaed方法会返回true。至于我们应该调用哪一种方法来关闭线程池，应该由提交到线程池的任务特性决定，通常调用shutdown来关闭线程池，如果任务不一定要执行完，则可以调用shutdownNow。
