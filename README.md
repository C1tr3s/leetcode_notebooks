# LeetCode Hot 100 · 逐题笔记

刷 Hot 100 的笔记本。每题一个 `.ipynb`，按同一套骨架写：

> 暴力解 → 它为什么慢 → 最优解 → 踩过的坑 → `assert` 用例 → 复杂度实测 → 能迁移到哪些题

不是题解搬运。有价值的不是"答案长什么样"，而是**我当时错在哪、错的那一版为什么错**。所以每篇都留着被自己推翻的写法。

---

## 每篇的骨架

| 段落 | 内容 |
|---|---|
| 暴力解 | 先写出能跑但对不上的版本，不跳过 |
| 为什么慢 | 用复杂度或实测数据指出瓶颈在哪一行 |
| 最优解 | 只写一遍，关键行有注释说明"为什么是这行" |
| 坑 | 边界、顺序、下标 —— 这些是真正会考的东西 |
| 用例 | `assert` + 随机对拍，跑得过才算写完 |
| 实测 | `time.perf_counter()` 跑一遍复杂度斜率，不谈玄学 |
| 结论 | 一句话概括成**可迁移的模式**，指向同模式的下一次出场 |

## 目录

<!-- BEGIN:INDEX -->

已整理 **33 / 100** 题，按专题分组。点题号进 LeetCode，点「笔记」打开对应 notebook。

<details><summary><b>1. 哈希</b> — 3/3 题</summary>

