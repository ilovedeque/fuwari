---
title: khanhbuoi
published: 2026-12-07
description: ''
image: ''
tags: []
category: ''
draft: false 
lang: ''
---
![skibidi](/khanhbuoi/khanhbuoi.png)

```cpp
/**
*    author:  ilovedeque
 *    created: 05.12.2026 15:56:07
**/

#include <bits/stdc++.h>
//#pragma GCC optimize("O3, unroll-loops")
//#pragma GCC target("avx2")
#define ll long long
#define int128 __int128
#define ld long double
#define st string

using namespace std;

void io(const st& t) {
#ifdef LOCAL
    if (fopen("examples/sol.inp", "r")) {
        freopen("examples/sol.inp", "r", stdin);
        freopen("examples/sol.out", "w", stdout);
        freopen("examples/runtime.out", "w", stderr);
    }
#endif
    if (!t.empty()) {
        st it = t + ".inp", ot = t + ".out";
        if (fopen(it.c_str(), "r")) {
            freopen(it.c_str(), "r", stdin);
            freopen(ot.c_str(), "w", stdout);
        }
    }
}

const int M = 1e5 + 5;
vector <int> f(M, 0);
int m = 0;

void add(priority_queue <pair<int, int>> &pq, int x) {
    if (f[x] == 0) {
        m++;
    }
    f[x]++;
    pq.push({f[x], x});
}

void del(priority_queue <pair<int, int>> &pq, int x) {
    f[x]--;
    if (f[x] == 0) {
        m--;
    }
    pq.push({f[x], x});
}

void solve() {
    int n, k;
    cin >> n >> k;
    vector <ll> a(n + 1);
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
    }
    vector <ll> dist = a;
    sort(dist.begin() + 1, dist.end());
    dist.erase(unique(dist.begin() + 1, dist.end()), dist.end());
    for (int i = 1; i <= n; i++) {
        auto it = lower_bound(dist.begin() + 1, dist.end(), a[i]) - dist.begin();
        a[i] = it;
    }
    int ans = 0, i = 1;
    priority_queue <pair<int, int>> pq;
    for (int j = 1; j <= n; j++) {
        add(pq, a[j]);
        while (m > k + 1) {
            del(pq, a[i]);
            i++;
        }
        while (!pq.empty() && pq.top().first != f[pq.top().second]) {
            pq.pop();
        }
        ans = max(ans, pq.top().first);
    }
    cout << ans;
}

int main() {
    using namespace chrono;
    auto start = high_resolution_clock::now();
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    io("");
    solve();
    auto stop = high_resolution_clock::now();
    auto duration = duration_cast<microseconds>(stop - start);
    double t = duration.count() * 1.0 / 1000000;
    cerr << "Runtime: " << t << "s" << endl;
    return 0;
}

```