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

<details>
<summary>Code AC (100%)</summary>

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
</details>

### Bài 2

![Thuật toán Bài 2](/hoanglm_12.12/bai2.png)

<details>
<summary>Code AC (100%)</summary>

```cpp
/**
*    author:  ilovedeque
 *    created: 12.12.2026 16:21:08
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

struct arr {
    int x, y;
};

void solve() {
    int m, n, k;
    cin >> m >> n >> k;
    vector <arr> a(k + 1);
    for (int i = 1; i <= k; i++) {
        cin >> a[i].x >> a[i].y;
    }
    vector <vector<int>> r(m + 1);
    for (int i = 1; i <= k; i++) {
        r[a[i].x].push_back(a[i].y);
    }
    for (int i = 1; i <= m; i++) {
        sort(r[i].begin(), r[i].end());
    }
    int d = (k + 1) / 2, cnttr = 0, rr = 0, rc = 0;
    st ans;
    while (rr < m || rc < n) {
        bool f = 0;
        int res = 0;
        if (rr < m) {
            auto it = upper_bound(r[rr + 1].begin(), r[rr + 1].end(), rc) - r[rr + 1].begin();
            res = r[rr + 1].size() - it;
            if (cnttr + res <= d) {
                f = 1;
            }
        }
        if (f) {
            ans.push_back('D');
            cnttr += res;
            rr++;
        }
        else {
            ans.push_back('R');
            rc++;
        }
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
</details>

### Bài 3

![Thuật toán Bài 3 - Trang 1](/hoanglm_12.12/bai3.1.png)

![Thuật toán Bài 3 - Trang 2](/hoanglm_12.12/bai3.2.png)

![Thuật toán Bài 3 - Trang 3](/hoanglm_12.12/bai3.3.png)

![Thuật toán Bài 3 - Trang 4](/hoanglm_12.12/bai3.4.png)

<details>
<summary>Code trâu (30%)</summary>

```cpp
/**
*    author:  ilovedeque
 *    created: 12.12.2026 16:34:46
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

void solve() {
    int n, q;
    ll D, g, r;
    cin >> n >> D >> g >> r >> q;
    vector <ll> x(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        cin >> x[i];
    }
    while (q--) {
        ll s;
        cin >> s;
        for (int i = 1; i <= n; i++) {
            ll t = x[i] - x[i - 1];
            if ((s + t) % (g + r) >= g) {
                t += (g + r) - ((s + t) % (g + r));
            }
            s += t;
        }
        s += D - x[n];
        cout << s << " ";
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
</details>

### Bài 4

<details>
<summary>Code AC (100%)</summary>

```cpp
/**
*    author:  ilovedeque
 *    created: 12.12.2026 15:38:58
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

struct arr {
    ll t, d;
    int id;
    ll ans;
};

struct pessi {
    int id;
    ll td;

    bool operator <(const pessi &x) const {
        if (td == x.td) {
            return id > x.id;
        }
        return td > x.td;
    }
};

void solve() {
    int n, k;
    cin >> n >> k;
    vector <arr> a(n + 1);
    for (int i = 1; i <= n; i++) {
        cin >> a[i].t >> a[i].d;
    }
    priority_queue <pessi> pq;
    priority_queue <int, vector<int>, greater<>> f;
    for (int i = 1; i <= k; i++) {
        f.push(i);
    }
    for (int i = 1; i <= n; i++) {
        while (!pq.empty() && pq.top().td <= a[i].t) {
            f.push(pq.top().id);
            pq.pop();
        }
        if (!f.empty()) {
            a[i].id = f.top();
            a[i].ans = a[i].t + a[i].d;
            f.pop();
            pq.push({a[i].id, a[i].ans});
        }
        else {
            a[i].id = pq.top().id;
            a[i].ans = pq.top().td + a[i].d;
            pq.pop();
            pq.push({a[i].id, a[i].ans});
        }
    }
    for (int i = 1; i <= n; i++) {
        cout << a[i].id << " " << a[i].ans << "\n";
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
</details>