| # | 题目 | 难度 | 状态 | 一句话 | 笔记 |
|---|---|---|---|---|---|
| 1 | [两数之和](https://leetcode.cn/problems/two-sum/) | 简单 | 🟡 | — | [两数之和.ipynb](两数之和.ipynb) |
| 49 | [字母异位词分组](https://leetcode.cn/problems/group-anagrams/) | 中等 | 🟡 | — | [字母异位词分组.ipynb](字母异位词分组.ipynb) |
| 128 | [最长连续序列](https://leetcode.cn/problems/longest-consecutive-sequence/) | 中等 | ✅ | — | [最长连续序列.ipynb](最长连续序列.ipynb) |

</details>

<details><summary><b>2. 双指针</b> — 4/4 题</summary>

| # | 题目 | 难度 | 状态 | 一句话 | 笔记 |
|---|---|---|---|---|---|
| 283 | [移动零](https://leetcode.cn/problems/move-zeroes/) | 简单 | ✅ | — | [移动零.ipynb](移动零.ipynb) |
| 11 | [盛最多水的容器](https://leetcode.cn/problems/container-with-most-water/) | 中等 | ✅ | — | [盛最多水的容器.ipynb](盛最多水的容器.ipynb) |
| 15 | [三数之和](https://leetcode.cn/problems/3sum/) | 中等 | 🟡 | 事后去重超时，改扫描中去重 | [三数之和.ipynb](三数之和.ipynb) |
| 42 | [接雨水](https://leetcode.cn/problems/trapping-rain-water/) | 困难 | 🟡 | 看答案写的，待空手重写 | [接雨水.ipynb](接雨水.ipynb) |

</details>

<details><summary><b>3. 滑动窗口</b> — 2/2 题</summary>

| # | 题目 | 难度 | 状态 | 一句话 | 笔记 |
|---|---|---|---|---|---|
| 3 | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/) | 中等 | 🟡 | v2 对但慢 35 倍 | [无重复字符的最长子串.ipynb](无重复字符的最长子串.ipynb) |
| 438 | [找到字符串中所有字母异位词](https://leetcode.cn/problems/find-all-anagrams-in-a-string/) | 中等 | 🟡 | 每步重建 Counter，O(n·k) | [找到字符串中所有字母异位词.ipynb](找到字符串中所有字母异位词.ipynb) |

</details>

<details><summary><b>4. 子串</b> — 3/3 题</summary>

| # | 题目 | 难度 | 状态 | 一句话 | 笔记 |
|---|---|---|---|---|---|
| 560 | [和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/) | 中等 | 🟡 | 已补原理：d[0]=1、加次数、先查后插 | [和为K的子数组.ipynb](和为K的子数组.ipynb) |
| 239 | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/) | 困难 | 🟡 | O(n·k) 超时，单调队列已补 | [滑动窗口最大值.ipynb](滑动窗口最大值.ipynb) |
| 76 | [最小覆盖子串](https://leetcode.cn/problems/minimum-window-substring/) | 困难 | 🟡 | 没思路，已给完整讲解 | [最小覆盖子串.ipynb](最小覆盖子串.ipynb) |

</details>

<details><summary><b>5. 普通数组</b> — 5/5 题</summary>

| # | 题目 | 难度 | 状态 | 一句话 | 笔记 |
|---|---|---|---|---|---|
| 53 | [最大子数组和](https://leetcode.cn/problems/maximum-subarray/) | 中等 | 🟡 | 暴力 O(n³)，Kadane 已补 | [最大子数组和.ipynb](最大子数组和.ipynb) |
| 56 | [合并区间](https://leetcode.cn/problems/merge-intervals/) | 中等 | 🟡 | 写法绕，标准写法已补 | [合并区间.ipynb](合并区间.ipynb) |
| 189 | [轮转数组](https://leetcode.cn/problems/rotate-array/) | 中等 | 🟡 | 两种写法都有问题，三次反转已补 | [轮转数组.ipynb](轮转数组.ipynb) |
| 238 | [除自身以外数组的乘积](https://leetcode.cn/problems/product-of-array-except-self/) | 中等 | 🟡 | 直接讲解：前缀积 + O(1) 空间 | [除自身以外数组的乘积.ipynb](除自身以外数组的乘积.ipynb) |
| 41 | [缺失的第一个正数](https://leetcode.cn/problems/first-missing-positive/) | 困难 | 🟡 | 暴力 O(n²) 超时，原地哈希已补 | [缺失的第一个正数.ipynb](缺失的第一个正数.ipynb) |

</details>

<details><summary><b>6. 矩阵</b> — 4/4 题</summary>

| # | 题目 | 难度 | 状态 | 一句话 | 笔记 |
|---|---|---|---|---|---|
| 73 | [矩阵置零](https://leetcode.cn/problems/set-matrix-zeroes/) | 中等 | ✅ | — | [矩阵置零.ipynb](矩阵置零.ipynb) |
| 54 | [螺旋矩阵](https://leetcode.cn/problems/spiral-matrix/) | 中等 | 🟡 | 参考题解，边界条件已讲透 | [螺旋矩阵.ipynb](螺旋矩阵.ipynb) |
| 48 | [旋转图像](https://leetcode.cn/problems/rotate-image/) | 中等 | 🟡 | 原地覆盖踩值问题已讲 | [旋转图像.ipynb](旋转图像.ipynb) |
| 240 | [搜索二维矩阵 II](https://leetcode.cn/problems/search-a-2d-matrix-ii/) | 中等 | 🟡 | 剪枝版 O(mn)，右上角 O(m+n) 已补 | [搜索二维矩阵II.ipynb](搜索二维矩阵II.ipynb) |

</details>

<details><summary><b>7. 链表</b> — 12/14 题</summary>

| # | 题目 | 难度 | 状态 | 一句话 | 笔记 |
|---|---|---|---|---|---|
| 160 | [相交链表](https://leetcode.cn/problems/intersection-of-two-linked-lists/) | 简单 | ✅ | 双指针走两圈，最优解 | [相交链表.ipynb](相交链表.ipynb) |
| 206 | [反转链表](https://leetcode.cn/problems/reverse-linked-list/) | 简单 | ✅ | 迭代三指针，一次写对 | [反转链表.ipynb](反转链表.ipynb) |
| 234 | [回文链表](https://leetcode.cn/problems/palindrome-linked-list/) | 简单 | 🟡 | 两个循环条件 bug，修复版已给 | [回文链表.ipynb](回文链表.ipynb) |
| 141 | [环形链表](https://leetcode.cn/problems/linked-list-cycle/) | 简单 | ✅ | 哈希集合 + 快慢指针两版都对 | [环形链表.ipynb](环形链表.ipynb) |
| 142 | [环形链表 II](https://leetcode.cn/problems/linked-list-cycle-ii/) | 中等 | ✅ | Floyd 相遇后同速再走，9 组用例含空表全过 | [环形链表II.ipynb](环形链表II.ipynb) |
| 21 | [合并两个有序链表](https://leetcode.cn/problems/merge-two-sorted-lists/) | 简单 | ✅ | 哑节点 + 迭代，9 组用例全过 | [合并两个有序链表.ipynb](合并两个有序链表.ipynb) |
| 2 | [两数相加](https://leetcode.cn/problems/add-two-numbers/) | 中等 | ✅ | 进位 + 哑节点，8 组测试全过 | [两数相加.ipynb](两数相加.ipynb) |
| 19 | [删除链表的倒数第 N 个结点](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/) | 中等 | ✅ | 快慢指针 + 哑节点，8 组全过 | [删除链表的倒数第N个节点.ipynb](删除链表的倒数第N个节点.ipynb) |
| 24 | [两两交换链表中的节点](https://leetcode.cn/problems/swap-nodes-in-pairs/) | 中等 | ✅ | 真交换节点，8 组全过 | [两两交换链表中的节点.ipynb](两两交换链表中的节点.ipynb) |
| 25 | [K 个一组翻转链表](https://leetcode.cn/problems/reverse-nodes-in-k-group/) | 困难 | ✅ | 困难，11 组边界全过 | [K个一组翻转链表.ipynb](K个一组翻转链表.ipynb) |
| 138 | [随机链表的复制](https://leetcode.cn/problems/copy-list-with-random-pointer/) | 中等 | ✅ | 深拷贝，9 组含共用节点检查 | [随机链表的复制.ipynb](随机链表的复制.ipynb) |
| 148 | [排序链表](https://leetcode.cn/problems/sort-list/) | 中等 | ✅ | pre 指针切链，10 组全过 | [排序链表.ipynb](排序链表.ipynb) |

</details>

<!-- END:INDEX -->

## 怎么跑

```bash
pip install jupyter
jupyter lab
```

notebook 里没有第三方依赖，`python3` 标准库即可；

状态标记的含义：

- ✅ 能空手重写 + 说清复杂度 + 说清"这题为什么对"
- 🟡 过了一遍，但讲不清 / 关掉笔记重写会卡
- ⬜ 没做

## 复习机制

做完当天不复习 → 第 **1、3、7、15 天**各空手重写一次，三次都过的才升 ✅。

判据不满足就别升状态：10 分钟内不看笔记写出能跑的代码、说得清时间/空间复杂度、说得清核心不变量。

本地的进度表会按 notebook 的修改时间算出"今天该重写哪几道"，逾期的先进队列 —— 复习靠日期，不靠手感。

## License

[MIT](LICENSE)
