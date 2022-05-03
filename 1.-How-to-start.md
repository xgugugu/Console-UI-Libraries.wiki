**引入头文件：**

    #include "include.hpp"
    #include "render.hpp"
    #include "input.hpp"
    #include "text.hpp"
    #include "button.hpp"
    #include "textbox.hpp"

**初始化输入输出：**

    Render::Start(窗口高度, 窗口宽度);
    Input::Start();

**使用命名空间：**

> 本库所有自带控件均在命名空间`Controls`内

    using namespace Controls;