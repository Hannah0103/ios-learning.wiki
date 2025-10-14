
iOS GCD | Android 对应方案
-- | --
dispatch_async(main_queue) | Handler(Looper.getMainLooper()).post()
dispatch_async(global_queue) | ExecutorService.submit()
dispatch_after | Handler.postDelayed()
dispatch_once | synchronized + volatile
dispatch_apply | CompletableFuture.allOf()
dispatch_group | CountDownLatch / CompletableFuture



## GCD (Grand Central Dispatch)
**1. 队列类型**
```
// 主队列（串行，主线程）
dispatch_queue_t mainQueue = dispatch_get_main_queue();

// 全局并发队列（并发，后台线程）
dispatch_queue_t globalQueue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);

// 自定义串行队列（串行，后台线程）
dispatch_queue_t serialQueue = dispatch_queue_create("com.example.serial", DISPATCH_QUEUE_SERIAL);

// 自定义并发队列（并发，后台线程）
dispatch_queue_t concurrentQueue = dispatch_queue_create("com.example.concurrent", DISPATCH_QUEUE_CONCURRENT);
```

**2. 异步执行**
```
// 异步执行耗时任务
NSLog(@"1. 开始");
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
   NSLog(@"3. 异步任务执行（子线程）");
    // 耗时操作
    NSData *data = [self downloadLargeFile];
    NSLog(@"4. 异步任务完成");

    // 回到主线程更新 UI
    dispatch_async(dispatch_get_main_queue(), ^{
        [self updateUIWithData:data];
    });
});
NSLog(@"2. 立即执行，不等待异步任务");

// 输出顺序：1 -> 2 -> 3 -> 4
```

**3. 同步执行**
```
// 同步执行（会阻塞当前线程）
dispatch_sync(serialQueue, ^{
      NSLog(@"同步任务");
    [self criticalOperation];
});
NSLog(@"等待任务完成后执行"); 

// 注意：不要在主线程同步执行主队列任务（死锁）
// dispatch_sync(dispatch_get_main_queue(), ^{}); // 死锁！
```

**4. 延迟执行**
```
// 延迟执行（异步）
dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(2.0 * NSEC_PER_SEC)), 
               dispatch_get_main_queue(), ^{
    NSLog(@"2秒后执行");
});
```

**5.一次性执行(同步)**
```
// 确保代码只执行一次（线程安全的单例模式）
static dispatch_once_t onceToken;
dispatch_once(&onceToken, ^{
    NSLog(@"只执行一次");
    // 初始化单例对象
});
```

**6. 批量任务处理(同步)**
```
// dispatch_apply：并发执行多个相似任务
dispatch_apply(10, dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^(size_t index) {
    NSLog(@"处理第 %zu 个任务", index);
});
NSLog(@"所有任务完成"); // 等待所有任务完成后执行
```

**7. 组任务管理**
```
// 创建调度组
dispatch_group_t group = dispatch_group_create();

// 添加任务到组
dispatch_group_async(group, dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    NSLog(@"任务1");
});

dispatch_group_async(group, dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    NSLog(@"任务2");
});

// 1. 等待组内所有任务完成，这个是异步的
dispatch_group_notify(group, dispatch_get_main_queue(), ^{
    NSLog(@"所有任务完成");
});

// 2. 另外一个同步方法，阻塞当前线程，等待组内所有任务完成
dispatch_group_wait(group, DISPATCH_TIME_FOREVER);
```

**8.手动管理组任务**
```
dispatch_group_t group = dispatch_group_create();

// 手动进入组
dispatch_group_enter(group);
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    // 异步任务
    [self networkRequest:^{
        dispatch_group_leave(group); // 手动离开组
    }];
});

dispatch_group_notify(group, dispatch_get_main_queue(), ^{
    NSLog(@"异步任务完成");
});
```

