#aws简介
AWS是亚马逊公司旗下云计算服务平台。

###亚马逊弹性计算网云（Amazon EC2）
Amazon EC2，Amazon Elastic Compute Cloud。
***可扩展，控制计算资源，重启实例时间短（计算要求 变化）***。
提供了故障恢复工具。
可以通过API控制。 灵活的配置。

###亚马逊负载均衡（Amazon ELB）
Amazon ELB，Elastic Load Balancing。
Elastic Load Balancing 提供集成化证书管理和 SSL 加密。
Elastic Load Balancing 会将流量路由到这些其他区域中运行良好的 EC2 实例。

###亚马逊虚拟私有云（Amazon VPC）
Amazon Virtual Private Cloud (Amazon VPC) 允许您在 Amazon Web Services (AWS) 云中预置一个逻辑隔离分区，让您在自己定义的虚拟网络中启动 AWS 资源。您可以完全掌控您的虚拟联网环境，包括选择自有的 IP 地址范围、创建子网，以及配置路由表和网关。

###亚马逊简单储存服务（Amazon S3）
Amazon Simple Storage Service (Amazon S3)，***安全、耐久且扩展性高***的云存储。

	aws s3api put-object --bucket text-content --key dir-1/my_images.tar.bz2 --body my_images.tar.bz2

###亚马逊（Amazon ElastiCache）
Amazon ElastiCache 让用户能够非常轻松地部署 Memcached 或 Redis 兼容型缓存环境。使用 AWS 管理控制台或简单的 API 调用，您可在几分钟内访问生产就绪的云缓存集群功能，无需担心基础设施配置，也不必安装和维护缓存软件。

###亚马逊推送通知服务（Amazon Simple Notification Service）
Amazon Simple Notification Service (SNS) 是一项***快速灵活***、管理到位的消息推送服务。

	aws sns publish --topic-arn "arn:aws:sns:us-west-2:0123456789012:my-topic" --message file://message.txt

###亚马逊简单队列服务（Amazon Simple Queue Service）
Amazon Simple Queue Service (SQS) 是一项快速***可靠、可扩展***且完全托管的消息队列服务。SQS 使得云应用程序的组件去耦合大大简化，并且具有较高的成本效益。您可以使用 SQS 来传输任何容量的数据，使用任意的吞吐量，而不会丢失消息或要求其他服务永久可用。

	aws sqs send-message --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --message-body "Information about the largest city in Any Region." --delay-seconds 10 --message-attributes file://send-message.json
