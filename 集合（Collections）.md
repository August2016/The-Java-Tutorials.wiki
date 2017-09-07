This section describes the Java Collections Framework. Here, you will learn what collections are and how they can make your job easier and programs better. You'll learn about the core elements — interfaces, implementations, aggregate operations, and algorithms — that comprise the Java Collections Framework.

这一节讲述JAVA集合框架。通过此节的内容学习，你将学到集合是什么？它如何让你的工作更容易，让你的程序更好。你将会学习到集合以下几部分：接口、实现、聚合、算法，这些部分构成了整个集合框架。
# 介绍（Introduction）
tells you what collections are, and how they'll make your job easier and your programs better. You'll learn about the core elements that comprise the Collections Framework: interfaces, implementations and algorithms.

告诉你集合是什么，让你的工作更容易，让你的程序更好。你讲会学到集合的核心构成部分：接口、实现、聚合、算法。

A collection — sometimes called a container — is simply an object that groups multiple elements into a single unit. Collections are used to store, retrieve, manipulate, and communicate aggregate data. Typically, they represent data items that form a natural group, such as a poker hand (a collection of cards), a mail folder (a collection of letters), or a telephone directory (a mapping of names to phone numbers). If you have used the Java programming language — or just about any other programming language — you are already familiar with collections.

 集合（有时候也叫容器），简单来说就是把多个元素组成一个单元的一个对象。集合被用语存储、取回、操作和表示聚合数据。
一般情况下，它们表示构成自然群体的数据项，例如：扑克牌（纸牌的集合），邮件文件夹（邮件集合），或者电话簿（人名到电话的映射）。如果你使用过JAVA变成语言（或者其它编程语言），你已经对集合很熟悉了。

## What Is a Collections Framework?

## 什么是集合框架？

A collections framework is a unified architecture for representing and manipulating collections. All collections frameworks contain the following:

集合框架是用于表示和操纵集合的统一架构。所有的集合框架包含以下内容：

Interfaces: These are abstract data types that represent collections. Interfaces allow collections to be manipulated independently of the details of their representation. In object-oriented languages, interfaces generally form a hierarchy.

接口：这些是表示集合的抽象数据类型。接口允许集合被被操作而不依赖于其实现细节。在面向对象语言中，==接口通常形成层级结构（接口经常作为规范）==。

Implementations: These are the concrete implementations of the collection interfaces. In essence, they are reusable data structures.

实现：这些是集合接口的具体实现。实质上，它们是可重用的数据结构。

Algorithms: These are the methods that perform useful computations, such as searching and sorting, on objects that implement collection interfaces. The algorithms are said to be polymorphic: that is, the same method can be used on many different implementations of the appropriate collection interface. In essence, algorithms are reusable functionality.

算法：这些是在集合接口的实现对象上执行有效计算（如搜索和排序）的方法。这些算法被认为是多态的：也就是说，相同的方法可以在适当的集合接口的许多不同实现中使用。实质上，算法是可重复使用的功能。

Apart from the Java Collections Framework, the best-known examples of collections frameworks are the C++ Standard Template Library (STL) and Smalltalk's collection hierarchy. Historically, collections frameworks have been quite complex, which gave them a reputation for having a steep learning curve. We believe that the Java Collections Framework breaks with this tradition, as you will learn for yourself in this chapter.

除了Java Collections Framework之外，最着名的集合框架示例是C ++标准模板库（STL）和Smalltalk的集合层级结构。历史上，集合框架非常复杂，这使得他们学习曲线陡峭。我们相信，Java Collections Framework突破了这一传统，您将在本章中为自己学习。

Benefits of the Java Collections Framework

## Java集合框架的优点

The Java Collections Framework provides the following benefits:

Java集合框架提供以下优点：

Reduces programming effort: By providing useful data structures and algorithms, the Collections Framework frees you to concentrate on the important parts of your program rather than on the low-level "plumbing" required to make it work. By facilitating interoperability among unrelated APIs, the Java Collections Framework frees you from writing adapter objects or conversion code to connect APIs.

减少编程工作：通过提供有用的数据结构和算法，集合框架可以让您专注于程序的业务逻辑实现而不用重复造轮子。API兼容（继承顶层接口），无须编写额外的适配类和转换代码。

Increases program speed and quality: This Collections Framework provides high-performance, high-quality implementations of useful data structures and algorithms. The various implementations of each interface are interchangeable, so programs can be easily tuned by switching collection implementations. Because you're freed from the drudgery of writing your own data structures, you'll have more time to devote to improving programs' quality and performance.

提高质量：JAVA集合框架提供高性能，高可用实现的数据对象和算法。相同接口的不同实现可以相互替换，因此在编程时可以非常容易的替换接口实现方法。因为不用关注具体实现，你可以花更多时间提高代码质量和性能。


Allows interoperability among unrelated APIs: The collection interfaces are the vernacular by which APIs pass collections back and forth. If my network administration API furnishes a collection of node names and if your GUI toolkit expects a collection of column headings, our APIs will interoperate seamlessly, even though they were written independently.

API兼容：结合接口定义了集合API协议。如果我的网络管理API提供了一个节点名称的集合，并且如果您的GUI工具包需要列标题集合，我们的API都可以无缝兼容，即使它们是独立编写的。

Reduces effort to learn and to use new APIs: Many APIs naturally take collections on input and furnish them as output. In the past, each such API had a small sub-API devoted to manipulating its collections. There was little consistency among these ad hoc collections sub-APIs, so you had to learn each one from scratch, and it was easy to make mistakes when using them. With the advent of standard collection interfaces, the problem went away.

降低学习成本：许多API把集合作为参数并把集合作为返回结果。  在过去，每个这样的API都有一个小的子API专门用来操纵它的集合。这些特别收集子API之间几乎没有一致性，因此您必须从头开始学习每一个API，并且在使用它们时容易犯错误。随着标准接口的出现，问题就消失了。

Reduces effort to design new APIs: This is the flip side of the previous advantage. Designers and implementers don't have to reinvent the wheel each time they create an API that relies on collections; instead, they can use standard collection interfaces.

降低设计新API成本：许多API把集合作为参数并把集合作为返回结果。  这是另一个优势。创建一个依赖于集合的API时，设计者和实现者可以直接使用标准集合接口而无需重复造轮子。

Fosters software reuse: New data structures that conform to the standard collection interfaces are by nature reusable. The same goes for new algorithms that operate on objects that implement these interfaces.

重用：符合标准集合接口的新数据结构本质上是可重用的。对于实现这些接口的对象的新算法也是如此。


