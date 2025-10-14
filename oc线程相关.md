## GCD (Grand Central Dispatch)
**1. 队列类型**
```
// 主队列（串行，主线程）
dispatch_queue_t mainQueue = dispatch_get_main_queue();

// 全局并发队列
dispatch_queue_t globalQueue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);

// 自定义串行队列
dispatch_queue_t serialQueue = dispatch_queue_create("com.example.serial", DISPATCH_QUEUE_SERIAL);

// 自定义并发队列
dispatch_queue_t concurrentQueue = dispatch_queue_create("com.example.concurrent", DISPATCH_QUEUE_CONCURRENT);
```

**2. 异步执行**
```
// 异步执行耗时任务
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    // 耗时操作
    NSData *data = [self downloadLargeFile];
    
    // 回到主线程更新 UI
    dispatch_async(dispatch_get_main_queue(), ^{
        [self updateUIWithData:data];
    });
});
```

**3. 同步执行**
```
// 同步执行（会阻塞当前线程）
dispatch_sync(serialQueue, ^{
    // 同步任务
    [self criticalOperation];
});

// 注意：不要在主线程同步执行主队列任务（死锁）
// dispatch_sync(dispatch_get_main_queue(), ^{}); // 死锁！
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


==========================================
## Android对比：
### 1. Handler + Looper（最接近 GCD）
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

### 后台线程执行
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

**HandlerThread（自定义队列）**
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

**2. ThreadPoolExecutor（并发队列）**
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

**不同类型的线程池**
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