1、https://github.com/microsoft/ebpf-for-windows/blob/main/docs/vm-setup.md

未能加载文件或程序集“Newtonsoft.Json”或它的某一个依赖项。找到的程序集清单 --解决


参考https://zhuanlan.zhihu.com/p/25624624600解决windows 11下安装hyper无法快速启动虚拟机创建问题
具体做法是：新建一个名为 VMCreate.exe.config 的空文件，写入以下内容后移动到 C:\Program Files\Hyper-V 目录。这时再运行“Hyper-V 快速创建”就 OK 了。

<configuration>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="Newtonsoft.Json" publicKeyToken="30ad4fe6b2a6aeed" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-12.0.0.0" newVersion="13.0.0.0" />
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
</configuration>

