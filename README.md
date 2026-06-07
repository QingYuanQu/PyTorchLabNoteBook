# PyTorch Lab Notebook - PyTorch 深度学习实训笔记

## 📖 项目简介

一套系统化的 PyTorch 实训教程，通过 Jupyter Notebook 从基础张量操作到高级分布式计算，循序渐进讲解 PyTorch 核心概念。

---

## 📚 课程目录

### 🔰 基础篇

#### 1. [张量属性与创建](1-PyTorch-Tensor属性与创建.ipynb)
- 张量属性：`shape`, `dtype`, `device`, `ndim`, `numel()`
- 创建方法：从列表/NumPy、形状规则、随机生成、特殊结构
- 类型转换：`to()`, `cpu()`, `cuda()`, `item()`, `numpy()`

#### 2. [张量基础运算](2-1-PyTorch-Tensor-基础运算.ipynb)
- 标量运算与广播机制
- 元素级运算：算术、比较、条件（`torch.where`）
- 矩阵乘法：`matmul()`, `@`, `mm()`, `dot()`
- 实战：线性回归、数据标准化

#### 3. [张量查询修改](2-2-PyTorch-Tensor-查询修改.ipynb)
- 基本索引：正向/负向、切片、省略号
- 数组索引（Fancy Index）
- 布尔索引与条件筛选
- 视图 vs 副本（内存连续性）

#### 4. [张量存储与步长](2-3-PyTorch-Tensor-张量存储步长与连续.ipynb)
- 底层一维数组存储
- 步长（Stride）机制与内存偏移计算
- 连续性判断：`is_contiguous()`
- 破坏连续性的操作：转置、切片等

#### 5. [张量形状操作](2-4-PyTorch-Tensor-形状.ipynb)
- 展平：`ravel()`, `flatten()`
- 重塑：`view()`, `reshape()`
- 分割与拼接：`split()`, `chunk()`, `cat()`, `stack()`
- 维度重排：`transpose()`, `permute()`
- 维度增减：`squeeze()`, `unsqueeze()`

#### 6. [梯度与 Detach](3-1-PyTorch-Tensor与Detach.ipynb)
- 梯度属性：`requires_grad`, `grad`, `grad_fn`, `is_leaf`
- 反向传播：`backward()`
- 梯度累积与清零
- 脱离计算图：`detach()`

---

### ⚡ 进阶篇

#### 7. [函数式与模块化编程](4-1-PyTorch-Functional-Module-DistributedPyTorch.ipynb)
- Function 自定义操作
- Module 模块构建
- 分布式 PyTorch 基础

#### 8. [分布式计算](5-1-PyTorch-Torch分布式计算.ipynb)
- 进程组初始化：`init_process_group()`
- 多进程启动：`torch.multiprocessing.spawn()`
- 通信原语：
  - `reduce()` / `all_reduce()` - 归约操作
  - `gather()` / `all_gather()` - 数据收集
  - `broadcast()` - 广播
- 实战：分布式线性回归训练

---

### 🧠 LLM 专题

位于 `llm/` 目录：
- 激活函数可视化
- 优化器动量法
- Transformer 位置编码（RoPE、Sinusoidal）
- Tokenizers 库入门
- MiniMind 模型实现

---

## 🚀 快速开始

### 环境要求
```
bash
Python >= 3.8
PyTorch >= 1.9.0
Jupyter Notebook
```
### 安装依赖
```
bash
pip install torch torchvision torchaudio
pip install jupyter notebook
```
### 运行教程
```
bash
jupyter notebook
```
然后在浏览器中打开对应的 `.ipynb` 文件即可。

---

## 📝 学习建议

1. **按顺序学习**：从张量基础 → 运算 → 形状 → 梯度 → 分布式
2. **动手实践**：每个 Notebook 都有 TODO 练习，务必完成
3. **理解底层**：重点关注步长、连续性、视图/副本等概念
4. **结合文档**：遇到不懂的 API 查阅 [PyTorch 官方文档](https://pytorch.org/docs/)

---

## 📌 核心知识点速查

| 主题 | 关键 API |
|------|---------|
| 创建张量 | `torch.tensor()`, `torch.zeros()`, `torch.randn()` |
| 形状操作 | `view()`, `reshape()`, `transpose()`, `cat()` |
| 索引查询 | 切片、布尔索引、`torch.where()` |
| 矩阵运算 | `@`, `torch.matmul()`, `torch.mm()` |
| 自动求导 | `requires_grad=True`, `backward()`, `detach()` |
| 分布式 | `init_process_group()`, `all_reduce()`, `spawn()` |

---

## 📄 许可证

本项目仅供学习交流使用。

---

**Happy Coding! 🎉**
