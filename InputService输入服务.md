# InputService输入服务

输入服务通过暴露简单的接口隐藏不同设备之间的输入差异

Input services hide input differences between different devices by exposing simple interfaces

在不同的场景中切换的时候，会遇到多个运行的场景调用同一个键位的情况。

例如在即时战斗中，确定键是作为攻击键的，但是在剧情场景中，确定键作为对话键，为了能够切换这些场景，框架提供一个*输入环境的栈*。

每次新的环境压入时，都会只相应这个环境的输入请。例如，当在游戏中开启菜单时，确定键只会被菜单获取到。尽管游戏场景也在运行，但是不会获取到对应的操作。

When switching between different environment, you will encounter multiple scenes that call the same key. 

For example, in an battle, the key is determined as an attack key, but in the scenario environment, the key is determined as a dialog key, and in order to be able to switch between these scenes, the framework provides a stack of *input environments*. 

Every time a new environment is pushed in, it will only be input for this environment. For example, when the menu is opened in the game, the comfirm button will only be retrieved by the menu. Although the game scene is also running, it will not get the corresponding operation.

# AnyService/某个服务

//关于服务的介绍

//Introduction about service.

---

## 变量和常量 Variable and constant

### 枚举 Enumeration
#### 环境枚举 Environment enumeration type

Environment type for scene.

每个场景都场景定一个操作环境

例如：战斗场景和对话场景，使用的就是一套不同的操作环境。

UI也被归入到一个场景中，场景加载时，根据数据导入需要的UI模块。

Each scene has an operating environment

For example: battle scenes and dialogue scenes use a different set of keyboard operating environments.

The UI is also specified into a scene. When the scene is loaded, the required UI module is imported according to the data.

``` c#
public enum Environment
{
	UI,             //UI场景
	Story,          //故事场景
	Battle,         //战斗场景
}
```



## 方法和接口 Method and interface

### 接口名 Interface Name

### 方法名 Method Name

//方法的介绍 Introduction to method。

**返回值 Return Value** 返回值的介绍 Introduction to return value

**参数1 Argument1** 参数的介绍 Introduction to argument

**参数2 Argument2** 参数的介绍 Introduction to argument


