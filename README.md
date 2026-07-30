# LLMs in swarm intelligence (UAV swarm)

## 1. Multi-Step Reasoning LLM for UAV Swarm Path Planning in Cloud-Edge Networks

### 1.1 Brief Introduction

In this work, we propose a UAV swarm path planning framework based on LLM deep thinking fine-tuning under a cloud-edge collaborative architecture, used to guide UAVs in completing path planning tasks using local perception information.
In our framework, large LLMs (LLMs) are deployed on the cloud and receive all perception information from the UAV side to provide movement decisions for the current time step when communication is good. Small LLMs (SLMs) are deployed on the UAV side and make movement decisions using partial perception information when communication quality is poor (using less information to ensure inference quality). Since the UAV's perception range is fixed, cloud-based LLMs can utilize all perception information for more comprehensive reasoning and move a longer distance in a single step. The architecture is shown in Fig. 1.
![Fig. 1. LLM-Based UAV Swarm Path Planning Framework.](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/architecture/01.png?raw=true)**Fig. 1 LLM-Based UAV Swarm Path Planning Framework.**

### 1.2 Highlights

- A significant exploration of LLM-based swarm intelligence.
- Unlike previous methods, we do not use global information during training.
- We propose corresponding methods to address the lack of foresight caused by UAVs using only local perception information.
- We propose a continual online learning mechanism for LLMs.

### 1.3 Open Plan

The experimental data for this work has been uploaded to Hugging Face and will be made publicly available along with the code immediately upon paper acceptance.
![dataset](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/dataset/my_dataset.png?raw=true)

## 2.Experimental Results

**==The swarm intelligence path planning performance of our proposed method under different scene sizes (LLaMA 3.2-3B-4bit)==**

- Scene size: 20m × 20m
  ![20m](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/res/change_scene_size_res/size_20%C3%9720.gif?raw=true)
- Scene size: 40m × 40m
  ![40m](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/res/change_scene_size_res/size_40%C3%9740.gif?raw=true)
- Scene size: 60m × 60m
  ![60m](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/res/change_scene_size_res/size_60%C3%9760.gif?raw=true)
- Scene size: 80m × 80m
  ![80m](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/res/change_scene_size_res/size_80%C3%9780.gif?raw=true)
- Scene size: 100m × 100m
  ![100m](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/res/change_scene_size_res/size_100%C3%97100.gif?raw=true)
  **==Visual Comparison of different Methods==**
  ![08](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_methods/08.gif?raw=true)
  **==Training curve==**
  ![09](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_methods/09.png?raw=true)

### 2.1 The comparison of path planning performance of LLM models

#### 2.1.1 The comparison of path planning performance of different LLMs

![01](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/res/LLM_compare/01.png?raw=true)

#### 2.1.2 The comparison of path planning performance of different SLMs

![02](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/res/LLM_compare/02.png?raw=true)

### 2.2 The comparison of path planning performance of different methods

![03](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_methods/03.jpg?raw=true)

### 2.3 The performance comparison of different methods in dynamic scenarios (The evaluation of continual learning capability)

![04](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_methods/04.png?raw=true)

### 2.4 The performance of the proposed method in random scenes of different sizes

![05](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_scene_size/05.png?raw=true)

### 2.5 The comparison of local movement decision-making performance across different methods (The comparison of decision-making capacity)

![06](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_methods/06.png?raw=true)

### 2.6 Comparison of training and running time for different methods

> Those marked with an asterisk (\*) indicate the use of our proposed method to address the lack of foresight caused by local observations.

![07](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_methods/07.png?raw=true)

## 3.Additional Experiments

### 3.1 Proposed method vs A\* (Referred to as A\*-USPP in the paper)

proposed method（Dynamically adjust its own actions based on local observations and the behavior of other UAVs）![10](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_methods/10.gif?raw=true)

A\*-USPP（Requires pre-planned paths and cannot adjust in real-time）
![11](https://github.com/2230307855/LLMs-in-swarm-intelligence/blob/main/markdown_files/figure/different_methods/11.gif?raw=true)

### 3.2 Visualization of experimental results for different destinations

|       ![(0.5,0.5)](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_destinations/\(0.5%2C%200.5\).gif "(0.5,0.5)")Lower-left corner      | ![(0.5,19.5)](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_destinations/\(0.5%2C%2019.5\).gif "(0.5,19.5)")Upper-left corner | ![(19.5,0.5)](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_destinations/\(19.5%2C%200.5\).gif "(19.5,0.5)")Lower-right corner |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| ![(19.5,19.5)](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_destinations/\(19.5%2C%2019.5\).gif "(19.5,19.5)")**Upper-right corner** |   ![(9.5,9.5)](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_destinations/\(9.5%2C%209.5\).gif "(9.5,9.5)")**Central area**   |                                                                                             <br />                                                                                            |

#### 3.3 Scalability experiments with different numbers of UAVs

<br />

|     ![1帧无人机](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_UAV_nums/1%E6%9E%B6%E6%97%A0%E4%BA%BA%E6%9C%BA.gif "1帧无人机")1 UAVs     |     ![3帧无人机](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_UAV_nums/3%E6%9E%B6%E6%97%A0%E4%BA%BA%E6%9C%BA.gif "3帧无人机")3 UAVs     |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|   ![5帧无人机](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_UAV_nums/5%E6%9E%B6%E6%97%A0%E4%BA%BA%E6%9C%BA.gif "5帧无人机")**5 UAVs**   | ![10帧无人机](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_UAV_nums/10%E6%9E%B6%E6%97%A0%E4%BA%BA%E6%9C%BA.gif "10帧无人机")**10 UAVs** |
| ![20帧无人机](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_UAV_nums/20%E6%9E%B6%E6%97%A0%E4%BA%BA%E6%9C%BA.gif "20帧无人机")**20 UAVs** | ![30帧无人机](https://raw.githubusercontent.com/2230307855/LLMs-in-swarm-intelligence/main/markdown_files/figure/different_UAV_nums/30%E6%9E%B6%E6%97%A0%E4%BA%BA%E6%9C%BA.gif "30帧无人机")**30 UAVs** |

