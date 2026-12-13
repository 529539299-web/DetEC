# DetEC

DetEC is a research project for predicting enzyme functions from protein sequences and structural information. This repository preserves a source snapshot of the project.

[Original repository](https://github.com/JunjunWang111/DetEC) · [Reference revision](https://github.com/JunjunWang111/DetEC/tree/d30cf8d836af7f7164cb11250652d5a5cbf4e78f) · [File checksums](SHA256SUMS)

## Source map

| Location | Contents |
| --- | --- |
| `models/` | Model components |
| `utils/` | Shared utilities and metrics |
| `data/dataset.py` | Dataset interface |
| Root Python files | Configuration, data preparation, training and evaluation scripts |
| `requirements.txt` | Dependency list from the supplied archive |

## Provenance

The source archive supplied for this snapshot contained 18 project Python files and a dependency list. The file [data/dataset.py](https://github.com/JunjunWang111/DetEC/blob/d30cf8d836af7f7164cb11250652d5a5cbf4e78f/data/dataset.py) comes from the original repository at commit `d30cf8d836af7f7164cb11250652d5a5cbf4e78f`. The supplied versions of `models/detec.py`, `utils/geometry.py` and `requirements.txt` differ from that revision and are preserved here. This repository has its own commit history.

The snapshot excludes datasets, model weights, logs, generated reports, bytecode, the package installer and manuscript text. For the original project's release records, see [upstream releases](https://github.com/JunjunWang111/DetEC/releases).

## Verification

The packaging checks covered Python syntax, local module paths and file integrity. No training, evaluation or experimental reproduction was performed. The dependency list has not been validated in a clean environment.

The [SHA-256 manifest](SHA256SUMS) covers the research source files and dependency list with LF line endings. To check the files on a system with GNU coreutils, run `sha256sum -c SHA256SUMS` in the repository root.

## Licensing

No license file was included in the supplied archive or found in the referenced revision. This snapshot adds no new license. For reuse permissions, contact the project rights holders.

## 中文说明

这是 DetEC 酶功能预测项目的源码快照。项目保留了原始压缩包中的 18 个 Python 源文件和依赖清单，并从上方标注的原仓库版本补入了缺少的 `data/dataset.py`。数据集、权重、日志及论文材料未打包。本次仅核对源码语法、项目内模块路径和文件校验值，未复现实验。此版本未新增授权许可。
