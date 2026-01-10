> 补充一些对理解Readme可能有帮助的说明。

前端在执行`pnpm run dev`之前，需要记得`pnpm install`一下。

后端（在Windows下），在补充依赖时要注意手动的补充一个命令（如果遇到了缺失nodeman的情况），`npm i nodemon -g`。
如果数据库初始化失败，这可能是因为本地没有安装Postgres。在安装Postgres时要注意记下设定的默认database名称以及默认用户的密码。这在后端启动时很重要，在安装数据库后，在后端根目录下`.env`文件中，应该修改为如下类似的本地数据库配置：

``` json

# ===============================
# 主内容库 (MainDataSource)
# -------------------------------
# 课程/章节/题目/人设等结构化内容存放在主库。
# 使用统一命名：DB_HOST / DB_PORT / DB_USERNAME / DB_PASSWORD / DB_DATABASE
# ===============================
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=123456
DB_DATABASE=default

```