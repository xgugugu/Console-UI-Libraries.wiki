
***

## 方法一：使用基类`Controls::basic_controls`创建新控件（`controls.hpp`）

一个典型的控件，如文本(text)控件，应该具有如下基本格式：

	class Text: public basic_controls {
		public:
			void Print() {
				
			}
			void Event(INPUT_RECORD input) {
				
			}
	};

**其中：**
- `void Print()`表示打印，将在每帧的输出前运行，用于显示该控件。请使用`Window`命名空间下的函数`write(const char*)`以输出字符数组。
- `void Event(INPUT_RECORD input)`用于接受控制台的所有输入事件，如何使用参数`INPUT_RECORD input`参见：[INPUT_RECORD 结构 - Windows Console | Microsoft Docs](https://docs.microsoft.com/zh-cn/windows/console/input-record-str)

**注意：**
- 调整光标位置及修改输出颜色的函数请使用`Window`命名空间下的`gotoxy(short, short)`及`color(int, int)`函数，自行编写的函数可能导致闪屏/无效等问题

***

## 方法二：使用类模板`Controls::Custom`自定义输出及事件处理（`custom.hpp`）
> **本方法仅在`#3`及以后的版本中受到支持**

**使用方法：**

- 定义一个具有自定义输出的`Custom`类
###
	void custom_print() {
		//处理输出
	}
	Controls::Custom<custom_print> c1;
	c1.Join();

- 定义一个具有自定义输出及事件处理的`Custom`类
###

	void custom_print() {
		//处理输出
	}
	void custom_event(INPUT_RECORD input) {
		//处理事件
	}
	Controls::Custom<custom_print, custom_event> c1;
	c1.Join();

**注意：**
- 调整光标位置及修改输出颜色的函数请使用`Window`命名空间下的`gotoxy(short, short)`及`color(int, int)`函数，自行编写的函数可能导致闪屏/无效等问题