## 1. 项目配置

### 1.1 导入SDK
_以下配置过程适用Xcode 7.0新建的默认iOS工程，iOS版本为8.0或更高，语言推荐使用Swift_

1. 将下载的`Senz.framework`文件拖到Xcode左侧边栏的工程目录中。（注意勾选“Copy items if needed”）
2. 在Xcode左侧边栏中选中工程，查看“General”页，在“Embedded Binaries”中添加`Senz.framework`，并确保“Linked Frameworks and Libraries”中也有`Senz.framework`。
3. 确保“Linked Frameworks and Libraries”中添加了`CoreLocation`和`CoreMotion`两个标准框架。
4. 查看“Capabilities”页，确保“Background Modes”打开，并勾选里面的“Location Updates”。
5. 查看“Build Settings”页，将“Build Option”中的“Enable Bitcode”一项设置为`NO`；点击“Editor”菜单，选择“Add Build Setting” -> “Add User-Defined Setting”，名字设置为`STRIP_BITCODE_FROM_COPIED_FILES`，值填写`NO`。
6. 仍在“Build Settings”页，将“Build Option”中`EMBEDDED_CONTENT_CONTAINS_SWIFT`一项设置为`YES`。
7. 编辑工程的`Info.plist`文件，加入`NSAppTransportSecurity`键，设为Dictionary类型；在其中增加子项`NSAllowsArbitraryLoads`，设为Boolean值`YES`。
8. （可选）如果要使用SDK的用户属性分析API（`getUserInfo:`），需要额外在`Info.plist`文件中配置`LSApplicationQueriesSchemes`键值对，以便SDK能够通过iOS提供的`canOpenUrl:`方法来检测用户设备上安装的特征App。完整的配置内容参考文档：https://github.com/petchat/senz.sdk/wiki/iOS-SDK-URL-Scheme配置

检查是否正常导入了SDK：
```swift
// Swift
import CoreLocation
import CoreMotion
import Senz
...
NSLog("\(SZSDKVersion)") // 能够正常编译并打印SDK版本号
```

```objc
// Objective-C
#import <CoreLocation/CoreLocation.h>
#import <CoreMotion/CoreMotion.h>
#import "Senz/Senz.h"
#import "Senz/Senz-swift.h"

...
NSLog(@"%@", SZConstants.sdkVersion); // 能够正常编译并打印SDK版本号
```

### 1.2 获取地理位置权限
_SDK的正常运行依赖地理位置权限（`CLLocationManager`的`AlwaysAuthorization`权限），获取这一权限是客户App的职责。_

在工程的Info.plist文件中，加入`NSLocationAlwaysUsageDescription`键，值填写向最终用户展示的提示文字；并在代码中通过`CLLocationMananger`来获取`CLAuthorizationStatus.AuthorizedAlways`权限：
```swift
// Swift
if CLLocationManager.authorizationStatus() == .NotDetermined {
    self.locationManager.requestAlwaysAuthorization()
}
```

```objc
// Objective-C
if ([CLLocationManager authorizationStatus] == kCLAuthorizationStatusNotDetermined) {
    [self.locationManager requestAlwaysAuthorization];
}
```

## 2. 准备工作

### 2.1 注册设备

首次调用Senz SDK的服务之前，需要先进行注册，将客户端的App ID（在Senz网站申请）和设备ID（自动生成）告知Senz服务器。
```swift
// Swift
if SZSenz.isRegistered {
    // 已经成功注册
} else {
    // 在Senz服务器上注册设备
    SZSenz.registerDevice(appID: "xxxxxxxx", completion: { (succeeded, err) in
        // 检查succeeded变量得知是否成功注册
    }
}
```

```objc
// Objective-C
if (SZSenz.isRegistered) {
    // 已经成功注册
} else {
    // 在Senz服务器上注册设备
    [SZSenz registerDeviceWithAppID:@"xxxxxxxx" completion:^(BOOL succeeded, NSError * _Nullable err) {
        // 检查succeeded变量得知是否成功注册
    }];
}
```

一旦注册成功，Senz SDK会将注册信息保存在`NSUserDefaults`中。使用`SZUserDefault`类来查询注册信息：
```swift
// Swift and Objective-C
SZUserDefault.deviceUUID     // 设备ID
SZUserDefault.appID          // 应用ID
SZUserDefault.userID         // 用户ID
SZUserDefault.installationID // 本次安装ID
```

