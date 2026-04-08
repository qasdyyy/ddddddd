# 课堂代码展示：Skill 框架示例

## 一、代码输入注意事项

- 建议使用 Python 3.7 及以上版本运行。
- 请确保所用第三方依赖（如 typing 模块）已内置，无需单独安装。
- 复制粘贴代码时，注意保持缩进一致（尤其是 class 和 def）。
- 运行时请直接使用 `python skill_base.py` 执行文件。
- 如需新增技能，请按如下模板扩展 Skill 并加入 all_skills 列表。

## 二、代码（`skill_base.py`）

```python
from typing import Any, Dict, Callable

class Skill:
    def __init__(self, name: str, description: str, execute: Callable[[Dict[str, Any]], Any]):
        """
        :param name: 技能名，唯一标识
        :param description: 技能说明
        :param execute: 技能核心函数，接受参数字典，返回结果
        """
        self.name = name
        self.description = description
        self.execute = execute

    def run(self, args: Dict[str, Any]) -> Any:
        """用传入参数执行技能"""
        return self.execute(args)

# 示例技能：加法器
def add_skill_func(args):
    x = args.get('x', 0)
    y = args.get('y', 0)
    return x + y

add_skill = Skill(
    name="add_numbers",
    description="将两个数字相加后返回结果",
    execute=add_skill_func
)

# 示例技能：字符串反转
def reverse_func(args):
    s = args.get('text', "")
    return s[::-1]

reverse_skill = Skill(
    name="reverse_string",
    description="将输入字符串反转",
    execute=reverse_func
)

# 注册/统一管理所有技能
all_skills = {s.name: s for s in [add_skill, reverse_skill]}

# 统一调用接口
def use_skill(skill_name: str, args: Dict[str, Any]):
    """按名字调用注册技能"""
    if skill_name in all_skills:
        return all_skills[skill_name].run(args)
    raise ValueError(f"技能 {skill_name} 未注册")

# 用例
if __name__ == "__main__":
    print(use_skill("add_numbers", {"x": 4, "y": 6}))           # 输出 10
    print(use_skill("reverse_string", {"text": "hello"}))       # 输出 olleh
```

## 三、运行环境

- Python 版本：建议 3.7 及以上
- 操作系统：Windows/macOS/Linux 均可
- 无需特殊依赖，建议直接在 Python 环境下运行
- 如需在 Jupyter Notebook 运行，请去除底部 `if __name__ == "__main__":` 相关行

---

如有更多技能需求或扩展建议，可据此模板扩展 Skill 并及时补充说明。