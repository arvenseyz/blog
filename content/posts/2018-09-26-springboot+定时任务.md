---
title: "springboot+定时任务"
date: 2018-09-26T15:18:41+08:00
tags:
  - "springboot"
  - "quartz"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/26/9-26技术笔记/
---

# 定时任务

springboot内嵌了定时任务的简单实现，而使用Quartz可以实现较复杂的定时任务。

# springboot实现

1. 在Application启动类上使用@EnableScheduling注解，表示使用定时任务。
2. 定时任务方法上使用注解 @Scheduled(cron = “0/5   *“)，则为定时任务。
3. 定时任务是单线程的，多线程多任务需要注册线程池。

```plain
@Configuration
@EnableAsync
public class AsyncConfig {
    private int corePoolSize = 10;
    private int maxPoolSize = 200;
    private int queueCapacity = 10;
    @Bean
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(corePoolSize);
        executor.setMaxPoolSize(maxPoolSize);
        executor.setQueueCapacity(queueCapacity);
        executor.initialize();
        return executor;
    }
}
```

1. 之后在定时任务类上，使用@Async注解，多定时任务异步多线程。

# Quartz

1.定时任务类应继承自QuartzJobBean  

```plain
public class QuartzTestTask extends QuartzJobBean{
    private String name;
    public void setName(String name){
        this.name = name;
    }
    @Override
    protected void executeInternal(org.quartz.JobExecutionContext jobExecutionContext) throws JobExecutionException {
        System.out.println(String.format("Hello %s!", name));
    }
}
```

1. 其配置类中设置其属性和定时时间等设置

```plain
@Configuration
public class QuartzTestScheduler {
    @Bean
    public JobDetail QuartzTestTaskDetail(){
        return JobBuilder.newJob(QuartzTestTask.class).withIdentity("QuartzTestTask")
                .usingJobData("name", "World").storeDurably().build();
    }
    @Bean
    public Trigger sampleJobTrigger() {
        CronScheduleBuilder cronScheduleBuilder = CronScheduleBuilder.cronSchedule("0/6 * * * * ?");
        SimpleScheduleBuilder scheduleBuilder = SimpleScheduleBuilder.simpleSchedule()
                .withIntervalInSeconds(2).repeatForever();

        return TriggerBuilder.newTrigger().forJob(QuartzTestTaskDetail())
                .withIdentity("QuartzTestTrigger").withSchedule(scheduleBuilder).build();
    }
}
```

# cron表达式

在线生成器[http://cron.qqe2.com/](http://cron.qqe2.com/)  
具体细节[https://www.cnblogs.com/javahr/p/8318728.html](https://www.cnblogs.com/javahr/p/8318728.html)
