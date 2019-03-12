
<!DOCTYPE html>
<html lang="zh-cn">
<head>
<p>实例1</p>
<div class="highlight">
<pre><code class="language-python3"><span class="kn">import <span class="nn">numpy <span class="k">as <span class="nn">np
<span class="kn">import <span class="nn">matplotlib.pyplot <span class="k">as <span class="nn">plt
<span class="kn">from <span class="nn">scipy.optimize <span class="k">import <span class="n">leastsq
<span class="n">plt<span class="o">.<span class="n">figure<span class="p">(<span class="n">figsize<span class="o">=<span class="p">(<span class="mi">9<span class="p">,<span class="mi">9<span class="p">))
<span class="n">x<span class="o">=<span class="n">np<span class="o">.<span class="n">linspace<span class="p">(<span class="mi">0<span class="p">,<span class="mi">10<span class="p">,<span class="mi">1000<span class="p">)
<span class="n">X <span class="o">= <span class="n">np<span class="o">.<span class="n">array<span class="p">([<span class="mf">8.19<span class="p">, <span class="mf">2.72<span class="p">, <span class="mf">6.39<span class="p">, <span class="mf">8.71<span class="p">, <span class="mf">4.7<span class="p">, <span class="mf">2.66<span class="p">, <span class="mf">3.78<span class="p">])
<span class="n">Y <span class="o">= <span class="n">np<span class="o">.<span class="n">array<span class="p">([<span class="mf">7.01<span class="p">, <span class="mf">2.78<span class="p">, <span class="mf">6.47<span class="p">, <span class="mf">6.71<span class="p">, <span class="mf">4.1<span class="p">, <span class="mf">4.23<span class="p">, <span class="mf">4.05<span class="p">])
<span class="c1">#计算以p为参数的直线和原始数据之间的误差
<span class="k">def <span class="nf">f<span class="p">(<span class="n">p<span class="p">):
    <span class="n">k<span class="p">, <span class="n">b <span class="o">= <span class="n">p
    <span class="k">return<span class="p">(<span class="n">Y<span class="o">-<span class="p">(<span class="n">k<span class="o">*<span class="n">X<span class="o">+<span class="n">b<span class="p">))
<span class="c1">#leastsq使得f的输出数组的平方和最小，参数初始值为[1,0]
<span class="n">r <span class="o">= <span class="n">leastsq<span class="p">(<span class="n">f<span class="p">, <span class="p">[<span class="mi">1<span class="p">,<span class="mi">0<span class="p">])
<span class="n">k<span class="p">, <span class="n">b <span class="o">= <span class="n">r<span class="p">[<span class="mi">0<span class="p">]
<span class="nb">print<span class="p">(<span class="s2">"k="<span class="p">,<span class="n">k<span class="p">,<span class="s2">"b="<span class="p">,<span class="n">b<span class="p">)

<span class="n">plt<span class="o">.<span class="n">scatter<span class="p">(<span class="n">X<span class="p">,<span class="n">Y<span class="p">, <span class="n">s<span class="o">=<span class="mi">100<span class="p">, <span class="n">alpha<span class="o">=<span class="mf">1.0<span class="p">, <span class="n">marker<span class="o">=<span class="s1">'o'<span class="p">,<span class="n">label<span class="o">=<span class="s1">u'数据点'<span class="p">)

<span class="n">y<span class="o">=<span class="n">k<span class="o">*<span class="n">x<span class="o">+<span class="n">b

<span class="n">ax <span class="o">= <span class="n">plt<span class="o">.<span class="n">gca<span class="p">()  #gca获取轴这个对象

<span class="n">ax<span class="o">.<span class="n">set_xlabel<span class="p">(<span class="o">...<span class="p">, <span class="n">fontsize<span class="o">=<span class="mi">20<span class="p">)
<span class="n">ax<span class="o">.<span class="n">set_ylabel<span class="p">(<span class="o">...<span class="p">, <span class="n">fontsize<span class="o">=<span class="mi">20<span class="p">)
<span class="c1">#设置坐标轴标签字体大小

