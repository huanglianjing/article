# 1. 简介

Faiss 全称 Facebook AI Similarity Search，是 Facebook 于 2017 年开源的向量检索库，用于解决高维稠密向量的高效相似性搜索和聚类问题。它由 C++ 编写，提供完整的 Python 接口，并支持 GPU 加速，是目前使用最广泛的向量检索库之一。

它是一个库，而不是数据库，需要在自己的程序里引用和调用它。

源码地址：https://github.com/facebookresearch/faiss

Faiss 支持稠密向量（Dense Vector），支持多种索引算法、距离度量。

应用场景：

* LLM 知识库问答；
* 图像检索：通过图片提取特征向量，进行相似图片检索；
* 语义搜索：通过 NLP 模型将文本转换为向量，在 Faiss 检索语义相似的句子或文档；
* 人脸识别和聚类：比对提取的人脸特征，进行相似人脸的聚类；

不足之处：

* 将索引结构和向量数据完全加载到内存，数据量较大时会消耗大量内存；
* 不支持删除单个向量；

# 2. 概念

Faiss 支持多种索引结构：

* Flat Index（扁平索引）：如 IndexIVFFlat 和 IndexFlatIP，执行暴力搜索，计算查询向量和每个向量的精确距离，精度最高，但速度最慢，适用于小规模数据集；
* IVF Index（倒排文件索引）：如 IndexIVFFlat，先通过 k-means 聚类将向量划分到多个单元中，搜索时在最近 nprobe 个单元内进行精细搜索，极大减少了计算量；
* PQ Index（乘积量化索引）：如 IndexPQ 和 IndexIVFPQ，将高维向量切分为多个子向量分别进行量化编码，压缩向量的占用空间，适合超大规模数据集和内存受限场景，精度会有一定的损失；
* HNSW Index（分层索引）：如 IndexHNSWFlat，基于图算法，构建多层网络结构实现快速近邻搜索，查询速度快精度高，但构建索引慢且内存占用较大；

Faiss 可以对它们自由组合使用：

| 组合                      | 含义                                          |
| ------------------------- | --------------------------------------------- |
| `IVF + Flat`              | 倒排加原始向量，精度高                        |
| `IVF + PQ`                | 倒排加乘积量化，适合亿级数据、内存有限的场景  |
| `OPQ + IVF + PQ`          | 先旋转，再倒排和量化，精度更好                |
| `IVF(HNSW 粗量化器) + PQ` | 用 HNSW 加速查找簇中心，适合 nlist 很大的情况 |
| `PCA + IVF + ...`         | 先降维，再建索引                              |

Faiss 支持多种相似度度量：

* L2距离（欧式距离）
* 内积
* 余弦相似度
* L1距离（曼哈顿距离）

# 3. 使用

安装

```bash
# CPU 版本
pip install faiss-cpu

# GPU 版本（推荐使用 conda 安装官方构建）
conda install -c pytorch -c nvidia faiss-gpu
```

暴力搜索

```python
import numpy as np
import faiss

d = 128          # 向量维度
nb = 100_000     # 数据库向量数
nq = 10          # 查询向量数

np.random.seed(42)
xb = np.random.random((nb, d)).astype('float32')   # Faiss 要求输入为 float32
xq = np.random.random((nq, d)).astype('float32')

# 构建索引
index = faiss.IndexFlatL2(d)
print(index.is_trained)   # True，Flat 索引无需训练
index.add(xb)
print(index.ntotal)       # 100000

# 检索
k = 5
D, I = index.search(xq, k)
print(D[:3])   # 对应的平方 L2 距离
print(I[:3])   # 最近邻的 ID
```

余弦相似度检索

```python
xb_norm = xb.copy()
xq_norm = xq.copy()
faiss.normalize_L2(xb_norm)   # 原地归一化
faiss.normalize_L2(xq_norm)

index = faiss.IndexFlatIP(d)
index.add(xb_norm)
D, I = index.search(xq_norm, 5)  # D 即余弦相似度
```

IVF 索引

```python
nlist = 1024
quantizer = faiss.IndexFlatL2(d)                 # 粗量化器
index = faiss.IndexIVFFlat(quantizer, d, nlist, faiss.METRIC_L2)

assert not index.is_trained
index.train(xb)        # 用 K-Means 训练聚类中心
index.add(xb)

index.nprobe = 16      # 查询时探测 16 个簇
D, I = index.search(xq, 5)
```

IVFPQ 索引

```python
nlist = 1024
m = 16        # 子向量个数，d 必须能被 m 整除
nbits = 8     # 每个子向量的编码位数

quantizer = faiss.IndexFlatL2(d)
index = faiss.IndexIVFPQ(quantizer, d, nlist, m, nbits)
index.train(xb)
index.add(xb)
index.nprobe = 32
D, I = index.search(xq, 5)
```

HNSW 索引

```python
index = faiss.IndexHNSWFlat(d, 32)       # M = 32
index.hnsw.efConstruction = 200
index.add(xb)                            # 无需训练

index.hnsw.efSearch = 128
D, I = index.search(xq, 5)
```

