### 一、Dubbo优化1 直接连接
（1）服务提供方配置
<!-- 配置注册中心 -->
<!-- dubbo:registry address="192.168.1.110:2181" protocol="zookeeper"/--> 
<dubbo:registry **address="N/A"**/>

（2）服务消费方配置
<!-- 注册中心 -->
<!-- dubbo:registry address="192.168.1.110:2181" protocol="zookeeper"/-->
<dubbo:registry **address="N/A"**/>

<!-- 获取接口及实现类 -->
<!-- dubbo:reference interface="cn.itcast.core.service.TestTbService" id="testTbService"/-->
<dubbo:reference interface="cn.itcast.core.service.TestTbService" id="testTbService"
	**url="dubbo://127.0.0.1:20880"**/>

### 二、Dubbo优化2 消费方的请求超时时间设置10分钟
开发阶段经常调试处于debug模式，所以设置超时时间为10分钟；
<!-- 全局统一设置请求超时时间，默认为1秒 ; 设置10分钟-->
<dubbo:consumer timeout="600000"/>

### 三、Dubbo优化3 启动时不检查注册中心、服务提供方
（1）启动的时候若检查注册中心和服务提供方，则服务启动的先后顺序必须是：
zookeeper服务 ----> 服务提供方 -----> 服务消费方

（2）若配置启动时不检查注册中心、服务提供方，则只有在服务调用的时候在回去检查；服务的启动先后顺序可以随便。
<!-- 注册中心 -->
<dubbo:registry address="192.168.1.110:2181" protocol="zookeeper" **check="false"**/>
	
<!-- 获取接口及实现类 -->
<dubbo:reference interface="cn.itcast.core.service.TestTbService" id="testTbService" **check="false"**/>