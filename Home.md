## 关于盒子垂直居中实践 in Html5

### 1. 盒子模型结构
![盒模型 结构展示图](http://s6.mogucdn.com/pic/141117/1aq06z_ieygkyjymq2gcnbzmqytambqmeyde_515x302.png)
* 看文章的各位一定这个东西已经了然于胸；我们如果单独只用其中一个属性完成div自适应定位的时候，使用最多的是margin: npx auto;
(ps:这里补充一个小小的hack,关于IE9中单纯使用margin: npx auto无法达到居中效果 解决方案一：在margin: npx auto所在父层上写入text-align:center;解决方案二：将头部声明中加入<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"> 移动端的各位亲,请自觉绕道。)
* 问题来了 水平居中哪家强 margin：npx auto 帮你忙；随着页面弹窗的增加经常会出现很多垂直水平居中的弹窗；这是单靠margin：npx auto；已经无法解决了 需要借助于js或css公式来改变其他Y轴上具有距离效应的属性来达到这一实践。 

### 2. css 3.0 － 曙光
* 盒子的曙光 
-------------
  当我们一边在为了让元素垂直居中做这各式各样影响性能的代码时候，css3已经悄然接近了我们的工作中，随之而来是一批为了适应各种复杂条件下使用的测试用例以及属性，box也在这时被关注和使用，随着时间的变迁box经历了时间的迁移慢慢成flex（属性转化时间 2009 box 2011 flex－box 2012-至今 flex）。
* 了解box特性
 -------------
  单独靠box是无法完成水平垂直居中，毕竟双拳难敌四手，所以box需要一些帮手!接下来介绍box与他可爱的小伙伴只有了解了这些才能更好的利用box与它的小伙伴搭建属于我们的水平垂直居中的盒子。
一、box 盒模型
   <pre>   display:box;
       display:-webkit-box;</pre>

 
