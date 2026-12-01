

```cpp
void solve()
{
    int n, m;
    cin >> n >> m;
    map<int64_t, vector<pair<int64_t, int64_t>>> graph;
    while (m--)
    {
        int u, v, c;
        cin >> u >> v >> c;
        graph[c].push_back({u, v});
    }

    vector<int64_t> dp(n + 1);
    for (auto& [c, vec] : graph)
    {
        map<int64_t, int64_t> temp;
        for (auto [u, v] : vec)
        {
            temp[u] = std::max(temp[u], dp[v] + c);
            temp[v] = std::max(temp[v], dp[u] + c);
        }
        for (auto [k, v] : temp)
        {
            dp[k] = std::max(dp[k], v);
        }
    }
    int64_t ans = *max_element(dp.begin(), dp.end());
    cout << ans << '\n';
}
```

