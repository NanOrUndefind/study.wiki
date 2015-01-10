# css3 div变化－transform

## 引言
	
`transform`字面意思是改变 css3的普及为层的变化提供更加方便的途径，`transform`可以认为是一个空间属性，这个坐标空间转换属性可以修改。使用transform元素可以解析,在二维或三维空间的旋转和缩放。

## 一、如何实现轻松自如的2D与3D转化

在正式介绍transform属性之前先来了解在2D与3D转换之间的关系；

* transform-origin(ps:这个属性不属于transform内部属性)属性提供了一种方法来控制的变化元素的起点。
* 为了让元素能够像现实世界中那样的观看角度css3 提供了perspective-origin属性用于控制元素的成像角度。
* transform-style提供了子元素与父层共享同一个三维空间，当然子元素的三维空间的3d转换继承与父层
* 元素通过三维元素转换后具有空间感，翻在反面是否可见的，取决于css3的另一属性 backface-visibility 旋转元素背面是否可见

以上部分介绍了二维与三维空间转换会用到的属性 ，以便于接下来介绍空间属性时方便理解 。虽然一些属性转换允许元素在三维坐标系统转换,本身并不是三维物体的元素。相反,它们存在于一个二维平面(平面)。 transform 变幻可能会影响background-attachment默认固定值。


## 二、家庭成员介绍（属性值介绍）

transform 变幻函数，可以变相认为这是一个4x4的矩阵，matrix矩阵转换成属性有`translate3d(0,0,0)`,`translateX(0)`,`translateY(0)`,`translateZ(0)`,`scale(1)`,`scaleX(1)`,`scaleY(1)`,`scaleZ(1)`,`rotate(0)`,`rotate3d(1,- 1,1,0)`,`rotateX(0)`,`rotateY(0)`,`rotateZ(0)`,`skew(0,0)`,`skewX(0)`,`skewY(0)`；当然还有举证本身就存在的方式matrix(1,0,0,0,0)和matrix3d(0,0,0,0,1,0,0,0,0,1,0,0,0,0,1)在这些属性中有一个属性略微特殊`perspective(infinity)`
,因此transform函数假定等于matrix。

1)、translate(x,y)变化过程:

		translate(x,y)平移x轴与y轴上的位移,需要理解这个过程中虽然top与left,css未改变;但在实际javascript获取过程中其实是存在改变

<div style="width:500px;height:200px;display:box;display:-webkit-box;">
	<div style="width:0; height:200px;box-flex:1;-webkit-box-flex:1;">
		这个是div为做transform之前的样子
		<div style="background:#34d4da;height:30px;width:30px;"></div>
	</div>
	<div style="width:0; height:200px;box-flex:1;-webkit-box-flex:1;">
		这个是div为做transform:translate(100px,100px)的样子
		<div style="background:#34d4da;height:30px;width:30px;transform: translate(100px,100px);"></div>
	</div>
</div>	

2)、translate3d(x,y,z)变化过程：

		translate3d(x,y,z)正如他的名字一样他存在三维空间上的坐标属性，与二维translate(x,y)相比，有俩点需要注意：
		
			1.translate3d(x,y,z)最后一项属性的z轴上的变化；
			2.translate3d(x,y,z)已经开启3D加速，因此可以利用这个特性 让平面位移也开启3D效果
			
<div style="width:500px;height:200px;display:box;display:-webkit-box;">
	<div style="width:0; height:200px;box-flex:1;-webkit-box-flex:1;">
		这个是div为做transform之前的样子
		<div style="background:#34d4da;height:30px;width:30px;"></div>
	</div>
	<div style="width:0; height:200px;box-flex:1;-webkit-box-flex:1;position: relative;transform-style: preserve-3d;">
		这个是div为做transform:translate3d(100px,100px,100px)的样子
		<div style="background:#34d4da;height:30px;width:30px;transform:translate3d(100px,100px,100px); position: absolute;top:0;z-index:1;">1</div>
		<div style="background:red;height:30px;width:30px;transform:translate3d(80px,80px,0px);position: absolute;top:0;z-index:1;">2</div>
	</div>
</div>	
正常逻辑下 1元素应该被2元素遮住 但1元素事实上遮住了2元素 但用<strong>js获取z-index是却没有发生改变</strong>所以这个过程是一个空间z轴上的元素置前 
		
		ps:在使用3d元素时 请将父层transform-style 设置成 preserve-3d 以此来让子元素处于3D画布下，否则设置的z轴承上的变化其实时无效的
3)、