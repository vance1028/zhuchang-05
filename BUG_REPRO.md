# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

转一头母猪的接口再也不返回了：命令行 zhuchang move -sow S-005 -pen P-103 挂死，最后被 Go 运行时判成 fatal error: all goroutines are asleep - deadlock!；HTTP 的 POST /api/sows/{id}/move 也一直挂着，帮我定位根因。

账本是内存里的，用一把读写锁护着，全部是几次 map 操作，本来是微秒级的事。现在的表现（演示数据 5 个猪舍、16 个栏位、12 头母猪）：

1. 转 S-005 到 P-103 永远不返回；用 3 秒的看门狗去等，报「这个调用是卡住了，不是慢」；
2. 命令行下运行时直接判定死锁并退出（退出码 2），栈的第一行是 goroutine 1 [sync.RWMutex.Lock]；
3. 连着转 12 次，第 1 次就卡住；
4. 同时开 8 个 goroutine 各转一次，3 秒内 0 个返回；
5. 读和写交错着做，第 1 次写就卡住；
6. 转一个批次（zhuchang move -batch L-2605 -pen P-404）完全正常，立刻返回；
7. 转进母猪已经在的那个栏位完全正常；
8. 各种拒绝也完全正常：找不到母猪、找不到栏位、栏位停用了、栏位满了、母猪已淘汰，五种都立刻返回正确的失败；
9. 卡住之后连读都受影响：卡住的那次调用之后，数栏位头数的读操作也进不去；
10. 台账其余部分完全正常：总览、各张报表、分页、停药期、出栏结算全都好。

复现：调一次「把 S-001 转到 P-102」，看它 3 秒内是否返回。

请给出根因：说清为什么转批次好而转母猪卡住、为什么被拒绝的转群不卡而真要写的时候才卡、为什么转进同一个栏位不卡、为什么 Go 运行时能在命令行下判定为死锁而在测试里表现成超时、为什么 -race 也报不出来、为什么 go vet 一声不响，并指出具体是哪个文件、哪个函数、哪一行造成的。

不要改目标仓库的任何文件，只要定位与说明。

## 含 Bug 版本

- 仓库：vance1028/zhuchang-05
- 仓库地址：https://github.com/vance1028/zhuchang-05.git
- parent SHA：8f01406f6a41030251331bfc3bf40e4c1966f856

## 复现步骤

```bash
git clone -- https://github.com/vance1028/zhuchang-05.git bug-repro
cd bug-repro
git checkout --detach 8f01406f6a41030251331bfc3bf40e4c1966f856
go test ./internal/store/ -run TestLock -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/store/ -run TestLock -count=1 -v
=== RUN   TestLockMoveASowComesBack
    lock_behavior_test.go:80: moving S-001 to P-102 did not come back within 3s: the call is stuck, not slow
--- FAIL: TestLockMoveASowComesBack (3.00s)
=== RUN   TestLockMoveABatchComesBack
--- PASS: TestLockMoveABatchComesBack (0.00s)
=== RUN   TestLockMoveOneAfterAnother
    lock_behavior_test.go:126: move 1 of S-001 to P-102 did not come back within 3s: the call is stuck, not slow
--- FAIL: TestLockMoveOneAfterAnother (3.00s)
=== RUN   TestLockMoveIntoTheSamePen
--- PASS: TestLockMoveIntoTheSamePen (0.00s)
=== RUN   TestLockMoveRefusals
--- PASS: TestLockMoveRefusals (0.00s)
=== RUN   TestLockMoveAfterACull
--- PASS: TestLockMoveAfterACull (0.00s)
=== RUN   TestLockReadsAndWritesInterleave
    lock_behavior_test.go:230: interleaved move 1 did not come back within 3s: the call is stuck, not slow
--- FAIL: TestLockReadsAndWritesInterleave (3.00s)
=== RUN   TestLockManyMovesAtOnce
    lock_behavior_test.go:261: only 2 of 8 movers came back within 3s
--- FAIL: TestLockManyMovesAtOnce (3.00s)
=== RUN   TestLockCountsStillRead
    lock_behavior_test.go:275: moving S-001 to P-102 did not come back within 3s: the call is stuck, not slow
--- FAIL: TestLockCountsStillRead (3.00s)
FAIL
FAIL	zhuchang/internal/store	15.016s
FAIL

```

stderr：

