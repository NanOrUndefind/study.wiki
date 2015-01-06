# 赋予新生命的background

### 了解background的过去

background在未引入css3之前存在成员`background-color`、`background-image`、`background-repeat`、`background-attachment`、`background-position`;`background-color`设置背景颜色、`background-image`设置背景图片(css2.0 只能单个)、`background-repeat`设置背景图片的平铺方向或是否平铺、`background-attachment`设置背景图像是在视角中固定的还是随滚动条滚动的、`background-position`设置背景图片位置；  

关于上述元素产生的空间关系如下图所示：  


![background属性作用范围详解](http://s8.mogucdn.com/pic/150105/1aq06z_ieytgzjug42dimbzmuytambqhayde_500x320.jpg)  

 上述图片解释了作用的范围以及空间，以及作用对象，background-color 只能为但一个值。

###    焕发新生的background

css3的到来为bcakground新的家族成员，赋予老成员新的责任，接下来的旅程中为大家介绍老朋友的新作用、新朋友的使命

一、绚烂的background-image

background-image原本只是用于背景图片填充，随着需求的不断变化，越来越多的地方需要用到多种图片混合使用借此来实现绚烂的背景效果。
因此在css3的使用中background-image:url,url;在这个过程中图片是怎样叠加的这是一个问题，css2.0时代不存在图片重叠的情况；也就不存在顺序问题，所以我们演示图片叠加示意图：

![background-image示意图](http://s8.mogucdn.com/pic/150106/1aq06z_ieydanjrg4ztenjzmuytambqmmyde_213x102.png)
	
上图中两幅形状相同 颜色存在差异的图片叠加，形成图片阴影效果，这个过程中使用代码请点击<a href="http://jsbin.com/daqaje/2" target="_black">这里</a>
	
	关于backckground-image的叠加顺序与添加顺序有关，首位添加的元素将会置与background画布顶层的之后向下叠加。解决对于多种图片需要用多个层叠加使用的情况。
	
上面解释了background-image的一个新功能，解决了多种图片背景混合使用的问题；

二、变化的background-image

css3的使用不仅仅为background-image提供了多张图片混合使用在用一个div背景画布的情况，也提供了background-image提供了颜色之间变化的画布渲染，这里有一个疑问－对于颜色不是应该是background-color上产生吗，在background-color的标准中background-color一直都支持单一属性变化，不能采用多个属性，background-image提供了解决方案--`background-image:gradient(渐变)`；函数表达式：

	background-image:gradient(type,start,end,form(color),color-stop(site,color),to(color))
	
		type:渐变变化的曲线 决定变化的类型；
		start:渐变起始位置
		end:渐变终止位置
		from: 起点颜色
		color-stop:颜色终止位置即下一个颜色开始位置 
		site:位置
		to:终止颜色
		*color支持rgba变化
		
 由于各个浏览器支持的程度差异所以需要加上前缀`-webkit-`、`-moz-`、`-mz-(后慢慢弃用的前缀)`；
 
 * type 
 
		变化曲线变化曲线 可选值 linear radial
		
	关于background-image:gradient(type)测试对比： 代码以及页面效果请点击<a href="http://jsbin.com/daqaje/15/edit">这里</a>
	
	![background-image:gradient(type)示意图](http://s8.mogucdn.com/pic/150106/1aq06z_ieydgojumizwcnjzmuytambqmeyde_317x229.png)

* start,end

		设置渐变的起始、终止位置 以及所需要渐变角度
		start设置通过x、y 来修订页面起始位置与角度； end 同理通过x、y设置渐变终止的位置和角度
		
	关于start起始位置不同位置对比图	：代码以及页面效果请点击<a href="http://jsbin.com/daqaje/32/edit">这里</a>
	
	![start起始位置不同位置对比示意图](http://s8.mogucdn.com/pic/150106/1aq06z_ieydkytemzswenjzmuytambqgyyde_343x479.png)
	
	关于end终止位置不同位置对比图	：代码以及页面效果请点击<a href="http://jsbin.com/daqaje/35/edit">这里</a>
	
	![end终止位置不同位置对比示意图](http://s7.mogucdn.com/pic/150106/1aq06z_ieydgyzqgbqwknjzmuytambqgyyde_342x481.png)
	
* form,color-stop,to
	
		关于起始颜色以及在这中间的过度由 form color-top to去操作 其中form相当于 color－stop(0,);to相当于color-stop(100%,)
		关于此项可以填充多种颜色过度
		
	![form,color-stop,to示意图](http://s8.mogucdn.com/pic/150106/1aq06z_ieywemlbmuydanrzmuytambqhayde_751x372.png)
	 
	
对于一个正常的渐变属性中存在上述的变化，随着浏览器厂商的更新属性 `background-image:gradient`依然作为过去新的浏览器中将type字段提前变成类似`background-image:linear-gradient`但于不了解新属性的适用范围的同学  还是建议上述写法相对保险。

以下介绍几个关于渐变的实际使用测试例子

	凸起按钮 应用颜色渐变 控制颜色渐变色值即可

关于凸起按钮实现	：代码以及页面效果请点击<a href="http://jsbin.com/locesa/4">这里</a>

<pre>
	.btn{
  		width:100px;
  		height:30px;
  		background-image:-webkit-linear-gradient(top,#666,#333);
  		border-radius:5px;
  		box-shadow:2px 2px 4px #333; 
	}
</pre>		
		
![凸起按钮0示意图](http://s8.mogucdn.com/pic/150106/1aq06z_ieydmojwgzrtgnrzmuytambqmmyde_204x79.png)

	边框1px实现采用颜色渐变数值的特性 和颜色起始位置
关于凸起按钮实现	：代码以及页面效果请点击<a href="http://jsbin.com/locesa/31">这里</a>

<pre>
	.btn{
  		width:100px;
  		height:30px;
  		background-image:-webkit-linear-gradient(bottom,#333 1px,#333 2px,#FFF 2px,#fff 100%);
	}
</pre>

***************

三、	自由伸缩的background－size

css3新加入background家庭的属性，background-size 字面意思背景颜色尺寸顾名思义，bakcground－size的主要作用确实是用来改变背景图片尺寸

	background-size: length|percentage|cover|contain;
	
	length:设置背景图像的高度和宽度。第一个值设置宽度，第二个值设置高度。如果只设置一个值，则第二个值会被设置为 "auto"。
	
	percentage:以父元素的百分比来设置背景图像的宽度和高度。第一个值设置宽度，第二个值设置高度。如果只设置一个值，则第二个值会被设置为 "auto"。
	
	cover: 把背景图像扩展至足够大，以使背景图像完全覆盖背景区域。背景图像的某些部分也许无法显示在背景定位区域中。
	
	contain:把图像图像扩展至最大尺寸，以使其宽度和高度完全适应内容区域。


	background-size使用时请注意 当元素采用百分比定高宽 或者rem定高宽的 background-image也需要平铺的情况下 请不要对background-size使用rem 或px 可以设置平铺方向100%来操作。在实际计算过程中div需要高宽需要取整省略 位数 若使用数值 background－size也会取整  所以会产生偏差值 
	
background-size测试用例 请点击<a href="http://jsbin.com/locesa/35">这里</a>
	
	

