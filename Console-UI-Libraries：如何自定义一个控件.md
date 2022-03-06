# Console-UI-Libraries：如何自定义一个控件
**Console-UI-Libraries最大的好处，就是基于`basic_controls`类，任何你想要的控件都可以自定义！！教程如下：**

***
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
- 控件`void Print()`函数外的任何输出函数均可能无效，请不要使用它们，这可能导致错误