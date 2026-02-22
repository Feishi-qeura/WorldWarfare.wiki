# WorldWarface DEMO Development 第1期

## _当前开发计划（2026/2/22 - 2026/3/20实现DEMO）_
## 1. DEMO核心循环
<img width="1784" height="870" alt="New Flowchart" src="https://github.com/user-attachments/assets/24acf014-024d-4cbc-a614-2dc95cf3abda" />

***
## 2.  功能列表
### 战场系统
> * 测试地图 25.6km²
> * 定义可建造地块（使用instancestaticmeshcomponent）
> * 敌人沿着道路路线进攻

### 建造系统
> * 自由旋转建造
> * 占地检测
> * 建筑消耗资源
> * 建造预览模型

### 防御单位
| 建筑单位 | 定位 | 攻击间隔 | 攻击距离 | 攻击伤害 | 特性 |
| :----: | :----: | :----: | :----: | :----: | :----: |
| <img width="150" height="150" alt="1" src="https://github.com/user-attachments/assets/ce29b2d0-1ac2-4cb4-8826-5abaf49be2b8" />| | | | | |
| 机枪塔 | 压制步兵 | 持续10s，装弹5s | 550 | 100 | 扇形攻击范围，在雷达塔检测范围内为圆形攻击范围 |
| <img width="150" height="150" alt="1" src="https://github.com/user-attachments/assets/ce29b2d0-1ac2-4cb4-8826-5abaf49be2b8" />| | | | | |
| 导弹塔 | 压制坦克，装甲 | 每10s一轮，每轮5枚 | 3000 | 1700 | 攻击不到500码范围内，不在导弹100码范围内，对装甲杀伤锐减至30% ，优先锁定坦克和装甲 |
| <img width="150" height="150" alt="1" src="https://github.com/user-attachments/assets/ce29b2d0-1ac2-4cb4-8826-5abaf49be2b8" />| | | | | |
| 雷达站 | 提供索敌范围，检测敌人 | ---- | 1500 | --- | 增加玩家相机移动区域，可以检测空降兵，提供远距离敌人坐标，提升机枪塔检测范围 |

### 敌人系统
### 所有敌人类型沿着道路进行进行寻路
| 敌人类型 | 攻击间隔 | 攻击距离 | 攻击伤害 | 特性 |
| :----: |  :----: | :----: | :----: | :----: |
| <img width="150" height="150" alt="1" src="https://github.com/user-attachments/assets/ce29b2d0-1ac2-4cb4-8826-5abaf49be2b8" />| | | | |
| 步兵 | 持续5s，装弹3s | 250 | 80 |  |
| <img width="150" height="150" alt="1" src="https://github.com/user-attachments/assets/ce29b2d0-1ac2-4cb4-8826-5abaf49be2b8" />| | | | |
| 坦贝 | 每3s-5s一轮，每轮1枚 | 525-1000 | 2000 | 炮弹100码范围内，对装甲杀伤锐减至50%，即使到了能攻击的距离，也会一边攻击一边移动到精准度最佳距离，精准度跟攻击距离挂钩，攻击距离越小，精准度越高 |
| <img width="150" height="150" alt="1" src="https://github.com/user-attachments/assets/ce29b2d0-1ac2-4cb4-8826-5abaf49be2b8" />| | | | |
| 空降兵 | 持续5s，装弹3s | 250 | 120 | 空降到玩家阵地内，进行突击 |

### 战斗系统
> * 导弹弹道
> * 命中检测
> * 简单AOE爆炸范围检测
> * 攻击间隔
> * 目标锁定逻辑

### 资源系统（留下扩展的方法）
## 目前只有一个资源 军用补给，来源击杀敌人，用途建造建筑

### 胜利条件
* 守住10波次敌人
* 指挥中心被摧毁，游戏结束