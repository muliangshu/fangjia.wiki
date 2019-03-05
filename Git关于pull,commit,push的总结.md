
<!DOCTYPE html>
<html lang="zh-cn">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
<meta name="referrer" content="origin" />
    <title>Git关于pull,commit,push的总结</title>
<meta property="og:description" content="现在我们来进行关于git bash的操作，正是由" />
    <link type="text/css" rel="stylesheet" href="/bundles/blog-common.css?v=-duj5vpGTntb85GJoM3iRI972XwWcI-j8zmqDzyfu2w1"/>
<link id="MainCss" type="text/css" rel="stylesheet" href="/skins/CodingLife/bundle-CodingLife.css?v=g4Oce5UBaUn_FUwadcT09ICEg5NkULQGtUpNhTtrI8U1"/>
<link id="mobile-style" media="only screen and (max-width: 767px)" type="text/css" rel="stylesheet" href="/skins/CodingLife/bundle-CodingLife-mobile.css?v=nSeK_P8BAqpQ4UDLpcwd6yl-jVYCXnR833BwkQ30uqQ1"/>
    <link title="RSS" type="application/rss+xml" rel="alternate" href="https://www.cnblogs.com/wnbahmbb/rss"/>
    <link title="RSD" type="application/rsd+xml" rel="EditURI" href="https://www.cnblogs.com/wnbahmbb/rsd.xml"/>
<link type="application/wlwmanifest+xml" rel="wlwmanifest" href="https://www.cnblogs.com/wnbahmbb/wlwmanifest.xml"/>
    <script src="//common.cnblogs.com/scripts/jquery-2.2.0.min.js"></script>
    <script>var currentBlogId=323596;var currentBlogApp='wnbahmbb',cb_enable_mathjax=false;var isLogined=false;</script>
    <script src="/bundles/blog-common.js?v=tC8jAZ0wy3oshizgQb8icmqAxTSV8P2dARl7fIs4eoE1" type="text/javascript"></script>
</head>
<body>
<a name="top"></a>


<!--done-->
<div id="home">
<div id="header">
	<div id="blogTitle">
	<a id="lnkBlogLogo" href="https://www.cnblogs.com/wnbahmbb/"><img id="blogLogo" src="/Skins/custom/images/logo.gif" alt="返回主页" /></a>			
		
<!--done-->
<h1><a id="Header1_HeaderTitle" class="headermaintitle" href="https://www.cnblogs.com/wnbahmbb/">蜗牛不爱海绵宝宝</a></h1>
<h2></h2>



		
	</div><!--end: blogTitle 博客的标题和副标题 -->
	<div id="navigator">
		
<ul id="navList">
<li><a id="blog_nav_sitehome" class="menu" href="https://www.cnblogs.com/">博客园</a></li>
<li><a id="blog_nav_myhome" class="menu" href="https://www.cnblogs.com/wnbahmbb/">首页</a></li>
<li><a id="blog_nav_newpost" class="menu" rel="nofollow" href="https://i.cnblogs.com/EditPosts.aspx?opt=1">新随笔</a></li>
<li><a id="blog_nav_contact" class="menu" rel="nofollow" href="https://msg.cnblogs.com/send/%E8%9C%97%E7%89%9B%E4%B8%8D%E7%88%B1%E6%B5%B7%E7%BB%B5%E5%AE%9D%E5%AE%9D">联系</a></li>
<li><a id="blog_nav_rss" class="menu" href="https://www.cnblogs.com/wnbahmbb/rss">订阅</a>
<!--<a id="blog_nav_rss_image" class="aHeaderXML" href="https://www.cnblogs.com/wnbahmbb/rss"><img src="//www.cnblogs.com/images/xml.gif" alt="订阅" /></a>--></li>
<li><a id="blog_nav_admin" class="menu" rel="nofollow" href="https://i.cnblogs.com/">管理</a></li>
</ul>
		<div class="blogStats">
			
			<div id="blog_stats">
