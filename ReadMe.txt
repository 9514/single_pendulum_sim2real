物料：
1 N20减速比为10的小电机  https://item.taobao.com/item.htm?id=531565940712&mi_id=0000YPszzseZ-PwVWlMuk_ApSvGLlFZvF33l4_ztz44iCaw&spm=tbpc.boughtlist.suborder_itemtitle.1.3ebb2e8dWE5FEc
2 打印机,没有就嘉立创打印
3 面包版 
4 电机驱动DRV8833一个 该驱动可以驱动两路电机 但是没有PWM功能
5 12V电源，5V电源

步骤:
	打印部件，记录耗材质量，杆长也要记录后面系统辨识用
	把装配体导出为urdf格式，然后用mujoco转化为xml文件后，写入环境
	用环境交互功能和相同激励比较实际和环境响应，用于系统辨识
	然后固定辨识参数，加入ppo算法和域随机化 训练策略
	部署策略，串口调试
	
sysid_code是系统辨识代码
up_control上位机代码，下位机控制代码是low_control，通信是串口，波特率是115200
train是训练策略的代码，我这里用的是torch原生代码推理，建议优化为静态图格式进行快速推理

train后导出pt文件
up_control会加载参数
先烧录好low_control代码到下位机控制器
然后启动上位机
这样上位机就会发送指令带下位机
	