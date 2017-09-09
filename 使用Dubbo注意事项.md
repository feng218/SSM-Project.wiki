zookeeper是注册中心，用来管理提供者和消费者的，包括软负载均衡等；DUBBO是一个SOA分布式框架，它也用到的ZOOKEEPER，其它的HADOOP等也用到的这个注册中心。

**使用dubbo传递参数，参数必须实现序列化接口；**

1、注册中心 zookeeper （动物园管理员）
  zookeeper最开始管理大数据(hadoop集群) 大象
  zookeeper可以搭建solr集群，可以管理dubbo；

2、服务提供方配置
<!-- 配置Dubbo提供方 -->
	<!-- 配置提供方的名称 计算名 -->
	<dubbo:application name="babasport-service-product"/>
	
	<!-- 配置注册中心 -->
	<!-- 
		配置集群的zookeeper机器，address中间用都好隔开
	<dubbo:registry address="127.0.0.1:2181,127.0.0.1:21891" protocol="zookeeper"/> 
	-->
	<dubbo:registry address="192.168.1.110:2181" protocol="zookeeper"/>
	
	<!-- 设置端口号(服务提供方的), 默认是20880 -->
	<dubbo:protocol port="20880" name="dubbo"/>
	
	<!-- 暴露的接口 -->
	<dubbo:service interface="cn.itcast.core.service.TestTbService" ref="testTbService"/>

3、服务消费方配置

	<!-- Dubbo的消费方 -->
	<!-- 计算机名 -->
	<dubbo:application name="babasport-console"/>
	
	<!-- 注册中心 -->
	<dubbo:registry address="192.168.1.110:2181" protocol="zookeeper"/>
	
	<!-- 获取接口及实现类 -->
	<dubbo:reference interface="cn.itcast.core.service.TestTbService" id="testTbService"/>
	

	