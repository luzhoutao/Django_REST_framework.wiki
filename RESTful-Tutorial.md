# 关于RESTful Web Service：简介[Translated]

See Original [English Page](http://www.drdobbs.com/web-development/restful-web-services-a-tutorial/240169069?pgno=1)!

随着REST已经成为大部分Web和移动APP的缺省，接触并了解一些基础知识成为了必须。

从它出现开始的十年多时间内，REST已经成为Web开发的重要技术之一。由于所有的技术都朝着API的方向转移，它的重要性还可能继续快速地增加。每一个主流的编程语言现在都包含了构建RESTful Web服务的框架。正因如此，对于Web开发者来说，清楚地理解REST和RESTful服务非常重要。这个教程从架构上解释了REST，然后解释了如何使用REST来完成与API开发相关的任务的细节。

尽管REST代表表示性状态转移，一种针对网络的超媒体应用的架构风格，它主要被用来构建清亮的、可维护的和可扩展的Web服务。基于REST的服务被称作RESTful服务。REST并不依赖于任何协议，但是大部分的RESTful服务使用HTTP作为其底层的协议。在这篇文章中，我将探索用HTTP协议来创建RESTful服务。

## RESTful服务的特点

每一个系统都使用资源。这些资源可以是图片、视频文件、网页、商业信息、或者任何可以在基于计算机的系统中表示的东西。一个服务的目的是为了提供给客户一个可以用来访问资源的窗口。服务架构师和开发者希望这个服务易于实现、可维护、可扩展以及规模可调节。而RESTful的设计保证了这些甚至更多。总的来说，RESTful服务应该拥有下面的性质和特征（后面会详细解释）：
* 表示性（Representations）
* 消息（Messages）
* 统一资源定位符（URI）
* 一致的接口（Uniform interface）
* 无状态（Stateless）
* 资源之间的链接（Link between resource）
* 缓存（Caching）

## 表示性（Representation）

一个RESTful的服务的焦点就在资源和如何提供访问这些资源的方式。在面向对象程序设计（OOP）中，一个资源可以被简单地看作为一个对象(object)。一个资源可以由其他的资源组成。当设计一个系统的时候，第一件要做的事就是确定资源和确定这些资源是如何相互联系在一起的。这类似设计数据库的第一步：确定实体和关系。

一旦我们确定了我们的资源，下一件我们需要完成的工作就是找一个方法来表示我们的系统中的这些资源。你可以使用任何格式来表示这些资源，因为REST并没有对资源表示的格式提出限制。

比如说，根据你的需求，你可以决定是使用JSON还是XML。如果你将构建一个Web服务用在网页中的AJAX调用，那么JSON是一个好的选择。XML可以用来表示更加复杂的资源。比如说，一个资源叫做“Person”可以表示成下面的样子：

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/JSON.jpg)

事实上，你可以使用不止一个格式，然后根据客户端的类型活着一些请求的参数来确定用那一个格式来响应。不管你使用什么格式，一个好的表示应该有一些明显的性质：
* 客户端和服务器都能够理解这种表示的格式
* 能够完全表示一个资源。如果需要部分地表示一个资源，那么你应该考虑将这个资源分解成子资源。将一个大的资源分成若干个小的资源也允许你转换一个更小的资源。更小的资源意味着要求更少的时间来创建和转移它们，这样也就意味着提供了更快的服务
* 能够将资源相互链接起来。这可以通过将URI或者相关的资源的唯一的ID放倒资源的表示中

## 消息（Message）

客户端和服务通过消息进行沟通。客户端发送一个请求到服务器，然后服务器回复一个响应。除了真实的数据，这些信息也包含了一些关于这个信息的元数据。有一些关于HTTP1.1的请求和响应格式的背景知识对于设计一个RESTful的Web服务非常重要。

#### HTTP请求

一个HTTP的格式如下：

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/request.jpg)

<VERB>是HTTP method中的其中一个（GET, PUT, POST, DELETE, OPTION等）
<URI>是这个操作将要执行的资源的URI
<HTTP Version>是HTTP的版本，通常是“HTTP v1.1”
<Request Header>包含了一个名值对的集合。这些设置包含了关系消息和它们的发送方的信息，比如客户端的类型，客户端支持的格式，消息体的格式类型，响应的缓存设定和其他更多的信息
<Request Body>是真实的消息内容。在RESTful服务中，这是资源的表示在消息中存放的地方。
没有标志来表示HTTP消息中每一个部分的起始和终点。
下面是POST请求的一个例子，用来插入一条新的Person资源

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/post%20request.jpg)

你可以看到POST命令，接着是URI和HTTP的版本信息。这个请求也包含一些请求头。Host是服务器的地址。Cotent-Type告诉消息体内容的类型。Cotent-Length是消息体中数据的长度。用来验证整个消息体已经被接收。注意消息没有起始或者结束的标志。

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/get%20request.jpg)

这个请求中没有消息体。Accept头告诉服务器客户端支持的不同表示格式。如果服务器可以支持多个表示的格式，它可以在运行时根据Accept头的信息来确定响应的表示格式。User-Agent包含了关于发出这个请求的客户端类型信息。Accept-Encoding/Language告诉关于这个客户端支持的编码和语言。