**9.栅栏函数**
```
dispatch_queue_t concurrentQueue = dispatch_queue_create("concurrent", DISPATCH_QUEUE_CONCURRENT);

dispatch_async(concurrentQueue, ^{ NSLog(@"任务1"); });
dispatch_async(concurrentQueue, ^{ NSLog(@"任务2"); });

// 栅栏：等待前面任务完成，阻止后面任务执行
dispatch_barrier_async(concurrentQueue, ^{
    NSLog(@"栅栏任务");
});

dispatch_async(concurrentQueue, ^{ NSLog(@"任务3"); });
// 执行顺序：任务1、任务2 -> 栅栏任务 -> 任务3
```

**10.信号量**
```
// 创建信号量
dispatch_semaphore_t semaphore = dispatch_semaphore_create(2); // 允许2个并发

for (int i = 0; i < 10; i++) {
    dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
        dispatch_semaphore_wait(semaphore, DISPATCH_TIME_FOREVER); // 等待信号
        
        NSLog(@"执行任务 %d", i);
        [NSThread sleepForTimeInterval:1];
        
        dispatch_semaphore_signal(semaphore); // 释放信号
    });
}
```

## NSOperation 和 NSOperationQueue
```
// 创建操作队列
NSOperationQueue *operationQueue = [[NSOperationQueue alloc] init];
operationQueue.maxConcurrentOperationCount = 3; // 最大并发数

// 添加 Block 操作
[operationQueue addOperationWithBlock:^{
    // 耗时操作
    [self processData];
}];

// 添加自定义操作
NSOperation *operation = [[NSInvocationOperation alloc] 
    initWithTarget:self 
    selector:@selector(doWork) 
    object:nil];
[operationQueue addOperation:operation];
```

**操作依赖**
```
NSOperation *operation1 = [NSBlockOperation blockOperationWithBlock:^{
    NSLog(@"操作1");
}];

NSOperation *operation2 = [NSBlockOperation blockOperationWithBlock:^{
    NSLog(@"操作2");
}];

// 设置依赖：operation2 依赖 operation1
[operation2 addDependency:operation1];

[operationQueue addOperation:operation1];
[operationQueue addOperation:operation2];
// 输出顺序：操作1 -> 操作2
```

**自定义 NSOperation**
```
@interface CustomOperation : NSOperation
@end

@implementation CustomOperation

- (void)main {
    if (self.isCancelled) return;
    
    // 执行具体任务
    for (int i = 0; i < 100; i++) {
        if (self.isCancelled) break;
        
        // 模拟工作
        [NSThread sleepForTimeInterval:0.1];
        NSLog(@"进度：%d%%", i);
    }
}

@end

```

## NSThread 直接使用
**1. 创建和启动线程**
```
// 方式1：detachNewThreadSelector
[NSThread detachNewThreadSelector:@selector(backgroundTask) 
                         toTarget:self 
                       withObject:nil];

// 方式2：创建线程对象
NSThread *thread = [[NSThread alloc] initWithTarget:self 
                                            selector:@selector(backgroundTask) 
                                              object:nil];
[thread start];

// 方式3：performSelectorInBackground
[self performSelectorInBackground:@selector(backgroundTask) withObject:nil];
```

**2. 线程间通信**
```
- (void)backgroundTask {
    // 子线程执行
    NSData *result = [self processData];
    
    // 回到主线程
    [self performSelectorOnMainThread:@selector(updateUI:) 
                           withObject:result 
                        waitUntilDone:NO];
}

- (void)updateUI:(NSData *)data {
    // 主线程更新 UI
    self.imageView.image = [UIImage imageWithData:data];
}
```

### 线程安全
1. @synchronized 同步锁
```
@interface Counter : NSObject
@property (nonatomic, assign) NSInteger count;
@end

@implementation Counter

- (void)increment {
    @synchronized(self) {
        self.count++;
    }
}

- (NSInteger)getCount {
    @synchronized(self) {
        return self.count;
    }
}

@end
```

