1. C:\Program Files\Common Files\microsoft shared\Web Server Extensions\15\TEMPLATE\CONTROLTEMPLATES
2. 修改文件 Welcome.ascx
3. 添加
<SharePoint:MenuItemTemplate runat="server" ID="ID_LoginAsDifferentUser"
                                 Text="<%$Resources:wss,personalactions_loginasdifferentuser%>"
                                 Description="<%$Resources:wss,personalactions_loginasdifferentuserdescription%>"
                                 MenuGroupId="100"
                                 Sequence="100"
                                 UseShortId="true"
                                 />