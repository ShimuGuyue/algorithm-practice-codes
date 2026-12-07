

```cpp
void solve()
{
    int a, b;
    cin >> a >> b;

    if (b >= a * 2)
    {
        cout << -1 << '\n';
        return;
    }

    int ans = 0;
    double flag = a;
    double sum = 0;
    while (sum < b)
    {
        ++ans;
        sum += flag;
        flag /= 2;
    }
    cout << ans << '\n';
}
```