### 2.2 启动和停止服务

`SZSenz`类是一个单例类，它提供了Senz服务的主要接口。获取`SZSenz`单例：
```swift
// Swift
let senz = SZSenz.sharedInstance
```

```objc
// Objective-C
SZSenz *senz = SZSenz.sharedInstance;
```

默认情况下Senz服务是停止状态的，除占用少量内存外，不消耗其他系统资源。启动和停止Senz服务：
```swift
// Swift
senz.startService() // 启动服务
...
senz.stopService()  // 停止服务
```

```objc
// Objective-C
[senz startService]; // 启动服务
...
[senz stopService];  // 停止服务
```
Senz服务启动后，客户端程序即便进入系统后台，程序代码仍然可以在后台继续维持执行。

## 3. 使用服务

### 3.1 获取地理位置
`SZLocationData`数据结构的内容：
```swift
// Swift
public final class SZLocationData {
    // 数据获取时间
    public let timestamp: NSDate
    // 经纬度坐标
    public let coordinate: CLLocationCoordinate2D
    // 海拔
    public let altitude: CLLocationDistance
    // 精度半径
    public var accuracyRadius: CLLocationAccuracy
    // 行进速度向量
    public let velocity: (spped: CLLocationSpeed, course: CLLocationDirection)
}
```

```objc
// Objective-C
@interface SZLocationData : NSObject
// 数据获取时间
@property (nonatomic, readonly) NSDate * __nonnull timestamp;
// 经纬度坐标
@property (nonatomic, readonly) CLLocationCoordinate2D coordinate;
// 海拔
@property (nonatomic, readonly) CLLocationDistance altitude;
// 精度半径
@property (nonatomic, readonly) CLLocationAccuracy accuracyRadius;
@end
```

Senz SDK能够周期性获取当前地理位置，可以通过监听`SZDidCollectLocationData`通知来获知：
```swift
// Swift
let center = NSNotificationCenter.defaultCenter()
let queue = NSOperationQueue.mainQueue()
center.addObserverForName(SZDidCollectLocationData, object: nil, queue: queue) { note in
    let locationData = note.userInfo![kSZLocationData] as! SZLocationData
    // 收到地理位置更新：locationData
}
```

```objc
// Objective-C
NSNotificationCenter *center = [NSNotificationCenter defaultCenter];
NSOperationQueue *queue = [NSOperationQueue mainQueue];
[center addObserverForName:SZDidCollectLocationData object:nil queue:queue usingBlock:^(NSNotification * _Nonnull note) {
    SZLocationData *locationData = (SZLocationData *) note.userInfo[kSZLocationData];
    // 收到地理位置更新：locationData
}];
```

数据更新周期设定：
```swift
// Swift and Objective-C
senz.dataCollector.periodInMinutes = 3.0 // 每隔3分钟更新一次
```
也可以快速同步查询最近一次地理位置：
```swift
// Swift
if let location = senz.dataCollector.latestLocation {
    // location是最近一次更新的地理位置
}
```

```objc
// Objective-C
CLLocation *location = senz.dataCollector.latestLocation;
if (location != nil) {
    // location是最近一次更新的地理位置
}
```

### 3.2 监听Senz事件（Senz Event）
Senz事件指用户发生的事件，如某个时间点，用户来到电影院看电影，或到商场消费。Senz事件的类型定义在枚举`SZSenzEventType`中，枚举有以下取值：
- 商圈工作中 - WorkingInCBD
- 学校上课中 - StudyingInSchool
- 学校工作中 - WorkingInSchool
- 户外锻炼 - OutdoorExercise
- 室内锻炼 - IndoorExercise
- 在餐厅吃饭 - DinningOut
- 旅游 - Travelling
- 郊游 - ShortTrip
- 聚会 - InParty
- 逛街 - WindowShopping
- 看电影 - AtCinema
- 展览会 - AtExhibition
- 演唱会 - AtPopsConcert
- 戏剧 - AtTheatre
- 音乐会 - AtClassicsConcert

`SZSenzEvent`类的结构：
```swift
// Swift and Objective-C
public final class SZSenzEvent {
    public let timestamp: NSDate       // 事件发生时间
    public let type: SZSenzEventType   // 事件类型
    public let typeName: String        // 事件类型的名词（仅用于Objective-C）
    public let probability: Double?    // 可能性，取值0.0-1.0
}
```

