

```cpp
void solve()
{
    int n;
    cin >> n;
    vector<pair<int64_t, int64_t>> lps(n + 1);
    for (int i = 1; i <= n; ++i)
    {
        auto& [l, p] = lps[i];
        cin >> l >> p;
    }

    int64_t inf = int64_t{1} << 60;
    vector<vector<int64_t>> dp(n + 1, vector<int64_t>(n + 1, inf));
    dp[0][1] = 0;
    for (int i = 1; i <= n; ++i)
    {
        auto [l, p] = lps[i];
        for (int j = 1; j <= n; ++j)
        {
            dp[i][j] = std::min(dp[i][j], dp[i - 1][j]);
        }
        for (int j = l + 1; j <= n; ++j)
        {
            if (dp[i - 1][j - 1] == inf)
                continue;
            dp[i][j] = std::min(dp[i][j], dp[i - 1][j - 1] + p);
        }
    }

    int64_t ans = inf;
    for (int i = lps[n].first; i <= n; ++i)
    {
        ans = std::min(ans, dp[n - 1][i]);
    }
    if (ans == inf)
        ans = -1;
    else
        ans += lps[n].second;
    cout << ans << '\n';
}
```

