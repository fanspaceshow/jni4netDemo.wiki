### 环境要求  

- Eclipse Java EE IDE for Web Developers.  
Version: Oxygen.2 Release (4.7.2)  

- JDK8  

- Visual Studio 2013

- 环境变量配置csc

![20200103102942](img/20200103102942.png)


### 步骤  
1. 下载jni4net工具  
![20200106142529](img/20200106142529.png)  
解压项目  
![20200106144017](img/20200106144017.png)
2. 创建Java项目  
3. 将jni4net的dll和jar包文件复制到项目根目录下  
![20200106144200](img/20200106144200.png)
![20200121094128](img/20200121094128.png)
![20200121094145](img/20200121094145.png)
4. 新建compile文件夹（名字随意）将build.cmd，和你需要调用的所有dll文件复制到该文件夹下。  
![20200106144509](img/20200106144509.png)
5. 执行cmd命令  
打开cmd，将目录切换到刚解压出来的jni4net文件下的bin目录下，找到proxygen.exe  
![20200106144034](img/20200106144034.png)  
执行如下命令
.\proxygen.exe "DLL所在路径" -wd "生成目标路径" -dp .Net依赖的DLL
```bat
.\proxygen.exe E:\CWorkspace\PrintHelper\bin\Release\PrintHelper.dll -wd E:\compile -dp E:\CWorkspace\PrintHelper\bin\Release\O2S.Components.PDFRender4NET.dll
```
6. 执行build.cmd  效果如下  
![20200106151148](img/20200106151148.png)

7. 把生成好的jar包和dll，及所有原DLL文件都复制到项目根目录下  
![20200106151314](img/20200106151314.png)

8. 写java代码调用
代码见项目案例 [案例](https://github.com/fanspaceshow/jni4netDemo/blob/master/jni4netprint/src/com/test/circle/MyTest.java)

9. 我已经写好bat文件，以后不需要手输命令，在这批处理文件里，配好路径，执行批处理即可。  
![20200106144555](img/20200106144555.png)


