
<!DOCTYPE html>
<html lang="zh-cn">
<head>
<!--done-->
<div id="topics">
	<div class = "post">
		<h1 class = "postTitle">
			<a id="cb_post_title_url" class="postTitle2" href="https://www.cnblogs.com/BlueSkyyj/p/8778637.html">python 自动化测试Jenkins 持续集成</a>
		</h1>
		<div class="clear"></div>
		<div class="postBody">
			<div id="cnblogs_post_body" class="blogpost-body"><p>一直在做 python 自动化测试，但是脚本的执行之前是运维来维护的，通过 saltstack， 自己并未做过多的研究，后续可以研究一下 saltstack.</p>
<p><br />今天先研究一下使用 github 管理项目，并使用jenkins 来构建执行。</p>
<p>公司使用的是git管理项目，同样也做了下尝试，方法一致。</p>
<p>&nbsp;</p>
<h2>1、创建project</h2>
<p>如图先新建一个project&nbsp;</p>
<p>&nbsp;</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410134836483-1649547235.png" alt="" /></p>
<p>&nbsp;如下图，在改项目下增加了一层目录结构，</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410134950905-624556031.png" alt="" /></p>
<p>&nbsp;</p>
<p>如下图，在引入模块时，需要加入该目录。</p>
<p>&nbsp;<img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410135109198-1484190697.png" alt="" /></p>
<p>&nbsp;</p>
<h2>&nbsp;2、创建Jenkins任务</h2>
<p>&nbsp;2.1、填写项目名称</p>
<p>&nbsp;<img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410135359240-1774382118.png" alt="" /></p>
<p>&nbsp;</p>
<p>&nbsp;2.2、配置源码管理，这里选择Git</p>
<p>　　添加项目Git 地址，可以复制的那个git地址即可。</p>
<p>　　如果项目是 public 类型的，Credentials 为空即可，如果为private 类型，需要点击Add添加账户信息</p>
<p>&nbsp;<img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410141132171-1929003058.png" alt="" /></p>
<p>&nbsp;</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410135806289-744003391.png" alt="" /></p>
<p>&nbsp;</p>
<h2>&nbsp;3、设置构建并保存</h2>
<p>python 执行程序的命令即是：python 启动程序.py&nbsp;</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410135902985-997465892.png" alt="" /></p>
<p>&nbsp;</p>
<h2>&nbsp;4、项目构建</h2>
<p>&nbsp;4.1、执行报错</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410141238505-1811587660.png" alt="" /></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>由上图可以看到，构建时是将项目从git上pull到了本地路径如下，而执行时并没有找到正确的路径。</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410140358155-1499226222.png" alt="" /></p>
<p>&nbsp;</p>
<p>处理方法可以在执行 python runMain.py前加一行代码</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410140552988-1428947814.png" alt="" /></p>
<p>&nbsp;</p>
<p>但是即便这样，仍然有问题，如下图</p>
<p>&nbsp;</p>
<p>&nbsp;<img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410140727458-67727629.png" alt="" /></p>
<p>&nbsp;如上图，提示找不到对应的模块，因为项目中有引入其他模块，而引入时怎加了 路径，故这里找不到。</p>
<p>&nbsp;</p>
<p>解决办法是，新建项目是，不再增加多余路径，直接创建文件即可，如下图</p>
<p>&nbsp;</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410141452976-43741153.png" alt="" /></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410141551668-1658637356.png" alt="" /></p>
<p>如下图执行结果即显示成功</p>
<p>&nbsp;</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410141632048-590130201.png" alt="" /></p>
<h2>5、查看结果&nbsp;</h2>
<p>注意这样执行的时候，最好关闭杀毒软件，且是后台自动执行的，看不到相关页面展示的（这里我也不太清楚）</p>
<p>但是执行结果应该是可信的，我专门做了错误时的校验，能正确返回测试结果！</p>
<p>&nbsp;</p>
<p>邮件展示</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410142038949-845323224.png" alt="" /></p>
<p>执行通过时的展示</p>
<p>结果展示</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410142129844-753927379.png" alt="" /></p>
<p>&nbsp;</p>
<h3>执行错误时的展示</h3>
<p>&nbsp;</p>
<p><img src="https://images2018.cnblogs.com/blog/1213900/201804/1213900-20180410142213116-511995505.png" alt="" /></p>
<p>&nbsp;</p></div><div id="MySignature"></div>
<div class="clear"></div>
<div id="blog_post_info_block">
<div id="BlogPostCategory"></div>
<div id="EntryTag"></div>
<div id="blog_post_info">
</div>
<div class="clear"></div>
<div id="post_next_prev"></div>
</div>
<!--done-->
</body>
</html>
