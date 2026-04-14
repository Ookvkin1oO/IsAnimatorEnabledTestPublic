简介
    - 这是一个测试用途的 vrchat unity 项目。测试 IsAnimatorEnabled、IsOnFriendsList
    能否实现“在开启菜单bool开关后，非好友和尝试屏蔽动画控制器绕过的人，不显示avatar”

思路
    1. 在FX动画控制器添加“IsOnFriendsList”、“IsAnimatorEnabled”、“开关”、
    “IsLocal”，四个bool。

    2. 新建层1和层2。

    3. 第一层结构（主功能）
    无关键帧空动画      默认状态
          ↓            条件：IsOnFriendsList=0，开关=1，IsLocal=0。
    关闭网格关键帧动画  
          ↓            条件：开关=0
    开启网格关键帧动画
          ↓            无条件。退出时间0.5。
        退出
    
    4. 第二层结构（防绕过）
    无关键帧空动画      默认状态
          ↓            条件：IsOnFriendsList=0，开关=1，IsLocal=0，
                       IsAnimatorEnabled=0。
    关闭网格关键帧动画  
          ↓            条件：开关=0
    开启网格关键帧动画
          ↓            无条件。退出时间0.5。
        退出

实践结果
    1. 如果FX控制器是WDON。那么 第二层结构（防绕过） 完全无作用。
    2. 如果FX控制器是WDOFF。那么 第二层结构（防绕过） 是有效的。
    3. 如果对方不是好友。那么开启“开关”后关闭，模型不会重新显示，暂时原因未知。