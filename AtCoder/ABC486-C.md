

```cpp
void solve()
{
    int n, k;
    cin >> n >> k;
    string s;
    cin >> s;

    int ans = 0;
    vector<bool> visited(n);
    for (int i = 0; i < n; ++i)
    {
        if (s[i] == '.')
            continue;
        if (visited[i])
            continue;
        ++ans;
        for (int j = 0; i + j < n; j += k)
        {
            if (s[i + j] == '.')
                break;
            visited[i + j] = true;
        }
    }
    cout << ans << '\n';
}
```

