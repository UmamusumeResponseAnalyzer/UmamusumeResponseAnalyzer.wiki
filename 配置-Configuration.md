# 事件
UmamusumeResponseAnalyzer目前内置了以下事件的解析：
1. ParseSingleModeCheckEventResponse：事件显示及透视
2. ParseTrainedCharaLoadResponse：进入殿堂马列表时自动计算并显示萝卜马的胜鞍加成
3. ParseFriendSearchResponse：查看好友信息时显示其种马胜鞍加成及Follower数（最大1000）
4. ParseTeamStadiumOpponentListResponse：显示竞技场对手所有马的属性
5. ParsePracticeRaceRaceStartResponse：保存练习赛的相关信息到```%localappdata%/UmamusumeResponseAnalyzer/races```目录下
6. ParseRoomMatchRaceStartResponse：保存房间比赛的相关信息到```%localappdata%/UmamusumeResponseAnalyzer/races```目录下
可根据需求选择开启（然而实际上，禁用功能并不会带来性能或安全上的提升）

# 其他
UmamusumeResponseAnalyzer目前内置了以下其他功能：
## DMM
### 启动umamusume而无需启动DMM Game Player
1. 如需启用此功能，首先需要完成[前置](https://github.com/EtherealAO/UmamusumeResponseAnalyzer/wiki/%E5%AE%89%E8%A3%85-Installation#%E5%89%8D%E7%BD%AE-prerequisite)的第三项要求
2. 配置好HTTPS Proxy后启用，并正常启动DMM Game Player及umamusume，在HTTPS Proxy中找到Path类似`https://apidgp-gameplayer.games.dmm.com/v5/launch/cl`的请求
3. 在```%localappdata%/UmamusumeResponseAnalyzer/```目录下创建名为`.token`的文件并用任意文本编辑器打开，填入如下内容：
```
login_session_id=
login_secure_id=
mac_address=
hdd_serial=
motherboard=
user_os=
```
4. 在请求的Headers中找到Cookies `login_session_id`、`login_secure_id`，并将对应的值填入
5. 在请求的Payload中找到其余四项，将对应的值填入
6. 如果umamusume没有安装在默认的位置，则需要新增一行 `umamusume_file_path=实际安装的位置`，如`umamusume_file_path=F:\DMM\Umamusume\umamusume.exe`
7. 完成设置后保存.token，启动UmamusumeResponseAnalyzer时则会检测umamusume是否已经运行，若存在则直接启动，否则会先启动umamusume
8. login_session_id及login_secure_id极其重要，且在下一次登录DMM Game Player之前一直有效，请勿泄露