<span class="n">plt<span class="o">.<span class="n">plot<span class="p">(<span class="n">x<span class="p">, <span class="n">y<span class="p">, <span class="n">color<span class="o">=<span class="s1">'r'<span class="p">,<span class="n">linewidth<span class="o">=<span class="mi">5<span class="p">, <span class="n">linestyle<span class="o">=<span class="s2">":"<span class="p">,<span class="n">markersize<span class="o">=<span class="mi">20<span class="p">, <span class="n">label<span class="o">=<span class="s1">u'拟合曲线'<span class="p">)

<span class="n">plt<span class="o">.<span class="n">legend<span class="p">(<span class="n">loc<span class="o">=<span class="mi">0<span class="p">, <span class="n">numpoints<span class="o">=<span class="mi">1<span class="p">)
<span class="n">leg <span class="o">= <span class="n">plt<span class="o">.<span class="n">gca<span class="p">()<span class="o">.<span class="n">get_legend<span class="p">()
<span class="n">ltext  <span class="o">= <span class="n">leg<span class="o">.<span class="n">get_texts<span class="p">()
<span class="n">plt<span class="o">.<span class="n">setp<span class="p">(<span class="n">ltext<span class="p">, <span class="n">fontsize<span class="o">=<span class="s1">'xx-large'<span class="p">)

<span class="n">plt<span class="o">.<span class="n">xlabel<span class="p">(<span class="s1">u'安培/A'<span class="p">)
<span class="n">plt<span class="o">.<span class="n">ylabel<span class="p">(<span class="s1">u'伏特/V'<span class="p">)

<span class="n">plt<span class="o">.<span class="n">xlim<span class="p">(<span class="mi">0<span class="p">, <span class="n">x<span class="o">.<span class="n">max<span class="p">() <span class="o">* <span class="mf">1.1<span class="p">)
<span class="n">plt<span class="o">.<span class="n">ylim<span class="p">(<span class="mi">0<span class="p">, <span class="n">y<span class="o">.<span class="n">max<span class="p">() <span class="o">* <span class="mf">1.1<span class="p">)

<span class="n">plt<span class="o">.<span class="n">xticks<span class="p">(<span class="n">fontsize<span class="o">=<span class="mi">20<span class="p">)
<span class="n">plt<span class="o">.<span class="n">yticks<span class="p">(<span class="n">fontsize<span class="o">=<span class="mi">20<span class="p">)
<span class="c1">#刻度字体大小


<span class="n">plt<span class="o">.<span class="n">legend<span class="p">(<span class="n">loc<span class="o">=<span class="s1">'upper left'<span class="p">)

<span class="n">plt<span class="o">.<span class="n">show<span class="p">()
</span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></code></pre>
</div>
<p>&nbsp;</p>
<p><img class="origin_image zh-lightbox-thumb lazy" src="https://pic5.zhimg.com/50/v2-a65363938faee77a1fc2383055e6b12d_hd.jpg" alt="" width="750" data-rawwidth="750" data-rawheight="746" data-original="https://pic5.zhimg.com/v2-a65363938faee77a1fc2383055e6b12d_r.jpg" data-actualsrc="https://pic5.zhimg.com/v2-a65363938faee77a1fc2383055e6b12d_b.jpg"></p>
<p>&nbsp;</p>
<p>实例2</p>
<div class="highlight">
<pre><code class="language-python3"><span class="c1">#最小二乘拟合实例
<span class="kn">import <span class="nn">numpy <span class="k">as <span class="nn">np
<span class="kn">from <span class="nn">scipy.optimize <span class="k">import <span class="n">leastsq
<span class="kn">import <span class="nn">pylab <span class="k">as <span class="nn">pl

<span class="k">def <span class="nf">func<span class="p">(<span class="n">x<span class="p">, <span class="n">p<span class="p">):
    <span class="sd">"""
<span class="sd">    数据拟合所用的函数: A*cos(2*pi*k*x + theta)
<span class="sd">    """
    <span class="n">A<span class="p">, <span class="n">k<span class="p">, <span class="n">theta <span class="o">= <span class="n">p
    <span class="k">return <span class="n">A<span class="o">*<span class="n">np<span class="o">.<span class="n">sin<span class="p">(<span class="n">k<span class="o">*<span class="n">x<span class="o">+<span class="n">theta<span class="p">)   

