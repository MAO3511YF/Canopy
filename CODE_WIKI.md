# SomaData Code Wiki

## 1. 项目概述

### 1.1 项目简介

**SomaData** 是 SomaLogic, Inc. 开发的 Python 数据输入/输出库，专门用于加载和处理 SomaLogic 的结构化文本数据文件格式 `*.adat`。该库提供了完整的数据读取、处理、分析和导出功能，是生物信息学和蛋白质组学研究中的重要工具。

**项目定位**：
- **领域**：生物信息学、蛋白质组学
- **核心功能**：ADAT 文件格式的读写和数据处理
- **设计理念**：基于 pandas DataFrame 扩展，提供用户友好的 API

### 1.2 技术栈

| 技术 | 版本要求 | 用途 |
|------|----------|------|
| Python | >= 3.9 | 编程语言 |
| pandas | >= 1.1.2 | 数据结构基础 |
| numpy | >= 1.19 | 数值计算 |
| openpyxl | >= 3.0 | Excel 文件读取 |

### 1.3 项目状态

- **版本**：1.2.6
- **开发状态**：Production/Stable（稳定生产版本）
- **许可证**：MIT License

---

## 2. 项目整体架构

### 2.1 目录结构

```
somadata/
├── __init__.py              # 包入口，导出核心类和函数
├── adat.py                  # 核心 Adat 类定义
├── annotations.py           # Annotations 类定义
├── errors.py                # 基础异常类定义
├── base/                    # 基础工具类
│   ├── __init__.py
│   ├── adat_meta_helpers.py # 元数据操作辅助类
│   └── adat_math_helpers.py # 数学计算辅助类
├── io/                      # 输入输出模块
│   ├── __init__.py
│   ├── adat/                # ADAT 文件读写
│   │   ├── __init__.py
│   │   ├── file.py          # ADAT 文件读写实现
│   │   └── errors.py        # IO 异常类
│   └── annotations/         # 注释文件读写
│       ├── __init__.py
│       ├── file.py          # 注释文件读取实现
│       └── errors.py        # 注释异常类
├── tools/                   # 工具函数模块
│   ├── __init__.py
│   ├── adat_concatenation.py          # ADAT 合并主函数
│   ├── adat_concatenation_utils.py    # 合并工具函数
│   ├── errors.py                      # 工具异常类
│   ├── math.py                        # 数学工具函数
│   └── pandas.py                      # pandas 辅助函数
└── data/                    # 内置数据
    ├── __init__.py
    ├── example_data.py      # 示例数据加载
    ├── example_data.adat    # 示例 ADAT 文件
    ├── lift.py              # 版本升级数据处理
    └── lift.zip             # 版本升级参考数据
```

### 2.2 模块依赖关系

```
┌─────────────────────────────────────────────────────────────┐
│                     用户接口层                               │
│  somadata.__init__.py                                       │
│  (导出 Adat, Annotations, read_adat, read_annotations, etc.)│
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                     核心类层                                 │
│  Adat (adat.py) ────────────────────────────────────────────┤
│    ├── AdatMetaHelpers (base/adat_meta_helpers.py)          │
│    ├── AdatMathHelpers (base/adat_math_helpers.py)          │
│    └── AdatNormalization (cnorm, 可选)                      │
│                                                             │
│  Annotations (annotations.py) ──────────────────────────────┤
│    └── LiftData (data/lift.py)                              │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                     IO层                                    │
│  io/adat/file.py ──── read_adat, write_adat, parse_file    │
│  io/annotations/file.py ──── read_annotations              │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                     工具层                                   │
│  tools/adat_concatenation.py ──── concatenate_adats         │
│  tools/adat_concatenation_utils.py ──── 合并辅助函数         │
│  tools/math.py ──── jround                                  │
│  tools/pandas.py ──── get_pd_axis                           │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 数据流架构

```
ADAT 文件 ──► parse_file() ──► 组件数据 ──► Adat.from_features() ──► Adat 对象
    │                                      (rfu_matrix, row_meta, col_meta, header_meta)
    │
    └───────────────────────────────────────────────────────────────────────┐
                                                                            │
Adat 对象 ──► to_adat() ──► write_adat() ──► ADAT 文件                      │
    │                                                                       │
    ├─► pick_on_meta() / exclude_on_meta() ──► 数据筛选                      │
    ├─► insert_meta() / replace_meta() ──► 元数据操作                       │
    ├─► cv_decomp() / e_lod_by_reagent() ──► 统计分析                       │
    ├─► lift() ──► LiftData ──► 版本升级                                    │
    └─► concatenate_adats() / smart_adat_concatenation() ──► 数据合并        │
                                                                            │
Excel 注释文件 ──► read_annotations() ──► Annotations 对象                   │
                                              │                            │
                                              └─► update_adat_column_meta() ┘
