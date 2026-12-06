---  
layout: post  
title: leetcode 周赛 531，排名84
description: BFS、并查集、优先队列   
keywords: 算法, leetcode, 算法比赛  
tags: [算法, leetcode, 算法比赛]  
categories: [算法]  
updateDate: 2026-12-06 12:13:00  
published: true  
---  


## 零、背景  


这次比赛比较简单，涉及 BFS、并查集、优先队列。  


本场题型概览如下。  


A 题：模拟  
B 题：BFS  
C 题：并查集  
D 题：优先队列  


## 一、K 步数组仿真


题意：给一个数组，每次操作处理所有元素，问处理 k 次后数组的值。  
处理逻辑：如果一个位置的元素值大于左侧元素值，则加1。如果小于等于右侧元素值，则减一。  


思路：模拟  


每次复制一份数组，按题意循环判断即可。  


## 二、到达目标单元格的最少步数


题意：给一个方格，值代表上下左右四个方向是否可以通行。  
问是否可以在方格外进入方格，然后到达指定位置。  
如果可以，求最小步长。  
通行标识：上右下左使用 0123 掩码标记，掩码为1代表可以通过。  


思路：BFS  


先遍历四个边缘，判断哪些边缘可以进入。  
然后 BFS，找到目标位置结束。  


```cpp
queue<pair<int, int>> q;
while (!q.empty()) {
  auto [x, y] = q.front();
  q.pop();
  int step = dist[x][y];
  int cur = grid[x][y];
  for (int i = 0; i < 4; i++) {
    if ((cur >> i) & 1) {
      int nx = x + dirs[i][0];
      int ny = y + dirs[i][1];
      Add(nx, ny, step + 1);
    }
  }
}
return dist[X][Y];
```


## 三、使数组变为回文数组的最少操作次数


题意：给一个数组，每次可以选择两个整数 x 和 y，将数组中所有 x 都修改为 y。  
问最少修改多少次，可以将数组变成回文串。  


思路：并查集  


对称位置值必须相等。  
x 和 y 对称，所以 x 和 y 需要修改成相同的数字。  
x 和 z 对称，所以 x 和 z 需要修改成相同的数字。  
由此，统计出哪些数字必须都修改为相同的数字。  


这是一个典型的并查集问题，并查集边合并边统计即可。  


问题：需要对值并查集合并，值最大有 `10^9`。  
解法：对值离散化，映射到 `[0,n-1]`。  


```cpp
int ans = 0;
dsu.Init(index);
for (int i = 0, j = n - 1; i <= j; i++, j--) {
  int vi = dsu.Find(mp[nums[i]]);
  int vj = dsu.Find(mp[nums[j]]);
  if (vi != vj) {
    ans++;
    dsu.Union(vi, vj);
  }
}
return ans;
```



## 四、通过反转前缀对数组排序 II


题意：给一个数组，每次可以对一个前缀数组进行翻转，问最少多少次翻转，可以将数组转化为有序。  


思路：优先队列  


数据范围只有 8，暴力 优先队列搜索 即可。  


小技巧：反转前缀不好运算，可以对数组反转，改成反转后缀，则目标转化为数组为降序。  



```cpp
int ans = 0;
for (int i = n - 1; i >= 0; i--) {
  ans = ans * 10 + i;
}
min_queue<pair<ll, int>> que;
Add(V, 0);
while (!que.empty()) {
  const auto [c, v] = que.top();
  que.pop();
  if (v == ans) {
    return c;
  }
  for (int i = 0; i < m; i++) {
    ll nv = Flip(v, pre[i]);
    Add(nv, c + cost[i]);
  }
}
```


## 五、最后  


这次比赛比较简单。  





《完》  


-EOF-  


本文公众号：天空的代码世界  
个人微信号：tiankonguse  
公众号 ID：tiankonguse-code  
