---
title: mica-mqtt 升级指南
description: mica-mqtt 版本升级指南：说明升级到 2.6.2、2.4.2、2.1.x 及 dromara 社区版本时需要调整的客户端与服务端接口、SSL 双向认证配置。
icon: arrow-up
---

**mica-mqtt** 尽量减少对 api 的改动已保证老版本的平滑升级，但是有些大版本不得不改动。希望此文档对大家有所帮助。


## 迁移到 mica-mqtt 2.7.0

### 认证处理器返回类型变更（不兼容）

`IMqttServerAuthHandler#authenticate` 的返回类型由 `boolean` 改为 `MqttConnectReasonCode`，以便拒绝连接时向客户端返回具体原因码（spec 3.2.2.2）。

**这是二进制不兼容变更**：旧版实现的字节码方法描述符以 `)Z` 结尾，换成新依赖后直接运行会抛 `NoSuchMethodError`。升级时必须**重新编译所有实现与调用方**，不能只替换 jar。

迁移示例：

```java
// 老用法（2.7.0 起不再编译）
authHandler((context, uniqueId, clientId, username, password) ->
            check(username, password));   // 返回 boolean

// 新用法：明确返回接受/拒绝原因码
authHandler((context, uniqueId, clientId, username, password) ->
            check(username, password)
            ? MqttConnectReasonCode.CONNECTION_ACCEPTED
            : MqttConnectReasonCode.CONNECTION_REFUSED_NOT_AUTHORIZED);
```

返回 `null` 会按 `CONNECTION_REFUSED_NOT_AUTHORIZED` 处理；认证方法抛异常由框架兜底为同一拒绝原因码。所有内置 starter 与示例已统一迁移，第三方插件需在升级时一并重新编译。

## 迁移到 mica-mqtt 2.6.2

注意：mica-net 包从 `org.tio` 迁移到了 `net.dreamlu.mica.net` 避免跟原版 `t-io` 包冲突。

## 迁移到 mica-mqtt 2.4.2

注意：2.4.2 将 MqttServerCustomizer 和 MqttClientCustomizer 抽到 mica-mqtt-server、mica-mqtt-client。Spring Boot 和 Solon 插件如果有使用到，请先将老的包导入删除，idea 会自动引入新的包。

**客户端替换包导入：**
- 替换成 `import org.dromara.mica.mqtt.core.client.MqttClientCustomizer;`

**服务端替换包导入：**
- 替换成 `import org.dromara.mica.mqtt.core.server.MqttServerCustomizer;`

## 老版本迁移到 dromara 社区 mica-mqtt 2.4.x 以上版本

- :truck: 调整 maven groupId `net.dreamlu` 到新的 `org.dromara.mica-mqtt`。
- :truck: 调整包名 `net.dreamlu.iot.mqtt` 到新的 `org.dromara.mica.mqtt`，其他均保持不变。
- :truck: 切换到 central sonatype，central sonatype 不支持快照版，mica-mqtt 不再发布快照版。

## 老版本迁移到 mica-mqtt 2.1.x

- `mica-mqtt-core` 拆分成了 `mica-mqtt-client` 和 `mica-mqtt-server`，避免一些依赖引用问题。
- `ByteBufferUtil` 由 `org.dromara.mica.mqtt.codec.ByteBufferUtil` 移动到了 `org.tio.utils.buffer.ByteBufferUtil`。
- `HexUtil` 由 `org.dromara.mica.mqtt.core.util.HexUtil` 移动到了 `org.tio.utils.mica.HexUtils`。

### 1. 客户端

#### 1.1 订阅回调接口调整
注意：`mica-mqtt-client-spring-boot-starter` 使用注解订阅可以直升。

`IMqttClientMessageListener#onMessage(ChannelContext context, String topic, MqttPublishMessage message, ByteBuffer payload)` 方法统一添加 `context`、`message` 参数。

订阅系列方法需要调整：
```java
// 消息订阅，同类方法 subxxx
client.subQos0("/test/#", (context, topic, message, payload) -> {
    logger.info(topic + '\t' + ByteBufferUtil.toString(payload));
});
```

#### 1.2 SSL 双向认证支持
```yaml
mica:
  client:
    ssl:
      enabled: false            # 是否开启 ssl 认证，2.1.0 开始支持双向认证
      keystore-path:            # 可选参数：ssl 双向认证 keystore 目录，支持 classpath: 路径。
      keystore-pass:            # 可选参数：ssl 双向认证 keystore 密码
      truststore-path:          # 可选参数：ssl 双向认证 truststore 目录，支持 classpath: 路径。
      truststore-pass:          # 可选参数：ssl 双向认证 truststore 密码
```

注意： ssl 存在三种情况

| 服务端开启ssl                            | 客户端                                        |
| ---------------------------------------- | --------------------------------------------- |
| ClientAuth 为 NONE（不需要客户端验证）   | 仅仅需要开启 ssl 即可不用配置证书             |
| ClientAuth 为 OPTIONAL（与客户端协商）   | 需开启 ssl 并且配置 truststore 证书           |
| ClientAuth 为 REQUIRE (必须的客户端验证) | 需开启 ssl 并且配置 truststore、 keystore证书 |

### 2. 服务端

#### 2.1 IMqttMessageListener 调整

`IMqttMessageListener` onMessage 参数也做了调整，添加了 topic、qoS，message 改为了原始 MqttPublishMessage，方便自行获取 mqtt5.x 的属性。
```java
/**
 * 监听到消息
 *
 * @param context  ChannelContext
 * @param clientId clientId
 * @param topic    topic
 * @param qoS      MqttQoS
 * @param message  Message
 */
void onMessage(ChannelContext context, String clientId, String topic, MqttQoS qoS, MqttPublishMessage message);
```

#### 2.2 ssl 双向认证支持
```yaml
mica:
  server:
    ssl:                        # mqtt tcp ssl 认证
      enabled: false            # 是否开启 ssl 认证，2.1.0 开始支持双向认证
      keystore-path:            # 必须参数：ssl keystore 目录，支持 classpath: 路径。
      keystore-pass:            # 必选参数：ssl keystore 密码
      truststore-path:          # 可选参数：ssl 双向认证 truststore 目录，支持 classpath: 路径。
      truststore-pass:          # 可选参数：ssl 双向认证 truststore 密码
      client-auth: none         # 是否需要客户端认证（双向认证），默认：NONE（不需要）
```

## 相关文档

- [mica-mqtt 发行版本](changelog.md)
- [mica-mqtt 常见问题汇总](../faq/faq.md)
- [mica-mqtt server 服务端使用文档（Java）](../guide/java/server.md)
