# 1 注册功能 

## 1.1 存储新信息
| Input       | Output |
| ----------- | ------ |
| Teacher注册信息 | "注册成功" |
| Chair注册信息   | "注册成功" |
| Dean注册信息    | "注册成功" |

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\RegistService
```


## 1.2 提示违规信息 
Input|Output
 -|-
 已有的注册信息|"用户名已存在"

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\RegistService
```
# 2 登录功能  

### 2.1 验证账号有效（非冻结）  

Input|Output
 -|-
 正确密码但冻结账号|"账户被冻结！"
 错误密码但冻结账号|"密码错误！"
 错误密码非冻结账号|"密码错误！"
 正确密码非冻结账号|"登陆成功"

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\LoginController
```

# 3 主页功能分级

### 3.1 功能导航（输出数字代表不同的操作菜单）
Input|Output
 -|-
Teacher身份登入|"1,2,7"
Chair身份登入|"1,2,3,4,6,7,8"
Dean身份登入|"1,2,3,4,5,6,7,8"

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\LoginController
```

# 4 创建表格
### 4.1 存储表格信息
Input|Output
 -|-
表项名，表象类型，截止时间|true

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\CreateFormController
```

### 4.2 重复信息提示
Input|Output
 -|-
重复表项名|"收集表已存在，请修改收集表名称"

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\CreateFormController
```

# 5 填写表格
### 5.1 筛选合法的表格列表
Input|Output
 -|-
Teacher身份登入|可填写的未截止的列表
Chair身份登入|可填写的未截止的列表
Dean身份登入|可填写的未截止的列表

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\FillFormController\fillformlist
```

### 5.2 展示表格Fill
Input|Output
 -|-
问卷序号|List表项名

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\FillFormController\fillformdesplay
```

### 5.3 保存回答
Input|Output
 -|-
表项值|表项名+表项值

```text
WisForm\D:BackEnd\src\main\java\com\wisform\controller\FillFormController\fillformsrecieve
```

# 6 查看表格
### 6.1 查看表格
Input|Output
 -|-
 username[dean,chair],3|用户可查看的列表
 username[dean,chair],2|填写过的列表
 username[dean,chair],1|发布的列表
 username[teacher],2|填写过的列表

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\ViewFormController\select
WisForm\BackEnd\src\main\java\com\wisform\controller\CreateFormController\getcontent
```

### 6.2 表项检索
Input|Output
 -|-
单个表项名|表项值

```text
WisForm\D:BackEnd\src\main\java\com\wisform\controller\FillFormController\search
```

# 7 人员管理
### 7.1权限内人员列表
Input|Output
 -|-
username|可管理人员列表

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\ManageController\getlist
```

### 7.2账户冻结
Input|Output
 -|-
选中人员序号|"冻结成功！"

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\ManageController\action
```
# 8 数据复用
Input|Output
 -|-
主键存在|flag=1
主键不存在|flag=0
已记录属性|"属性值"
未记录属性|null
属性+属性值|null
创建结点并添加属性|null
已有结点更新属性|null
已有结点添加属性|null

```text
WisForm\BackEnd\src\main\java\com\wisform\controller\ReuseController
```
  