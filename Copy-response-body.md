在Response body界面里，像JSON数据和XML数据为了显示漂亮，可操作，都进行了特殊的格式化处理，如果直接复制其内容，得到的结果，可能并不是你想要的，如JSON的格式会乱掉。所以，YuiAPI在v1.0.1版增加了复制功能，且包括两种格式：

- 格式化字符串
- 不带缩进且没有格式化的源字符串

如图：

![](<https://raw.githubusercontent.com/wiki/yuiitsu/YuiAPI/images/copy_response_body/02.png>)

*（图1）格式化字符串*

![](<https://raw.githubusercontent.com/wiki/yuiitsu/YuiAPI/images/copy_response_body/03.png>)

*（图2）未格式化字符串*

## 使用

获得响应结果或打开一个历史记录时，在Response Body的右上角，会有一个icon，如图：

![](<https://raw.githubusercontent.com/wiki/yuiitsu/YuiAPI/images/copy_response_body/01.png>)

- 点击icon，即会打开复制界面，如*图1*

- 点击弹出对话框左下的`Format`或`Raw`获取想要的字符串格式
- 点击弹出对话框右下的`Copy`按钮，即可完成复制到剪贴板的操作