# 瀑布流完整实现方法第一阶段：

封装成一个函数此函数包好以下几个功能：

```
function flow(mh, mv) {//参数mh和mv是定义数据块之间的间距，mh是水平距离，mv是垂直距离 

//## 1、计算页面的宽度，计算出页面可放数据块的列数
	var w = document.documentElement.offsetWidth;//计算页面宽度 
	var ul = document.getElementById("flow-box"); 
	var li = ul.getElementsByTagName("li"); 
	var iw = li[0].offsetWidth + mh;//计算数据块的宽度 
	var c = Math.floor(w / iw);//计算列数 
	ul.style.width = iw * c - mh + "px";//设置ul的宽度至适合便可以利用css定义的margin把所有内容居中 

//##2、将各个数据块的高度尺寸记入数组中（需要等所有图片加载完成，否则无法知道图片的高度）。
	var liLen = li.length; 
	var lenArr = []; 
	for (var i = 0; i < liLen; i++) {//遍历每一个数据块将高度记入数组 
	lenArr.push(li[i].offsetHeight); 
	} 

//##3、用绝对定位先将页面第一行填满，因为第一行的top位置都是一样的，然后用数组记录每一列的总高度。
	var oArr = []; 
	for (var i = 0; i < c; i++) {//把第一行排放好，并将每一列的高度记入数据oArr 
	li[i].style.top = "0"; 
	li[i].style.left = iw * i + "px"; 
	li[i].style.opacity = "1"; 
	li[i].style["-moz-opacity"] = "1"; 
	li[i].style["filter"] = "alpha(opacity=100)"; 
	oArr.push(lenArr[i]); 
	} 
//##4、继续用绝对定位将其他数据块定位在最短的一列的位置之后然后更新该列的高度。
	for (var i = c; i < liLen; i++) {//将其他数据块定位到最短的一列后面，然后再更新该列的高度 
	var x = _getMinKey(oArr);//获取最短的一列的索引值 
	li[i].style.top = oArr[x] + mv + "px"; 
	li[i].style.left = iw * x + "px"; 
	li[i].style.opacity = "1"; 
	oArr[x] = lenArr[i] + oArr[x] + mv;//更新该列的高度 
	} 

function scroll() { //滚动加载数据 
		var st = oArr[_getMinKey(oArr)];
        var scrollTop = document.body.scrollTop;
        var parent = document.querySelector('#flow-box');
        if (scrollTop >= st - document.documentElement.clientHeight) {
        	var parent = document.querySelector('#flow-box');
        	var liLength = json.length;
        	for(var i = 0; i<liLength; i++){
        		var li = document.createElement('li');
        		var str ='<img src="'+json[i].img+'"><a href="#">插进来的</a>';
        		li.innerHTML = str;
        		parent.appendChild(li);
        	}
        	flow(10, 10);

        }

}
	document.getElementById("loadimg").style.top = _getMaxValue(oArr) + 50 + "px";//将loading移到下面 

		console.log(oArr);
	window.onscroll = scroll
} 
```
