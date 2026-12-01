

```cpp
void solve()
{
    int n;
    cin >> n;
    string s;
    cin >> s;

    for (char c : s)
    {
        if (c == 'A')
            cout << "Alpha ";
        else if (c == 'B')
            cout << "Bravo ";
        else
            cout << "Charlie ";
    }
    cout << '\n';
}
```

