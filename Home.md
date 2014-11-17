## 关于盒子垂直居中实践 in Html5

### 1. 盒子模型结构
![盒模型 结构展示图](http://s6.mogucdn.com/pic/141117/1aq06z_ieygkyjymq2gcnbzmqytambqmeyde_515x302.png)
* 看文章的各位一定这个东西已经了然于胸；我们如果单独只用其中一个属性完成div自适应定位的时候，使用最多的是margin: npx auto;
(ps:这里补充一个小小的hack,关于IE9中单纯使用margin: npx auto无法达到居中效果 解决方案一：在margin: npx auto所在父层上写入text-align:center;解决方案二：将头部声明中加入<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"> 移动端的各位亲,请自觉绕道。)
* 问题来了 水平居中哪家强 margin：npx auto 帮你忙；

### 2. css 3.0 － 曙光
