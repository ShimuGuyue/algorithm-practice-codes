

```cpp
void solve()
{
    int n, m;
    cin >> n >> m;
    set<int> t;
    for (int i = 0; i < n; ++i)
    {
        int a;
        cin >> a;
        t.insert(a);
    }

    while (m--)
    {
        int x, y;
        cin >> x >> y;
        t.erase(x);
        t.insert(y);
    }

    for (auto a : t)
    {
        cout << a << ' ';
    }
    cout << '\n';
}
```