<span id="stats_post_count">随笔 - 67&nbsp; </span>
<span id="stats_article_count">文章 - 0&nbsp; </span>
<span id="stats-comment_count">评论 - 7</span>
</div>
			
		</div><!--end: blogStats -->
	</div><!--end: navigator 博客导航栏 -->
</div><!--end: header 头部 -->

<div id="main">
	<div id="mainContent">
	<div class="forFlow">
		
        <div id="post_detail">
<!--done-->
<div id="topics">
	<div class = "post">
		<h1 class = "postTitle">
			<a id="cb_post_title_url" class="postTitle2" href="https://www.cnblogs.com/wnbahmbb/p/6568179.html">Git关于pull,commit,push的总结</a>
		</h1>
		<div class="clear"></div>
		<div class="postBody">
			<div id="cnblogs_post_body" class="blogpost-body"><p>以前总是由于自己的自身的原因，对于每一次的git的操作，我都是通过eclipse或者是idea来进行的，但是</p>
<p>我每一次都不是很清楚的关于这些方面的操作，现在我们来进行关于git bash的操作，正是由于这些操作使</p>
<p>的自己对于git的操作有了一个比较清晰的认知了，首先我们先看一张图:</p>
<p><img src="https://images2015.cnblogs.com/blog/1033579/201703/1033579-20170317195044479-1524873296.png" alt=""></p>
<p>首先我们必须要先理解这几个概念:暂存区，本地仓库，远程仓库</p>
<p>首先暂存区这个是我们每一次进行代码修改的地方，例如我们ieda的所编译的代码就是缓存区</p>
<p>本地仓库:是我们每一次pull,从远程仓库pull(拉取)到地方，这个地方就是本地仓库 ，他其实就是</p>
<p>远程仓库的一个副本</p>
<p>远程仓库:这个是存放到服务器上的代码，是每一个人认为自己的代码修改好了，就可以集体上传</p>
<p>到一个地方，而你也可以从这个地方下载别人的代码，这个地方就是远程仓库。</p>
<p>我们接下来就来介绍一下使用情况，</p>
<p>Master：主分支</p>
<p>wangjing18-dev:Master分支，这个是存放博主的代码的地方</p>
<p>Stanging:Master分支，这个是我们集体存放测试代码的分支</p>
<p>例如:你有一个项目，你在本地测好了，但是你想放到线上服务器</p>
<p>但是你又不确定没有bug，则这个时候你可以把代码放入到线上的</p>
<p>测试环境上面，这个时候是线上的测试环境，可以让测试人员也可</p>
<p>以访问的到。</p>
<p>然后我们来介绍这个图的意思:</p>
<p>pull:这个是远程仓库拉取数据到本地仓库，就是为了和远程仓库所匹配</p>
<p>commit：当我们想要把自己的代码想要提交到远程的时候，所用的命令行语句，由于我们修改所在的区域在暂存区</p>
<p>我们首先要把自己的代码commit(提交)到本地仓库，然后在从本地仓库push到远程仓库，但是切记住一点，我们如</p>
<p>果每一次在commit的时候，<span style="color: #ff0000">我们都需要先从线上pull最新的代码到本地仓库</span>，然后在把暂存区里面的代码提交到本地</p>
<p>仓库，这个时候如果没有冲突固然是最好的，如果有了冲突，这我需要解决冲突，这个此时本地仓库已经是最新的代码</p>
<p>且又包括暂存区上面的代码了</p>
<p><span style="color: #000000">push:这个就是我们前面把代码提交到了本地，如果我们需要提交到远程服务器上，则需要把代码push到远程的分支里</span></p>
<p><span style="color: #000000">面，如果有了冲突，再解决就好了</span></p>
<p>其中merge：如果有两个分支里面的代码在同一个区域中(两个同时隶属于暂存区,或本地仓库，或远程仓库)，这个时候</p>
<p>如果我们想要把这个两个分区合并，这个也就是所谓commit,只不过这个不跨区域，此时我们把wangjing18-dev的这</p>
<p>个分支mergeStanging，此时这个mergeStanging就有了wangjing18-dev的代码，然后我们在commit,然后在push,</p>
<p>则这个样子就可以了这个就是git的简单的使用原理</p>

</body>
</html>
