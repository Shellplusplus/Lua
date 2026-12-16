# 修复提示词：为 Xiaomi Smart Band 10 Pro (p67 / HyperOS 4.103.053) 添加 os 函数恢复支持

## 背景与问题

**目标固件**：Xiaomi Smart Band 10 Pro，固件版本 `4.103.053`（`ro.build.id=CONBINE_LTALM078_T4.103.053`）

**问题**：该固件在 Lua 脚本加载之前，用 `rawset` 把 `os.execute` 和 `os.remove` 设为 `nil`。同时 `/dev/urandom` 设备节点访问被拒绝（`access denied`）。

**症状**：
- 应用崩溃，错误为 `attempt to call a nil value (field 'remove')` 或 `(field 'execute')`
- 崩溃发生在 stack traceback 显示 `in upvalue 'atomicWrite'` 或 `in upvalue 'writeBridgeState'`
- `/dev/urandom` 访问时报 `access denied (device node)`

---

## 修复方案

需要在 Lua 文件**最顶部**（在所有其他 `local` 变量声明之前，包括 `local BAND9_PRO_DIR` 等）加入以下两段代码。

---

### 第一步：在文件最顶部加入 os 恢复代码

**必须加在所有 `local` 变量声明之前**，作为脚本加载时立即执行的代码（此时 pmain 还在调用栈上，是恢复的唯一时机）：

```lua
-- p67-4.103.053 os.execute 恢复
-- 完全按照 Canopus recover_execute.lua 逻辑实现
-- 关键：root=function 时是 pmain_error_handler，真正的 root 在 registry["luavgl_key"]
_G._p67_recover_result = (function()
    local D = debug
    if type(D) ~= "table" or type(D.getinfo) ~= "function" then
        return "debug unavail"
    end
    local registry = D.getregistry()
    if type(registry) ~= "table" then return "no registry" end
    local STATE_KEY = "p67.os.recover.v4"
    if rawget(registry, STATE_KEY) then return "already attempted" end

    -- pmain 地址（从设备实测，固件 4.103.053 专用）
    local PMAIN_ADDR = 0x0c8e89c8

    local function address(fn)
        if type(fn) ~= "function" then return nil end
        local text = tostring(fn)
        local hex = text:match("^function:%s*0[xX](%x+)$") or text:match("^function:%s*(%x+)$")
        local value = hex and tonumber(hex, 16)
        return value and value - value % 2
    end

    local old_os = os
    if type(old_os) ~= "table" then return "no os table" end
    -- 如果 execute 已经可用（其他固件），直接返回
    if type(old_os.execute) == "function" then return "execute already available" end

    local init, path, loop, root
    for level = 1, 32 do
        local info = D.getinfo(level, "fS")
        if not info then break end
        if info.what == "C" and address(info.func) == PMAIN_ADDR then
            init = info.func
            local _, v1 = D.getlocal(level, 1)
            local _, v2 = D.getlocal(level, 2)
            local _, v3 = D.getlocal(level, 3)
            path, loop, root = v1, v2, v3
            break
        end
    end
    if not init then return "pmain not in stack" end

    -- 关键：当 root=function 时，说明这是 pmain_error_handler（slot 3）
    -- 真正的 root (userdata) 在 registry["luavgl_key"]
    local cached_root = false
    if type(path) == "string" and type(loop) == "userdata" and type(root) == "function" then
        root = rawget(registry, "luavgl_key")
        if type(root) ~= "userdata" then
            return "luavgl_key not userdata: "..type(root)
        end
        cached_root = true
    end
    if type(path) ~= "string" or type(loop) ~= "userdata" or type(root) ~= "userdata" then
        return "bad args: path="..type(path).." loop="..type(loop).." root="..type(root)
    end

    local loaded = rawget(registry, "_LOADED")
    if type(loaded) ~= "table" or rawget(loaded, "os") ~= old_os then
        return "unexpected _LOADED state"
    end
    if D.getmetatable(loaded) ~= nil then return "_LOADED already has metatable" end

    local stop, saved_ex, saved_rm = {}, nil, nil
    rawset(registry, STATE_KEY, {status="attempted"})

    D.setmetatable(loaded, {
        __newindex = function(t, key, value)
            if key == "os" then
                if type(value) == "table" then
                    saved_ex = rawget(value, "execute")
                    saved_rm = rawget(value, "remove")
                end
                error(stop, 0)
            end
            rawset(t, key, value)
        end,
    })
    rawset(loaded, "os", nil)

    -- 保护 dataman.meta（Canopus pmain-startup-fix，防止写坏数据管理器）
    local old_dataman = rawget(registry, "dataman.meta")
    if cached_root then rawset(registry, "dataman.meta", nil) end

    local ok, err = pcall(init, path, loop, root)

    if cached_root then rawset(registry, "dataman.meta", old_dataman) end
    D.setmetatable(loaded, nil)
    rawset(loaded, "os", old_os)
    rawset(_G, "os", old_os)

    if ok or err ~= stop then
        rawset(registry, STATE_KEY, {status="failed"})
        return "intercept failed ok="..tostring(ok).." err="..tostring(err)
    end
    if type(saved_ex) ~= "function" then
        rawset(registry, STATE_KEY, {status="no_execute"})
        return "execute not captured type="..type(saved_ex)
    end

    rawset(old_os, "execute", saved_ex)
    if type(saved_rm) == "function" then rawset(old_os, "remove", saved_rm) end
    rawset(registry, STATE_KEY, {status="recovered"})
    return "OK ex="..tostring(saved_ex).." rm="..tostring(saved_rm)
end)()
```