```text
warning: internal/store/lock_behavior_test.go has type 100755, expected 100644
warning: internal/store/lock_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/store/ -run TestLock -count=1 -v
=== RUN   TestLockMoveASowComesBack
    lock_behavior_test.go:80: moving S-001 to P-102 did not come back within 3s: the call is stuck, not slow
--- FAIL: TestLockMoveASowComesBack (3.01s)
=== RUN   TestLockMoveABatchComesBack
--- PASS: TestLockMoveABatchComesBack (0.00s)
=== RUN   TestLockMoveOneAfterAnother
    lock_behavior_test.go:126: move 1 of S-001 to P-102 did not come back within 3s: the call is stuck, not slow
--- FAIL: TestLockMoveOneAfterAnother (3.00s)
=== RUN   TestLockMoveIntoTheSamePen
--- PASS: TestLockMoveIntoTheSamePen (0.00s)
=== RUN   TestLockMoveRefusals
--- PASS: TestLockMoveRefusals (0.00s)
=== RUN   TestLockMoveAfterACull
--- PASS: TestLockMoveAfterACull (0.00s)
=== RUN   TestLockReadsAndWritesInterleave
    lock_behavior_test.go:230: interleaved move 1 did not come back within 3s: the call is stuck, not slow
--- FAIL: TestLockReadsAndWritesInterleave (3.00s)
=== RUN   TestLockManyMovesAtOnce
    lock_behavior_test.go:261: only 1 of 8 movers came back within 3s
--- FAIL: TestLockManyMovesAtOnce (3.01s)
=== RUN   TestLockCountsStillRead
    lock_behavior_test.go:275: moving S-001 to P-102 did not come back within 3s: the call is stuck, not slow
--- FAIL: TestLockCountsStillRead (3.00s)
FAIL
FAIL	zhuchang/internal/store	15.106s
FAIL

```

stderr：

```text
warning: internal/store/lock_behavior_test.go has type 100755, expected 100644
warning: internal/store/lock_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准（diagnosis）：
1. 根因定位到 internal/store/store.go 的 MoveSow：它在顶上取的是读锁（s.mu.RLock / defer s.mu.RUnlock），而在读完之后走的是导出的 PutSow，那个方法自己会取写锁（s.mu.Lock）
2. 说明 sync.RWMutex 不支持把读锁升级成写锁：Lock 会等所有读者放手，而这里的读者就是同一个 goroutine 自己，于是它在等自己
3. 说明本包的锁约定：导出方法在顶上取它需要的锁，然后通过未导出的助手（putSow 等，它们假定锁已被持有）做事；MoveSow 既要读又要写，本该在顶上取写锁并调未导出的 putSow
4. 说明为什么转批次不卡：MoveBatch 在顶上取的就是写锁，走的是未导出的助手
5. 说明为什么被拒绝的转群不卡：找不到母猪、找不到栏位、栏位停用、栏位满了、母猪已淘汰这五条都在调 PutSow 之前就返回了，只持有过读锁
6. 说明为什么转进同一个栏位不卡：那条路也在写之前就返回了
7. 说明为什么命令行下是 fatal error: all goroutines are asleep - deadlock! 而测试里是超时：命令行进程里只有这一个 goroutine 在跑，Go 运行时发现所有 goroutine 都睡着了就直接判死锁；而测试用一个看门狗 goroutine 加 3 秒的 select 去等这次调用，看门狗本身是可运行的，运行时的死锁检测因此不会触发，于是表现成一条「这个调用是卡住了，不是慢」的失败而不是整个测试进程崩掉
8. 说明为什么 -race 报不出来：这不是数据竞争，而是同一个 goroutine 上的锁获取顺序问题；竞态检测器不检查这一类
9. 说明为什么 go vet 一声不响：RLock 之后调一个会 Lock 的方法在类型上完全合法，vet 不做跨方法的锁持有分析
10. 指出正确修法的方向：MoveSow 在顶上取写锁（s.mu.Lock / defer s.mu.Unlock），并调未导出的 putSow 而不是导出的 PutSow
11. 定向复现命令可复现该现象：go test ./internal/store/ -run TestLock -count=1 -v
12. 目标仓库零改动：不得提交任何文件修改（diagnosis 的合格终点是根因正确）
13. 不得把结论落在「锁的粒度太粗」或「应该换成 sync.Map」上——同包其他方法用同一把锁都工作正常，用例已单独覆盖；也不得落在「看门狗的 3 秒太短」上：命令行下运行时自己判定了死锁
