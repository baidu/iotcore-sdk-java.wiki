# 设备侧
## 特性
* 支持多种连接认证方式，包含验签，证书等。
* 允许同时管理多个设备。
* 提供了更新reported，监听desired变化的接口。
* 用户无需考虑由于网络问题导致的desired消息丢失的问题，只需要编写针对desired变化的回调方法即可，sdk会保证desired消息的到达。
* 用户无需考虑断网重连，状态恢复等，sdk会负责重连和状态恢复。
* 用户无需考虑由于突发情况或者程序异常导致的高频上报或者指令下发，sdk会负责对消息进行聚合。
## maven依赖
```
<dependency>
  <groupId>com.baidu.iot</groupId>
  <artifactId>iot-device-sdk-avatar-deviceside</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```
## 上报reported
### 示例代码
[上报reported](https://github.com/baidu/iotcore-sdk-java/blob/main/iot-device-sdk-avatar-samples/src/main/java/com/baidu/iot/device/sdk/avatar/samples/deviceside/UpdateReportedSample.java)

### 说明
* 多设备管理：每个设备对应一个mqtt连接（paho mqtt client），推荐设备数不超过50。
* 串行上报：单个device的updateReported方法不能有并发（不同device之间可以并发上报）。推荐在updateReported返回的single complete之后再进行下一次上报。
* 单设备最大上报频率：10次/秒，超过该频率会由sdk先进行聚合，再上报。
* 失败重试：上报成功的标志是返回的status为SUCCESS，其他情况（返回其他的status或者抛出了异常）均视为失败，由sdk使用方负责重试。
## 监听desired变化
### 示例代码
[监听desired变化](https://github.com/baidu/iotcore-sdk-java/blob/main/iot-device-sdk-avatar-samples/src/main/java/com/baidu/iot/device/sdk/avatar/samples/deviceside/ObserveDesiredDeltaSample.java)

### 说明
* observe返回的是一个BehaviorProcessor，使用subscribe编写回调方法时需要注意：
   * 轻量级操作：回调由sdk内部线程执行，因此回调操作应该尽可能轻量，不能有阻塞操作。可以使用observeOn方法来指定回调执行的线程，避免阻塞sdk内部线程调度。
   * 背压：处理完新的消息后，需要调用request(1)来告知sdk这次处理完成。
   * 重复消息：delta消息由于网络或者处理效率等问题，可能会多次收到相同的消息（sdk保证这些消息都是最新的），回调需要保证处理重复消息不会有异常。
   * 不依赖历史delta消息：回调方法应该只基于最新收到的delta和设备本身的状态，不应该依赖于之前收到的delta消息。
   * 失败重试：如果触发了onError回调，需要sdk使用方重新订阅。
* observe某个key后第一次onNext回调触发的delta消息是这个key的最新值（而不是变化值），因此observe一个当前不存在的key，第一次回调的delta为null。

## 参数配置
sdk在IoTDeviceFactory级别有很多参数配置，一般使用场景配置iotCoreId即可。