---

### 第二步：修复 `/dev/urandom` 访问被拒绝

找到文件中的 `randomHex` 函数（通常使用 `io.open('/dev/urandom', 'rb')` 读取随机数），将 `io.open` 调用改为 `pcall` 包装，避免权限报错导致崩溃：

**将**：
```lua
local function randomHex(n)
    local f = io.open('/dev/urandom', 'rb')
    if f then
        ...
    end
    -- fallback
end
```

**改为**：
```lua
local function randomHex(n)
    local ok, f = pcall(io.open, '/dev/urandom', 'rb')
    if ok and f then
        local bytes = f:read(n)
        f:close()
        if bytes and #bytes == n then
            local hex = ''
            for i = 1, n do
                hex = hex .. string.format('%02x', string.byte(bytes, i))
            end
            return hex
        end
    end
    -- 降级：用 math.random + os.time 组合生成伪随机
    local seed = (os.time and os.time()) or 0
    math.randomseed(seed + (os.clock and math.floor(os.clock() * 1e6) or 0))
    local r = ''
    for _ = 1, n do
        r = r .. string.format('%02x', math.random(0, 255))
    end
    return r
end
```

---

### 第三步：在状态显示区域加入诊断行（保留用于排查问题）

找到应用的状态/终端文本构建函数（通常是 `buildTerminalText` 或类似），在设备信息行之后、分隔线之前加入：

```lua
-- p67 诊断（保留用于问题排查）
t = t .. "os.ex=" .. type(os.execute) .. " os.rm=" .. type(os.remove) .. "\n"
t = t .. "rcv:" .. tostring(_G._p67_recover_result):sub(1, 40) .. "\n"
```

这样在 UI 上可以看到 `os.ex=function os.rm=function` 表示恢复成功。

---

### 第四步：编译验证

修改完成后必须用 `luac` 编译验证：

```bash
luac -o Terminal.luac Terminal.lua
```

**注意**：Lua 5.4 编译器有 200 个本地变量限制（`too many local variables (limit is 200)`）。如果遇到此错误，检查是否有未使用的 `local` 变量可以删除，或把新增代码中的 `local` 变量改为全局变量（使用 `_G.xxx = ...`）。

---

## 技术原理（供 AI 理解）

### 为什么这个固件禁用了 os 函数？
固件在初始化 Lua 环境时，调用 `luaopen_os` 创建 os 表（包含所有函数），然后**立刻用 `rawset(os, "execute", nil)` 和 `rawset(os, "remove", nil)`** 把这两个函数删除。由于用的是 `rawset`，任何元表都无法拦截。

### 恢复机制原理（Canopus 方式）
这个方案借鉴自 [Canopus](https://github.com/canopus-project/canopus) 项目的 `recover_execute.lua`：

1. **时机**：脚本顶层执行时，`pmain`（固件的 Lua 主初始化函数）还在调用栈上
2. **找到 pmain**：通过 `debug.getinfo(level, "fS")` 遍历调用栈，找到地址为 `PMAIN_ADDR` 的 C 函数
3. **获取参数**：用 `debug.getlocal` 读取 pmain 的三个参数 `(path, loop, root)`
4. **root 修正**：首次脚本加载时，slot 3 实际是 `pmain_error_handler`（function），真正的 root (userdata) 在 `registry["luavgl_key"]`
5. **触发重新初始化**：清空 `_LOADED["os"] = nil`，然后 `pcall(init, path, loop, root)` 重新调用 pmain
6. **拦截**：在 `_LOADED` 的 `__newindex` 里捕获 os 表被重新设置的瞬间（此时表里有完整的 execute 和 remove）
7. **保存**：从新 os 表里 `rawget(value, "execute")` 和 `rawget(value, "remove")` 保存函数引用
8. **恢复**：用 `rawset(old_os, "execute", saved_ex)` 把函数写回原来的 os 表

### pmain 地址如何获取
对于 `4.103.053` 固件，pmain = `0x0c8e89c8`（通过在设备上运行 `debug.getinfo` 实测得出）。

**如果需要适配其他固件版本**，在脚本顶层加入以下诊断代码，在设备上运行后截图，找到 `what="C"` 的最深层帧地址：

```lua
_G._diag = (function()
    local D = debug
    if type(D) ~= "table" then return "no debug" end
    local s = "--stack--\n"
    for level = 1, 32 do
        local info = D.getinfo(level, "fS")
        if not info then break end
        s = s .. level..":"..info.what..":"..tostring(info.func).."\n"
    end
    return s
end)()
```

在 UI 显示 `_G._diag`，找到调用链最底部的 C 函数地址，`& ~1`（清除 Thumb bit）就是 `PMAIN_ADDR`。

---

## 验证成功的标志

在设备上安装后，UI 应显示：
```
os.ex=function os.rm=function
rcv:OK ex=function:0x... rm=function:0x...
>>> Service Started
```

如果显示 `os.ex=nil` 或 `rcv:pmain not in stack`，说明恢复失败，需要重新获取 pmain 地址。