#### HTTP Response

下面的图是响应的格式：

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/response.jpg)

服务器返回<response code>，包含了请求的状态。这个响应码一般来说是一个三位数的HTTP状态码。
<Response Header>包含了原数据和关于响应消息的设定。
<Response Body>包含了如果请求成功的得到的资源表示。
下面是对前面POST请求的一个响应

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/post%20response.jpg)

响应码是200 OK，意味着一切都很顺利，响应消息包含了请求的资源的有效的表示。这里，根据Cotent-Type的头信息，这个资源的表示是一个HTML文档。消息的头信息的含义可以从字面上理解，但是我会之后在这篇文章中讨论其中的一些。还有许多其他的属性。你可以私用Fiddler这个免费的工具来捕捉和检查这些HTTP请求和响应。

## 定位资源

REST要求每一个资源都至少拥有一个统一资源定位符（URI）。一个RESTful服务使用像可读的URI这样的目录结构来定位它的资源。一个URI的任务是用来定位一个资源或者资源的集合。而真正的操作是由HTTP的动词确定的。URI不应该说任何关于操作或者动作的东西。这就是我们可以使用不同的HTTP动词来调用同一个URI来执行不同的操作。

假设我们拥有一个Person的数据库，我门想要将它通过一个服务暴露给外部世界。一个Person资源可以像下面那样被定为：
http://MyService/Person/1
这个URL有下面的格式：
Protocol://ServiceName/ResourceType/ResouceID

下面是一些对于具有好的结构的URI的一些重要的推荐
* 使用复数名词来命名你的资源
* 避免使用空格，它们会造成困惑。使用下划线_或者连字符-
* URI是大小写敏感的。可以使用驼峰式的，或者全部小写
* 你可以使用自己的命名风格，但是在整个服务中保持一致。确保你的客户能够意识到这种规范。这会使你的客户能够在意识到资源的层次结构和URI规范之后自然地构建URI
* URI一般不会改变，因此在决定你的服务的URI的时候，请仔细的想一下。如果你需要改变资源的位置，不要丢弃旧的URI；如果用户使用旧的URI来访问你的资源，使用300状态码并将它重定向到新的位置
* 避免使用动词来为你的资源命名，除非你的资源真的就是一个操作或者一个过程。动词更加合适用在命名操作。比如说，一个RESTful服务不应该有下面的URI
    * http://MyService/FetchPerson/1
    * http://MyService/DeletePerson?id=1

#### URI中的查询的参数

前面的URI是通过请求的参数来构建的。
http://MyService/Person?id=1
使用请求参数的方法也能够工作得很好，REST也不阻止你使用请求参数。但是这种方法有一些缺点：
* 增加复杂度，降低可读性；而且要是请求的参数增加时将会更加严重
* 搜索引擎的爬虫和索引器像谷歌会忽视带有请求参数的URI。如果你在开发Web的话，这可能是一个巨大的缺点，因为你的Web服务会被搜索引擎所忽视

使用查询参数的基本目的是给一个需要数据的操作提供参数。比如说，如果你想要资源表示的格式由客户端来确定。你可以通过增加一个参数来实现，格式之间没有父子层次关系，因此不能通过／来实现。

查询参数也允许可选的参数。这对于URI来说是不可能的。你应该只为它本身的目的来使用查询参数：提供执行一个过程的参数。

## 一致的接口（Uniform Interface）

RESTful系统应该有一个统一的接口。HTTP1.1提供了一套方法（method），可以实现这个目的。其中比较重要的是：
* GET：读取一个资源（safe）
* PUT：插入一个新的资源；如果存在的话更新这个资源（Idempotent）
* POST：插入一个新的资源。也可以用来更新一个已经存在的资源
* DELETE: 删除一个资源（Idempotent）
* OPTIONS: 列出资源允许的操作（safe）
* HEAD: 返回响应头，没有响应体（safe）

一个安全（safe）的操作是指这个操作对于资源的初始值没有任何副作用。比如说，数学上的操作“被1除”是一个安全操作，因为不管你用1除多少次，初始的值永远不会改变。一个idempotent操作是指不管执行多少次，这个操作会给出相同的结果。比如说，数学上的乘0操作是一个idempotent操作，因为不管你乘多少次的0，结果都是相同的。相似地一个安全的HTTP方法不会对服务器上的任何资源产生影响。一个idempotent HTTP方法不论执行多少次都有相同的结果。在一个不可靠的web环境中，客户端可能会发起多次的请求，而将不同的方法分类为safe和idempotent使得能够更加容易地预测结果。

GET可能是最广泛的方法。它用来获得一个资源。

HEAD只返回响应头和空的响应体。这个方法在你不需要资源的完整表示时可以使用。比如说HEAD可以被用来快速的检查是否一个资源存在一个服务器上。

OPTION方法被用来列出对于资源允许的操作。比如说下面的请求：

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/options%20request.jpg)

在授权和认证请求之后，服务会返回如下的结果

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/options%20response.jpg)