```

---

## 3. 核心模块文档

### 3.1 Adat 类 (`somadata/adat.py`)

**定义位置**：[adat.py](file:///workspace/somadata/adat.py)

**类继承结构**：
```
Adat(AdatMetaHelpers, AdatMathHelpers, pd.DataFrame, AdatNormalization)
```

**核心属性**：

| 属性名 | 类型 | 描述 |
|--------|------|------|
| `header_metadata` | Dict[str, str] | ADAT 文件的头部元数据，存储在 `_metadata` 中 |

**核心方法**：

#### `__init__(*args, **kwargs)`

构造函数，初始化 Adat 对象。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `header_metadata` | Dict[str, str] | None | 头部元数据字典 |

#### `_constructor` (property)

返回 Adat 类，用于 pandas DataFrame 操作后的对象重建。

#### `from_features(rfu_matrix, row_metadata, column_metadata, header_metadata)`

**类方法**，从组件数据创建 Adat 对象。

| 参数 | 类型 | 描述 |
|------|------|------|
| `rfu_matrix` | List[List[float]] | nSample x nSomamer 的 RFU 数据矩阵 |
| `row_metadata` | Dict[str, List[str]] | 行元数据字典 |
| `column_metadata` | Dict[str, List[str]] | 列元数据字典 |
| `header_metadata` | Dict[str, str] | 头部元数据字典 |

**返回**：`Adat` 对象

#### `to_file(path_or_buf, *args, **kwargs)`

**已废弃**，请使用 `to_adat()`。

#### `to_adat(path_or_buf, *args, **kwargs)`

将 Adat 对象写入 ADAT 格式文件。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `path_or_buf` | Union[str, TextIO] | - | 输出路径或文件对象 |
| `round_rfu` | bool | True | 是否将 RFU 值四舍五入到一位小数 |
| `convert_to_v3_seq_ids` | bool | False | 是否转换为 V3 风格的 SeqId |

---

### 3.2 Annotations 类 (`somadata/annotations.py`)

**定义位置**：[annotations.py](file:///workspace/somadata/annotations.py)

**类继承结构**：
```
Annotations(pd.DataFrame)
```

**核心属性**：

| 属性名 | 类型 | 描述 |
|--------|------|------|
| `supported_lifting_matrices` | set | 支持的升级矩阵类型 |
| `supported_lifting_signal_space` | set | 支持的升级信号空间 |

**核心方法**：

#### `__init__(*args, **kwargs)`

构造函数，初始化 Annotations 对象并更新支持的升级选项。

#### `_constructor` (property)

返回 Annotations 类。

#### `__setitem__(key, val)`

重写设置项方法，当设置的列名匹配升级列模式时更新支持的升级选项。

#### `__delitem__(key)`

重写删除项方法，当删除的列名匹配升级列模式时更新支持的升级选项。

#### `_update_supported_lifting_options()`

更新支持的升级选项集合，从列名中解析矩阵类型和信号空间。

#### `update_adat_column_meta(adat)`

更新 Adat 对象的列元数据以匹配注释对象。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adat` | Adat | 需要更新的 Adat 对象 |

**返回**：更新后的 `Adat` 对象

**更新的列元数据**：SomaId, Target, TargetFullName, UniProt, Type, Organism, EntrezGeneSymbol, EntrezGeneID

#### `supported_lifting_space_str()`

返回支持的升级空间的字符串表示。

**返回**：`str`

#### `lift_adat(adat, lift_to_version=None)`

**已废弃**，请使用 `Adat.lift()`。执行 ADAT 数据的版本升级。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `adat` | Adat | - | 需要升级的 Adat 对象 |
| `lift_to_version` | str | None | 目标版本 |

**返回**：升级后的 `Adat` 对象

---

## 4. 基础模块文档

### 4.1 AdatMetaHelpers (`somadata/base/adat_meta_helpers.py`)

