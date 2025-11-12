# 学习类人行走

<p align="center">
  <a href="https://www.youtube.com/watch?v=ZgfNzGAkk2Q"><img src="https://github.com/user-attachments/assets/5211cdcd-2267-497b-bd66-ac833703a134" alt="humanoid-walk" style="width:1000px"/></a>
</p>

本代码对应以下论文：
- [**基于深度强化学习的类人在柔顺和不平地形上的稳健行走**](https://ieeexplore.ieee.org/abstract/document/10769793)  
[Rohan P. Singh](https://rohanpsingh.github.io)、[Mitsuharu Morisawa](https://unit.aist.go.jp/jrl-22022/en/members/member-morisawa.html)、[Mehdi Benallegue](https://unit.aist.go.jp/jrl-22022/en/members/member-benalleguem.html)、[Zhaoming Xie](https://zhaomingxie.github.io/)、[Fumio Kanehiro](https://unit.aist.go.jp/jrl-22022/en/members/member-kanehiro.html)

- [**基于电流反馈的类人双足行走学习**](https://arxiv.org/pdf/2303.03724.pdf)  
[Rohan P. Singh](https://rohanpsingh.github.io)、[Zhaoming Xie](https://zhaomingxie.github.io/)、[Pierre Gergondet](https://unit.aist.go.jp/jrl-22022/en/members/member-gergondet.html)、[Fumio Kanehiro](https://unit.aist.go.jp/jrl-22022/en/members/member-kanehiro.html)

- [**基于规划步伐的类人机器人双足行走学习**](https://arxiv.org/pdf/2207.12644.pdf)  
[Rohan P. Singh](https://rohanpsingh.github.io)、[Mehdi Benallegue](https://unit.aist.go.jp/jrl-22022/en/members/member-benalleguem.html)、[Mitsuharu Morisawa](https://unit.aist.go.jp/jrl-22022/en/members/member-morisawa.html)、[Rafael Cisneros](https://unit.aist.go.jp/jrl-22022/en/members/member-cisneros.html)、[Fumio Kanehiro](https://unit.aist.go.jp/jrl-22022/en/members/member-kanehiro.html)

## 代码结构
本仓库结构简要说明，便于添加自己的机器人：
```
LearningHumanoidWalking/
├── envs/                <-- 动作与观测空间、PD增益、仿真步长、控制降采样、初始化等
├── tasks/               <-- 奖励函数、终止条件等
├── rl/                  <-- PPO算法、actor/critic网络、观测归一化等
├── models/              <-- MuJoCo模型文件：XML/网格/贴图
└── scripts/             <-- 工具脚本等
```

## 依赖要求
- Python 版本：3.12.4
- pip 安装：
  - mujoco==3.2.2
  - ray==2.40.0
  - pytorch=2.5.1
  - intel-openmp
  - [mujoco-python-viewer](https://github.com/rohanpsingh/mujoco-python-viewer)
  - transforms3d
  - scipy

## 用法

支持的环境名称：

| 任务描述           | 环境名称         |
| ----------- | ----------- |
| 基础站立任务       | 'h1'        |
| 基础行走任务       | 'jvrc_walk' |
| 踏步任务（使用步伐）| 'jvrc_step' |

#### **训练方法：**

```
$ python run_experiment.py train --logdir <实验目录路径> --num_procs <CPU进程数> --env <环境名称>
```

#### **评估方法：**

```
$ python run_experiment.py eval --logdir <actor模型路径>
```

或者，可以为每个环境编写专用的 rollout 脚本。
例如，`debug_stepper.py` 可用于 `jvrc_step` 环境。
```
$ PYTHONPATH=.:$PYTHONPATH python scripts/debug_stepper.py --path <实验目录路径>
```

#### **预期效果：**

*爬楼梯：*
![climb_up](https://user-images.githubusercontent.com/16384313/180697513-25796b1a-87e0-4ab2-9e5f-d86c58ebea36.gif)

*下楼梯：*
![climb_down](https://user-images.githubusercontent.com/16384313/180697788-d1a2eec0-0d3d-451a-95e0-9f0e60191c34.gif)

*曲线行走：*
![curve](https://user-images.githubusercontent.com/16384313/180697266-7b44beb3-38bf-4494-b568-963919dc1106.gif)

## 引用
如果本项目对您的研究有帮助，请引用以下论文：

全向行走：
```
@inproceedings{singh2024robust,
  title={Robust Humanoid Walking on Compliant and Uneven Terrain with Deep Reinforcement Learning},
  author={Singh, Rohan P and Morisawa, Mitsuharu and Benallegue, Mehdi and Xie, Zhaoming and Kanehiro, Fumio},
  booktitle={2024 IEEE-RAS 23rd International Conference on Humanoid Robots (Humanoids)},
  pages={497--504},
  year={2024},
  organization={IEEE}
}
```

模拟“反电动势”效应及其他随机化：
```
@article{xie2023learning,
  title={Learning bipedal walking for humanoids with current feedback},
  author={Singh, Rohan Pratap and Xie, Zhaoming and Gergondet, Pierre and Kanehiro, Fumio},
  journal={IEEE Access},
  volume={11},
  pages={82013--82023},
  year={2023},
  publisher={IEEE}
}
```

步伐行走：
```
@inproceedings{singh2022learning,
  title={Learning Bipedal Walking On Planned Footsteps For Humanoid Robots},
  author={Singh, Rohan P and Benallegue, Mehdi and Morisawa, Mitsuharu and Cisneros, Rafael and Kanehiro, Fumio},
  booktitle={2022 IEEE-RAS 21st International Conference on Humanoid Robots (Humanoids)},
  pages={686--693},
  year={2022},
  organization={IEEE}
}
```

### 致谢
本仓库代码大量参考了 [apex](https://github.com/osudrl/apex)。时钟奖励项等思想最早由 OSU DRL 团队在 Cassie 机器人上提出，建议同时引用 Jonah Siekmann、Helei Duan、Jeremy Dao 等人的相关工作。