<span class="k">def <span class="nf">residuals<span class="p">(<span class="n">p<span class="p">, <span class="n">y<span class="p">, <span class="n">x<span class="p">):
    <span class="sd">"""
<span class="sd">    实验数据x, y和拟合函数之间的差，p为拟合需要找到的系数
<span class="sd">    """
    <span class="k">return <span class="n">y <span class="o">- <span class="n">func<span class="p">(<span class="n">x<span class="p">, <span class="n">p<span class="p">)

<span class="n">x <span class="o">= <span class="n">np<span class="o">.<span class="n">linspace<span class="p">(<span class="mi">0<span class="p">, <span class="mi">20<span class="p">, <span class="mi">100<span class="p">)
<span class="n">A<span class="p">, <span class="n">k<span class="p">, <span class="n">theta <span class="o">= <span class="mi">10<span class="p">, <span class="mi">3<span class="p">, <span class="mi">6 <span class="c1"># 真实数据的函数参数
<span class="n">y0 <span class="o">= <span class="n">func<span class="p">(<span class="n">x<span class="p">, <span class="p">[<span class="n">A<span class="p">, <span class="n">k<span class="p">, <span class="n">theta<span class="p">]) <span class="c1"># 真实数据
<span class="n">y1 <span class="o">= <span class="n">y0 <span class="o">+ <span class="mi">2 <span class="o">* <span class="n">np<span class="o">.<span class="n">random<span class="o">.<span class="n">randn<span class="p">(<span class="nb">len<span class="p">(<span class="n">x<span class="p">)) <span class="c1"># 加入噪声之后的实验数据    

<span class="n">p0 <span class="o">= <span class="p">[<span class="mi">10<span class="p">, <span class="mf">0.2<span class="p">, <span class="mi">0<span class="p">] <span class="c1"># 第一次猜测的函数拟合参数

<span class="c1"># 调用leastsq进行数据拟合
<span class="c1"># residuals为计算误差的函数
<span class="c1"># p0为拟合参数的初始值
<span class="c1"># args为需要拟合的实验数据
<span class="n">plsq <span class="o">= <span class="n">leastsq<span class="p">(<span class="n">residuals<span class="p">, <span class="n">p0<span class="p">, <span class="n">args<span class="o">=<span class="p">(<span class="n">y1<span class="p">, <span class="n">x<span class="p">))

<span class="nb">print <span class="p">(<span class="s2">u"真实参数:"<span class="p">, <span class="p">[<span class="n">A<span class="p">, <span class="n">k<span class="p">, <span class="n">theta<span class="p">] <span class="p">)
<span class="nb">print <span class="p">(<span class="s2">u"拟合参数"<span class="p">, <span class="n">plsq<span class="p">[<span class="mi">0<span class="p">]) <span class="c1"># 实验数据拟合后的参数

<span class="n">pl<span class="o">.<span class="n">plot<span class="p">(<span class="n">x<span class="p">, <span class="n">y0<span class="p">, <span class="n">color<span class="o">=<span class="s1">'r'<span class="p">,<span class="n">label<span class="o">=<span class="s2">u"真实数据"<span class="p">)
<span class="n">pl<span class="o">.<span class="n">plot<span class="p">(<span class="n">x<span class="p">, <span class="n">y1<span class="p">, <span class="n">color<span class="o">=<span class="s1">'b'<span class="p">,<span class="n">label<span class="o">=<span class="s2">u"带噪声的实验数据"<span class="p">)
<span class="n">pl<span class="o">.<span class="n">plot<span class="p">(<span class="n">x<span class="p">, <span class="n">func<span class="p">(<span class="n">x<span class="p">, <span class="n">plsq<span class="p">[<span class="mi">0<span class="p">]), <span class="n">color<span class="o">=<span class="s1">'g'<span class="p">, <span class="n">label<span class="o">=<span class="s2">u"拟合数据"<span class="p">)
<span class="n">pl<span class="o">.<span class="n">legend<span class="p">()
<span class="n">pl<span class="o">.<span class="n">show<span class="p">()
</span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></code></pre>
</div>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p><img class="content_image lazy" src="https://pic1.zhimg.com/50/v2-e9e573470c106aa688b585fe3ff13a25_hd.jpg" alt="" width="378" data-rawwidth="378" data-rawheight="254" data-actualsrc="https://pic1.zhimg.com/v2-e9e573470c106aa688b585fe3ff13a25_b.jpg"></p>
<p>&nbsp;</p>
<p>2. 插值</p>
<div class="highlight">
<pre><code class="language-python3"><span class="c1"># -*- coding: utf-8 -*-
<span class="sd">"""
<span class="sd">Created on Thu Jul 27 16:42:30 2017

<span class="sd">@author: Dell
<span class="sd">"""
<span class="kn">import <span class="nn">numpy <span class="k">as <span class="nn">np
<span class="kn">import <span class="nn">pylab <span class="k">as <span class="nn">pl
<span class="kn">from <span class="nn">scipy <span class="k">import <span class="n">interpolate 
<span class="kn">import <span class="nn">matplotlib.pyplot <span class="k">as <span class="nn">plt

