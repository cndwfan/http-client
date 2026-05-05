# Polarion 升级指南：22R1 → 2304（Ubuntu 24.04）

## 目录

1. [升级概述](#1-升级概述)
2. [升级路径说明](#2-升级路径说明)
3. [前置条件与环境要求](#3-前置条件与环境要求)
4. [升级前准备工作](#4-升级前准备工作)
5. [第一阶段：升级 Java 到 OpenJDK 17](#5-第一阶段升级-java-到-openjdk-17)
6. [第二阶段：执行 Polarion 升级](#6-第二阶段执行-polarion-升级)
7. [第三阶段：升级后启动与验证](#7-第三阶段升级后启动与验证)
8. [第四阶段：配置变更（22R2 版本引入）](#8-第四阶段配置变更22r2-版本引入)
9. [第五阶段：配置变更（2304 版本引入）](#9-第五阶段配置变更2304-版本引入)
10. [第六阶段：第三方组件更新](#10-第六阶段第三方组件更新)
11. [第七阶段：升级后可选操作](#11-第七阶段升级后可选操作)
12. [故障排查](#12-故障排查)
13. [升级检查清单](#13-升级检查清单)

---

## 1. 升级概述

本指南适用于在 **Ubuntu 24.04** 系统上将 **Polarion 22R1** 升级到 **Polarion 2304** 版本。

> **重要提示：** 升级包是累积更新，从 22R1 升级到 2304 时，需要同时处理 22R2 和 2304 两个版本引入的所有变更。

**关键变化摘要：**

| 变更项 | 说明 |
|--------|------|
| Java 版本 | 从 OpenJDK 11 升级到 **OpenJDK 17**（必须） |
| JavaScript 引擎 | Nashorn 移除，**GraalVM** 成为唯一引擎 |
| 导航界面 | 新增 Navigation Header |
| 主机过滤 | 新增请求主机名过滤安全机制 |
| Pages 监视器 | 新增 Watchers for Pages 功能 |
| 嵌入式帮助 | 替换为 Support Center 在线链接 |

---

## 2. 升级路径说明

```
Polarion 22R1  ──→  (跨越 22R2)  ──→  Polarion 2304
```

由于升级包是累积的，可以直接从 22R1 升级到 2304，但必须处理 22R2 和 2304 版本各自引入的配置变更和注意事项。

**升级主要步骤：**

1. 升级 Java 到 OpenJDK 17
2. 执行 Polarion 更新脚本
3. 处理 22R2 版本引入的配置变更
4. 处理 2304 版本引入的配置变更
5. 更新第三方组件（如有需要）
6. 更新 Variants Server Add-on（如有使用）
7. 更新已使用的扩展

---

## 3. 前置条件与环境要求

### 3.1 硬件/系统要求

- **操作系统：** Ubuntu 24.04 LTS
- **磁盘空间：** 确保有足够空间，升级过程会将 `data` 目录（可能数百 GB）移动到备份位置

### 3.2 第三方软件版本要求

| 组件 | 要求版本 | 说明 |
|------|----------|------|
| **Java** | OpenJDK 17（推荐 Temurin 17 LTS） | **必须升级** |
| **Apache** | 2.4.29+ | 需安装 `mod_proxy_ajp`、`mod_proxy_wstunnel` 和 Subversion 模块 |
| **Subversion** | 推荐 1.10.x 或 1.14.x（支持 1.8.19+） | |
| **PostgreSQL** | 发行版最新支持版本（最低 10.6） | |

### 3.3 准备材料

- Polarion 2304 升级包（`PolarionUpdate*.zip`）
- 当前有效的 License Key Code（格式：`POL-12321-AB34-GFG8767-H86HK`）
- 拥有对整个 SVN 仓库写权限的用户

---

## 4. 升级前准备工作

### 4.1 规划停机时间

升级完成后，Polarion 首次启动会自动执行 **全量重索引**（reindex），大型仓库可能需要数小时。在此期间用户无法使用系统。

**建议操作：**

- 选择非关键时段执行升级
- 提前通知所有用户计划停机时间
- 可以在登录页面和 Polarion Portal 中显示维护通知

### 4.2 创建备份

```bash
# 以下路径以默认安装目录 /opt/polarion 为例，请根据实际安装路径调整

# 1. 备份 SVN 仓库
sudo cp -a /opt/polarion/data/svn /backup/polarion/svn_backup_$(date +%Y%m%d)

# 2. 备份 Polarion 配置文件
sudo cp -a /opt/polarion/polarion/configuration /backup/polarion/config_backup_$(date +%Y%m%d)

# 3. 备份 polarion.properties
sudo cp /opt/polarion/polarion/configuration/polarion.properties /backup/polarion/polarion.properties.bak_$(date +%Y%m%d)

# 4. 备份访问和密码配置文件
sudo cp -a /opt/polarion/data/svn/repo/conf /backup/polarion/svn_conf_backup_$(date +%Y%m%d)

# 5. 备份 license/users 文件
sudo cp /opt/polarion/polarion/license/users /backup/polarion/users.bak_$(date +%Y%m%d)

# 6. 备份 PostgreSQL 数据库
sudo -u postgres pg_dumpall > /backup/polarion/postgres_backup_$(date +%Y%m%d).sql

# 7. 备份自定义插件和扩展
sudo cp -a /opt/polarion/polarion/plugins /backup/polarion/plugins_backup_$(date +%Y%m%d)
sudo cp -a /opt/polarion/polarion/features /backup/polarion/features_backup_$(date +%Y%m%d)
sudo cp -a /opt/polarion/polarion/extensions /backup/polarion/extensions_backup_$(date +%Y%m%d)

# 8. 备份 Java Keystore 中的证书（重要！）
sudo cp -a $JAVA_HOME/lib/security/cacerts /backup/polarion/cacerts.bak_$(date +%Y%m%d)

# 9. 备份 Apache 配置
sudo cp -a /etc/apache2 /backup/polarion/apache2_backup_$(date +%Y%m%d)

# 10. 备份 config.sh
sudo cp /opt/polarion/etc/config.sh /backup/polarion/config.sh.bak_$(date +%Y%m%d)
```

> **重要：** 确认所有备份已完成且可读取后再继续。

### 4.3 检查 Polarion Variants Server Add-on

如果已安装 Polarion Variants Server Add-on：

1. 前往 [Siemens Support Center](https://support.sw.siemens.com/)
2. 选择 "Polarion" → "Downloads"
3. 在 "Major Releases" 中选择 2304 版本
4. 下载对应的 `PolarionVARIANTSServerAddon`
5. **注意：仅在 Polarion 升级完成后再安装此 Add-on**

### 4.4 审查配置变更文档

在执行升级前，务必完整阅读本指南的 [第四阶段](#8-第四阶段配置变更22r2-版本引入) 和 [第五阶段](#9-第五阶段配置变更2304-版本引入)，了解可能影响系统的变更。

---

## 5. 第一阶段：升级 Java 到 OpenJDK 17

> **Polarion 2304 仅支持 OpenJDK 17，不再支持 OpenJDK 11。这是升级前的必须步骤。**

### 5.1 停止 Polarion 服务

```bash
# 使用 systemd（推荐）
sudo systemctl stop polarion

# 或使用 service 命令
sudo service polarion stop

# 或使用 init 脚本
sudo /opt/polarion/bin/polarion.init stop

# 确认所有相关进程已停止（NodeJS、Variants、PhantomJS 等）
ps aux | grep -E "(polarion|nodejs|purevariants|phantomjs)" | grep -v grep
```

### 5.2 备份当前 Java Keystore 中的证书

```bash
# 查看当前 Java 版本和 JAVA_HOME
java -version
echo $JAVA_HOME

# 备份 Java Keystore
sudo cp $JAVA_HOME/lib/security/cacerts /backup/polarion/java_cacerts_backup_$(date +%Y%m%d)

# 列出当前导入的证书（记录下来，升级后需要重新导入）
keytool -list -keystore $JAVA_HOME/lib/security/cacerts -storepass changeit > /backup/polarion/java_certs_list_$(date +%Y%m%d).txt
```

### 5.3 安装 Temurin OpenJDK 17

推荐使用 Adoptium 提供的 **Temurin 17 (LTS)**，该版本已与 Polarion 持续进行兼容性测试。

```bash
# 方法一：使用 Adoptium APT 源（推荐）

# 安装必要工具
sudo apt-get update
sudo apt-get install -y wget apt-transport-https gpg

# 添加 Adoptium GPG 密钥
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo gpg --dearmor -o /usr/share/keyrings/adoptium.gpg

# 添加 APT 源
echo "deb [signed-by=/usr/share/keyrings/adoptium.gpg] https://packages.adoptium.net/artifactory/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/adoptium.list

# 安装 Temurin 17
sudo apt-get update
sudo apt-get install -y temurin-17-jdk

# 验证安装
java -version
# 应输出类似：openjdk version "17.x.x"
```

```bash
# 方法二：手动安装

# 从 https://adoptium.net/temurin/releases/ 下载 Linux x64 .tar.gz
cd /tmp
wget https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.x%2By/OpenJDK17U-jdk_x64_linux_hotspot_17.0.x_y.tar.gz

# 解压到 /usr/lib/jvm/
sudo mkdir -p /usr/lib/jvm
sudo tar -xzf OpenJDK17U-jdk_x64_linux_hotspot_*.tar.gz -C /usr/lib/jvm/

# 设置 alternatives
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk-17*/bin/java 1
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk-17*/bin/javac 1
sudo update-alternatives --set java /usr/lib/jvm/jdk-17*/bin/java
```

### 5.4 重新导入证书到新的 Java Keystore

```bash
# 找到新的 Java Keystore 位置
NEW_JAVA_HOME=$(dirname $(dirname $(readlink -f $(which java))))
echo "新 JAVA_HOME: $NEW_JAVA_HOME"

# 如果之前导入过自定义证书，需要重新导入到新的 Keystore
# 示例：导入证书
# sudo keytool -importcert -alias <别名> -file <证书文件路径> -keystore $NEW_JAVA_HOME/lib/security/cacerts -storepass changeit -noprompt

# 详细操作请参考 Polarion 部署维护指南中的 "Import Java Keystore certificate" 章节
# https://polarion.plm.automation.siemens.com/documentation/latest
```

### 5.5 设置 JAVA_HOME 环境变量

```bash
# 确认新的 JAVA_HOME
NEW_JAVA_HOME=$(dirname $(dirname $(readlink -f $(which java))))
echo "JAVA_HOME=$NEW_JAVA_HOME"

# 设置系统级环境变量
echo "JAVA_HOME=$NEW_JAVA_HOME" | sudo tee /etc/environment.d/java.conf

# 使其立即生效
export JAVA_HOME=$NEW_JAVA_HOME
```

### 5.6 更新 Polarion config.sh 中的 JDK_HOME

```bash
# 编辑 Polarion 配置文件
sudo vi /opt/polarion/etc/config.sh

# 找到 JDK_HOME 配置行，更新为新的 OpenJDK 17 路径
# 例如：
# JDK_HOME=/usr/lib/jvm/temurin-17-jdk-amd64
# 或
# JDK_HOME=/usr/lib/jvm/jdk-17.x.x+y

# 验证配置
grep JDK_HOME /opt/polarion/etc/config.sh
```

---

## 6. 第二阶段：执行 Polarion 升级

### 6.1 确认服务已停止

```bash
# 确认 Polarion 已停止
sudo systemctl status polarion

# 停止 PostgreSQL
sudo systemctl stop postgresql-polarion
# 或
sudo service postgresql-polarion stop

# 注意：保持 Apache 服务运行
```

### 6.2 备份自定义插件

```bash
# 如果开发了自定义 Polarion 插件或 features，需在执行更新前备份
# 更新后需要将它们添加到 extensions 目录

if [ -d "/opt/polarion/polarion/plugins" ]; then
    sudo cp -a /opt/polarion/polarion/plugins /backup/polarion/custom_plugins_$(date +%Y%m%d)
    echo "自定义插件已备份"
fi

if [ -d "/opt/polarion/polarion/features" ]; then
    sudo cp -a /opt/polarion/polarion/features /backup/polarion/custom_features_$(date +%Y%m%d)
    echo "自定义 features 已备份"
fi
```

### 6.3 解压升级包并运行更新脚本

```bash
# 假设升级包已下载到 /tmp
cd /tmp

# 解压升级包
unzip PolarionUpdate2304*.zip -d /tmp/polarion_update_2304

# 进入更新目录
cd /tmp/polarion_update_2304

# 设置更新脚本可执行权限
chmod +x update.sh

# 以 root 身份运行更新脚本
sudo ./update.sh
```

> **注意事项：**
> - 如果更新脚本失败，请按照脚本给出的提示进行修复，然后重新运行
> - 如果出现警告提示某些资源已存在于仓库中，请打开 `warnings.txt` 文件查看详细信息
> - 需要手动合并的新版本资源文件位于：`[UPDATE]/ALM/polarion/install/default-data.zip`

### 6.4 检查用户文件

```bash
# 对比检查 users 文件的注释是否与最新默认文件一致
diff /opt/polarion/polarion/license/users /tmp/polarion_update_2304/ALM/polarion/license/users
# 如有需要，更新注释内容
```

### 6.5 升级 Polarion Variants Server Add-on（如使用）

```bash
# 仅在使用 Variants Server Add-on 时执行

# 1. 删除旧版本
sudo rm -rf /opt/polarion/bundled/purevariants

# 2. 解压新版本到相同位置
# 按照 Add-on 自带的 README.txt 中的说明进行
```

---

## 7. 第三阶段：升级后启动与验证

### 7.1 启动 PostgreSQL

```bash
# Ubuntu 系统
sudo service postgresql-polarion start

# 或使用 systemctl
sudo systemctl start postgresql-polarion
```

### 7.2 启动 Polarion 服务

```bash
# 使用 systemd（推荐）
sudo systemctl start polarion

# 或使用 service 命令
sudo service polarion start

# 或使用 init 脚本
sudo /opt/polarion/bin/polarion.init start
```

> **重要提醒：**
> - 首次启动后会自动执行全量重索引，期间系统不可用
> - 大型仓库的重索引可能需要**数小时**
> - 重索引完成后，历史数据库需要重新填充，期间 Polarion 运行速度会较慢

### 7.3 监控启动和重索引进度

```bash
# 查看 Polarion 日志
tail -f /opt/polarion/data/logs/main/log4j-main-*.log

# 查看 PostgreSQL 日志
tail -f /opt/polarion/data/logs/postgres/*.log
```

### 7.4 激活 License

1. 打开浏览器访问 Polarion Portal（例如：`http://<服务器地址>/polarion`）
2. 如果 License 无效，会自动弹出激活对话框
3. 输入 License Key Code（格式：`POL-xxxxx-xxxx-xxxxxxx-xxxxx`）

> **如果无法在线激活：** 点击 "Offline Activation" 并按照 Polarion Offline Activation Wizard 的步骤操作。

> **License 版本要求：**
> - 2015 或更高版本的 License Key 可直接使用
> - 2014 或更早版本的 License 需先在 [Polarion License 页面](https://polarion.plm.automation.siemens.com/getlicense) 获取新 Key

### 7.5 PostgreSQL 共享缓冲区检查

升级过程中，如果出现如下消息：

```
NOTICE: Polarion attempted to change value of shared_buffers in postgresql.conf to 
$v_shared_buffers_old but $v_shared_buffers_new was used instead because of low value in
/proc/sys/kernel/shmmax.
```

则需要：

```bash
# 检查当前 SHMMAX 值
cat /proc/sys/kernel/shmmax

# 根据需要调整 SHMMAX
echo "kernel.shmmax = <合适的值>" | sudo tee -a /etc/sysctl.d/99-polarion.conf
sudo sysctl -p /etc/sysctl.d/99-polarion.conf

# 手动调整 PostgreSQL shared_buffers
sudo vi /opt/polarion/data/postgres/data/postgresql.conf
# 修改 shared_buffers 为合适的值

# 重启 PostgreSQL
sudo service postgresql-polarion restart
```

---

## 8. 第四阶段：配置变更（22R2 版本引入）

由于从 22R1 升级，需要处理 22R2 版本引入的所有配置变更。

### 8.1 【必须】主机名过滤配置

**22R2 起，Polarion 会拒绝不包含认可主机名的请求。** 被拒绝的请求返回 HTTP 500 状态码。

```properties
# 编辑 polarion.properties 文件
# 文件位置：/opt/polarion/polarion/configuration/polarion.properties

# 默认允许的主机名列表包括：
# - localhost
# - base.url 中指定的主机名
# - com.siemens.polarion.cluster.nodeHostname 中指定的主机名

# 如需添加额外主机名，配置以下属性：
TomcatService.request.safeListedHosts=hostname1, hostname2

# 如果需要禁用主机名过滤（不推荐）：
# TomcatService.request.safeListedHosts=*.
```

> **示例：**
> 如果 `base.url=http://mypolarionhost/`，`com.siemens.polarion.cluster.nodeHostname=node1`
> 则允许列表为：`localhost, mypolarionhost, node1`

### 8.2 【建议】新导航 Header

22R2 版本新增了导航 Header：

- **Quick Create 按钮：** 默认可见，允许快速创建 Work Items、LiveDocs 等
  - 隐藏方式：在管理面板中设置 `quickCreate.templatePath=`（设为空值）
  - 注意：Quick Create 内容由 rich page template 驱动，用户需要有 READ 权限才能看到

- **自定义服务器图标：** 现在显示在导航 Header 左上角
  - 推荐尺寸：64px × 64px
  - 建议使用方形图标，黑色或白色背景
  - 如包含文字，请增大字体以便在较小的 Header 中可读

### 8.3 【建议】Log4j 日志文件名配置

如果使用了自定义的 `log4j2.xml` 配置，需更新文件名属性：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="warn" monitorInterval="30">
    <Properties>
        <Property name="fileNameSuffix" value="-${sys:logStartTime}.log" />
        <Property name="filePatternSuffix" value="-${sys:logStartTime}.log.%d{yyyy-ww}" />
        <Property name="layoutPattern" value="%d [%t] %-5p %c - %m%n" />
    </Properties>
    ...
</Configuration>
```

### 8.4 【建议】嵌入式帮助替换

22R2 起 Polarion 的嵌入式 Help 已替换为 Support Center 直接链接。

- 如果用户可以访问互联网：无需操作
- 如果用户无法访问互联网：需安装 Siemens Documentation Server
  - 参考：[Siemens Documentation Server 安装指南](https://docs.sw.siemens.com/en-US/product/230235217/doc/PL20220419389880191.xid2114209/html/xid2114233)

### 8.5 【注意】Maven 库更新

捆绑的 Apache Maven 库已更新到 3.8.4：

- `use-plugin-registry` 配置已弃用，不再生效
- 插件名称变更：`maven-builder-plugin` → `builder-maven-plugin`
- Maven embedder 已被移除
- 如有使用自定义 Maven 构建，请验证兼容性

### 8.6 【注意】SQL 查询安全限制

新增属性控制 SQL 查询中的命令和符号：

```properties
# 不允许在 SQL 查询中使用的关键字（有默认值，通常无需修改）
com.polarion.platform.sql.invalidCommands=SET, BEGIN

# 不允许在 SQL 查询中使用的字符序列（有默认值）
com.polarion.platform.sql.invalidSymbols=/*, --
```

### 8.7 【注意】Cookie SameSite 设置

```properties
# 默认值从未设置变为 lax
TomcatService.cookieProcessor.sameSite=lax
# 如需修改，在 polarion.properties 中配置
```

### 8.8 【注意】用户 ID 大小写处理

用户 ID 现在保存时保留原始大小写，但登录时仍不区分大小写。

### 8.9 【注意】gzip 文件附件配置

为启用 gzip 文件附件，需更新 Apache 配置：

```bash
# 编辑 Apache 配置文件 polarion.conf
sudo vi /etc/apache2/conf-available/polarion.conf

# 注释或删除以下行（同时检查其他 Apache 配置文件）：
# AddEncoding x-gzip gz tgz
```

### 8.10 【注意】已移除和弃用的功能

- **已移除：** Polarion 2010 Live Docs 及相关导出/导入器
  - `com.polarion.2010LiveDocs.enabled` 和 `com.polarion.show2010LiveDocExportImport` 属性不再生效
- **已移除：** Excel 导出器（xls 格式）
  - `com.polarion.showExcel2003Export` 属性不再生效
- **已弃用：** Word 导出器 "doc: Microsoft Word template"
  - 如仍需使用，添加 `com.polarion.showWord2003Export=true`
- **Classic Test Execution** 功能现在默认禁用

### 8.11 【注意】SVN 缓存内存设置

检查 Apache 配置中的 `SVNInMemoryCacheSize` 和 `svnserve -M` 设置，确保符合 Polarion 部署维护指南中 "Subversion cache memory" 章节的建议。

### 8.12 【注意】Groovy 库更新

Groovy 从 1.5.7 更新到 2.4.21。如使用 Groovy 脚本：

```groovy
// 旧写法（不再可用）：
// org.codehaus.groovy.runtime.InvokerHelper.getVersion()

// 新写法：
GroovySystem.getVersion()
```

### 8.13 【注意】Share 认证配置

Share 认证必须通过 `authentication.xml` 文件配置。如果之前在 21R2 中通过配置属性配置了 Share，需要迁移到 `authentication.xml`。

---

## 9. 第五阶段：配置变更（2304 版本引入）

### 9.1 【必须】GraalVM JavaScript 引擎

**2304 版本起，GraalVM 是唯一可用的 JavaScript 引擎**（Nashorn 已被移除）。

```properties
# 确保 polarion.properties 中设置（如之前未启用）：
com.polarion.scripting.useGraalJsEngine=true
```

**操作建议：**
- 检查所有自定义脚本是否与 GraalVM 兼容
- 参考 Polarion SDK 页面的 "Scripting Guide & Examples" 文档
- 下载地址：`https://<POLARION_HOST>/polarion/sdk/index.html`

### 9.2 【必须】XPath 复杂度限制

OpenJDK 17.0.3 修复 CVE-2022-21426 后引入了 XPath 复杂度限制：

| 属性 | 说明 | 默认值 |
|------|------|--------|
| `jdk.xml.xpathExprGrpLimit` | XPath 表达式中的组数限制 | 10 |
| `jdk.xml.xpathExprOpLimit` | XPath 表达式中的操作符数限制 | 100 |
| `jdk.xml.xpathTotalOpLimit` | XSL 样式表中 XPath 操作符总数限制 | 10000 |

如遇到类似以下错误：
```
javax.xml.transform.TransformerConfigurationException: JAXP0801001:
the compiler encountered an XPath expression containing '11' groups that exceed the '10' limit
```

**解决方案：**
1. **首选：** 简化问题表达式
2. **备选：** 在 JVM 参数中增大限制值

### 9.3 【必须】反射访问限制

OpenJDK 17 不再允许对 JDK 内部的反射访问。第三方库如果使用了内部 API，可能触发：

```
java.lang.reflect.InaccessibleObjectException: Unable to make [someClass]
accessible: module [someModule] does not "opens [somePackage]" to unnamed module
```

**解决方案：**
1. 更新相关库到兼容 Java 17 的版本
2. 如无法更新，添加 JVM 参数：`--add-opens=[someModule]/[somePackage]=ALL-UNNAMED`

### 9.4 【建议】Pages Watchers 功能

2304 版本新增 Watchers for Pages 功能，升级脚本通常会自动配置，但请确认以下变更是否已生效：

**1) SVN Access 文件：**
```
[/.polarion/watchlists]
@user = rw
```

**2) 权限配置文件** (`.polarion/security/permissions.xml`)：
在用户角色部分添加：

```xml
<grant permission="com.polarion.security.login"/>
<grant permission="com.polarion.persistence.object.WatchList.create"/>
<grant permission="com.polarion.persistence.object.WatchList.modify"/>
<grant permission="com.polarion.persistence.object.WatchList.read"/>
<grant permission="com.polarion.persistence.object.WatchList.delete"/>
```

**3) 通知配置文件** (`.polarion/notifications/notifications.xml`)：
在 `<notification-config>` 标签内添加：

```xml
<rich-page-updated>
    <current-author/>
    <all-watchers/>
</rich-page-updated>
```

**4) 创建目录：**
```bash
# 在 SVN 仓库中的 .polarion/ 下创建 watchlists 目录
```

### 9.5 【建议】安全服务 API 方法限制

自定义脚本中部分 Security Service API 方法被默认限制。如需放开：

```properties
# 允许自定义脚本调用的 ISecurityService 方法
com.polarion.scripting.allowedSecurityServiceMethods=method1,method2

# 允许自定义脚本任务调用的 ISecurityService 方法
com.polarion.scripting.job.allowedSecurityServiceMethods=method1,method2
```

### 9.6 【建议】附件临时目录

```properties
# 定义附件复制的临时目录（选择有足够磁盘空间的位置）
com.siemens.polarion.platform.attachments.tempAttachmentFolder=/opt/polarion/data/temp-attachments

# 内存缓存文件大小限制（MB），超过此大小的文件将写入临时目录
com.siemens.polarion.platform.attachments.memorycache.fileInMemoryLimit=10
```

### 9.7 【建议】CPU 索引配置

2304 版本优化了并行线程和数据库连接数配置（利用所有可用 CPU 核心进行重索引）。

```properties
# 建议：如果之前自定义了此属性，现在应移除并使用默认值
# com.polarion.startup.workers=<移除此配置>
```

### 9.8 【注意】Repository Browser 默认隐藏

Repository Browser 不再默认在导航中可见，需要明确配置才能对特定用户可见。参考 Polarion Help 中的 "Repository Browser overview"。

### 9.9 【注意】依赖字段行为变更

编辑依赖字段时，所有相关依赖字段必须同时可编辑。当一个或多个字段因表单配置变为只读或不可见时，所有相关依赖字段都将变为只读。

### 9.10 【注意】OAuth 2 用户声明过滤（如使用）

新增 `userClaim` 配置可限制通过 IdP 登录的用户子集：

```xml
<!-- authentication.xml 示例 -->
<oauth2 id="oauth_simple_sample">
    <authorizeUrl>https://oauthprovider.example.com/authorize</authorizeUrl>
    <tokenUrl>https://oauthprovider.example.com/oauth/token</tokenUrl>
    <clientId>[Your_client_id_here]</clientId>
    <clientSecret>[Your_secret_here]</clientSecret>
    <entitlements>
        <userClaim>
            <key>$.entitlements.userType</key>
            <value>polarion_user</value>
        </userClaim>
    </entitlements>
</oauth2>
```

### 9.11 【注意】OSLC 远程系统 SSO 配置

如果使用 OSLC 连接 Teamcenter、Windchill 或 Jira 等远程系统，且使用 SSO：

- **Keycloak IdP：** 在 Realm Settings → Security Defenses 中配置 `frame-ancestors`
- **Okta IdP：** 在 Security → API → Trusted Origins 中添加 Polarion URL，启用 IFrame embed
- **禁用密码认证时：** 在 `authentication.xml` 中添加 `<basic allowOslc="true" />`

### 9.12 【如使用】PDF/RTF XML-FO 导出模板更新

如使用 PDF/RTF XML-FO 导出，需更新 `.polarion/tracker/export_templates/Sample-fo.xsl` 中的 XPath 表达式：

```xml
<!-- 旧写法（多个 or 子句）： -->
<xsl:if test="('absolute-position' = $name) or ('active-state' = $name) or ... or ('z-index' = $name)">

<!-- 新写法（使用 contains）： -->
<xsl:if test="contains('|absolute-position|active-state|...|z-index|', concat('|', $name, '|'))">
```

> 新模板位于升级包中：`[UPDATE]/ALM/default-data/.polarion/tracker/export_templates/Sample-fo.xsl`

---

## 10. 第六阶段：第三方组件更新

### 10.1 Apache HTTP Server

Ubuntu 24.04 自带的 Apache 版本应满足 2.4.29+ 的要求。确认已安装必要模块：

```bash
# 检查 Apache 版本
apache2 -v

# 确认必要模块已启用
sudo a2enmod proxy_ajp
sudo a2enmod proxy_wstunnel

# 如果使用 SVN 模块
sudo apt-get install -y libapache2-mod-svn

# 重启 Apache
sudo systemctl restart apache2
```

### 10.2 Subversion

```bash
# 检查当前 SVN 版本
svn --version --quiet

# Ubuntu 24.04 应提供满足要求的 SVN 版本
# 如需更新
sudo apt-get update
sudo apt-get install -y subversion libsvn-dev
```

**SVN 版本 1.10.x/1.11.x 的注意事项：**

如果 SVN 版本为 1.10.x 至 1.11.x，存在 AuthZ 文件中空组的问题：

```properties
# 在 polarion.properties 中添加：
com.polarion.platform.repository.canHaveEmptyRolesInSvnAccessFile=false
```

并手动为所有组分配用户。

### 10.3 PostgreSQL

```bash
# 检查 PostgreSQL 版本
psql --version

# 不建议手动更新到非捆绑版本的 PostgreSQL
# 等待 Polarion 官方支持声明和更新脚本
```

### 10.4 更新扩展

升级 Polarion 后，需更新所有正在使用的扩展到与 2304 版本兼容的版本。

---

## 11. 第七阶段：升级后可选操作

### 11.1 受限网络：更新文档包

如果用户无法访问互联网：

1. 安装 Siemens Documentation Server（仅需安装一次）
2. 每次升级 Polarion 后下载并安装对应版本的文档包（`docs-polarion-NNrN`）

### 11.2 本地化包

如使用本地化包，升级后必须重新安装与 Polarion 版本对应的本地化包。

### 11.3 Resource Traceability 功能

Resource Traceability 默认启用，RT 服务器随 Polarion 自动启动。

```properties
# 如需禁用 RT 功能：
com.siemens.polarion.rt.startRtServer=false
```

如使用 RT，需将证书导入 Polarion Java TrustStore：

```properties
# 指定 TrustStore 路径
-Djavax.net.ssl.trustStore=/path/to/truststore
```

### 11.4 合并自定义 log4j2.xml

如果使用了自定义的 `log4j2.xml`，请与新版默认文件进行对比合并（位于 `com.polarion.core.util` 插件中）。

### 11.5 PostgreSQL 配置优化

确认以下 PostgreSQL 参数已设置并重启服务：

```ini
# 编辑 postgresql.conf
statement_timeout = 590000
max_locks_per_transaction = 200
max_wal_size = 2000MB

# 移除以下已弃用参数（如存在）：
# checkpoint_segments
```

```bash
# 重启 PostgreSQL 服务
sudo service postgresql-polarion restart
```

---

## 12. 故障排查

### 12.1 升级脚本失败

```bash
# 1. 修复失败原因

# 2. 恢复 .eclipseproduct 文件
cp /backup/polarion/.eclipseproduct /opt/polarion/.eclipseproduct

# 3. 从 Polarion_update 目录复制备份，然后删除该目录
cp -a /opt/polarion/Polarion_update/* /backup/polarion/update_backup/
rm -rf /opt/polarion/Polarion_update

# 4. 重新解压升级包
unzip PolarionUpdate2304*.zip -d /tmp/polarion_update_2304

# 5. 重新运行更新脚本
cd /tmp/polarion_update_2304
sudo ./update.sh
```

### 12.2 Java 反射访问异常

```
java.lang.reflect.InaccessibleObjectException
```

在 Polarion 启动脚本或 JVM 参数中添加：
```
--add-opens=[someModule]/[somePackage]=ALL-UNNAMED
```

### 12.3 XPath 复杂度超限

如果 XSL 转换触发 `TransformerConfigurationException`：
1. 简化 XPath 表达式
2. 或增大 `jdk.xml.xpathExprGrpLimit` 等属性值

### 12.4 GraalVM 脚本兼容性问题

如果脚本从 Nashorn 迁移到 GraalVM 后出现问题：
- 参考 Polarion SDK 页面的 "Scripting Guide & Examples"
- 特别注意 Nashorn 和 GraalVM 之间的 API 差异

### 12.5 联系技术支持

如遇到无法解决的问题：
- Siemens Support Center: https://support.sw.siemens.com/
- Polarion 文档: https://polarion.plm.automation.siemens.com/documentation/latest

---

## 13. 升级检查清单

使用此清单确认所有步骤已完成：

### 升级前

- [ ] 规划停机时间并通知用户
- [ ] 备份 SVN 仓库
- [ ] 备份 Polarion 配置文件（polarion.properties 等）
- [ ] 备份访问和密码配置文件
- [ ] 备份 PostgreSQL 数据库
- [ ] 备份 Java Keystore 证书
- [ ] 备份自定义插件和 features
- [ ] 备份 config.sh
- [ ] 备份 Apache 配置
- [ ] 准备 License Key Code
- [ ] 下载 Polarion 2304 升级包
- [ ] 下载 Variants Server Add-on 新版本（如使用）
- [ ] 审阅配置变更文档

### Java 升级

- [ ] 停止 Polarion 服务
- [ ] 备份旧 Java Keystore 证书
- [ ] 安装 Temurin OpenJDK 17
- [ ] 验证 `java -version` 输出 17.x
- [ ] 重新导入证书到新 Keystore
- [ ] 设置 JAVA_HOME 环境变量
- [ ] 更新 `/opt/polarion/etc/config.sh` 中的 JDK_HOME

### Polarion 升级

- [ ] 确认 Polarion 和 PostgreSQL 已停止
- [ ] 备份自定义插件到安全位置
- [ ] 运行 `update.sh` 升级脚本
- [ ] 检查 `warnings.txt`（如有）
- [ ] 对比并更新 `license/users` 文件
- [ ] 升级 Variants Server Add-on（如使用）

### 启动与验证

- [ ] 启动 PostgreSQL
- [ ] 启动 Polarion
- [ ] 等待重索引完成
- [ ] 激活 License（如需要）
- [ ] 检查 PostgreSQL shared_buffers 配置
- [ ] 验证 Polarion Portal 可正常访问

### 配置变更（22R2）

- [ ] 配置主机名过滤 `TomcatService.request.safeListedHosts`
- [ ] 检查新导航 Header 和 Quick Create 配置
- [ ] 更新自定义 log4j2.xml（如有）
- [ ] 确认嵌入式帮助替换方案
- [ ] 检查 Maven 构建兼容性（如使用）
- [ ] 更新 Apache 配置（移除 `AddEncoding x-gzip gz tgz`）
- [ ] 确认 Cookie SameSite 设置
- [ ] 检查 Groovy 脚本兼容性（如使用）
- [ ] 迁移 Share 认证到 authentication.xml（如适用）
- [ ] 检查 SVN 缓存内存设置

### 配置变更（2304）

- [ ] 确认 GraalVM 为默认 JS 引擎
- [ ] 检查自定义脚本与 GraalVM 的兼容性
- [ ] 确认 XPath 复杂度限制不影响现有功能
- [ ] 确认 Watchers for Pages 配置已生效
- [ ] 检查 Security Service API 方法限制
- [ ] 配置附件临时目录（如需要）
- [ ] 移除 `com.polarion.startup.workers` 自定义配置
- [ ] 确认 Repository Browser 配置
- [ ] 检查依赖字段行为
- [ ] 更新 XML-FO 导出模板（如使用 PDF/RTF 导出）
- [ ] 确认 OSLC SSO 配置（如适用）

### 第三方组件

- [ ] 确认 Apache 版本 ≥ 2.4.29 且模块齐全
- [ ] 确认 SVN 版本满足要求
- [ ] 确认 PostgreSQL 版本满足要求
- [ ] 更新所有已使用的扩展

### PostgreSQL 优化（2310 版本预备）

- [ ] 设置 `statement_timeout = 590000`
- [ ] 设置 `max_locks_per_transaction = 200`
- [ ] 设置 `max_wal_size = 2000MB`
- [ ] 移除 `checkpoint_segments`（如存在）

### 最终验证

- [ ] Polarion Portal 可正常登录
- [ ] 项目数据完整可访问
- [ ] 自定义脚本正常运行
- [ ] 导出功能正常
- [ ] 扩展功能正常
- [ ] 通知功能正常
- [ ] 性能符合预期

---

> **文档版本：** v1.0
> **适用升级路径：** Polarion 22R1 → 2304
> **目标系统：** Ubuntu 24.04 LTS
> **参考文档：** Polarion Update 2310 分发包中的 README、安装说明、第三方组件及配置文档
