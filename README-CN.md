# wang-fsm

[English](README.md) | 简体中文

Wang 确定性有限状态机：状态、带守卫转移、优先级、状态/事件通配符与审计日志。纯 Wang，无依赖。

## 能力
- `New`、`AddState(name, onEnter, onExit)`、`AddTransition(from, event, to, guard, action, priority)`
- `SetGuard(name, bool)`、`Start(state)`、`Send(event)`、`CanSend(event)`、`AvailableEvents(events)`、`LogText()`
- 守卫：`""` 恒通过，否则守卫值必须为 `true`/`1`
- 优先级：精确状态优先于通配状态，精确事件优先于通配事件，其次比较 priority，相同则按声明顺序
- 日志按确定顺序记录 `exit:<state>`、`action:<name>`、`enter:<state>`；`Start` 清空日志并触发 `OnEnter`

## 测试
```bash
wang test tests/Fsm.test.wang
wang test --native tests/Fsm.test.wang
wang test tests/Resources.test.wang
wang test tests/Fixture.test.wang
```

## 资源
- `src/resources/manifest.json`、`src/resources/default-fsm.json`；`src/Resources.wang`：`ManifestJson`、`ValidateManifest`、`ValidateDefaults`
- 测试夹具单独放在 `tests/resources/sample-fsm.json`。

所有修改通过 Machine 自有实例方法执行；按状态精确性、事件精确性、Int32 优先级、声明顺序逐层比较，无权重加法溢出。无效 Start/Send 不修改状态或日志；不允许空事件或名为 * 的状态。