<span class="n">x <span class="o">= <span class="n">np<span class="o">.<span class="n">linspace<span class="p">(<span class="mi">0<span class="p">, <span class="mi">2<span class="o">*<span class="n">np<span class="o">.<span class="n">pi<span class="o">+<span class="n">np<span class="o">.<span class="n">pi<span class="o">/<span class="mi">4<span class="p">, <span class="mi">10<span class="p">)
<span class="n">y <span class="o">= <span class="n">np<span class="o">.<span class="n">sin<span class="p">(<span class="n">x<span class="p">)

<span class="n">x_new <span class="o">= <span class="n">np<span class="o">.<span class="n">linspace<span class="p">(<span class="mi">0<span class="p">, <span class="mi">2<span class="o">*<span class="n">np<span class="o">.<span class="n">pi<span class="o">+<span class="n">np<span class="o">.<span class="n">pi<span class="o">/<span class="mi">4<span class="p">, <span class="mi">100<span class="p">)
<span class="n">f_linear <span class="o">= <span class="n">interpolate<span class="o">.<span class="n">interp1d<span class="p">(<span class="n">x<span class="p">, <span class="n">y<span class="p">)
<span class="n">tck <span class="o">= <span class="n">interpolate<span class="o">.<span class="n">splrep<span class="p">(<span class="n">x<span class="p">, <span class="n">y<span class="p">)
<span class="n">y_bspline <span class="o">= <span class="n">interpolate<span class="o">.<span class="n">splev<span class="p">(<span class="n">x_new<span class="p">, <span class="n">tck<span class="p">)

<span class="n">plt<span class="o">.<span class="n">xlabel<span class="p">(<span class="s1">u'安培/A'<span class="p">)
<span class="n">plt<span class="o">.<span class="n">ylabel<span class="p">(<span class="s1">u'伏特/V'<span class="p">)

<span class="n">plt<span class="o">.<span class="n">plot<span class="p">(<span class="n">x<span class="p">, <span class="n">y<span class="p">, <span class="s2">"o"<span class="p">,  <span class="n">label<span class="o">=<span class="s2">u"原始数据"<span class="p">)
<span class="n">plt<span class="o">.<span class="n">plot<span class="p">(<span class="n">x_new<span class="p">, <span class="n">f_linear<span class="p">(<span class="n">x_new<span class="p">), <span class="n">label<span class="o">=<span class="s2">u"线性插值"<span class="p">)
<span class="n">plt<span class="o">.<span class="n">plot<span class="p">(<span class="n">x_new<span class="p">, <span class="n">y_bspline<span class="p">, <span class="n">label<span class="o">=<span class="s2">u"B-spline插值"<span class="p">)

<span class="n">pl<span class="o">.<span class="n">legend<span class="p">()
<span class="n">pl<span class="o">.<span class="n">show<span class="p">()
</span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></code></pre>
</div>
<p>&nbsp;</p>
<p><img class="origin_image zh-lightbox-thumb lazy" src="https://pic2.zhimg.com/50/v2-d0b08365a919ad3597a0b9d8d108fb2f_hd.jpg" alt="" width="537" data-rawwidth="537" data-rawheight="360" data-original="https://pic2.zhimg.com/v2-d0b08365a919ad3597a0b9d8d108fb2f_r.jpg" data-actualsrc="https://pic2.zhimg.com/v2-d0b08365a919ad3597a0b9d8d108fb2f_b.jpg"></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>实例分析</p>
<div class="highlight">
<pre><code class="language-python3"><span class="c1"># -*- coding: utf-8 -*-
<span class="sd">"""
<span class="sd">Created on Thu Jul 27 16:53:21 2017

<span class="sd">@author: Dell
<span class="sd">"""

