`_该插件的wiki分为中文版和英文版，英文版在中文版之后._`

`_The wiki of this plugin is divided into Chinese version and English version, and the English version is behind the Chinese version。_`

插件的原理就是拦截原版的死亡消息，然后再用你自定义的替换掉它

我们举个例子，你需要自定义被小白打死的死亡消息

**第一步** 获取原版消息

进入你的服务器，然后生成一个小白，然后被他杀死

你会发现服务器后台有一条

[时间 INFO]: 你的名字 was shot by Skeleton

没错，这就是原版的死亡消息，把他复制下来（包括你的名字）

**第二步** 替换玩家名字

打开本插件的配置文件，打开后你会发现一个列表，把你刚刚复制的东西添加到列表后面

然后把你的名字改成%player%

**第三步** 自定义修改后的消息

再在列表后加一行，这一行写你想要修改成的消息

同样，玩家名字用%player%代替

**第四步** 重载插件

/diemessage reload
完成了！试试看吧！



——————————————————————————————————————————————


The principle of the plugin is to intercept the original death message, and then replace it with your custom one

For example, you need to customize the death message of Skeleton

**Step 1**: get the original message

Enter your server, then generate a small white, and then be killed by him

You will find that there is one in the background of the server

[time INFO]: name was shot by Skeleton

Yes, this is the original death message. Copy it (including your name)

**Step 2**: replace the player's name

Open the configuration file of this plugin. After opening it, you will find a list. Add the things you just copied to the list

Then change your name to% player%

**Step 3**: customize the modified message

Add a line after the list, and this line writes the message you want to modify

Similarly, the player name is replaced by% player%

**Step 4**: overload plugins

/diemessage reload

It's done! Try it!