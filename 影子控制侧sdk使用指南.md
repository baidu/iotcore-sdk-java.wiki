# 特性
* 支持多种连接认证方式，包含验签，证书等。
* 允许同时管理多个设备。
* 提供了更新desired，监听reported变化，以及获取设备全量reported的接口。
* 用户无需考虑断网重连，状态恢复等，sdk会负责重连和状态恢复。
# maven依赖
```
<dependency>
  <groupId>com.baidu.iot</groupId>
  <artifactId>iot-device-sdk-avatar-controlside</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```
# 更新desired和获取全量reported
## 示例代码
[更新desired](https://github.com/baidu/iotcore-sdk-java/blob/main/iot-device-sdk-avatar-samples/src/main/java/com/baidu/iot/device/sdk/avatar/samples/controlside/UpdateDesiredSample.java)

[获取reported](https://github.com/baidu/iotcore-sdk-java/blob/main/iot-device-sdk-avatar-samples/src/main/java/com/baidu/iot/device/sdk/avatar/samples/controlside/GetReportedSample.java)

## 说明
* 多设备管理：每个IoTDeviceController对应一个mqtt连接，其下多个ControlledDevice复用同一个mqtt连接。因此推荐单个IoTDeviceController控制的设备数不超过50。
* 串行操作：单个controlledDevice的方法不能有并发（不同controlledDevice之间可以并发）。推荐在updateDesired或者getReported返回的single complete之后再进行下一次操作。
* 最大调用频率（包含获取reported和更新desired）：每个IoTDeviceController 10次/秒，超过该频率不保证调用成功。
* 失败重试：调用返回的status不为SUCCESS或者抛出了异常均视为失败，由sdk使用方负责重试。
# 监听reported变化
## 示例代码
[监听reported变化](https://github.com/baidu/iotcore-sdk-java/blob/main/iot-device-sdk-avatar-samples/src/main/java/com/baidu/iot/device/sdk/avatar/samples/controlside/ObserveReportedDeltaSample.java)

## 说明
* observe返回的是一个BehaviorProcessor，使用subscribe编写回调方法时需要注意：
    * 轻量级操作：回调由sdk内部线程执行，因此回调操作应该尽可能轻量，不能有阻塞操作。可以使用observeOn方法来指定回调执行的线程，避免阻塞sdk内部线程调度。
    * 背压：处理完新的消息后，需要调用request(1)来告知sdk这次处理完成。
    * 重复消息：delta消息由于网络或者处理效率等问题，可能会多次收到相同的消息（sdk保证这些消息都是最新的），回调需要保证处理重复消息不会有异常。
    * 不依赖历史delta消息：回调方法应该只基于最新收到的delta和期望设备当前的状态，不应该依赖于之前收到的delta消息。
    * 失败重试：如果触发了onError回调，需要sdk使用方重新订阅。

# 参数配置
sdk在IoTDeviceControllerFactory级别有很多参数配置，一般使用场景配置iotCoreId即可。
