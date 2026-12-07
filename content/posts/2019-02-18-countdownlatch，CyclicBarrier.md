---
title: "countdownlatch，CyclicBarrier"
date: 2019-02-18T17:39:03+08:00
tags:
  - "多线程"
categories:
  - "技术"
source: https://arvenseyz.github.io/2019/02/18/2-18技术笔记/
---

# countdownlatch

官方解释：CountDownLatch是一个同步的辅助类，允许一个或多个线程，等待其他一组线程完成操作，再继续执行。

例子：在玩LOL英雄联盟时会出现十个人不同加载状态，游戏系统自动等待所有玩家的状态都准备好，才展现游戏画面。

```java
public class CountDownLatchTst {
    public static void main(String[] args) throws InterruptedException {
        CountDownLatch latch = new CountDownLatch(10);
        for (int i = 0; i < 10; i++) {
            int finalI = i;
            new Thread(() -> {
                try {
                    System.out.println(finalI);
                    Thread.sleep((long) Math.random() * 1000 * 3);
                    System.out.println(finalI+"ok");
                    latch.countDown();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }).start();
        }
        latch.await();
        System.out.println("ok");
    }
}
```

countDown()计数器减一，await()等待计数器归零。

#

# CyclicBarrier

所有线程先依次完成任务一，等待所有线程完成任务一后，再同时开始任务二。

```java
 class UpCar implements Runnable{
        private CyclicBarrier cyclicBarrier ;
        private int name;
        UpCar(CyclicBarrier cyclicBarrier,int name){
            this.cyclicBarrier=cyclicBarrier;
            this.name=name;
        }
        @Override
        public void run() {
            try {
                Thread.sleep((long) Math.random()*1000*5);
                System.out.println(name+"刷卡");
                cyclicBarrier.await();
            } catch (InterruptedException | BrokenBarrierException e) {
                e.printStackTrace();
            }
        }
    }


     class GoPark implements Runnable{
        @Override
        public void run() {
            System.out.println("出发");
        }
    }
public class CyclicBarrierTst {
    public static void main(String[] args) {
        CyclicBarrier cyclicBarrier = new CyclicBarrier(3,new GoPark());
        ExecutorService executorService = Executors.newFixedThreadPool(3);
        executorService.submit(new Thread(new UpCar(cyclicBarrier,1)));
        executorService.submit(new Thread(new UpCar(cyclicBarrier,2)));
        executorService.submit(new Thread(new UpCar(cyclicBarrier,3)));
        executorService.shutdown();
    }
}
```

首先是三个人上车，都上车后，出发。