**定义位置**：[adat_meta_helpers.py](file:///workspace/somadata/base/adat_meta_helpers.py)

**功能**：提供 Adat 对象的元数据操作辅助方法。

**核心方法**：

#### `_filter_on_meta(axis, name, values, include=True)`

**私有方法**，根据元数据值筛选行或列。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `axis` | int | - | 0 表示行，1 表示列 |
| `name` | str | - | 元数据列名 |
| `values` | Union[List, Set, Tuple] | - | 筛选值集合 |
| `include` | bool | True | True 表示包含，False 表示排除 |

**返回**：筛选后的 `Adat` 对象

#### `_filter_meta(axis, names, include)`

**私有方法**，筛选元数据列本身。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `names` | Union[List, Set, Tuple] | 要保留或排除的元数据列名 |
| `include` | bool | True 表示保留，False 表示排除 |

**返回**：筛选后的 `Adat` 对象

#### `_insert_meta(axis, name, values, replace)`

**私有方法**，插入或替换元数据列。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `name` | str | 元数据列名 |
| `values` | Union[List, Tuple] | 元数据值列表 |
| `replace` | bool | True 表示替换，False 表示插入 |

**返回**：更新后的 `Adat` 对象

#### `exclude_on_meta(axis, name, values)`

根据元数据值排除行或列。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `name` | str | 元数据列名 |
| `values` | Union[List, Set, Tuple] | 要排除的值集合 |

**返回**：排除后的 `Adat` 对象

**示例**：
```python
new_adat = adat.exclude_on_meta(axis=0, name='SampleType', values=['Calibrator'])
```

#### `pick_on_meta(axis, name, values)`

根据元数据值选择行或列。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `name` | str | 元数据列名 |
| `values` | Union[List, Set, Tuple] | 要选择的值集合 |

**返回**：选择后的 `Adat` 对象

**示例**：
```python
new_adat = adat.pick_on_meta(axis=1, name='Type', values=['Protein'])
```

#### `pick_meta(axis, names)`

保留指定的元数据列。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `names` | Union[List, Set, Tuple] | 要保留的元数据列名 |

**返回**：更新后的 `Adat` 对象

**示例**：
```python
new_adat = adat.pick_meta(axis=0, names=['PlateId', 'SampleId'])
```

#### `exclude_meta(axis, names)`

排除指定的元数据列。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `names` | Union[List, Set, Tuple] | 要排除的元数据列名 |

**返回**：更新后的 `Adat` 对象

**示例**：
```python
new_adat = adat.exclude_meta(axis=1, names=['CalReference'])
```

#### `insert_meta(axis, name, values)`

插入新的元数据列。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `name` | str | 新元数据列名 |
| `values` | Union[List, Tuple] | 元数据值列表 |

**返回**：更新后的 `Adat` 对象

**示例**：
```python
new_adat = adat.insert_meta(axis=0, name='Group', values=['A', 'B', 'A', 'B'])
```

#### `replace_meta(axis, name, values)`

替换现有元数据列的值。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `name` | str | 要替换的元数据列名 |
| `values` | Union[List, Tuple] | 新的元数据值列表 |

**返回**：更新后的 `Adat` 对象

**示例**：
```python
new_adat = adat.replace_meta(axis=0, name='SampleName', values=['S1', 'S2', 'S3'])
```

#### `insert_keyed_meta(axis, inserted_meta_name, key_meta_name, values_dict)`

根据键值对插入元数据列。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `inserted_meta_name` | str | 新元数据列名 |
| `key_meta_name` | str | 用于匹配的键元数据列名 |
| `values_dict` | Dict[str, str] | 键值对字典 |

**返回**：更新后的 `Adat` 对象

**示例**：
```python
new_adat = adat.insert_keyed_meta(
    axis=0, 
    inserted_meta_name='Group', 
    key_meta_name='SampleId', 
    values_dict={'1': 'A', '2': 'B'}
)
```

#### `replace_keyed_meta(axis, replaced_meta_name, values_dict, key_meta_name=None)`

根据键值对替换元数据列。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `axis` | int | - | 0 表示行，1 表示列 |
| `replaced_meta_name` | str | - | 要替换的元数据列名 |
| `values_dict` | Dict[str, str] | - | 键值对字典 |
| `key_meta_name` | str | None | 用于匹配的键元数据列名，默认为 replaced_meta_name |

**返回**：更新后的 `Adat` 对象

**示例**：
```python
new_adat = adat.replace_keyed_meta(
    axis=0, 
    replaced_meta_name='SampleName', 
    key_meta_name='SampleId', 
    values_dict={'1': 'Sample_A'}
)
```

#### `update_somamer_metadata_from_adat(adat)`

用另一个 Adat 对象的 somamer 元数据更新当前对象。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adat` | Adat | 提供元数据的源 Adat 对象 |

**返回**：更新后的 `Adat` 对象

**更新的列元数据**：SeqIdVersion, SomaId, TargetFullName, Target, UniProt, EntrezGeneID, EntrezGeneSymbol, Organism, Units, Type, Dilution

#### `reorder_on_metadata(axis, name, source_adat)`

根据另一个 Adat 对象的元数据顺序重新排列行或列。

| 参数 | 类型 | 描述 |
|------|------|------|
| `axis` | int | 0 表示行，1 表示列 |
| `name` | str | 用于排序的元数据列名 |
| `source_adat` | Adat | 提供排序顺序的源 Adat 对象 |

**返回**：重新排序后的 `Adat` 对象

**示例**：
```python
new_adat = adat.reorder_on_metadata(axis=1, name='SeqId', source_adat=other_adat)
```

---

### 4.2 AdatMathHelpers (`somadata/base/adat_math_helpers.py`)

**定义位置**：[adat_math_helpers.py](file:///workspace/somadata/base/adat_math_helpers.py)

**功能**：提供 Adat 对象的数学计算辅助方法。

**类属性**：

| 属性名 | 类型 | 值 | 描述 |
|--------|------|-----|------|
| `plex_to_version` | Dict | {'11K': 'v5.0', '7K': 'v4.1', '5K': 'v4.0'} | Plex 名称到版本号的映射 |

**核心方法**：

#### `calcELOD(x)`

**独立函数**，计算估计检测限 (eLOD)。

| 参数 | 类型 | 描述 |
|------|------|------|
| `x` | pd.Series | SomaScan buffer 测量值的 pandas Series |

**返回**：`float`，估计检测限值

**计算方法**：
```
eLOD = median(x) + 3.3 * (1.4826 * median_absolute_deviation)
```

#### `e_lod_by_reagent(self)`

计算每个试剂的估计检测限。

**返回**：`pd.Series`，索引为 SeqId，值为 eLOD

**实现逻辑**：
1. 筛选 SampleType 为 'Buffer' 的行
2. 将列名转换为 SeqId
3. 对每列应用 `calcELOD`

#### `_compute_intra_cv(adat, groupby)`

**静态方法**，计算组内变异系数 (CV)。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adat` | Adat | 输入 Adat 对象 |
| `groupby` | str | 分组列名 |

**返回**：`pd.DataFrame`，组内 CV 值

#### `_compute_inter_cv(adat, groupby)`

**静态方法**，计算组间变异系数 (CV)。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adat` | Adat | 输入 Adat 对象 |
| `groupby` | str | 分组列名 |

**返回**：`pd.DataFrame`，组间 CV 值

#### `cv_decomp(self, groupby=None, sample_type=None, sample_id=None)`

分解变异系数为组内和组间分量。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `groupby` | str | 'PlateId' | 分组列名 |
| `sample_type` | str | None | 按 SampleType 筛选 |
| `sample_id` | str | None | 按 SampleId 筛选 |

**返回**：`pd.DataFrame`，包含 Total、Intra、Inter 三个 CV 值

**示例**：
```python
cv_df = adat.cv_decomp(groupby='PlateId', sample_type='QC')
```

#### `lift(self, lift_to_version=None)`

执行 ADAT 数据从一个版本到另一个版本的升级。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `lift_to_version` | str | None | 目标版本（如 'v4.1', 'v5.0', '7K', '11K'） |

**返回**：升级后的 `Adat` 对象

**实现步骤**：
1. 验证数据已进行 ANML 归一化
2. 获取矩阵类型（Plasma/Serum）
3. 获取当前信号空间版本
4. 实例化 LiftData 对象获取缩放因子
5. 处理 SeqId 不匹配的情况
6. 应用缩放因子并更新头部元数据

**示例**：
```python
lifted_adat = adat.lift('v4.1')
```

---

## 5. IO 模块文档

### 5.1 ADAT 文件读写 (`somadata/io/adat/file.py`)

**定义位置**：[file.py](file:///workspace/somadata/io/adat/file.py)

**核心函数**：

#### `parse_file(f, compatibility_mode=False)`

解析 ADAT 文件，返回组件数据。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `f` | Union[str, io.TextIOWrapper] | - | 文件路径或文件对象 |
| `compatibility_mode` | bool | False | 是否启用兼容模式（头部值作为字符串解析） |

**返回**：`Tuple[List[List[float]], Dict[str, List[str]], Dict[str, List], Dict[str, str]]`

**返回值说明**：

| 返回值 | 类型 | 描述 |
|--------|------|------|
| `rfu_matrix` | List[List[float]] | RFU 数据矩阵 |
| `row_metadata` | Dict[str, List[str]] | 行元数据字典 |
| `column_metadata` | Dict[str, List] | 列元数据字典 |
| `header_metadata` | Dict[str, str] | 头部元数据字典 |

**ADAT 文件结构**：
```
!Checksum
^HEADER
!AdatId    GID-1234-56-789-abcdef
!Version   1.2
...
^COL_DATA
!Name      SeqId    SeqIdVersion    SomaId    ...
!Type      String   String          String    ...
^ROW_DATA
!Name      PlateId  PlateRunDate    ...
!Type      String   String          ...
^TABLE_BEGIN
(列元数据行...)
(行元数据标题行)
(数据行...)
```

**解析逻辑**：
1. 识别文件中的各个部分（HEADER, COL_DATA, ROW_DATA, TABLE）
2. 解析头部元数据，支持 JSON 格式和字符串格式
3. 解析列元数据，处理 V3 风格的 SeqId（12345-6_7 → SeqId + SeqIdVersion）
4. 解析行元数据和 RFU 数据

#### `read_file(filepath)`

**已废弃**，请使用 `read_adat()`。

#### `read_adat(path_or_buf, *args, **kwargs)`

从文件路径或缓冲区读取 Adat 对象。

| 参数 | 类型 | 描述 |
|------|------|------|
| `path_or_buf` | Union[str, io.TextIOWrapper] | 文件路径或文件对象 |

**返回**：`Adat` 对象

**示例**：
```python
adat = somadata.read_adat('path/to/file.adat')
```

#### `write_adat(adat, f, round_rfu=True, convert_to_v3_seq_ids=False)`

将 Adat 对象写入 ADAT 格式文件。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `adat` | Adat | - | 要写入的 Adat 对象 |
| `f` | io.TextIOWrapper | - | 文件对象 |
| `round_rfu` | bool | True | 是否四舍五入 RFU 值 |
| `convert_to_v3_seq_ids` | bool | False | 是否转换为 V3 风格 SeqId |

**返回**：`None`

**写入逻辑**：
1. 添加版本号到 `!GeneratedBy` 字段
2. 写入 CHECKSUM 行（空值）
3. 写入 HEADER 部分
4. 写入 COL_DATA 部分（列元数据定义）
5. 写入 ROW_DATA 部分（行元数据定义）
6. 写入 TABLE_BEGIN 和数据内容

---

### 5.2 注释文件读写 (`somadata/io/annotations/file.py`)

**定义位置**：[file.py](file:///workspace/somadata/io/annotations/file.py)

**配置常量**：

```python
CONFIG = {
    'skiprows': 8,      # 跳过前 8 行
    'header': [0],      # 使用第一行作为列名
    'index_col': 0,     # 使用第一列作为索引
}
```

**核心函数**：

#### `read_annotations(filepath)`

从 Excel 文件读取注释数据。

| 参数 | 类型 | 描述 |
|------|------|------|
| `filepath` | str | Excel 文件路径 |

**返回**：`Annotations` 对象

**实现逻辑**：
1. 使用 pandas 和 openpyxl 读取 Excel 文件
2. 将 DataFrame 转换为 Annotations 对象
3. 删除全空行

**示例**：
```python
annotations = somadata.read_annotations('path/to/annotations.xlsx')
```

---

## 6. 工具模块文档

### 6.1 ADAT 合并 (`somadata/tools/adat_concatenation.py`)

**定义位置**：[adat_concatenation.py](file:///workspace/somadata/tools/adat_concatenation.py)

**合并策略常量**：

```python
MERGE_ACTIONS = {
    'set_addition': _set_addition,              # 集合合并（去重）
    'exact_match': _exact_match,                # 精确匹配（否则报错）
    'append_str_with_pipe': _append_str_with_pipe,  # 管道符连接
    'null': _null,                              # 设为 None
    'take_first': _take_first,                  # 取第一个值
}

DEFAULT_MERGE_STRATEGY = {
    'default_action': 'exact_match',
    'properties': {
        'AdatId': 'null',
        '!AdatId': 'null',
        '!AssayRobot': 'set_addition',
        '!CreatedDate': 'set_addition',
        '!EnteredBy': 'set_addition',
        '!ExpDate': 'set_addition',
        'Notes': 'set_addition',
        'RunNotes': 'append_str_with_pipe',
        '!RunNotes': 'append_str_with_pipe',
        'LabLocation': 'set_addition',
        '!Title': 'set_addition',
    },
}
```

**核心函数**：

#### `_concat_header_metadata(adats, merge_strategy=None)`

**私有函数**，合并多个 Adat 的头部元数据。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `adats` | List[Adat] | - | Adat 对象列表 |
| `merge_strategy` | Dict | None | 合并策略字典 |

**返回**：`Dict[str, str]`，合并后的头部元数据

#### `_concat_column_metadata(adats)`

**私有函数**，合并多个 Adat 的列元数据。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adats` | List[Adat] | Adat 对象列表 |

**返回**：`Dict[str, List]`，合并后的列元数据

**处理逻辑**：
- `ColCheck`：所有 adat 都为 'PASS' 才为 'PASS'，否则为 'FLAG'
- `CalReference` / `PlateScale_Reference`：用 `|` 合并不同值
- 其他列：必须完全匹配，否则报错

#### `_concat_row_metadata(adats)`

**私有函数**，合并多个 Adat 的行元数据。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adats` | List[Adat] | Adat 对象列表 |

**返回**：`Dict[str, List]`，合并后的行元数据

**处理逻辑**：
- 行元数据列名必须完全一致
- 将所有 adat 的行元数据按顺序拼接

#### `_concat_rfus(adats)`

**私有函数**，合并多个 Adat 的 RFU 数据。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adats` | List[Adat] | Adat 对象列表 |

**返回**：`List[List[float]]`，合并后的 RFU 矩阵

#### `concatenate_adats(adats, header_merge_strategy=None)`

合并多个兼容的 Adat 对象。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `adats` | List[Adat] | - | Adat 对象列表 |
| `header_merge_strategy` | Dict | None | 头部元数据合并策略 |

**返回**：合并后的 `Adat` 对象

**要求**：
- 所有 adat 的行和列元数据字段必须相同
- 头部元数据默认需要精确匹配（可通过策略覆盖）

**示例**：
```python
merged_adat = concatenate_adats([adat1, adat2, adat3])
```

#### `smart_adat_concatenation(adats, somamer_source_adat=None, merge_strategy='inner')`

智能合并多个 Adat 对象，自动处理元数据不一致问题。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `adats` | List[Adat] | - | Adat 对象列表 |
| `somamer_source_adat` | Adat | None | 提供 somamer 元数据的源 adat |
| `merge_strategy` | str | 'inner' | RFU 矩阵合并策略：'inner' 或 'outer' |

**返回**：合并后的 `Adat` 对象

**处理流程**：
1. 根据 merge_strategy 准备 RFU 矩阵（交集或并集）
2. 如果提供了 somamer_source_adat，统一 somamer 元数据
3. 合并头部元数据
4. 统一行元数据列名
5. 执行合并

**示例**：
```python
merged_adat = smart_adat_concatenation([adat1, adat2, adat3], merge_strategy='outer')
```

---

### 6.2 合并工具函数 (`somadata/tools/adat_concatenation_utils.py`)

**定义位置**：[adat_concatenation_utils.py](file:///workspace/somadata/tools/adat_concatenation_utils.py)

**核心函数**：

#### `convert_somamer_metadata_to_source(adats, source_adat)`

将多个 adat 的 somamer 元数据转换为与源 adat 一致。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adats` | List[Adat] | 需要转换的 Adat 对象列表 |
| `source_adat` | Adat | 提供元数据的源 Adat 对象 |

**返回**：`List[Adat]`，转换后的 Adat 对象列表

#### `robust_merge_adat_headers(adats)`

稳健合并多个 adat 的头部元数据，保留所有来源信息。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adats` | List[Adat] | Adat 对象列表 |

**返回**：`List[Adat]`，头部元数据统一后的 Adat 对象列表

**处理逻辑**：
1. 获取每个 adat 的 PlateId 作为标识
2. 将头部元数据转换为包含 adat_ids 的结构化格式
3. 合并所有头部元数据
4. 简化为标准格式（单值保持不变，多值保持列表）

#### `order_merge_row_meta_names(all_row_meta_names)`

按标准顺序合并所有行元数据列名。

| 参数 | 类型 | 描述 |
|------|------|------|
| `all_row_meta_names` | List[List[str]] | 所有 adat 的行元数据列名列表 |

**返回**：`List[str]`，排序后的列名列表

**排序规则**：
1. 标准列名（PlateId, PlateRunDate, ScannerID 等）
2. 用户自定义列名
3. 归一化相关列名（HybControlNormScale, RowCheck, NormScale_*, ANMLFractionUsed_*）

#### `unify_row_meta_column_names(adats)`

统一多个 adat 的行元数据列名。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adats` | List[Adat] | Adat 对象列表 |

**返回**：`List[Adat]`，行元数据列名统一后的 Adat 对象列表

**处理逻辑**：
1. 收集所有 adat 的行元数据列名
2. 按标准顺序排序
3. 为每个 adat 添加缺失的列（空字符串填充）
4. 按统一顺序重新设置索引

#### `prepare_rfu_matrix_for_inner_merge(adats)`

准备 adat 进行内连接合并（保留共同的 SeqId）。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adats` | List[Adat] | Adat 对象列表 |

**返回**：`List[Adat]`，准备好的 Adat 对象列表

**处理逻辑**：
1. 计算所有 adat 的 SeqId 交集
2. 从每个 adat 中移除不在交集中的 SeqId
3. 记录被移除的 SeqId 并发出警告

#### `prepare_rfu_matrix_for_outer_merge(adats)`

准备 adat 进行外连接合并（保留所有的 SeqId）。

| 参数 | 类型 | 描述 |
|------|------|------|
| `adats` | List[Adat] | Adat 对象列表 |

**返回**：`List[Adat]`，准备好的 Adat 对象列表

**处理逻辑**：
1. 计算所有 adat 的 SeqId 并集
2. 为每个 adat 添加缺失的 SeqId（NaN 值填充，空元数据）
3. 按 SeqId 排序列

---

### 6.3 数学工具 (`somadata/tools/math.py`)

**定义位置**：[math.py](file:///workspace/somadata/tools/math.py)

**核心函数**：

#### `jround(x, n_digits=1)`

Java 风格的四舍五入函数。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `x` | float | - | 输入数值 |
| `n_digits` | int | 1 | 保留的小数位数 |

**返回**：`float`，四舍五入后的数值

**特点**：与 Java 的默认舍入行为一致，处理 0.5 的情况采用银行家舍入法。

---

### 6.4 pandas 辅助函数 (`somadata/tools/pandas.py`)

**定义位置**：[pandas.py](file:///workspace/somadata/tools/pandas.py)

**核心函数**：

#### `get_pd_axis(obj, axis)`

获取 pandas 对象的指定轴（index 或 columns）。

| 参数 | 类型 | 描述 |
|------|------|------|
| `obj` | pd.DataFrame | pandas DataFrame 对象 |
| `axis` | int | 0 表示行索引，1 表示列索引 |

**返回**：`pd.MultiIndex`，对应的 MultiIndex 对象

**异常**：`AdatBaseError`，当 axis 不是 0 或 1 时

---

## 7. 数据模块文档

### 7.1 LiftData 类 (`somadata/data/lift.py`)

**定义位置**：[lift.py](file:///workspace/somadata/data/lift.py)

**功能**：提供 SomaScan 版本升级的参考数据（缩放因子和 CCC 值）。

**类属性**：

| 属性名 | 类型 | 值 | 描述 |
|--------|------|-----|------|
| `_supported_matrices` | set | {'plasma', 'serum'} | 支持的矩阵类型 |
| `_version_map` | Dict | {'v5.0': 's11k.json', 'v4.1': 's7k.json', 'v4.0': 's5k.json'} | 版本到文件名的映射 |
| `_zip_path` | Path | lift.zip 的路径 | 参考数据压缩包路径 |

**实例属性**：

| 属性名 | 类型 | 描述 |
|--------|------|------|
| `from_plex` | str | 源版本（如 'v5.0'） |
| `to_plex` | str | 目标版本（如 'v4.1'） |
| `matrix` | str | 矩阵类型（'plasma' 或 'serum'） |
| `scale_factors` | pd.Series | 缩放因子（懒加载） |
| `lins_ccc` | pd.Series | Lin's CCC 值（懒加载） |

**核心方法**：

#### `__init__(from_plex, to_plex, matrix)`

构造函数，初始化 LiftData 对象。

| 参数 | 类型 | 描述 |
|------|------|------|
| `from_plex` | str | 源版本 |
| `to_plex` | str | 目标版本 |
| `matrix` | str | 矩阵类型 |

#### `_read_zip(from_plex)`

**私有方法**，从压缩包中读取参考数据。

| 参数 | 类型 | 描述 |
|------|------|------|
| `from_plex` | str | 源版本 |

**返回**：`pd.DataFrame`，参考数据

#### `_get_colname(kind='Scalar')`

**私有方法**，获取匹配的列名。

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `kind` | str | 'Scalar' | 'Scalar' 或 'CCC' |

**返回**：`str`，匹配的列名

#### `_extract_reference()`

**私有方法**，提取缩放因子和 CCC 值。

#### `scale_factors` (property)

懒加载缩放因子。

#### `lins_ccc` (property)

懒加载 Lin's CCC 值。

---

### 7.2 辅助函数 (`somadata/data/lift.py`)

#### `check_substrings(full, sub1, sub2)`

检查两个子字符串是否存在于主字符串中，且 sub1 在 sub2 之前。

| 参数 | 类型 | 描述 |
|------|------|------|
| `full` | str | 主字符串 |
| `sub1` | str | 第一个子字符串 |
| `sub2` | str | 第二个子字符串 |

**返回**：`bool`

#### `getSomaScanLiftCCC()`

返回 SomaScan 升级的 Lin's CCC 数据。

**返回**：`pd.DataFrame`，包含所有版本的 CCC 值

---

### 7.3 示例数据 (`somadata/data/example_data.py`)

**定义位置**：[example_data.py](file:///workspace/somadata/data/example_data.py)

**功能**：提供内置的示例 ADAT 数据。

**示例数据**：

```python
from somadata.data.example_data import example_data
# example_data 是一个预加载的 Adat 对象，包含 192 个样本和 5284 个特征
```

---

## 8. 错误处理文档

### 8.1 异常类层次

```
Exception
├── AdatBaseError (somadata/errors.py)     # 基础异常
├── AdatKeyError (somadata/errors.py)      # 键错误
├── AdatMetaError (somadata/errors.py)     # 元数据错误
├── AnnotationsLiftingError (somadata/errors.py)  # 注释升级错误
├── AdatReadError (somadata/io/adat/errors.py)    # ADAT 读取错误
└── AdatConcatError (somadata/tools/errors.py)    # ADAT 合并错误
```

### 8.2 异常类详细说明

#### `AdatBaseError`

**定义位置**：[errors.py](file:///workspace/somadata/errors.py#L1-L2)

**用途**：基础异常类，用于无效的轴参数。

#### `AdatKeyError`

**定义位置**：[errors.py](file:///workspace/somadata/errors.py#L4-L5)

**用途**：当访问不存在的元数据键时抛出。

**触发场景**：
- 尝试插入已存在的元数据列
- 尝试替换不存在的元数据列

#### `AdatMetaError`

**定义位置**：[errors.py](file:///workspace/somadata/errors.py#L7-L8)

**用途**：当元数据不匹配或无效时抛出。

**触发场景**：
- SeqId 不匹配
- 源元数据在目标 adat 中不存在

#### `AnnotationsLiftingError`

**定义位置**：[errors.py](file:///workspace/somadata/errors.py#L10-L11)

**用途**：当注释升级操作失败时抛出。

**触发场景**：
- 数据未进行 ANML 归一化
- 不支持的矩阵类型
- 不支持的信号空间升级

#### `AdatReadError`

**定义位置**：[errors.py](file:///workspace/somadata/io/adat/errors.py#L1-L2)

**用途**：当 ADAT 文件读取失败时抛出。

**触发场景**：
- 文件格式不正确
- 文件对象无效

#### `AdatConcatError`

**定义位置**：[errors.py](file:///workspace/somadata/tools/errors.py#L1-L2)

**用途**：当 ADAT 合并操作失败时抛出。

**触发场景**：
- 头部元数据不匹配
- 列元数据不匹配
- 行元数据列名不匹配

---

## 9. 依赖关系

### 9.1 核心依赖

| 依赖 | 最低版本 | 用途 |
|------|----------|------|
| pandas | >= 1.1.2 | 数据结构基础（DataFrame, MultiIndex） |
| numpy | >= 1.19 | 数值计算（中位数、标准差等） |
| openpyxl | >= 3.0 | Excel 文件读取（注释文件） |

### 9.2 开发依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| pytest | ^8.0.1 | 测试框架 |
| pytest-cov | ^6.0.0 | 测试覆盖率 |
| codespell | ^2.2.6 | 代码拼写检查 |

### 9.3 可选依赖

| 依赖 | 用途 |
|------|------|
| cnorm | ADAT 归一化功能（`AdatNormalization`） |

### 9.4 依赖关系图

```
somadata
├── pandas ───────────┬── base/adat_meta_helpers.py (MultiIndex操作)
│                     ├── base/adat_math_helpers.py (计算)
│                     ├── io/adat/file.py (读取/写入)
│                     ├── io/annotations/file.py (读取)
│                     ├── tools/adat_concatenation.py (合并)
│                     ├── tools/adat_concatenation_utils.py (合并)
│                     └── data/lift.py (参考数据)
│
├── numpy ────────────┬── base/adat_math_helpers.py (eLOD计算)
│                     ├── tools/math.py (jround)
│                     └── tools/adat_concatenation_utils.py (NaN填充)
│
├── openpyxl ─────────└── io/annotations/file.py (Excel读取)
│
└── cnorm (可选) ──────└── adat.py (AdatNormalization)
```

---

## 10. 项目运行方式

### 10.1 安装

#### 从 PyPI 安装

```bash
pip install SomaData
```

#### 从 GitHub 安装

```bash
pip install git+https://github.com/SomaLogic/Canopy.git#egg=somadata
```

#### 开发模式安装

```bash
git clone https://github.com/SomaLogic/Canopy.git
cd Canopy
pip install -e ./somadata
```

### 10.2 基本使用

#### 读取 ADAT 文件

```python
import somadata

# 读取 ADAT 文件
adat = somadata.read_adat('path/to/file.adat')

# 查看基本信息
print(f"形状: {adat.shape}")
print(f"行元数据列名: {adat.index.names}")
print(f"列元数据列名: {adat.columns.names}")
print(f"头部元数据: {adat.header_metadata.keys()}")
```

#### 数据筛选

```python
# 选择特定样本类型
sample_adat = adat.pick_on_meta(axis=0, name='SampleType', values=['Sample'])

# 排除特定类型
non_calibrator_adat = adat.exclude_on_meta(axis=0, name='SampleType', values=['Calibrator'])

# 选择特定特征
mmp_adat = adat.pick_on_meta(axis=1, name='Target', values=['MMP2', 'MMP9'])
```

#### 元数据操作

```python
# 插入新的行元数据
new_adat = adat.insert_meta(axis=0, name='Group', values=['A', 'B', 'A', 'B'])

# 根据键值对插入元数据
metadata_dict = {'1': 'GroupA', '2': 'GroupB'}
new_adat = adat.insert_keyed_meta(
    axis=0, 
    inserted_meta_name='Group', 
    key_meta_name='SampleId', 
    values_dict=metadata_dict
)

# 替换现有元数据
new_adat = adat.replace_meta(axis=0, name='SampleName', values=['S1', 'S2', 'S3'])
```

#### 数据合并

```python
from somadata.tools.adat_concatenation import concatenate_adats, smart_adat_concatenation

# 简单合并（要求元数据一致）
merged_adat = concatenate_adats([adat1, adat2, adat3])

# 智能合并（自动处理元数据差异）
smart_merged_adat = smart_adat_concatenation([adat1, adat2, adat3], merge_strategy='outer')
```

#### 版本升级

```python
# 执行版本升级
lifted_adat = adat.lift('v4.1')

# 查看升级后的信号空间
print(lifted_adat.header_metadata['SignalSpace'])
```

#### 写入 ADAT 文件

```python
# 写入 ADAT 文件
adat.to_adat('path/to/output.adat')

# 写入时禁用 RFU 四舍五入
adat.to_adat('path/to/output.adat', round_rfu=False)

# 写入时转换为 V3 风格 SeqId
adat.to_adat('path/to/output.adat', convert_to_v3_seq_ids=True)
```

#### 注释文件处理

```python
# 读取注释文件
annotations = somadata.read_annotations('path/to/annotations.xlsx')

# 更新 adat 的列元数据
updated_adat = annotations.update_adat_column_meta(adat)
```

### 10.3 命令行工具

#### somadata_check_adat

检查 ADAT 文件的有效性。

```bash
somadata_check_adat path/to/file.adat
```

#### somadata_concat_adats

合并多个 ADAT 文件。

```bash
somadata_concat_adats -i input1.adat input2.adat -o output.adat
```

#### somadata_smart_concat_adats

智能合并多个 ADAT 文件。

```bash
somadata_smart_concat_adats -i input1.adat input2.adat -o output.adat --strategy outer
```

### 10.4 测试

#### 运行所有测试

```bash
cd /workspace
pytest tests/ -v
```

#### 运行特定测试

```bash
# 运行读取测试
pytest tests/test_adat_reading.py -v

# 运行写入测试
pytest tests/test_adat_writing.py -v

# 运行合并测试
pytest tests/tools/test_adat_concatenation.py -v
```

#### 生成测试覆盖率报告

```bash
pytest tests/ --cov=somadata --cov-report=html
```

---

## 11. ADAT 文件格式规范

### 11.1 文件结构

ADAT 文件是一种制表符分隔的文本文件，包含以下部分：

```
!Checksum
^HEADER
!AdatId    <值>
!Version   <值>
!AssayType <值>
...
^COL_DATA
!Name      <列名1>   <列名2>   ...
!Type      String    String    ...
^ROW_DATA
!Name      <行名1>   <行名2>   ...
!Type      String    String    ...
^TABLE_BEGIN
<列元数据行1>
<列元数据行2>
...
<行元数据标题行>
<数据行1>
<数据行2>
...
```

### 11.2 头部元数据关键字

| 关键字 | 描述 |
|--------|------|
| `!AdatId` | ADAT 文件唯一标识符 |
| `!Version` | 文件格式版本 |
| `!AssayType` | 分析类型 |
| `!AssayVersion` | 分析版本 |
| `!CreatedDate` | 创建日期 |
| `!ProcessSteps` | 处理步骤 |
| `!StudyMatrix` | 研究矩阵 |
| `!Title` | 标题 |
| `ReportConfig` | 报告配置（JSON 格式） |

### 11.3 行元数据列

标准行元数据列（Sample 信息）：
- PlateId, PlateRunDate, ScannerID, PlatePosition, SlideId, Subarray
- SampleId, SampleType, PercentDilution, SampleMatrix
- Barcode, Barcode2d, SampleName, SampleNotes
- AliquotingNotes, SampleDescription, AssayNotes, TimePoint
- ExtIdentifier, SsfExtId, SampleGroup, SiteId, TubeUniqueID, CLI
- HybControlNormScale, RowCheck, NormScale_*, ANMLFractionUsed_*

### 11.4 列元数据行

标准列元数据行（SOMAmer 信息）：
- SeqId, SeqIdVersion, SomaId, TargetFullName, Target
- UniProt, EntrezGeneID, EntrezGeneSymbol, Organism
- Units, Type, Dilution, PlateScale_Reference, CalReference
- Cal_*, ColCheck, CalQcRatio_*, QcReference_*

---

## 12. 版本兼容性

### 12.1 支持的 Python 版本

- Python 3.9
- Python 3.10
- Python 3.11
- Python 3.13

### 12.2 ADAT 格式版本

- **V3 格式**：SeqId 为 `12345-6_7` 格式（SeqId_Version）
- **V4 格式**：SeqId 和 SeqIdVersion 分开存储

**自动转换**：读取 V3 格式文件时会自动转换为 V4 格式，并发出警告。写入时可选择转换回 V3 格式。

### 12.3 支持的 SomaScan 版本

| 版本 | Plex | 说明 |
|------|------|------|
| v4.0 | 5K | 5000 个蛋白质标志物 |
| v4.1 | 7K | 7000 个蛋白质标志物 |
| v5.0 | 11K | 11000 个蛋白质标志物 |

### 12.4 支持的矩阵类型

- Plasma（血浆）
- Serum（血清）

---

## 13. 扩展开发

### 13.1 添加新的元数据操作

在 `AdatMetaHelpers` 类中添加新方法：

```python
class AdatMetaHelpers:
    def your_new_method(self, axis, name, values):
        # 实现逻辑
        return adat
```

### 13.2 添加新的数学计算

在 `AdatMathHelpers` 类中添加新方法：

```python
class AdatMathHelpers:
    def your_new_calculation(self, param1, param2):
        # 实现逻辑
        return result
```

### 13.3 添加新的合并策略

在 `adat_concatenation.py` 中添加新的合并动作：

```python
def _your_merge_strategy(key, value1, value2):
    # 实现逻辑
    return merged_value

MERGE_ACTIONS['your_strategy'] = _your_merge_strategy
```

---

## 14. 常见问题

### 14.1 Q: 如何处理读取时的警告？

**A:** V3 格式的 SeqId 会自动转换为 V4 格式，如果不希望看到警告，可以使用：

```python
import warnings
warnings.filterwarnings('ignore', 'V3 style seqIds')
```

### 14.2 Q: 合并失败时如何调试？

**A:** 检查以下几点：
1. 所有 adat 的行元数据列名是否一致
2. 所有 adat 的列元数据是否一致（特别是 SeqId）
3. 使用 `smart_adat_concatenation` 代替 `concatenate_adats`

### 14.3 Q: 升级操作失败怎么办？

**A:** 确保：
1. 数据已进行 ANML 归一化（检查 `!ProcessSteps`）
2. 使用支持的矩阵类型（Plasma 或 Serum）
3. 使用支持的版本组合（v4.0 ↔ v4.1 ↔ v5.0）

### 14.4 Q: 如何添加自定义元数据？

**A:** 使用 `insert_meta` 或 `insert_keyed_meta` 方法：

```python
# 按顺序插入
adat = adat.insert_meta(axis=0, name='CustomField', values=[1, 2, 3])

# 按键值对插入
adat = adat.insert_keyed_meta(axis=0, name='CustomField', key_meta_name='SampleId', values_dict={'1': 'A', '2': 'B'})
```

---

## 附录：API 快速参考

### 核心类

| 类 | 导入路径 | 描述 |
|----|----------|------|
| `Adat` | `somadata.Adat` | ADAT 数据对象 |
| `Annotations` | `somadata.Annotations` | 注释数据对象 |

### 核心函数

| 函数 | 导入路径 | 描述 |
|------|----------|------|
| `read_adat()` | `somadata.read_adat` | 读取 ADAT 文件 |
| `read_annotations()` | `somadata.read_annotations` | 读取注释文件 |
| `concatenate_adats()` | `somadata.concatenate_adats` | 合并 ADAT 文件 |
| `smart_adat_concatenation()` | `somadata.smart_adat_concatenation` | 智能合并 ADAT 文件 |

### Adat 常用方法

| 方法 | 功能 |
|------|------|
| `to_adat()` | 写入 ADAT 文件 |
| `pick_on_meta()` | 根据元数据选择 |
| `exclude_on_meta()` | 根据元数据排除 |
| `insert_meta()` | 插入元数据 |
| `replace_meta()` | 替换元数据 |
| `insert_keyed_meta()` | 按键插入元数据 |
| `replace_keyed_meta()` | 按键替换元数据 |
| `lift()` | 版本升级 |
| `cv_decomp()` | 变异系数分解 |
| `e_lod_by_reagent()` | 计算 eLOD |