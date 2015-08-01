## First Solution ##
```C++
class Solution {
public:
    bool isAnagram(string s, string t) {
        if (s.length() != t.length()) return false;
        
        int alphabetList [26];
        for (int i = 0; i < 26; ++i)
        {
            alphabetList[i] = 0;
        }
        
        int length = s.length();
        for (int i = 0; i < length; ++i)
        {
            int indexs = s[i] - 'a';
            ++alphabetList[indexs];
            int indext = t[i] - 'a';
            --alphabetList[indext];
        }
        
        for (int i = 0; i < 26; ++i)
        {
            if (alphabetList[i] != 0) return false;
        }
        return true;
    }
};
```

## Second Solution ##
```C++
class Solution {
public:
    bool isAnagram(string s, string t) {
        if (s.length() != t.length()) return false;
        
        int length = s.length();
        int sum = 0;
        for (int i = 0; i < length; ++i)
        {
            sum += (s[i] - t[i]);
        }
        return (0 == sum);
    }
};
```