## <a href="http://jsbin.com/fowaya/34/edit" target="_blank">关于盒子垂直居中实践 in Html5</a>

### 1. 盒子模型结构
![盒模型 结构展示图](http://s6.mogucdn.com/pic/141117/1aq06z_ieygkyjymq2gcnbzmqytambqmeyde_515x302.png)
* 看文章的各位一定这个东西已经了然于胸；我们如果单独只用其中一个属性完成div自适应定位的时候，使用最多的是margin: npx auto;
(ps:这里补充一个小小的hack,关于IE9中单纯使用margin: npx auto无法达到居中效果 解决方案一：在margin: npx auto所在父层上写入text-align:center;解决方案二：将头部声明中加入<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"> 移动端的各位亲,请自觉绕道。)
* 问题来了 水平居中哪家强 margin：npx auto 帮你忙；随着页面弹窗的增加经常会出现很多垂直水平居中的弹窗；这是单靠margin：npx auto；已经无法解决了 需要借助于js或css公式来改变其他Y轴上具有距离效应的属性来达到这一实践。 

### 2. css 3.0 － 曙光
* 盒子的曙光 
<p>
当我们一边在为了让元素垂直居中做这各式各样影响性能的代码时候，css3已经悄然接近了我们的工作中，随之而来是一批为了适应各种复杂条件下使用的测试用例以及属性，box也在这时被关注和使用，随着时间的变迁box经历了时间的迁移慢慢成flex（属性转化时间 2009 box 2011 flex－box 2012-至今 flex）。
<p>
* 了解box特性
<p>
单独靠box是无法完成水平垂直居中，毕竟双拳难敌四手，所以box需要一些帮手!接下来介绍box与他可爱的小伙伴只有了解了这些才能更好的利用box与它的小伙伴搭建属于我们的水平垂直居中的盒子。
<p>
一、box 盒模型
<pre>   display:box;
       display:-webkit-box;
       display:-moz-box;
       display:-o-box;
</pre>
box起初作为display的新属性的方式出现，box的属性正如它的英文名字一般--盒子;盒子的定义决定了他是包容的，值得一提的是 这家伙默认是要求子代的，哪怕是li这样固执的竖列元素，也会改变成横向的 <a href="http://jsbin.com/bipaka/2/edit" title＝"box默认排列方式" target="_blank">box默认排列方式</a>。<p>
二、box 与 box-flex关系<p>
flex英文弹性 box-flex:弹性盒子,box-flex设置于子元素上效果用于设置子元素的宽度或高度 box-flex只接受不代单位的数字例如：
<pre>   .box{
         display:box;
         display:-webkit-box;
         display:-moz-box;
         display:-o-box;
       }
       .son{
         box-flex:1;
         -webkit-box-flex:1;
         -moz-box-flex:1;
         -o-box-flex:1;
       }
</pre>
son子层的宽度或高度计算公式为 
<pre>1 flex = meanWidth = (parentWidth-固定Width)/merge(sonFlex) 或 1 flex = meanHeight = (parentHeight-固定Height)/merge(sonFlex); </pre> 
<p style="background:red;">_特殊情况 固定宽度解释:第一层级上的子元素width之和 包括flex与width同现情况下，因此子层的实际practicalWidth ＝ originalWidth + numFlex*meanWidth_</p>
其中merge(sonFlex) 指的是所有子元素中flex累加的和；算数得出结果为平均1flex 所获得的值 再用单个子元素的 flex倍数＊meanWidth 或 meanHeight 就可以得到自己的高或宽，ps：当son中存在box-flex时box所作用轴上的设置数值时设置对应的width或height为无效。 <a href="http://jsbin.com/bipaka/31/edit" title＝"box-flex弹性盒子测试" target="_blank">box-flex弹性盒子测试</a><p>
三、box与box-orient 霸道总裁是如何承包鱼塘的<p>
读完box-flex突然来了灵感，既然box-flex是自适应的，是不是意味着如果我们能让box，要求子元素竖向排列就可以完成。想是解决不了问题的，这个时候box-orient起到作用了。如果说box是君王那么box-orient即是将军，box-orient决定了子元素排列方向；来看看具体
box－origent所具有的属性：
<pre>
    .box{
         display:box;
         display:-webkit-box;
         display:-moz-box;
         display:-o-box;
         box-orient:horizontal | vertical | inline-axis | block-axis | inherit;
         -webkit-box-orient:horizontal | vertical | inline-axis | block-axis | inherit;
         -moz-box-orient:horizontal | vertical | inline-axis | block-axis | inherit;
         -o-box-orient:horizontal | vertical | inline-axis | block-axis | inherit;
   }
</pre>
box-orient中，inline-axis是默认值。且horizontal与inline-axis的表现，让子元素横排；而vertical与block-axis的表现，让元素竖列。
 <a href="http://jsbin.com/bipaka/125/edit" title＝"box－origent子元素排列测试" target="_blank">box－origent子元素排列测试</a><p>
这么看来元素可以竖列排序，貌似可以实现水平垂直居中，尝试一发 <a href="http://jsbin.com/fowaya/14/edit" title＝"box－origent尝试组合垂直居中体验" target="_blank">box－origent尝试组合垂直居中体验</a><p> 
![div垂直居中](http://s8.mogucdn.com/pic/141117/1aq06z_ieydoylbmfrtonjzmqytambqmeyde_391x392.png)<p>
html代码:<p>
![html代码演示](http://s8.mogucdn.com/pic/141117/1aq06z_ieydinlgguzdqnjzmqytambqgyyde_371x113.png)<p>
css代码：
<pre>
  .parent{
  width:400px;
  height:400px;
  background:pink;
}
.box{
  display:box;
  display:-webkit-box;
  display:-moz-box;
  display:-o-box;
  box-orient:vertical;
  -webkit-box-orient:vertical;
  -moz-box-orient:vertical;
  -o-box-orient:vertical;                                     
  width:200px;
  height:100%;
  background:rgba(0,0,0,.3);
  color:red;
  clear:both;
  margin:0 auto;
}
.son{
  box-flex:1;
  -webkit-box-flex:1;
}
.content{
  text-align:center;
  height:50px;
  width:100%;
  line-height:50px;
  background:blue;
}
</pre>
忽然发现确实好像可以虽然层多了一点效果出来了离开了夯长的代码和性能干扰<p>
四、box与box-align 子元素排列位置 父元素的好帮手<p>
box-align盒子对齐以Y轴为参考线的对齐 感觉似曾相识貌似和text－align很像,下面来介绍一下box－align存在属性值：
<pre>
    .box{
         display:box;
         display:-webkit-box;
         display:-moz-box;
         display:-o-box;
         box-align:start | end | center | baseline | stretch;
         -webkit-box-align:start | end | center | baseline | stretch;
         -moz-box-align:start | end | center | baseline | stretch;
         -o-box-align:start | end | center | baseline | stretch;
   }
</pre>
<a href="http://jsbin.com/bipaka/130/edit" title＝"box－align子元素对齐测试" target="_blank">box－align子元素对齐测试</a><p>
有了这个属性，垂直居中貌似可以少写俩个子层了，来尝试一下<a href="http://jsbin.com/fowaya/27/edit" title＝"box－align垂直居中" target="_blank">box－align垂直居中测试</a>，ps 在测试过程中发现其实box-align会受到来自box-orient的影响<p>
五、bok和box-pack box水平方向是上对齐<p>
通过上面的box－align，实现优化版的垂直居中 但是父层还有一个margin：npx auto；很可恶要想个办法消灭它 box－pack出现了 既然盒子提供来垂直对齐，没道理没有水平对齐，下面是box－align属性值：
<pre>
    .box{
         display:box;
         display:-webkit-box;
         display:-moz-box;
         display:-o-box;
         box-pack:start | end | center | justify;
         -webkit-box-pack:start | end | center | justify;
         -moz-box-pack:start | end | center | justify;
         -o-box-pack:start | end | center | justify;
   }
</pre>
<a href="http://jsbin.com/bipaka/111/edit" title＝"box－pack子元素对齐测试" target="_blank">box－pack子元素对齐测试</a><p>
这个属性完全可以用在我们的垂直居中上面 这样我们可以完全依靠父层来完成子层垂直居中 <a href="http://jsbin.com/fowaya/34/edit" title＝"垂直居中最终结果" target="_blank">垂直居中最终测试</a><p>
效果图：<p>
![垂直居中效果图](http://s6.mogucdn.com/pic/141117/1aq06z_ieydsmbrmizwenjzmqytambqmmyde_203x300.png)<p>
html代码：<p>
![html代码效果图](http://s20.mogucdn.com/pic/141117/1aq06z_ieydindbga2wenjzmqytambqmeyde_335x50.png)<p>
css代码：
<pre>
.box{
display:box;
display:-webkit-box;//webkit内核下只使用这个
display:-moz-box;
display:-o-box;
box-align:center;
-webkit-box-align:center;//webkit内核下只使用这个
box-pack:center;
-webkit-box-pack:center;//webkit内核下只使用这个
-moz-box-pack:center;
-o-box-pack:center; 
width:200px;
height:300px;
background:rgba(0,0,0,.3);
color:red;
clear:both;
}
.son{
box-flex:1;
-webkit-box-flex:1;
}
.content{
text-align:center;
height:50px;
width:100px;
line-height:50px;
background:blue;
}
</pre>
***

## 盒模型补充类型
1. 关于设置其中一个