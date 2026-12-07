---
title: "springboot+rabbitMQ"
date: 2018-09-27T10:56:07+08:00
tags:
  - "消息队列"
  - "springboot"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/27/9-27技术笔记/
---

# rabbitMQ

RabbitMQ 即一个消息队列，主要是用来实现应用程序的异步和解耦，同时也能起到消息缓冲，消息分发的作用。RabbitMQ使用的是AMQP协议，它是一种二进制协议。默认启动端口 5672。

# 使用方法

1. 启动类注解@EnableRabbit，配置文件配置端口账号密码等属性。
2. 配置类基础配置为队列，高级配置包括交换机，绑定，消息监视容器
  ```plain
  @Configuration
  public class RabbitMQConfig {

   public static final String QUEUE_NAME = "spring-boot";
   public static final String QUEUE_EXCHANGE_NAME = "spring-boot-exchange";
  /*
  队列
  */
   @Bean
   public Queue queue() {
       // 是否持久化
       boolean durable = true;
       // 仅创建者可以使用的私有队列，断开后自动删除
       boolean exclusive = false;
       // 当所有消费客户端连接断开后，是否自动删除队列
       boolean autoDelete = false;
       return new Queue(QUEUE_NAME, durable, exclusive, autoDelete);
   }
  /*
  交换机
  */
   @Bean
   public TopicExchange exchange() {
       // 是否持久化
       boolean durable = true;
       // 当所有消费客户端连接断开后，是否自动删除队列
       boolean autoDelete = false;
       return new TopicExchange(QUEUE_EXCHANGE_NAME, durable, autoDelete);
   }
  /*
  绑定
  */
   @Bean
   public Binding binding(Queue queue, TopicExchange exchange) {
       return BindingBuilder.bind(queue).to(exchange).with(QUEUE_NAME);
   }
  /*
  消息监视容器
  对于接受消息：首先需要创建一个消息监听容器，然后把我们的接受者注册到该容器中，这样，队列中有信息，那么就会调用接收者的对应的方法。
  如代码 container.setMessageListener(listenerAdapter);
  其中，MessageListenerAdapter 可以看做是 我们接收者的一个包装类，new MessageListenerAdapter(receiver, "receiveMessage");
  指明了如果有消息来，那么调用接收者哪个方法进行处理。
  */
   @Bean
   SimpleMessageListenerContainer container(ConnectionFactory connectionFactory,
                                            MessageListenerAdapter listenerAdapter) {
       SimpleMessageListenerContainer container = new SimpleMessageListenerContainer();
       container.setConnectionFactory(connectionFactory);
       container.setQueueNames(QUEUE_NAME);
       container.setMessageListener(listenerAdapter);
       return container;
   }

   @Bean
   MessageListenerAdapter listenerAdapter(Receiver receiver) {
       return new MessageListenerAdapter(receiver, "receiveMessage");
   }
  }
  ```
3. 发送消息，使用AmqpTemplate
  ```plain
  @Service
  public class MessageService {
   @Autowired
   private AmqpTemplate rabbitTemplate;
   public void send(){
       rabbitTemplate.convertAndSend("m_queue","hello");
   }
  }
  ```
4. 接受消息，使用方法注解@RabbitListener;@RabbitHandler让接受者监听多个队列。
  ```plain
  public class MessageReceiveService {
   @Autowired
   private AmqpTemplate rabbitTemplate;
   @RabbitListener(queues = "m_queue")
   public void receiveMessage(String message) {
       System.out.println("Received <" + message + ">");
   }
  }
  ```

# 交换机类型

1. Default Exchange 这种是特殊的Direct Exchange，是rabbitmq内部默认的一个交换机。该交换机的name是空字符串，所有queue都默认binding 到该交换机上。所有binding到该交换机上的queue，routing-key都和queue的name一样。
2. Topic Exchange 通配符交换机，exchange会把消息发送到一个或者多个满足通配符规则的routing-key的queue。其中_表号匹配一个word，#匹配多个word和路径，路径之间通过.隔开。如满足a.__.c的routing-key有a.hello.c；满足#.hello的routing-key有a.b.c.helo。
3. Fanout Exchange 扇形交换机，该交换机会把消息发送到所有binding到该交换机上的queue。这种是publisher/subcribe模式。用来做广播最好。所有该exchagne上指定的routing-key都会被ignore掉
4. Header Exchange 设置header attribute参数类型的交换机。
