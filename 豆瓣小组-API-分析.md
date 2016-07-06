# 声明

以下所有 API 均由 __豆瓣（Douban.Inc）__ 提供，本人（Weidong Zheng）采取非正规手段获得。获取与共享之行为或有侵犯豆瓣权益的嫌疑。若被告知需停止共享与使用，本人会及时删除此页面与整个项目。

# API 说明

* 豆瓣小组的数据以 JSON 格式输出

* 网址中 `api` 后数字代表 API 版本，过高或过低均会返回错误信息

* 以下 API 在未特殊说明时，使用的 HTTP Method 均为 `GET`

* 以下 API 均需指定 `User-Agent` 字段。标记__需授权__的 API 必须有 `Authorization` 字段，其它则需要传 `apikey` 字段

# API 通用参数（可选）

| | 类型 | 说明 |
| ------------ | ------------- | ------------ |
| alt | 字符串  | 返回的数据格式，默认传 `json` |
| douban_udid | 字符串  | 根据设备udid计算出来 |
| event_loc_id | 整型 | 用户位置id，豆瓣内置的一套东西 |
| loc_id | 整型 | 与上方相同值 |
| latitude| 浮点型 | 用户坐标纬度 |
| longitude | 浮点型 | 用户坐标经度 |
| udid | 字符串 | 设备udid |
| version | 字符串 | APP 版本号 |

# API 分析

### 1. 查看用户所加入的小组

* URL: `https://frodo.douban.com/api/v2/group/user/:user_id/joined_groups`
* 输入用户的 `user_id` 拿到小组列表
* 响应实例:

```
{
    "count": 20,
    "start": 0,
    "total": 15,
    "groups": [
        {
            "domain": "P",
            "sharing_url": "https://www.douban.com/doubanapp/dispatch?uri=/group/146409",
            "member_count": 255294,
            "url": "https://www.douban.com/group/shanghaizufang/",
            "member_role": 1001,
            "desc_abstract": "一个背包，我们充满激情踏上了来上海的路。 \r\n\r\n☞每一个在外漂泊的人都会渴望有一个家，现在的家虽然是租来的，这也是一种生活，是人生的一个经历，当自己...",
            "join_type": "A",
            "uri": "douban://douban.com/group/146409",
            "unread_count": 244,
            "create_time": "2008-11-03 14:27:49",
            "avatar": "https://img1.doubanio.com/icon/g146409-8.jpg",
            "has_related_group_chats": true,
            "has_red_dot": false,
            "owner": {
                "kind": "user",
                "followed": false,
                "name": "River",
                "url": "https://www.douban.com/people/River.Holiu/statuses",
                "gender": "U",
                "reg_time": "2008-09-01 12:40:00",
                "uri": "douban://douban.com/user/2870956",
                "avatar": "https://img3.doubanio.com/icon/u2870956-2.jpg",
                "id": "2870956",
                "uid": "River.Holiu"
            },
            "type": "group",
            "id": "146409",
            "name": "上海租房"
        }, 
    ...
    ]
}
```

### 2. 查看我已发表的话题（需授权）

* URL: `https://frodo.douban.com/api/v2/group/user/posted_topics`
* 响应实例:

