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