- 个人收集的所有tas文件，可能会有遗漏或错误，欢迎补充和勘误
- 备注：由于Env_A的BMLP旧版本导致的计时器偏差bug，后续需要优化新的标准环境
### 格式
- 原版关常规: 模式+关卡_分数(如果是HS)_时间_帧率_作者1_作者2....tas
  - `HS06_5156_2.31.949_264_fluoresce.tas`
  - `SR01_1.14.457_264_onlyforyou.tas`
- 其他: 自定义项目名 项目特征 发布时间 by 作者.tas
  - `HS 210522 2.20.095 2025-10-12 by fluoresce.tas`
  - `相关资源`: 制作TAS会用到的地图文件，特殊参数NMO补丁等等，总之能够让玩家下载后就能简单使用。
  - 同时如果可以的话尽量附上播放环境
### 作者昵称
- 由于昵称更改，简写等等原因，以下每行的不同昵称都代表同一个作者
### 播放环境（仅 Official_Levels | 原版关常规）
- 为避免相同TAS文件在不同环境（即游戏目录）下不能正常播放，需要对每一个新tas做环境测试，表格中的播放环境为测试者可成功播放的环境。播放环境可在`TAS_Resources\TAS_Playback_Environment`中下载
#### 标准环境列表
- 文件md5哈希指令win powershell: `certutil -hashfile "C:\你的文件路径\文件名.bmodp" MD5`

| 环境列表 | BML版本 | Player版本 | Mod列表及版本(md5末4位) | 备注
| ------ | ------ | ------ | ------ | ------ |
| Env_A | BMLP 0.3.4 | 0.3.3.0 | TASSupport (0.3.0) (03e0) | Sounds, Textures, 3D Entities等均无改动 |
| Env_B | BML 0.3.40 | 2.0.0.1 | FramerateUnlocker (1.0.1) (41fc), Segment (1.2.7) (8a6f), TASSupport (0.3.40) (32e0)| Sounds, Textures, 3D Entities等均无改动，打不开游戏请设置简化16位数|

#### Official_Levels | 原版关常规 TAS文件播放环境
- 注意，这里的播放环境为在测试者电脑的该环境下可成功播放，不意味着只能在这个环境下播放成功，也不意味着这个环境一定能成功。
- 注意，由于BMLP老版本的计时器bug，本文统计的成绩时间可能和实际时间有0.01以内的差别。
- 部分tas文件会出现偶尔无法复现的情况，如果有问题可以多播放几次试试。

| TAS文件(省略后缀) | 播放环境 | 备注 | 
| ------ | ------ | ------ |
| HS01_4736_1.32.258_240_onlyforyou | Env_A | |
| HS01_4738_1.31.317_240_onlyforyou | Env_A | |
| HS01_4740_1.30.344_264_口语大赛_onlyforyou | Env_A | |
| HS01_4741_1.29.696_264_onlyforyou | Env_A | |
| HS01_4742_1.29.341_264_wertyuilife_CirnoNya | Env_A | |
| HS02_5874_2.02.751_240_onlyforyou | Env_A | |
| HS02_5885_1.57.481_264_0x386 | Env_A | |
| HS03_4906_1.56.934_240_onlyforyou | Env_A | |
| HS04_6925_2.27.295_264_0x386 | Env_A | |
| HS05_5046_2.26.749_240_onlyforyou | Env_A | |
| HS06_5156_2.31.949_264_fluoresce | Env_A | |
| HS07_5008_2.35.802_264_onlyforyou | Env_A | |
| HS08_5721_3.09.448_264_onlyforyou | Env_A | |
| HS09_6170_2.04.662_240_onlyforyou | Env_B + Env_HS09_6170_2.04.662_240_onlyforyou.zip | 将前者mods文件夹删除，将后者解压覆盖前者内容即可 |
| HS10_5523_2.48.443_264_onlyforyou | Env_A | |
| HS11_6040_2.59.745_264_0x386 | Env_A | |
| HS12_9670_4.24.849_240_onlyforyou | Env_A | |
| HS13_8484_4.17.833_240_onlyforyou | 环境丢失 | Env_A和Env_A皆有可能成功一次，概率很低。主要在13-3沙袋和13-4开头位置失败 |
| SR01_1.14.457_264_onlyforyou | Env_A | |
| SR01_1.15.797_240_onlyforyou | Env_A | |
| SR01_1.16.726_240_Gamepiaynmo | Env_A | |
| SR02_1.28.992_264_0x386 | Env_A | |
| SR02_1.33.070_240_Entity303  | Env_A | |
| SR03_1.36.884_264_口语大赛 | Env_A | |
| SR03_1.46.066_240_Entity303 | Env_A + 进游戏后第二次播放 | |
| SR03_1.50.730_264_0x386 | Env_A | |
| SR04_2.04.431_264_fluoresce | Env_A | |
| SR05_2.10.850_264_口语大赛 | Env_A | |
| SR06_1.29.838_264_plAer-2_口语大赛 | Env_A | |
| SR06_1.36.163_132_口语大赛_fluoresce | Env_A | |
| SR06_1.36.602_132_fluoresce | Env_A | |
| SR07_2.05.840_264_0x386_口语大赛 | Env_A | |
| SR08_1.59.626_264_0x386 | Env_B | |
| SR09_1.29.321_264_0x386 | 环境丢失 | 在Env_A下，稳定在9-4跨空档位置失败 |
| SR10_2.24.432_264_fluoresce | Env_A | |
| SR11_2.00.382_132_fluoresce_0x386 | Env_A | |
| SR12_2.12.823_240_Entity303 | Env_A | |

