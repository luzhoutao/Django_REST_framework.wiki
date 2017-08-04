Welcome to the Django_REST_framework wiki!

# 概述
Django REST框架是一套强大且灵活的用来构建Web API的工具。

以下是一些你可以想要使用这套REST框架的理由：
- 网上可浏览的API（Web browsable API）具有极大的可用性，来吸引不同的开发者
- 认证（Authentication）的模块，包含了OAuth1a和OAuth2的包
- 序列化（Serialization）支持关系对象映射（ORM）和非关系对象映射的数据
- 所有都是可定制的（customizable），如果你不需要更加强大的特征就可以只使用常规的基于函数的视图
- 详尽的文档和强大的社区支持
- 被获得国际认可的公司使用的信任，如Mozilla, Red Hat, Heroku和Eventbrite

# 要求
REST框架有下面的环境要求：
- Python (2.7, 3.2, 3.3, 3.4, 3.5, 3.6)
- Django (1.8, 1.9, 1.10, 1.11)
下面的包是可选的：
- coreapi(1.32.0+): 支持纲要的生成
- Markdown(2.1.0+): 对于可浏览API支持Mrakdown语法
- django-filter(1.0.1+): 支持过滤Django的Queryset来简化语法
- django-crispy-form: 改进对于过滤的HTML展示
- django-guardian(1.1.1+): 支持对象级别的许可

# 安装
使用```pip```安装（包括任何你想安装的可选的包）
```
pip install djangorestframework
pip install markdown
pip install django-filter
```
或者从github上拷贝项目
```
git clone git@github.com:encode/django-rest-framework.git
```
添加`'rest_framework'`到配置文档的`INSTALLED_APPS`属性中
```
INSTALLED_APPS = (
    ...
    'rest_framework',
)
```
如果你打算使用可浏览的API，你可能想要添加REST框架的登入和登出页面。将下面的URL pattern添加到项目的根URL.py文件中，
```
urlpatterns = [
    ...
    url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))
]
```
当然，URL的路径名称可以选择任何你想要的路径名称，但是你必须将`'rest_framework.urls'`和命名空间`'rest_framework'`包含进来。
