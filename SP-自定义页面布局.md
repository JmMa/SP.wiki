
SharePoint 添加页面使用自定义的页面布局操作如下：

1.	【设置】->【设计管理器 】
签出oslo 模版页，用于后面新建页面布局。
 
2.	【编辑页面布局】->【创建页面布局】->输入页面布局名称如:CatlContentLayout
 
3.	在SharePoint 设计器，选择【页面布局】->右键签出并高级编辑刚新建页面布局。
 
删除【<!--MS:<asp:ContentPlaceHolder ID="PlaceHolderMain" runat="server">-->】
和【<!--ME:</asp:ContentPlaceHolder>-->】中间内容
 
4.	签入页面并发布后，在重新打开【设计管理器】->【编辑页面布局】-点击刚刚创建页面->【代码段】->工具栏【Web 部件区域】->【复制到剪切板】
- 
 
打开SharePoint 设计器，【页面布局】->右键编辑刚新建布局文件->将剪切板内容赋值到【<!--MS:<asp:ContentPlaceHolder ID="PlaceHolderMain" runat="server">-->】
和【<!--ME:</asp:ContentPlaceHolder>-->】中间
 
7．在【设置】->【添加页】
 
8. 浏览页面点击编辑->【页面布局】->选择文章页面【CatlContentLayout】
 
