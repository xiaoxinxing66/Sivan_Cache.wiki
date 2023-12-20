## 定期删除策略问题

我们的定期删除策略其实存在一些缺点，比如说我们遍历100次，每次最多只能淘汰100个过期的key，但是如果这100个都没过期，真正需要淘汰的key没有遍历到，这样就出现问题了。

因为key的遍历很多都是无效的，所以这里我们考虑时间层面的遍历。

## 时间层面遍历

- 思路

  我们每次 put 放入过期元素时，**根据过期时间对元素进行排序，相同的过期时间的 Keys 放在一起。**

  优点：定时遍历的时候，如果时间不到当前时间，就可以直接返回了，大大降低无效遍历。

  缺点：考虑到惰性删除问题，还是需要存储以删除信息作为 key 的 map 关系，这样内存基本翻倍。

### 根据过期时间排序

这里我们使用TreeMap这种数据结构，可以帮助我们根据过期时间进行排序

```java
public class CacheExpireSort<K,V> implements ICacheExpire<K,V> {

    /**
     * 单次清空的数量限制
     */
    private static final int LIMIT = 100;

    /**
     * 排序缓存存储
     *
     * 使用按照时间排序的缓存处理。
     */
    private final Map<Long, List<K>> sortMap = new TreeMap<>(new Comparator<Long>() {
        @Override
        public int compare(Long o1, Long o2) {
            return (int) (o1-o2);
        }
    });

    /**
     * 过期 map
     *
     * 空间换时间
     */
    private final Map<K, Long> expireMap = new HashMap<>();

    /**
     * 缓存实现
     */
    private final ICache<K,V> cache;

}
```

### 添加元素

每次存入新元素时，同时放入 sortMap 和 expireMap。

其中sortMap就是我们的定时删除需要的Map，expireMap是我们的过期删除需要的map

```java
@Override
public void expire(K key, long expireAt) {
    List<K> keys = sortMap.get(expireAt);
    if(keys == null) {
        keys = new ArrayList<>();
    }
    keys.add(key);
    // 设置对应的信息
    sortMap.put(expireAt, keys);
    expireMap.put(key, expireAt);
}
```

### 执行定时任务

还是创建一个线程执行类

```java
/**
 * 线程执行类
 */
private static final ScheduledExecutorService EXECUTOR_SERVICE = Executors.newSingleThreadScheduledExecutor();

public CacheExpireSort(ICache<K, V> cache) {
    this.cache = cache;
    this.init();
}
/**
 * 初始化任务
 */
private void init() {
    EXECUTOR_SERVICE.scheduleAtFixedRate(new ExpireThread(), 100, 100, TimeUnit.MILLISECONDS);
}
```

然后执行我们的ExpireThread，继承的是Runnable

```java
/**
 * 定时执行任务
 */
private class ExpireThread implements Runnable {
    @Override
    public void run() {
        //1.判断是否为空
        if(MapUtil.isEmpty(sortMap)) {
            return;
        }
        //2. 获取 key 进行处理
        int count = 0;
        for(Map.Entry<Long, List<K>> entry : sortMap.entrySet()) {
            final Long expireAt = entry.getKey();
            List<K> expireKeys = entry.getValue();
            // 判断队列是否为空
            if(CollectionUtil.isEmpty(expireKeys)) {
                sortMap.remove(expireAt);
                continue;
            }
            if(count >= LIMIT) {
                return;
            }
            // 删除的逻辑处理
            long currentTime = System.currentTimeMillis();
            if(currentTime >= expireAt) {
                Iterator<K> iterator = expireKeys.iterator();
                while (iterator.hasNext()) {
                    K key = iterator.next();
                    // 先移除本身
                    iterator.remove();
                    expireMap.remove(key);
                    // 再移除缓存，后续可以通过惰性删除做补偿
                    cache.remove(key);
                    count++;
                }
            } else {
                // 直接跳过，没有过期的信息
                return;
            }
        }
    }
}
```

删除时，我们需要从三个地方删除key，分别是sortMap【定期删除策略Map】，expireMap【惰性删除策略Map】，cache【缓存中的Map】

## 小结

这里两种方法各有优缺点，具体使用那种还是要看使用场景。

其实后续可以考虑看一看Redis是怎么实现的，仿照Redis来实现一下。