<span class="kn">import <span class="nn">numpy <span class="k">as <span class="nn">np
<span class="kn">from <span class="nn">scipy <span class="k">import <span class="n">interpolate
<span class="kn">import <span class="nn">pylab <span class="k">as <span class="nn">pl
<span class="c1">#创建数据点集并绘制
<span class="n">pl<span class="o">.<span class="n">figure<span class="p">(<span class="n">figsize<span class="o">=<span class="p">(<span class="mi">12<span class="p">,<span class="mi">9<span class="p">))
<span class="n">x <span class="o">= <span class="n">np<span class="o">.<span class="n">linspace<span class="p">(<span class="mi">0<span class="p">, <span class="mi">10<span class="p">, <span class="mi">11<span class="p">)
<span class="n">y <span class="o">= <span class="n">np<span class="o">.<span class="n">sin<span class="p">(<span class="n">x<span class="p">)
<span class="n">ax<span class="o">=<span class="n">pl<span class="o">.<span class="n">plot<span class="p">()

<span class="n">pl<span class="o">.<span class="n">plot<span class="p">(<span class="n">x<span class="p">,<span class="n">y<span class="p">,<span class="s1">'ro'<span class="p">)
<span class="c1">#建立插值数据点
<span class="n">xnew <span class="o">= <span class="n">np<span class="o">.<span class="n">linspace<span class="p">(<span class="mi">0<span class="p">, <span class="mi">10<span class="p">, <span class="mi">101<span class="p">)
<span class="k">for <span class="n">kind <span class="ow">in <span class="p">[<span class="s1">'nearest'<span class="p">, <span class="s1">'zero'<span class="p">,<span class="s1">'linear'<span class="p">,<span class="s1">'quadratic'<span class="p">]:
    <span class="c1">#根据kind创建插值对象interp1d
    <span class="n">f <span class="o">= <span class="n">interpolate<span class="o">.<span class="n">interp1d<span class="p">(<span class="n">x<span class="p">, <span class="n">y<span class="p">, <span class="n">kind <span class="o">= <span class="n">kind<span class="p">)
    <span class="n">ynew <span class="o">= <span class="n">f<span class="p">(<span class="n">xnew<span class="p">)<span class="c1">#计算插值结果
    <span class="n">pl<span class="o">.<span class="n">plot<span class="p">(<span class="n">xnew<span class="p">, <span class="n">ynew<span class="p">, <span class="n">label <span class="o">= <span class="nb">str<span class="p">(<span class="n">kind<span class="p">))

<span class="n">pl<span class="o">.<span class="n">xticks<span class="p">(<span class="n">fontsize<span class="o">=<span class="mi">20<span class="p">)
<span class="n">pl<span class="o">.<span class="n">yticks<span class="p">(<span class="n">fontsize<span class="o">=<span class="mi">20<span class="p">)

