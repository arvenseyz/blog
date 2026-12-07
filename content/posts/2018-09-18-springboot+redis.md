---
title: "springboot+redis"
date: 2018-09-18T15:57:28+08:00
tags:
  - "redis"
  - "springboot"
categories:
  - "技术"
source: https://arvenseyz.github.io/2018/09/18/9-18技术笔记/
---

# redis对比mongodb

mongodb擅长处理类json格式的数据，适用于大的，日益增长的数据集，比如日志，通知等等。  
redis擅长稳定的数据库，数据为key-value类型，检索时方式是通过key值找到value。

# RedisTemplate

Springboot封装过了对redis的操作，先生成一个ops，然后操作。可以用bound先绑定key，再后续操作。  
StringRedisTemplate继承RedisTemplate。但两者数据不共同。

使用RedisTemplate实现定时锁  

```plain
ValueOperations<String,User> valueOperations=redisTemplate.opsForValue();
if(redisTemplate.hasKey(user.getUserId().toString())) {
    System.out.println("被锁");
    return null;
}
else {
    valueOperations.set(user.getUserId().toString(), user, 1, TimeUnit.MINUTES);
    User as = (User) valueOperations.get(user.getUserId().toString());
    return as;
}
```

# 基于注解

- @CacheConfig(cacheNames = “user”)类注解，里面写了缓存名，这样方法注解可以不用制定缓存名。
- @Cacheable(value=”accountCache”)，这个注释的意思是，当调用这个方法的时候，会从一个名叫 accountCache 的缓存中查询，如果没有，则执行实际的方法（即查询数据库），并将执行的结果存入缓存中，否则返回缓存中的对象。这里的缓存中的 key 就是参数 userName，value 就是 Account 对象。
- @CachePut(key = “#user.userId”) #标识符，区别是一定执行，保证缓存和数据库同步
- @CacheEvict的作用主要针对方法配置，能够根据一定的条件对缓存进行清空
- @Caching有时候我们可能组合多个Cache注解使用；比如用户新增成功后，我们要添加id–>user；username—>user；email—>user的缓存；此时就需要@Caching组合多个注解标签了

# 配置

主要配置有key生成策略，缓存管理器，序列化方式  

```plain
public class RedisConfig extends CachingConfigurerSupport{

    //缓存管理器
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        return RedisCacheManager.builder(factory).build();
    }
    //自定义缓存key生成策略
    @Bean
    public KeyGenerator keyGenerator() {
        return new KeyGenerator(){
            @Override
            public Object generate(Object target, java.lang.reflect.Method method, Object... params) {
                StringBuffer sb = new StringBuffer();
                sb.append(target.getClass().getName());
                sb.append(method.getName());
                for(Object obj:params){
                    sb.append(obj.toString());
                }
                System.out.println("调用Redis生成key："+sb.toString());
                return sb.toString();
            }
        };
    }
    /**
     * RedisTemplate配置
     *
     * @param redisConnectionFactory
     * @return
     */
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory redisConnectionFactory ) {
        //设置序列化
        Jackson2JsonRedisSerializer jackson2JsonRedisSerializer = new Jackson2JsonRedisSerializer(Object.class);
        ObjectMapper om = new ObjectMapper();
        om.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        om.enableDefaultTyping(ObjectMapper.DefaultTyping.NON_FINAL);
        jackson2JsonRedisSerializer.setObjectMapper(om);
        //配置redisTemplate
        RedisTemplate<String, Object> redisTemplate = new RedisTemplate<String, Object>();
        redisTemplate.setConnectionFactory(redisConnectionFactory);
        RedisSerializer stringSerializer = new StringRedisSerializer();
        redisTemplate.setKeySerializer(stringSerializer);//key序列化
        redisTemplate.setValueSerializer(jackson2JsonRedisSerializer);//value序列化
        redisTemplate.setHashKeySerializer(stringSerializer);//Hash key序列化
        redisTemplate.setHashValueSerializer(jackson2JsonRedisSerializer);//Hash value序列化
        redisTemplate.afterPropertiesSet();
        return redisTemplate;
    }
}
```
