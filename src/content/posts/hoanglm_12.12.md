---
title: Thuật toán nâng cao (thầy Hoàng) - 12.12
published: 2026-12-12
description: ''
image: ''
tags: [tin]
category: 'Học'
draft: false 
lang: 'vi'
---

## Đề bài

[Đề bài](/hoanglm_12.12/Debai.pdf)

## Bài làm

### Bài 1

```cpp
/**
*    author:  ilovedeque
 *    created: 12.12.2026 14:59:44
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

const int N = 1e6 + 5;

void solve() {
    int m, n, q;
    cin >> m >> n >> q;
    vector <ll> a(m + 1), b(n + 1);
    for (int i = 1; i <= m; i++) {
        cin >> a[i];
    }
    for (int i = 1; i <= n; i++) {
        cin >> b[i];
    }
    vector <ll> cnta(N, 0), cntb(N, 0);
    for (int i = 1; i <= m; i++) {
        cnta[a[i]]++;
    }
    for (int i = 1; i <= n; i++) {
        cntb[b[i]]++;
    }
    vector <ll> ans(N, 0);
    for (int k = 1; k < N; k++) {
        ll ra = 0, rb = 0;
        for (int i = k; i < N; i += k) {
            ra += cnta[i];
            rb += cntb[i];
        }
        ans[k] = ra * rb;
    }
    for (int k = N - 1; k >= 1; k--) {
        for (int i = 2 * k; i < N; i += k) {
            ans[k] -= ans[i];
        }
    }
    while (q--) {
        ll d;
        cin >> d;
        cout << ans[d] << " ";
    }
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

### Bài 2



### Bài 3

### Bài 4