当Senz服务开启时，可以通过下面的接口来监听Senz事件：
```swift
// Swift
senz.senzEvent += { event in
    // 收到新事件
}
```

```objc
// Objective-C
// 开始监听
[[NSNotificationCenter defaultCenter] addObserverForName:[SZConstants didReceiveSenzEvent] object:nil queue:nil usingBlock:^(NSNotification * _Nonnull note) {
    SZSenzEvent *event = note.userInfo[SZConstants.kSenzEvent];
    // 收到新事件
}];
```

开启监听后，也可以通过`NSNotificationCenter`来监听`SZDidReceiveSenzEvents`事件来获知Senz事件。事件保存在`NSNotification`的`userInfo`属性中，通过键`kSZSenzEvents`来获得`SZSenzEvent`数组。

### 3.3 监听Home/Office状态
`SZHomeOfficeStatus`类的结构：
```swift
// Swift
public final class SZHomeOfficeStatus {
    public enum SZHomeOfficeStatusType {
        case Unknown        // 未知状态
        case ArrivingHome   // 即将到家
        case LeavingHome    // 即将离开家
        case ArrivingOffice // 即将到达办公室
        case LeavingOffice  // 即将离开办公室
        case GoingHome      // 回家路上
        case GoingOffice    // 前往办公室路上
        case Undefined      // 尚未在此SDK版本中定义的状态
    }
    public let type: SZHomeOfficeStatusType // 状态类型
    public let timestamp: NSDate            // 状态发生时间
    public let expireTime: NSDate           // 状态过期时间
}
```

```objc
// Objective-C
@interface SZHomeOfficeStatus : NSObject
// 状态类型
@property (nonatomic, readonly) enum SZHomeOfficeStatusType type;
// 状态发生时间
@property (nonatomic, readonly) NSDate * __nonnull timestamp;
// 状态过期时间
@property (nonatomic, readonly) NSDate * __nonnull expireTime;
@end

typedef SWIFT_ENUM(NSInteger, SZHomeOfficeStatusType) {
  SZHomeOfficeStatusTypeUnknown = -1,       // 未知状态
  SZHomeOfficeStatusTypeArrivingHome = 0,   // 即将到家
  SZHomeOfficeStatusTypeLeavingHome = 1,    // 即将离开家
  SZHomeOfficeStatusTypeArrivingOffice = 2, // 即将到达办公室
  SZHomeOfficeStatusTypeLeavingOffice = 3,  // 即将离开办公室
  SZHomeOfficeStatusTypeGoingHome = 4,      // 回家路上
  SZHomeOfficeStatusTypeGoingOffice = 5,    // 前往办公室路上
  SZHomeOfficeStatusTypeUndefined = 6,      // 尚未在此SDK版本中定义的状态
};
```

当Senz服务开启时，可以通过下面的接口来监听Home/Office状态变化：
```swift
// Swift
// 开始监听
senz.startObservingHomeOfficeStatus() { status in
    // 收到新状态
}
...
// 停止监听
senz.stopObservingHomeOfficeStatus()
```

```objc
// Objective-C
// 开始监听
[senz startObservingHomeOfficeStatus:^(SZHomeOfficeStatus * _Nonnull status) {
    // 收到新状态
}];
...
// 停止监听
[senz stopObservingHomeOfficeStatus];
```

开启监听后，也可以通过`NSNotificationCenter`来监听`SZDidReceiveHomeOfficeStatus`事件来获知Home/Office状态变化。新的状态保存在`NSNotification`的`userInfo`属性中，通过键`kSZHomeOfficeStatus`来获得`SZHomeOfficeStatus`对象。

### 3.4 用户属性API
用户属性API能过根据本机安装的App和其他信息来推断当前用户的特质。调用`getUserInfo:`方法来获取用户属性：

```swift
// Swift
SZSenz.sharedInstance.getUserInfo { (result, error) -> () in
    if let dict = result {
        // dict是一个包含用户特质的JSON对象
    }
}
```

```objc
// Objective-C
[senz getUserInfoWithBlock:^(NSDictionary<NSString *,id> * _Nullable result, NSError * _Nullable err) {
    if (result != nil) {
        // result是一个包含用户特质的JSON对象
    }
}];
```

用户属性的JSON对象的`键`是特质名称，`值`是特质的贴合程度。例如：
```json
{
    "has_car":0.10048,
    "online_shopping":0.20056,
    "current_news":0.10076
}
```