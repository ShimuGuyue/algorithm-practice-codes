

```cpp
void solve()
{
    int n;
    cin >> n;
    vector<vector<int>> grid(n, vector<int>(n));
    for (auto& v : grid)
    {
        for (auto& a : v)
        {
            cin >> a;
        }
    }

    int inf = n * n + 1;
    array<pair<int, int>, 4> dxys = {{
        {-1, 0}, {0, -1}, {0, 1}, {1, 0}
    }};
    vector<vector<vector<int>>> dists(n, vector<vector<int>>(n, vector<int>(2, inf)));
    queue<array<int, 3>> q;
    q.push({0, 0, 1});
    dists[0][0][1] = 1;
    while (!q.empty())
    {
        auto [x, y, mode] = q.front();
        q.pop();
        for (auto [dx, dy] : dxys)
        {
            int xx = x + dx;
            int yy = y + dy;
            if (xx == -1 || xx == n)
                continue;
            if (yy == -1 || yy == n)
                continue;
            if (dists[xx][yy][mode ^ 1] != inf)
                continue;
            if (mode ^ 1 == 1 && grid[xx][yy] > grid[x][y])
            {
                dists[xx][yy][mode ^ 1] = dists[x][y][mode] + 1;
                q.push({xx, yy, mode ^ 1});
            }
            if (mode ^ 1 == 0 && grid[xx][yy] < grid[x][y])
            {
                dists[xx][yy][mode ^ 1] = dists[x][y][mode] + 1;
                q.push({xx, yy, mode ^ 1});
            }
        }
    }

    int ans = std::min(dists[n - 1][n - 1][0], dists[n - 1][n - 1][1]);
    if (ans == inf)
        ans = -1;
    cout << ans << '\n';
}
```

