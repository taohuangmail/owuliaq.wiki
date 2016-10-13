- [首页数据](#首页数据)


# 获取首页数据
这个接口用来获取首页数据，包括故事分类信息和TOP20故事信息

**请求地址(开发环境)：** `http://bogoe-dev.mytbz.com/index`

**请求地址(线上环境)：** `http://bogoe.mytbz.com/index`

**请求方法：** `GET`

**请求参数：** 暂无

|参数|类型|说明|
|:---|:---|:---|

**请求示例**

```
// 直接访问改地址返回数据
http://bogoe-dev.mytbz.com/index

```

**返回参数**

返回参数示例：


     {
		   "data":    { //数据列
		      "categoryList":   [//分类列表(数组)
		         {
		            "id": 6,//id
                   
		            "imgUrl": "http://resource.mytbz.com/category/4e8d987e-50d9-412f-bd46-e5f8819cc059.jpg",//背景图片url
		            "name": "发明故事",//名称
		         }
		      ],
              "recommendWeek": {
				  "id": 7, // 推荐周ID
                  "des": "这是我们的推荐周",//推荐周说明
				  "imgUrl": "http://resource.mytbz.com/recommendWeek/2ec1f630-208c-40c4-a78f-5fb4f3d0b714.jpg", //推荐周封面图片
				  "weekName": "第七周推荐" //推荐周名称
			  },
		      "storyList":       [
		         {
		            "categoryId": 6,//分类Id
		            "categoryName": "发明故事",//分类名称
		            "click": 15,//点击量
		            "id": 37,//id
		            "name": "清明雨上 - 许嵩.mp3",//名称
		            "url": "http://resource.mytbz.com/story/清明雨上 - 许嵩.mp3"//MP3资源地址
		         }
		      ]
		   },
		   "msg": "请求成功", //返回成功消息
		   "rc": 200 //状态码
		}


rc 取值及意义

|rc|意义|
|:---|:---|
|200|请求成功|