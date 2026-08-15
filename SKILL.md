# Godot 4 GDScript Pitfalls — Development Guide

**Godot 4 GDScript 开发避坑指南**

> Field-tested pitfalls from real Godot 4.x development — type traps, API changes, constant renames, syntax gotchas, and debugging tips. Every wrong example below is a real compile error we hit; every right example is the fix we shipped.
>
> 基于真实 Godot 4.x 项目开发经验总结——类型陷阱、API 变更、常量改名、语法坑与调试技巧。文中的每个错误示例都是真实踩过的编译错误，每个正确示例都是踩完坑后的修复方案。

---

## 0. Version Note — Pin Your Godot 4 Minor Version

**版本说明——锁定 Godot 4 次要版本**

Godot 4.x 的小版本之间（4.0 → 4.1 → 4.2 → 4.3）存在 API 和常量值的细微差异。本项目经验基于 **Godot 4.2.x** 实测，迁移前请先确认你的目标版本：

- 在 `project.godot` 中记录目标版本号：`config/features=PackedStringArray("4.2")`
- 使用命名枚举（见第 2 节），不要依赖魔法数字——不同小版本的枚举值可能不同
- 如果可能，在 CI 中锁定镜像版本（见第 10 节）

> 锁定次要版本是排查"本地能跑、CI 报错"类问题的最快路径。版本漂移是隐藏 bug 的最大来源。

---

## 1. Type System Traps

**类型系统陷阱**

### 1.1 Custom Classes Cannot Be `const` Types

**自定义类不能作为 const 类型**

```gdscript
# Wrong
const _instance: GameServiceManager = null
```

```gdscript
# Right — singletons are managed by autoload
var _instance = null
```

In Godot 4, `const` cannot use a custom class as its type annotation. Use a plain `var` instead.

### 1.2 Abstract Classes Cannot Be Instantiated

**抽象类不能直接实例化**

```gdscript
# Wrong
var silence = AudioStreamGeneratorPlayback.new()
```

```gdscript
# Right — AudioStreamGeneratorPlayback is abstract;
# obtain it through AudioStreamPlayer or use another approach
func play_beep(freq: float = 880.0, duration: float = 0.1) -> void:
    # TODO: implement beep playback
    pass
```

Common abstract classes in Godot 4:

- `AudioStreamGeneratorPlayback`
- `XRInterface`

### 1.3 Types That Do Not Exist

**不存在的类型**

```gdscript
# Wrong
var _recorder: AudioStreamRecorder = null
```

```gdscript
# Right — AudioStreamRecorder does not exist in Godot 4;
# use Variant or the correct type
var _recorder = null
# or use AudioEffectRecord
```

Types removed / renamed between Godot 3 and Godot 4:

| Godot 3 | Godot 4 |
|---------|---------|
| `AudioStreamRecorder` | does not exist |
| `TextServer.AUTOWRAP_*` | `Label.AUTOWRAP_*` (but values differ) |

---

## 2. Constant Changes

**常量变更**

> 通用原则：优先使用**命名枚举**，不要写魔法数字。命名枚举可读、可审计、可被编译器检查；魔法数字在不同 Godot 4 小版本之间可能漂移。如果编辑器提示某个枚举不可用，再退化为整数兜底并注释原因。

### 2.1 Label Autowrap Constants

**Label 自动换行常量**

```gdscript
# Wrong — these constants were moved and renamed in Godot 4
label.autowrap_mode = TextServer.AUTOWRAP_WORD
```

```gdscript
# Right — use named enums (Godot 4.2+)
label.autowrap_mode = Label.AUTOWRAP_OFF
label.autowrap_mode = Label.AUTOWRAP_ARBITRARY
label.autowrap_mode = Label.AUTOWRAP_WORD
label.autowrap_mode = Label.AUTOWRAP_WORD_SMART
```

如果某个小版本编辑器不识别 `Label.AUTOWRAP_WORD_SMART`，用整数兜底并注释：

```gdscript
# Fallback — only if the named enum is missing in your minor version
const AUTOWRAP_WORD_SMART = 3
label.autowrap_mode = AUTOWRAP_WORD_SMART
```

### 2.2 BoxContainer Alignment Constants

**BoxContainer 对齐常量**

```gdscript
# Wrong — magic numbers hide the real intent
bubble.alignment = -1
bubble.alignment = 1
```

```gdscript
# Right — use named enums
bubble.alignment = BoxContainer.ALIGNMENT_BEGIN
bubble.alignment = BoxContainer.ALIGNMENT_CENTER
bubble.alignment = BoxContainer.ALIGNMENT_END
```

Godot 4 中 `BoxContainer.Alignment` 的枚举值为：

| Enum | Value |
|------|-------|
| `ALIGNMENT_BEGIN` | 0 |
| `ALIGNMENT_CENTER` | 1 |
| `ALIGNMENT_END` | 2 |

> 踩坑记录：早期版本曾把对齐值写成 `-1/0/1`，导致 UI 在 4.1 上错位。教训：永远用命名枚举，不要凭记忆写数字。

### 2.3 PhysicsRayQueryParameters3D Flags

**PhysicsRayQueryParameters3D 标志**

```gdscript
# Wrong
query.flags = PhysicsRayQueryParameters3D.FILTER_MASK_ALL
```

```gdscript
# Right — FILTER_MASK_ALL does not exist in Godot 4;
# use collide_with_areas and collide_with_bodies
query.collide_with_areas = true
query.collide_with_bodies = true
```

Godot 4 把宽泛的旗标常量拆成了明确的布尔属性。遇到"常量不存在"先查迁移文档，再考虑命名枚举，最后才考虑整数兜底。