```
{
    "count": 30,
    "start": 0,
    "topics": [
        {
            "update_time": "2016-07-05 16:31:45",
            "group": {
                "domain": "P",
                "sharing_url": "https://www.douban.com/doubanapp/dispatch?uri=/group/196844",
                "member_count": 50232,
                "url": "https://www.douban.com/group/zufan/",
                "member_role": 1001,
                "desc_abstract": "在这里发布您租房和求租信息吧\r\n\r\n\r\n搬家后，也许你需要这些出口品：http://mianshe.tmall.com/\r\n\r\n\r\n商务合作请豆油。乱发广告一律删\r\n\r\n本站是给真正求租和...",
                "join_type": "A",
                "uri": "douban://douban.com/group/196844",
                "unread_count": 0,
                "create_time": "2009-12-03 15:11:47",
                "avatar": "https://img3.doubanio.com/icon/g196844-1.jpg",
                "has_related_group_chats": false,
                "owner": {
                    "kind": "user",
                    "followed": false,
                    "name": "菜菜OO",
                    "url": "https://www.douban.com/people/iamna/statuses",
                    "gender": "U",
                    "reg_time": "2009-01-20 15:53:56",
                    "uri": "douban://douban.com/user/3521698",
                    "avatar": "https://img3.doubanio.com/icon/u3521698-16.jpg",
                    "id": "3521698",
                    "uid": "iamna"
                },
                "type": "group",
                "id": "196844",
                "name": "上海租房@长宁租房/徐汇/静安租房"
            },
            "sharing_url": "https://www.douban.com/doubanapp/dispatch?uri=/group/topic/88130177",
            "title": "中山公园三泾南宅一室一厅求租！",
            "url": "https://www.douban.com/group/topic/88130177/",
            "author": {
                "kind": "user",
                "followed": false,
                "name": "消逝的年华",
                "url": "https://www.douban.com/people/75847671/statuses",
                "gender": "U",
                "reg_time": "2013-07-27 12:52:30",
                "uri": "douban://douban.com/user/75847671",
                "avatar": "https://img3.doubanio.com/icon/u75847671-3.jpg",
                "id": "75847671",
                "uid": "75847671"
            },
            "like_count": 2,
            "liked": false,
            "cover_url": "https://qnmob.doubanio.com/view/group_topic/large/public/p50687911.jpg?imageView2/2/q/90/w/120/h/90/format/webp",
            "uri": "douban://douban.com/group/topic/88130177",
            "is_locked": false,
            "create_time": "2016-07-04 17:17:19",
            "comments_count": 10,
            "type": "topic",
            "id": "88130177"
        },
    ...
    ]
}
```

### 3. 查看我所关注的小组最新话题（需授权）

* URL: `https://frodo.douban.com/api/v2/group/user/recent_topics`
* 响应实例:

```
{
    "has_more": true,
    "start": 0,
    "topics": [
        {
            "update_time": "2016-07-06 09:20:34",
            "group": {
                "domain": "P",
                "sharing_url": "https://www.douban.com/doubanapp/dispatch?uri=/group/146409",
                "member_count": 255307,
                "url": "https://www.douban.com/group/shanghaizufang/",
                "member_role": 1001,
                "desc_abstract": "一个背包，我们充满激情踏上了来上海的路。 \r\n\r\n☞每一个在外漂泊的人都会渴望有一个家，现在的家虽然是租来的，这也是一种生活，是人生的一个经历，当自己...",
                "join_type": "A",
                "uri": "douban://douban.com/group/146409",
                "unread_count": 0,
                "create_time": "2008-11-03 14:27:49",
                "avatar": "https://img1.doubanio.com/icon/g146409-8.jpg",
                "has_related_group_chats": true,
                "owner": {
                    "kind": "user",
                    "followed": false,
                    "name": "River",
                    "url": "https://www.douban.com/people/River.Holiu/statuses",
                    "gender": "U",
                    "reg_time": "2008-09-01 12:40:00",
                    "uri": "douban://douban.com/user/2870956",
                    "avatar": "https://img3.doubanio.com/icon/u2870956-2.jpg",
                    "id": "2870956",
                    "uid": "River.Holiu"
                },
                "type": "group",
                "id": "146409",
                "name": "上海租房"
            },
            "sharing_url": "https://www.douban.com/doubanapp/dispatch?uri=/group/topic/86339858",
            "title": "潍坊十村 精装一房 到世纪大道站只要10分钟 可乘2.4.6.9号线 看房联系18702115330 微信同号",
            "url": "https://www.douban.com/group/topic/86339858/",
            "author": {
                "kind": "user",
                "followed": false,
                "name": "小七",
                "url": "https://www.douban.com/people/145740311/statuses",
                "gender": "U",
                "reg_time": "2016-05-13 09:45:33",
                "uri": "douban://douban.com/user/145740311",
                "avatar": "https://img3.doubanio.com/icon/u145740311-2.jpg",
                "id": "145740311",
                "uid": "145740311"
            },
            "like_count": 4,
            "liked": false,
            "cover_url": "https://qnmob.doubanio.com/view/group_topic/large/public/p47142105.jpg?imageView2/2/q/90/w/120/h/90/format/webp",
            "uri": "douban://douban.com/group/topic/86339858",
            "is_locked": false,
            "create_time": "2016-05-13 09:58:16",
            "comments_count": 3667,
            "type": "topic",
            "id": "86339858"
        },
    ...
    ]
}
```

