# OpenPitrix

> OpenPitrix 是一款开源的多云下的应用程序管理系统。

## 背景

云计算在今天已经被绝大多数的企业所采用，具知名混合云厂商[RightScale最近的调查](https://www.rightscale.com/blog/cloud-industry-insights/cloud-computing-trends-2018-state-cloud-survey)显示，在不久的将来，会有越来越多的厂商采用多云管理。客户有太多的理由来选择多云管理了，其中最大的原因莫过于采用单一的供应商，会导致被锁定。

因此，如何管理多云环境，并在多云的环境下进行自动化，正在成为众多企业的刚需，而在这其中，应用程序的管理显得尤为的重要。进一步讲，颇具挑战的是创建一个一站式的软件仓库，来管理不同类型的应用程序，其中包括传统的应用（或者称之为单体应用）、微服务应用、已经近来发展迅猛的Serverless 应用等，OpenPitrix 就是为了解决这些问题而生的。以一句话来描述OpenPitrix：

> OpenPitrix 是一款开源项目，用来打包、部署和管理不同类型的应用，诸如传统应用、微服务应用、以及 Serverless 应用，而且还是在多云的环境下完成，其中包括AWS, Azure, Kubernetes, QingCloud, OpenStack, VMWare 等等

微服务，即众所周知的微服务架构，这是程序设计的必然趋势，企业创建新的应用时选择的主要方式。 另外，开源项目Kubernetes已经成为事实上的[编排平台的领导者](https://www.cncf.io/blog/2017/06/28/survey-shows-kubernetes-leading-orchestration-platform/)，其在自动化部署、扩展性、以及管理容器化的应用有着独特的优势。

另外，有大量的用户想将传统遗留应用在毋须改变架构的情况下迁入到云计算平台中，而往往这些用户采用微服务架构，或者是 Serverless 架构的还是比较遥远的事情，所以，OpenPitrix 还有一项重要的任务，那就是帮助这些用户将他们的传统应用迁入到云计算平台中。

## 主要的功能

* 支持多个云平台，如AWS, Azure, Kubernetes, QingCloud, OpenStack, VMWare 等等
* 云平台的支持是高度可扩展和插拔的
* 支持多种应用程序的类型：传统应用、微服务应用、Serverless 应用
* 应用程序的支持也是高度可扩展的，这也就意味着无论将来出现哪种新的应用程序类型，OpenPitrix 平台都可以通过添加相应的插件来支持它。
* 应用程序的仓库是可配置的，这也就意味着由 OpenPitrix 所驱动的商店，其应用均是可以用来交易的。
* 应用程序库的可见性是可配置的，包括公开、私有或仅让某特定的一组用户可访问，由 OpenPitrix 所驱动的市场，每个供应商都能够操作属于她/他自己的应用商店。

## 用户场景实例

## 架构图


![](https://raw.githubusercontent.com/openpitrix/openpitrix/master/docs/images/arch.png)

## 应用程序仓库子系统

![](https://user-images.githubusercontent.com/4156721/37906252-059bb3e8-3134-11e8-94a6-205ff5238f0f.png)

## 如何将传统的应用迁移到多云的环境

### 规范

### 架构

![](https://user-images.githubusercontent.com/5917832/36823467-41578c6e-1d38-11e8-945a-e58986d63edd.png)

### 应用程序镜像

## 如何支持多种类型的应用



![](https://user-images.githubusercontent.com/4156721/37906296-33be634c-3134-11e8-8c41-d60efa07f8fd.png)
## 总结

我们规划未来的 OpenPitrix 会增加更多的功能，例如：

* 针对开发者的工作台，可以让开发者在此以极简的方式开发应用。
* 用户可以查看使用其应用程序的所有状态
* 计费功能
* ......

OpenPitrix 将逐步发展为多云环境下应用程序管理系统的全方位的解决方案。
