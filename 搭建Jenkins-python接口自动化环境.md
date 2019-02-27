
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
<h1>搭建Jenkins+python接口自动化环境</h1>
			</div>
			<div class="article-info-box">
				<div class="article-bar-top">
																				<span class="time">2018年07月11日 17:02:08</span>
					<a class="follow-nickName" href="https://me.csdn.net/qq_39247153" target="_blank">未来西瓜美妈妈</a>
						<span class="read-count">阅读数：1010</span>
										</div>
				<div class="operating">
									</div>
			</div>
		</div>
	</div>
	<article class="baidu_pl">
		<div id="article_content" class="article_content clearfix csdn-tracking-statistics" data-pid="blog"  data-mod=popu_307  data-dsm = "post" >
								            <link rel="stylesheet" href="https://csdnimg.cn/release/phoenix/template/css/ck_htmledit_views-f57960eb32.css" />
						<div class="htmledit_views" id="content_views">
                <p>根据上面两篇文章，<a href="https://blog.csdn.net/qq_39247153/article/details/80986165" rel="nofollow" style="color:rgb(79,79,79);background-color:rgb(255,255,255);font-size:18px;font-family:'SF Pro Display', Roboto, Noto, Arial, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;text-align:left;">一：Jenkins安装步骤</a> 和 <a href="https://blog.csdn.net/qq_39247153/article/details/79376902" rel="nofollow" style="color:rgb(201,32,39);background-color:rgb(255,255,255);font-size:18px;font-family:'SF Pro Display', Roboto, Noto, Arial, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;text-align:left;">二：Jenkins平台--添加注册功能，和设置用户权限管理</a>，应该已经基本掌握jenkins平台的搭建和账户管理。</p><p>接下来，就应该实际使用jenkins平台了。</p><p>本文将以python脚本为例，描述如何创建一个任务，定时触发执行py脚本。</p><p>1.准备好需要执行的py脚本</p><p>2.既然要执行py脚本，那计算机就必须现有python环境</p><p>https://www.python.org/下载python,最好和编译脚本的python环境一致（如我本机编译python代码的环境为python3.5版本，故在安装jenkins的服务器上，也安装的python3.5环境，最好安装在C盘）<br /></p><p>安装好环境之后检查一下：</p><p><img src="https://img-blog.csdn.net/20180711165500317?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MjQ3MTUz/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70" alt="" /><br /></p><p>3.python环境安装好之后，安装py脚本里面用到的库（例如，我的脚本是关于接口自动化测试的，用到requests、xlrd、xlwt）</p><p>安装方法:</p><p>cmd</p><p>pip install requests</p><p>4.上面需要的环境都ok之后，重点来了，创建第一个新任务</p><p><img src="https://img-blog.csdn.net/20180711165603803?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MjQ3MTUz/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70" alt="" /><br /></p><p><img src="https://img-blog.csdn.net/20180711165631725?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MjQ3MTUz/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70" alt="" /><br /></p><p><img src="https://img-blog.csdn.net/20180711165734386?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MjQ3MTUz/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70" alt="" /><br /></p><p><img src="https://img-blog.csdn.net/20180711165747729?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MjQ3MTUz/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70" alt="" /><br /></p><p><img src="https://img-blog.csdn.net/20180711165915392?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MjQ3MTUz/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70" alt="" /><br /></p><p>安装上面的步骤，到此，新任务就创建成功。</p><p>5.创建成功后，构建看任务是否可以正确执行</p><p><img src="https://img-blog.csdn.net/20180711170053736?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MjQ3MTUz/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70" alt="" /><br /></p><p><img src="https://img-blog.csdn.net/20180711170128267?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MjQ3MTUz/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70" alt="" /><br /></p><p>6.结束
</html>