### 4. 查看话题详情

* URL: `https://frodo.douban.com/api/v2/group/topic/:topic_id`
* 输入 `topic_id` 拿到指定的话题详情
* 响应实例:

```
{
    "update_time": "2016-07-06 09:35:05",
    "locked": false,
    "sharing_url": "https://www.douban.com/doubanapp/dispatch?uri=/group/topic/88163163",
    "title": "顶级至尊↗-康定路-酒店式公寓",
    "url": "https://www.douban.com/group/topic/88163163/",
    "author": {
        "kind": "user",
        "followed": false,
        "name": "陶承鹏",
        "url": "https://www.douban.com/people/3801936/statuses",
        "gender": "U",
        "reg_time": "2009-03-13 16:06:49",
        "uri": "douban://douban.com/user/3801936",
        "avatar": "https://img3.doubanio.com/icon/u3801936-1.jpg",
        "id": "3801936",
        "uid": "3801936"
    },
    "like_count": 5,
    "uri": "douban://douban.com/group/topic/88163163",
    "cover_url": "https://qnmob.doubanio.com/view/group_topic/large/public/p50754069.jpg?imageView2/2/q/90/w/120/h/90/format/jpg",
    "content": "95区域：静安-曹家渡\r\n物业类型：酒店式公寓\r\n物业地址：康定路1033号\r\n户型：2室1厅1卫\r\n小区：同济佳苑\r\n面积：85平方米\r\n用途：住家办公(商用)均可\r\n所在楼层：3\r\n公交：23路、935路、148路、143路、45路、136路；同济佳苑\r\n附近地铁：地铁2、4、7、11号线。\r\n联系电话；18221286723\r\n微信号   ；410303308\r\n<图片1><图片2><图片3><图片4><图片5><图片6><图片7><图片8><图片9><图片10>",
    "photos": [
        {
            "layout": "C",
            "title": "",
            "seq_id": "1",
            "id": "50754069",
            "topic_id": "88163163",
            "alt": "https://qnmob.doubanio.com/view/group_topic/large/public/p50754069.jpg?imageView2/2/q/90/w/500/h/375/format/jpg",
            "creation_date": "2016-07-05 15:46:21",
            "author_id": "3801936",
            "size": {
                "width": 500,
                "height": 375
            }
        },
        ...
    ],
    "create_time": "2016-07-05 15:48:02",
    "comments_count": 1306,
    "group": {
        "domain": "P",
        "sharing_url": "https://www.douban.com/doubanapp/dispatch?uri=/group/146409",
        "member_count": 255311,
        "url": "https://www.douban.com/group/shanghaizufang/",
        "member_role": 1000,
        "desc_abstract": "一个背包，我们充满激情踏上了来上海的路。 \r\n\r\n☞每一个在外漂泊的人都会渴望有一个家，现在的家虽然是租来的，这也是一种生活，是人生的一个经历，当自己...",
        "join_type": "A",
        "uri": "douban://douban.com/group/146409",
        "unread_count": 0,
        "create_time": "2008-11-03 14:27:49",
        "avatar": "https://img1.doubanio.com/icon/g146409-8.jpg",
        "has_related_group_chats": true,
        "owner": {
            "kind": "user",
            "followed": false,
            "name": "River",
            "url": "https://www.douban.com/people/River.Holiu/statuses",
            "gender": "U",
            "reg_time": "2008-09-01 12:40:00",
            "uri": "douban://douban.com/user/2870956",
            "avatar": "https://img3.doubanio.com/icon/u2870956-2.jpg",
            "id": "2870956",
            "uid": "River.Holiu"
        },
        "type": "group",
        "id": "146409",
        "name": "上海租房"
    },
    "is_locked": false,
    "type": "topic",
    "id": "88163163"
}
```