<span class="n">pl<span class="o">.<span class="n">legend<span class="p">(<span class="n">loc <span class="o">= <span class="s1">'lower right'<span class="p">)
<span class="n">pl<span class="o">.<span class="n">show<span class="p">()
</span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></code></pre>
</div>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p><img class="origin_image zh-lightbox-thumb lazy" src="https://pic2.zhimg.com/50/v2-eb642277e73937a0b95ccfedfc611eeb_hd.jpg" alt="" width="749" data-rawwidth="749" data-rawheight="535" data-original="https://pic2.zhimg.com/v2-eb642277e73937a0b95ccfedfc611eeb_r.jpg" data-actualsrc="https://pic2.zhimg.com/v2-eb642277e73937a0b95ccfedfc611eeb_b.jpg"></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>B样条曲线插值<br>一维数据的插值运算可以通过 interp1d()实现。<br>其调用形式为：<br>Interp1d可以计算x的取值范围之内任意点的函数值，并返回新的数组。<br>interp1d(x, y, kind=‘linear’, …)<br>参数 x和y是一系列已知的数据点<br>参数kind是插值类型，可以是字符串或整数</p>
<p>B样条曲线插值<br>Kind给出了B样条曲线的阶数：<br> ‘<br>zero‘ ‘nearest’ :0阶梯插值，相当于0阶B样条曲线<br> ‘slinear’‘linear’ :线性插值，相当于1阶B样条曲线<br> ‘quadratic’‘cubic’:2阶和3阶B样条曲线，更高阶的曲线可以直接使用整数值来指定</p>
<p>（1）#创建数据点集：</p>
<p>import numpy as np</p>
<p>x = np.linspace(0, 10, 11)</p>
<p>y = np.sin(x)</p>
<p>&nbsp;</p>
<p>（2）#绘制数据点集：</p>
<p>import pylab as pl</p>
<p>pl.plot(x,y,'ro')</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>
<img class="origin_image zh-lightbox-thumb lazy" src="https://pic1.zhimg.com/50/v2-9857d1fd57718fe394305d0cfadd1f20_hd.jpg" alt="" width="516" data-rawwidth="516" data-rawheight="338" data-original="https://pic1.zhimg.com/v2-9857d1fd57718fe394305d0cfadd1f20_r.jpg" data-actualsrc="https://pic1.zhimg.com/v2-9857d1fd57718fe394305d0cfadd1f20_b.jpg"></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>创建interp1d对象f、计算插值结果：<br>xnew = np.linspace(0, 10, 11)<br>from scipy import interpolate<br>f = interpolate.interp1d(x, y, kind = kind)<br>ynew = f(xnew)</p>
<p>根据kind类型创建interp1d对象f、计算并绘制插值结果：<br>xnew = np.linspace(0, 10, 11)<br>for kind in ['nearest', 'zero','linear','quadratic']:<br>#根据kind创建插值对象interp1d<br>f = interpolate.interp1d(x, y, kind = kind)<br>ynew = f(xnew)#计算插值结果<br>pl.plot(xnew, ynew, label = str(kind))#绘制插值结果</p>
<p>&nbsp;</p>
<p>如果我们将代码稍作修改增加一个5阶插值</p>
<div class="highlight">
<pre><code class="language-python3"><span class="c1"># -*- coding: utf-8 -*-
<span class="sd">"""
<span class="sd">Created on Thu Jul 27 16:53:21 2017

<span class="sd">@author: Dell
<span class="sd">"""

<span class="kn">import <span class="nn">numpy <span class="k">as <span class="nn">np
<span class="kn">from <span class="nn">scipy <span class="k">import <span class="n">interpolate
<span class="kn">import <span class="nn">pylab <span class="k">as <span class="nn">pl
<span class="c1">#创建数据点集并绘制
<span class="n">pl<span class="o">.<span class="n">figure<span class="p">(<span class="n">figsize<span class="o">=<span class="p">(<span class="mi">12<span class="p">,<span class="mi">9<span class="p">))
<span class="n">x <span class="o">= <span class="n">np<span class="o">.<span class="n">linspace<span class="p">(<span class="mi">0<span class="p">, <span class="mi">10<span class="p">, <span class="mi">11<span class="p">)
<span class="n">y <span class="o">= <span class="n">np<span class="o">.<span class="n">sin<span class="p">(<span class="n">x<span class="p">)
<span class="n">ax<span class="o">=<span class="n">pl<span class="o">.<span class="n">plot<span class="p">()

<span class="n">pl<span class="o">.<span class="n">plot<span class="p">(<span class="n">x<span class="p">,<span class="n">y<span class="p">,<span class="s1">'ro'<span class="p">)
<span class="c1">#建立插值数据点
<span class="n">xnew <span class="o">= <span class="n">np<span class="o">.<span class="n">linspace<span class="p">(<span class="mi">0<span class="p">, <span class="mi">10<span class="p">, <span class="mi">101<span class="p">)
<span class="k">for <span class="n">kind <span class="ow">in <span class="p">[<span class="s1">'nearest'<span class="p">, <span class="s1">'zero'<span class="p">,<span class="s1">'linear'<span class="p">,<span class="s1">'quadratic'<span class="p">,<span class="mi">5<span class="p">]:
    <span class="c1">#根据kind创建插值对象interp1d
    <span class="n">f <span class="o">= <span class="n">interpolate<span class="o">.<span class="n">interp1d<span class="p">(<span class="n">x<span class="p">, <span class="n">y<span class="p">, <span class="n">kind <span class="o">= <span class="n">kind<span class="p">)
    <span class="n">ynew <span class="o">= <span class="n">f<span class="p">(<span class="n">xnew<span class="p">)<span class="c1">#计算插值结果
    <span class="n">pl<span class="o">.<span class="n">plot<span class="p">(<span class="n">xnew<span class="p">, <span class="n">ynew<span class="p">, <span class="n">label <span class="o">= <span class="nb">str<span class="p">(<span class="n">kind<span class="p">))

