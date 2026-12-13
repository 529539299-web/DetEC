# DetEC

[Paper](https://doi.org/10.1016/j.eswa.2026.134654) · [Citation](CITATION.cff) · [Repository cited in the paper](https://github.com/JunjunWang111/DetEC) · [File checksums](SHA256SUMS) · [中文说明](#中文说明)

DetEC is a research project on enzyme function annotation. The paper studies how to represent the multiple functions of a single enzyme while accounting for the hierarchy of function labels.

## Paper and citation

Junjun Wang, An Zeng, and Dan Pan (2027). **DetEC: A hierarchical set detection framework with atomic-resolution message passing for enzyme annotation.** *Expert Systems with Applications*, 334, Part D, 134654. [doi:10.1016/j.eswa.2026.134654](https://doi.org/10.1016/j.eswa.2026.134654).

The article was published online on 7 October 2026 and assigned to the 1 February 2027 issue. The [publisher’s contribution statement](https://www.sciencedirect.com/science/article/pii/S095741742603558X) credits Junjun Wang with software development. The citation above follows the journal issue year. To identify the exact code used in your work, also record the repository URL and commit hash.

## Repository history and maintenance

The paper links to [JunjunWang111/DetEC](https://github.com/JunjunWang111/DetEC). This repository, [529539299-web/DetEC](https://github.com/529539299-web/DetEC), is maintained separately with its own commit history. The original release assets remain in the [paper’s repository](https://github.com/JunjunWang111/DetEC/releases).

A member of the DetEC project team, [@529539299-web](https://github.com/529539299-web), administers this repository.

[The initial import](https://github.com/529539299-web/DetEC/tree/ff47af8112740871f1e8f346259db8a8660629b5) records the source snapshot. This copy documents file origins and includes a checksum manifest and citation metadata. Please report problems with this copy through [GitHub Issues](https://github.com/529539299-web/DetEC/issues) and include the affected file and commit.

## Source map

| Location | Contents |
| --- | --- |
| `models/` | Model components |
| `utils/` | Shared utilities and metrics |
| `data/dataset.py` | Dataset interface |
| Root Python files | Configuration, data preparation, training and evaluation scripts |
| `requirements.txt` | Dependency list from the supplied archive |

## Provenance

The source archive supplied for this snapshot contained 18 project Python files and a dependency list. The file [data/dataset.py](https://github.com/JunjunWang111/DetEC/blob/d30cf8d836af7f7164cb11250652d5a5cbf4e78f/data/dataset.py) comes from the original repository at commit `d30cf8d836af7f7164cb11250652d5a5cbf4e78f`. This copy preserves the archive versions of `models/detec.py`, `utils/geometry.py` and `requirements.txt`, which differ from that revision.

The snapshot excludes datasets, model weights, logs, generated reports, bytecode, the package installer and manuscript text.

## Verification

The packaging checks covered Python syntax, local module paths and file integrity. No training, evaluation or experimental reproduction was performed. The dependency list has not been validated in a clean environment.

The [SHA-256 manifest](SHA256SUMS) covers the research source files and dependency list with LF line endings. To check the files on a system with GNU coreutils, run `sha256sum -c SHA256SUMS` in the repository root.

## License

The code and documentation in this repository are available under the [MIT License](LICENSE). The journal article, externally hosted data and model weights are outside the scope of this license.

## 中文说明

DetEC 研究如何在保留酶功能标签层级关系的同时，描述同一个酶的多种功能。[论文](https://doi.org/10.1016/j.eswa.2026.134654)于 2026 年 10 月 7 日在线发表，编入《Expert Systems with Applications》2027 年第 334 卷 D 辑，文章编号为 134654。

论文链接指向 [JunjunWang111/DetEC](https://github.com/JunjunWang111/DetEC)。本仓库由项目组成员 [@529539299-web](https://github.com/529539299-web) 管理，有独立的提交记录。使用本版本时，请引用上方论文并记录实际使用的提交哈希。

本仓库包含 19 个 Python 文件和依赖清单。数据集、模型权重、日志和论文全文未打包。整理时检查了语法、项目内模块路径和文件校验值，未重新训练模型或复现实验。本仓库代码和说明文档采用 [MIT 许可证](LICENSE)，该许可不涵盖期刊论文、外部数据或模型权重。