第二行包含了这个客户端允许执行的一系列操作。

你应该按这些方法设计的用途来使用这些方法。比如说，绝对不要用GET在服务器上创建或者删除一个资源；如果你这么做了，这将会使你的客户非常的困惑，他们可能会执行了一些意想不到的操作。为了说明，我们来看一下这个操作。

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/wrong%20get%20request.jpg)

根据HTTP1.1的说明，一个GET方法应该从服务器上获取资源。但是你能够非常统一的实现你的服务使得这个请求实际上删除了一个Person。这个请求可以可以完美的工作，但是这不是一个RESTful的设计。相反，使用DELETE方法来删除一个资源：

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/correct%20delete%20request.jpg)

REST推荐一个一致的接口，同时HTTP提供了一致的接口。但是，还需要服务的架构师和开发人员来保持一致性。

#### PUT和POST的不同点

对于这两个方法的简单描述几乎都是一样的。但是，这两个方法确实使许多开发人员非常困惑。让我们来讨论一下他们的区别。

最关键的不同点在于PUT方法是idempotent而POST方法并不是。不论你发送多少次的PUT请求，结果都是一样的。POST不是一个idempotent方法。进行多次POST请求可能会导致服务器上不同的资源被创建。

另一个区别是，对于PUT方法，你一定总是给出完整的资源URI。这暗示着客户端应该能够构建资源的URI，即使这个URI定位的资源并不存在于服务器中。当客户端负责为资源确定一个唯一的name或者id时，这将成为可能。但是如果客户端无法猜测资源完整的URI，那么你只能使用POST

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/post%20vs%20put.jpg)

非常清楚，不论发出多少次PUT请求，都不会修改或者创建多余1个的资源。当资源存在的时候PUT和POST操作是相同的，都更新已经存在的资源。对于没有给出完整URI的POST请求每次都会创建一个新的资源，这不是idempotent的操作。注意，POST请求也能够更新资源。

## 无状态（stateless）

一个RESTful的服务是无状态的，并不为任何客户端维护应用的状态。一个请求不可能依赖于一个过去的请求，一个服务独立的处理每一个请求。HTTP是一个无状态的协议，你需要一些额外的操作来实现一个有状态的服务。我们需要清楚的理解有状态和无状态的设计，来避免误解。

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/stateless.jpg)

这是一个有状态的请求。为了处理第二个请求，服务器需要记住客户端请求的最后一个PersonID。换句话说，服务器徐哟啊记住当前的状态，否则第二个请求无法被处理。将你的服务设计成一个请求绝不引用前面的请求。无状态服务更加容易维护、更加可扩展。而且这样的服务可以提供更好的请求响应时间，因为这更加容易进行负载均衡。


## 资源之间的链接

一个资源的表示可以包含到其他资源的链接，就像一个HTML页面包含到其他页面的链接。一个服务返回的资源表示应该驱动一个过程流，就像网站一样。当你访问任何网站，你都会被展示一个索引页面。你点击上面的链接，然后移动到另一个页面，等等。这里，资源的表示是HTML文档，用户是在这些文档的驱动下浏览整个网站。用户在来到网站时不需要一个地图。服务本身可以，也应该这样被设计。

比如说客户端请求一个资源，这个资源包含了其他的资源。我们不直接将其他的资源装入响应中，而是将其他资源的URI链接放倒资源中，这样能够使得资源的表示更加小。

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/link%20between%20resource.jpg)


## 缓存

缓存是指存储产生的结果，并且当新的请求到来的时候，使用存储的结果而非去再次产生这个资源。这个可以在服务器、客户端或者任何它们之间的组分来完成，比如proxy代理。缓存是提高服务性能的好方法。但是如果不合适的管理，他会导致客户端收到过期的结果。

缓存可以通过HTTP头部来控制。

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/caching1.jpg)

这些头部的值可以配合Cache-control的头来检查是否缓存了的结果仍然有效。Cache-Control头部中最常见的指令如下：

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/cachine2.jpg)

取决于资源的本质，一个服务可以决定这些头和指令的值。比如，提供股市更新的服务会保持缓存的年龄尽可能低或者甚至关闭缓存，因为这是一个关键的信息，用户必须任何时间获得最新的结果。另一方面，一个公共的图片仓库，它的内容不那么频繁地改变，就会使用一个更长的缓存时间和慢缓存规则。服务器、客户端、任何中间的部分应该遵循这些指令来避免提供过时的信息。

## 写文档

![](https://github.com/luzhoutao/Django_REST_framework/blob/master/Rest_Tutorial_Images/document.jpg)


总结：

RESTful提供了一种轻量的Web服务设计原则，同时HTTP又提供了很好的特点来满足一个RESTful服务的要求，比如一致的接口和缓存。但是还是需要开发人员理解这些基本的概念来开发出一套规范的RESTful接口。RESTful框架的核心在于资源的表示，资源的定位，资源的请求和传递；对于良好的设计和使用规范，要求有一套统一的接口以及无状态的请求，还有类似索引网页的资源间相互链接；最后还可以利用缓存在改善获取资源的性能。