---

## 3. API Changes

**API 变更**

### 3.1 `get_world_3d()` Moved to Node3D

**get_world_3d() 只在 Node3D 及其子类中可用**

```gdscript
# Wrong — in a class extending Node
var space_state = get_world_3d().direct_space_state
```

```gdscript
# Right — obtain the world through the active Camera3D
var cam = get_viewport().get_camera_3d()
var space_state = cam.get_world_3d().direct_space_state
```

### 3.2 `Array.pop_front()` Changed

**Array.pop_front() 方法变更**

```gdscript
# Wrong — pop_front() was removed in Godot 4
var item = array.pop_front()
```

```gdscript
# Right — use pop_at(0)
var item = array.pop_at(0)
```

---

## 4. Syntax Gotchas

**语法陷阱**

### 4.1 Indentation

**缩进问题**

```gdscript
# Wrong — missing indentation
func _process(delta: float) -> void:
_process_wake_word(delta)
```

```gdscript
# Right — use Tab indentation
func _process(delta: float) -> void:
    _process_wake_word(delta)
```

Note: GDScript uses **Tab** indentation, not spaces. Mixing them causes mysterious parse errors.

### 4.2 List Comprehensions Can Break the Parser

**复杂列表推导式可能导致解析器错误**

```gdscript
# Risky
var story_text = "\n".join(["  " + s for s in spot["stories"]])
```

```gdscript
# Safe — simplify or use a traditional loop
var story_text = "\n".join(spot.get("stories", []))
```

---

## 5. Class Names and Singletons

**类名与单例**

### 5.1 Autoload Singletons Do Not Need `class_name`

**Autoload 单例不需要 class_name**

```gdscript
# Wrong
# GameServiceManager.gd
class_name GameServiceManager
extends Node
```

```gdscript
# Right
# GameServiceManager.gd
extends Node
# no class_name — managed through autoload
```

Adding `class_name` to an autoload singleton can cause circular reference errors in Godot 4.

### 5.2 Type-Check Alternative

**类型检查替代方案**

```gdscript
# Wrong — the class has no class_name
if child is GameServiceManager:
    return child
```

```gdscript
# Right — check by node name
if child.name == "GameServiceManager":
    return child
```

---

## 6. Static Method Calls

**静态方法调用**

### 6.1 Static Method Return Types

**静态方法返回类型**

```gdscript
# Wrong — cannot use a custom class name as return type without class_name
static func get_instance() -> GameServiceManager:
```

```gdscript
# Right — use a base type, or omit the return type
static func get_instance() -> Node:
```

---

## 7. File Editing Notes

**文件编辑注意事项**

### 7.1 File Locking While the Editor Is Running

**Godot 运行时文件锁定**

When the Godot editor is running, directly editing GDScript files can truncate them.

```gdscript
# Right workflow:
# 1. Quit the Godot editor (Cmd+Q)
# 2. Edit the files
# 3. Reopen Godot
```

---

## 8. Debugging Tips

**调试技巧**

### 8.1 Clear the Cache

**清除缓存**

When facing unexplained parse errors, try clearing the Godot project cache:

```bash
rm -rf /path/to/project/.godot
```

> 注意：`.godot` 缓存是"最后的武器"，不是每次测试前的例行操作。盲目清缓存会掩盖真实失败原因——先查代码，再清缓存。

### 8.2 Check Bracket Matching

**检查括号匹配**

Use a quick script to verify balanced brackets:

```python
with open('script.gd', 'r') as f:
    content = f.read()

print(f"[ : {content.count('[')}")
print(f"] : {content.count(']')}")
print(f"{{ : {content.count('{')}")
print(f"}} : {content.count('}')}")
print(f"( : {content.count('(')}")
print(f") : {content.count(')')}")
```

### 8.3 Headless Project Parse (CI)

**无头项目解析（CI 用）**

在 CI 中做一次无头解析，能提前抓到 90% 的语法与类型错误，不必等人工测试：

```bash
# Validate the project without opening the editor
godot --headless --path /path/to/project --check-only --script /path/to/validate.gd

# Or simply import the project headlessly (catches parse errors)
godot --headless --path /path/to/project --import
```

建议把第 10 节的 checklist 当作"诊断层"，把 headless parse 当作"验证层"——两者配合，而不是只用人工清单。

---

## 9. Common Error Quick Reference

**常见错误速查表**

| Error message | Cause | Solution |
|---------------|-------|----------|
| `Cannot find member "XXX" in base "YYY"` | Constant / method does not exist | Check Godot 4 API changes |
| `Function "_ready" has the same name as a previously declared function` | Duplicate definition | Check the inheritance chain |
| `Expected closing "]" after array elements` | Unclosed array | Check multiline arrays |
| `Native class "XXX" cannot be constructed as it is abstract` | Instantiating an abstract class | Use a factory method or subclass |
| `Could not find type "XXX" in the current scope` | Type does not exist | Check the type name, or use Variant |
| `Function "get_instance()" is a static function but was called from an instance` | Static method called from an instance | Ignore, or call via the class name |

---

## 10. Development Checklist

**开发 checklist**

Before committing code, check:

- [ ] Godot 4 minor version is pinned in `project.godot`
- [ ] CI runs a headless project parse (if CI is set up)
- [ ] All constants use named enums, not magic numbers
- [ ] All brackets are balanced
- [ ] All types exist and are correct
- [ ] No abstract classes are instantiated
- [ ] Tab indentation is used consistently
- [ ] Godot is closed before batch-editing files
- [ ] `.godot` cache is cleared only when the code path is verified

---

## References

**参考**

- [Godot 4 Migration Guide](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)
- [GDScript Reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)
