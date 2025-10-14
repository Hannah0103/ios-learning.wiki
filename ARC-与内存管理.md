### ARC 基本概念
> ARC 是 Objective-C 的内存管理机制，编译器自动在适当位置插入 retain、release、autorelease 代码。

**内存管理：**

* 1.属性声明
```
// 一般对象使用 strong
@property (nonatomic, strong) NSArray *items;

// 字符串使用 copy
@property (nonatomic, copy) NSString *title;

// 委托使用 weak
@property (nonatomic, weak) id<Delegate> delegate;

// 基本类型使用 assign
@property (nonatomic, assign) NSInteger count;
```

* 2. 避免循环引用
```
// 父子关系：父 strong 子，子 weak 父
// 委托模式：委托方 weak 委托对象
// Block：使用 weak-strong dance
```

* 3. 及时清理
```
- (void)dealloc {
    // 移除通知观察
    [[NSNotificationCenter defaultCenter] removeObserver:self];
    
    // 停止定时器
    [self.timer invalidate];
    
    // 清理委托
    self.delegate = nil;
}
```

### 循环引用问题
问题示例：
```
@interface Parent : NSObject
@property (nonatomic, strong) Child *child;
@end

@interface Child : NSObject
@property (nonatomic, strong) Parent *parent;  // 循环引用！
@end

// 使用
Parent *parent = [[Parent alloc] init];
Child *child = [[Child alloc] init];
parent.child = child;
child.parent = parent;  // 形成循环，内存泄漏
```

**解决方案**
```
@interface Child : NSObject
@property (nonatomic, weak) Parent *parent;  // 使用 weak 打破循环
@end
```

**双向弱引用**
```
// 如果两个对象都不应该控制对方的生命周期
@interface Observer : NSObject
@property (nonatomic, weak) Subject *subject;
@end

@interface Subject : NSObject
@property (nonatomic, weak) Observer *observer;
@end

// 需要第三方对象管理它们的生命周期
@interface Controller : NSObject
@property (nonatomic, strong) Observer *observer;
@property (nonatomic, strong) Subject *subject;
@end
```

### 常见内存管理场景

1. Block 循环引用
```
// 错误：循环引用
self.completionBlock = ^{
    [self doSomething];  // self 持有 block，block 持有 self
};

// 正确：使用 weak 引用，避免了 self → block → self 的循环引用

// 1) 创建一个弱引用指向 self，Block 捕获 weakSelf 而不是 self
__weak typeof(self) weakSelf = self; 

self.completionBlock = ^{

    // 2) _strong 确保执行安全，在 Block 内部将 weakSelf 转为强引用，确保在Block执行期间对象不会被释放
    __strong typeof(weakSelf) strongSelf = weakSelf;  

    // 3) 检查对象是否还存在 
    if (!strongSelf) return;
    
    // 安全更新 UI
    dispatch_async(dispatch_get_main_queue(), ^{
        [strongSelf updateUIWithData:data];
        [strongSelf hideLoadingIndicator];
    });

    // 4) Block 结束，strongSelf 自动释放
};
```

2. 委托模式
```
// 委托通常使用 weak
@property (nonatomic, weak) id<MyDelegate> delegate;
// 避免委托对象被提前释放导致的问题
```

3. 集合类对象
```
// NSArray、NSDictionary 等对元素强引用
NSMutableArray *array = [[NSMutableArray alloc] init];
[array addObject:someObject];  // someObject 引用计数 +1

// 移除时引用计数 -1
[array removeObject:someObject];
```


### ARC 规则和限制

1. 不能手动调用内存管理方法
```
// ARC 下禁止
[obj retain];   // 编译错误
[obj release];  // 编译错误
[obj dealloc];  // 编译错误
```

2. 不能使用 NSAutoreleasePool
```
// 使用 @autoreleasepool 替代
@autoreleasepool {
    // 代码块
}
```

3. C 结构体中不能包含 OC 对象
```
// 错误
struct MyStruct {
    NSString *name;  // ARC 下不允许
};

// 正确：使用 __unsafe_unretained
struct MyStruct {
    __unsafe_unretained NSString *name;
};
```