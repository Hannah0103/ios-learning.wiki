### dealloc 的释放原理核心要点：
* 引用计数驱动：当对象引用计数为 0 时自动调用
* ARC 自动管理：自动释放所有 strong 属性和实例变量
* 调用链：从子类到父类依次调用 dealloc
* 循环引用阻止：循环引用会阻止引用计数归零，导致 dealloc 不被调用
* 资源清理：dealloc 是清理外部资源的最后机会

### 检测内存泄漏
```
// 使用 Instruments 的 Leaks 工具
// 或者在代码中添加计数器
static NSInteger instanceCount = 0;

- (instancetype)init {
    self = [super init];
    if (self) {
        instanceCount++;
        NSLog(@"Instance count: %ld", instanceCount);
    }
    return self;
}

- (void)dealloc {
    instanceCount--;
    NSLog(@"Instance count after dealloc: %ld", instanceCount);
}
```

### dealloc 使用注意：
1. 不要在 dealloc 中访问属性
```
@property (nonatomic, strong) NSURLSession *session;
@property (nonatomic, strong) NSString *data;

- (void)setSession:(NSURLSession *)session {
    _session = session;
    // setter 中可能有其他逻辑
    [self configureSession];  // 可能访问其他已释放的资源
}

- (void)setData:(NSString *)data {
    @synchronized(self) {  // 使用 self 作为锁
        _data = data;
    }
}

- (void)dealloc {
    // ❌ 错误：不要使用属性访问器
    self.delegate = nil;  // 可能触发 KVO 或其他副作用。因为访问属性（使用点语法）会调用属性的 getter/setter 方法，而此时对象正在被销毁，可能导致各种问题。

    // ✅ 正确：直接访问实例变量
    _delegate = nil;
    
    // ❌ 错误：调用 setter 可能执行不安全的代码
    self.session = nil;  // 调用 setSession:
    
    // ✅ 正确：直接访问实例变量
    _session = nil;

    // ❌ 错误：使用正在销毁的 self 作为锁是危险的
    self.data = nil;  // 可能导致死锁或崩溃
    
    // ✅ 正确：直接访问
    _data = nil;

    // ✅ 正确：手动清理资源
    [_timer invalidate];
    [[NSNotificationCenter defaultCenter] removeObserver:self];
}
```

2. 清理外部资源
```
- (void)dealloc {
    // 清理定时器
    [self.timer invalidate];
    
    // 移除通知观察者
    [[NSNotificationCenter defaultCenter] removeObserver:self];
    
    // 清理 KVO
    [self.observedObject removeObserver:self forKeyPath:@"property"];
    
    // 关闭文件句柄
    [self.fileHandle closeFile];
    
    // 释放 C 语言资源
    if (_cPointer) {
        free(_cPointer);
        _cPointer = NULL;
    }
}
```
