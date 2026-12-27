# XRequest

为 Spring Boot 项目提供基于 HttpClient 的声明式 HTTP 调用示例。用 Java 接口描述请求路径、参数和请求头，由动态代理创建客户端。

## 快速开始

本仓库目前包含源码和 Spring Boot 示例。尚未提供可确认的公共 Maven 发布坐标，使用前请从源码查看或集成。

```bash
git clone https://github.com/liulei0803/XRequest.git
cd XRequest
```

示例基于 Java 8 和 Spring Boot 2.0.2。项目使用 Maven 构建，示例入口位于 `SpringbootApp01Application`。

## 定义客户端

以下示例展示如何声明带路径参数的 GET 请求。将地址替换为实际服务地址。

```java
import com.liuxing.xrequest.client.XClient;
import com.liuxing.xrequest.client.XGetRequest;
import com.liuxing.xrequest.client.XPathParam;

@XClient(base = "${remote_url}/provider")
public interface OrderClient {
    @XGetRequest(path = "/orders/{id}")
    Object getOrder(@XPathParam("id") String id);
}
```

将接口放在配置的包下，并在 `application.properties` 中设置

```properties
xclient_basepackage=com.example.client
remote_url=http://localhost:8081
```

确保 `XClientRegistryBean` 位于 Spring 的组件扫描范围内。注册后，可通过 Spring 注入 `OrderClient` 并调用 `getOrder("123")`。请求目标需要提供对应接口。

## POST 请求

使用 `@XPostRequest` 和 `@XRequestBody` 描述请求体。已有示例也展示了通过 `@XRequestHeader` 传入请求头。

```java
import com.liuxing.xrequest.client.XClient;
import com.liuxing.xrequest.client.XPostRequest;
import com.liuxing.xrequest.client.XRequestBody;
import java.util.Map;

@XClient(base = "${remote_url}/provider")
public interface OrderWriter {
    @XPostRequest(path = "/orders")
    Object create(@XRequestBody Map<String, Object> body);
}
```

## 仓库示例

- [GET 示例](src/main/java/com/liuxing/xrequest/example/Example1.java)
- [POST 示例](src/main/java/com/liuxing/xrequest/example/Example2.java)
- [Spring 注入示例](src/main/java/com/liuxing/xrequest/MyController.java)
- [示例配置](src/main/resources/application.properties)

仓库中的示例地址需要改成可访问的服务地址。启动示例可在项目根目录运行 `mvn spring-boot:run`。

## 反馈与许可

欢迎通过 [Issues](https://github.com/liulei0803/XRequest/issues) 描述使用问题并附上可复现的示例。许可见 [LICENSE](LICENSE)。
