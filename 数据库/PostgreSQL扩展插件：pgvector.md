# 1. 简介

pgvector 是一个开源的 PostgreSQL 扩展插件，用于在 PostgreSQL 中实现高效的向量存储和相似性搜索。

源码地址：https://github.com/pgvector/pgvector

它的优势在于与 PostgreSQL 生态的集成，从而支持 ACID 事务、表连接等原生特性。

pgvector 为 PostgreSQL 新增 vector 数据类型，支持单精度（vector）、半精度（halfvec）、二进制（bit）、稀疏向量（sparsevec）。

pgvector 内置多种距离度量，包括 L2距离（欧式距离）、内积、余弦距离、L1距离（曼哈顿距离）、汉明距离、Jaccard 距离。

pgvector 的使用场景有：

* RAG（检索增强生成）：为大语言模型（LLM）从知识库中快速检索与问题最相关的文档片段；
* 推荐系统：计算用户向量和内容向量之间的相似度，进行个性化推荐；
* 语义搜索：基于语义搜索相似关键字；
* 图片检索：通过向量化表示文字、图片，支持以图搜图或以文搜图；
* 相似性匹配：识别重复或相似的内容，如新闻去重、抄袭检测；

相比 Faiss 的优势：

* 基于 PostgreSQL 生态，无须加载全部向量到内存中；
* 支持向量的删除；

# 2. 使用

下载源码并安装。

```bash
git clone --branch v0.8.1 https://github.com/pgvector/pgvector.git
cd pgvector
make
make install
```

启用扩展插件。

```postgresql
CREATE EXTENSION IF NOT EXISTS vector;
```

查看插件是否安装成功。

```postgresql
SELECT * FROM pg_available_extention;
SELECT * FROM pg_extension WHERE extname = 'vector';
```

创建一个表，其中 embedding 字段类型为 vector(3)，表示 3 维向量。

```postgresql
CREATE TABLE items (
  id bigserial PRIMARY KEY,
  embedding vector(3)
);
```

插入数据：

```postgresql
INSERT INTO items (embedding) VALUES ('[1,2,3]'), ('[4,5,6]');
```

更新数据：

```postgresql
UPDATE items SET embedding = '[1,2,3]' WHERE id = 1;
```

删除数据：

```postgresql
DELETE FROM items WHERE id = 1;
```

查询数据，计算使用向量距离：

```postgresql
SELECT * FROM items ORDER BY embedding <-> '[3,1,2]' LIMIT 5;
SELECT * FROM items WHERE embedding <-> '[3,1,2]' < 5;
```

pgvector 支持的向量距离运算符：

* <->：L2距离
* <#>：内积
* <=>：余弦距离
* <+>：L1距离
* <~>：汉明距离
* <%>：Jaccard 距离

计算平均向量：

```postgresql
SELECT AVG(embedding) FROM items;
```

# 3. 索引

默认情况下，pgvector 精确计算最近邻搜索，提供 100% 的召回率，但复杂度是 O(N)。

对于允许数据出现少量不准确，但对性能有要求的业务场景，可以添加 ANN 索引来使用近似的最近邻搜索，牺牲少量召回率来换取查询速度的数量级提升，添加索引后查询结果会有所不同。

以下介绍了 HNSW 和 IVFFlat 两种索引。

## 3.1 HNSW

HNSW 索引基于分层图结构。最底层(第 0 层)包含所有节点,每个节点和若干近邻相连，越往上层节点越稀疏,类似"跳表"中的高速通道，查询时从顶层入口点开始贪心搜索，逐层下降，在底层做精细搜索。

它的查询性能和召回率非常出色，但构建索引速度较慢，且占用内存更多。

可以在空表上创建索引，不需要训练数据。

创建 L2 距离索引：

```postgresql
CREATE INDEX ON items USING hnsw (embedding vector_l2_ops);
```

可以在创建索引时指定参数，`m` 表示每层的最大连接数，默认值 16，越大召回率越高但构建越慢，`ef_construction` 表示构建图的动态候选列表大小，默认值 64，越大索引质量越高但构建越慢。

```postgresql
CREATE INDEX ON items USING hnsw (embedding vector_l2_ops)
WITH (m = 16, ef_construction = 64);
```

查询时可以指定参数 `ef_search` 表示查询候选列表大小，决定一次索引扫描最多返回多少行。

```postgresql
BEGIN;
-- 只对当前事务生效
SET LOCAL hnsw.ef_search = 200;
SELECT ... ORDER BY embedding <=> '[...]' LIMIT 100;
COMMIT;
```

## 3.2 IVFFlat

IVFFlat 索引通过聚类机制将向量划分到多个聚类。对已有数据做 k-means 聚类,得到 `lists` 个聚类中心，每个向量归入距离最近的中心所在的列表，查询时先找到距离查询向量最近的 `probes` 个中心,只在这些桶里精确计算。

它的构建速度更快，内存占用更小，但查询性能与召回率的权衡通常不如 HNSW。

必须在表中已有数据后再创建索引，且初始数据的代表性会影响后续的查询表现，数据变化大时需要进行重建。

创建 L2 距离索引：

```postgresql
CREATE INDEX ON items USING ivfflat (embedding vector_l2_ops)
WITH (lists = 100);
```

参数 `list` 建议在小于 100 万数据量时设置为行数 / 1000，在大于 100 万时设置为行数的平方根。

查询时可以指定参数 `probes` 表示查询最近多少个聚类中心，默认值 1，推荐使用行数的平方根。

```postgresql
BEGIN;
-- 只对当前事务生效
SET ivfflat.probes = 32;
SELECT ... ORDER BY embedding <=> '[...]' LIMIT 100;
COMMIT;
```