<span class="n">pl<span class="o">.<span class="n">xticks<span class="p">(<span class="n">fontsize<span class="o">=<span class="mi">20<span class="p">)
<span class="n">pl<span class="o">.<span class="n">yticks<span class="p">(<span class="n">fontsize<span class="o">=<span class="mi">20<span class="p">)

<span class="n">pl<span class="o">.<span class="n">legend<span class="p">(<span class="n">loc <span class="o">= <span class="s1">'lower right'<span class="p">)
<span class="n">pl<span class="o">.<span class="n">show<span class="p">()
<span class="n">运行得到
</span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></span></code></pre>
</div>
<p>&nbsp;</p>
<p><img class="origin_image zh-lightbox-thumb lazy" src="https://pic4.zhimg.com/50/v2-4ab76ffca89611643103b767c722dc7e_hd.jpg" alt="" width="999" data-rawwidth="999" data-rawheight="713" data-original="https://pic4.zhimg.com/v2-4ab76ffca89611643103b767c722dc7e_r.jpg" data-actualsrc="https://pic4.zhimg.com/v2-4ab76ffca89611643103b767c722dc7e_b.jpg"></p>
<p>发现5阶已经很接近正弦曲线，但是如果x值选取范围较大，则会出现跳跃。</p>
<p>&nbsp;</p>
<p>关于拟合与插值的数学基础可参见<a class="internal" href="https://www.zhihu.com/question/24276013/answer/168086445">霍开拓：拟合与插值的区别？</a></p>
<p>&nbsp;</p>
<p>左边插值，右边拟合</p>
<p><img class="origin_image zh-lightbox-thumb lazy" src="https://pic2.zhimg.com/50/v2-2d00103d6c2813e686caba5917d184c6_hd.jpg" alt="" width="968" data-rawwidth="968" data-rawheight="683" data-original="https://pic2.zhimg.com/v2-2d00103d6c2813e686caba5917d184c6_r.jpg" data-actualsrc="https://pic2.zhimg.com/v2-2d00103d6c2813e686caba5917d184c6_b.jpg"></p>
<p>仔细看有啥不一样</p>
<p>插值曲线要过数据点，拟合曲线整体效果更好。</p>
<p>插值，对准了才可以插吗，那就一定得过数据点。拟合，就是要得到最接近的结果，是要看总体效果。</p>
<p>&nbsp;</p>
<p>既然理想(思路)不一样，那么三观和行为（特点和策略）也就不一样啦。<br><br>插值是指已知某函数的在若干离散点上的函数值或者导数信息，通过求解该函数中待定形式的插值函数以及待定系数，使得该函数在给定离散点上满足约束。</p>
<p>所谓拟合是指已知某函数的若干离散函数值{f1,f2,…,fn}，通过调整该函数中若干待定系数f(λ1, λ2,…,λn), 使得该函数与已知点集的差别(最小二乘意义)最小。如果待定函数是线性，就叫线性拟合或者线性回归(主要在统计中)，否则叫作非线性拟合或者非线性回归。表达式也可以是分段函数，这种情况下叫作样条拟合。<br>从几何意义上将，拟合是给定了空间中的一些点，找到一个已知形式未知参数的连续曲面来最大限度地逼近这些点；而插值是找到一个( 或几个分片光滑的)连续曲面来穿过这些点。</p>
<p>&nbsp;</p>
<p>插值法</p>
<p>以下引自某科</p>
<blockquote>Lagrange插值<br>Lagrange插值是n次多项式插值，其成功地用构造插值基函数的 方法解决了求n次多项式插值函数问题。<br>★基本思想　将待求的n次多项式插值函数pn(x）改写成另一种表示方式，再利用插值条件⑴确定其中的待定函数，从而求出插值多项式。<br>Newton插值<br>Newton插值也是n次多项式插值，它提出另一种构造插值多项式的方法，与Lagrange插值相比，具有承袭性和易于变动节点的特点。<br>★基本思想　将待求的n次插值多项式Pn（x）改写为具有承袭性的形式，然后利用插值条件⑴确定Pn（x）的待定系数，以求出所要的插值函数。<br>Hermite插值<br>Hermite插值是利用未知函数f(x)在插值节点上的函数值及<a class=" wrap external" href="http://link.zhihu.com/?target=http%3A//baike.baidu.com/item/%25E5%25AF%25BC%25E6%2595%25B0" rel="nofollow noreferrer" target="_blank">导数</a>值来构造插值多项式的，其提法为：给定n+1个互异的节点x0,x1，……,xn上的函数值和导数值求一个2n+1次多项式H2n+1(x)满足插值条件H2n+1(xk)=ykH'2n+1(xk)=y'k k=0,1,2，……，n ⒀如上求出的H2n+1(x）称为2n+1次Hermite插值函数，它与被插函数一般有更好的密合度.<br>★基本思想利用Lagrange插值函数的构造方法，先设定函数形式，再利用插值条件⒀求出插值函数.</blockquote>
<p>貌似插值节点取的越多，差值曲线或曲面越接近原始曲线/曲面，因为采样多嘛。但事实总是不像广大人民群众想的那样，随着插值节点的增多，多项式次数也在增高，插值曲线在一些区域出现跳跃，并且越来越偏离原始曲线。这个现象被&nbsp;<a class=" wrap external" href="http://link.zhihu.com/?target=https%3A//en.wikipedia.org/wiki/Carl_David_Tolm%25C3%25A9_Runge" rel="nofollow noreferrer" target="_blank">Tolmé Runge</a>&nbsp;发现并解释，然后就以他的名字命名这种现象。It was discovered by&nbsp;<a class=" wrap external" href="http://link.zhihu.com/?target=https%3A//en.wikipedia.org/wiki/Carl_David_Tolm%25C3%25A9_Runge" rel="nofollow noreferrer" target="_blank">Carl David Tolmé Runge</a>&nbsp;(1901) when exploring the behavior of errors when using polynomial interpolation to approximate certain functions.</p>
<p>
<img class="origin_image zh-lightbox-thumb lazy" src="https://pic4.zhimg.com/50/v2-45c57d4c55856563ef461b9f071a63ea_hd.jpg" alt="" width="1036" data-rawwidth="1036" data-rawheight="690" data-original="https://pic4.zhimg.com/v2-45c57d4c55856563ef461b9f071a63ea_r.jpg" data-actualsrc="https://pic4.zhimg.com/v2-45c57d4c55856563ef461b9f071a63ea_b.jpg"></p>
<p>为了解决这个问题，人们发明了分段插值法。分段插值一般不会使用四次以上的多项式，而二次多项式会出现尖点，也是有问题的。所以就剩下线性和三次插值，最后使用最多的还是线性分段插值，这个好处是显而易见的。</p>
<p>&nbsp;</p>
<p>拟合</p>
<p>最小二乘</p>
<p>如何找到最接近原始曲线或者数据点的拟合曲线，这不是一件容易操作的事。要想整体最接近，直接的想法就是拟合曲线的每一点到原始曲线的对应点的最接近，简单点说就是两曲线上所有点的函数值之差的绝对值之和最小。看似解决问题，但绝对值在数学上向来是个不好交流的语言障碍患者，那然后又该怎么办。数学家说了既然办不了你绝对值之和，那就办了你家亲戚，就看你平方之和长得像。于是就找了这个长得像的来背黑锅，大家都表示很和谐。然后给这种操作冠之名曰'最小二乘法'。</p>
<p>官方一点的表述 ， 选择参数c使得拟合模型与实际观测值在曲线拟合各点的残差(或离差)ek=yk－f(xk，c)的加权平方和达到最小，此时所求曲线称作在加权最小二乘意义下对数据的拟合曲线，这种方法叫做最小二乘法。</p>

</body>
</html>
