## release 0.4.5 for motor support

**支持异步 mongodb 驱动 motor**

该版本提供了对 motor 这个异步的 mongodb 驱动的支持，现在你可以在 turbo 中使用 motor 进行异步的读写了。turbo 对 motor 的支持是通过 [turbo-motor](https://github.com/wecatch/turbo-motor) 来完成的，它是 turbo 的一个插件。

**从安装包中移除 tests**

该版本移除 tests 目录到 src 包外，理由详见[python-guide](http://docs.python-guide.org/en/latest/writing/structure/#test-suite)

**代码风格的大量改进**

0.4.5 严格遵循 [pep8](https://www.python.org/dev/peps/pep-0008/) 的代码规范。

**增加了使用 mysql 数据的 demos**

turbo 其实是支持 mysql 等关系型数据库的，借助 sqlalchemy，可以更好的在 turbo 中使用 mysql，demos 增加了对 mysql 的使用，并演示了在 mysql 以及 mongodb 共存的情况下，在 turbo 的项目中是如何实践的

