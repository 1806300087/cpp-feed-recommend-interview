# C++后台开发 - 浏览器信息流推荐系统 面试知识库

> **职位定位**: 浏览器信息流推荐后台开发 | C++开发 | 4年工作经验
> **创建时间**: 2024年
> **维护**: 持续更新

---

## 📚 目录

1. [推荐系统核心知识](#推荐系统核心知识)
2. [C++后台开发](#cpp后台开发)
3. [系统设计与架构](#系统设计与架构)
4. [算法与数据结构](#算法与数据结构)
5. [性能优化](#性能优化)
6. [面试真题](#面试真题)

---

## 推荐系统核心知识

### 1. 推荐算法

#### 协同过滤 (Collaborative Filtering)
- **User-based CF**: 基于用户的协同过滤
  - 找相似用户
  - 推荐相似用户喜欢的内容
  
- **Item-based CF**: 基于物品的协同过滤  
  - 找相似物品
  - 推荐与用户历史行为相似的物品

#### 内容推荐 (Content-Based)
- 特征提取
- TF-IDF
- 词向量 (Word2Vec, FastText)

#### 深度学习推荐
- **Wide & Deep**
- **DeepFM**
- **DIN** (Deep Interest Network)
- **DIEN** (Deep Interest Evolution Network)

### 2. 信息流排序

#### Ranking模型
- **LR** (Logistic Regression)
- **GBDT + LR**
- **深度学习排序模型**

#### 特征工程
- 用户特征
  - 人口统计学特征
  - 行为特征
  - 兴趣标签
  
- 物品特征
  - 内容特征
  - 统计特征
  - 质量分

- 交叉特征
  - 用户-物品交叉
  - 场景特征

### 3. 召回策略

#### 多路召回
- 协同过滤召回
- 内容召回
- 热门召回
- 兴趣标签召回
- 实时行为召回

### 4. 在线服务架构

```
用户请求
  ↓
特征提取
  ↓
多路召回 (并行)
  ↓
粗排 (轻量模型)
  ↓
精排 (深度模型)
  ↓
重排 (规则+策略)
  ↓
返回结果
```

---

## C++后台开发

### 1. C++核心知识

#### 内存管理
- 智能指针 (`shared_ptr`, `unique_ptr`, `weak_ptr`)
- 内存泄漏检测
- 对象生命周期管理
- RAII原则

#### 多线程编程
- `std::thread`
- 互斥锁 (`mutex`, `recursive_mutex`)
- 条件变量 (`condition_variable`)
- 原子操作 (`atomic`)
- 线程池实现

#### STL容器
- `vector` vs `list` vs `deque`
- `map` vs `unordered_map`
- 容器性能对比
- 迭代器失效问题

#### C++11/14/17/20新特性
- Lambda表达式
- 右值引用与移动语义
- `auto` 和 `decltype`
- 变参模板
- `constexpr`
- 协程 (C++20)

### 2. 高性能编程

#### 性能优化
```cpp
// 减少拷贝
std::vector<Data> getData() {
    std::vector<Data> result;
    // ... 填充数据
    return result; // RVO/NRVO优化
}

// 使用emplace_back代替push_back
vec.emplace_back(arg1, arg2); // 原地构造

// 使用reserve预分配
vec.reserve(expected_size);

// 避免不必要的临时对象
```

#### 缓存友好代码
- 数据局部性
- 避免cache miss
- 结构体对齐

#### 并发编程最佳实践
- 无锁编程
- Lock-free数据结构
- 减少锁粒度

### 3. 网络编程

#### 常用网络库
- **libevent**: 事件驱动
- **libev**: 轻量级事件循环
- **boost::asio**: 异步I/O
- **muduo**: 高性能网络库

#### I/O多路复用
- `select`
- `poll`  
- `epoll` (Linux)
- `kqueue` (BSD/macOS)

#### Reactor模式
```
EventLoop (事件循环)
  ↓
Poller (I/O多路复用)
  ↓
Channel (事件分发)
  ↓
Handler (业务处理)
```

---

## 系统设计与架构

### 1. 信息流推荐系统架构

#### 整体架构
```
┌─────────────┐
│  浏览器端    │
└──────┬──────┘
       │ HTTP/gRPC
┌──────▼──────┐
│  API Gateway │
└──────┬──────┘
       │
┌──────▼──────┐
│  推荐服务    │
├─────────────┤
│ • 特征服务  │
│ • 召回服务  │
│ • 排序服务  │
│ • 策略服务  │
└──────┬──────┘
       │
┌──────▼──────┐
│  存储层     │
├─────────────┤
│ • Redis     │
│ • MySQL     │
│ • MongoDB   │
└─────────────┘
```

#### 微服务架构
- 服务发现 (ZooKeeper, Consul, Etcd)
- 负载均衡
- 熔断降级
- 限流

### 2. 高可用设计

#### 缓存策略
- 多级缓存
  - 本地缓存 (LRU)
  - 分布式缓存 (Redis)
  
- 缓存更新策略
  - Cache Aside
  - Read/Write Through
  - Write Behind

#### 降级策略
- 召回降级: 减少召回路数
- 排序降级: 使用简单模型
- 兜底策略: 热门推荐

### 3. 性能指标

#### QPS/TPS
- 优化目标: >10,000 QPS

#### 延迟
- P99 < 100ms
- P50 < 50ms

#### 可用性
- 99.99% (4个9)

---

## 算法与数据结构

### 1. 常用数据结构

#### 哈希表
- 实现原理
- 哈希冲突解决 (开放寻址, 链表法)
- C++ `unordered_map` 实现

#### 跳表 (Skip List)
- Redis的`zset`实现
- 平均 O(log n) 查询

#### B+树
- 数据库索引结构
- 范围查询友好

#### 布隆过滤器 (Bloom Filter)
- 去重
- 缓存穿透防护

### 2. 常见算法

#### 排序算法
- 快排: O(n log n)
- 归并: 稳定排序
- 堆排序

#### 推荐算法实现
- Top-K问题 (堆, 快速选择)
- 相似度计算 (余弦相似度, 皮尔逊相关系数)

---

## 性能优化

### 1. CPU优化
- 减少分支预测失败
- 循环展开
- SIMD指令

### 2. 内存优化
- 对象池
- 内存对齐
- 减少内存碎片

### 3. I/O优化
- 批量操作
- 异步I/O
- 零拷贝 (sendfile, mmap)

### 4. 数据库优化
- 索引优化
- 查询优化
- 分库分表

---

## 面试真题

### 1. 系统设计题

#### 设计一个信息流推荐系统
**考察点**:
- 架构设计能力
- 推荐算法理解
- 性能优化
- 高可用设计

**答题思路**:
1. 需求分析
   - DAU, QPS
   - 延迟要求
   - 推荐效果指标

2. 架构设计
   - 离线: 模型训练, 特征计算
   - 近线: 用户画像更新
   - 在线: 召回+排序

3. 关键技术
   - 多路召回
   - 深度学习排序
   - A/B测试

### 2. C++编程题

#### 实现LRU Cache
```cpp
class LRUCache {
private:
    int capacity;
    std::list<std::pair<int, int>> cache;
    std::unordered_map<int, std::list<std::pair<int, int>>::iterator> map;
    
public:
    LRUCache(int capacity) : capacity(capacity) {}
    
    int get(int key) {
        if (map.find(key) == map.end()) {
            return -1;
        }
        auto it = map[key];
        int value = it->second;
        cache.erase(it);
        cache.push_front({key, value});
        map[key] = cache.begin();
        return value;
    }
    
    void put(int key, int value) {
        if (map.find(key) != map.end()) {
            cache.erase(map[key]);
        }
        cache.push_front({key, value});
        map[key] = cache.begin();
        if (cache.size() > capacity) {
            auto last = cache.back();
            map.erase(last.first);
            cache.pop_back();
        }
    }
};
```

#### 实现线程安全的单例模式
```cpp
class Singleton {
private:
    Singleton() = default;
    ~Singleton() = default;
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;
    
public:
    static Singleton& getInstance() {
        static Singleton instance; // C++11保证线程安全
        return instance;
    }
};
```

### 3. 算法题

#### Top K问题
**题目**: 给定100亿个数,找出最大的1000个数

**解法1**: 最小堆
```cpp
std::priority_queue<int, std::vector<int>, std::greater<int>> minHeap;

for (int num : nums) {
    if (minHeap.size() < k) {
        minHeap.push(num);
    } else if (num > minHeap.top()) {
        minHeap.pop();
        minHeap.push(num);
    }
}
```

**解法2**: 快速选择算法
- 平均O(n)时间复杂度

### 4. 推荐系统题

#### 如何解决冷启动问题?
**答案**:
1. **用户冷启动**
   - 新用户引导(收集偏好)
   - 热门推荐
   - 人口统计学推荐

2. **物品冷启动**
   - 内容特征推荐
   - 少量流量试探
   - 编辑精选

3. **系统冷启动**
   - 专家规则
   - 迁移学习

#### 如何处理数据倾斜?
**答案**:
1. 热点检测
2. 加盐打散
3. 二次聚合
4. 本地缓存热点数据

---

## 📖 学习资源

### 推荐系统
- 论文: [Deep Learning Recommendation Model (DLRM)](https://arxiv.org/abs/1906.00091)
- 书籍: 《推荐系统实践》 项亮
- 课程: Coursera - Recommender Systems

### C++
- 书籍: 
  - 《C++ Primer》
  - 《Effective C++》
  - 《More Effective C++》
  - 《C++ Concurrency in Action》
  
- 在线资源:
  - [cppreference.com](https://en.cppreference.com/)
  - [CppCon YouTube频道](https://www.youtube.com/user/CppCon)

### 系统设计
- 《大规模分布式存储系统》
- 《高性能MySQL》
- System Design Primer (GitHub)

---

## ✅ 面试准备清单

### 技术准备
- [ ] 复习C++核心知识
- [ ] 刷LeetCode算法题 (100+)
- [ ] 准备系统设计案例 (3-5个)
- [ ] 整理项目经验 (STAR法则)
- [ ] 了解目标公司技术栈

### 行为面试
- [ ] 准备自我介绍 (1-3分钟)
- [ ] 项目难点与亮点
- [ ] 团队协作经历
- [ ] 职业规划

### 反问环节
- 团队规模和技术栈
- 业务场景和挑战
- 成长空间和晋升路径

---

## 🔗 优质GitHub项目

### 推荐系统
- [facebookresearch/dlrm](https://github.com/facebookresearch/dlrm) - Facebook深度学习推荐模型
- [recommenders](https://github.com/microsoft/recommenders) - Microsoft推荐系统最佳实践

### C++项目
- [muduo](https://github.com/chenshuo/muduo) - C++网络库
- [folly](https://github.com/facebook/folly) - Facebook C++库
- [abseil-cpp](https://github.com/abseil/abseil-cpp) - Google C++库

### 面试准备
- [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) - 技术面试必备知识
- [interview](https://github.com/huihut/interview) - C++面试知识总结
- [system-design-primer](https://github.com/donnemartin/system-design-primer) - 系统设计

---

**持续更新中...**

*最后更新: 2024年*