2. NSLock
```
@interface SafeCounter : NSObject
@property (nonatomic, strong) NSLock *lock;
@property (nonatomic, assign) NSInteger count;
@end

@implementation SafeCounter

- (instancetype)init {
    if (self = [super init]) {
        _lock = [[NSLock alloc] init];
    }
    return self;
}

- (void)increment {
    [self.lock lock];
    self.count++;
    [self.lock unlock];
}

@end
```

3. dispatch_semaphore
```
// 信号量控制并发数
dispatch_semaphore_t semaphore = dispatch_semaphore_create(2); // 最多2个并发

for (int i = 0; i < 10; i++) {
    dispatch_async(globalQueue, ^{
        dispatch_semaphore_wait(semaphore, DISPATCH_TIME_FOREVER);
        
        // 执行任务
        [self performTask:i];
        
        dispatch_semaphore_signal(semaphore);
    });
}
```

## 实际应用场景
1. 网络请求
```
- (void)loadDataFromServer {
    dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
        // 网络请求
        NSData *data = [NSData dataWithContentsOfURL:self.url];
        
        dispatch_async(dispatch_get_main_queue(), ^{
            // 更新 UI
            [self.tableView reloadData];
        });
    });
}
```

2. 图片处理
```
- (void)processImages:(NSArray *)images {
    NSOperationQueue *queue = [[NSOperationQueue alloc] init];
    queue.maxConcurrentOperationCount = 3;
    
    for (UIImage *image in images) {
        [queue addOperationWithBlock:^{
            UIImage *processedImage = [self applyFilterToImage:image];
            
            [[NSOperationQueue mainQueue] addOperationWithBlock:^{
                [self displayProcessedImage:processedImage];
            }];
        }];
    }
}
```
==========================================
## Android对比：
**1. Handler + Looper（最接近 GCD）**
```
// 类似 dispatch_async 到主队列
Handler mainHandler = new Handler(Looper.getMainLooper());
mainHandler.post(new Runnable() {
    @Override
    public void run() {
        // 在主线程执行，更新 UI
        textView.setText("更新界面");
    }
});
```

**2. 后台线程执行**
```
// 类似 dispatch_async 到全局队列
Handler backgroundHandler = new Handler(Looper.getMainLooper());
new Thread(new Runnable() {
    @Override
    public void run() {
        // 后台线程执行
        String result = performNetworkRequest();
        
        // 切回主线程
        backgroundHandler.post(new Runnable() {
            @Override
            public void run() {
                textView.setText(result);
            }
        });
    }
}).start();
```

**3.HandlerThread（自定义队列）**
```
// 类似自定义串行队列
HandlerThread handlerThread = new HandlerThread("BackgroundThread");
handlerThread.start();
Handler backgroundHandler = new Handler(handlerThread.getLooper());

backgroundHandler.post(new Runnable() {
    @Override
    public void run() {
        // 在后台线程串行执行
    }
});
```

**4. ThreadPoolExecutor（并发队列）**
> 类似全局并发队列
```
// 创建线程池（类似并发队列）
ExecutorService executor = Executors.newFixedThreadPool(4);

// 提交任务（类似 dispatch_async）
executor.submit(new Runnable() {
    @Override
    public void run() {
        // 并发执行的任务
    }
});

// 关闭线程池
executor.shutdown();
```

**5. 不同类型的线程池**
```
// 固定大小线程池
ExecutorService fixedPool = Executors.newFixedThreadPool(4);

// 缓存线程池（动态调整）
ExecutorService cachedPool = Executors.newCachedThreadPool();

// 单线程池（串行执行）
ExecutorService singlePool = Executors.newSingleThreadExecutor();

// 定时任务线程池
ScheduledExecutorService scheduledPool = Executors.newScheduledThreadPool(2);
```

**6. Handler 延迟执行**
```
// 类似 dispatch_after
Handler handler = new Handler(Looper.getMainLooper());
handler.postDelayed(new Runnable() {
    @Override
    public void run() {
        Log.d("TAG", "2秒后执行");
    }
}, 2000);
```

7.一次性执行（单例模式）
```
public class Singleton {
    private static volatile Singleton instance;
    
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```
